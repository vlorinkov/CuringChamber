# 02 – Actuators and the Fridge

Target: ~10–15 °C, 70–85 % RH (ramp ~90 % → 75 %), gentle air exchange. Hardware only; sensing/controller choice is covered elsewhere.

## 1. Donor unit

| Type | Pros | Cons |
|---|---|---|
| **Upright fridge (no/small freezer)** | Easy hanging, shelves/rails fit, door gasket good, usually cheap/free | Cold air is dumped when door opens (minor); the evaporator is often hidden behind a plate |
| **Chest freezer** | Best insulation, tight, cheap, cold air stays in; huge capacity | Top-loading makes hanging awkward (needs a rail frame, or convert to front-opening); needs a controller to run warm (a freezer thermostat is useless here, so the controller is mandatory anyway) |
| **Wine cooler (compressor)** | Already runs 5–18 °C, often has a fan and a wood shelf, looks nice | Small; many are **thermoelectric (Peltier)**, which are weak in warm rooms and bad at dehumidifying. Choose a compressor model |
| Mini-bar / absorption | – | Avoid: weak, with poor control |

**Recommendation:** an upright fridge-only unit (150–250 L), or a chest freezer if you value insulation more than convenience.

**Donor checklist**
- Compressor runs and cycles properly (listen, feel the evaporator get cold). Ask whether it was working when it was removed.
- Door gasket seals (a paper strip should hold), the interior has no rust or mould, and there is no smell (smell is hard to remove).
- Plastic liner is intact, with no cracked, yellowed or sticky coating. Ideally it is smooth and wipeable.
- Plain **R600a or R290** unit (common in EU, flammable in small amounts, so **do not puncture the evaporator or lines**).
- Mechanical thermostat (simple) vs electronic board (harder to bypass). Mechanical is preferred.
- Wattage on the plate: 80–150 W is typical, and 230 V mains means **proper enclosure, fuse and RCD**.

**Frost-free vs manual defrost**
- **Frost-free (fan-forced, heated defrost):** dries the air aggressively (bad: it fights the humidifier), the defrost heater cycles automatically (it heats the cabinet and its timer can't be controlled), and it uses an internal fan. Usable but not ideal. If the defrost timer/heater can be disabled, it is OK.
- **Manual defrost / direct-cool (static evaporator in the wall or a plate):** **preferred**. It is gentler on humidity and simpler, but it frosts and drips. Defrost occasionally or put the compressor on a drain/pan. A fridge-only unit often has an evaporator that ices over in a humid cabinet, so keep the evaporator temp above ~1–2 °C by holding the cabinet setpoint no lower than 10 °C. Water drains out the back.
- Both types dehumidify while the compressor runs, because cold coil surfaces condense moisture. This is effectively your dehumidifier.

## 2. Temperature control

- **Method:** **leave the thermostat alone or bypass it, and switch the compressor's mains supply with a relay**: the controller gates 230 V to the fridge plug. The fridge's own thermostat is set to its warmest-but-still-cold (or jumpered out if the controller is the single authority). Leaving it in series is a free fail-safe (it can't get colder than the thermostat allows), but if it is set too cold it will fight you. A good compromise: leave it in series at a medium setting.
- **Switch:** a **solid-state relay (SSR, zero-cross, 25 A) with a heatsink** or a **mechanical relay module/contactor** (≥10 A inductive load, e.g. a Finder or Omron relay). Compressors are inductive loads with high inrush; prefer a mechanical relay rated for motors, or an oversized SSR. A cheap 10 A relay board can weld contacts, so choose something rated ≥16 A.
- **Compressor protection (important):** a compressor must not restart under head pressure, so enforce **min OFF time 3–5 min** (usually 5), **min ON time ~2 min**, and no restart after a power loss until the delay elapses. Implement it in firmware **and** ideally hardwire a delay (e.g. a plug-in time-delay relay) so a firmware crash cannot cycle it. Use hysteresis of about ±1 °C (±0.5 °C once stable).
- **Heater (needed in a cold garage/cellar, below ~10 °C ambient, and for dehumidify-and-reheat):** a **25–60 W** heat source, e.g. a reptile heat mat, a small ceramic heater with fan, or a 25 W bulb/PTC heater. Switch with a second relay or an SSR. Keep it away from plastic and food, and use a thermal fuse or a separate cut-off thermostat. A cabinet running in a warm room rarely needs it. Dehumidify-and-reheat is only needed when the compressor over-dries or overcools the cabinet while you still want less RH; a heater can offset the chill and slow the cooling.
- **Safety:** a hardware over-temperature cut-off (a cheap bimetal/thermostat in series with the heater) must exist independently of the software.

## 3. Humidity control

- **Humidify:** an **ultrasonic mist maker/fogger** (a 24 V disc module with a float, ~5–10 EUR, quite common) in a water container outside or inside the cabinet, with the mist piped in via a short tube/duct. Use **distilled/demineralised water** to avoid white dust and a scaled disc. Alternatives: a small **evaporative wick humidifier** (fan plus wet wick, slower, quieter, less mess, no mist droplets landing on meat), or a reptile/cool-mist unit. The ultrasonic mist should **never be aimed at the meat**. Clean it regularly, since it is a bacterial risk. It is an on/off relay (or a 5/12/24 V MOSFET).
- **Dehumidify:**
  1. **Compressor itself** (free, main method). Cold coil condensation.
  2. **Peltier dehumidifier** (a small desiccant-free 20–40 W unit, e.g. a "mini dehumidifier", ~20–40 EUR): quiet and small, but low capacity and only suitable for small cabinets, and it must drain.
  3. **Desiccant / rechargeable silica / Dry-Z-Air:** passive, needs recharging, not recommended as primary.
  4. **Fresh-air exchange** with drier room air (see below).
  5. **Salt trays** (saturated NaCl solution holds ~75 % RH; MgCl2 ~33 %; KCl ~85 %): a passive stabiliser, not a controller. A tray of saturated salt (with some undissolved salt) lowers swings but is slow and needs replacement. Nice-to-have.
- Typical practice: humidifier only (plus compressor dehumidifying as a side effect) and it works with just one humidifier. Don't run humidify and dehumidify at once. Add a lockout and dead-band in firmware (e.g. humidify below 72 %, dehumidify above 82 %).

## 4. Air circulation and fresh-air exchange

- **Internal circulation fan:** 1–2 small **12 V / 80–120 mm PC fans**, run continuously or at ~30–50 % (PWM) for even temperature and RH and to avoid dead pockets (mould). The airflow must be gentle, **not directly on the meat** (case hardening). Cheap and important. A 4-pin PWM fan allows speed control.
- **Fresh-air exchange:** salami releases moisture and CO2, so you need some air change (e.g. a few minutes per hour). Use an **intake or exhaust 12 V fan (60–92 mm)** with a **duct and a dust filter** (e.g. a HEPA or a simple foam/mesh filter). Fit it with a **flap or a short tube** so passive back-flow is small when it is off. Control it on a timer (e.g. 5 min per hour) or on RH/CO2. For two ports, put the **intake low and the exhaust high** on opposite sides.
- **Holes:** a 40–80 mm **hole saw through the side/back (not near coolant lines or the evaporator!)**. Check the wall for pipework first, using a torch, a thermal camera or a stud-finder-like check. Use a **grommet/PVC pipe + silicone** to seal, and a flange or tube sleeve for the fans. Cable pass-through: seal with silicone or a foam gasket. Keep the door gasket intact (route the cables through the hinge side or a drilled hole, not under the gasket).
- **Condensate drainage:** a fridge drains the evaporator's meltwater through a hole to a tray at the back, which evaporates from the compressor heat. Keep that drain **clear** (poke through with a wire occasionally). For manual defrost units, place a **drip tray** underneath, and for a chest freezer use the drain plug with a tube or a bucket. A humid cabinet will produce much more condensate than a fridge normally does.

## 5. Interior and fittings

- **Food-safe:** a food-grade plastic liner or stainless steel is wipeable. Remove or avoid rusty parts, untreated wood and old foam. Use **stainless-steel (304) rods/hooks, food-grade polypropylene or HDPE, or ceramic**. Avoid galvanised, copper, brass or plated items in contact with salty meat. Wood is a mould-friendly material, so avoid it or seal it.
- **Hanging rails:** stainless **rods/tubes or 304 rails** across the cabinet, spaced about 10–15 cm so pieces don't touch (≥3–5 cm gaps, for airflow). Use S-hooks. A **wire shelf** (from the old fridge) for flat items such as bresaola. Each piece needs room to breathe, and the rack should carry the weight (a salami is 0.3–1 kg, a coppa 1–2 kg, so allow for ~10–20 kg in total).
- **UV-C lamp (optional):** a small 254 nm lamp can reduce airborne mould spores and surfaces, but it **harms people (eyes/skin), plastics and the meat's surface** if used carelessly. Use it only on a timer, **with the door switch interlock, and only when the cabinet is empty of people**. Many hobbyists skip it. Prefer **good cleaning, and a mist of a mould-safe white mould (Penicillium nalgiovense) culture and vinegar wipe**.
- **Light:** the interior should be dark (light degrades colour and fat). Use a door-switched, **low-power LED** only when you open the door.
- **Drip trays:** a stainless/plastic tray at the bottom (and one under the humidifier) with a lip, plus a tray liner that can be washed. Keep the floor cleanable.
- **Sensors:** put them mid-height, away from the humidifier outlet, fan and evaporator (covered in the sensor doc).

## 6. Crucial vs nice-to-have (rough EUR prices, 2024-ish EU)

**Crucial**

| Item | EUR |
|---|---|
| Donor fridge/freezer (used, often free–100) | 0–100 |
| Compressor switch: rated relay / SSR + heatsink / contactor | 8–25 |
| Compressor restart-delay (hardware or firmware) | 0–15 |
| Ultrasonic mist maker + distilled water container | 6–20 |
| Internal circulation fan(s), 12 V PC fan | 5–12 |
| Fresh-air fan + duct + filter + grommets/silicone | 10–25 |
| Mains enclosure, fuse, RCD (or RCD socket), cable glands | 15–40 |
| Stainless rods/hooks + shelf | 10–30 |
| Drip trays, food-safe cleaning supplies | 5–15 |
| Hardware over-temperature cut-off thermostat | 3–8 |
| **Subtotal (excluding controller/sensors)** | **≈ 60–290 (typically ~120)** |

**Nice-to-have**

| Item | EUR |
|---|---|
| Small heater (heat mat / PTC 25–60 W) + relay | 10–25 |
| Peltier dehumidifier or extra evaporative humidifier | 20–40 |
| PWM fan control (MOSFET) for speed ramping | 3–8 |
| Salt/humidity buffer trays | 2–5 |
| UV-C lamp + door interlock | 10–25 |
| Door switch + LED light | 3–8 |
| Hydrophobic condensate pump (for a chest freezer) | 10–25 |
| Smart plug / energy meter to log kWh | 8–15 |

## 7. Key recommendations

1. Use an **upright fridge, manual-defrost, compressor-based** unit (or a chest freezer) and keep the mains **compressor under relay control with ≥5 min off-time**, enforced in hardware as well as software.
2. Humidify with an **ultrasonic fogger or wick humidifier with distilled water**; the compressor handles dehumidifying; add a heater only if the cabinet is in a cold room.
3. Run **a continuous gentle internal fan plus a timed filtered fresh-air fan**, with all penetrations sealed, and keep **condensate drains** clear.
4. Include an independent **over-temperature cut-off**, an RCD, and a proper enclosure for the 230 V parts. Use stainless and food-safe materials only.
