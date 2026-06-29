# Curtis 1238E-7621 — Recommended Programmed Settings

- **Date:** 2026-06-28
- **Controller:** Curtis **1238E-7621** (72–96 V, 650 A 2-min RMS / 200 A S2-60min)
- **Motor:** HPEVS AC-20 (AC 20-03.27)
- **Pack:** 32S1P GBS 12.8 V / 60 Ah banded modules — 102.4 V nom, 600 A / 10C pulse ceiling
- **Source:** parameter names, ranges, and defaults from
  `docs/datasheets/Curtis_1232-1238_manual_530up_revD.pdf` (pp. 28–29);
  current targets from `docs/engineering/pack-controller-current-setup.md`.

> **Programmed via** the Curtis 1314 PC Programming Station or a handheld/Spyglass.
> **Legend for the "Set" column:**
> ✅ verified target · ⚙️ calibrate to your hardware · 📦 load from HPEVS base program · ⏳ pending data

---

## ⚠️ Read first

1. **Start from HPEVS's base program file for the AC20-03.27 @ 96 V**, then apply the
   changes below. Do **not** hand-enter Motor Tuning values — those are motor-specific
   and come from HPEVS (📦 rows).
2. **This unit is 650 A native.** At the factory default (`Normal Drive Current
   Limit` = 100%) it will deliver 650 A → ~678 A at the pack, **over** the cells'
   600 A / 10C ceiling. The current-limit rows below are **mandatory**, not optional.
3. **The Orion BMS is the hard backstop.** The controller limits are the everyday cap;
   the BMS must independently enforce pack discharge/charge current over CAN.

---

## Current Limits — the safety-critical block

| Parameter | Range | Default | **Set** | Why |
|---|---|---|---|---|
| `Normal Drive Current Limit` | 5–100% | 100% | **~80%, then trim** ✅ | % of 650 A. ~80% ≈ 520 A RMS → ~550 A at pack (≈9.2C). **Trim by measurement until battery DC peak ≤ 550 A** — do not trust the nameplate %; RMS phase ≠ battery DC. |
| `Econo Drive Current Limit` | 5–100% | 60% | **60%** ✅ | ≈ 390 A, already under the cell ceiling. |
| `Brake Current Limit` (regen) | 5–100% | 10% | **10%** ⏳ | Regen *charges* the cells. ≈ 65 A ≈ ~1C. Do **not** raise until GBS max charge rate is confirmed. |
| `Normal Neutral Braking` | 0–100% | 15% | **15%** ⚙️ | Default; tune for coast-down feel. |
| `Econo Neutral Braking` | 0–100% | 25% | **25%** ⚙️ | Default. |
| `Shift Neutral Braking` | 0–100% | 7% | **7%** ⚙️ | N/A unless a manual gearbox is used. |

## BMS — cell protection (with Orion BMS)

| Parameter | Range | Default | **Set** | Why |
|---|---|---|---|---|
| `BMS Installed` | On/Off | Off | **On** ✅ | Enables Orion CAN integration. |
| `BMS Address` | 768–1536 | 768 | **768 (0x300)** ⚙️ | Must match the Orion's configured address. |
| `User Undervoltage` | 50–90% | 80% | **80%** ✅ | % of nominal (102.4 V → ~82 V ≈ 2.56 V/cell). Drive-current cutback threshold. |
| `Low Cell Begin Cutback` | 0–4 V | 2.800 V | **2.800 V** ✅ | Begin tapering current at 2.8 V/cell. |
| `Low Cell Full Cutback` | 0–4 V | 2.300 V | **2.500 V** ✅ | Raise to 2.5 V to match the pack's 2.5 V/cell cutoff and protect LFP cells. |
| `Max Current at Full Cutback` | 0–100% | 50% | **50%** ✅ | Default. |
| `Maximum Cell Voltage` | 2–4 V | 3.700 V | **3.650 V** ✅ | Stop regen at 3.65 V/cell to match the pack full-charge spec (prevents overcharge). |
| `Low SOC Cutback` | 0–100% | 20% | **20%** ✅ | Default. |
| `Max Current at Low SOC` | 0–100% | 30% | **30%** ✅ | Default. |

## Display — turn ON so you can verify current while tuning

| Parameter | Default | **Set** | Why |
|---|---|---|---|
| `Display Maximum Current` | On | **On** ✅ | **Essential** — this is how you trim drive current to ≤ 550 A. |
| `Display Battery Amps` | On | **On** ✅ | Live pack current. |
| `Display Voltage` | On | **On** ✅ | Pack voltage / sag check. |
| `Display Minimum Voltage` | On | **On** ✅ | Catches worst-case sag under load. |
| `Display Motor Temp` | On | **On** ✅ | Thermal watch. |
| `Display Controller Temp` | On | **On** ✅ | Thermal watch. |
| `Display Motor RPM` | On | **On** ✅ | |
| `Display SOC` | Off | **On** ⚙️ | Requires SOC source (Orion). |
| `Auto Scroll` / `Scroll Delay` | Off / 4 s | **On / 4 s** ⚙️ | Optional, cycles the readouts on an 840 display. |

## Speed & Throttle — driveability

| Parameter | Range | Default | **Set** | Why |
|---|---|---|---|---|
| `Forward Speed` | 200–8500 | 6500 | **6500–7000** ⚙️ | AC-20 peak power ~5100 rpm, current peaks ~5600 rpm; set per final gearing. |
| `Reverse Speed` | 200–8500 | 6500 | **~1500** ⚙️ | Cap reverse for safety. |
| `Normal Accel Rate` | 0.1–5.0 s | 0.4 s | **0.4 s** ⚙️ | Responsive but not abrupt; tune to taste. |
| `Throttle Type` | 1–3 | 3 | **per pedal** ⚙️ | 3 = 3-wire pot / 0–5 V; 1 = electronic 0–5 V. Match the installed pedal. |
| `Throttle Deadband` | 0–5 V | 0.30 V | **calibrate** ⚙️ | Set to actual pedal rest voltage. |
| `Throttle Max` | 0–5 V | 3.50 V | **calibrate** ⚙️ | Set to actual full-stroke voltage. |
| `Mapped Throttle` | 0–100% | 50% | **50%** ⚙️ | 50 = linear; good baseline for autocross. |

## Brake-pedal input

| Parameter | Range | Default | **Set** | Why |
|---|---|---|---|---|
| `Brake Type` | 0–3 | 0 | **per install** ⚙️ | 0 = none; set 1/2/3 only if a brake-signal regen input is wired. |
| `Regen Brake Light Threshold` | 0–400 A | 50 A | **50 A** ⚙️ | Brake-lamp trigger on regen; tune if a regen brake input is used. |

## Motor Tuning — 📦 load from HPEVS, do not guess

| Parameter | Range | Default | **Set** |
|---|---|---|---|
| `Motor Type` | 9–77 | motor-specific | **HPEVS value for AC20-03.27** 📦 |
| `Base Speed` | 200–6000 | 3500 | **HPEVS value** 📦 |
| `Field Weakening` | 0–100% | 50% | **HPEVS value** 📦 |
| `Econo Field Weakening` | 0–100% | 0% | **HPEVS value** 📦 |
| `Weakening Rate` | 0–100% | 36% | **HPEVS value** 📦 |

## Main Contactor

| Parameter | Range | Default | **Set** | Why |
|---|---|---|---|---|
| `Main Contactor Voltage` | 12–96 V | 24 V | **match coil** ⚙️ | Set to the contactor coil's rated voltage (typically 12 V or 24 V aux). |
| `Main Holding %` | 0–100% | 80% | **80%** ⚙️ | Economized holding voltage; lower only if the contactor still holds reliably. |

## Idle / Creep

| Parameter | Default | **Set** | Why |
|---|---|---|---|
| `Idle Enable` | Off | **Off** ⚙️ | No idle/creep for a race car. |
| `Creep Torque` | 0% | **0%** ✅ | Keep 0 — no unintended propulsion at standstill. |

---

## Commissioning sequence

1. Load the HPEVS AC20-03.27 @ 96 V base program (sets all 📦 rows).
2. Apply the Current Limits and BMS rows above; verify the Orion BMS limits are live on CAN.
3. Turn on all Display rows.
4. **Wheels off the ground / safe runoff:** do a controlled full-throttle pull and read
   `Display Maximum Current` / battery amps. Trim `Normal Drive Current Limit` until the
   **measured battery DC peak is ≤ 550 A**.
5. Confirm undervoltage cutback and regen cutoff behave (watch `Display Minimum Voltage`).
6. Re-verify after the cells are warm and after the first few real runs.

## Pending before final lock

- **⏳ GBS max charge rate** — gates how high `Brake Current Limit` (regen) can safely go.
- **⏳ GBS 10C pulse duration** — confirms how long 550 A bursts are allowed.
  (Add the GBS cell datasheet to `docs/datasheets/`.)
