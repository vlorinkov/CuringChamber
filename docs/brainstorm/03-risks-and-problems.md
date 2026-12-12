# 03 - Risks and Problems

Target: ~10-15 C, ~70-85% RH, gentle air exchange, fridge/freezer-based cabinet.
Each item: **Cause -> Symptom -> Mitigation**.

## Top 5 risks (ranked)

| # | Risk | Why it ranks here |
|---|------|-------------------|
| 1 | Food-safety failure (botulism/listeria, bad cure, no alarms) | Harm to people; silent until too late |
| 2 | Mains/water electrical hazard and unsafe relay failure states | Fire/shock; humidifier + 230/120 V in a damp box |
| 3 | Humidity/temperature control-loop conflict (oscillation, short-cycling) | Most common day-to-day failure; ruins batches and compressors |
| 4 | Humidity extremes: case hardening, bad mold, condensation | Directly ruins product; often caused by #3 |
| 5 | Sensor drift/saturation at high RH (and silent sensor failure) | Controller acts on wrong data; masks every other problem |

Runners-up: power-outage recovery, SD-card wear, mineral buildup, unsafe remote commands (milestone 2).

## 1. Control-loop conflicts

- **Cooling vs humidifier fight.** Cause: evaporator coil condenses water, drying air; humidifier then re-wets it. Symptom: RH sawtooth, both actuators running constantly, high energy use. Mitigation: use RH deadband (e.g. +/-3%), minimum on/off times, a priority rule (temperature first, humidify only when compressor is off or after a delay), and dehumidify by cooling only when RH is above the upper limit.
- **Compressor short-cycling.** Cause: tight setpoint, small thermal mass. Symptom: premature compressor/relay failure, hum/clicks. Mitigation: enforce min off time >= 3-5 min and min on time >= 2 min in firmware (hard-coded, not configurable above safe limits); wide hysteresis (~1-1.5 C); add thermal mass (water bottles) so cycling is slower.
- **Thermal lag / overshoot.** Cause: sensor in wrong place, slow air/product. Symptom: swings beyond hysteresis. Mitigation: sensor at product height away from the coil and door; small circulation fan; consider a probe in a water-filled jar for smoothed temp; avoid aggressive PID, use simple hysteresis with timers.
- **Temperature/humidity coupling.** Cause: RH changes with temperature even at constant moisture. Symptom: RH jumps whenever the compressor runs. Mitigation: control on RH with slow filtering, log both, and rate-limit actuator changes.
- **Fridge's own thermostat.** Cause: built-in thermostat/defrost heater interferes. Mitigation: bypass the internal thermostat (set to max cold) and switch the compressor externally; disable or manage defrost-timer on frost-free units (prefer a manual-defrost fridge).

## 2. Humidity extremes

- **Condensation / dripping.** Cause: surfaces colder than dew point, over-humidifying. Symptom: wet walls, dripping on product, bad mold. Mitigation: do not exceed ~85% RH setpoint, ventilate in short bursts, drain/wick condensate, keep product from touching walls.
- **Mold.** Good: thin, dry, white powdery Penicillium (nalgiovense) is normal/desirable; can inoculate. Bad: green, black, fuzzy, slimy, or smelly growth. Mitigation: wipe with vinegar/salt-water, keep airflow, avoid stagnant corners; discard slimy or off-smelling product.
- **Case hardening.** Cause: RH too low (<~65%) or too much airflow early, so the surface dries faster than the interior. Symptom: hard dry shell, soft/moist core, uneven weight loss. Mitigation: higher RH early (~80-85%), lower airflow, then reduce; track weight loss rate (~0.5-1%/day early, cap about 1%/day) rather than only RH.
- **Stale air / CO2 / ammonia.** Mitigation: periodic fresh-air exchange with a fan and a duct, scheduled and sensor-gated.

## 3. Electrical and safety

- **Mains wiring.** Cause: DIY relays and splices in a damp environment. Mitigation: mains side in an enclosed, grounded box outside the humid cabinet, fused, RCD/GFCI-protected outlet, strain relief, proper rated relay/SSR for compressor inrush (inductive load), use certified plug-in outlet modules where possible. Low-voltage (5-12 V) only inside the cabinet. If unsure, have an electrician check.
- **Water near electronics.** Mitigation: ultrasonic fogger/humidifier reservoir outside or below, drip loops, conformal-coat or enclose boards, no sockets inside the cabinet.
- **Relay failure states.** Welded contacts or a crashed MCU can leave the compressor, heater, or humidifier on. Mitigation: wire so loss of control power means the safe state (humidifier and heater off; compressor on a normally-on-with-limits or thermostat-backed path), hardware watchdog on the MCU, independent hardware over-temp/low-temp cut-off (cheap mechanical thermostat in series with any heater), no heater at all if avoidable.
- **Power outage recovery.** Symptom: restart with wrong state, compressor restarts instantly (damage). Mitigation: boot into a safe state, enforce the compressor delay after boot, persist state/batch info to flash, log the outage duration and flag it if the cabinet exceeded safe temperatures.

## 4. Food safety

- **Botulism / Listeria / Salmonella.** Cause: insufficient cure, wrong salt, drying too slowly, temperature too warm. Mitigation: use a tested recipe, weigh meat and salt precisely, use curing salt (Cure #2 / nitrite for long cures) at the recommended percentage, keep the cabinet cold and clean, source fresh meat.
- **Water activity / pH / weight loss.** Safe dry-cured products typically target ~30-40% weight loss (aw below ~0.90; many aim for 0.85-0.88) and pH <5.3 for fermented salami. Mitigation: weigh and record each piece (scale) regularly; the pH of a fermented sausage should fall in the first days (fermentation at warm temps ~20-24 C is a separate phase, so the fridge may need a warm-mode feature or a separate setup).
- **Alarms and logging.** Log temperature, RH, actuator events, and door open events. Alarm (buzzer/LED, later push) on: temp > ~18 C for hours, temp < 0 C, RH > 90% or < 60%, sensor failure, sensors that disagree, long power loss. A reminder that the software is not a food-safety guarantee; user judgement and a tested recipe remain required.

## 5. Hardware longevity

- **Corrosion** (salty humid air): conformal coat, stainless/plastic fixtures, gold/sealed connectors, keep the MCU board outside the cabinet with a cable through a sealed gland.
- **Sensor fouling and drift:** cheap DHT22 drifts and saturates at high RH; prefer SHT3x/SHT4x or BME280 with a replaceable/ heated option, keep sensors away from the mist, cross-check two sensors, and recalibrate with a salt test (75.5% RH, saturated NaCl).
- **SD card wear (Raspberry Pi):** corruption on outage. Use a read-only root, logs to RAM with periodic flush, or an industrial card/SSD; or use an ESP32 with flash/LittleFS and a Pi only for the app later.
- **Mineral buildup** in ultrasonic humidifier/fans: use distilled/demineralized water, clean regularly, wicking/ evaporative humidifier alternative, monitor reservoir level.
- **Fan failure:** monitor via RPM/current or temperature delta; stale air is a mold risk.

## 6. Future Wi-Fi / AI agent milestone

- **Unsafe commands.** An agent or network user must never be able to set unsafe values or directly toggle actuators. Mitigation: an on-device safety layer (clamped setpoints, e.g. 8-18 C and 60-90% RH, rate-limited changes, compressor timers) which sits below the API and cannot be overridden remotely; API exposes setpoints and profiles only, not relays; schema validation; audit log of every change; a physical or local confirmation for wide changes.
- **Offline-first.** The cabinet must work indefinitely with no network, with local control and alarms; cloud/AI is optional, and loss of connectivity must not change the control behavior. Network features must not block the control loop (separate task/core).
- **Security.** Local-network only by default, auth tokens, no open ports to the internet, signed OTA updates, and a way to roll back.
- **Stale or hostile data.** Treat agent advice as suggestions; validate with sensor sanity checks; keep a "revert to last-known-good profile" button.
