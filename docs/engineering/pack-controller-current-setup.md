# Pack ↔ Controller Current Matching & 1238 Setup

- **Date:** 2026-06-28
- **Status:** Resolves the handoff's `[BLOCKER] current mismatch`.
- **Sources:** in-repo datasheets — `docs/datasheets/HPEVS_AC20_96V_650A_peak.pdf`,
  `HPEVS_AC20_96V_continuous.pdf`, `Curtis_1238_datasheet_123638E.pdf` (model chart),
  `Curtis_1232-1238_manual_530up_revD.pdf` (Current Limits parameters).

---

## Headline correction

The earlier handoff flagged a safety blocker: "motor wants **500 A continuous** vs
**180 A** cell limit." **That premise is wrong** — nothing in this system draws 500 A
continuously. The HPEVS AC-20 continuous curve tops out at **~100 A DC** (max ~102 A
@ 7000 rpm). The 550–650 A figures are *peak / 2-minute* ratings, not sustained loads.

## The three current domains (96 V class)

| Component | Continuous | Peak |
|---|---|---|
| GBS 60 Ah cells | 180 A (3C) | 600 A (10C pulse) |
| Curtis **1238E-7621** | 200 A (S2 60-min RMS) | 650 A (2-min RMS) |
| HPEVS AC-20 | ~100 A DC | 677.9 A DC (peak graph) |

All three are consistent: ~100–200 A sustained, ~550–680 A in brief bursts.

## Controller model: 1238E-7621 (650 A native)

Decodes to 72–96 V, **650 A** 2-min RMS / 200 A S2-60min. At factory default
(`Normal Drive Current Limit` = 100%) it delivers full 650 A → **677.9 A at the pack**,
which exceeds the cells' 600 A / 10C pulse ceiling. **Software current-limiting is
mandatory on this unit.**

## Setup plan

`Normal Drive Current Limit` is a **% of the controller's full rated current** (650 A),
range 5–100%, default 100%.

> Caveat: 650 A is the controller's **RMS motor (phase)** current; the cells see
> **battery-side DC** current, and the HPEVS curve shows 650 A RMS → 677.9 A DC. They
> are not equal — do not just compute 550/650.

1. **Start `Normal Drive Current Limit` ≈ 80%** (≈ 520 A RMS → ~550 A DC by the curve,
   ≈ 9.2C, under the 600 A ceiling).
2. **Measure, don't trust the nameplate.** Use the controller's max-current display /
   Orion BMS / DC clamp during a hard pull; trim % until **measured battery DC peak
   ≤ 550 A**.

| Parameter | Setting | Rationale |
|---|---|---|
| `Normal Drive Current Limit` | ~80%, trim by measurement | Cap discharge ~550 A DC (cell 10C protection) |
| `Econo Drive Current Limit` | ≤ 60% (390 A) default | Already safe |
| `Brake Current Limit` (regen) | low (~10% ≈ 65 A) | Regen *charges* cells — confirm GBS max charge rate first |
| `Low Cell Begin / Full Cutback` | 2.8 V / 2.3 V (defaults) | Undervoltage cell protection |

**Hard backstop:** configure the **Orion BMS** to enforce pack discharge *and* charge
current limits over CAN, independent of the controller, so a mis-set Curtis parameter
cannot overdraw the cells.

## Why this is safe for autocross

Runs are < 2 min with intermittent throttle. Time-averaged current sits near the
~100 A continuous draw, far under the 180 A / 3C cell limit; brief bursts capped at
~550 A stay inside the 600 A / 10C pulse rating with margin.

## Open follow-ups

- **[VERIFY]** GBS cell datasheet not yet in repo — confirm the 10C pulse rating, its
  allowed duration, and max **charge** current (gates regen) from the source.
- **[NEXT]** Real tech-inspection risk is now the enclosure + HV safety loop
  (contactors, pre-charge, in-box fuse, IMD, HVIL), not the current rating.
