# Wiring a 96V Battery Pack

- **Date:** 2026-06-27
- **Original conversation:** https://claude.ai/chat/2d397b0e-25b5-41f2-b912-885911c04254
- **Note:** This is a structured summary of the conversation, not a verbatim transcript.

---

## Topic

How to wire eight **GBS 12.8V 60Ah LiFePO4** modules in series to build a traction
pack for a **Curtis 1238** controller + **HPEVS AC-20** motor.

## Key voltage correction

- Goal described as "reaching 96V" by adding one module to an existing seven.
- Correction: eight modules at 12.8V nominal = **102.4V nominal (116.8V fully
  charged)**. **"96V" is the system class designation, not a literal pack voltage.**
- This matters for **charger selection and component voltage ratings**.

## Configuration

- **32S1P** (32 cells in series, one string).
- Compliant with the rule prohibiting loose-cell pack construction, because the
  **GBS banded modules qualify as commercial modules**.
- A labeled SVG diagram was produced showing: the 8-module series string, fuse
  placement at the electrical midpoint, BMS sense bus, and pack +/- routing to the
  contactor.

## Technical details covered

- Series wiring sequence: positive-to-negative daisy chain.
- Verify with a multimeter after each module addition.
- Interconnects: **minimum 2/0 AWG welding cable or copper busbars** (200A
  continuous, 650A peak).
- **M8 ring lug** crimping and torque requirements.
- **32S-capable BMS** required — **Orion BMS 2** cited (documented Curtis 1238 CAN
  integration via HPEVS).
- **DC-rated fusing** sized for the **117V** pack ceiling.
- Safety: keep the string open until fully assembled, insulated tools, one-hand rule.

## Resources pointed to

- EV West schematics page (hosts the exact Curtis 1238 / AC-20 system schematic)
- HPEVS official wiring and BMS integration docs
- Gearbox Magazine "DIY EV Conversion Part 3"
- ElectricMotorsport / Electric Car Parts Company for matched hardware

## Next stage (flagged)

Two-contactor, pre-charge, and kill-switch **safety loop** from the pack terminals,
reconciled with Appendix K.
