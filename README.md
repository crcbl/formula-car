# Formula EV Project

Bespoke, open-wheel **electric** Formula Student car being prepared for **SCCA Solo**
competition (likely **A Modified**), governed by **SCCA Appendix K** EV compliance
rules. This repo collects the build's reference docs, data, notes, and the working
history of the engineering decisions.

## The car

- Open-wheel Formula Student chassis, built "slightly outside the ruleset"
- VW Bug front torsion-bar suspension
- Custom 4-link rear suspension with rear-mounted electric motor
- Believed to be the first (possibly only) fully electric car on this chassis

## Drivetrain

| Component | Part |
|-----------|------|
| Motor | HPEVS AC-20 (AC 20-03.27) |
| Controller | Curtis 1238 |
| Battery | 8 × GBS 12.8V 60Ah banded 4-cell modules (LFMP60Ah) |
| System class | "96V" (pack is ~102.4V nominal / ~116.8V full) |

## Repository layout

```
.
├── README.md
├── build-notes/        Notes on the actual car and its drivetrain parts
├── chats/              Summaries of engineering discussions (dated, with links)
├── data/               Tire list and recommended parts spreadsheets
└── docs/
    ├── datasheets/     Curtis 1238 + HPEVS AC-20 + EMUS G1 BMS datasheets/manuals
    ├── reference/      External links
    └── rules/          SCCA 2026 Solo rulebook + Formula Student rules
```

## Engineering history (see `chats/`)

1. **2026-06-24 — Autocross class determination.** Settled on A Modified; compiled a
   full Appendix K compliance checklist with a "most likely to fail" shortlist.
2. **2026-06-27 — Battery box redesign & pack matching.** HDPE enclosure is
   non-compliant (Appendix K §2.3.C needs a metallic structural layer). Single-string
   pack overdraws the cells (10.8C @ 650A); 30S2P is the proper fix.
3. **2026-06-27 — Wiring the 96V pack.** 32S1P series wiring, fusing, BMS, and cable
   sizing. "96V" is a class designation, not the literal pack voltage.
4. **2026-06-28 — Pack/controller current matching.** Resolved the "500 A continuous"
   scare: the AC-20 draws only ~100 A DC continuous; 550–650 A is brief peak. Controller
   is a **1238E-7621** (650 A native) → must software-limit drive current to land ~550 A
   at the pack (cell 10C ceiling = 600 A). See
   [`docs/engineering/pack-controller-current-setup.md`](docs/engineering/pack-controller-current-setup.md).
5. **2026-06-28 — Battery box build spec.** Verified enclosure requirements against the
   actual Appendix K text (§2.3–2.8, §3). Build spec for the 10-ga steel, 4-on-4 stacked
   box (Arinta Engineering build) with cut list, K-compliance mapping, and a dimensioned
   sketch. See [`docs/engineering/battery-box-build-spec.md`](docs/engineering/battery-box-build-spec.md).
6. **2026-06-28 — System wiring schematic.** Full battery → fuse → contactors → controller
   → motor path plus the Appendix K safety loop (kill switches, HVIL, IMD, BMS), with the
   1238 pinout and power-up/shutdown sequence. See
   [`docs/engineering/wiring-schematic.md`](docs/engineering/wiring-schematic.md).
7. **2026-06-29 — EMUS G1 BMS integration.** Evaluated the EMUS G1 as pack BMS. Its
   `PF12 Battery (P) Contactor Output` is the Appendix K "BMS-OK" failsafe — a 0.5 A
   open-drain switch (needs an interposing relay), wired de-energize-to-trip. See
   [`docs/engineering/emus-g1-bms-integration.md`](docs/engineering/emus-g1-bms-integration.md).

> The `chats/` files are detailed summaries of those conversations, not verbatim
> transcripts. Each links back to the original.

## Open items

- Confirm exact cell count on hand
- Confirm rolling weight with driver (900 lb minimum applies)
- Program the 1238E-7621 per [`docs/engineering/1238E-7621-recommended-settings.md`](docs/engineering/1238E-7621-recommended-settings.md) (drive current ~80%, trim to ~550 A measured at pack)
- Add a GBS cell datasheet to `docs/datasheets/` (verify 10C pulse duration + max charge rate)
- Configure Orion BMS discharge/charge current limits over CAN as the hard backstop
- **Caliper-verify module + terminal dimensions** before cutting steel (gates box internal height)
- Decide pressure-relief approach (relief membrane vs. fully sealed)
- Build the 10-ga steel 4-on-4 enclosure per [`docs/engineering/battery-box-build-spec.md`](docs/engineering/battery-box-build-spec.md) (Arinta Engineering)
- Safety loop designed (see wiring schematic) — now **select parts**: contactors, IMD, DC-DC converter, primary fuse, pre-charge resistor

## Notes on the files

- Datasheets and the rulebook are PDFs (binary), tracked normally.
- Spreadsheets (`.xls`, `.xlsx`) are tracked as binaries.
- For larger binaries you may later prefer Git LFS, but at this size plain git is fine.
