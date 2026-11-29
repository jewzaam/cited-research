# Group A analysis: orientation, support avoidance, CAD pre-print checks

Source pool: only files in `fetched\` with `Status: OK`. Tiers: 1 peer-reviewed/institutional, 2 manufacturer/established reference, 3 practitioner/industry blog, 4 forum/SEO blog. Year "n/s" = not shown on the fetched page.

**Angle convention warning (applies to every overhang number below).** Sources disagree on whether the angle is measured from vertical or from horizontal, and some do not say. PrusaSlicer's threshold is "measured from the horizontal plane ... (90=vertical)" (A1-07), i.e. a *larger* threshold value = steeper wall = *easier*. Xometry and Rigid Prints use "from vertical" (larger = harder). Prusa's own modeling guide (A1-01/02) gives 45-60 deg / 75 deg without stating the reference. The rulebook must state one convention (recommend: degrees from vertical, 0 = wall, 90 = flat ceiling) and convert.

Failed fetches relevant to this group (not used): 3dprinting.stackexchange 19225 "practical overhang limits" (403), OpenSCAD Wikibooks CSG Modelling and FAQ (429), Stratasys Direct PDF (404), Bambu wiki print-volume/line-width/wall-generator (JS).

---

## Dimension 1: Orientation as design input

| ID | Value | Condition | Verbatim quote | URL | Tier | Year |
|---|---|---|---|---|---|---|
| A1-01 | 45-60 deg clean overhang | Generic desktop FFF, depends on nozzle + settings; reference axis not stated | "A 3D printer can cleanly print overhanging structures with an angle between 45 and 60 degrees , depending on your nozzle diameter and settings." | https://help.prusa3d.com/article/modeling-with-3d-printing-in-mind_164135 | 2 | n/s |
| A1-02 | up to 75 deg without supports | Prusa MK4S, CORE One/+, CORE One L (Nextruder + 360 deg cooling) | "Our FDM printer models with Nextruder and 360° cooling can print overhangs of up to 75° without supports." | same | 2 | n/s |
| A1-03 | < 45 deg possible limit with 0.25 mm nozzle | Smaller nozzle | "For smaller nozzles, like 0.25 mm, the angle might be less than 45 degrees." | same | 2 | n/s |
| A1-04 | 45 deg; 50% layer support | Generic FDM, "depending on the material" | "an overhang can usually be printed up to 45° without compromising quality. At 45°, the newly printed layer is supported by 50% of the previous layer." | https://www.hubs.com/knowledge-base/how-design-parts-fdm-3d-printing/ | 2 | n/s |
| A1-05 | > 45 deg from vertical needs support | Industrial FDM service (Xometry) | "Support material is required for overhanging surfaces greater than 45 degrees from vertical" | https://cdn2.hubspot.net/hubfs/340051/Design_Guides/Xometry_DesignGuide_FDM.pdf | 2 | n/s (guide V2.1) |
| A1-06 | Per material, from vertical: PLA 60 deg, PETG 50, ABS 45, ASA 45, PA-CF 45, TPU 40 | Service bureau table; no test method stated | "Material Max overhang from vertical ... PLA 60° ... PETG 50° ... ABS 45° ... TPU 40°" | https://www.rigidprints.co.uk/design-guide/overhangs-and-supports | 3 (no test basis stated) | n/s |
| A1-06b | 50-60 deg typical; "70 deg+ almost always need support" | Same page, "measured from the build plate" | "modern slicers and well-cooled materials can comfortably hold 50-60° without supports" / "Angles measured from the build plate. 70°+ overhangs almost always need support." | same | 3 | n/s |
| A1-07 | Slicer threshold convention; example thresholds 55/35/15 | PrusaSlicer "Overhang threshold" | "the most horizontal slope (measured from the horizontal plane) that you can print without support material (90=vertical)." | https://help.prusa3d.com/article/support-material_1698 | 2 | n/s |
| A1-08 | cohesion lost at 50 deg; bridged full 25 mm test | One Prusa printer, pre-made test block, MIT class group (unsupported angle test) | "Unsupported angle: we started to lose cohesion at 50°" / "The Prusa was fully capable of bridging to the maximum 25 mm test" | https://fab.cba.mit.edu/classes/863.20/CBA/people/group/reports/3d.html | 3 (single-print class report) | 2020 (URL "863.20") |
| A1-09 | Bridge max per material at 0.2 mm layer: PLA 20 mm, PETG 12, ABS 8, ASA 8, PA-CF 6, TPU 4 | Service bureau "working maxima at 0.2 mm layer height" | "The numbers in the table above are working maxima at 0.2 mm layer height." | https://www.rigidprints.co.uk/design-guide/overhangs-and-supports | 3 | n/s |
| A1-10 | Bridge < 5 mm for no sag/marks | Surface-finish rule, generic FDM | "sagging or marks from support material are to some extent always present unless the bridge is less than 5mm." | https://www.hubs.com/knowledge-base/how-design-parts-fdm-3d-printing/ | 2 | n/s |
| A1-11 | No universal max bridge span; reported: Cura 5.12.1 bridge-wall min length 5 mm default; UltiMaker 10 mm guideline + 25 mm Tough PLA example; study 25-43 mm tested with 33-37 mm limit | Secondary summary of several sources | "There is no reliable universal maximum bridge span." / "10 mm guideline, with a 25 mm Tough PLA example under optimization and active cooling." | https://www.3dmag.com/3d-wikipedia/3d-printing-bridging-settings-materials-and-limits/ | 4 (aggregator; underlying sources not fetched) | n/s (cites 2026 study) |
| A1-12 | Bridges only short; best fix is reorientation | Prusa troubleshooting | "the rule of thumb here is to try to avoid bridges and supports completely." | https://help.prusa3d.com/article/poor-bridging_1802 | 2 | n/s |
| A1-13 | Long bridge: split with support island mid-span | PrusaSlicer support enforcer | "use support enforcers to create a support island half-way through." | same | 2 | n/s |
| A1-14 | PETG bridges/overhangs worse than PLA | Reported from Prusa PETG guide by 3dmag | "Prusa explicitly lists PETG as weaker on bridging and overhangs than PLA" | https://www.3dmag.com/3d-wikipedia/3d-printing-bridging-settings-materials-and-limits/ | 4 (secondary) | n/s |
| A1-15 | PETG-CF bridges sag even after tuning | Prusa staff reply, Prusament PETG-CF | "even other brands of PETG-CF behave similarly. You can partly improve the bridging performance by increasing the bridging speed and overal cooling." | https://help.prusa3d.com/article/poor-bridging_1802 (comments) | 4 (comment) | n/s |
| A1-16 | Layer height <= 80% of nozzle (0.32 mm for 0.4 mm) | PrusaSlicer | "The layer height should be below 80% of the nozzle diameter (e.g. the maximum layer height with a 0.4 mm nozzle is about 0.32 mm)." | https://help.prusa3d.com/article/layers-and-perimeters_1748 | 2 | n/s |
| A1-17 | First layer 0.20 mm in all Prusa profiles | PrusaSlicer profiles | "Original Prusa print profiles always use 0.20 mm as the first layer height." | same | 2 | n/s |
| A1-18 | Thin/poor footprint: enforce support/raft for first N layers (example 100) | PrusaSlicer | "useful for getting more adhesion of objects having a very thin or poor footprint on the build plate." | https://help.prusa3d.com/article/support-material_1698 | 2 | n/s |
| A1-19 | 45 deg chamfer or radius on all bed-contact edges | Elephant foot + warping (ABS worse than PLA) | "include a 45° chamfer or radius on all edges touching the build plate." | https://www.hubs.com/knowledge-base/how-design-parts-fdm-3d-printing/ | 2 | n/s |
| A1-20 | Corner lifting: brim or "Mickey Mouse ear" disc, Z = first layer height | MK3S, PETG 230/85 C, forum | "Put a brim around the model, or as it only seems to be one corner, put a Mickey Mouse ear on that corner" | https://forum.prusa3d.com/forum/original-prusa-i3-mk3s-mk3-how-do-i-print-this-printing-help/corner-warp-lifting/ | 4 | n/s |
| A1-21 | Rotate 90 deg to make horizontal holes vertical; priority order for multi-direction holes | Generic FDM | "prioritize blind holes, followed by holes with smallest to largest diameters and then the criticality of hole size." | https://www.hubs.com/knowledge-base/how-design-parts-fdm-3d-printing/ | 2 | n/s |
| A1-22 | Lying bracket on side: 90 deg overhang -> 30 deg | Service bureau example | "Lying a bracket on its side often turns a 90° overhang into a manageable 30°." | https://www.rigidprints.co.uk/design-guide/overhangs-and-supports | 3 | n/s |
| A1-23 | Tilt 45 deg (with supports) for multi-direction loads | Practitioner course | "printing the part tilted at 45 degrees (using supports) can be a smart intermediate solution." | https://www.luisllamas.es/en/3d-printing-orientation-anisotropy-strength/ | 4 | n/s |
| A1-24 | Orient so tension/bending stays in-plane even at support/time cost | Vendor DFM blog | "orient the part so that bending and tension run along the layer planes, even when that orientation costs more support material or print time." | https://www.6cproto.com/resources/blog/fdm-build-orientation-and-anisotropy/ | 3 | n/s |
| A1-25 | Z is weakest in tensile + shear | Stratasys Direct guide | "the lowest strength is in the Z-direction for both tensile and shear modes." | https://www.stratasys.com/siteassets/sdm/resources/design-guidelines/fdm/fdm_design_guidelines_2017-1.pdf | 2 | 2017 |
| A1-26 | Concentric features best with layers parallel to XY; tabs strong on side but then stepping | Xometry | "Concentric features resolve best when layers print parallel to the xy-axis." | https://cdn2.hubspot.net/hubfs/340051/Design_Guides/Xometry_DesignGuide_FDM.pdf | 2 | n/s |
| A1-27 | Supported surface rougher than bed/side wall; lower overhang angle looks better even with support | Prusa | "surfaces with a lower overhang angle look much better even with supports." | https://help.prusa3d.com/article/modeling-with-3d-printing-in-mind_164135 | 2 | n/s |
| A1-28 | Box casing half built exterior face down so no internal support | Stratasys Direct | "half of a box-shaped casing will be built with the main exterior facing down, so that no internal support is needed." | https://www.stratasys.com/siteassets/sdm/resources/design-guidelines/fdm/fdm_design_guidelines_2017-1.pdf | 2 | 2017 |

### Disagreements
- **Generic overhang limit.** Hubs 45 deg (A1-04) and Xometry 45 deg from vertical (A1-05) vs Prusa 45-60 deg generic (A1-01) and 75 deg on Nextruder printers (A1-02) vs Rigid Prints 50-60 deg (A1-06b) vs MIT group "lose cohesion at 50 deg" (A1-08). Likely explanation: Hubs/Xometry are quality-first service-bureau rules (industrial machines often print with soluble support, so there is little incentive to push angles); Prusa 75 deg is a vendor claim for one cooling design; MIT is one print on an older Prusa (2020). Rule: 45 deg from vertical is the portable safe default; 60 deg PLA on a well-cooled printer; >= 70 deg only on printers with a vendor claim and after a test print.
- **Rigid Prints is internally inconsistent:** the table says "from vertical" while the caption says "measured from the build plate" and "70 deg+ ... need support". Read as from vertical only, it matches the rest. Treat the table with caution.
- **Bridge length.** Hubs < 5 mm (finish), UltiMaker 10 mm (via 3dmag), Rigid Prints PLA 20 mm at 0.2 mm layer, MIT 25 mm passed, study 33-37 mm limit (via 3dmag). These are different quality targets (no visible sag vs gap closes). Rule must state the target: <= 5 mm when underside finish matters; <= 10-20 mm PLA functional; above that test or split.
- **Tilting.** Luis Llamas suggests 45 deg tilt with supports for mixed loads (A1-23); 6CProto says orient for the load path even at support cost (A1-24); Prusa says orientation for strength matters (A1-27 context). No fetched source quantifies when a tilt to avoid supports *hurts* (stepping on shallow surfaces is noted by Xometry: "layer stepping is especially noticeable for shallow-angled and curved surfaces").

### Single-source claims
- 75 deg overhang on Nextruder/360 deg cooling (Prusa only, vendor claim, A1-02).
- < 45 deg for 0.25 mm nozzles (Prusa only, A1-03).
- Per-material overhang and bridge tables (Rigid Prints only, no test basis, A1-06/A1-09).
- 50% overlap explanation at 45 deg (Hubs only; it is geometry: at 45 deg the layer offset equals the layer height, so with line width ~2x layer height ~50% overlaps; that inference is mine, not sourced).
- Hole orientation priority order (Hubs only, A1-21).
- 45 deg tilt for multi-direction loads (Luis Llamas only, tier 4).
- 90 -> 30 deg by lying a bracket on its side (Rigid Prints only; example, not a rule).
- Mickey Mouse ears (forum only).

### Gaps (needed, not in fetched pages)
- Tall/slender parts: no fetched source gives a height-to-footprint ratio, wobble limit, or a minimum brim width. Queries: "FDM tall thin part aspect ratio wobble brim width mm", "PrusaSlicer brim width tall objects", "Bambu Studio brim auto tall part".
- First-layer contact area minimum for adhesion (mm^2 or fraction): none. Query: "minimum bed contact area FDM part adhesion warping test".
- Edge-standing parts (printed on an edge) adhesion guidance: none.
- Overhang vs layer height dependence: no fetched data (only nozzle). Query: "overhang angle vs layer height test 0.1 0.2 0.3 mm".
- Bambu printers overhang/bridge capability: no vendor statement fetched. Query: "Bambu Lab wiki overhang support threshold angle default".
- Default PrusaSlicer support threshold value and default top contact Z distance not shown in the fetched text (only the examples 55/35/15).

### Follow-up URLs (from pool.txt, not citable yet)
- https://www.3dmag.com/3d-wikipedia/3d-printing-overhang-support-angles-materials/
- https://www.youtube.com/watch?v=fMMgsoDYIE8 ("How Steep Can You Go?")
- https://forum.prusa3d.com/forum/prusaslicer/understand-bridging-perimeters-how-they-are-detected/
- https://www.weerg.com/guides/orientation-in-fdm-3d-printing
- https://www.3dmag.com/3d-wikipedia/first-layer-adhesion-3d-printing/
- https://thevirtualfoundry.com/brim-on-3d-print/
- Retry: https://3dprinting.stackexchange.com/questions/19225/practical-overhang-limits

---

## Dimension 2: Avoiding supports

| ID | Value | Condition | Verbatim quote | URL | Tier | Year |
|---|---|---|---|---|---|---|
| A2-01 | Chamfer instead of fillet on bed-facing edges | Bed-facing (downward) edges, when finish matters | "If oriented towards the print bed, fillets create a very steep overhang ... ​use chamfer instead​ if a perfect part finish is a priority." | https://help.prusa3d.com/article/modeling-with-3d-printing-in-mind_164135 | 2 | n/s |
| A2-02 | 45 deg chamfer on downward edges | Service bureau | "Chamfer instead of fillet on downward-facing edges. A 45° chamfer prints clean; a fillet's underside hangs unsupported." | https://www.rigidprints.co.uk/design-guide/overhangs-and-supports | 3 | n/s |
| A2-03 | Fillet helps surface "gradually grow" and avoid support | Xometry, fillets as reinforcement (orientation unspecified) | "adding a fillet will help the surface gradually grow, and continually support itself." | https://cdn2.hubspot.net/hubfs/340051/Design_Guides/Xometry_DesignGuide_FDM.pdf | 2 | n/s |
| A2-04 | Chamfer on mating edges eases assembly | Slot-together parts | "Using a chamfer on the edges of two parts that slot together can save you a lot of effort when assembling." | https://help.prusa3d.com/article/modeling-with-3d-printing-in-mind_164135 | 2 | n/s |
| A2-05 | Teardrop or hexagonal horizontal holes; round needs support above equator | Horizontal holes | "Use teardrop or hexagonal holes for horizontal openings. Round horizontal holes need supports above the equator; teardrops don't." | https://www.rigidprints.co.uk/design-guide/overhangs-and-supports | 3 | n/s |
| A2-06 | Flat roofs -> chamfers, teardrops or arches | Bridge-producing features (slots, windows, counterbores) | "split the part into two easier bodies, replace flat roofs with chamfers or teardrops, or turn a straight ceiling into an arch." | https://www.3dmag.com/3d-wikipedia/3d-printing-bridging-settings-materials-and-limits/ | 4 | n/s |
| A2-07 | Horizontal bores print less accurately/oval; vertical holes more accurate | Industrial FDM | "Depending on orientation, circular holes can resolve as ovals" / "Vertical holes print more accurately than horizontal ones due to layer stacking." | https://forgelabs.com/design-guides/fdm | 3 | n/s |
| A2-08 | Split model to reduce supports; glue; model pegs for alignment | Prusa | "you might want to model in some pegs for alignment and strength." | https://help.prusa3d.com/article/modeling-with-3d-printing-in-mind_164135 | 2 | n/s |
| A2-09 | Split to eliminate support / build fragile features separately in stronger orientation | Stratasys Direct "Sectioning parts" | "Cut overhanging features from the top of the part (in its build orientation) and build separately." | https://www.stratasys.com/siteassets/sdm/resources/design-guidelines/fdm/fdm_design_guidelines_2017-1.pdf | 2 | 2017 |
| A2-10 | Tongue and groove joinery for split sections | Industrial FDM, parts too big | "Use joinery features, such as tongue and groove, to ensure the sections are aligned and bond tightly." | https://forgelabs.com/design-guides/fdm | 3 | n/s |
| A2-11 | Bridge > 5 mm: split or post-process for smooth surface | Generic | "If a smooth, level surface is required, an advanced solution is to split the design into separate parts" | https://www.hubs.com/knowledge-base/how-design-parts-fdm-3d-printing/ | 2 | n/s |
| A2-12 | Sacrificial rib across long bridges; 45 deg chamfer bridge ends | Service bureau | "Split very long bridges with a thin sacrificial rib running across them. The rib clips off in seconds after the print." | https://www.rigidprints.co.uk/design-guide/overhangs-and-supports | 3 | n/s |
| A2-13 | Model-in break-away supports as an option | Prusa | "You can model in break-away supports, or split your part into multiple pieces" | https://help.prusa3d.com/article/modeling-with-3d-printing-in-mind_164135 | 2 | n/s |
| A2-14 | Supports add ~10-15% print time and leave witness marks | Service bureau, tree supports | "Supports add maybe 10-15% to print time and leave faint witness marks where they break off." | https://www.rigidprints.co.uk/design-guide/overhangs-and-supports | 3 | n/s |
| A2-15 | Top contact Z distance = gap object/interface; 0 disables bridge flow on first object layer; 0 needed for soluble/synchronized | PrusaSlicer | "Synchronize with object layers can only be enabled with soluble supports (contact Z distance 0)." | https://help.prusa3d.com/article/support-material_1698 | 2 | n/s |
| A2-16 | First solid layer above supports uses bridge settings; thick bridges setting affects supported overhang look | PrusaSlicer | "Since the first solid layer above supports uses the bridging settings, this change also has a big impact on how supported overhangs look ." | https://help.prusa3d.com/article/layers-and-perimeters_1748 | 2 | n/s |
| A2-17 | Interface layers denser; wide pattern spacing makes interface bridges sag | PrusaSlicer | "if you increase this value too much, these bridges will start to sag and have an imperfect connection with the model." | https://help.prusa3d.com/article/support-material_1698 | 2 | n/s |
| A2-18 | Larger XY separation = less contact, easier removal | PrusaSlicer | "Bigger XY separation decreases the contact area of supports but makes them easier to remove and less prone to fusing to the model." | same | 2 | n/s |
| A2-19 | Organic supports: easily removable, do not scar | PrusaSlicer (vendor claim) | "The Organic supports are easily removable, do not scar the surface, and are fast and cheap to print." | same | 2 | n/s |
| A2-20 | Supports can break fine features during removal | One Prusa, MIT class test block | "cleaning the support material actually removed the bridge supports as well as the thin extrusions." | https://fab.cba.mit.edu/classes/863.20/CBA/people/group/reports/3d.html | 3 | 2020 |
| A2-21 | Gaps > 5 mm to remove support | Industrial FDM | "maintaining a width greater than 0.2” (5mm) to ensure that all support material can be removed." | https://cdn2.hubspot.net/hubfs/340051/Design_Guides/Xometry_DesignGuide_FDM.pdf | 2 | n/s |
| A2-22 | Arc overhangs: horizontal overhangs with no support; best at 1-2 mm/s, slow, needs tuning; experimental | SuperPleccer / post-processing script | "I got the best results with thick bridges off, no wiping and 1 to 2 mm/s ." / "I don't think this replaces regular supports" | https://www.cnckitchen.com/blog/arc-overhangs-in-prusaslicer | 3 | n/s |
| A2-23 | Draft 3-5 deg on extruded text | Industrial FDM | "Forge Labs recommends using a 3-5 degree draft angle when extruding text" | https://forgelabs.com/design-guides/fdm | 3 | n/s |
| A2-24 | Vertical-wall text supports usually removable from job | Stratasys Direct | "In most cases the supports generated to support text on a vertical wall can be eliminated" | https://www.stratasys.com/siteassets/sdm/resources/design-guidelines/fdm/fdm_design_guidelines_2017-1.pdf | 2 | 2017 |

### Disagreements
- **Fillet vs chamfer.** Prusa (A2-01) and Rigid Prints (A2-02) say fillets on downward edges create an unsupported overhang and recommend chamfers; Xometry (A2-03) says fillets help surfaces "gradually grow" and avoid support. Reconciliation: Xometry discusses fillets as reinforcement at junctions (internal/upward-growing corners), Prusa/Rigid Prints discuss bed-facing (downward) edges where the fillet tangent becomes horizontal at the bottom. Rule: upward-facing/internal junction fillet OK; downward-facing edge -> 45 deg chamfer. Hubs (A1-19) allows "45 deg chamfer or radius" on bed-contact edges, which is a separate case (elephant foot), not an overhang.
- **Support cost.** Rigid Prints says 10-15% time, "not a disaster" (A2-14); 3dmag/Hubs/Prusa stress surface damage. Not contradictory, different metrics.

### Single-source claims
- Teardrop/hexagon horizontal holes (Rigid Prints; repeated only by tier-4 3dmag). No fetched source gives the teardrop point angle or a size threshold.
- Sacrificial rib for long bridges; 45 deg chamfered bridge ends (Rigid Prints only).
- 10-15% time cost of supports (Rigid Prints only).
- Tongue-and-groove joinery (Forge Labs only); pegs (Prusa only). No fetched source gives peg/pin clearance for alignment specifically (see Group tolerances dimension).
- Arc overhangs at 1-2 mm/s (CNC Kitchen only).
- Supports removing fine features (MIT only).

### Gaps
- Teardrop geometry: tip angle (commonly 45 deg from vertical) and hole-size threshold where it is needed - UNSOURCED. Queries: "teardrop hole 45 degree FDM horizontal hole design", fetch edufacturing / goodprints3d pages.
- Diamond holes: no fetched source. Query: "diamond shaped horizontal hole FDM support free".
- Sacrificial bridge / sacrificial layer for counterbores (hole over a bridge, "one-layer membrane"): no fetched source. Query: "sacrificial layer counterbore hole bridge FDM drill out".
- Alignment pin/dowel clearance for split parts: none here. Query: "alignment pin hole clearance split 3D print mm".
- Default support Z distance values (PrusaSlicer, Bambu, Orca) and their surface cost: none fetched. Query: "support top Z distance default 0.2 mm PrusaSlicer Bambu Studio".
- Chamfer angle for self-supporting holes/roofs (only "45 deg" given).

### Follow-up URLs (pool, not citable)
- https://edufacturing.com/design-for-am/teardrop-profile/
- https://www.goodprints3d.com/blogs/3d/horizontal-holes-teardrop-support-free
- https://makerworld.com/en/models/2085522-teardrop-hole-tests
- https://www.3dmag.com/3d-wikipedia/support-interface-3d-printing-explained/
- https://blog.uavmodel.com/3d-printer-support-settings-interface-layers-z-distance-and-clean-removal-2026/
- https://www.sovol3d.com/blogs/news/how-to-split-large-3d-models
- https://industrialmonitordirect.com/blogs/knowledgebase/designing-interlocking-joints-for-multi-part-3d-prints-dowel-and-slot-connections

---

## Dimension 10: CAD process checks before printing

| ID | Value | Condition | Verbatim quote | URL | Tier | Year |
|---|---|---|---|---|---|---|
| A10-01 | Wall widths 0.4 mm nozzle: 1 perim 0.45, 2 = 0.9, 3 = 1.35, 4 = 1.8 mm (approx.) | PrusaSlicer 0.45 mm extrusion width | "Walls thinner than one nozzle perimeter are not printable." | https://help.prusa3d.com/article/modeling-with-3d-printing-in-mind_164135 | 2 | n/s |
| A10-02 | 2 perimeters at 0.2 mm layer = 0.86 mm (not 0.90); slicer reports optimal thin wall | PrusaSlicer "Recommended thin wall thickness" | "if you look at the recommendation for a 0.2 mm layer height, you will find that this is not true and the suggested value is 0.86 mm." | https://help.prusa3d.com/article/layers-and-perimeters_1748 | 2 | n/s |
| A10-03 | Walls thinner than one extrusion width ignored even with thin-wall detection | PrusaSlicer | "walls thinner than a single perimeter extrusion width will likely still be ignored." | same | 2 | n/s |
| A10-04 | Prusa profiles min 2 perimeters | PrusaSlicer | "Original Prusa profiles always use a minimum of two perimeters." | same | 2 | n/s |
| A10-05 | Features < 2x filament (road) width fail; supporting walls 1.2-1.5 mm; min feature 0.035 in (0.89 mm), 0.045 in (1.14 mm) safest; rib 1.5 mm | Industrial FDM (Xometry) | "walls need to be at least 0.047” - 0.06” (1.2 - 1.5 mm) thick for best results" | https://cdn2.hubspot.net/hubfs/340051/Design_Guides/Xometry_DesignGuide_FDM.pdf | 2 | n/s |
| A10-06 | Min wall 1 mm supported and unsupported; min pin 3 mm; min hole 0.5 mm; min gap 0.5 mm | Industrial FDM (Forge Labs) | "Minimum Unsupported Wall Thickness 1 mm (0.039 in)" | https://forgelabs.com/design-guides/fdm | 3 | n/s |
| A10-07 | Min wall by slice: 0.18 mm slice -> 0.71 mm; 0.25 -> 1.02; 0.33 -> 1.32 (general rec.); single contour 0.36/0.50/0.66 | Stratasys industrial (not desktop 0.4 mm nozzle) | "Minimum wall thickness for FDM parts varies depending upon the slice thickness" | https://www.stratasys.com/siteassets/sdm/resources/design-guidelines/fdm/fdm_design_guidelines_2017-1.pdf | 2 | 2017 |
| A10-08 | Holes > 1 mm diameter to stay circular | Xometry | "holes for FDM be designed with a diameter greater than 0.04” (1mm) to retain a circular shape." | https://cdn2.hubspot.net/hubfs/340051/Design_Guides/Xometry_DesignGuide_FDM.pdf | 2 | n/s |
| A10-09 | Pins < 5 mm: perimeter-only, weak; add base fillet or use metal pin | Generic FDM | "Smaller diameter pins (less than 5mm diameter) can be made up of only perimeter prints with no infill." | https://www.hubs.com/knowledge-base/how-design-parts-fdm-3d-printing/ | 2 | n/s |
| A10-10 | Model must be manifold or it cannot be sliced | Prusa | "If a model has holes on the surface or internal geometry, the part will not be able to be sliced." | https://help.prusa3d.com/article/modeling-with-3d-printing-in-mind_164135 | 2 | n/s |
| A10-11 | Shader may hide facets; check actual side count | Prusa | "the print can turn out to be a polygon, not a circle. Make sure you have the correct number of sides/faces on your model." | same | 2 | n/s |
| A10-12 | OpenSCAD circles are inscribed polygons; inradius r*cos(pi/n); example 10 mm hole at $fn=12 loses 0.341 mm diameter; $fn=36 -> 0.019 mm radial | OpenSCAD cylinder() | "every circular perimeter is exported as an inscribed polygon." / "By increasing $fn to 36, the CAD-induced radial error drops from 0.170 mm to 0.019 mm" | https://theindustrialmaker.com/software-digital-tools/cad-software/openscad-dimensional-calibration-mesh-tolerances | 4 (affiliate SEO; math is checkable: 5*cos(15 deg)=4.8296, 5*cos(5 deg)=4.981, error 0.019 - verified by hand) | n/s |
| A10-13 | Defaults $fa = 12 deg, $fs = 2 mm; fragments = ceil(max(min(360/$fa, r/$fs), 5)); r < 3 mm gets 5-6 facets | OpenSCAD with $fn = 0 | "Leaving $fs = 2 (the default) on miniature precision parts is catastrophic: any hole with a radius smaller than 3 mm will be approximated by only 5 or 6 facets" | same | 4 (formula as stated; note page writes r/$fs, official docs not fetched) | n/s |
| A10-14 | Suggested baselines $fa = 2, $fs = 0.25; avoid global $fn = 200 on big models | same | "$fa = 2.0;   // Minimum facet angle" / "never set $fn = 200 globally." | same | 4 | n/s |
| A10-15 | Compensated bore: r_adj = r / cos(pi/n) (e.g. 5.10 mm -> 5.1109 mm at fn = 48) | same | "we calculate an expanded circumradius r adjusted such that its flat edge inradius matches the true nominal target radius" | same | 4 | n/s |
| A10-16 | Coincident faces in difference(): use eps overlap (0.01-0.02 mm); flush cut creates zero-thickness non-manifold sheet | OpenSCAD CSG | "Never align the cutting face of a difference() subtraction flush with the face of the base volume." | same | 4 | n/s |
| A10-17 | Avoid common faces in exactly the same plane; eps = 0.01 (preview z-fighting) | OpenSCAD | "Try to avoid parts having common faces in exactly the same plane; define and use a small epsilon value to avoid this" | https://hunsley.io/posts/2025/openscad-tips-3d-printing/ | 3 | 2025 (edited 2026-02-11) |
| A10-18 | $preview to use low $fn in preview, high in render (e.g. 16 vs 64) | OpenSCAD | "there’s an easily-missed built-in var $preview which is set to false when doing a render." | same | 3 | 2025 |
| A10-19 | Section view: use reasonably sized cutaway, not a massive cube | OpenSCAD preview | "Don’t do this! It can knacker your preview rendering if the camera viewpoint ends up inside the massive object" | same | 3 | 2025 |
| A10-20 | ! makes an object the root (drops parent transforms); # highlights in preview only | OpenSCAD debug | "it makes that part into the root of the model ." | same | 3 | 2025 |
| A10-21 | offset(r) of 2D shape vanishes if r >= half smallest dimension | OpenSCAD offset() | "if you set the offset to half the smallest dimension of the shape (or less), the shape will disappear" | same | 3 | 2025 |
| A10-22 | F6 full render; check console for "PolySet has non-manifold edges"; export 3MF; inspect in slicer | OpenSCAD workflow | "If compilation reports \"PolySet has non-manifold edges\" , inspect all coplanar boolean joins immediately." | https://theindustrialmaker.com/software-digital-tools/cad-software/openscad-dimensional-calibration-mesh-tolerances | 4 | n/s |
| A10-23 | polyhedron(): consistent vertex winding, planar faces, triangulate | OpenSCAD polyhedron | "Reversing the index sequence inverts the face normal vector" | same | 4 | n/s |
| A10-24 | Hole fix: new CAD dia = old + target - measured; radial offset = half; one correction route only | Vertical FDM bore, measured coupon | "new CAD diameter = old CAD diameter + target printed diameter − measured printed diameter" | https://machinistcalcs.com/guides/hole-compensation/ | 3 | n/s |
| A10-25 | Facets visible in export/preview: raise mesh resolution before tuning printer | same | "Increase mesh resolution before tuning the printer to a polygonal approximation." | same | 3 | n/s |
| A10-26 | Don't double-correct (CAD + slicer XY hole compensation) | same | "Applying a +0.22 mm CAD diameter correction and another equivalent slicer correction would double the intended adjustment." | same | 3 | n/s |
| A10-27 | STL has no units; check imported dimensions in slicer | same | "STL files do not encode units, so check the imported 40 mm ring diameter and 10 mm height in your slicer." | same | 3 | n/s |
| A10-28 | Slicer preview cannot reveal shrinkage, elephant foot, oval holes, fit | same | "A preview cannot reveal cooling shrinkage, over- or under-extrusion, oval holes, elephant foot, layer adhesion or whether a purchased shaft actually fits." | same | 3 | n/s |
| A10-29 | Check slicer actually classified region as bridge (Cura detection off by default) | Cura 5.12.1 (reported) | "confirm that the slicer actually classified the region as a bridge." | https://www.3dmag.com/3d-wikipedia/3d-printing-bridging-settings-materials-and-limits/ | 4 | n/s |
| A10-30 | "Supports on build plate only": check preview that everything is supported or within printable angle | PrusaSlicer | "Make sure to check the preview and verify that all parts are either supported or at an overhang angle manageable by the printer." | https://help.prusa3d.com/article/support-material_1698 | 2 | n/s |
| A10-31 | Build volume 256 x 256 x 256 mm | Bambu Lab A1 and X1 Carbon | "Build Volume: 256mm*256mm*256mm" | https://bambulab.com/en/a1/tech-specs ; https://public-cdn.bambulab.com/store/bambulab-X1-carbon-tech-specs.pdf | 2 | 2024 (PDF v=20241019) |
| A10-32 | Mating parts fully assembled: Z clearance >= slice thickness, XY >= extrusion width | Stratasys industrial | "a minimum Z clearance of the slice thickness. The X/Y clearance is at least the default extrusion width" | https://www.stratasys.com/siteassets/sdm/resources/design-guidelines/fdm/fdm_design_guidelines_2017-1.pdf | 2 | 2017 |
| A10-33 | Accuracy >= 0.2 mm; movable parts start at >= 0.3 mm | Original Prusa | "An initial good measurement for movable parts is at least 0.3 mm." | https://help.prusa3d.com/article/modeling-with-3d-printing-in-mind_164135 | 2 | n/s |
| A10-34 | Save versions before boolean merges/subtractions; plan test prints | Prusa | "save versions along the way, before you, for example, merge multiple objects together and/or create holes/cavities" | same | 2 | n/s |
| A10-35 | Coarse facets (e.g. $fn = 16 on 20 mm shaft) cause junction slowdowns/ringing at speed; keep segments 0.35-0.60 mm for arc fitting | High-speed (>250 mm/s) | "Tuning your OpenSCAD scripts so that segment lengths remain between 0.35 mm and 0.60 mm" | https://theindustrialmaker.com/software-digital-tools/cad-software/openscad-dimensional-calibration-mesh-tolerances | 4 (no test basis) | n/s |

### Disagreements
- **Minimum wall.** Prusa: 1 perimeter (0.45 mm) printable, 2 perimeters 0.86-0.9 mm (A10-01/02); Forge Labs 1 mm (A10-06); Xometry 1.2-1.5 mm for supporting walls, 0.89-1.14 mm min feature (A10-05); Stratasys 0.71-1.32 mm by slice (A10-07). Explanation: Prusa = desktop 0.4 mm nozzle printability limit; service bureaus = robustness on industrial tips. Rule: never < 1 extrusion width; structural >= 2 perimeters (~0.9 mm, use slicer's recommended value e.g. 0.86); load-bearing >= 1.2 mm.
- **Min hole.** Xometry > 1 mm to stay round; Forge Labs 0.5 mm minimum. Different criteria (round vs exists).
- **Min pin.** Forge Labs 3 mm; Hubs < 5 mm is weak (perimeter-only). Hubs's criterion is strength, Forge's is printability.
- **Clearance (overlaps Group on tolerances).** Prusa >= 0.3 mm movable; Forge Labs 0.5 mm min, 0.6 mm hinge; MIT > 0.2 mm worked, 0.3 mm looser; Stratasys >= extrusion width XY. Desktop vs industrial explains most of it.

### Single-source claims
- All OpenSCAD $fa/$fs default values, fragment formula, "5 or 6 facets below r = 3 mm", $fa = 2 / $fs = 0.25 baseline, 0.35-0.60 mm segment length, "more than 60% of discrepancy" claim, 3MF eliminating duplicate vertices: theindustrialmaker only (tier 4). The OpenSCAD manual (the authority) failed to fetch (429). The formula on that page uses `r/$fs`; the official manual is understood to use circumference (2*pi*r/$fs) - **UNSOURCED, must verify** before citing; the "5 or 6 facets below r = 3 mm" claim depends on which is right.
- Inscribed-polygon chord math is checkable arithmetic (I verified 5*cos(15 deg) = 4.8296 and cos(5 deg) case by hand), so the numeric example can be cited as math, but the claim that OpenSCAD places vertices *on* the radius (inscribed) needs the official manual.
- eps 0.01 (hunsley) vs 0.02 (theindustrialmaker): both small-overlap advice; value not critical.
- 0.86 mm two-perimeter value (Prusa only, slicer-specific).
- STL has no units (machinistcalcs only in this pool).

### Gaps
- Official OpenSCAD docs on $fn/$fa/$fs, CSG coincident faces, "may not be a valid 2-manifold" warning, Manifold backend: fetch failed. Queries: retry Wikibooks FAQ + CSG Modelling + "Other Language Features $fa $fs $fn"; github.com/openscad/openscad/issues/4769.
- Floating geometry / disconnected bodies detection (e.g. slicer "split to objects", OpenSCAD volume count): none fetched. Query: "OpenSCAD detect disconnected volumes floating part slicer warning".
- Overhang-angle analysis tools in CAD (Fusion overhang analysis, OpenSCAD has none; PrusaSlicer/Bambu overhang highlight): only slicer preview guidance (A10-30). Query: "slicer overhang highlight preview PrusaSlicer support areas red" / "Fusion 360 overhang analysis additive".
- Interference check between mating parts in OpenSCAD (intersection() of two parts should be empty): UNSOURCED. Query: "OpenSCAD intersection check interference mating parts".
- Bounding box vs bed: only Bambu A1/X1C = 256^3 fetched; Prusa MK4S / CORE One volumes and the "usable vs nominal" volume (purge/AMS) missing (Bambu wiki print-volume page failed). Query: "Prusa CORE One build volume mm", retry wiki.bambulab.com print-volume-limitations.
- Common AI/LLM CAD mistakes: no fetched source. Query: "LLM generated OpenSCAD common errors", "text-to-CAD failure modes manifold".
- Slicer validation checklist from vendor (Prusa "Corrupted 3D models" article) not fetched.

### Follow-up URLs (pool, not citable)
- https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/FAQ (retry)
- https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/CSG_Modelling (retry)
- https://github.com/openscad/openscad/issues/4769
- https://github.com/openscad/openscad/issues/6165
- https://forum.openscad.org/Discuss-manifoldness-co-incident-faces-edges-etc-td27862i20.html
- https://www.reddit.com/r/openscad/comments/e4mlmz/ensuring_models_are_manifold/

---

## UNSOURCED (not citable; search before use)
- Teardrop tip at 45 deg from vertical; diamond holes as alternative.
- Sacrificial one-layer membrane over counterbores/holes printed above bridges.
- OpenSCAD fragment formula uses circumference (2*pi*r/$fs), not r/$fs.
- OpenSCAD `intersection()` of mating parts as an interference check; `render()` + volume count for floating geometry.
- Common brim widths (e.g. 5-10 mm) for tall/narrow parts; height:base ratio rules of thumb.
- Overhang limit falls as layer height rises.

## Confidence
- Dimension 1 (orientation): 0.55 - overhang/bridge numbers well covered but conflicting and convention-ambiguous; tall-part/brim/contact-area rules essentially unsourced.
- Dimension 2 (avoiding supports): 0.6 - chamfer vs fillet and splitting well sourced (tier 2); teardrop, sacrificial rib and interface-gap numbers rest on a single tier-3 source or no numbers.
- Dimension 10 (CAD checks): 0.5 - wall/feature minimums solid (tier 2); OpenSCAD specifics rest on one tier-4 page plus one tier-3 blog because the official manual failed to fetch.
