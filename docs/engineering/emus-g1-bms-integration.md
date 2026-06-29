# EMUS G1 BMS — Integration & Failsafe Wiring

- **Date:** 2026-06-29
- **Why:** Evaluating the **EMUS G1** as the pack BMS (vs. the Orion BMS that HPEVS
  recommends). This documents how the G1 provides the Appendix K "BMS-OK" failsafe and
  how to wire it into the [safety loop](wiring-schematic.md).
- **Sources (now in repo):**
  - `docs/datasheets/EMUS-CU021F-G1-control-unit-datasheet.pdf` (control-unit hardware)
  - `docs/datasheets/EMUS-G1-user-manual-v2.12.12.pdf` (functions/config)

---

## Components

| Part | Role |
|---|---|
| **CU021F** G1 Control Unit | Main controller — all protection logic, outputs, CAN. 22-pin + 8-pin connectors. |
| **CM031** cell modules (GBS type) | One per module; measure cell V + temp, balance, report to the CU. *(No safety output of their own.)* |
| Current sensor (e.g. CS013A) | Pack current for over-current protection + SOC. |

## Does the G1 output a "voltage based on battery condition"?

**No analog fault voltage — it's a switched output.** Two distinct things:

1. **Failsafe / kill (what we want):** map a general-purpose output to **`PF12 Battery (P)
   Contactor Output`**. The G1 holds it **active when healthy** and **deactivates it on any
   protection trip** (cell over/under-V, over/under-temp, **over-current**, cell-comm loss,
   leakage fault, pack-voltage deviation, etc. — G1 manual §2.5, Table 2). Each protection
   has configurable Activate/Deactivate thresholds, hysteresis, and delays.
2. **`SOC OUT` (pin 24):** the *only* true analog output — **0–5 VDC** (PWM, 1 kΩ),
   representing **State of Charge**, not a fault. A gauge signal, not a safety trip.

## Output hardware limits (CU021F datasheet, Table 2)

| Spec | Value | Consequence |
|---|---|---|
| GPO type | Open-drain **low-side switch** (sinks current) | Drives a coil to ground; **not** a voltage source |
| Max sink current | **0.5 A** (resettable fuse); 0.75 A for 100 ms | **Too small to drive a GV200QA-1 contactor directly** → use an interposing relay |
| Max switched voltage | 32 VDC | Fine for a 12 V coil |
| Reverse-transient protection | **None** (datasheet footnote) | **Add a flyback diode at every coil** |
| GPO output pins (default names) | HEATER(13), BAT.LOW(14), BUZZER(15), CHG.IND(16), CHARGER(17) | Any can be remapped to `PF12` etc. (manual §4.24) |

## Failsafe wiring into the Appendix K safety loop

```
EMUS GPO (mapped PF12) ──▶ INTERPOSING RELAY coil  ── (flyback diode)
                                  │ contacts (in the safety loop)
   12V ─ KillSW ─ KillSW ─ HVIL ─ [BMS-OK] ─ IMD-OK ─▶ AIR coil rail
                                   ▲ this relay = the BMS-OK element
```

1. **Interposing relay required** — the 0.5 A GPO can't carry a GV200QA-1 coil's inrush.
   The GPO drives a small relay; that relay's contacts sit in the safety loop.
2. **Fail-safe sense (de-energize-to-trip):** use the per-pin **`Invert`** parameter
   (manual §4.24) + the relay's NC/NO choice so that **a BMS fault *or* a BMS power loss
   both open the contactors**. Never wire it energize-to-trip.
3. **Latch the trip:** enable **"Reset External Contactor Deactivation on Protection"**
   (§2.5.4) so a fault stays latched until re-armed over CAN — no silent self-reset.
4. **Pre-charge:** the G1 also offers **`PF26 Contactor Pre-charge Output`** (§2.5.3) —
   can drive our pre-charge sub-circuit instead of (or with) the Curtis sequencing.
5. **Flyback diodes** on every coil the GPO/relay drives (datasheet footnote).

## Appendix K mapping

| Requirement | How the G1 satisfies it |
|---|---|
| §2.5.B — isolation relays open on BMS fault | `PF12` deactivates → interposing relay opens the loop → both AIRs open |
| §2.3.I — BMS monitors over-V, under-V, over-temp + alerts | G1 protections + indicators/buzzer |
| §2.5.C — pre-charge before main contactor | `PF26` pre-charge output |

## Open / to confirm

- **GV200QA-1 coil current** vs the 0.5 A GPO limit → confirms interposing-relay rating.
- **CAN map** between G1 and Curtis 1238 (note: 1238 may need a CAN isolator — see
  `reference/curtis-schematics/`).
- **Final BMS decision: EMUS G1 vs Orion.** If EMUS is chosen, update
  `1238E-7621-recommended-settings.md` (which currently names Orion) to match.
- Cell count: one **CM031 per module** (8 modules → 8 CM031). CU021F supports up to 80
  cells in serial-comm daisy chain — well within range.
