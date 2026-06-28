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
    ├── datasheets/     Curtis 1238 + HPEVS AC-20 datasheets/manuals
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

> The `chats/` files are detailed summaries of those conversations, not verbatim
> transcripts. Each links back to the original.

## Open items

- Confirm exact cell count on hand
- Confirm rolling weight with driver (900 lb minimum applies)
- Finalize 1P vs 2P pack configuration
- Design the two-contactor / pre-charge / kill-switch safety loop
- Build Appendix K-compliant aluminum enclosure

## Notes on the files

- Datasheets and the rulebook are PDFs (binary), tracked normally.
- Spreadsheets (`.xls`, `.xlsx`) are tracked as binaries.
- For larger binaries you may later prefer Git LFS, but at this size plain git is fine.
