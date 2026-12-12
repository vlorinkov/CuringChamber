# Phase 1 Bill of Materials (standalone, offline)

Consolidated and de-duplicated from `brainstorm/01-controller-and-sensors.md` and `brainstorm/02-actuators-and-fridge.md`, with the design in [wiring.md](wiring.md). Prices are rough EUR (EU, 2024-25, hobby quantities). Model names are suggestions: verify ratings and availability before ordering.

Not included: the donor fridge/freezer (0-100 EUR, see 02 section 1 checklist).

## 1. Phase 1 parts

C = crucial, O = optional.

### Controller and low-voltage electronics

| # | Part | Suggested model / spec | Qty | Purpose | EUR | C/O |
|---|---|---|---|---|---|---|
| 1 | Microcontroller | ESP32-DevKitC V4 (ESP32-WROOM-32E, not WROVER: GPIO16/17 are used) | 1 | Control loop, UI, offline operation | 7 | C |
| 2 | Temp/RH sensor | SHT31 breakout (GY-SHT31-D), one on 0x44, one on 0x45 | 2 | Control input and cross-check | 8 | C |
| 3 | Temp probe | DS18B20 waterproof, stainless sleeve, 2 m cable | 1 | Evaporator/wall temperature, independent channel | 3 | C |
| 4 | Display | 0.96" SSD1306 OLED, I2C | 1 | Local UI | 4 | C |
| 5 | Buttons | 3x 12 mm tactile or panel-mount push buttons | 3 | Local UI (up / down / ok) | 3 | C |
| 6 | Door switch | Surface-mount magnetic reed door contact (NC type) | 1 | Door-open detection | 2 | C |
| 7 | Buzzer + status LED | Active 5 V buzzer, 3 mm/5 mm LED + resistor | 1+1 | Local alarm | 2 | C |
| 8 | Output drivers | 3x logic-level N-MOSFET (IRLZ44N or AO3400), 1N4007 flyback diodes, gate resistors and 100k pull-downs | 1 set | Switch relay coils, humidifier, fresh-air fan | 4 | C |
| 9 | External watchdog | TPS3823-33 or STWD100 supervisor IC | 1 | Forces safe state if firmware hangs | 2 | C |
| 10 | Prototyping and passives | Perfboard, 4.7k pull-ups, caps, screw terminals, JST connectors, headers | 1 set | Carrier board | 8 | C |
| 11 | Buck converter | Pololu D24V10F5 (or MP1584EN module set to 5 V) | 1 | 12 V to 5 V for ESP32, OLED, buzzer | 4 | C |
| 12 | 12 V PSU | Mean Well IRM-30-12 (12 V, 2.5 A, enclosed, 230 V in) | 1 | Fans, humidifier, relay coils | 12 | C |

### Mains side and protection

| # | Part | Suggested model / spec | Qty | Purpose | EUR | C/O |
|---|---|---|---|---|---|---|
| 13 | Compressor relay K1 | Finder 40.61 (SPDT, 16 A, 12 V coil) + DIN/PCB socket | 1 | Gates compressor supply (counted once, see section 3) | 8 | C |
| 14 | Compressor restart timer | DIN on-delay timer relay, 230 V, 0.1 s-10 min, contact >= 8 A (Finder 80.01 series or equivalent) | 1 | Hardware 5 min min-off | 18 | C |
| 15 | RCD | Portable PRCD plug, 30 mA, Schuko (skip if the circuit already has a 30 mA RCD/RCBO) | 1 | Shock protection upstream of everything | 20 | C |
| 16 | Fuse holders + fuses | 2x shrouded panel 5x20 fuse holder; 5 A slow-blow (main), 1 A slow-blow (PSU branch), spares | 1 set | Short-circuit/overload protection | 5 | C |
| 17 | Mains inlet cable | H05VV-F 3x1.0 mm2, 2 m, Schuko plug | 1 | Pre-made plug, no exposed terminals | 6 | C |
| 18 | Fridge outlet | IP44 panel-mount Schuko socket (or inline coupler) | 1 | Fridge plugs in here | 5 | C |
| 19 | Enclosure | IP65 ABS/PC box ~190x140x70 mm, tool-opened lid, DIN rail | 1 | Houses mains + electronics, outside the cabinet | 15 | C |
| 20 | Cable glands | M16/M20 assortment with strain relief | 1 set | Cable entries | 4 | C |
| 21 | Terminals, wire, ferrules | WAGO 221 lever nuts, PE terminal, 1.0 mm2 mains wire, 0.5 mm2 low-voltage wire, ferrules | 1 set | Wiring | 12 | C |
| 22 | Over-temp cutoff | KSD301 bimetal, NC, auto-reset, ~25-30 degC, 10 A / 250 V | 1 | Independent heater cutoff | 3 | C |

### Cabinet actuators and fittings

| # | Part | Suggested model / spec | Qty | Purpose | EUR | C/O |
|---|---|---|---|---|---|---|
| 23 | Humidifier | 12 V ultrasonic mist maker module with float (single disc) | 1 | Humidify | 10 | C |
| 24 | Water reservoir | Food-safe tub with lid + 5 L distilled water | 1 | Humidifier supply (distilled only) | 4 | C |
| 25 | Circulation fan | Arctic P12 PWM PST (120 mm, 12 V, 4-pin) | 1 | Continuous gentle air movement | 7 | C |
| 26 | Fresh-air fan | Arctic P8 PWM (80 mm, 12 V, 4-pin) | 1 | Timed fresh-air exchange | 6 | C |
| 27 | Air path parts | PVC sleeve/grommets, foam or HEPA filter, back-flow flap, food-safe silicone | 1 set | Filtered intake, sealed penetrations | 15 | C |
| 28 | Stainless fittings | 304 rods, S-hooks, wire shelf | 1 set | Hanging rack | 20 | C |
| 29 | Drip trays | Stainless/plastic trays with lip | 2 | Condensate and humidifier spills | 8 | C |
| 30 | Calibration salts | NaCl (75 %) and MgCl2 (33 %) test kit | 1 | Sensor calibration | 5 | C |
| 31 | Heater | 25-50 W heat mat or PTC heater | 1 | Only for cold rooms (ambient < ~10 degC) | 12 | O |
| 32 | Heater relay K3 | Finder 40.61 (same as K1) + socket | 1 | Switch heater | 5 | O |
| 33 | Water-level sensor | Float switch, low-voltage | 1 | Empty-tank alarm | 3 | O |
| 34 | Energy meter plug | Smart plug with kWh logging (on the inlet side) | 1 | Logs power use | 10 | O |

### De-duplicated total (Phase 1)

| | EUR |
|---|---|
| Controller and low-voltage (#1-12) | 59 |
| Mains and protection (#13-22) | 96 |
| Actuators and fittings, crucial (#23-30) | 75 |
| **Crucial total** | **230** |
| Optional (#31-34) | 30 |
| **Total with all optional** | **260** |

Crucial total is about 230 EUR. It is higher than 01's "105-120 EUR" because 01 left out the fresh-air hardware, fittings, compressor timer and over-temp cutoff, and neither doc priced passives, the watchdog or fuses. If the circuit already has a 30 mA RCD, subtract 20 EUR. A cheaper variant (skip the on-delay timer, rely on firmware only) saves 18 EUR but loses the crash-proof compressor protection: not recommended.

## 2. Later-phase parts (not in the Phase 1 total)

| Part | Suggested model | EUR | Phase | Notes |
|---|---|---|---|---|
| Load cell + amplifier | 1 kg or 5 kg bar cell + NAU7802 (I2C) or HX711 | 10-25 | 2 | Weight-loss tracking. Reserve I2C or two spare GPIO. |
| Real-time clock | DS3231 module (I2C) | 2-4 | 1-2 | See open decisions in wiring.md: offline log timestamps |
| UPS / battery backup | 12 V small SLA/Li-ion backup for controller only | 10-25 | 2-3 | Not for the compressor |
| CO2 sensor | SCD41 | 20-35 | 3 | Tunes fresh-air cycles |
| Ambient DS18B20 | Second waterproof probe on the same 1-Wire bus | 3 | 2 | |
| Flash/microSD logging | microSD module | 3-5 | 2 | |
| Separate dehumidifier | Peltier or desiccant unit | 20-40 | 2-3 | Only if the compressor does not dry enough |
| Pi Zero 2 W gateway | Pi Zero 2 W + PSU + SD | 25-35 | 3 | API / AI front-end; ESP32 keeps owning safety |
| Fan tach / current sensing | Use P12/P8 tach wire (GPIO34 reserved) | 2-5 | 3 | |
| UV-C lamp + interlock | 254 nm lamp | 10-25 | 3+ | Hazard, skip unless needed |

## 3. Overlaps removed

| Item | In 01 | In 02 | Counted as |
|---|---|---|---|
| Compressor relay | "Relay module 2-4 ch" (6) | "Compressor switch" (8-25) | One K1 (8). A cheap 10 A relay board is not used, since 02 says compressor needs >= 16 A. |
| Compressor restart delay | Firmware only | HW or FW (0-15) | One hardware timer (18) plus firmware |
| Fans | "2 fans + MOSFET" (8) | Circulation (5-12), fresh-air (10-25), PWM MOSFET (3-8) | Two fans (13) + air path parts (15) + MOSFETs in #8 |
| Humidifier | 12 | Mist maker + container (6-20) | One module (10) + container (4) |
| PSUs | "5 V + 12 V PSUs" (15) | n/a | One 12 V PSU + buck (16): the second PSU is dropped |
| Enclosure, fuse, mains cable, RCD | 25 + 10-20 | 15-40 | Single set, #15-21 |
| Backup/over-temp thermostat | "mechanical thermostat" (10-15) | "over-temp cut-off" (3-8) | One KSD301 (3). The fridge's own thermostat stays in series for free. |
| Door switch | 2 | 3-8 with LED | One reed switch (2) |
| Buzzer/LED | 1-2 (2) | n/a | One set (2) |
