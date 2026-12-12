# 01 – Controller and Sensors

Scope: hardware brainstorm for a fridge/freezer-based curing cabinet (10–15 °C, 70–85 % RH, gentle air exchange). Phase 1 = standalone, no network. Later = Wi-Fi, API, AI-agent control. Prices are rough EUR (2024-25, hobby quantities).

## 1. Controller options

| Option | Cost | Ease | Wi-Fi later | 24/7 reliability | Notes |
|---|---|---|---|---|---|
| **ESP32 (DevKitC / ESP32-S3)** | 5–10 | Good (Arduino/PlatformIO, ESP-IDF, or ESPHome/MicroPython) | Built in (Wi-Fi + BLE) | High: no OS, no SD card, fast boot, HW watchdog | Runs control loop from flash/NVS, so it works fully offline. OTA updates. 3.3 V logic, plenty of GPIO, I2C/SPI/ADC. Needs care with Wi-Fi brownout and clean power. |
| Raspberry Pi Zero 2 W | 20–25 (+SD, PSU ≈ 35 total) | Easy (Linux, Python) | Built in | Medium: SD corruption on power loss, OS updates, boot time 20–40 s | Great for later API/AI/logging, overkill for a control loop. Use read-only root or high-endurance SD if used. |
| Raspberry Pi 4 / 5 | 45–80 | Easy | Built in | Medium, same SD issues, more heat/power | Overkill. Only if you want a local touchscreen UI plus server in one box. |
| STM32 (Blue Pill / Nucleo) | 3–15 | Harder (HAL/CubeIDE, fewer ready libs) | None (add ESP-AT module) | Very high | Rock-solid but poor ecosystem ROI here. Skip unless you already know it. |
| Arduino Uno/Nano (AVR) | 5–25 | Very easy, tons of examples | None (needs shield or ESP bridge) | High | Low RAM/flash, no Wi-Fi. Fine for phase 1 only, then a dead end. |
| Inkbird ITC-608T / ITC-1000F + humidity controller (e.g. IHC-200) | 35–60 for both | Plug and play | None (Wi-Fi variants such as ITC-308 Wi-Fi are cloud-only, no open API) | High, but sensors are mediocre (NTC and cheap capacitive) | Fallback / bridge solution. Hysteresis only, no weight tracking, no logging, not agent-controllable. |

### Recommendation

**ESP32 as the single controller, for all phases.**
- Phase 1: control loop (PID/hysteresis with min on/off times) runs on the ESP32, with settings stored in NVS and a local UI (small OLED/TFT plus 3 buttons or an encoder). No network is needed.
- Later: the same board gets Wi-Fi, mDNS, a small HTTP/MQTT API and OTA. No re-hardware.
- Keep an escape hatch: the Pi Zero 2 W can later act as an optional gateway/logger/AI-facing API server over MQTT or HTTP, with the ESP32 still owning safety and control. Never make the Pi the only thing keeping the fridge running.
- Build in a hardware or task watchdog and a "safe state" (relays off, no compressor short cycle) after a crash or sensor loss.
- Fallback: if the build stalls, a pair of Inkbird controllers (~40–60 €) gives a working cabinet in an evening. Mount the real sensors anyway for logging.

## 2. Sensors

### Temperature and humidity

| Sensor | Accuracy (typ.) | High-RH behaviour / drift | Cost | Verdict |
|---|---|---|---|---|
| **SHT31 / SHT35 (Sensirion)** | ±2 % RH, ±0.3 °C | Good. Has an on-chip heater to drive off condensation. Drift <0.25 %RH/yr. | 3–8 (module) | **Best default.** I2C 0x44/0x45. |
| **SHT41 / SHT45** | ±1.8 % / ±1 % RH, ±0.2 °C | Better, with PTFE membrane options. Heater too. | 4–10 | Great modern choice. Only 1 fixed I2C address (SHT4x), so use a mux or a second bus for redundancy. |
| BME280 | ±3 % RH, ±1 °C | OK, but at sustained high RH it drifts and reads high. Self-heating skews temp. Has pressure (useless here). | 2–5 | Acceptable. Less good than SHT. |
| DHT22 / AM2302 | ±2–5 % RH, ±0.5 °C | Poor: slow, drifts and fails at long periods of >80 % RH, flaky timing protocol. | 3–5 | Avoid for the main control sensor. |
| DS18B20 (waterproof probe) | ±0.5 °C | Immune to humidity. Temperature only. | 2–4 | Good for the compressor/evaporator and a safe independent temperature channel. |

Practical points:
- A curing cabinet sits at the damp end of the sensor range for months. Expect cheap sensors to drift, so **cross-check two sensors** and calibrate against a salt test (saturated NaCl ≈ 75 % RH, MgCl₂ ≈ 33 % RH, ~€5 in total).
- Keep sensor boards off the fridge walls and out of dripping condensate. Use a short breakout on a cable, in a vented 3D-printed or perforated shield. Keep sensors away from the humidifier mist outlet.
- Keep I2C cables short (<50 cm) or use a lower bus speed, and add pull-ups. For longer runs use an I2C extender or an SHT3x on its own wire pair.
- Don't use the SHT heater continuously (it distorts temp readings). Pulse it occasionally to clear condensation.

### Placement and redundancy

| Sensor | Location | Purpose |
|---|---|---|
| SHT3x/4x #1 | Mid-height, near the product, out of direct airflow from the fan | Control input |
| SHT3x/4x #2 (different I2C address or second bus) | Opposite side / near the air return | Cross-check and fault detection. Alarm if the readings differ by >5 %RH or >1.5 °C |
| DS18B20 | Near the evaporator plate or fridge wall | Frost/over-cooling protection |
| DS18B20 (optional) | Outside the cabinet | Ambient compensation and diagnostics |

Control logic should use average or the healthy sensor, and drop to a safe state (stop humidifier/dehumidifier, keep the fridge in a loose temperature band) if both fail.

### Optional sensors

| Sensor | What for | Cost | Notes |
|---|---|---|---|
| Load cell + HX711 | Track weight loss (target ~30–40 % loss) per product | 5–15 per 1 kg or 5 kg cell + 2 for HX711 | A shelf on one load cell (or 4 bar cells in a bridge) can track a single batch. Per-piece tracking = one cell per hanger. Temperature drift and humidity affect cells: use a stable mount, tare, calibrate with known weights, log at low rate (e.g. hourly average). HX711 is noisy and its 80 Hz mode is useless. Use 10 Hz and average. Consider the NAU7802 as an I2C alternative. |
| Door switch (reed or microswitch) | Detects door open: pause the fan/humidifier, log events, alarm if open >N min | 1–3 | Cheap, high value. |
| CO2 (SCD40/SCD41, MH-Z19) | Gauge air exchange, check ventilation | 15–35 | Nice for tuning fresh-air cycles. SCD4x also reads T/RH but has a worse RH at high humidity than the SHT. Not needed for Phase 1. |
| VOC/air quality (SGP40, BME680) | Detect spoilage smells | 8–20 | Mostly gimmick, as the signal is hard to interpret. |
| Water-level / leak sensor | Humidifier tank empty, drip tray overflow | 1–3 | Useful for unattended safety. |
| Fan tachometer or current sense | Detect stalled fans | 2–5 | Nice. |

## 3. Power, switching and safety

### What needs switching
- Fridge compressor (mains, typically 80–200 W, inductive start load). **Enforce 3–5 min minimum off-time** (compressor protection) and a minimum on-time.
- Humidifier (ultrasonic mister, usually 12–24 V DC or a mains unit) and dehumidifier (small Peltier unit, or use the fridge itself as the dehumidifier and a mains dehumidifier only if necessary).
- Air-circulation/exchange fan(s): 12 V DC computer fans, PWM or on/off, plus an optional exhaust fan.
- Optional heater (a small 25–50 W heater or heat mat) for cold rooms. Optional LED light.

### Relays vs SSRs

| | Mechanical relay module | SSR |
|---|---|---|
| Cost | 2–10 € (1–4 ch.) | 4–12 € each (quality ones) |
| Best for | Compressor, big inductive loads, low duty cycle switching | Heater, fast switching/PWM-like loads |
| Pros | Cheap, no heat sink, isolated, handles inrush | Silent, no contact wear, fast |
| Cons | Click noise, contact wear (rated ~100k cycles), cheap boards are flimsy and 3.3 V compatibility varies | Leakage current, heat sink needed above ~2 A, cheap Fotek-type clones are known to fail short (stuck ON). Not for the compressor unless it is properly rated |

**Recommendation:** Use a reputable 250 V / 10 A relay (opto-isolated module with a 3.3 V-compatible input, or a Songle/Omron-style relay with its own transistor driver and flyback diode). For the compressor, mechanical relay with software min-off timers. Use SSRs (genuine, e.g. Omron/Crydom, or proper zero-cross) only for resistive loads like a heater. Keep humidifier/fans on DC via MOSFETs or small relays where possible, which keeps mains exposure minimal.

### Mains safety (non-negotiable)
- Keep the mains part separate from the low-voltage electronics. Use a **pre-made mains cable with a plug** and an **IP-rated enclosure**, and don't expose any mains terminal.
- Fuse (e.g. 5 A slow-blow for ~1 kW total) on the live side, and a **RCD/GFCI-protected socket** upstream (the cabinet is damp). Earth the metal parts.
- Prefer an **off-the-shelf mains outlet box or "smart plug" style socket** as the switched output (a pre-built "relay box" with a plug and socket), so that no DIY mains wiring is needed. If wiring DIY, use properly rated wire, ferrules, strain relief and a lid you need a tool to open.
- Mount the electronics **outside** the cabinet, above water level, with only low-voltage sensor leads and 12 V lines entering it via a grommet. Drip loops on all cables.
- Do not rely on software for safety. Add a **mechanical thermostat in series with the compressor (or keep the original fridge thermostat as a hard backstop)** if feasible.
- If you are not comfortable with mains work, use a ready-made switched power strip or a relay box (Shelly/Sonoff-style) and drive it from the control stack. Ask a qualified electrician.

### Power supply
| Item | Spec | Cost |
|---|---|---|
| 5 V supply for ESP32 | Quality 5 V 2 A (HLK-PM01 module or a branded USB charger) | 4–10 |
| 12 V supply for fans/humidifier | 12 V 2–5 A DIN-rail or enclosed (Mean Well) | 10–20 |
| Buck converter 12 V → 5 V | Optional, instead of a second supply (LM2596/MP1584, or better a Pololu-style) | 2–5 |
| UPS / supercap / battery | Optional: keeps the controller alive during a blackout, and logs power loss | 10–25 |

### Enclosure
- ABS/polycarbonate junction box, IP54+ (~10–20 €) outside the cabinet, with cable glands (~3 €). Optional DIN rail and terminal blocks (~10 €).
- Use stainless or plastic fittings inside the cabinet (cured meat + salt + humidity corrodes everything). Food-safe plastics (PETG/PP) for anything touching air near the product, and conformal coat or protect any sensor board that must live inside.

## 4. Priorities and budget

### Must-have for Phase 1 (standalone)

| Item | Qty | Approx. € |
|---|---|---|
| ESP32 dev board | 1 | 7 |
| SHT31 or SHT41 breakout | 2 | 8 |
| DS18B20 waterproof probe | 1 | 3 |
| Relay module / 250 V 10 A relays (compressor, humidifier, fan) | 2–4 ch. | 6 |
| Ultrasonic humidifier (12–24 V) or small mains unit | 1 | 12 |
| 12 V fans (circulation + exchange) + MOSFET driver | 2 | 8 |
| Small OLED/TFT display + 3 buttons/encoder | 1 | 8 |
| Door reed switch | 1 | 2 |
| 5 V + 12 V PSUs | 1–2 | 15 |
| Enclosure, glands, terminals, fuse, wire, mains cable | – | 25 |
| Mains-rated plug/socket + RCD outlet (if not already present) | – | 10–20 |
| **Total** | | **≈ 105–120** |

Plus the fridge/freezer (free to ~80 € second hand) and a mechanical/backup thermostat (~10–15 €). The firmware needs: min compressor times, sensor-fault safe mode, watchdog, persisted settings, and local alarm (buzzer / LED).

### Nice-to-have (later)

| Item | Approx. € | Phase |
|---|---|---|
| Load cell(s) + HX711/NAU7802 (weight tracking) | 10–25 | 2 |
| Second DS18B20 (ambient) | 3 | 2 |
| Buzzer, status LEDs | 2 | 1–2 |
| Water-level sensor for the humidifier tank | 2–5 | 2 |
| Real-time clock (DS3231) so offline logs have timestamps | 2–4 | 1–2 |
| microSD or flash-based logging | 3–5 | 2 |
| UPS / battery backup | 10–25 | 2–3 |
| SCD41 CO2 sensor | 20–35 | 3 |
| Pi Zero 2 W gateway (API/logging/AI front-end) | 25–35 | 3 |
| Fan tach / current sensing | 2–5 | 3 |
| Separate dehumidifier (Peltier or desiccant) | 20–40 | 2–3 |

### Quick take
Build around a **single ESP32 + 2× SHT3x/4x + DS18B20 + a decent mechanical relay for the compressor**, with a door switch and a local display. That's about €100–120 and carries straight into the Wi-Fi/API milestone. Add load cells next as the first upgrade. Keep a €40 Inkbird setup as a bailout.
