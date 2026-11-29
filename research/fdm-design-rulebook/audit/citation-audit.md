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

# Citation audit 2 (citations [40]-[78])

Scope: rulebook.md rules citing [40]-[78], checked against the fetched text in `.tmp-cited-research/fdm-design-rulebook/fetched`. Every source in scope has a fetched file with Status OK.

## Summary

| Grade | Count | Citations |
|---|---|---|
| VERIFIED | 36 | all others |
| PARTIAL | 3 | 51, 62, 67 |
| INACCURATE / NOT FOUND / INACCESSIBLE / DRIFT | 0 | none at source level (clause-level misses are listed in the notes below) |

Clause-level problems inside otherwise-verified sources, in order of importance:

1. **[51] Wikibooks 2D subsystem** has no "inscribed polygon" statement. Rule 4.5 tags "inscribed" as C (two sources); only [33] says it, so that tag is S.
2. **[62] insertguide** does not mention a "metal compression limiter". It only says "Use washers or load-spreading features when appropriate." Rule 5.11 says the limiter is "a common rule, unsourced here except a T4 page". The page does not support it.
3. **[67] Fictiv calculator** gives no formula. Rule 6.4 cites it for the strain formula; the page only says "classical cantilever approximation". The formula ε = 1.5·h·y/L² is on [76] Lyramaker.
4. **Rule 7.9 / [55]**: the A1 spec page lists "ABS, ASA, PC, PA, PET, Carbon/Glass Fiber Reinforced Polymer: Not Recommended" and bed max 100 °C. It does not say "open frame". Minor.
5. **Rule 7.1 / [41]**: "Higher than the datasheets because the load is low" is the rulebook's inference. CNC Kitchen reports only the temperatures at which the parts gave way and failed.

The section 7 datasheet table, the ISO tables (5.1, 5.4, 5.5) and the Bambu build volumes (8.1) all match their sources value for value. Details follow.

## Datasheet table, rulebook section 7 (checked cell by cell)

| Material | Rulebook | Source text | Result |
|---|---|---|---|
| Prusament PLA [42] | HDT 55/55 | "Heat Deflection Temperature (0.45 MPa) [°C] 55 ISO 75" and "(1.80 MPa) 55". No Tg or Vicat is given. | match |
| Bambu PLA Basic [45] | 57/54, Tg 60, Vicat 57, annealed 55 °C 8 h | "Glass Transition Temperature DSC 60 °C", "Vicar Softening 57 °C", "HDT 1.8 MPa 54 °C", "0.45 MPa 57 °C", "specimens were annealed and dried at 55 °C for 8 h" | match |
| Prusament PETG [43] | 68/68 | "(0.45 MPa) 68", "(1.80 MPa) 68" | match |
| Polymaker PETG [46] | 78/75, Tg 81, Vicat 84 | "ISO 75 0.45MPa 78°C", "ISO 75 1.8MPa 75°C", Tg "DSC ... 81°C" (the decomposition row reads N/A), "ISO 306 84°C" | match. The Tg pairing relies on extraction order, which the rulebook states. |
| Prusament ASA [44] | 93/86 | "(0.45 MPa) 93", "(1.80 MPa) 86" | match |
| Polymaker ASA [47] | 103/100, Tg 98, Vicat 105 | "Glass transition temperature DSC 98 °C", "Vicat 105 °C", "1.8MPa 100 °C", "0.45MPa 103 °C" | match |

Other cells that cite the datasheets:
- Interlayer adhesion 17±3, 18±4 and 11±1 MPa are exact.
- Yield elongation of PLA 2.9/3.2, PETG 5.1 and ASA 3.4/3.8 is exact.
- "brim not necessary in general" is on the PLA and PETG sheets.
- "3 mm brim (or taller)" is on the ASA sheet.

## Per-citation results

- **[40] Prusa warping: VERIFIED.** "mostly when printing with high-temperature materials such as PC Blend, ASA or ABS"; "orient the problematic parts ... towards the center of the heatbed"; "a tiny cylinder ... only a few layers tall". Supports rules 1.11 and 8.3.
- **[41] CNC Kitchen comparison: VERIFIED.**
  - "Overhangs looked great up to 55° and started to degrade at 65°".
  - "PLA gives at 60 °C ... totally failed 5 °C later", PETG 80/85, ASA "soften at 110 ... 120".
  - Bridging: PLA best, PETG worse, ASA last.
  - ASA "contracts more during cooling" is qualitative, as the rulebook says.
  - Note 5 above applies.
- **[42] Prusament PLA TDS: VERIFIED.** See the table.
- **[43] Prusament PETG TDS: VERIFIED.**
- **[44] Prusament ASA TDS: VERIFIED.**
- **[45] Bambu PLA Basic TDS: VERIFIED.** Also "Max Overhang Angle 55°", "Max Bridging Length 30 mm", "some prints may deform and warp after annealing". Supports rules 1.2, 1.6, 7.3 and 7.5.
- **[46] Polymaker PETG: VERIFIED.**
- **[47] Polymaker ASA: VERIFIED.**
- **[48] MCAD teardrop: VERIFIED.** "teardrop shape at the appropriate angle to prevent overhangs greater than 45 degrees"; `flat_teardrop` is a "flat/truncated teardrop".
- **[49] tommy.sh: VERIFIED.** "a sacrificial, solid bridge over the cavity ... drill out the excess plastic or carefully melt it back". No layer count is given; the "1-2 layers" figure comes from a [50] comment.
- **[50] Hackaday: VERIFIED.** "sequential overhangs ... 2 or 3 bridging layers ... second set of bridges at 90°". A comment says "make a layer which is ~1 or 2 layer heights".
- **[51] OpenSCAD 2D subsystem: PARTIAL.** `circle(); yields: circle($fn = 0, $fa = 12, $fs = 2, r = 1)` supports the defaults. "Inscribed" is not in the text; a search for "inscrib" returns nothing.
- **[52] saej.in: VERIFIED.** "This bound is exactly ceil(360/$fa)"; "halving the minimum facet size can increase the rendering time 16-fold". The page advises against `$preview`-based facet switching, which rule 10.2 recommends via [54]; the 16× caveat is noted in the rule.
- **[53] OpenSCAD cheat sheet: VERIFIED.** "$preview true in F5 preview, false for F6".
- **[54] hunsley.io: VERIFIED.** `$fn = $preview ? 16 : 64`; `eps = 0.01`; common faces in the same plane; "can knacker your preview rendering". The F6 and console-warning advice and the 0.02 mm figure are not on this page.
- **[55] Bambu A1 specs: VERIFIED.** "Build Volume: 256mm*256mm*256mm"; see note 4.
- **[56] Bambu X1C PDF: VERIFIED.** "Build Volume(W D H) 256 x 256 x 256 mm³".
- **[57] Bambu compare: VERIFIED.**
  - H2D: single nozzle 325*320*325, dual 300*320*320.
  - X2D: main nozzle 256*256*260, dual nozzle 235.5*256*256.
  - P2S: 256*256*256.
  - The column-to-printer mapping is by order on the page.
- **[58] PMC10146359: VERIFIED.**
  - "alternating exposure to frost at −18 °C and room temperature at 21 °C ... 130 such cycles".
  - Outdoor 98 days, "−5 at night and 10 °C during the day".
  - "no statistically significant changes ... with the exception of ABS Fillamentum, where the tensile strength was reduced". The table gives 38.50 to 36.30 MPa, so 2.2 MPa is derived arithmetic.
  - "fractured without any shape deformation".
- **[59] Springer cryogenic: VERIFIED.** "PLA samples with code 18 CT showed the greatest decrease in impact strength, decreasing by 15.63%". The page is abstract only and conditions are not given, as the rulebook says.
- **[60] printcal: VERIFIED.**
  - "A 1.2 mm CAD wall does not automatically become three 0.4 mm lines".
  - "0.45 mm for one perimeter, 0.90 for two and 1.35 for three".
  - The table gives 1.68-1.92 mm for four perimeters.
- **[61] Prusa forum wall thickness: VERIFIED.** "default perimeter width for a 0.4mm nozzle, is 0.45mm ... 2 perimeter ... 0.9mm ... 3 perimeter ... 1.3mm".
- **[62] insertguide: PARTIAL.** See note 2. Washers and load-spreading are supported. The preload-drop mechanisms are generic (settling, embedding), with no numbers, as the rulebook says.
- **[63] Polymaker moisture conditioning: VERIFIED.**
  - "lower tensile strength and a lower bending modulus ... higher Charpy impact strength and higher elongation".
  - "grow"; "humid climate for 48 hours"; "Leave your print out for 2 weeks".
  - "unable to give a standard for dimensional change", which matches the rulebook's "no sourced growth percentage".
- **[64] All3DP Tg: VERIFIED.** "Glass transition sits at 55-60 °C for PLA, 80-85 °C for PETG and 100-110 °C for ABS"; "Heat deflection temperature, not Tg, indicates how a finished part holds shape".
- **[65] 3DSolved: VERIFIED.**
  - Table: PLA 60-65, PETG 80-82, Nylon 70-80, ASA 100, PC 147, ABS 105.
  - "Tg 60C ... annealed at 90C ... increased to 110C", the informal claim that rule 7.5 correctly flags.
- **[66] Prusa forum corner warp: VERIFIED.** "Mickey Mouse ear ... Z to your first layer height ... a quarter of it overlaps".
- **[67] Fictiv snap-fit calculator: PARTIAL.** See note 3. It supports "classical cantilever approximation", a force estimate and yield strain εy ≈ σy/E.
- **[68] engineeringhardware ISO 4032: VERIFIED.** Columns are pitch, s, e, m, style-2 m.
  - M3 5.5/6.01/2.4
  - M4 7.0/7.66/3.2
  - M5 8.0/8.79/4.7 (style 2: 5.1)
  - M6 10.0/11.05/5.2 (5.7)
  - M8 13.0/14.38/6.8 (7.5)
  - M10 16.0/17.77/8.4 (9.3)
- **[69] Wermac: VERIFIED.** Same s max, e min and m max values for M3 to M10. It has no style-2 data, which is given only by [68].
- **[70] mechcodex ISO 273: VERIFIED.** Fine / medium / coarse:
  - M3 3.2/3.4/3.6
  - M4 4.3/4.5/4.8
  - M5 5.3/5.5/5.8
  - M6 6.4/6.6/7.0
  - M8 8.4/9.0/10.0
  - M10 10.5/11.0/12.0
- **[71] hexvaro: VERIFIED.** Identical values, with the same series. The rulebook correctly says it is not independent of [70].
- **[72] engineeringhardware ISO 4762: VERIFIED.** dk/k:
  - M3 5.5/3.0
  - M4 7.0/4.0
  - M5 8.5/5.0
  - M6 10.0/6.0
  - M8 13.0/8.0
- **[73] Engineers Edge ISO 4762: VERIFIED.** Head diameters are 5.5, 7.0, 8.5, 10.0 and 13.0, with head height equal to nominal size for M3 to M8. The page does not say whether dk is a maximum, which the rulebook states.
- **[74] Bambu P1S PDF: VERIFIED.** "Build Volume(W × D × H) 256 x 256 x 256 mm³".
- **[75] Practical Precision: VERIFIED.**
  - "too tight can create stick-slip".
  - The collet-style has reliefs "spaced approximately 120 degrees apart".
  - "the deformed lens cell is clearly egg shaped" (basic clamp).
  - 0.05 mm diametral clearance, "0.2% of the nominal OD", gives "two distinct high-pressure points ... at about 120 degrees".
  - "Longer engagement ... desirable"; yield check.
  - The page is metal FEA, as the rulebook states.
- **[76] Lyramaker: VERIFIED.**
  - Strain table: PLA 2.0/1.2, PETG 3.5/2.2, ABS/ASA 3.0/1.8, PA 6.0/4.0, PC 4.0/2.5.
  - Worked example 3.0%, 1.33%, 0.75%.
  - "force ... proportional to the thickness cubed".
  - "0.2–0.3 mm" clearance; "about 73°"; repeated ≈ 60% of one-time.
- **[77] Wikipedia second moment of area: VERIFIED.** "I x = ... = b h 3 / 12" for the rectangle.
- **[78] Engineering Toolbox cantilever: VERIFIED.** "δ B = F L 3 / (3 E I)"; "σ max = y max F L / I".

## Grade Ledger
[40] VERIFIED
[41] VERIFIED
[42] VERIFIED
[43] VERIFIED
[44] VERIFIED
[45] VERIFIED
[46] VERIFIED
[47] VERIFIED
[48] VERIFIED
[49] VERIFIED
[50] VERIFIED
[51] PARTIAL
[52] VERIFIED
[53] VERIFIED
[54] VERIFIED
[55] VERIFIED
[56] VERIFIED
[57] VERIFIED
[58] VERIFIED
[59] VERIFIED
[60] VERIFIED
[61] VERIFIED
[62] PARTIAL
[63] VERIFIED
[64] VERIFIED
[65] VERIFIED
[66] VERIFIED
[67] PARTIAL
[68] VERIFIED
[69] VERIFIED
[70] VERIFIED
[71] VERIFIED
[72] VERIFIED
[73] VERIFIED
[74] VERIFIED
[75] VERIFIED
[76] VERIFIED
[77] VERIFIED
[78] VERIFIED
