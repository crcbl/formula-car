# Official Curtis / HPEVS Wiring Documentation (single-motor)

These are the **manufacturer's** wiring references for our drivetrain, extracted from
`docs/datasheets/Curtis_1232-1238_manual_530up_revD.pdf`. They are the authoritative
"how to wire it" source — our [`wiring-schematic`](../../engineering/wiring-schematic.md)
is a system-level overlay that adds the Appendix K safety items on top of this baseline.

> Note: the manual file in `docs/datasheets/` is a zipped set of JPEGs (it won't open as
> a normal PDF). These extracted pages are the directly viewable versions.

## The pages

| File | Manual page | What it is |
|---|---|---|
| `p09_single-motor_full_electrical_schematic.jpeg` | p.9 | **The main one.** Full electrical schematic for **single-motor / primary** 1232–1238 config — 35-pin connector, main contactor, key switch, pack, controller→motor, throttle, encoder, CAN. |
| `p10_single-motor_full_pinout_table.jpeg` | p.10 | Complete 35-pin pinout table (single motor / primary). |
| `p05_single-motor_quickstart_pinout.jpeg` | p.5 | Quick-start pinout — the minimum pins to run. |

## Key official notes (verbatim from p.9)

- **(*1) Contactor:** *"Use supplied contactor (GIGAVAC Part #GV200QA-1). Use only a
  Contactor WITHOUT PWM AND COIL SUPPRESSION. FAILURE TO DO SO CAN CAUSE CONTROLLER
  FAILURE AND WILL VOID WARRANTY."*
- **(*8) Pack fuse:** *"Use pack fuse rated at **500 A** for single controller
  applications."* (800 A only for dual-controller.)
- **(*3) BMS:** *"A Battery Management System… is strongly recommended if Lithium Ion
  batteries are used. Possible source… Ewert Energy's **ORION BMS**."*
- **(*2) CAN:** *"The controller CAN communication needs to be isolated from other CAN
  based components. A **CAN isolator** may be needed."*
- **(*7)** Forward = clockwise rotation viewed from the encoder end.
- Connectors called out: 35-pin **AMP #776164-1** (R1); throttle/brake **Deutsch DTM**
  and **Molex Mini-Fit Jr 39-01-2080**; key switch via a relay + **10 A** ignition switch.

## How this maps to our build

The HPEVS quick-start shows the **minimum** road-conversion wiring: a *single* main
contactor in the **+** line, a key-switch relay, the controller, and the motor. Our car
is a **bespoke SCCA Solo EV**, so Appendix K **adds** the following on top of this baseline
(see `wiring-schematic.md`):

| HPEVS baseline (p.9) | Appendix K adds |
|---|---|
| One main contactor (+ line) | A **second** isolation relay in the **− line** (§2.5) + **pre-charge** |
| Key switch | Two **direct-acting kill switches** (driver + external) (§3.1) |
| Pack fuse (500 A) | Fuse must be **inside the RESS enclosure** (§2.4) |
| BMS recommended | BMS **required**, wired into the safety loop (§2.3.I, §2.5.B) |
| — | **IMD + TSMPs** (§2.8), **HVIL** on output (§2.2.D), <300 mΩ bonding (§2.6) |

**Use the same GV200QA-1-class contactor for both the + and − isolation relays.**
