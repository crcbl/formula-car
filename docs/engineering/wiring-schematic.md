# System Wiring — Battery → Controller → Motor → Accessories

- **Date:** 2026-06-28
- **System:** 32S1P GBS pack (102.4 V nom / ~117 V full) → **Curtis 1238E-7621** →
  **HPEVS AC-20** motor, with the Appendix K tractive-system safety loop.
- **Compliance basis:** 2026 SCCA Solo Rules **Appendix K** (verified text in
  `docs/rules/2026_Solo_Rulebook_Feb.pdf` §2.2–2.8, §3). Bespoke drivetrain → §3 applies.
- **Diagram:** [`wiring-schematic.svg`](wiring-schematic.svg)
- **Curtis pinout source:** `docs/datasheets/Curtis_1232-1238_manual_530up_revD.pdf` p.10.
- **⭐ Official manufacturer wiring schematic:** see
  [`../reference/curtis-schematics/`](../reference/curtis-schematics/) — the HPEVS
  single-motor full electrical schematic (manual p.9) is the authoritative baseline;
  this doc overlays the Appendix K safety requirements on top of it.

> ⚠️ System-level **topology** diagram, not a pin-for-pin harness drawing. Always
> cross-check against the EV West / HPEVS Curtis 1238 + AC-20 reference schematic
> before building the harness.

---

## 1. Two electrical domains

| Domain | What it is | Wire |
|---|---|---|
| **Tractive System (HV)** | Everything galvanically isolated from chassis: pack, fuse, contactors, controller bus, motor phases | Orange, ISO 6722/14572/19642 **shielded + dual-insulated**, shield bonded to chassis (§2.2.C.2). 14 AWG+ on the HV path. |
| **Grounded Low Voltage (GLV)** | 12 V aux battery, safety loop, switches, lights, signals | Normal automotive wire; **never orange** (§2.2.C.5). |

A wire is "tractive" purely by whether it is isolated from chassis (§2.2.B). The DC-DC
converter's HV **input** is tractive; its isolated 12 V **output** is GLV.

## 2. HV power path (inside → out)

```
[32S1P PACK] → [PRIMARY FUSE] → [− AIR] and [+ AIR (w/ pre-charge)] → bulkhead (HVIL)
         (all of the above INSIDE the RESS enclosure)
   → orange 2/0 cable → Curtis 1238  B+ / B−
   → Curtis  U / V / W (3-phase) → HPEVS AC-20
```

- **Primary fuse** (§2.4): inside the enclosure, on the **energy-storage side** of the
  isolation relays, DC-rated for ≥117 V. **HPEVS specifies a 500 A pack fuse for
  single-controller applications** (manual p.9, note *8). All pack current passes through it.
- **Two isolation relays / AIRs** (§2.5): one in the **+** line, one in the **−** line,
  both **normally open**, each rated for current **greater than the primary fuse** (§2.5.C).
  **HPEVS mandates the GIGAVAC GV200QA-1** (or equivalent) **without PWM or coil
  suppression** — anything else can destroy the controller and voids warranty (p.9, note *1).
  The HPEVS baseline shows only the **+** contactor; Appendix K requires adding the **−**
  one too — use the same GV200QA-1 type for both.
- **CAN isolation** (p.9, note *2): the controller's CAN may need a CAN isolator to keep it
  separate from the BMS/other CAN devices.
- **Pre-charge** (§2.5.C): resistor + relay across the **+** AIR charges the controller's
  input capacitors before the main contactor closes (prevents weld-on inrush).
- **HVIL** (§2.2.D.2.b): interlock loop through the output connector — pulling the plug
  opens the safety loop.
- **Cable:** 2/0 AWG welding cable or copper busbar (≥200 A continuous). Bolted joints
  enclosed; copper/aluminum in the current path, steel hardware **not** in the path (§2.2.D.3).

## 3. The safety loop (the heart of §2.5 / §3.1)

A single **series** GLV loop powers the AIR coils. If the loop opens for **any** reason,
both contactors drop and the tractive system is isolated. The loop **must** open on all of
(§2.5.B):

1. Any **Tractive System Kill Switch** opened (driver + external)
2. Output connector **HVIL** opened
3. **IMD** (Insulation Monitoring Device) detects a fault
4. **BMS** detects a pack fault
5. **Aux (GLV) battery** disconnected

```
12V aux ─▶ [Kill SW: driver] ─ [Kill SW: external] ─ [HVIL] ─ [IMD-OK] ─ [BMS-OK] ─▶ coil supply rail
                                                                                         │
                                                            ┌────────────────────────────┤
                                                       [+ AIR coil]  [− AIR coil]  [pre-charge relay]
```

- **BMS-OK element:** the EMUS G1's `PF12 Battery (P) Contactor Output` drives an
  **interposing relay** whose contacts sit in this loop (the G1 GPO only sinks 0.5 A, too
  little for a contactor coil). Wire it **de-energize-to-trip**. Full detail:
  [`emus-g1-bms-integration.md`](emus-g1-bms-integration.md).
- **Kill switches must be direct-acting** — they interrupt coil control current physically,
  **not** through logic or a relay (§3.1.B). Routing the **KSI / coil-driver supply**
  (Curtis pin 1) through the series loop achieves this: open a kill switch → coil power gone
  → both AIRs open **and** the controller drops.
- **IMD-OK / BMS-OK** are normally-closed "healthy" contacts that open on fault.
- Kill switches: rotary key (key horizontal = ON, removable only in OFF) **or** Big Red
  Buttons (≥1.5", open when pushed). Marked with the blue-triangle spark symbol (§3.1.D).
- On shutdown the bus must fall **< 60 V within 5 s** (§3.1.C) — verified at the TSMPs.

## 4. Curtis 1238 connections (manual p.10)

| Pin | Name | To |
|---|---|---|
| **B+ / B−** | Tractive power | Pack via fuse + AIRs |
| **U / V / W** | 3-phase output | AC-20 motor |
| **1** | KSI (keyswitch in) | **Safety-loop coil rail** (logic + coil-driver power) |
| **6** | Driver 1 — Main Contactor | + AIR coil (low-side) |
| **13** | Coil Return (B+ potential) | Common return for relay coils |
| **3** | Driver 4 — Brake Light Relay | Brake lamp |
| **9** | Accel/Interlock (Switch 3) | Throttle interlock switch |
| **15 / 16 / 18** | Pot High / Wiper / Low | Throttle pot |
| **17** | Brake Pot Wiper | Brake input (if used) |
| **22 / 33** | Forward / Reverse Switch | Direction selector |
| **8** | Motor Temp (Analog 2) | AC-20 thermistor |
| **31 / 32** | Encoder A / B | AC-20 speed encoder |
| **23 / 35** | CAN H / CAN L | BMS CAN (EMUS G1 — may need a CAN isolator) |
| **25 / 26** | +12 V / +5 V out | Pot supply / accessories |

## 5. Monitoring / measurement (§2.8) — required

- **TSMPs:** red 4 mm shrouded banana jacks **HV+** and **HV−**, each via a **10 kΩ**
  series resistor within 6" of the controller bus, orange 18 AWG. Plus a black **GND**
  jack to chassis near the pack. All in one waterproof, non-conductive, externally
  accessible housing.
- **IMD** monitors HV-to-chassis insulation; its indicator lights show state whenever GLV
  is energized; a fault light latches and **cannot be reset by the seated driver** (§2.8.F).

## 6. Grounding (§2.6)

Any conductive part within 4" of a tractive component/wire/enclosure must be **< 300 mΩ**
to chassis: steel RESS enclosure, motor housing, HV connector shells, conduit, cable shields.

## 7. Power-up / shutdown sequence

**Power-up**
1. GLV master ON → aux 12 V live.
2. Safety loop closed (all kill switches RUN, HVIL mated, IMD OK, BMS OK, aux present).
3. KSI energized → Curtis wakes; coil-driver power available.
4. Curtis closes **− AIR**, then energizes **pre-charge** → controller caps charge.
5. Bus ≈ pack voltage → Curtis closes **+ AIR**, opens pre-charge. System live.
6. Throttle interlock (pin 9) satisfied on pedal → drive enabled.

**Shutdown (any kill switch / fault)**
- Loop opens → coil power removed → **both AIRs open** → tractive energy contained in RESS;
  bus < 60 V within 5 s; GLV to controller cut.

## 8. Open items

- **Contactors:** GIGAVAC **GV200QA-1** ×2 (no PWM/coil suppression) per HPEVS. Select
  **IMD** (e.g. Bender), **DC-DC converter**, **CAN isolator** (if needed), and the
  **500 A** DC primary fuse (≥117 V rated).
- Confirm **BMS** wiring into the safety loop + CAN — see
  [`emus-g1-bms-integration.md`](emus-g1-bms-integration.md). Final BMS choice (EMUS G1 vs
  Orion) still open; if EMUS, update `1238E-7621-recommended-settings.md` (names Orion).
- Decide **pre-charge resistor** value/power from the 1238 input capacitance.
