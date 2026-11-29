# Consistency review: fdm-design-rulebook

Scope: rulebook.md, README.md, citations.md, references/*.md (7 files). Reviewer had no research context. Citation spot-check covered well over 50% of the rules (all IDs in sections 1-10 were mapped against citations.md; numbers were checked against the references files). Arithmetic marked (d) was recomputed.

## Summary

| # | Severity | Grade | Issue |
|---|---|---|---|
| 1 | CRITICAL | FAIL | Wall rules contradict each other: "3-4 perimeters (1.2-1.6 mm)" and checklist B1 "3 perimeters or 1.2 mm" vs whole-multiple-of-0.45 rule |
| 2 | MODERATE | FAIL | M3 insert "~1400 N" attached to the 4.2 mm hole, but source says 1400 N is the maximum at smaller holes; 4.2 mm gives ~90% of it |
| 3 | MODERATE | FAIL | 1.3 says the MIT print was on an "older Prusa"; the references say the model is not stated |
| 4 | MINOR | FAIL | Broken link: rulebook section 11 links `report.md`, which does not exist |
| 5 | MODERATE | WARN | 3.16 layer-height claim lies inside the scatter that 3.5 reports for identical settings |
| 6 | MODERATE | WARN | Pull-out disagreement (1400 N vs 181 kg = ~1775 N vs direct screw 142 kg = ~1393 N) is not surfaced in the rulebook; 5.8 "inserts stronger" conflicts with 5.7 pull-out |
| 7 | MODERATE | WARN | 1.1 tagged C: the 50% explanation is Hubs only, and "45° from vertical" is an assumed reading of sources that state no convention |
| 8 | MODERATE | WARN | 7.2 gives "ASA/ABS (HDT 86-103 °C)"; no ABS HDT was fetched, only ASA values |
| 9 | MODERATE | WARN | Clearance basis (per side vs diametral) is unresolved in the rules that apply it (4.6, C2, 6.5, 6.7), and stacking with the 4.1 hole allowance is not addressed |
| 10 | MINOR | WARN | 4.9 tagged C, while 1.8 tags the identical chamfer rule S; both rest on Hubs [10] |
| 11 | MINOR | WARN | 4.2 tagged C, but the cause list is one tester's list [27] |
| 12 | MINOR | WARN | 6.5 tagged C, but both sources are vendor blogs with no test basis |
| 13 | MINOR | WARN | 7.4 tagged C, but [26] is AI-assisted synthesis and [64] is summary-only |
| 14 | MINOR | WARN | README "Strength of evidence" column says "Corroborated" for overhang and wall rows that the rulebook tags D or C-with-assumption |
| 15 | MINOR | WARN | 3.1 omits the Raut data point (z 33.00 vs x 35.45 MPa, ~93%) and the "inference from header" caveat on the ABS baselines |
| 16 | MINOR | WARN | 4.1 recommends +0.2 mm while the newest measurement (0.25 mm under) is larger |
| 17 | MINOR | WARN | 3.7 gives Stratasys 0.25 mm slice -> 1.00 mm; reference says 1.02 mm |
| 18 | MINOR | WARN | 1.6 omits UltiMaker 10 mm and the 33-37 mm study from the bridge disagreement |
| 19 | MINOR | WARN | 3.16 table value 739 MPa vs text 736.39 MPa not noted; 10.6 tagged C on spec pages, which do not state the rule; 4.12 "droop on horizontal roofs, tolerance of bought hardware" has no citation |
| 20 | MINOR | WARN | Citations tiers: [68]/[69] and [72]/[73] are tier 3 vs 2 inconsistently relative to the reference files ("2/3") |

Counts: FAIL 4, WARN 16.

---

## 1. Wall rules contradict each other (CRITICAL)

- Files: rulebook.md 3.6, 3.7, 10.5, checklist B1; README.md row "Wall".
- 3.6: wall = whole number of line widths, 0.45 / 0.90 / 1.35 / 1.80 mm for 1-4 perimeters; "A 1.2 mm CAD wall does not reliably become three 0.4 mm lines."
- 3.7 and README: "3-4 perimeters (1.2-1.6 mm)". At the 0.45 mm line width used in 3.6, 3-4 perimeters = 1.35-1.80 mm (d). 1.2-1.6 mm is the 0.4 mm-line value, and it is also the Rigid Prints 4-line figure (1.6 mm, 0.42 mm lines). Two different line widths are mixed in one rule.
- Checklist B1: "structural walls >= 3 perimeters or 1.2 mm; nothing under 0.45 mm". 1.2 mm is not a whole multiple of 0.45 mm, so B1 contradicts its own first clause and 3.6. It also differs from 3.7, whose header says structural minimum is >= 2 perimeters (~0.9 mm) and 3-4 only for load-bearing/handled parts; 10.5 says "structural walls per 3.7".
- Expected: one line-width basis (0.45 mm: 1.35-1.80 mm), and B1 aligned with 3.7 (2 minimum, 3-4 for load-bearing).
- Grade: FAIL. **Status:** OPEN

## 2. 1400 N attached to the 4.2 mm hole

- Files: rulebook.md 5.6; README.md row "M3 heat-set insert" ("4.2 mm CAD hole in PLA, ~1400 N pull-out").
- tolerances-fasteners.md F1: ~1400 N is what inserts held "at the small diameters" (holes 3.6-4.6 mm tested). F2: at 4.2 mm as-printed, strength is "about 90% of the maximum". So 4.2 mm gives roughly 1260 N (d), not 1400 N. 5.6 reads "gave ~90% of maximum pull-out, about 1400 N", which is ambiguous; the README states it flatly.
- Fix: "max ~1400 N; ~90% of that (~1260 N, est.) at 4.2 mm".
- Grade: FAIL. **Status:** OPEN

## 3. "older Prusa" in 1.3

- File: rulebook.md 1.3 ("One MIT group print on an older Prusa lost cohesion at 50°").
- References (orientation A1-08, tolerances T19): "One Prusa printer ... model not stated". "Older" is not sourced.
- Grade: FAIL (unsourced qualifier stated as fact). **Status:** OPEN

## 4. Broken link

- File: rulebook.md section 11, last bullet: `[report.md](report.md)` "when generated". No report.md exists in the deliverable directory. README and rulebook also link `audit/`, which holds only this review at the time of writing.
- Grade: FAIL (minor). **Status:** OPEN

## 5. Layer-height strength vs measurement noise

- Rulebook 3.5 reports that three specimens at identical settings (20% infill, 2 walls, 0.20 mm) gave 877 / 720 / 567 MPa. 3.16 then cites 474 / 567 / 739 MPa for 0.12 / 0.20 / 0.28 mm from the same paper [19] as evidence that "thicker layers stronger". The 0.20 mm value (567) is one of the three noisy repeats; the whole layer-height effect is inside the repeat scatter. 3.16 is tagged D, but the weakness of the study is not carried over. strength-large-flat-efficiency.md line 102 also records that specimen 12 is 739.36 in the table and 736.39 in the text.
- Grade: WARN. **Status:** OPEN

## 6. Pull-out figures not reconciled

- 5.6 (CORE One L, 2026, ~1400 N, many walls) and 5.7 (Mk2.5, 2019, 100% infill: Ruthex 181 kg = ~1775 N, direct-screwed M3 142 kg = ~1393 N) use different tests; tolerances-fasteners.md line 152 flags the magnitude difference, the rulebook does not.
- 5.8 says inserts and embedded nuts are stronger than printed or tapped threads (Stratasys), while 5.7 shows pull-out of a direct-screwed M3 in PLA about equal to an insert (reference line 151 reconciles: torque and reuse favour inserts). The rulebook does not state that reconciliation.
- Grade: WARN (contradiction transparency). **Status:** OPEN

## 7. Overhang 45° tagged C

- 1.1: sources [9], [10], [1]. Xometry states "from vertical"; Hubs and Prusa (45-60°) state no convention; the front matter says they are "read here as from vertical", an assumption. The "supported by about 50% of the one below" explanation is Hubs only (orientation reference line 55 notes the geometric inference is not sourced). Tag C is generous; the independent corroboration is on the number, not on the convention.
- Grade: WARN. **Status:** OPEN

## 8. ABS HDT

- 7.2 and README "ASA/ABS (HDT 86-103 °C)". The HDT table has no ABS entry; clamps-snaps-materials-heat.md line 197 says no ABS HDT was fetched, and ABS appears only with Tg 100-110 °C (tier 3-4). Only ASA is HDT-backed.
- Grade: WARN. **Status:** OPEN

## 9. Clearance basis

- 4.6 admits "per side vs diametral is not stated by most sources"; then C2 "Moving fits >= 0.3 mm" and README "0.3 mm" apply it without basis. Sovol is explicitly per side (0.20-0.40), Lyramaker 0.2-0.3 is unspecified, Prusa 0.3 is unspecified. 4.1 adds +0.2 mm diametral to holes; whether 4.6's 0.3 mm is on top of that is not stated (and 4.4 warns against double compensation). 6.5 says snap clearance 0.2-0.3 is "consistent with 4.6" although 4.6 recommends 0.3 and 6.7 shows 0.2-0.3 as a T4 value; the 0.2 end sits below the recommended floor.
- Grade: WARN. **Status:** OPEN

## 10-13. Tags

- 10: 1.8 (chamfer on bed-contact edges, [10]) is S; 4.9 (same chamfer fix, [10], [38]) is C. [38] is the Prusa slicer compensation page and does not recommend a chamfer.
- 11: 4.2 "Causes (tester's list)" is [27]; [10], [29], [32] corroborate parts only.
- 12: 6.5 [76] Lyramaker (T3, no test) and [23] Sovol (T4, no test).
- 13: 7.4 [25] filamentspecs, [26] AI-assisted synthesis, [64] summary only.
- Grade: WARN each. **Status:** OPEN

## 14. README evidence column

- "Overhang ... Corroborated" (rulebook 1.1 C with assumed convention, 1.2 D); "Wall ... Corroborated" (3.6 C, 3.7 D, and issue 1). Header row "Hole: Tested on two printers; disputed range" is consistent with rulebook.
- Grade: WARN. **Status:** OPEN

## 15-19. Smaller numeric and completeness items

- 15: 3.1 uses ABS 52%/61% and PLA 50% with the "inference from header" caveat dropped (strength reference B3-02). Raut z 33.00 vs x 35.45 MPa is not mentioned beside the Hernandez 87% counter-example.
- 16: 4.1 "start with +0.2 mm" vs the 2026 measurement of 0.25 mm under; the range 0.1-0.3 covers it, but the default sits below the most recent measurement.
- 17: 3.7 "0.25 mm slice -> 1.00 mm"; orientation A10-07 gives 1.02 mm (0.18 -> 0.71, 0.25 -> 1.02, 0.33 -> 1.32).
- 18: 1.6 lists Hubs 5, Rigid 20/12/8/8, MIT 25, Bambu 30 but omits UltiMaker 10 mm and the 33-37 mm study (via [15]) that the reference disagreement section lists.
- 19: 3.16 "474/567/739" vs text 736.39 (see 5); 10.6 tag C cites bed spec pages [55] [56] [74], which do not state the check rule; 4.12 "droop on horizontal roofs, tolerance of bought hardware" carries no source (partly 4.2/T8).
- Grade: WARN each. **Status:** OPEN

## 20. Citation tier inconsistencies

- citations.md [68], [69] tier 3 while the fasteners reference rates the two ISO 4032 sources "2/3"; [72] tier 3 vs [73] tier 2 for the same ISO 4762 values. Immaterial to numbers.
- Grade: WARN. **Status:** OPEN

---

## Verified consistent

Numbers (rulebook/README vs references):
- HDT table (7): Prusament PLA 55/55, PETG 68/68, ASA 93/86; Bambu PLA 57/54, Tg 60, Vicat 57, annealed 55 °C 8 h; Polymaker PETG 78/75, Tg 81, Vicat 84; Polymaker ASA 103/100, Tg 98, Vicat 105. Oven sag 60/65, 80/85, 110/120.
- ISO 4032 nut table M3-M10 (s, e, m) and ISO 4033 style-2 thickness (5.1, 5.7, 7.5); ISO 273 fine/medium/coarse table; ISO 4762 values; Bambu 256^3, H2D 325x320x325 / 300x320x320, X2D 256x256x260 / 235.5.
- Z/XY percentages (52, 61, 50, 87%) recompute; PLA wall modulus 626/720/804 and scatter 877/720/567; infill 80% < 60%.
- Hole undersize (0.1 mm Mk2.5 2019, 0.25 mm CORE One L 2026), clearances (Prusa 0.3, Forge 0.5/0.6/0.1, MIT >0.2, Sovol 0.2-0.4, Snapmaker 0.2-0.3), Xometry/Forge tolerances, 5.7 pull-out and torque numbers, 5.6 hole depth and iron temperatures, 3.15 2.03 mm (0.080 in).
- Snap-fit strain table and worked examples (3.0%, 1.33%, 0.75%), 73° lock angle (atan(1/0.3) = 73.3 deg), Lyramaker arithmetic; preload losses 3.3% (recomputes 3.0%), 11.5% (11.4%), 21.3%; UV -5.3% / -36%; cold-cycle numbers (130 cycles, -18 to 21 °C, 98 days, ~2.2 MPa).
- Formulas (d): 4.5 inscribed-polygon numbers (9.659 mm, 0.019 mm, 5.1109 mm, 0.0012 r) all recompute; 8.4 k = E b h^3 / (4 L^3), 8x / 2x / 1/8 correct; 3.14 sigma = 6FL/(b h^2); 3.6 line-width multiples 0.45/0.90/1.35/1.80.
- Citation numbers [1]-[78] map to the right sources in all rules checked; no orphan citation in citations.md (all 78 are used); inline "(6C)" / "(21)" in 8.5 use a non-bracket form but resolve to [17] and [21].
- Checklist items A1-E3 each point to existing rules and agree with them, apart from B1 (issue 1). Section 11 gaps match the README "What is not known" list.
- Disagreements surfaced with both sides and conditions: overhang (1.2, 1.3), bridge (1.6), brim (1.9), hole undersize (4.1), clearance (4.6), wall basis by printer class (3.7), pin size (3.9), ribs (3.10, 8.5), HDT vs oven test (7.1), PLA Tg (7.3), fillet vs chamfer (2.1), PETG vs PLA relaxation (6.2). Unsourced items are tagged U (shrinkage, usable bed area, web size, friction liners, nut slot).
