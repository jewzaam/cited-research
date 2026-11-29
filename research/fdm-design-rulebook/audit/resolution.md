# Audit resolution (2026-11-29)

Three sonnet audit agents (citations 1-39, citations 40-78, consistency) read only the produced files. Results: citations 70 VERIFIED / 8 PARTIAL / 0 INACCURATE / 0 INACCESSIBLE; consistency 4 FAIL / 16 WARN. Raw reports: [citation-audit-1.md](citation-audit-1.md), [citation-audit-2.md](citation-audit-2.md), [consistency-review.md](consistency-review.md). Their text shows the state at audit time.

**Status: RESOLVED** in rulebook.md / README.md:
- Wall rules (1.2-1.6 mm vs 0.45 mm multiples): 3.7, checklist B1 and README now give 1.35-1.80 mm (Prusa line) and 1.26-1.68 mm (Bambu line).
- M3 insert "~1400 N" at 4.2 mm: corrected to ~90% of a ~1400 N maximum (~1260 N); 5.7 now reconciles 181 kg, 142 kg and 1400 N and explains why 5.8's "inserts stronger" is about torque and reuse.
- Rule 1.3 "older Prusa": model is not stated; reworded.
- Tags corrected: 1.1 (angle reference assumed), 4.2, 4.9, 6.5, 7.4, 10.6. 7.2 now says no ABS HDT was fetched.
- 3.1: "pure ABS" label removed (baseline rows of composite studies); Raut 93% point added. 3.6: Prusa's actual "ignored" wording. 8.2: warp statements attributed to the right sources (Xometry's is Nylon 12). 5.11/7.1/7.9: unsourced claims marked or removed. 3.16, 4.1, 4.6, 1.6 gained the caveats the reviewer asked for.

**Disputed by the author, kept:** the citation audit graded [51] PARTIAL because it did not find "inscribed" on the OpenSCAD 2D page; the fetched page does say "the polygon is inscribed within the circle" (regular-polygon/circle section), so rule 4.5 stands (the facet-loss figures are re-computed arithmetic).

**Open (documented, not fixable from fetched sources):** [67] Fictiv calculator gives the method but the ε = 1.5·h·y/L² formula is on [76]; rule 6.4 cites both. Tier labels for [68]-[73] ("2/3" in the references) are shown as tier 3 in citations.md.
