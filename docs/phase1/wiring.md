# Phase 1 Wiring and System Design

> **SAFETY: mains wiring (230 V) must be done or checked by a qualified electrician.** The cabinet is damp and the compressor is an inductive load. Nothing here replaces local electrical code. Never work on the enclosure while it is plugged in, and keep everything inside the fridge at low voltage (12 V or less).

Parts and numbers (K1, F1, ...) refer to [bom.md](bom.md).

## 1. Block diagram

```mermaid
flowchart TB
  WALL["Wall socket 230 V"] --> RCD["PRCD / RCD 30 mA"]

  subgraph MAINS["MAINS SIDE (230 V) - sealed IP65 box, outside the cabinet"]
    direction TB
    F1["F1: 5 A slow-blow (L)"]
    F2["F2: 1 A slow-blow"]
    PSU["12 V PSU (Mean Well IRM-30-12)"]
    K1["K1 relay SPDT 16 A: COM to NC = compressor path"]
    TMR["Hardware on-delay timer: 5 min"]
    SOCK["Fridge socket (IP44)"]
    FT["Fridge's own thermostat (in the fridge, in series)"]
    COMP["Compressor"]
    K3["K3 relay (optional heater)"]
    KSD["KSD301 over-temp cutoff"]
    HEAT["Heater 25-50 W (optional)"]
    PE["PE bonded to box, fridge, and all metal parts"]
    F1 --> F2 --> PSU
    F1 --> K1 --> TMR --> SOCK --> FT --> COMP
    F1 --> K3 --> KSD --> HEAT
  end

  RCD --> F1

  subgraph LV["LOW-VOLTAGE SIDE (12 V / 5 V / 3.3 V) - same box, separate compartment or side"]
    direction TB
    PSU --> V12["12 V rail"]
    V12 --> BUCK["Buck 12 V to 5 V"] --> ESP["ESP32 (3.3 V logic)"]
    ESP --> WDT["External watchdog"]
    WDT -->|enable| DRV["MOSFET output stage"]
    ESP --> DRV
    DRV -->|coil| K1
    DRV -->|coil| K3
    DRV --> HUM["Humidifier 12 V"]
    DRV --> FAN2["Fresh-air fan 12 V"]
    V12 --> FAN1["Circulation fan 12 V (PWM)"]
    ESP -->|PWM| FAN1
    ESP <-->|I2C| S1["SHT31 #1 0x44"]
    ESP <-->|I2C| S2["SHT31 #2 0x45"]
    ESP <-->|I2C| OLED["OLED 0x3C"]
    ESP <-->|1-Wire| DS["DS18B20"]
    DOOR["Door reed switch"] --> ESP
    BTN["3 buttons"] --> ESP
    ESP --> BUZ["Buzzer + LED"]
  end
```

Only low-voltage leads (sensors, door switch, fans, humidifier) pass through glands into the cabinet. The compressor path is the fridge's own supply cable, passing through the box via K1 and the fridge socket.

## 2. Mains topology and protection

| Protection | Where | Notes |
|---|---|---|
| RCD 30 mA | Upstream of the whole box (PRCD plug, or the house RCBO) | Damp environment: mandatory |
| F1 5 A slow-blow | First thing inside the box on L | Covers compressor (~150 W, inrush) + heater + PSU |
| F2 1 A slow-blow | PSU branch | Isolates a PSU fault |
| Fridge thermostat | In series with the compressor, inside the fridge, set to a medium position | Free backstop: keeps the cabinet from freezing if the controller fails. If set too cold it fights the controller. |
| Hardware timer | Between K1 and the fridge socket | 5 min on-delay on every restart, independent of firmware |
| KSD301 over-temp cutoff | In series with the heater, mounted in the cabinet air next to the heater | Opens ~25-30 degC, auto-reset. It is only a heater safety: nothing in hardware stops a too-warm cabinet from a failed compressor, that is alarm-only (buzzer, firmware). |
| PE | Bonded to box, fridge socket, fridge body | Earth all metal parts |

Wiring of the compressor path: L (after F1) to K1 COM. K1 NC to the timer input and the timer's own supply. Timer contact to the fridge socket L. N and PE go straight through. K1 NO is unused.

## 3. Power chain

Wall 230 V, RCD, F1, then:
1. F2, then the 12 V PSU, then the 12 V rail (fans, humidifier, relay coils, MOSFET stage).
2. The 12 V rail, then buck to 5 V (ESP32 VIN, OLED, buzzer). The ESP32 devkit LDO makes 3.3 V.
3. The compressor and heater are switched directly from F1 and never touch the DC side.

Add 470-1000 uF on the 12 V and 5 V rails near the ESP32 and fans, to ride out brownouts from fan/humidifier switching.

## 4. ESP32 pin assignment (DevKitC V4, WROOM-32)

Avoided: strapping pins GPIO0, 2, 5, 12, 15; flash pins GPIO6-11; UART0 GPIO1/3 (kept for programming/debug). GPIO34-39 are input only.

| GPIO | Function | Direction | Notes |
|---|---|---|---|
| 21 | I2C SDA | I/O | 4.7k pull-up to 3.3 V. SHT31 #1 (0x44), SHT31 #2 (0x45, ADDR high), OLED (0x3C). Keep cables < 50 cm. |
| 22 | I2C SCL | I/O | 4.7k pull-up to 3.3 V |
| 4 | DS18B20 1-Wire | I/O | 4.7k pull-up |
| 26 | K1 compressor relay driver | Out | Active high, 100k pull-down. HIGH = coil on = compressor inhibited (see section 5) |
| 25 | Humidifier MOSFET | Out | Active high, 100k pull-down |
| 33 | Fresh-air fan MOSFET | Out | Active high, 100k pull-down |
| 32 | K3 heater relay driver (optional) | Out | Active high, 100k pull-down |
| 18 | Circulation fan PWM | Out | 25 kHz, 4-pin fan PWM wire, 10k pull-up to 5 V |
| 23 | Watchdog heartbeat (WDI) | Out | Toggle every second from the control task |
| 19 | Buzzer | Out | Via transistor |
| 17 | Status LED | Out | Via resistor |
| 27 | Door reed switch | In | Internal pull-up, switch to GND |
| 13 | Button UP | In | Internal pull-up |
| 14 | Button DOWN | In | Internal pull-up (GPIO14 pulses at boot, harmless for an input) |
| 16 | Button OK | In | Internal pull-up |
| 35 | Water-level float (optional) | In | External 10k pull-up (no internal pull-ups on 34-39) |
| 34 | Fan tach (reserved, later) | In | External pull-up |
| EN | Reset line | In | Driven by watchdog supervisor /RESET |

Free: 36, 39 (ADC, input only), 5, 12, 15 (strapping, avoid unless required).

All output drivers must use pull-downs and active-high logic. Avoid active-low relay modules: a floating GPIO at boot would energise them.

## 5. Fail-safe states

Principle: loss of control means humidity and heat actuators OFF, air circulating, and the compressor handed back to the fridge's own thermostat (food safety first, temperature cannot run away warm).

The watchdog supervisor (WDI from GPIO23) pulls the output stage enable low and resets the ESP32 if no heartbeat arrives within ~1.6 s.

| Output | Normal | Boot (before firmware) | Crash / watchdog trip | 12 V or controller power loss |
|---|---|---|---|---|
| K1 compressor | Coil on = compressor off. Coil off = compressor runs, via the fridge thermostat and a 5 min hardware delay | Coil off (pull-down): compressor allowed, after hardware delay | Coil off: compressor under fridge thermostat only (cabinet cools to the thermostat setting) | Coil off: same as crash |
| Mains power returns | n/a | Compressor starts only after the 5 min on-delay | n/a | Compressor starts only after the 5 min on-delay |
| K3 heater | On/off by firmware | Off | Off | Off |
| Humidifier | On/off | Off | Off | Off |
| Fresh-air fan | Timed | Off | Off | Off |
| Circulation fan | PWM 30-100 % | Full speed (PWM line pulled up) | Full speed | Off (no power) |
| Buzzer | Alarms | Short chirp | On, driven by watchdog fault output | Off |

Firmware rules matching this: after boot, enforce min-off 5 min and min-on 2 min on K1 (the hardware timer adds delay on every restart, so firmware must treat "commanded on" as "running only after 5 min"); keep hard-coded limits; on sensor fault or both SHT disagreeing, stop humidifier/heater and release K1.

Worst case with a dead controller: the cabinet cools to the fridge thermostat setting (likely 4-8 degC) with no humidity control. This ruins the cure profile but keeps the meat cold, and no alarm sounds if the whole box is dead. See open decisions.

## 6. Open decisions for the owner

1. **Compressor fail-safe polarity.** This design fails to "fridge thermostat runs the compressor" (K1 via NC). The alternative is fail-to-off (NO contact), which risks the meat warming for days. Confirm.
2. **Fridge thermostat position.** Keep it in series at a medium setting (free backstop, but may fight the controller and frost the evaporator) or bypass it.
3. **RTC in Phase 1.** An offline ESP32 has no real time of day; logs would carry uptime only. Add a DS3231 (2-4 EUR, I2C 0x68) now or wait until Wi-Fi/NTP.
4. **Humidifier voltage.** 12 V assumed; many fogger modules are 24 V. A 24 V part needs a second PSU.
5. **RCD.** Does the outlet already have a 30 mA RCD? Otherwise buy the PRCD (20 EUR).
6. **Heater.** Include only if the room is below ~10 degC; otherwise skip K3, heater and (if you like) the KSD301.
7. **SHT31 vs SHT41.** SHT31 chosen because two fit on one I2C bus without a mux.
8. **Donor fridge type.** Frost-free vs manual defrost affects the defrost heater and drying (see 02 section 1).
