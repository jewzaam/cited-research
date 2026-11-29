# Group D analysis: clamps/snaps/hinges (dim 6) and materials/heat (dim 7)

Source base: only fetched files with `Status: OK`. Tier key: 1 peer-reviewed/institutional, 2 manufacturer/established reference/tester, 3 industry blog/practitioner, 4 forum/SEO blog. Sources used:

| Short | URL | Tier | Year | Note |
|---|---|---|---|---|
| AMZA | https://pmc.ncbi.nlm.nih.gov/articles/PMC8659210/ | 1 | 2021 | Amza et al., Polymers 13(23) 4132; UV-B aging + creep of PLA/PETG, Ender-3 |
| PMC9867140 | https://pmc.ncbi.nlm.nih.gov/articles/PMC9867140/ | 1 | 2023 | infill/wall/layer study; PLA Tg only in intro (cites ref [10]) |
| PMC8157110 | https://pmc.ncbi.nlm.nih.gov/articles/PMC8157110/ | 1 | 2021 | review of FDM process parameters |
| FSPEC | https://filamentspecs.com/creep-resistance-3d-printed-parts/ | 3 | 2026 | synthesis citing ASTM D2990/D648/D1525 and peer-reviewed studies; no own tests |
| SFMTH | https://sfmth.github.io/3d_printing_info/articles/creep-stress-relaxation-fdm-parts.html | 3 | 2026 | "Editorial synthesis assisted by AI ... No mechanical testing"; quotes arXiv 2302.11240 and Materials 18 3262 |
| HUBS-LH | https://www.hubs.com/knowledge-base/how-design-living-hinges-3d-printing/ | 2 | n/d | Protolabs Network living-hinge guide |
| HUBS-FDM | https://www.hubs.com/knowledge-base/how-design-parts-fdm-3d-printing/ | 2 | n/d | Protolabs Network FDM guide |
| SSYS-A | https://www.stratasys.com/siteassets/sdm/content---website-storage/design-guides/dg_sdm_fdm_0725a.pdf?v=490918 | 2 | n/d | Stratasys Direct FDM guide |
| SSYS-B | https://www.stratasys.com/siteassets/sdm/resources/design-guidelines/fdm/fdm_design_guidelines_2017-1.pdf | 2 | 2017 | Stratasys Direct FDM guide |
| FORGE | https://forgelabs.com/design-guides/fdm | 3 | n/d | service bureau guide (machine class not stated in the lines read) |
| MIT | https://fab.cba.mit.edu/classes/863.20/CBA/people/group/reports/3d.html | 1/3 | 2020 | MIT How-To-Make class group report, Prusa printer, informal tests |
| UM | https://ultimaker.com/learn/3d-printing-infill-density-optimizing-strength-and-speed/ | 2 | 2025 | UltiMaker learn article, materials table |
| PRUSA-M | https://help.prusa3d.com/article/modeling-with-3d-printing-in-mind_164135 | 2 | n/d | Prusa knowledge base |
| XOM | https://cdn2.hubspot.net/hubfs/340051/Design_Guides/Xometry_DesignGuide_FDM.pdf | 2 | n/d | Xometry FDM guide V2.1 |
| SOVOL | https://www.sovol3d.com/blogs/news/3d-printed-snap-fit-joints-how-to-design-clips-that-work | 4 | 2026 | printer vendor blog; "starting test value", no test basis |
| SNAPM | https://www.snapmaker.com/blog/3d-printed-hinges/ | 4 | 2026 | printer vendor blog, no test basis |
| 6CP | https://www.6cproto.com/resources/blog/fdm-build-orientation-and-anisotropy/ | 3 | n/d | service-bureau blog, qualitative |
| 3DS | https://3dsolved.com/3d-filament-glass-transition-temperatures/ | 4 | n/d | affiliate SEO blog; one informal "experiment" |
| A3DP | https://all3dp.com/2/pla-petg-glass-transition-temperature-3d-printing/ | 3 | 2026 | only summary bullets survived extraction |
| POLY | https://wiki.polymaker.com/printing-tips/post-processing/moisture-conditioning | 2 | n/d | filament manufacturer wiki |
| TIM | https://theindustrialmaker.com/software-digital-tools-cad-software-openscad-dimensional-calibration-mesh-tolerances | 4 | n/d | CTE values without citation |

---

## Dimension 6: clamps, snaps, hinges

### 6a. Split clamp on round tube, friction liners, preload loss

No fetched page gives split-clamp geometry (wall, ear thickness, slot gap, bolt placement) or friction-liner data. The only clamp-relevant numbers are bolted-joint preload loss under compression creep.

| ID | Value | Condition | Quote (verbatim) | URL | Tier | Year |
|---|---|---|---|---|---|---|
| D6-01 | PLA: untightening torque -3.3% as stated (5.07 -> 4.92 ± 0.04 N·m computes to -3.0%) after 7 days | M6 screw+nut, washer 12 mm OD / 7.5 mm ID (62.92 mm²), 5.07 N·m, ~2816 N, 40.9 MPa under washer; Fillamentum PLA Extrafill, Ender-3, 0.4 nozzle, 0.2 mm layers, 2 contours, 100% grid ±45°, 23 °C/50% RH | "For the control group PLA samples, the clamping force was reduced by 3.3% to 4.92 ± 0.04 N·m" | AMZA | 1 | 2021 |
| D6-02 | PETG: -11.5% (to 4.49 ± 0.07 N·m) after 7 days | same rig, PrimaSelect PETG | "the control PETG samples saw a bigger reduction, with the untightening torque being reduced by 11.5% to 4.49 ± 0.07 N·m" | AMZA | 1 | 2021 |
| D6-03 | PETG after 24 h UV-B: up to 21.3% loss; PLA after UV-B unchanged (4.87 N·m) | same rig, after UV-B aging (see D7-14) | "For PETG, there was a further reduction in clamping force, up to 21.3% less than the force resulting from the standard 5.07 N·m tightening torque" | AMZA | 1 | 2021 |
| D6-04 | Result limited to the 45°/-45° raster | same | "these findings should only be associated with the 45°/−45° infill raster angle used when fabricating the samples" | AMZA | 1 | 2021 |
| D6-05 | Design responses (qualitative) | bolted/clamped printed joints | "spreading contact pressure with a larger washer or bearing surface, increasing boss area, avoiding thin plastic trapped directly under high preload" | FSPEC | 3 | 2026 |
| D6-06 | Insert does not stop creep of surrounding polymer | threaded inserts in clamped joints | "it does not automatically prevent the surrounding polymer from creeping under sustained compression" | FSPEC | 3 | 2026 |
| D6-07 | Clip/clamp at fixed displacement loses force (stress relaxation) | definition | "Part is held at nearly fixed deformation  Force or stress falls  A clip or clamp loses holding force" | FSPEC | 3 | 2026 |
| D6-08 | PLA held at 2% strain: 43.53 ± 1.54 MPa -> 36.8 ± 3.33 MPa after 1 h (~15% relaxation in 1 h) | ROSA PLA Starter, flat XY, 0°/90°, 100% infill, 20 ± 1 °C, 40% RH, n=5 (Liber-Knec & Lagan, Materials 18 3262, as reported by SFMTH) | "2% strain held for one hour at 20 ± 1 °C and 40% RH. Values are mean ± standard deviation, n = 5." | SFMTH | 3 (reporting tier-1 data) | 2026 (data 2025) |
| D6-09 | Tightening makes a boss tensile; orient so load runs in-plane | screw bosses | "A boss that accepts a screw is loaded in tension when the screw is tightened" | 6CP | 3 | 2025 |

### 6b. Snap fits

| ID | Value | Condition | Quote (verbatim) | URL | Tier | Year |
|---|---|---|---|---|---|---|
| D6-10 | L/t 8:1-10:1 (PLA), 5:1-8:1 (PETG) | cantilever, "starting test value" | "aim for a length-to-thickness ratio (L/t) between 8:1 and 10:1 for stiffer materials like PLA, and 5:1 to 8:1 for more ductile materials like PETG" | SOVOL | 4 | 2026 |
| D6-11 | Taper thickness 100% root -> 50% tip | cantilever | "taper the flexure arm's thickness from 100% at the root base down to 50% at the tip" | SOVOL | 4 | 2026 |
| D6-12 | Root fillet r >= 0.5t (0.5-1.0 t), min 0.8-1.0 mm at 0.4 nozzle | cantilever root | "the fillet radius should measure between 0.5 and 1.0 times the beam thickness (r ≥ 0.5t)" | SOVOL | 4 | 2026 |
| D6-13 | Undercut 0.5-1.2 mm; lead-in 25-35°; retention 45-70° removable, 90° permanent | desktop FDM | "an initial starting undercut depth of 0.5 mm to 1.2 mm usually provides reliable engagement" | SOVOL | 4 | 2026 |
| D6-14 | Clearance 0.20-0.40 mm per side on non-locking faces | baseline | "Apply an initial clearance tolerance offset of 0.20 mm to 0.40 mm per side between all non-locking mating faces" | SOVOL | 4 | 2026 |
| D6-15 | 3-5 perimeters; 4 walls for 1.5-2.5 mm arms; 0.16-0.20 mm layers | slicer baseline | "For thin flexure arms (1.5 mm to 2.5 mm thick), 4 wall loops often ensure the entire cross-section is composed of continuous concentric shells" | SOVOL | 4 | 2026 |
| D6-16 | Print arm flat so bending is in-plane | orientation | "Always orient the flexure arm flat on the print bed so bending strain occurs parallel to the printed layer lines" | SOVOL | 4 | 2026 |
| D6-17 | Same orientation rule | snap fits | "A snap fit flexes repeatedly, so its hinge should be oriented so the flexing stress stays within a layer." | 6CP | 3 | 2025 |
| D6-18 | Cycle test 20-30 times on a coupon | validation | "Disengage and re-engage the clip 20 to 30 consecutive times." | SOVOL | 4 | 2026 |
| D6-19 | Clip losing force: reduce imposed strain, lengthen arm | stress relaxation | "Reduce imposed strain, lengthen the flexing arm, change section geometry, or validate a more suitable material" | FSPEC | 3 | 2026 |
| D6-20 | Root bending stress σmax = 6FL/(bh²) (nominal; not creep life) | rectangular cantilever, end load | "maximum root bending stress is σ max = 6FL/(bh²)" | FSPEC | 3 | 2026 |
| D6-21 | 2% strain is a test condition, not an allowable clip strain | PLA relaxation test | "The 2% tensile strain in this experiment is a test condition, not an allowable strain for a differently shaped clip." | SFMTH | 3 | 2026 |

No fetched page gives material **permissible strain** values for snap fits (PLA/PETG/ABS/nylon), which is the standard input for cantilever design.

### 6c. Living hinges

| ID | Value | Condition | Quote (verbatim) | URL | Tier | Year |
|---|---|---|---|---|---|---|
| D6-22 | 0.4-0.6 mm thick, min 2 layers | FDM | "Recommended hinge specifications : 0.4-0.6mm thick with a minimum of two layers" | HUBS-LH | 2 | n/d |
| D6-23 | FDM material: Nylon 12; multi-material: TPU/SemiFlex/NinjaFlex hinge | FDM | "FDM 0.4-0.6mm Nylon 12" | HUBS-LH | 2 | n/d |
| D6-24 | Example FDM hinge reached 25 cycles | FDM, dimensions only in an image (not extracted) | "the dimensions of an FDM-printed living hinge that achieved 25 cycles before failure" | HUBS-LH | 2 | n/d |
| D6-25 | Orient so hinge width builds layer by layer (often vertical); single continuous strand across hinge | FDM | "parts should be oriented so that the hinge width rather than length is built up one layer at a time" | HUBS-LH | 2 | n/d |
| D6-26 | Long curved outer surface, short inner surface | geometry | "a good living hinge should be designed to have a long, curved outer surface and a short inner surface" | HUBS-LH | 2 | n/d |
| D6-27 | Anneal (boiling water, flex, cool closed) to raise cycles | post-process | "a common method is submerging the hinge in boiling water—and then working it back and forth" | HUBS-LH | 2 | n/d |
| D6-28 | FDM living hinges: small number of cycles only | Stratasys FDM | "Living hinges made from FDM materials can be used for a small number of cycles." | SSYS-A, SSYS-B | 2 | n/d (A), 2017 (B) |
| D6-29 | PP suits living hinges but low stiffness/creep | material family | "PP Semi-crystalline structure and flexibility can suit living-hinge or chemical-service designs" | FSPEC | 3 | 2026 |

### 6d. Print-in-place and moving-part clearances

| ID | Value | Condition | Quote (verbatim) | URL | Tier | Year |
|---|---|---|---|---|---|---|
| D6-30 | >= 0.3 mm for movable parts | Original Prusa (accurate to >= 0.2 mm) | "An initial good measurement for movable parts is at least 0.3 mm." | PRUSA-M | 2 | n/d |
| D6-31 | 0.2-0.3 mm pin-barrel gap | "well-calibrated FDM", print-in-place | "leaving a 0.2mm to 0.3mm gap between the pin and the barrel is the sweet spot" | SNAPM | 4 | 2026 |
| D6-36 | > 0.2 mm worked; 0.1-0.3 mm swept; 0.2 mm "slightly tighter" than 0.3 mm | Prusa, ball-in-track gyroscope print-in-place test, MIT class report | "Anything greater than 0.2mm provided sufficient clearance for the joint to function." | MIT | 1/3 (institutional class page, informal test) | 2020 |
| D6-37 | Sliding fit on 8-12 mm rods +0.18 mm; snug +0.12 mm; 608 bearing +0.08 mm; heat-set insert -0.10 mm | OpenSCAD radial allowances, 0.40 mm nozzle, "standard engineering filaments"; no test data shown | "Linear Motion Ground Rods ∅ 8.0 - 12.0 mm +0.18 mm (Sliding Fit)" | TIM | 4 | n/d |
| D6-32 | 0.5 mm min clearance for moving parts; 0.6 mm hinge bush-bolt gap; 0.1 mm press-fit offset | service bureau (machine class not stated) | "Minimum Clearance 0.5 mm (0.02 in)" / "Hinges Minimum: 0.6 mm (0.024 in)" | FORGE | 3 | 2026 |
| D6-33 | Bottom-layer fusion from elephant's foot; add 45° chamfer at bottom edges | print-in-place | "add a slight chamfer (a 45-degree angled cut) to the bottom edges of your hinge design" | SNAPM | 4 | 2026 |
| D6-34 | Print pin-hinges flat (XY) | assembled/PIP hinges | "You must lay the hinge flat on the print bed (X/Y axis)." | SNAPM | 4 | 2026 |
| D6-35 | Pins < 5 mm dia are perimeter-only and weak; add base fillet or use steel pin | vertical pins | "If your design contains pins smaller than 5mm in diameter, add a small fillet at the base of the pin." | HUBS-FDM | 2 | n/d |

### Disagreements (dim 6)
- **Moving-part clearance**: 0.2-0.3 mm (SNAPM, tier 4, "well-calibrated FDM") and > 0.2 mm worked (MIT, Prusa, 2020 informal test) vs >= 0.3 mm (PRUSA-M, Original Prusa) vs 0.5 mm min / 0.6 mm hinge (FORGE, service bureau, machine class not stated). None states whether the value is per side or diametral, except SOVOL ("per side", 0.2-0.4). For an Original Prusa, the sourced starting value is 0.3 mm (vendor) with 0.2 mm shown to work in one informal test; 0.5-0.6 mm is the conservative service-bureau value. (Unsourced hypothesis: the spread reflects machine class/calibration; not stated by any source.)
- **Material choice for clips that lose force**: SOVOL (tier 4) says to "switch from PLA to PETG/ASA to prevent strain relaxation"; AMZA (tier 1) measured PETG losing more bolted-joint torque than PLA over 7 days at 23 °C (11.5% vs 3.3%). Different loading (compression under a washer vs a flexing clip), but the only measured data point contradicts the blanket "PETG relaxes less" advice. Tier 1 governs; SOVOL's advice is unsupported.
- **Living-hinge orientation**: HUBS-LH says hinge width built layer by layer, "often ... vertical build direction" with a single continuous strand across the hinge; SNAPM and SOVOL say print flexures/hinges flat. Not a true conflict: both aim to run strands along the bending direction; Hubs' "vertical" refers to part orientation such that strands cross the hinge line. Flag for the rulebook as "strands must run across the hinge axis".
- **Clamping-force measure**: FSPEC reports AMZA as "clamping-force losses", SFMTH says AMZA measured removal torque only, "did not directly measure bolt preload". Primary (AMZA) uses both terms but measured untightening torque. Treat as a torque proxy.
- **AMZA arithmetic does not match its own tables** (recompute before citing exact percentages):
  - PLA torque 5.07 -> 4.92 N·m is a 3.0% drop, paper says 3.3%.
  - PETG 5.07 -> 4.49 N·m is 11.4%, paper says 11.5% (consistent).
  - PETG UV-B 4.18 N·m mean is 17.6% below 5.07, paper says "up to 21.3%" (may refer to the worst specimen; not stated).
  - PETG compressive strength 65.94 ± 9.0 -> 47.04 MPa (Table 3) is a 28.7% drop, paper says 38.3% (abstract) and 38.6% (text). PLA 78.06 -> 73.17 = 6.3% (consistent). Tensile PETG 31.30 -> 19.98 = 36.2% (consistent with 36%).
  - Safe rule-level reading: PLA ~3%, PETG ~11% bolted-joint torque loss in 7 days; PETG UV-B tensile loss ~36%, compressive loss ~29-39%.

### Single-source claims (dim 6)
- All snap-fit numbers D6-10..D6-15, D6-18 (SOVOL only, tier 4, no test basis).
- Living hinge 0.4-0.6 mm / Nylon 12 / 25 cycles (HUBS-LH only).
- 0.6 mm hinge bush-bolt gap and 0.5 mm moving clearance (FORGE only).
- > 0.2 mm print-in-place clearance worked on a Prusa (MIT only, informal).
- OpenSCAD radial fit allowances (TIM only, tier 4).
- Bolted-joint preload loss PLA 3.3% / PETG 11.5% / PETG-UV 21.3% (AMZA only; one rig, one raster).
- PLA 2%-strain relaxation 43.5 -> 36.8 MPa in 1 h (one study, via SFMTH).

### UNSOURCED (dim 6, not citable; background knowledge to be searched)
- Snap-fit permissible strain: roughly PC ~4%, ABS ~2.5%, nylon ~4-6% (molded, from BASF/Bayer-type snap-fit manuals); printed values likely lower. Needs citation.
- Split-clamp rules of thumb (slot gap ~1-2 mm so the clamp can close before bottoming; bolt as close to the tube as the head allows). Needs citation.

### Gaps (dim 6) and suggested searches
- Split clamp on round tube: wall thickness vs tube OD, ear/lug thickness, slot gap size, bolt offset from tube, number of bolts, clamp-force/slip test. Search: `3D printed split clamp tube design wall thickness slot gap bolt test`, `printed shaft collar clamping force slip torque PETG`, `practicalprecision split clamp design analysis`.
- Friction liners (TPU/rubber insert) and slip torque. Search: `TPU liner printed clamp friction coefficient PLA PETG`, `friction coefficient PLA on aluminium tube`.
- Snap-fit permissible strain by material (PLA, PETG, ABS, nylon) and printed-vs-molded reduction. Search: `snap fit permissible strain PLA PETG 3D printed test`, `BASF snap-fit design manual permissible strain`, `Bayer snap-fit joints for plastics design guide allowable strain ABS PC`.
- Living-hinge cycle tests by material/thickness on desktop FDM (PETG, PP, nylon). Search: `FDM living hinge cycles polypropylene thickness test`, `PETG living hinge fatigue printed`.
- Print-in-place clearance tests on specific printers with diametral vs radial definition. Search: `print-in-place clearance test Bambu Lab X1 0.2 0.3 mm`, `tolerance test Prusa MK4 clearance radial`.

### Follow-up URLs (from pool.txt or cited inside fetched pages; not fetched, not citable yet)
- https://practicalprecision.com/split-clamp-design-and-analysis/
- https://www.reddit.com/r/3Dprinting/comments/1j2el6f/how_do_i_design_such_a_clamp_in_a_way_that_it/ (tier 4)
- https://www.printables.com/model/1214545-print-in-place-tube-clamp-fully-parametric
- https://loftsmith.com/guides/snap-fit-3d-printing ; https://3dcalculators.com/blog/3d-print-snap-fit ; https://www.3dprinterstuff.com/workshop/snap-fit-joints-3d-printing ("Tested")
- https://3dprintingroom.com/3d-printing-blog/living-hinges-in-fdm-when-they-survive-10000-flexes-and-when-they-snap-at-50/
- https://www.goodprints3d.com/blogs/3d/print-in-place-hinge-clearance ; https://loftsmith.com/guides/print-in-place-hinge
- https://filamentspecs.com/best-filaments-for-snap-fit-parts-clips/ (linked from FSPEC)

---

## Dimension 7: materials and heat

### 7a. Glass transition (Tg), melting, HDT values

| ID | Material | Value | Condition / basis | Quote (verbatim) | URL | Tier | Year |
|---|---|---|---|---|---|---|---|
| D7-01 | PLA | Tg 55 °C, Tm 145-160 °C | manufacturer datasheet value for Fillamentum PLA Extrafill, as reported in paper | "the manufacturer specifies a glass transition temperature of 55 °C and a melting temperature of 145–160 °C" | AMZA | 1 | 2021 |
| D7-02 | PLA | Tg 60-65 °C | paper intro, citing its ref [10] | "its glass transition temperature of only 60−65 degrees [ 10 ] makes it subject to deformation under sunlight" | PMC9867140 | 1 | 2023 |
| D7-03 | PLA | Tg 55-60 °C | article summary | "Glass transition sits at 55-60 °C for PLA, 80-85 °C for PETG and 100-110 °C for ABS." | A3DP | 3 | 2026 |
| D7-04 | PLA | Tg 60-65 °C, Tm 155 °C | table, no source | "PLA ... 180°C – 230°C 60-65°C 155°C" | 3DS | 4 | n/d |
| D7-05 | HT-PLA | as-printed HDT ~59-61 °C; "hold their shape unloaded up to 150°C" (condition, e.g. annealed or not, not stated in extracted text) | article summary; grade unnamed | "Some High-Temperature PLAs hold their shape unloaded up to 150°C, though its as-printed HDT is only around 59–61°C." | A3DP | 3 | 2026 |
| D7-06 | PETG | Tg 86 °C, Tm 255 °C | PrimaSelect PETG datasheet value, as reported | "with a glass transition temperature of 86 °C and a melting temperature of 255 °C" | AMZA | 1 | 2021 |
| D7-07 | PETG | Tg 80-85 °C | summary | (see D7-03) | A3DP | 3 | 2026 |
| D7-08 | PETG | Tg 80-82 °C; "PETG T (82C)" fails at 85-95 °C | table/claim, no source | "you have used PETG T (82C) to 3D print a part that will experience a high temperature of 85C-95C, it will surely fail" | 3DS | 4 | n/d |
| D7-09 | ABS | Tg 100-110 °C (A3DP) / 105 °C (3DS) | summaries | "ABS ... 230°C – 250°C 105°C Amorphous" | 3DS / A3DP | 4 / 3 | n/d / 2026 |
| D7-10 | ASA | Tg 100 °C | table, no source | "ASA ... 220°C – 250°C 100°C 250-260°C" | 3DS | 4 | n/d |
| D7-11 | PC | Tg 147 °C | table, no source | "Polycarbonate ... 270°C – 310°C 147°C 260°C" | 3DS | 4 | n/d |
| D7-12 | Nylon | Tg 70-80 °C, Tm 217 °C | table, no source, grade unspecified | "Nylon ... 230°C – 260°C 70-80°C 217°C" | 3DS | 4 | n/d |
| D7-36 | PLA / PETG / ABS | softens ≈ 60 °C / heat-resistant to ≈ 80 °C / ≈ 95 °C | materials table, property type and method not stated | "PLA 20 – 30 % Easy to print; brittle; softens ≈ 60 °C" | UM | 2 | 2025 |
| D7-13 | all | HDT, not Tg, predicts shape under heat + load | summary | "Heat deflection temperature , not Tg, indicates how a finished part holds shape under heat and load." | A3DP | 3 | 2026 |

### 7b. Tg vs HDT vs creep (what the numbers mean)

| ID | Value / claim | Condition | Quote (verbatim) | URL | Tier | Year |
|---|---|---|---|---|---|---|
| D7-15 | Tg/HDT/Vicat are not creep-onset temps | ASTM D648/D1525 cited | "A loaded printed part can accumulate creep below any headline “heat resistance” number" | FSPEC | 3 | 2026 |
| D7-16 | HDT not valid for endurance unless test-like conditions | ASTM D648 as reported | "HDT data should not be used to predict elevated-temperature endurance unless time, temperature, loading method, and stress are similar" | FSPEC | 3 | 2026 |
| D7-17 | Creep measured at 25/40/60 °C, 10 and 20 MPa, ABS/CPE/PLA/tough PLA/PC/nylon: material, T and stress all matter (no numbers extracted) | sv-jme study as reported | "Tests on FFF-printed ABS, CPE, PLA, tough PLA, PC, and nylon at 25°C, 40°C, and 60°C under 10 MPa and 20 MPa" | FSPEC | 3 (reports tier 1) | 2026 |
| D7-18 | PLA keeps creeping at ~20 °C, well below Tg; flexural creep modulus 1040 MPa at 170 h (still creeping) | BASF Ultrafuse PLA, ISO 899-2, 10 N, 100x10x5 mm beam, 80 mm span, 0.2 mm layers, 100% infill, n=1 | "continued to creep through the end of its week-long bending hold, even though the test was well below the grade’s reported glass transition" | SFMTH (reports arXiv 2302.11240) | 3 | 2026 |
| D7-19 | Most creep strain occurs in the first hours | PLA/PETG tensile creep, 7.5/8 MPa, 168 h | "For both materials, most of the deformation occurred within the first hours of stress loading." | AMZA | 1 | 2021 |
| D7-20 | Annealed PLA (90 °C, 2 h): crystallinity ~3% -> ~54%; lower creep rate at 37 and 47 °C | Eur J Mech A/Solids 2026 as reported | "90°C for 2 hours produced the lowest creep response among the tested heat treatments" | FSPEC | 3 (reports tier 1) | 2026 |
| D7-21 | PLA anneal 60 °C/5 h: 75% less deformation in 60 °C, 1 kg hot-impression creep test | J Reinf Plast Compos 2026 as reported | "identified 60°C as the best annealing condition for reducing deformation in its test setup, reporting a 75% reduction" | FSPEC | 3 (reports tier 1) | 2026 |
| D7-22 | Annealing shrinks/warps; budget dimensions or machine after | general | "Where a part has tight callouts, the allowance for annealing belongs in the design" | 6CP | 3 | 2025 |
| D7-23 | Annealed PLA Tg 60 -> 110 °C after 90 °C anneal | informal author "experiment", method not given | "My results showed that its glass transition temperature had increased to 110C." | 3DS | 4 | n/d |
| D7-24 | Anneal PLA needs 100% infill | claim, no test | "annealing a print that has 20% or 30% infill will cause it to contract in unpredictable ways" | 3DS | 4 | n/d |
| D7-25 | Warm-only deformation: reduce heat exposure, lower stress, or use grade with verified data at that T | design table | "select a grade with verified long-term data at the needed temperature" | FSPEC | 3 | 2026 |

### 7c. UV, moisture, outdoor, cold

| ID | Value / claim | Condition | Quote (verbatim) | URL | Tier | Year |
|---|---|---|---|---|---|---|
| D7-14 | After 24 h UV-B: tensile -5.3% PLA, -36% PETG; compressive -6.3% PLA, -38.3% PETG as stated (Table 3 values give -28.7%, see dim 6 disagreements); stiffness unchanged; no dimensional change | 310 nm, 0.43 W/m²/nm, 3 cycles of 8 h dry at 50 °C/50% RH + 4 h condensation at 23 °C; "equivalent to several months" outdoors; opaque blue PLA, clear unpigmented PETG | "PLA and PETG parts saw significant decreases in both tensile strength (PLA: −5.3%; PETG: −36%)" | AMZA | 1 | 2021 |
| D7-26 | PETG loss may relate to transparency/no pigment (open question) | same | "or if they happened due to the high transparency and the lack of added pigment" | AMZA | 1 | 2021 |
| D7-27 | Outdoor/hot: use PC, ASA, PETG or similar; avoid small details | Prusa guidance | "those should be printed from PC, ASA, PETG, or similar" | PRUSA-M | 2 | n/d |
| D7-28 | ASA is the UV-resistant FDM option | service bureau list | "ASA: UV-resistant, affordable, durable plastic" | XOM | 2 | n/d |
| D7-29 | UV resistance does not equal creep resistance | ASA | "UV/weathering resistance does not equal creep immunity" | FSPEC | 3 | 2026 |
| D7-30 | Nylon wet: lower tensile strength and bending modulus, higher impact and elongation; part grows | Polymaker nylons; PA12-CF10 least affected | "When wet - the printed part will have lower tensile strength and a lower bending modulus" | POLY | 2 | n/d |
| D7-31 | Nylon conditioning: 48 h humid, or soak + 48 h, or 2 weeks ambient; no standard % growth | Polymaker procedure | "Leave your print out for 2 weeks in the environment." | POLY | 2 | n/d |
| D7-32 | Moisture lowers Tg | review statement | "Moisture content also reduces the glass transition temperature." | PMC8157110 | 1 | 2021 |
| D7-33 | Nylon: "Low humidity resistance" | Hubs materials table | "Nylon (PA) + High strength ... - Low humidity resistance" | HUBS-FDM | 2 | n/d |
| D7-34 | Day/night temperature swing affects creep tests | test advice | "A room that moves between cool nights and warm afternoons can hide or exaggerate material differences." | FSPEC | 3 | 2026 |
| D7-35 | CTE: PC ~6.5e-5 /°C; PP/high-temp nylon >1.2e-4 /°C | uncited | "For unfilled Polycarbonate (PC), α ≈ 6.5 × 10 -5 mm/mm/°C." | TIM | 4 | n/d |

### 7d. What stays rigid next to a warm object (~50-70 °C): evidence summary
- **PLA (standard)**: Tg 55 °C (Fillamentum datasheet, D7-01) to 60-65 °C (D7-02, D7-04); HT-PLA as-printed HDT 59-61 °C (D7-05). A 50-70 °C service temperature sits at or above PLA Tg. Room-temperature PLA already creeps below Tg (D7-18). Evidence: unsuitable without annealing; annealed PLA showed reduced creep at 37/47 °C (D7-20) and 60 °C (D7-21) in specific tests. No fetched source gives annealed-PLA HDT.
- **PETG**: Tg 80-86 °C (D7-06, D7-07, D7-08). Margin of ~10-30 °C over a 50-70 °C object, but no fetched HDT or elevated-temperature creep number for PETG; PETG lost more bolt preload than PLA at 23 °C (D6-02). Marginal; needs HDT/creep data.
- **ABS / ASA**: Tg ~100-110 °C (tier 3-4 only). Largest margin among commodity filaments in the fetched set; ASA adds UV resistance (D7-28). No fetched HDT or creep data.
- **PC**: Tg 147 °C (tier 4 only). Highest margin; no fetched HDT/creep data.
- **Nylon**: Tg 70-80 °C (tier 4, grade unspecified), and moisture reduces Tg and stiffness (D7-30, D7-32). Not rigid-by-default near 70 °C on this evidence.
- The 50 °C dry UV cycles in AMZA (D7-14) produced "No significant dimensional changes" in unloaded PLA and PETG over 24 h: weak evidence that unloaded PLA survives 50 °C short-term. Not load-bearing evidence.
- No fetched page gives measured HDT (ASTM D648 / ISO 75 at 0.45 or 1.8 MPa) for any printed grade. This is the key gap.

### Disagreements (dim 7)
- **PLA Tg**: 55 °C (AMZA, from Fillamentum datasheet) vs 55-60 °C (A3DP) vs 60-65 °C (PMC9867140 citing ref [10]; 3DS). UM (tier 2) gives "softens ≈ 60 °C". Grade-specific datasheet values; no source states its measurement method. Use the specific filament datasheet; design with the low end (55 °C).
- **"Heat resistant to" figures (UM, tier 2, no method)**: PLA "softens ≈ 60 °C", PETG "heat-resistant to ≈ 80 °C", ABS "≈ 95 °C". These sit between the Tg values above and are not labelled Tg or HDT; treat as indicative only.
- **PETG Tg**: 80-82 °C (3DS) vs 80-85 °C (A3DP) vs 86 °C (PrimaSelect via AMZA). Grade differences.
- **ABS Tg**: 105 °C (3DS) vs 100-110 °C (A3DP). Consistent within range.
- **Annealed PLA "Tg to 110 °C"** (3DS, informal) conflicts in kind with tier-3/1 framing (FSPEC, A3DP) that annealing changes crystallinity/heat resistance and that HDT, not Tg, governs shape under load. 3DS appears to conflate Tg with HDT/softening; treat as unreliable.
- **Tg as a usable limit**: 3DS treats Tg as the point where parts turn "useless"; FSPEC/SFMTH show creep well below Tg and say Tg/HDT are not service limits. The tier-1/3 view should govern.
- **Annealing optimum for PLA creep**: 90 °C/2 h (Eur J Mech study) vs 60 °C/5 h (J Reinf Plast Compos study), both as reported by FSPEC; different grades, tests and test temperatures. No universal recipe.
- **3DS internal**: says Tg is where a solid goes from "crystalline" to "amorphous" and that above Tg a filament "will exhibit all the properties of a liquid" while elsewhere calling it rubbery-not-liquid. Self-contradictory; reinforces tier 4.

### Single-source claims (dim 7)
- HT-PLA as-printed HDT 59-61 °C and unloaded shape to 150 °C (A3DP only; grade unnamed; full article text not extracted).
- ASA Tg 100 °C, PC Tg 147 °C, nylon Tg 70-80 °C (3DS only, tier 4).
- UV-B loss numbers and bolted-joint preload loss (AMZA only).
- PLA creep below Tg with 1040 MPa 170 h creep modulus (one specimen, via SFMTH).
- Annealed PLA creep results (each from one study, via FSPEC).
- "Moisture content also reduces the glass transition temperature" (PMC8157110 review only).
- CTE values (TIM only, uncited, tier 4).

### UNSOURCED (not citable; known from background, must be searched)
- Typical HDT values at 0.45 MPa for printed PLA (~55 °C), PETG (~70 °C), ABS (~90-100 °C), ASA (~95 °C), PC (~130+ °C) from manufacturer TDS (Prusament, Bambu, Polymaker, BASF Ultrafuse). Need actual TDS pages.
- Annealing raises PLA HDT (crystallinity) far more than its Tg; Tg of semi-crystalline PLA stays ~55-65 °C.
- PLA and PS-based polymers become more brittle in cold; ABS/ASA/PETG/PC keep impact toughness to below 0 °C; nylon dry is brittle in cold. No fetched source covers cold-night behaviour.

### Gaps (dim 7) and suggested searches
- Measured HDT of printed specimens and manufacturer TDS values. Search: `Prusament PETG technical data sheet HDT`, `Bambu Lab PLA Basic TDS heat deflection temperature`, `Polymaker PolyLite ASA TDS HDT 0.45 MPa`, `BASF Ultrafuse PLA TDS HDT Vicat`.
- Elevated-temperature creep numbers (40-70 °C) for PLA/PETG/ABS/PC printed. Search: `short-term creep behaviour different polymers additive manufacturing different thermal loading conditions sv-jme` (fetch the paper), `creep PETG 60 °C 3D printed`.
- Cold / sub-zero impact behaviour of PLA, PETG, ASA. Search: `3D printed PLA PETG ASA impact strength low temperature -20 °C study`.
- Outdoor field exposure (not only UV-B lab) for ASA vs PETG vs PLA. Search: `outdoor weathering 3D printed ASA PETG PLA months tensile retention`.
- Nylon moisture: Tg/modulus drop with % absorbed water. Search: `PA6 PA12 3D printed moisture absorption modulus Tg drop`.

### Follow-up URLs (from pool.txt, cited inside fetched pages, or failed fetches to retry; not citable yet)
- https://all3dp.com/2/pla-petg-glass-transition-temperature-3d-printing/ (re-fetch: only summary bullets extracted; body likely has HDT values and test basis)
- https://www.sv-jme.eu/article/short-term-creep-behavior-of-different-polymers-used-in-additive-manufacturing-under-different-thermal-and-loading-conditions/ (cited by FSPEC; would give 25/40/60 °C numbers)
- https://arxiv.org/html/2302.11240v2 (primary for D7-18)
- https://mdpi-res.com/d_attachment/materials/materials-18-03262/article_deploy/materials-18-03262.pdf (primary for D6-08)
- https://www.mdpi.com/2073-4360/12/12/2962 (PLA tensile creep RSM)
- https://ozfdm.com.au/blogs/knowledge-base/ozfdm-heat-deflection-temperature-chart ; https://wellwhisk.com/3d-filament-heat-resistance-chart/ (HDT charts; verify against TDS)
- https://www.mytechfun.com/video/143 (creep test PLA/PETG/ASA)
- https://shop.spectrumfilaments.com/ASA-275-Explained-The-Right-Filament-for-Outdoor-Use-UV-Weather-Temperature-Tests-blog-eng-1769177822.html
- https://www.opsytec.com/uv-knowledge/uv-faq/uv-aging-of-3d-printing-materials
- https://www.reddit.com/r/3Dprinting/comments/17yaczs/asa_in_freezing_temperatures/ (tier 4)
- https://www.mdpi.com/2227-7080/13/8/376 (nylon moisture; fetch failed 403, retry)
- https://www.sciencedirect.com/science/article/pii/S0997753825002475 (annealed PLA creep; fetch failed 403)

---

## Confidence
- Dimension 6 (clamps, snaps, hinges): **0.35**. Split-clamp geometry and friction liners have no data at all; snap-fit numbers are one tier-4 vendor blog; living-hinge and clearance values are tier 2-3 but single-source each. Only bolted-joint preload loss is tier 1.
- Dimension 7 (materials and heat): **0.5**. Tg values are cross-sourced (with disagreement), Tg-vs-HDT-vs-creep framing is well supported (tier 1 + ASTM via tier 3), UV data is tier 1. No measured HDT for any grade and no cold-temperature data, so the "rigid next to a 50-70 °C object" answer is only qualitative.
