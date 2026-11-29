# Group C analysis: tolerances/clearances (dim 4) and fasteners/threads (dim 5)

Sources used: only fetched files with `Status: OK`. Tiers per BRIEF. "SS" = single-source claim.

Source key (URL, tier, year):
- CK-DS: https://www.cnckitchen.com/blog/are-our-heat-set-insert-datasheets-wrong (T2 tester, 2026)
- CK-TT: https://www.cnckitchen.com/blog/tips-and-tricks-for-heat-set-inserts (T2 tester/vendor, 2021, page updated)
- CK-CE: https://www.cnckitchen.com/blog/threaded-inserts-for-3d-prints-cheap-vs-expensive (T2 tester, 2019)
- SCU: https://www.sculpteo.com/en/3d-learning-hub/design-guidelines/pull-out-resistance-of-threaded-inserts-testing-and-results/ (T2 service bureau test; MJF PA12, NOT FDM; year not shown)
- SSD17: https://www.stratasys.com/siteassets/sdm/resources/design-guidelines/fdm/fdm_design_guidelines_2017-1.pdf (T2 manufacturer, 2017)
- SSD25: https://www.stratasys.com/siteassets/sdm/content---website-storage/design-guides/dg_sdm_fdm_0725a.pdf?v=490918 (T2 manufacturer, file name suggests 07/2025)
- XOM: https://cdn2.hubspot.net/hubfs/340051/Design_Guides/Xometry_DesignGuide_FDM.pdf (T2 service bureau, V2.1, year not shown)
- FL: https://forgelabs.com/design-guides/fdm (T2/T3 service bureau, industrial FDM, year not shown)
- HUBS: https://www.hubs.com/knowledge-base/how-design-parts-fdm-3d-printing/ (T2 service bureau, year not shown)
- PRU: https://help.prusa3d.com/article/modeling-with-3d-printing-in-mind_164135 (T2 manufacturer, year not shown)
- MC: https://machinistcalcs.com/guides/hole-compensation/ (T3 calculator site; explicitly "no physical test data")
- TIM: https://theindustrialmaker.com/software-digital-tools/cad-software/openscad-dimensional-calibration-mesh-tolerances (T4: SEO page with Amazon affiliate blocks, "verified" table with no test basis; only its trigonometry is usable, and it was re-computed here)
- SOV: https://www.sovol3d.com/blogs/news/3d-printed-snap-fit-joints-how-to-design-clips-that-w... (T4 vendor blog, no test basis)
- SNAP: https://www.snapmaker.com/blog/3d-printed-hinges/ (T4 vendor blog, no test basis)
- MIT: https://fab.cba.mit.edu/classes/863.20/CBA/people/group/reports/3d.html (T3 student group test, 2020)
- PMC-UV: https://pmc.ncbi.nlm.nih.gov/articles/PMC8659210/ (T1 peer-reviewed, Polymers 13(23):4132, 2021)
- FS: https://filamentspecs.com/creep-resistance-3d-printed-parts/ (T4, secondary summary of PMC-UV)
- LL: https://www.luisllamas.es/en/3d-printing-orientation-anisotropy-strength/ (T4 tutorial, no test basis)
- 6C: https://www.6cproto.com/resources/blog/fdm-build-orientation-and-anisotropy/ (T3 service blog)
- FORM: https://formlabs.com/blog/adding-screw-threads-3d-printed-parts/ (T2 manufacturer, but SLA/SLS focus)

---

## Dimension 4: Tolerances and clearances

### Data points

| ID | Value | Condition | Verbatim quote (<=25 words) | Source | Tier | Year |
|---|---|---|---|---|---|---|
| T1 | Holes ~0.25 mm under CAD (diametral) | CORE One L, PolySonic PLA, measured with drill bits as gauges | "On my CORE One L with PolySonic PLA every hole measured about 0.25 mm smaller than designed" | CK-DS | 2 | 2026 |
| T2 | Holes 0.1 mm under CAD | Original Prusa i3 Mk2.5, Prusament PLA, 0.15 mm layers, 4-5 mm strip in 0.1 mm steps, drill-bit gauge | "the error was 0.1mm, so a 4.0mm hole had to be 4.1mm in CAD" | CK-CE | 2 | 2019 |
| T3 | Typical CAD add +0.2 to +0.3 mm on insert holes | Author's practice, small inserts, his printers | "Typically, for smaller inserts, I simply add about 0.2 to 0.3 mm to my diameters." | CK-DS | 2 | 2026 |
| T4 | Causes of undersize: shrinkage, curve segmentation, bead deposition | General | "including material shrinkage, segmentation of curves, and simply the way plastic beads are laid down" | CK-DS | 2 | 2026 |
| T5 | Triangulation: chords lie inside circle, fewer triangles = worse | STL export from CAD | "the triangles themselves overlap inside which causes shrinking of the inner diameter. The less triangles, the more severe." | CK-CE | 2 | 2019 |
| T6 | Vertical holes undersize due to nozzle squish; worse for small holes | General FDM | "This decrease can be an issue, particularly when printing small-diameter holes, whereby the effect is greater due to the ratio of hole diameter to nozzle diameter." | HUBS | 2 | n/s |
| T7 | Critical vertical hole: print undersized, then drill | General | "print it undersized and then drill the hole to the correct diameter" | HUBS | 2 | n/s |
| T8 | Horizontal holes: top undersized from droop | Heat-set insert test holes in vertical walls | "the upper part of horizontal (on vertical surfaces) holes is slightly smaller due to material hanging down" | CK-TT | 2 | 2021 |
| T9 | Vertical-axis holes more accurate than horizontal | Industrial FDM | "Vertical holes print more accurately than horizontal ones due to layer stacking." | FL | 2/3 | n/s |
| T10 | Holes best "parallel to xy" (axis vertical); min hole 1 mm | Xometry industrial FDM | "holes for FDM be designed with a diameter greater than 0.04\" (1mm) to retain a circular shape" | XOM | 2 | n/s |
| T11 | Holes "fractionally undersized"; ream if critical | Stratasys industrial (heated chamber) | "Holes (those in bosses as well) on an FDM part are generally fractionally undersized." | SSD17 | 2 | 2017 |
| T12 | General tolerance +/-0.004" or +/-0.002"/in XY; +/-0.010" or +/-0.002"/in Z, greater of | Xometry industrial FDM | "+/- 0.010\" or +/- 0.002\" per inch in the Z-direction, whichever is greater." | XOM | 2 | n/s |
| T13 | General tolerance +/-0.3% (min +/-0.25 mm); TPU 92A min +/-0.15 mm | Forge Labs industrial FDM | "Industrial FDM achieves tolerances of ±0.25 mm or ±0.3%, whichever is greater." | FL | 2/3 | n/s |
| T14 | Printer accuracy "at least 0.2 mm"; movable parts start >=0.3 mm | Original Prusa | "An initial good measurement for movable parts is at least 0.3 mm." | PRU | 2 | n/s |
| T15 | Min clearance moving parts 0.5 mm; min press fit 0.1 mm; hinge gap 0.6 mm | Forge Labs industrial FDM | "Minimum Clearance 0.5 mm (0.02 in)" / "Minimum Press Fit 0.1 mm (0.004 in)" / "Hinges Minimum: 0.6 mm" | FL | 2/3 | n/s |
| T16 | Press fit: add offset + chamfer leading edge | Forge Labs | "For a tight press fit, add a small offset, and chamfer the leading edge to ease entry." | FL | 2/3 | n/s |
| T17 | Print-in-place clearance: Z >= slice thickness; XY >= default extrusion width; separately printed = machine tolerance | Stratasys industrial | "a minimum Z clearance of the slice thickness. The X/Y clearance is at least the default extrusion width" | SSD17 | 2 | 2017 |
| T18 | Print-in-place clearance = layer thickness (0.01" layers -> 0.01"); 0.013" layers -> "0.13\"" (sic, almost certainly typo for 0.013") | Stratasys industrial | "0.01\" layers used, then use clearance of .01\"" | SSD25 | 2 | 2025 |
| T19 | Ball-in-track gap 0.1-0.3 mm tested; >0.2 mm worked; 0.2 tighter, 0.3 freer | Prusa (model not stated), student gyroscope/caterpillar | "Anything greater than 0.2mm provided sufficient clearance for the joint to function." | MIT | 3 | 2020 |
| T20 | Print-in-place hinge gap 0.2-0.3 mm | "well-calibrated" FDM, no test | "leaving a 0.2mm to 0.3mm gap between the pin and the barrel is the sweet spot" | SNAP | 4 | n/s |
| T21 | Snap-fit non-locking faces 0.20-0.40 mm per side; too tight -> 0.30-0.40; tune in 0.05 mm steps | Vendor blog, no test | "Apply an initial clearance tolerance offset of 0.20 mm to 0.40 mm per side between all non-locking mating faces" | SOV | 4 | n/s |
| T22 | Heuristic CAD addition for vertical hole: 2 mm +0.397, 5 mm +0.361, 10 mm +0.331, 20 mm +0.339, 50 mm +0.415 | MODEL only: 0.4 nozzle, 0.2 layer, 0.45 width, k=0.5, 0.3% shrink assumed | "Default-model examples · no physical test data" | MC | 3 | n/s |
| T23 | Correction is diametral; radial offset = half | Worked example 5.00 CAD -> 4.78 measured -> 5.22 CAD | "A CAD operation offsetting a circular wall radially would use half that value, 0.11 mm." | MC | 3 | n/s |
| T24 | Don't stack CAD + slicer compensation; don't scale whole part; measure holes and pegs separately | Method guidance | "Applying a +0.22 mm CAD diameter correction and another equivalent slicer correction would double the intended adjustment." | MC | 3 | n/s |
| T25 | A 20 mm calibration does not transfer to 3 mm or horizontal holes | Method guidance | "A 20 mm calibration does not establish accuracy for a 3 mm hole or a horizontal bore." | MC | 3 | n/s |
| T26 | Shrinkage: no numeric per-material value in any fetched page. MC uses 0.3% as an explicit assumption only; Stratasys compensates in-process | - | "The 0.3% input is the calculator's starting assumption, not a measured value for your filament." | MC | 3 | n/s |
| T27 | Shrinkage handled by service, not designer | Stratasys Direct | "Stratasys Direct engineers account for shrink rates during part processing, so it is not necessary to factor in shrink" | SSD25 | 2 | 2025 |
| T28 | Elephant foot: first-layer flare; fix = 45° chamfer or radius on edges touching bed | General FDM | "include a 45° chamfer or radius on all edges touching the build plate" | HUBS | 2 | n/s |
| T29 | Elephant foot: fix first layer, don't enlarge the whole bore | Method | "Tight only at the build-plate end ... Do not enlarge the whole bore just to fix its entrance." | MC | 3 | n/s |
| T30 | Elephant foot fills 0.2 mm hinge gap at base | Vendor blog | "This squish fills in the 0.2mm tolerance gap at the base of your hinge." | SNAP | 4 | n/s |
| T31 | Slicer "Elephant foot compensation" exists | PrusaSlicer | "The PrusaSlicer feature 'Elephant foot compensation' can improve the tolerances of some areas." | PRU | 2 | n/s |
| T32 | Inscribed polygon: r_in = r·cos(π/n); radial loss e = r[1-cos(π/n)]; n >= π/arccos(1-e/r) | OpenSCAD cylinder() | "every vertex sits exactly on the circle of radius R , but every flat edge lies entirely inside that circle." | TIM (math re-computed here: correct) | 4 (math is verifiable) | n/s |
| T33 | 10 mm bore at $fn=12 -> effective 9.659 mm (−0.341 diametral); $fn=36 -> radial error 0.019 mm | OpenSCAD worked example | "By increasing $fn to 36, the CAD-induced radial error drops from 0.170 mm to 0.019 mm" | TIM (re-computed: 5·cos15°=4.8296; 5·(1−cos5°)=0.0190) | 4 / math | n/s |
| T34 | Compensation: divide target radius by cos(180°/n) | OpenSCAD module example, fn=48: 5.10 -> 5.1109 | "The calculated effective_r equals 5.10 / cos(3.75°) = 5.10 / 0.997858 = 5.1109 mm" | TIM | 4 / math | n/s |
| T35 | Check real side count; shaders hide facets | General CAD | "the print can turn out to be a polygon, not a circle. Make sure you have the correct number of sides/faces" | PRU | 2 | n/s |
| T36 | "Verified" fit table: inserts −0.10 mm interference, 608 bearing +0.08, 8-12 mm rod +0.18 sliding, couplers +0.05 | 0.4 nozzle, no test stated | "M3-M5 Heat-Set Brass Inserts ∅ 4.0 - 7.0 mm -0.10 mm (Interference)" | TIM | 4 (do NOT use) | n/s |
| T37 | Oval holes / horizontal roof droop are shape errors a scalar offset cannot fix | Method | "One scalar diameter correction cannot make an oval hole round." | MC | 3 | n/s |
| T38 | Horizontal holes may resolve as ovals; print small and drill if accuracy needed | Industrial FDM | "circular holes can resolve as ovals – if higher accuracy is required, printing the hole smaller and then drilling it out is recommended" | FL | 2/3 | n/s |

### Disagreements
- **Hole undersize magnitude:** CK-CE 0.1 mm (Prusa Mk2.5, Prusament PLA, 2019) vs CK-DS 0.25 mm (CORE One L, PolySonic PLA, 2026) vs MC model ~0.33-0.40 mm (no physical data). Same tester, different printer/filament/year: shows undersize is machine+material specific; the MC figures are not evidence.
- **Moving-part clearance:** FL 0.5 mm min (industrial FDM, likely thicker layers/beads) vs PRU >=0.3 mm start (Original Prusa) vs MIT >0.2 mm works (Prusa, ball joint) vs SNAP 0.2-0.3 mm (T4) vs SOV 0.2-0.4 mm per side (T4). Stratasys ties it to process: Z >= layer, XY >= extrusion width. Consumer, calibrated printers sit at 0.2-0.3; industrial bureaus quote 0.5-0.6.
- **Heat-set insert hole: interference vs clearance.** TIM says −0.10 mm interference; CK-DS (tested, ~50 pulls) says hole should be at/above nominal (as-printed 4.2 mm CAD for 4.0 nominal M3) so insert just pre-seats. CK-DS is tested; TIM is not. Use CK-DS.
- **Hole orientation accuracy wording:** XOM says best "parallel to the xy-axis" because outlined with concentric circles (i.e., hole axis vertical); FL says "vertical holes print more accurately". Same meaning, different phrasing; no real conflict.
- **Stratasys 2025 "0.013" layers -> 0.13" clearance"** contradicts its own 1:1 rule (0.01"->0.01"); treat as typo.

### Single-source claims
- T1, T3 (0.25 mm; +0.2-0.3 mm habit): CK-DS only (same author as T2).
- T8 horizontal-hole top droop for insert holes: CK-TT only (MC agrees qualitatively on "drooping roof").
- T17 Z clearance = slice thickness, XY = extrusion width: Stratasys only.
- T19 >0.2 mm ball-joint result: MIT only.
- T15 press fit 0.1 mm, hinge 0.6 mm: FL only.
- T28 45° chamfer/radius on bed edges for elephant foot: HUBS only (numeric chamfer size not given anywhere).
- T32-T34 polygon math: TIM only in fetched pages (math independently re-computed, correct; source itself T4).

### Gaps (needed, not in fetched pages)
- Per-material linear shrinkage % (PLA, PETG, ABS, ASA, PA, PC). Query: "FDM linear shrinkage percentage PLA PETG ABS measured study"; "ABS ASA shrinkage compensation % Prusa/Bambu filament profile".
- Elephant foot size (mm) and recommended chamfer size (e.g., 0.3-0.5 mm × 45°). Query: "elephant foot compensation default value PrusaSlicer 0.2 mm"; fetch help.prusa3d.com/article/elephant-foot-compensation_114487.
- OpenSCAD $fa/$fs/$fn defaults and fragment formula (TIM claims $fs default 2 mm; fetched wikibooks FAQ FAILED). Query: OpenSCAD manual "get_fragments_from_r"; wikibooks OpenSCAD Other Language Features $fa $fs $fn.
- Nophead polyholes / circumscribed-polygon compensation (cited by both CK pages, not fetched). Query/URL below.
- Measured press/sliding/running fit clearance tables per feature (pin in hole, bearing seats, shafts) with test basis. Query: "3D printed press fit 608 bearing seat diameter test", "printables tolerance test results 0.1 0.2 0.3 mm".
- Horizontal-hole undersize in mm (vs vertical) and teardrop compensation.
- Percentage undersize vs hole diameter (measured series).

### Follow-up URLs (from pool.txt / cited links; NOT citable until fetched)
- http://hydraraptor.blogspot.com/2011/02/polyholes.html (linked in CK-CE and CK-DS)
- https://help.prusa3d.com/article/elephant-foot-compensation_114487 (linked by PRU, MC)
- https://www.rigidprints.co.uk/design-guide/tolerances-and-fits
- https://www.printables.com/model/32321-tolerance-test-prusa-performance-level (fetch FAILED 403; retry)
- https://www.printables.com/model/1648510-hole-size-test-for-heat-set-inserts (CK test part)
- https://edufacturing.com/design-for-am/teardrop-profile/
- https://www.sovol3d.com/blogs/news/fdm-3d-printing-tolerances-clearances-how-to-design-parts-that-fit (T4 likely)
- https://3dprintcalcs.uk/reference/common-tolerances/ (T4 likely)

---

## Dimension 5: Fasteners and threads

### Data points

| ID | Value | Condition | Verbatim quote (<=25 words) | Source | Tier | Year |
|---|---|---|---|---|---|---|
| F1 | M3 heat-set pull-out ~1400 N at small holes | CORE One L, PolySonic PLA, many walls/high infill, 240 °C iron, 3 samples per Ø 3.6-4.6 mm | "At the small diameters the inserts held at around 1400 N, roughly 150 kg or 325 pounds." | CK-DS | 2 | 2026 |
| F2 | M3 insert hole sweet spot 4.2 mm CAD (as-printed) = ~90% of max strength; nominal 4.0 mm | Same | "For the as-printed samples 4.2 mm in CAD is the sweet spot ... strength is still about 90% of the maximum." | CK-DS | 2 | 2026 |
| F3 | Drilled holes: strength cliff between 4.1 and 4.2 mm (M3) | Same, drilled to exact Ø | "On the drilled samples the major drop happens between 4.1 and 4.2 mm" | CK-DS | 2 | 2026 |
| F4 | Burr under insert up to 4.0 mm as-printed; 4.1 slight; 4.2 perfect | Same | "I observed a severe burr on the bottom of the insert all the way up to a 4.0 millimeter hole." | CK-DS | 2 | 2026 |
| F5 | Rule: hole so insert just pre-seats with slight resistance | General | "size the hole so the insert can just be pre-seated with a bit of resistance." | CK-DS | 2 | 2026 |
| F6 | Plastic locks mechanically into knurl; no adhesion | 6000 fps footage | "The plastic doesn't truly adhere to the metal. Instead, it mechanically locks into the knurled geometry." | CK-DS | 2 | 2026 |
| F7 | M3 pull-out: Ruthex 181 kg, eBay 157 kg, cheap molding insert 39 kg, direct-screwed M3 into 2.7 mm hole 142 kg | Prusa i3 Mk2.5, Prusament PLA, 0.15 mm layer, 100% infill, 210 °C iron | "Ruthex 181 kg, the eBay inserts 157 kg, and the cheap ones only 39 kg" | CK-CE | 2 | 2019 |
| F8 | Self-tap M3 pilot 2.7 mm (author's standard) | Same | "The hole in which I just screwed in a M3 bolt was 2.7mm which is roughly the standard value that I tend to use" | CK-CE | 2 | 2019 |
| F9 | Torque-out M3: inserts 3-4 Nm (bolt head sheared first); direct-screwed PLA ~1 Nm | Same, PLA | "all three inserts held 3 to 4 Nm and then the bolt head sheared off ... Direct-screwed plastic gave way at about 1 Nm." | CK-CE | 2 | 2019 |
| F10 | ASA: shallow-knurl insert rotated in plastic | ASA, M3, no number | "in softer ASA the shallow-knurled eBay insert did start rotating in the plastic." | CK-CE | 2 | 2019 |
| F11 | Insert hole sizes used: Ruthex 4.0, eBay 4.1, molding 4.5 mm | M3 | "I used 4.0mm holes for the Ruthex, 4.1mm holes for the eBay inserts and 4.5 for the injection molding parts." | CK-CE | 2 | 2019 |
| F12 | Iron temp = print temp +10-20 °C: PLA ~225, PETG ~245, ABS ~265 °C | Install | "For PLA this is around 225 °C, for PETG 245 °C, and for ABS 265 °C." | CK-TT | 2 | 2021 |
| F13 | Blind hole ~1 mm deeper than insert; through holes need not be longer; straight not tapered; no chamfer | Design | "A blind hole should be slightly deeper than the length of the insert (approx. 1 mm)" | CK-TT | 2 | 2021 |
| F14 | Melt to ~90% depth, press rest with tool, hold until solid | Install | "melt the inserts only to about 90% of the depth with the soldering iron tip and do the last, short way with a tool" | CK-TT | 2 | 2021 |
| F15 | Bolt hard at end of insert = hole too small (burr) | Diagnosis | "Probably your printed hole was too small and caused a burr when you installed the insert." | CK-TT | 2 | 2021 |
| F16 | Insert table (bore Ø / depth / boss OD / min wall / pull-out N): M2s 3.3/3.18/7.16/5.51/477; M2L 3.3/3.99/7.26/5.61/572; M2.5 4.1/3.56/9.50/7.45/825; M3s 4.1/3.56/9.24/7.19/813; M3L 4.1/5.74/9.50/7.45/1258; M4 5.7/4.70/12.76/9.91/1372; M5 6.5/6.35/14.32/11.07/>1800; M6 8.1/7.92/17.52/13.47/>1800 | **MJF PA12, not FDM**; Zwick Z005; 5 specimens each; soldering-iron install | "pull‑out resistance rises from 477 N for an M2‑short insert to more than 1 800 N for M5 and M6 inserts" | SCU | 2 | n/s |
| F17 | "Min wall B = (A−D)/2" — note: table B values do NOT equal (A−D)/2 (e.g. M3s (9.24−4.1)/2=2.57 vs listed 7.19); every listed B equals A − D/2 instead (9.24−2.05=7.19). Internal inconsistency: true radial wall is (A−D)/2 ≈ 2.6 mm for M3 | SCU table | "the recommended minimum wall thickness around the bore, given by B = ( A − D ) / 2" | SCU | 2 | n/s |
| F18 | Safety factor 2-3 non-critical, 3-5+ structural; M3L 1258 N / 3 ≈ 420 N working | SCU guidance | "a factor of 2–3 on pull‑out resistance is common; for structural or safety‑critical parts, factors of 3–5 or higher" | SCU | 2 | n/s |
| F19 | Wall around heat-staked insert >= 0.080" (2.0 mm) beyond insert OD; Helicoils if not achievable | Stratasys, Dodge Ultrasert II | "the wall surrounding the insert should be a minimum of 0.080\" beyond the outer diameter of the actual insert." | SSD25 | 2 | 2025 |
| F20 | Lock nuts, embedded nuts, inserts stronger than printed threads; use cap/flanged screws + washers | Stratasys | "Lock nuts, embedded nuts, or metal inserts are all stronger fastening options than adding threads to the FDM plastic." | SSD17, SSD25 | 2 | 2017/2025 |
| F21 | Printed threads: ACME rounded roots/crests, radius root, dog point >=1/32" (0.8 mm) [2017] / ~0.040" (1.0 mm) [2025] | Stratasys | "Creating an ACME thread design with rounded roots and crests has been found to work well when using FDM." | SSD17/SSD25 | 2 | 2017/2025 |
| F22 | Min printed thread: not possible < 1/16" (1.6 mm) [2017]; avoid threaded holes < 0.15" (3.8 mm), posts < 0.08" (2.0 mm) [2025] | Stratasys industrial | "avoid threaded holes smaller than 0.15\", or columns/posts smaller than 0.08\"." | SSD25 | 2 | 2025 |
| F23 | Printed threads only >= M6 / 1/4"-20; semicircular profile with 0.1 mm offset for smaller; SLA/SLS preferable to FDM | Formlabs (SLA/SLS) | "Stick to larger thread sizes, at least ¼\"–20 (imperial) or M6 (metric) or larger" | FORM | 2 | n/s |
| F24 | FDM printed threads weak, not for repeated use; tapped FDM threads weak | Forge Labs | "Printed threads in FDM are generally weak and not suitable for repeated use." | FL | 2/3 | n/s |
| F25 | Self-tapping/thread-forming: ductile materials; brittle may crack; follow mfr boss dimensions | Formlabs (SLA/SLS) | "It's suggested to use these with materials that are ductile, or have high elongation." | FORM | 2 | n/s |
| F26 | Nut pocket must be accessible; drop of CA for retention; hex/square/lock nuts possible | Formlabs | "just make sure your pocket or boss is easily accessible (i.e. not on an interior surface)" | FORM | 2 | n/s |
| F27 | Bolted clamp loss after 7 days: PLA −3.3% (5.07 -> 4.92 N·m untighten), PETG −11.5% (-> 4.49 N·m); UV-B PETG up to −21.3% | M6 screw+nut, washer 12/7.5 mm, 5.07 N·m, 45/−45° raster, 23 °C/50% RH | "for PLA parts, the clamping force dropped by 3.3% ... For PETG parts ... the clamping force reducing by 11.5%" | PMC-UV | 1 | 2021 |
| F28 | Bolt clamping: compress layers (hole axis vertical) safe; horizontal hole wedges layers apart | Tutorial, no test | "If the hole is printed horizontally , when tightening the bolt you will be trying to separate the layers (wedge effect). The part will split." | LL | 4 | n/s |
| F29 | Screw boss loaded in tension: orient so load runs in-plane; supported boss; inserts/through-bolts for repeated cycles | Service blog | "A boss that accepts a screw is loaded in tension when the screw is tightened, so it wants to be printed so that load runs in-plane" | 6C | 3 | n/s |
| F30 | Creep under head/washer/nut reduces preload; use large washer, compression limiter | Secondary | "use a metal compression limiter when the joint must maintain a controlled clamp distance" | FS | 4 | 2026 |
| F31 | M3 insert != 3 mm hole; use insert drawing then test | Method | "M3 names the internal screw thread. Match the insert body's installation drawing, then test the printed hole." | MC | 3 | n/s |
| F32 | Hole-size test parts M1.6-M10 in all orientations | Calibration method | "these test pieces include a range of hole sizes in all of those orientations" | CK-DS | 2 | 2026 |

### Disagreements
- **Direct screwing vs inserts (pull-out):** CK-CE: direct-screwed M3 in PLA 142 kg ≈ good inserts (181 kg); torque-out much lower (1 Nm vs 3-4 Nm). Stratasys/FL/FORM say inserts/nuts are stronger and printed/tapped threads weak. Reconcile: pull-out can be similar in PLA at 100% infill; torque and reuse cycles favour inserts.
- **Insert pull-out magnitude:** CK-CE Ruthex M3 181 kg ≈ 1775 N (PLA, 100% infill, 2019) vs CK-DS ~1400 N (PLA, 2026) vs SCU M3 813 N short / 1258 N long (MJF PA12). Different insert, process, material; SCU is not FDM.
- **Insert hole sizing:** SCU bore 4.1 mm for M3 (MJF, accurate) vs CK nominal 4.0 mm (+0.1-0.25 mm in CAD for FDM undersize). TIM −0.10 mm interference conflicts with both (T4, ignore).
- **Minimum printable thread:** Stratasys 2017 "not possible < 1.6 mm"; Stratasys 2025 "avoid holes < 3.8 mm, posts < 2.0 mm"; Formlabs ">= M6 / 1/4-20" (SLA/SLS); FL "most threads do not perform well in FDM". Stratasys numbers are build-ability limits on industrial machines; Formlabs is a functional recommendation.
- **Min wall around insert:** Stratasys 2.0 mm beyond insert OD vs SCU table (boss OD ≈ 2.2× bore; listed B values internally inconsistent with its formula).
- **Dog point length:** 0.8 mm (SSD17) vs ~1.0 mm (SSD25): same publisher, revised.

### Single-source claims
- F1-F6, F32 (CK-DS) and F7-F11 (CK-CE): one tester (CNC Kitchen), PLA only; F10 ASA qualitative only.
- F12 iron temperatures per material: CK-TT only (vendor).
- F16-F18 insert table and safety factors: SCU only, and MJF PA12 not FDM.
- F19 2.0 mm wall beyond insert OD: Stratasys only.
- F27 clamp-force loss PLA/PETG: PMC-UV only (FS merely summarises it).
- F28 clamping vs layer direction: LL only (T4, no test); 6C (F29) supports direction qualitatively.
- F23 >= M6 for printed threads, 0.1 mm offset semicircular profile: Formlabs only (and not FDM).

### Gaps (needed, not in fetched pages)
- **Nut-trap sizes M3-M8** (across-flats, clearance, pocket depth, side-loading slot): NOTHING in fetched pages. Query: "3D printed nut trap M3 5.5 mm across flats clearance 0.2 mm"; ISO 4032 nut across-flats table (M3 5.5, M4 7, M5 8, M6 10, M8 13 — unsourced here).
- **Bolt clearance hole sizing** (ISO 273 fine/medium/coarse) and **counterbore** sizes for ISO 4762 socket heads: not in pages. Query: "ISO 273 clearance holes table"; "ISO 4762 head diameter height counterbore".
- **Self-tapping screw pilot / boss sizes and pull-out** in FDM (e.g., PT/Delta PT screws, pilot % of major Ø): only CK's 2.7 mm M3 pilot. Query: "self-tapping screw 3D printed PLA pilot hole pull-out test", "EJOT Delta PT boss design plastic".
- **Pull-out / torque numbers for PETG, ASA, ABS** (FDM): absent. Query: "heat set insert pull out PETG ABS ASA test CNC Kitchen"; CNC Kitchen "Helicoils, threaded inserts and embedded nuts" (fetch FAILED 404; find current URL).
- **Embedded nut vs insert vs helicoil strength** (CNC Kitchen 2020 article) — failed fetch.
- **Printed thread minimum pitch/size for FDM** with test data. Query: "FDM printed thread M8 M10 strength test pitch layer height".
- **Clamping-load vs layer direction measurements** (test data, not tutorial claims).

### Follow-up URLs (NOT citable until fetched)
- https://www.cnckitchen.com/blog/helicoils-threaded-insets-and-embedded-nuts-in-3d-prints-strength-amp-strength-assessment (earlier fetch 404; locate correct slug)
- https://www.printables.com/model/1648510-hole-size-test-for-heat-set-inserts
- https://www.hubs.com/knowledge-base/how-assemble-3d-printed-parts-threaded-fasteners/ (cited on all3dp page)
- https://www.sovol3d.com/blogs/news/3d-printing-threads-and-screws-how-to-design-reliable-fdm-fasteners (pool, likely T4)
- https://www.3dprinterstuff.com/workshop/3d-printing-threads-bolts (pool)
- https://reids.co.nz/upload/modules/document_loader/CB0904-Reid_Metric_Threaded_Insert_Design_Guide_NZ_2023.pdf (cited by SCU)

---

## UNSOURCED (not citable; search to confirm)
- OpenSCAD defaults $fa=12°, $fs=2 mm, min 5 fragments; fragments = ceil(max(min(360/$fa, 2πr/$fs), 5)). If true, TIM's "radius < 3 mm -> 5 or 6 facets" is wrong (r=3 gives ~10). Needs OpenSCAD manual.
- Common practice: OpenSCAD `circle(r = r / cos(180/$fn))` circumscribes the polygon (same as T34).
- ISO 4032 hex nut across-flats: M3 5.5, M4 7, M5 8, M6 10, M8 13 mm; heights M3 2.4, M4 3.2, M5 4.7, M6 5.2, M8 6.8 mm.
- ISO 273 clearance holes (medium): M3 3.4, M4 4.5, M5 5.5, M6 6.6, M8 9.0 mm.
- Elephant foot typically ~0.1-0.3 mm; PrusaSlicer default compensation 0.2 mm.
- Typical shrink: ABS/ASA ~0.5-0.8%, PLA ~0.2-0.3%, PETG ~0.2-0.4%, nylon >1%.

## Confidence
- Dimension 4 (tolerances/clearances): **0.6** — hole undersize, clearance ranges and polygon math well covered; per-material shrinkage, elephant-foot magnitude and measured fit tables missing.
- Dimension 5 (fasteners/threads): **0.5** — heat-set insert sizing and PLA pull-out/torque are strong (tested); nut traps, bolt clearance/counterbores, self-tapping, and PETG/ASA/ABS numbers are absent.
