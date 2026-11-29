# Citation audit 1 (citations 1-39), fdm-design-rulebook

Method: every rulebook.md rule citing [N] was compared with the fetched text. All 39 sources have a fetched file with Status OK. Grade is per citation; a PARTIAL means at least one rule-claim attributed to the source is not entailed by it. Claim-level notes are under each citation.

## Summary

| Grade | Count |
|---|---|
| VERIFIED | 34 |
| PARTIAL | 5 ([4], [9], [14], [18], [27]) |
| INACCURATE | 0 |
| INACCESSIBLE | 0 |
| NOT FOUND | 0 |

Worst problems:
1. [27] rule 5.6: "4.2 mm gave ~90% of maximum pull-out, about 1400 N" merges two statements. Source: "At the small diameters the inserts held at around 1400 N" (the maximum) and "4.2 mm in CAD is the sweet spot ... the strength is still about 90% of the maximum". About 1400 N is the max, so 4.2 mm is about 1260 N.
2. [9] and [14] cited for rule 8.2 (warping worse in flat/broad parts, ABS/ASA/PC). Xometry says only "Nylon 12 parts with thicker geometries, flat or broad parts, and parts with uneven wall thicknesses will be prone to significant deviations or warp" (Nylon 12 only). Forge Labs has no warping text at all.
3. [4] rule 3.6 "thin walls under two lines may be ignored": source says only "walls thinner than a single perimeter extrusion width will likely still be ignored"; walls between 1 and 2 perimeters are handled by Detect thin walls.
4. [18] rule 3.1 labels 17.73/33.96 as "pure ABS": the review gives them only in a ZnO-nanorod row ("decreased from 33.96 MPa to 20.7 MPa when printed horizontally", "17.73 MPa to 7.41 MPa ... vertically"). Baseline-is-pure-ABS is an inference. The 23.8/38.8 pair is likewise a graphene-composite baseline. Arithmetic (52%, 61%, 50%, 87%) is correct.

## Per-citation

[1] Prusa modeling. VERIFIED. "between 45 and 60 degrees"; "up to 75° ... MK4S, CORE One/+, CORE One L"; "0.25 mm, the angle might be less than 45 degrees"; "use chamfer instead"; 0.45/0.9/1.35/1.8 mm; "at least 0.2 mm ... movable parts is at least 0.3 mm"; "PC, ASA, PETG"; "lower overhang angle look much better even with supports"; manifold text. Rule 2.4 pegs/tongue-and-groove are not in [1] (only splitting and gluing); rule says "Peg clearance is not sourced", acceptable.

[2] Prusa poor bridging. VERIFIED. "support island half-way through"; "try to avoid bridges and supports completely".

[3] Prusa supports. VERIFIED. "most horizontal slope (measured from the horizontal plane) ... (90=vertical)"; forced layers "very thin or poor footprint"; interface density, "Bigger XY separation ... easier to remove"; "check the preview and verify that all parts are either supported or at an overhang angle manageable".

[4] Prusa layers and perimeters. PARTIAL. Verified: "below 80% of the nozzle diameter (... 0.32 mm)"; "Original Prusa profiles always use a minimum of two perimeters"; "mostly defined by the number of perimeters (not the infill)"; 0.86 mm at 0.2 layer; top layers "0.3 mm layer height use 3 top layers, 0.1 mm ... 9". Not supported: "thin walls under two lines may be ignored" (rule 3.6), see above.

[5] MIT report. VERIFIED. "start to lose cohesion at 50°"; "fully capable of bridging to the maximum 25 mm"; "greater than 0.2mm provided sufficient clearance"; "15% ... sufficient structurally"; supports removed "bridge supports as well as the thin extrusions". Specimen was the Prusa test block (model not stated), consistent with rule 1.3 wording "older Prusa" only as the rulebook's reading.

[6] CNC Kitchen arc overhangs. VERIFIED. "1 to 2 mm/s"; "I don't think this replaces regular supports".

[7] Stratasys Direct 2017. VERIFIED. Wall table (0.25 mm slice -> 0.040 in = 1.02 mm; rulebook's 1.00 mm is the 2025 figure [8]); "Draft"; "fillets ... outer radius equal to the inner radius plus the wall thickness"; "lowest strength is in the Z-direction for both tensile and shear"; "not necessary to reduce wall thickness of a boss, rib, or gusset"; "Living hinges ... small number of cycles"; clearance Z = slice thickness, XY = default extrusion width; "fractionally undersized". Its warp text says warp "is not a common problem" (supports rule 8.2 caveat).

[8] Stratasys 2025. VERIFIED. 0.010 in slice -> 0.040 in (1.00 mm); "4x the layer"; "avoid threaded holes smaller than 0.15", or columns/posts smaller than 0.08"" (3.8 mm / 2.0 mm); dog point "around 0.040" (1.0 mm)"; heat-staked insert "minimum of 0.080" beyond the outer diameter" (2.03 mm); "dovetail connection"; ACME rounded roots.

[9] Xometry. PARTIAL (minor). Verified: "greater than 45 degrees from vertical"; "0.2" (5mm)" gaps; tabs print parallel to XY, vertical tabs "may break off between layers"; "1.2 - 1.5 mm" supporting walls; "thinner than twice the filament's thickness usually do not print"; holes "greater than 0.04" (1mm)"; rib 0.06" (1.5 mm); +/-0.010" or +/-0.002" per inch Z; fillets "largest fillet possible"; layer stepping "especially noticeable for shallow-angled and curved surfaces"; ASA "UV-resistant". Warp claim in 8.2 limited to Nylon 12 in the source.

[10] Hubs FDM design. VERIFIED. "unless the bridge is less than 5mm"; "At 45°, ... supported by 50% of the previous layer"; "45° chamfer or radius on all edges touching the build plate"; "pins ... less than 5mm diameter ... perimeter prints with no infill"; "print it undersized and then drill"; hole priority order "blind holes, ... smallest to largest diameters ... criticality"; elephant foot; ABS more vulnerable to warping.

[11] Hubs living hinges. VERIFIED. "0.4-0.6mm thick with a minimum of two layers"; "FDM Nylon 12"; "achieved 25 cycles before failure"; "hinge width rather than length is built up one layer at a time"; boiling-water anneal.

[12] Rigid Prints overhangs. VERIFIED. Table PLA 60/20, PETG 50/12, ABS 45/8, ASA 45/8; "working maxima at 0.2 mm layer height"; "Chamfer instead of fillet on downward-facing edges"; teardrop/hex; "10-15% to print time"; "90° overhang into ... 30°". Note: the page's figure caption says "Angles measured from the build plate" while the table says "from vertical"; the rulebook uses the table.

[13] Rigid Prints wall thickness. VERIFIED. Table 0.8/1.6, 1.0/1.6, 1.0/2.0, 1.0/2.0, 1.2/2.0, 1.2/2.0; "0.42 mm wide"; "Safe down to 0.8 mm"; "2 mm as the floor for any standalone protrusion"; "Match rib thickness to the outer wall".

[14] Forge Labs. PARTIAL (minor). Verified: min wall 1 mm; min pin 3 mm; min hole 0.5 mm; "Minimum Clearance 0.5 mm"; hinges 0.6 mm; press fit 0.1 mm + chamfer; ±0.3% (min ±0.25 mm); "Thicker layers typically result in better adhesion"; ribs "matched to part thickness"; threads "weak and not suitable for repeated use"; tongue and groove. Not supported: warping (rule 8.2 cites [14]; no warp text in the page).

[15] 3DMag bridging. VERIFIED. "no universal maximum span"; "confirm that the slicer actually classified the region as a bridge". Aggregator, supports only the generic points it is cited for.

[16] Llamas. VERIFIED. "tensile strength in the Z axis is usually between 50% and 70%" (PLA/PETG, no test); vertical hole compresses layers, horizontal "wedge effect. The part will split"; 45° tilt with supports; hotter, wider lines 0.6/0.8, metal reinforcement.

[17] 6C Proto. VERIFIED. "bending and tension run along the layer planes, even when that orientation costs more support material or print time"; boss in tension; "ribs and gussets are often more effective ... than increasing wall thickness"; "A rib standing across layers behaves like an additional layer boundary"; "Several perimeters carry more load than a moderate infill percentage". The phrase "80% infill cannot rescue a thin shell" (3.5) is the rulebook's gloss, not a quote.

[18] Polymers 2021 review (PMC8157110). PARTIAL. Numbers all present: 17.73 vs 33.96, 23.8 vs 38.8, 14.71 (X0Y90) vs 29.36 (X0Y0) PLA, 9.36 vs 10.8 ABS ("less affected by the build orientation"), "increased by 81% for T cold = 40°C", "50% infill is not as efficient as 100% and 20%". Issue: "pure ABS" label (see above).

[19] Mazlan 2023 (PMC9867140). VERIFIED. 1/2/3 walls 626.14/719.99/804.29 MPa; identical settings (20% infill, 2 walls, 0.20) specimens 2/8/11 = 876.75/719.99/566.78; layer height 474.06/566.78/739.36 (text says 736.39 in one sentence, table 739.36); infill 60% 994.73 > 80% 847.18; "glass transition ... only 60-65 degrees".

[20] Amza 2021 (PMC8659210). VERIFIED. M6, washers 12/7.5 mm, 5.07 N·m, 7 days, PLA 3.3%, PETG 11.5%, PETG UV up to 21.3%; UV-B 24 h, "equivalent to several months of outdoor exposure"; tensile PLA -5.3%, PETG -36%; "most of the deformation occurred within the first hours" (via the refs file); PLA Tg 55 °C stated; transparent PETG, "lack of added pigment". ±45° raster is in the table.

[21] Fictiv ribs. VERIFIED. 825.1 vs 1,288 psi, 0.03452 vs 0.3564 in, "deflects four times as much", "more than double" stress, three ribs "almost an order of magnitude", ribs perpendicular to supports far better; "Rib thickness should be 60-80% of wall thickness", height 3x (injection-molding context). Properties are ABS; "isotropic" is the rulebook's reading.

[22] UltiMaker. VERIFIED. Table PLA 20-30, PETG 25-40, ABS 30-50, PA 35-50, CF 15-25 "assume 2-3 perimeter walls"; "two extra perimeters often add more strength than raising infill from 20 % -> 30 %"; "20% and 40%"; lightning "non-functional"; sag/bulge.

[23] Sovol snap fits. VERIFIED. L/t 8:1-10:1 (PLA), 5:1-8:1 (PETG); taper 100%->50%; "0.5 and 1.0 times the beam thickness"; "0.20 mm to 0.40 mm per side"; lead-in 25-35°; flat arm orientation; vendor tip to switch PLA to PETG/ASA. Source gives retention 45-70°, not the 45-60° in rule 6.4 (that clause carries no specific [N]).

[24] Snapmaker hinges. VERIFIED. "0.2mm to 0.3mm"; "slight chamfer (a 45-degree angled cut)"; lay hinge flat.

[25] filamentspecs. VERIFIED. σ max = 6FL/(bh²); "HDT data should not be used to predict elevated-temperature endurance"; 90°C/2 h lowest creep; 60°C best, "75% reduction" (5-hour anneals); Tg/HDT/Vicat "None is a universal onset temperature for creep".

[26] sfmth. VERIFIED. 43.53 -> 36.8 MPa at 2% strain, 1 h (~15.5%); creep modulus 1040 MPa at 170 h, ~20 °C, "still creeping", "well below ... glass transition", one specimen. "Most creep in first hours" is from [20], not [26].

[27] CNC Kitchen heat-set datasheets. PARTIAL. Verified: "about 0.25 mm smaller than designed" on CORE One L, PolySonic PLA; "4.2 mm in CAD is the sweet spot"; "major drop ... between 4.1 and 4.2 mm" on drilled samples; burr up to 4.0 (4.1 slightly); "just be pre-seated with a bit of resistance"; causes list. Issue: 1400 N attribution (see above).

[28] CNC Kitchen threaded inserts 2019. VERIFIED. "error was 0.1 mm"; Ruthex 181 kg, eBay 157, cheap 39; direct screw 142 kg; 3-4 Nm bolt shear; ~1 Nm direct; ASA rotation; 2.7 mm hole; Prusa i3 Mk2.5, 0.15 mm, 100% infill, Prusament PLA.

[29] CNC Kitchen tips. VERIFIED. 225/245/265 °C, +10-20 °C, 90% melt, blind hole ~1 mm deeper; horizontal holes smaller at top "due to material hanging down".

[30] Sculpteo. VERIFIED (for what is cited). MJF PA12; 477 N (M2 short) to "more than 1 800 N"; safety factors 2-3 / 3-5 or higher. The rulebook's remark that its wall formula contradicts its table was not checked.

[31] Formlabs. VERIFIED. "at least 1/4"-20 or M6"; pocket "easily accessible"; SLA/SLS preferred over FDM.

[32] MachinistCalcs. VERIFIED. Diametral vs radial (0.22 vs 0.11); "20 mm calibration does not establish accuracy for a 3 mm hole or a horizontal bore"; double-correction warning; "Why not scale the whole part?"; STL has no units.

[33] Industrial Maker. VERIFIED. inradius = r·cos(π/n); 10 mm, n=12 -> 9.659 mm (0.341 diametral); n=36 -> 0.019 mm; 5.10/cos(3.75°) = 5.1109; defaults $fa=12; eps=0.02; fit table -0.10 / +0.08 / +0.18 as listed. $fs=2 default not on this page (comes from [51]).

[34] Prusa forum hole compensation. VERIFIED. "10 mm ... 9.7 mm, and the smaller the hole, the greater the deviation"; "smaller by 0.2 or 0.3 mm ... Prusament, fiberlogy or Print-Me"; 5.72 mm thread fit through 6 mm.

[35] Prusa forum screws and nuts. VERIFIED. "sized at 0.21, so just above my usual layer height"; "M6 nuts without any supports at least", "up to M8" PETG; "Printed threads will survive 3-4 screw changes"; "as small as M3" for light use.

[36] Prusa forum threads. VERIFIED. external "MINIMUM MAJOR DIAMETER", internal "MAXIMUM MAJOR DIAMETER".

[37] Markforged. VERIFIED. ".05-.08 mm gap on all sides" on Mark Two; M5 measured 7.85 x 3.85 vs 8 x 4; "square nuts are actually much more suited"; no fillet/chamfer in cavity.

[38] Prusa elephant foot. VERIFIED. "Values around 0.2 mm"; "turned on by default" in official profiles; STL with chamfer double compensation; ASA "4 or 5 layers".

[39] Prusa skirt and brim. VERIFIED. "Tall objects with a small base"; "at least a 3 mm brim".

## Grade Ledger
[1] VERIFIED
[2] VERIFIED
[3] VERIFIED
[4] PARTIAL
[5] VERIFIED
[6] VERIFIED
[7] VERIFIED
[8] VERIFIED
[9] PARTIAL
[10] VERIFIED
[11] VERIFIED
[12] VERIFIED
[13] VERIFIED
[14] PARTIAL
[15] VERIFIED
[16] VERIFIED
[17] VERIFIED
[18] PARTIAL
[19] VERIFIED
[20] VERIFIED
[21] VERIFIED
[22] VERIFIED
[23] VERIFIED
[24] VERIFIED
[25] VERIFIED
[26] VERIFIED
[27] PARTIAL
[28] VERIFIED
[29] VERIFIED
[30] VERIFIED
[31] VERIFIED
[32] VERIFIED
[33] VERIFIED
[34] VERIFIED
[35] VERIFIED
[36] VERIFIED
[37] VERIFIED
[38] VERIFIED
[39] VERIFIED
