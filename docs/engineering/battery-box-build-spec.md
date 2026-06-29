# Battery Box (RESS Enclosure) — Build Specification

- **Date:** 2026-06-28
- **Build shop:** Arinta Engineering (co-owned w/ Nathan Arinta)
- **Compliance basis:** 2026 SCCA Solo Rules, **Appendix K** — verified against the
  rulebook text in `docs/rules/2026_Solo_Rulebook_Feb.pdf` (Appendix K §2.3–2.8, §3).
  This is a **Bespoke drivetrain** build → §3 (kill switches) also applies.

> ⛔ **DO NOT CUT STEEL until the [Pre-fab checklist](#pre-fab-checklist) is cleared.**
> Internal height in particular depends on caliper-verified module + terminal heights.

---

## 1. Design decisions (locked)

| Decision | Value | Source |
|---|---|---|
| Wall material | **Mild steel, 0.125" min** (use ⅛" plate or 10-ga 0.135" sheet) | Owner choice; legal per §2.3.C |
| Layout | **Stacked 4-on-4**, two layers, each a 1×4 row | Owner choice / handoff |
| Cooling | Closed-loop aluminum cold-plate floor, sealed | Handoff |
| Lid | Bolted, gasketed, removable for service | §2.2.D / probe-proofing |

> **Material note:** §2.3.C requires **≥0.125" total** of aluminum or steel on all six
> sides. ⅛" (0.125") plate meets it exactly; 10-ga (0.135") sheet exceeds it.
> **11-ga (0.1196") or thinner is NON-compliant** — do not substitute down.

---

## 2. Dimensions

### Module (per handoff — ⚠️ VERIFY with calipers before cutting)

| Dim | Value |
|---|---|
| L × W × H | 9.6" × 6.85" × 8.1" |
| Mass | ~17.6 lb each (8 × = ~141 lb) |
| Terminal height above case | **UNKNOWN — must measure** (drives inter-layer gap) |

### Internal cavity (target)

| Axis | Target | Drivers / clearance |
|---|---|---|
| Length | **40.0"** | 4 × 9.6" = 38.4" modules + ~0.8" each end (liner + retention) |
| Width | **9.0"** | 6.85" module + ~1" each side (liner + busbar routing) |
| Height | **18.0" (verify → likely 18.5–19")** | See stack-up below |

### Height stack-up (bottom → top)

| Item | Allowance |
|---|---|
| Cold-plate floor assembly | ~0.75" |
| Bottom-layer module | 8.10" |
| Inter-layer: bottom terminals + busbars + hard brace | **~1.0" (VERIFY terminal height)** |
| Top-layer module | 8.10" |
| Top terminals + busbars + lid standoff | ~0.5" |
| **Subtotal** | **~18.45"** |

> ⚠️ The handoff's 18" internal height is **tight**. Stacked prismatic modules have
> **top-mounted terminals**, so the bottom layer needs real clearance above its poles
> before the upper layer sits down. Once terminal height is measured, expect to set
> internal height ~**18.5–19"**. Confirm before cutting.

### External envelope (0.135" wall, excl. lid flange + mounting feet)

≈ **40.3" L × 9.3" W × ~18.7" H** (internal + 2× wall; height pending the cavity verify).

---

## 3. Cut list (starting point — shop confirms joint/overlap allowances)

Construction: **open-top welded tray** (floor + 4 walls, continuous liquid-tight seam)
+ **bolted gasketed lid** on a welded perimeter flange.

| Part | Qty | Nominal size | Notes |
|---|---|---|---|
| Floor | 1 | 40.3 × 9.3" | Full external footprint |
| Long wall | 2 | 40.3 × 18.7" | Sit on floor edges |
| End wall | 2 | 9.0 × 18.7" | Fit between long walls |
| Lid | 1 | 40.3 × 9.3" | Bolted, gasketed |
| Lid flange | — | ~1" wide perimeter | Folded lip or welded angle; bolt holes ~every 3–4" |
| Mounting feet/tabs | ≥4 | per chassis | See §6 |
| Ground stud | 1 | — | Welded; see §7 |

**Estimated shell weight (10-ga):** ~100–115 lb (incl. lid flange + brackets).
**Pack total (rough):** ~141 lb cells + ~110 lb box + ~20 lb cold-plate/busbars/BMS ≈ **~270 lb**.

---

## 4. Enclosure features → Appendix K mapping

| Feature | Requirement | Rule |
|---|---|---|
| 0.125"+ steel, all six sides | Penetration protection on all sides | §2.3.C |
| Nomex/Kapton liner, all internal walls; all poles isolated from walls | Internal isolation, rated for max TS voltage; **does not** count toward 0.125" | §2.3.H |
| Every module fastened to enclosure + inter-layer hard brace | Crash/rollover retention | §2.3.G |
| Crash-rated mounting brackets to chassis/roll structure | Support full pack weight incl. rollover | §2.3.B |
| Primary fuse / breaker **inside** the box, DC-rated for max TS voltage (~117 V) | On energy-storage side of isolation relays, in a fuse holder | §2.4 |
| Steel enclosure bonded to chassis ground, **<300 mΩ** | Equipotential bonding | §2.6, 4.13.B.6 |
| Bulkhead-style HV output connector **with HVIL** | Output connector interlock | §2.2.D.2.b |
| Orange ISO-rated dual-insulated tractive wiring, strain-relief glands | Wire spec + entry relief | §2.2.C / §2.2.D.2.c |

> **Outside the box but required for the system** (track separately): two normally-open
> isolation relays (+ and –) with pre-charge (§2.5); IMD + TSMPs + GND reference (§2.8);
> tractive-system kill switch(es) (§3.1).

---

## 5. Penetrations (all sealed + strain-relieved)

| Penetration | Detail |
|---|---|
| HV output | Bulkhead connector, mounted to wall, **HVIL** wired to isolation-relay output; orange dual-insulated cable |
| Coolant in / out | 2× sealed through-wall bulkhead fittings to external radiator (closed loop — **no air crosses the boundary**) |
| BMS / sense harness | Sealed gland; **tractive and GLV wiring must not share a connector** (except HVIL) §2.2.D.2.c |
| GND reference / bonding | Welded ground stud (see §7) |
| **Pressure relief** | **DECISION PENDING** — provide a blanked port that can later accept a relief membrane/valve (see Open Items) |

---

## 6. Mounting & crash retention (§2.3.B)

- Weld mounting feet / sub-frame to the box; bolt to chassis/roll structure.
- Brackets **and** fasteners must support the **full ~270 lb pack weight in a crash,
  including rollover** — size for a conservative g-load (FSAE practice: 40 g long/lat).
- Use appropriate-grade fasteners (e.g., Grade 8 / class 10.9), positive-locked.
- Stacked layout puts mass high → keep the box as low in the chassis as packaging allows;
  plan low floor ballast to make the ~900 lb class minimum rather than relying on the box.

---

## 7. Grounding, fusing, weld & finish

- **Ground bond:** weld a ground stud to the steel shell; bond to chassis; verify **<300 mΩ** (§2.6).
- **Primary fuse:** DC-rated for ≥117 V and the conductor/controller current-time; mounted
  inside the box in a proper holder, on the energy-storage side of the isolation relays (§2.4).
- **Welds:** continuous, **liquid-tight** seams (MIG for mild steel) — required for the
  sealed/cold-plate boundary and probe-proofing. Deburr all internal edges before lining.
- **Finish:** exterior corrosion protection (powder coat or paint); interior surface prepped
  for Nomex/Kapton liner adhesion. Lid gasket: closed-cell EPDM, continuous.

---

## 8. Pre-fab checklist

⛔ **All boxes must be checked before cutting steel:**

- [ ] **Caliper-verify** module L × W × H **and terminal height** → finalize internal height.
- [ ] Confirm **8 modules** physically on hand.
- [ ] **Pressure-relief decision** (vent/membrane vs. fully sealed) → fixes the §5 blank port.
- [ ] Confirm **cold-plate** thickness + fitting locations → height/penetration budget.
- [ ] Confirm **chassis mounting points** + orientation → bracket design.
- [ ] Confirm **primary fuse** part (voltage/current/time) + footprint inside box.

## 9. Open items / decisions pending

1. **[BLOCKER for cut]** Module + terminal dimensions (caliper).
2. **[OPEN]** Pressure relief — sealed box + cell venting is a pressurization hazard;
   recommend a relief membrane. Current draw is now capped (550 A peak / ~100 A cont per
   `1238E-7621-recommended-settings.md`), which lowers but does not eliminate the risk.
3. **[NEXT]** HV safety loop — isolation relays, pre-charge, IMD, TSMPs, kill switch (separate doc).

See the dimensioned sketch: [`battery-box-layout.svg`](battery-box-layout.svg).
