# Group B analysis: strength/anisotropy (3), large flat parts/trays (8), time/material efficiency (9)

Source pool: only fetched files with `# Status: OK`. Tiers per BRIEF (1 peer-reviewed/institutional, 2 manufacturer/established reference/tester, 3 industry blog/practitioner, 4 forum/SEO blog). "Derived" = my arithmetic on numbers the source prints, not a number the source states.

Key URLs (short labels used in tables):
- PMC-REV = https://pmc.ncbi.nlm.nih.gov/articles/PMC8157110/ (Polymers 2021, 13(10):1587, review), tier 1, 2021
- PMC-WALL = https://pmc.ncbi.nlm.nih.gov/articles/PMC9867140/ (Materials 2023, 16(2):695, Mazlan et al.), tier 1, 2023
- PMC-UV = https://pmc.ncbi.nlm.nih.gov/articles/PMC8659210/ (Polymers 2021, 13(23):4132), tier 1, 2021
- STRAT17 = https://www.stratasys.com/siteassets/sdm/resources/design-guidelines/fdm/fdm_design_guidelines_2017-1.pdf, tier 2, (c) 2015
- STRAT25 = https://www.stratasys.com/siteassets/sdm/content---website-storage/design-guides/dg_sdm_fdm_0725a.pdf?v=490918, tier 2, 2025
- XOM = https://cdn2.hubspot.net/hubfs/340051/Design_Guides/Xometry_DesignGuide_FDM.pdf (v2.1), tier 2, year not shown
- PRUSA-MOD = https://help.prusa3d.com/article/modeling-with-3d-printing-in-mind_164135, tier 2, year not shown
- PRUSA-LP = https://help.prusa3d.com/article/layers-and-perimeters_1748, tier 2, year not shown
- HUBS = https://www.hubs.com/knowledge-base/how-design-parts-fdm-3d-printing/, tier 2, year not shown
- FORGE = https://forgelabs.com/design-guides/fdm, tier 2 (service bureau, industrial FDM), 2026 page
- FICTIV = https://www.fictiv.com/articles/best-practices-for-adding-ribs-and-gussets-to-3d-printed-parts-for-structural-integrity, tier 3 (FEA, isotropic ABS), 2022
- 6C = https://www.6cproto.com/resources/blog/fdm-build-orientation-and-anisotropy/, tier 3 (no test data), 2025
- RIGID = https://www.rigidprints.co.uk/design-guide/wall-thickness, tier 3 (service bureau, Bambu printers), reviewed May 2026
- ULTI = https://ultimaker.com/learn/3d-printing-infill-density-optimizing-strength-and-speed/, tier 2 (manufacturer, no test basis shown), year not shown
- LLAMAS = https://www.luisllamas.es/en/3d-printing-orientation-anisotropy-strength/, tier 3/4 (course page, no test basis), year not shown
- SOVOL = https://www.sovol3d.com/blogs/news/3d-printed-snap-fit-joints-how-to-design-clips-that-work, tier 4 (vendor blog, "starting test values", no test basis), year not shown
- FSPECS = https://filamentspecs.com/creep-resistance-3d-printed-parts/, tier 3, year not shown
- MIT = https://fab.cba.mit.edu/classes/863.20/CBA/people/group/reports/3d.html, tier 3 (class report, Prusa), 2020
- BAMBU-A1 = https://bambulab.com/en/a1/tech-specs, tier 2
- BAMBU-X1C = https://public-cdn.bambulab.com/store/bambulab-X1-carbon-tech-specs.pdf?v=20241019045941, tier 2, 2024
- PFORUM = https://forum.prusa3d.com/forum/original-prusa-i3-mk3s-mk3-how-do-i-print-this-printing-help/corner-warp-lifting/, tier 4, 2021
- 3DSOLVED = https://3dsolved.com/3d-filament-glass-transition-temperatures/, tier 4
- HUBS-LH = https://www.hubs.com/knowledge-base/how-design-living-hinges-3d-printing/, tier 2

---

## Dimension 3: Strength and anisotropy

### Data points

| ID | Number / value | Condition | Verbatim quote (<=25 words) | URL | Tier | Year |
|---|---|---|---|---|---|---|
| B3-01 | Z tensile = 50-70% of XY | "well-printed PLA or PETG"; no test, printer or specimen stated | "the tensile strength in the Z axis is usually between 50% and 70% of the strength in the X and Y axes" | LLAMAS | 3/4 | n/a |
| B3-02 | Pure ABS: 33.96 MPa horizontal vs 17.73 MPa vertical (derived: vertical = 52% of horizontal) | Torrado et al. 2015, cited in review table; table header says changes are "relative to pure ABS", so these are the pure-ABS baselines (inference from header) | "Tensile strength decreased from 17.73 MPa to 7.41 MPa when specimen was printed vertically" | PMC-REV | 1 | 2021 |
| B3-03 | Pure ABS: 38.8 MPa horizontal vs 23.8 MPa vertical (derived: 61%) | Dul et al. 2016, review table, ABS + graphene study baseline | "Tensile strength decreased from 23.8 to 13.4 MPa at 4 wt.% when specimens were printed vertically." | PMC-REV | 1 | 2021 |
| B3-04 | ABS: 35.45 / 22.51 / 33.00 MPa at 0 deg about x / y / z axes | Raut et al. 2014, cited in review | "35.45 MPa, 22.51 MPa, and 33.00 MPa tensile strength values were reported using 0° build orientation with respect x, y, and z-axes" | PMC-REV | 1 | 2021 |
| B3-05 | ABS: 10.8 MPa (90 deg in XY) vs 9.36 MPa (90 deg in Z); counter-example, small tensile effect | Hernandez et al. 2016, ABS P430 | "This implies that the tensile strength of parts is less affected by the build orientation parameter." | PMC-REV | 1 | 2021 |
| B3-06 | ABS compressive 29.4 -> 59.3 MPa; flexural max 122 MPa at 0 deg XY | Hernandez et al. 2016 | "The compressive strength increased from 29.4 MPa (using 45° in the XY plane) to 59.3 MPa (using 0° in the XY plane)." | PMC-REV | 1 | 2021 |
| B3-07 | PLA: 29.36 MPa (X0Y0) vs 14.71 MPa (X0Y90) (derived ~50%); orientation labels as given, not mapped to "upright" | Abdelrhman et al. 2019 | "the minimum average tensile strength (14.71 MPa) was noted using X0°Y90°" | PMC-REV | 1 | 2021 |
| B3-08 | Orientation = 72.41% / 77.16% / 37.33% contribution to tensile strength (ANOVA) | ABS/Nylon, three separate studies | "only build orientation was found to have a significant impact (77.16% contribution) on the tensile strength" | PMC-REV | 1 | 2021 |
| B3-09 | Z tensile +81% with IR preheat + cooling at T_cold = 40 C | Kishore et al. 2019, research rig, not consumer printer | "The average tensile strength in z-direction was increased by 81% for T cold = 40°C." | PMC-REV | 1 | 2021 |
| B3-10 | Lowest strength in Z for tensile AND shear | Stratasys industrial FDM | "the lowest strength is in the Z-direction for both tensile and shear modes" | STRAT17 | 2 | 2015 |
| B3-11 | Layer joints are "small valleys" = stress concentrator | general FDM | "the joints between each layer are actually small valleys. This creates a stress concentration with a tendency to crack." | HUBS | 2 | n/a |
| B3-12 | Failure mode: L-bracket printed standing breaks at corner along layer line | qualitative | "The part will break suddenly along the layer line right at the corner. This is the worst possible orientation." | LLAMAS | 3/4 | n/a |
| B3-13 | Cantilever/clip: root tension side must not be a layer boundary | qualitative | "a cantilever bracket experiences its highest bending stress at the root, which should be arranged so the tension side of the bend is not a layer boundary" | 6C | 3 | 2025 |
| B3-14 | Tabs: orient parallel to XY; vertical tabs break between layers | Xometry, industrial FDM | "vertical tabs are extremely weak and may break off between layers" | XOM | 2 | n/a |
| B3-15 | Snap-fit arm printed upright: "instantaneous layer separation at the root" | vendor blog | "flexing pulls the printed layers directly apart in tension. This causes instantaneous layer separation at the root" | SOVOL | 4 | n/a |
| B3-16 | Bolt axis (through-bolt + nut): vertical hole compresses layers = safe; horizontal hole wedges layers = splits | clamping load case only | "If the hole is printed horizontally, when tightening the bolt you will be trying to separate the layers (wedge effect). The part will split." | LLAMAS | 3/4 | n/a |
| B3-17 | Bolt boss (screw in boss): screw tension load should run in-plane | different load case from B3-16 | "A boss that accepts a screw is loaded in tension when the screw is tightened, so it wants to be printed so that load runs in-plane" | 6C | 3 | 2025 |
| B3-18 | Hardware: cap/flanged screws, washers; nuts/inserts stronger than printed threads | Stratasys | "Lock nuts, embedded nuts, or metal inserts are all stronger fastening options than adding threads to the FDM plastic." | STRAT17 | 2 | 2015 |
| B3-19 | Perimeters govern strength, not infill | PrusaSlicer docs | "The strength of a model is mostly defined by the number of perimeters (not the infill)." | PRUSA-LP | 2 | n/a |
| B3-20 | Prusa profiles use >= 2 perimeters; single-perimeter seam is a weak point | PrusaSlicer | "Original Prusa profiles always use a minimum of two perimeters." | PRUSA-LP | 2 | n/a |
| B3-21 | Walls vs infill: 2 extra perimeters > raising infill 20 -> 30% | Ultimaker, no test data shown | "two extra perimeters often add more strength than raising infill from 20 % → 30 %. Treat shells as the primary load path" | ULTI | 2 | n/a |
| B3-22 | PLA Young's modulus (MPa) vs walls 1/2/3: 626.14 / 719.99 / 804.29 (20% grid infill, 0.20 mm) | ASTM D638, n=5, Lanbo PLA; see caveats in Disagreements | "increasing the wall perimeter has much more effects per increment compared to infill density" | PMC-WALL | 1 | 2023 |
| B3-23 | Wall line width: 0.45 mm (Prusa, 0.4 nozzle); 1/2/3/4 perimeters = 0.45/0.9/1.35/1.8 mm ("approximations") | PrusaSlicer, MK3S | "Walls thinner than one nozzle perimeter are not printable." | PRUSA-MOD | 2 | n/a |
| B3-24 | 2 perimeters at 0.2 mm layer = 0.86 mm (not 0.90) due to overlap | PrusaSlicer, 0.45 width | "the suggested value is 0.86 mm" | PRUSA-LP | 2 | n/a |
| B3-25 | Line 0.42 mm on 0.4 nozzle; supported wall min 0.8 mm (2 lines); freestanding fin/rib 1.0 mm; sweet spot 1.6 mm (4 lines) | Bambu printers, 0.2 mm layer | "The sweet spot for functional parts is 1.6 mm (4 lines)" | RIGID | 3 | 2026 |
| B3-26 | Per material min/recommended (mm): PLA 0.8/1.6, PETG 1/1.6, ABS 1/2, ASA 1/2, PA-CF 1.2/2, TPU 1.2/2 | Bambu, 0.4 nozzle, 0.2 mm layer; "Larger nozzles raise the minimum proportionally" | "Thicker walls are always fine; thinner walls are a gamble." | RIGID | 3 | 2026 |
| B3-27 | Industrial: recommended min wall ~= 4x slice thickness (0.25 mm -> 1.00 mm; 0.33 -> 1.32; 0.508 -> 2.54) | Stratasys industrial | "Recommended minimum wall thickness is generally 4x the layer or slice thickness." | STRAT25 | 2 | 2025 |
| B3-28 | Single contour width = 2x slice (0.25 -> 0.50 mm); single-contour walls brittle | Stratasys | "building multiple layers while using the minimum contour width will cause the feature to be brittle" | STRAT17 | 2 | 2015 |
| B3-29 | Supporting walls 1.2-1.5 mm; <2x filament width usually fails | Xometry, 0.254 mm filament/road | "walls need to be at least 0.047” - 0.06” (1.2 - 1.5 mm) thick for best results" | XOM | 2 | n/a |
| B3-30 | Min rib thickness 1.5 mm | Xometry | "a safe minimum rib thickness to follow is 0.06” (1.5 mm)" | XOM | 2 | n/a |
| B3-31 | Min wall 1 mm supported and unsupported | Forge Labs industrial | "Minimum Wall Thickness 1 mm (0.039 in)" | FORGE | 2 | 2026 |
| B3-32 | Min standalone protrusion 2 mm; knife edge: add 0.8 mm flat | Bambu | "Treat 2 mm as the floor for any standalone protrusion." | RIGID | 3 | 2026 |
| B3-33 | Pins < 5 mm dia are perimeter-only, weak joint; add base fillet | Hubs | "Smaller diameter pins (less than 5mm diameter) can be made up of only perimeter prints with no infill." | HUBS | 2 | n/a |
| B3-34 | Min pin diameter 3 mm | Forge Labs industrial | "Minimum Pin Diameter 3 mm (0.118 in)" | FORGE | 2 | 2026 |
| B3-35 | Gusset on boss: without gussets stress >2x, deflection 4x | FEA, isotropic ABS, 5 lbf | "The boss deflects four times as much at the topmost point when it has no gussets" | FICTIV | 3 | 2022 |
| B3-36 | Shelf ribs: max stress 825.1 vs 1,288 psi; SF 3.5 vs 2.3; deflection 0.03452 vs 0.3564 in | FEA, isotropic ABS, 50 lbf, ~6x8 in box | "the maximum displacement an order of magnitude higher in the shelf without ribs" | FICTIV | 3 | 2022 |
| B3-37 | 3 ribs 0.25 in tall on plate: deflection ~10x lower; ribs rotated 90 deg (not connected to supports) ~no benefit | FEA, ABS, 10 lbf, supported both ends | "ribs placed perpendicular to the supports provides a far greater reduction to maximum deflection" | FICTIV | 3 | 2022 |
| B3-38 | Rib thickness 60-80% of wall; rib height <= 3x wall; more ribs rather than taller | stated as INJECTION MOLDING guidelines | "Rib thickness should be 60-80% of wall thickness." | FICTIV | 3 | 2022 |
| B3-39 | FDM ribs/bosses/gussets need no thinning; boss = part thickness or up to 0.5 mm less | Stratasys | "It is not necessary to reduce wall thickness of a boss, rib, or gusset in FDM parts." | STRAT17 | 2 | 2015 |
| B3-40 | Match internal rib thickness to outer wall | Bambu | "Match rib thickness to the outer wall." | RIGID | 3 | 2026 |
| B3-41 | Bosses/ribs can match part thickness; use ribs for large flats | Forge Labs | "Bosses and ribs can generally be matched to part thickness" | FORGE | 2 | 2026 |
| B3-42 | Ribs must run in-plane (within a layer); rib across layers adds a layer boundary | qualitative | "A rib printed in the same plane as its parent wall acts as continuous material, while a rib standing across layers behaves like an additional layer boundary." | 6C | 3 | 2025 |
| B3-43 | Fillet: outer radius = inner radius + wall thickness | Stratasys | "Design fillets with an outer radius equal to the inner radius plus the wall thickness to maintain consistent thickness." | STRAT17 | 2 | 2015 |
| B3-44 | Fillets: share common centre (same rule as B3-43); larger fillets may improve strength | Forge Labs | "it is best to have them share a common center point in order to maintain a consistent wall thickness" | FORGE | 2 | 2026 |
| B3-45 | Use the largest fillet possible | Xometry | "It is important to use the largest fillet possible to increase the strength" | XOM | 2 | n/a |
| B3-46 | Snap/cantilever root fillet r = 0.5-1.0 t, min 0.8-1.0 mm on 0.4 nozzle | vendor "starting test value" | "the fillet radius should measure between 0.5 and 1.0 times the beam thickness (r ≥ 0.5t)" | SOVOL | 4 | n/a |
| B3-47 | Cantilever L/t 8-10 (PLA), 5-8 (PETG); taper root 100% -> tip 50% | vendor "starting test value" | "aim for a length-to-thickness ratio (L/t) between 8:1 and 10:1 for stiffer materials like PLA, and 5:1 to 8:1" | SOVOL | 4 | n/a |
| B3-48 | Clip arms 1.5-2.5 mm thick: 4 wall loops so section is all perimeters | vendor | "4 wall loops often ensure the entire cross-section is composed of continuous concentric shells" | SOVOL | 4 | n/a |
| B3-49 | Cantilever root stress sigma_max = 6FL/(b h^2) (nominal; ignores anisotropy/notches) | elastic beam estimate | "maximum root bending stress is σ max = 6FL/(bh²)" | FSPECS | 3 | n/a |
| B3-50 | Sharp internal corner raises local stress; thread roots: add radius, sharp edges are stress concentrators | Stratasys / FSPECS | "Sharp edges can be stress concentrators in plastic parts." | STRAT17 | 2 | 2015 |
| B3-51 | Thicker layers -> better adhesion and mechanical properties (industrial) | Forge Labs, 127-330 um | "Thicker layers typically result in better adhesion and better mechanical properties." | FORGE | 2 | 2026 |
| B3-52 | PLA modulus vs layer height 0.12/0.20/0.28 mm: 474.061 / 566.78 / 739.36 MPa (text says 736.39) | PMC-WALL, 20% infill, 2 walls | "higher layer height values result in better max stress and thus better a Young’s modulus" | PMC-WALL | 1 | 2023 |
| B3-53 | Layer-height evidence mixed in literature (10% infill: UTS 30 -> 40 MPa going 0.2 -> 0.3 mm; reverse at 50/100%) | Oubalouch et al. 2018 | "The dependence of the strength on layer thickness seems to be more difficult to establish" | PMC-REV | 1 | 2021 |
| B3-54 | Mitigations if orientation fixed: hotter print, wider lines (0.6/0.8 mm), metal rod, annealing | qualitative | "using wider lines (e.g., 0.6mm or 0.8mm) increases the contact surface between the lower and upper layer" | LLAMAS | 3/4 | n/a |
| B3-55 | 45 deg tilt as compromise for multi-direction loads | qualitative | "printing the part tilted at 45 degrees (using supports) can be a smart intermediate solution" | LLAMAS | 3/4 | n/a |
| B3-56 | PETG fails perpendicular to load ("superior interlayer adhesion"); PLA zig-zag along layers | PMC-UV fractography, 45/-45 raster | "Samples made from PETG ruptured along a more consistent plane perpendicular to the load, indicating superior interlayer adhesion" | PMC-UV | 1 | 2021 |
| B3-57 | Living hinge: orient so hinge width (not length) builds up layer by layer (vertical build) | Hubs | "parts should be oriented so that the hinge width rather than length is built up one layer at a time" | HUBS-LH | 2 | n/a |
| B3-58 | Heat-set insert boss wall >= 0.080 in (2.03 mm) beyond insert OD | Stratasys, Dodge Ultrasert II | "the wall surrounding the insert should be a minimum of 0.080” beyond the outer diameter of the actual insert" | STRAT25 | 2 | 2025 |

### Disagreements
- **Z/XY ratio**: LLAMAS 50-70% (PLA/PETG, no basis). PMC-REV pure-ABS pairs give derived 52% (Torrado) and 61% (Dul), consistent. But Hernandez (ABS P430, B3-05) shows only 10.8 vs 9.36 MPa (~87%) and Raut (B3-04) shows z-axis 33.00 vs x 35.45 MPa; orientation definitions differ between studies (rotation about an axis vs stacking direction), so ratios are not directly comparable. No PETG, ASA, PA, TPU numeric pair exists in the fetched pages.
- **Bolt axis**: LLAMAS (through-bolt clamping: vertical hole = layers in compression = safe) vs 6C (screw tension in boss: keep load in-plane). Not contradictory, different load cases: clamp preload across a plate vs pull-out along the boss axis. Rule must name the load case.
- **Rib sizing**: FICTIV 60-80% wall / height <=3x wall is explicitly an injection-molding rule (sink/cooling), its FEA uses isotropic ABS. STRAT17 says no thinning in FDM; RIGID says match outer wall; FORGE says match part thickness; XOM min rib 1.5 mm. For FDM the three FDM-specific sources agree: rib = wall thickness. FICTIV's ratios should not be imported to FDM.
- **Minimum wall basis**: Stratasys/Xometry key to slice thickness on industrial machines (4x slice; 1.2-1.5 mm). Prusa (0.45 mm lines; 0.86 mm for 2 at 0.2 mm) and RIGID (0.42 mm lines; 0.8 mm) key to line width on desktop 0.4 mm nozzles. Keep both, by printer class.
- **Walls vs infill (PMC-WALL caveats)**: measures Young's modulus, not strength. Three specimens with identical nominal settings (20%, 2 walls, 0.20 mm: specimens 2, 8, 11) gave 876.75, 719.99, 566.78 MPa, a spread larger than the 1->3 wall effect (626 -> 804). Infill is non-monotonic (80% = 847 < 60% = 995). Specimen 12 is 739.36 in table, 736.39 in text. Direction of the walls>infill claim agrees with PRUSA-LP, ULTI, 6C, but PMC-WALL alone is weak quantitative support.
- **Layer height**: PMC-WALL and FORGE say thicker layers stronger; PMC-REV says the literature is inconclusive and infill-dependent.

### Single-source claims
B3-01 (50-70% Z), B3-09 (+81% Z with preheat), B3-16 (bolt wedge), B3-21 (2 perimeters > +10% infill), B3-24 (0.86 mm), B3-26 (per-material table), B3-27 (4x slice), B3-32 (2 mm protrusion), B3-43 (outer = inner + t; FORGE gives the same rule in words), B3-46/47/48 (SOVOL only, tier 4), B3-49 (formula), B3-56 (PETG interlayer), B3-58 (0.080 in insert wall).

### Gaps (needed, not in fetched pages)
- Measured Z vs XY strength for PLA, PETG, ABS/ASA, PA, PC on desktop printers with a stated test (CNC Kitchen layer adhesion tests). Query: `cnckitchen layer adhesion strength PLA PETG Z XY tensile test`; `interlayer bonding bulk-material strength extrusion fullcontrol`.
- Stress concentration factor for sharp vs filleted internal corners in FDM; fillet radius as multiple of wall for general brackets (not snap fits). Query: `FDM printed notch fillet radius stress concentration test`.
- Gusset proportions (height/length ratio, thickness) for FDM. Query: `3D printed gusset size ratio bracket test`.
- Hook/clamp/ear failure test data (e.g. CNC Kitchen hook tests, orientation). Query: `cnckitchen hook orientation test strength perimeters infill`.

### Follow-up URLs (from pool.txt, not citable yet)
- http://fullcontrolgcode.com/wp-content/uploads/2020/07/Author-version-Interlayer-bonding-has-bulk-material-strength-in-extrusion-additive-manufacturing-New-understanding-of-anisotropy.pdf
- https://unige.iris.cineca.it/retrieve/9b5e45b4-c5d8-4c7b-ba57-b3df51f1057c/phdunige_4082970.pdf (inter-layer adhesion thesis)
- https://www.sciencedirect.com/science/article/pii/S0263822323005573 (interlayer fracture)
- https://dergipark.org.tr/en/pub/ij3dptdi/article/1779348 (PLA/PETG/ABS tensile vs orientation)
- https://www.researchgate.net/publication/318015853_Effect_of_External_Perimeter_on_Flexural_Strength_of_FDM_Build_Parts
- https://www.researchgate.net/publication/360808856_Comparison_of_Maximum_Number_of_Walls_and_100_Infill_Density_Parameters_on_Flexural_Strength_to_Obtain_FDM_Build_3D_Solid_Parts
- https://www.cnckitchen.com/blog/helicoils-threaded-insets-and-embedded-nuts-in-3d-prints-strength-amp-strength-assessment (404 on first fetch; retry correct slug)

### UNSOURCED (not citable, search before use)
- PETG typically has better layer adhesion than PLA in Z tests (PMC-UV only infers it from fracture surface).
- Heat-set insert and threaded holes should have the screw axis along Z for pull-out.

---

## Dimension 8: Large flat parts and trays

### Data points

| ID | Number / value | Condition | Verbatim quote (<=25 words) | URL | Tier | Year |
|---|---|---|---|---|---|---|
| B8-01 | Build volume 256 x 256 x 256 mm (spec "Build Volume", not "usable") | Bambu A1, 0.4 mm nozzle included | "Build Volume: 256mm*256mm*256mm" | BAMBU-A1 | 2 | 2026 page |
| B8-02 | Build volume (W D H) 256 x 256 x 256 mm3 | Bambu X1-Carbon, 0.4 mm nozzle | "Build Volume(W D H) 256 x 256 x 256 mm³" | BAMBU-X1C | 2 | 2024 |
| B8-03 | A1: PLA/PETG/TPU/PVA ideal; ABS/ASA/PC/PA/CF "Not Recommended"; bed max 100 C | Bambu A1 (open frame) | "ABS, ASA, PC, PA, PET, Carbon/Glass Fiber Reinforced Polymer: Not Recommended" | BAMBU-A1 | 2 | 2026 page |
| B8-04 | X1C: bed 110 C @220 V / 120 C @110 V; chamber temperature regulator fan; PA/PC "Ideal" | Bambu X1C (enclosed) | "Max Build Plate Temperature 110 @220 V, 120 @110 V" | BAMBU-X1C | 2 | 2024 |
| B8-05 | Industrial max 914 x 610 x 914 mm (36 x 24 x 36 in) | Stratasys Direct | "36” x 24” x 36” (X, Y and Z) (914 mm x 610 mm x 914 mm)" | STRAT25 | 2 | 2025 |
| B8-06 | Warping mechanism: base cools and contracts while hot layers above; ABS more prone than PLA | general | "This causes differential cooling, and can result in the base layer curling up and away from the build plate" | HUBS | 2 | n/a |
| B8-07 | Design fix: 45 deg chamfer or radius on all edges touching bed | Hubs | "include a 45° chamfer or radius on all edges touching the build plate" | HUBS | 2 | n/a |
| B8-08 | Ribs on thin-walled/long sections reduce warp | Stratasys (heated chamber) | "to avoid potential warping (deformation of vertical walls) when building thin-walled sections of a model, designers might select to add ribs" | STRAT17 | 2 | 2015 |
| B8-09 | Ribs may prevent warpage on long thin-walled sections | Fictiv | "On long, thin-walled sections, ribs may also prevent warpage induced during the fabrication process." | FICTIV | 3 | 2022 |
| B8-10 | Flat/broad parts and uneven wall thickness prone to warp (Nylon 12) | Xometry | "flat or broad parts, and parts with uneven wall thicknesses will be prone to significant deviations or warp" | XOM | 2 | n/a |
| B8-11 | Thick and variable-thickness geometry deforms; follow injection-moulding uniform-wall rules | Forge Labs | "Thicker geometries and walls with variable thickness are at risk of deformation due to shrinkage and stress." | FORGE | 2 | 2026 |
| B8-12 | ABS: walls below 1 mm "cup as the part cools" | Bambu printers | "Thinner walls cup as the part cools." | RIGID | 3 | 2026 |
| B8-13 | Use ribs to support large flat surfaces | Forge Labs | "Use ribs to support large flat surfaces" | FORGE | 2 | 2026 |
| B8-14 | Mouse-ear: cylinder one first-layer tall, 1/4 overlapping the corner | PrusaSlicer, PETG 230/85 C, MK3S; no diameter given | "Move the circle to a corner of your model so that a quarter of it overlaps, creating a \"Mickey Mouse\" ear." | PFORUM | 4 | 2021 |
| B8-15 | Bed near Tg reduces warp (claim "completely eliminated" is overstated) | SEO blog | "if we set its temperature very close to the glass transition temperature of the filament, warping will be completely eliminated" | 3DSOLVED | 4 | n/a |
| B8-16 | Low infill under large top skins sags; use >= 3 top layers (0.3 mm layers: 3; 0.1 mm: 9) | PrusaSlicer | "we suggest at least 3 top layers" | PRUSA-LP | 2 | n/a |
| B8-17 | Low infill: large flat surfaces show imperfections; high infill can bulge | Ultimaker | "particularly on large flat surfaces where insufficient internal support allows the outer walls to sag" | ULTI | 2 | n/a |
| B8-18 | Plate stiffness: three 0.25 in ribs cut deflection ~10x; ribs must connect to supports | FEA ABS | "We’ve cut our total deflection down by almost an order of magnitude again, simply by adding three small ribs!" | FICTIV | 3 | 2022 |
| B8-19 | Ribbed section loads mostly in-plane; ribs better than thicker wall in printed parts | qualitative | "ribs and gussets are often more effective in printed parts than increasing wall thickness" | 6C | 3 | 2025 |
| B8-20 | Too-large parts: section and join (dovetail, tongue-and-groove) | Stratasys / Forge | "Sectioned parts will generally have a dovetail connection." | STRAT25 | 2 | 2025 |
| B8-21 | Open-air vs heated chamber: warp "not a common problem like other open-air systems" | Stratasys industrial | "warp is not a common problem like other open-air systems" | STRAT25 | 2 | 2025 |

### Disagreements
- **Solid vs ribbed for flats**: STRAT17/25 say FDM parts can be designed solid; FORGE/FICTIV/6C push ribs for flats. Stratasys context is a heated-chamber industrial machine where warp is rare (B8-21); on open-frame desktop printers (A1) thick solid flats are the case Hubs/Xometry/Forge warn warp. Holds by printer class.
- **Bed at Tg**: 3DSOLVED claims elimination; no other source quantifies. Treat as tier-4 claim only.

### Single-source claims
B8-07 (45 deg chamfer for warp), B8-12 (ABS cupping), B8-14 (ear geometry, forum), B8-15, B8-16 (top-layer counts), B8-18 (FEA only).

### Gaps (needed, not in fetched pages)
- **Bambu P1P/P1S build volume and usable area**: no fetched page. wiki.bambulab.com print-volume-limitations FAILED (JS). Query: `bambulab.com p1s tech-specs build volume`; `Bambu Lab print volume limitations wiki usable area excluded`.
- **Usable XY vs spec for A1/X1C** (purge/wiper zones, AMS, nozzle wiping, LiDAR zone): gap. Follow-up: https://forum.bambulab.com/t/what-is-the-real-maximum-print-volume/12875, https://bambureviews.com/posts/bambu-build-volume-and-footprint/, https://bambulab.com/en/compare.
- A1 mini, Prusa MK4S/Core One, Ender bed sizes: not fetched.
- **Thickness vs stiffness cubic relation** (plate/beam bending stiffness proportional to t^3): NOT stated in any fetched page. FSPECS only gives stress sigma = 6FL/(bh^2) (h^2 dependence of stress). Query: `plate bending stiffness thickness cubed flexural rigidity D = E t^3 / 12(1-nu^2)` from a textbook/engineering reference.
- Mouse-ear diameter, brim width numbers; corner-radius size to reduce lift; quantified warp vs part length. Query: `mouse ears diameter warp corner 3D print test`; `Minimizing warpage macro-size FDM parts` (researchgate 351399269 FAILED).
- Hole-pattern / honeycomb web sizing for trays (web width vs hole size): nothing fetched. Query: `3D printed perforated tray web width hole spacing stiffness`.

### Follow-up URLs (pool)
- https://forum.prusa3d.com/forum/original-prusa-i3-mk3s-mk3-how-do-i-print-this-printing-help/large-flat-print-is-warping/
- https://www.researchgate.net/publication/351399269_Minimizing_Warpage_for_Macro-Size_Fused_Deposition_Modeling_Parts
- https://www.fabdigit.com/guides/3d-printing-wall-thickness/ (ribs and warping)
- https://layercraftlog.com/fdm-printing/does-the-shape-of-the-model-affect-how-much-print-warping-occurs (tier 4)
- https://forum.bambulab.com/t/what-is-the-real-maximum-print-volume/12875
- https://bambulab.com/en/compare

### UNSOURCED (not citable, search before use)
- Bending stiffness of a flat plate scales with thickness cubed; doubling thickness = 8x stiffness, 2x mass.
- P1S/P1P spec build volume equals 256 x 256 x 256 mm; A1 mini 180 x 180 x 180 mm.
- Long straight first-layer edges shrink more than short segmented ones (CNC Kitchen Hilbert-curve note refers to overhangs, not beds).

---

## Dimension 9: Time and material efficiency without losing strength

### Data points

| ID | Number / value | Condition | Verbatim quote (<=25 words) | URL | Tier | Year |
|---|---|---|---|---|---|---|
| B9-01 | Perimeters > infill for strength (see B3-19) | PrusaSlicer | "If you want a stronger print, increase the number of perimeters." | PRUSA-LP | 2 | n/a |
| B9-02 | +2 perimeters > infill 20 -> 30%; 20-40% infill = good strength/weight | Ultimaker | "For many uses, densities between 20% and 40% provide good strength-to-weight ratios" | ULTI | 2 | n/a |
| B9-03 | Infill for stiff parts: PLA 20-30%, PETG 25-40%, ABS 30-50%, PA 35-50%, CF-filled 15-25% (assumes 2-3 walls) | Ultimaker, no test basis | "Figures assume 2–3 perimeter walls and a strength-oriented pattern (cubic, gyroid, tri-hex)." | ULTI | 2 | n/a |
| B9-04 | Infill/wall overlap 10-25% | Ultimaker | "Most uses benefit from overlap percentages between 10% and 25%" | ULTI | 2 | n/a |
| B9-05 | Lightning infill: non-functional only | Ultimaker | "it reduces strength and should only be used for non-functional parts or rapid prototypes" | ULTI | 2 | n/a |
| B9-06 | Wall count "efficient per gram"; infill adds weight for less benefit at high fractions | qualitative table | "Wall count Adds continuous material in the strong direction Rises with material and print time; efficient per gram" | 6C | 3 | 2025 |
| B9-07 | 10% infill: part behaves like hollow shell; too weak for structural | qualitative | "At low density the internal lattice contributes little, so the part behaves like a hollow shell" | 6C | 3 | 2025 |
| B9-08 | Compression through thickness is the exception where infill matters | qualitative | "The exception is a part loaded in compression through its thickness, where the internal structure is doing the work." | 6C | 3 | 2025 |
| B9-09 | Specific (per-mass) flexural properties similar across infill; shell provides main strength; 50% less efficient than 100% and 20% in tension | Akhoundi et al. 2019 via review | "the 50% infill is not as efficient as 100% and 20%" | PMC-REV | 1 | 2021 |
| B9-10 | Specific moduli not strongly affected by infill "as the solid shell will provide the main strength" | same | "The specific tensile and flexural moduli are not affected to the extreme by the variation of the infill as the solid shell will provide the main strength" | PMC-REV | 1 | 2021 |
| B9-11 | PLA modulus vs infill 0/20/40/60/80/100%: 703 / 877 / 871 / 995 / 847 / 1352 MPa (non-monotonic) | PMC-WALL, 2 walls, 0.2 mm, grid | "Some end products may have a weight requirement; thus, making a 100% infill 3D-printed part is not always the right solution." | PMC-WALL | 1 | 2023 |
| B9-12 | Higher layer height: stronger (their data) and faster, rougher | PMC-WALL | "Parts or products without such aesthetic requirements should be printed in higher layer height since it would result in better strength and less printing time" | PMC-WALL | 1 | 2023 |
| B9-13 | Layer height is "the main factor" for print time; max ~80% of nozzle (0.32 mm on 0.4) | PrusaSlicer | "The layer height should be below 80% of the nozzle diameter (e.g. the maximum layer height with a 0.4 mm nozzle is about 0.32 mm)." | PRUSA-LP | 2 | n/a |
| B9-14 | Print time largely driven by material volume; ribs/gussets cut volume vs solid | Fictiv | "print time is largely driven by the volume of material for a specific component" | FICTIV | 3 | 2022 |
| B9-15 | Industrial: designing solid instead of hollow+ribs/bosses can reduce build time | Stratasys (machines with support material and sparse fill) | "FDM parts can be designed solid rather than using a hollowed-out design supported by bosses and ribs, and this can reduce build time, lowering cost." | STRAT25 | 2 | 2025 |
| B9-16 | Bosses/ribs keep material minimal and reduce build time and support | Forge Labs | "Bosses and ribs are an effective way to add stiffness to a part while keeping material consumption to a minimum" | FORGE | 2 | 2026 |
| B9-17 | Remove material from low-stress regions rather than thinning whole section | qualitative | "removing material from the low-stress regions of the part is more effective than thinning the whole section" | 6C | 3 | 2025 |
| B9-18 | Wall at integer multiple of line width; Prusa "recommended thin wall thickness" removes perimeter overlap | RIGID / PRUSA-LP | "Aim for walls that are an integer multiple of the line width." | RIGID | 3 | 2026 |
| B9-19 | Why chunky: a wall below 2 perimeters wide gets no infill; thin pins (<5 mm) are perimeter-only | Prusa / Hubs | "If there is enough space, an infill pattern fills the void between these inside/outside perimeters." | PRUSA-LP | 2 | n/a |
| B9-20 | 15% infill sufficient structurally for a hand print | MIT class, Prusa, 0/15/50/80% | "The 15%, which is typical for Prusa infill, was sufficient structurally." | MIT | 3 | 2020 |
| B9-21 | Splitting/reorienting lowers cost and time and improves strength | Hubs | "Splitting a model, reorienting holes and specifying build direction are all factors that can lower cost, accelerate the printing process and improve a design’s strength" | HUBS | 2 | n/a |
| B9-22 | Gusset/rib FEA: same material, stress halves and deflection /4 to /10 (see B3-35..37) | FEA ABS | "ribs and gussets greatly improves plastic parts’ strength without adding too much material" | FICTIV | 3 | 2022 |
| B9-23 | Variable/adaptive infill: denser where stressed | Ultimaker | "a bracket might use high-density infill in stress-bearing regions while using minimal infill in decorative sections" | ULTI | 2 | n/a |
| B9-24 | Long surfaces parallel to XY save money and time | Xometry | "Long surfaces will also save a lot of money and time if cross sections orient parallel to the xy-plane." | XOM | 2 | n/a |

### Disagreements
- **Solid vs ribbed for time**: STRAT25 (solid can cut build time; their machines need support under hollow/ribbed geometry and print sparse fill internally) vs FICTIV/FORGE (ribs cut volume and time). Desktop printers with sparse infill already hollow solids; the trade depends on whether ribs need support. Both stand, by machine context.
- **Infill effect size**: ULTI table and PMC-WALL say more infill adds stiffness; PMC-REV (Akhoundi) says per-mass properties are similar and 50% is less efficient than 20% or 100%. PMC-WALL shows non-monotonic results (80% < 60%) with large repeat scatter. Consistent conclusion: walls first; infill increments are weak per gram.
- **Layer height**: PMC-WALL (thicker = stronger and faster) vs PMC-REV (literature mixed). Time benefit is uncontested.

### Single-source claims
B9-03 (per-material infill ranges), B9-04 (overlap 10-25%), B9-09 (50% less efficient), B9-11/12 (single study, high scatter), B9-13 (80% nozzle rule), B9-14 (time ~ volume), B9-15, B9-20 (class report, qualitative "sufficient").

### Gaps (needed, not in fetched pages)
- Measured print time and mass per added perimeter vs per +10% infill on Bambu/Prusa for a reference part. Query: `print time grams per perimeter vs infill percent test cnckitchen`.
- Strength-per-gram comparison walls vs infill with tested strength (not modulus). Query: `cnckitchen infill vs perimeters strength per weight test`; ResearchGate 318015853 / 360808856 (pool).
- Why designs end up chunky: no source explicitly frames it; only the mechanics in B9-19. Query: `why 3D printed parts over-designed thick walls solid infill design for FDM`.
- Gyroid vs grid vs cubic numeric strength/time comparison: ULTI is qualitative. Query: `infill pattern tensile flexural comparison gyroid cubic grid PLA test`.

### Follow-up URLs (pool)
- https://www.researchgate.net/publication/360808856_Comparison_of_Maximum_Number_of_Walls_and_100_Infill_Density_Parameters_on_Flexural_Strength_to_Obtain_FDM_Build_3D_Solid_Parts
- https://www.researchgate.net/publication/318015853_Effect_of_External_Perimeter_on_Flexural_Strength_of_FDM_Build_Parts
- https://pmc.ncbi.nlm.nih.gov/articles/PMC12788003/ (infill geometry, FAILED JS; retry)
- https://www.sovol3d.com/blogs/news/3d-printing-infill-patterns-explained-strength-weight-and-print-time (tier 4)
- https://www.cnckitchen.com/ gradient-infill post (teaser in arc-overhangs page: "on my test hook it didn't beat simply raising the infill percentage", 2020; fetch the post itself)

### UNSOURCED (not citable, search before use)
- Each extra perimeter adds roughly one line width of material per side; infill time scales with internal volume times density.
- Ironing, top-layer count and seam placement affect time more than infill above ~20%.

---

## Confidence
- Dimension 3 (strength/anisotropy): 0.65. Strong agreement on direction (layers weakest, perimeters govern, keep tension in-plane, fillets, ribs match wall). Weak on per-material Z/XY numbers (only ABS from tier 1, PLA/PETG only tier 3/4) and on fillet/gusset ratios (snap-fit tier 4 only).
- Dimension 8 (large flats/trays): 0.35. Only A1 and X1C spec volumes (not usable area), no P1 data, no cubic stiffness source, no ear/brim/hole-web numbers.
- Dimension 9 (time/material efficiency): 0.5. Walls-over-infill consensus across tier 1-3; quantitative per-gram and per-minute data missing; PMC-WALL has high scatter.
