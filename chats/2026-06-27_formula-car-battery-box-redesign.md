# Formula Car — Battery Box Redesign & Pack/Drivetrain Matching

- **Date:** 2026-06-27
- **Original conversation:** https://claude.ai/chat/2dd74a9d-bed5-4a6a-9541-cd51f1f93a8d
- **Note:** This is a structured summary of the conversation, not a verbatim transcript.

---

## Topic

Two interconnected engineering challenges: rebuilding the battery enclosure and
checking whether the existing pack is properly matched to the drivetrain. Vehicle
governed by SCCA Appendix K.

## Enclosure

- Existing box is **plastic-welded HDPE**.
- Key correction: **Appendix K §2.3.C requires a metallic structural layer** —
  minimum **0.125" total wall thickness**, or a composite with at least
  **0.059" aluminum** or **0.035" steel**. HDPE is non-compliant regardless of
  build quality.
- Professional solution: **TIG-welded or folded aluminum shell** with an internal
  **Nomex or Kapton dielectric liner** for electrical isolation.
- Additional requirements:
  - Chassis ground bonding **under 300 mΩ**
  - Primary fuse **inside the enclosure**
  - Crash-rated mounting
- Reference standard: **FSAE accumulator container builds**.

## Battery / drivetrain matching

- Cells: **GBS-LFMP60Ah** prismatic LiFeMnPO4.
- Drivetrain: **HPEVS AC-20** motor on a **Curtis 1238** controller, 96V nominal,
  up to **650A** draw.

### Compatibility analysis
- Cells are Appendix K compliant (prismatic, bolted terminals).
- In a single series string (**30S1P**), each cell carries the **full 650A** pack
  current = **10.8C**, exceeding both the **3C continuous (180A)** and
  **10C pulse (600A)** ratings.
- Recommended interim fix: controller current limit ≈ **500A** for a 1P config
  (~83% of the 600A pulse ceiling as a derating margin), costing ~**23% of peak
  power**.
- Proper fix: **30S2P** configuration — halves per-cell current to **325A (5.4C)**,
  resolving both the C-rate overage and voltage sag.

### Worked 500A calculation (full work shown in original)
1. Series-string current principle (full pack current through every cell in 1P)
2. C-rate → ampere conversion
3. Pulse-ceiling derating math
4. Independent voltage-sag validation (~35 mΩ estimated pack internal resistance, 1P)
5. Power penalty of the derate

## Open questions
- How many cells are actually on hand?
- Car's current rolling weight with driver?

(Both needed to finalize 1P vs 2P.)
