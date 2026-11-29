# Citations

All sources were fetched in-session on 2026-11-29 (status OK) and are listed with the dimension(s) they feed. Tier: 1 peer-reviewed/institutional, 2 manufacturer / established reference / independent tester, 3 industry blog / practitioner / service bureau, 4 forum / SEO blog / vendor blog without test basis. "Yr" = year shown on the page (n/s = not shown). Extraction detail (verbatim quotes per data point) is in [references/](references/).

| # | Source | URL | Tier | Yr | Used for |
|---|---|---|---|---|---|
| 1 | Prusa Knowledge Base: Modeling with 3D printing in mind | https://help.prusa3d.com/article/modeling-with-3d-printing-in-mind_164135 | 2 | n/s | overhang, chamfer, clearance, walls, manifold |
| 2 | Prusa KB: Poor bridging | https://help.prusa3d.com/article/poor-bridging_1802 | 2 | n/s | bridging |
| 3 | Prusa KB: Support material | https://help.prusa3d.com/article/support-material_1698 | 2 | n/s | supports, overhang threshold convention |
| 4 | Prusa KB: Layers and perimeters | https://help.prusa3d.com/article/layers-and-perimeters_1748 | 2 | n/s | perimeters, layer height, thin walls |
| 5 | MIT How To Make class report: 3D Printing Design Rules (Prusa test block) | https://fab.cba.mit.edu/classes/863.20/CBA/people/group/reports/3d.html | 3 | 2020 | overhang/bridge/clearance test (single print) |
| 6 | CNC Kitchen: Arc overhangs in PrusaSlicer | https://www.cnckitchen.com/blog/arc-overhangs-in-prusaslicer | 3 | n/s | arc overhangs |
| 7 | Stratasys Direct FDM Design Guidelines | https://www.stratasys.com/siteassets/sdm/resources/design-guidelines/fdm/fdm_design_guidelines_2017-1.pdf | 2 | 2017 | industrial FDM rules |
| 8 | Stratasys FDM Design Guide (2025) | https://www.stratasys.com/siteassets/sdm/content---website-storage/design-guides/dg_sdm_fdm_0725a.pdf?v=490918 | 2 | 2025 | industrial FDM rules, threads, inserts |
| 9 | Xometry Design Guide: FDM (v2.1) | https://cdn2.hubspot.net/hubfs/340051/Design_Guides/Xometry_DesignGuide_FDM.pdf | 2 | n/s | walls, holes, tabs, ribs |
| 10 | Hubs (Protolabs Network): How to design parts for FDM | https://www.hubs.com/knowledge-base/how-design-parts-fdm-3d-printing/ | 2 | n/s | overhang, bridge, holes, pins, elephant foot |
| 11 | Hubs: How to design living hinges | https://www.hubs.com/knowledge-base/how-design-living-hinges-3d-printing/ | 2 | n/s | living hinges |
| 12 | Rigid Prints design guide: overhangs and supports | https://www.rigidprints.co.uk/design-guide/overhangs-and-supports | 3 | n/s | per-material overhang/bridge table (no test basis) |
| 13 | Rigid Prints design guide: wall thickness | https://www.rigidprints.co.uk/design-guide/wall-thickness | 3 | 2026 | wall table, Bambu line width |
| 14 | Forge Labs FDM design guide | https://forgelabs.com/design-guides/fdm | 3 | 2026 | industrial minimums |
| 15 | 3DMag: bridging settings, materials and limits | https://www.3dmag.com/3d-wikipedia/3d-printing-bridging-settings-materials-and-limits/ | 4 | n/s | bridge limits (aggregator) |
| 16 | Luis Llamas: orientation and anisotropy | https://www.luisllamas.es/en/3d-printing-orientation-anisotropy-strength/ | 4 | n/s | Z/XY, bolt wedge (no test basis) |
| 17 | 6C Proto: build orientation and anisotropy | https://www.6cproto.com/resources/blog/fdm-build-orientation-and-anisotropy/ | 3 | 2025 | load path, ribs in-plane |
| 18 | Review, Polymers 2021, 13(10):1587 (PMC8157110) | https://pmc.ncbi.nlm.nih.gov/articles/PMC8157110/ | 1 | 2021 | Z vs XY data, infill efficiency |
| 19 | Mazlan et al., Materials 2023, 16(2):695 (PMC9867140) | https://pmc.ncbi.nlm.nih.gov/articles/PMC9867140/ | 1 | 2023 | walls vs infill vs layer height (modulus) |
| 20 | Amza et al., Polymers 2021, 13(23):4132 (PMC8659210) | https://pmc.ncbi.nlm.nih.gov/articles/PMC8659210/ | 1 | 2021 | bolted-joint torque loss, UV-B, creep |
| 21 | Fictiv: ribs and gussets | https://www.fictiv.com/articles/best-practices-for-adding-ribs-and-gussets-to-3d-printed-parts-for-structural-integrity | 3 | 2022 | rib/gusset FEA (isotropic ABS) |
| 22 | UltiMaker: infill density | https://ultimaker.com/learn/3d-printing-infill-density-optimizing-strength-and-speed/ | 2 | 2025 | infill vs walls (no test data) |
| 23 | Sovol: 3D printed snap-fit joints | https://www.sovol3d.com/blogs/news/3d-printed-snap-fit-joints-how-to-design-clips-that-work | 4 | 2026 | snap-fit starting values |
| 24 | Snapmaker: 3D printed hinges | https://www.snapmaker.com/blog/3d-printed-hinges/ | 4 | 2026 | print-in-place hinges |
| 25 | filamentspecs: creep resistance | https://filamentspecs.com/creep-resistance-3d-printed-parts/ | 3 | 2026 | creep, σ=6FL/bh², Tg/HDT meaning |
| 26 | sfmth: creep and stress relaxation in FDM parts | https://sfmth.github.io/3d_printing_info/articles/creep-stress-relaxation-fdm-parts.html | 3 | 2026 | PLA relaxation, creep below Tg (AI-assisted synthesis, no own tests) |
| 27 | CNC Kitchen: Are heat-set insert datasheets wrong? | https://www.cnckitchen.com/blog/are-our-heat-set-insert-datasheets-wrong | 2 | 2026 | hole undersize, M3 insert 4.2 mm, pull-out |
| 28 | CNC Kitchen: Threaded inserts, cheap vs expensive | https://www.cnckitchen.com/blog/threaded-inserts-for-3d-prints-cheap-vs-expensive | 2 | 2019 | pull-out, torque, direct screwing |
| 29 | CNC Kitchen: Tips and tricks for heat-set inserts | https://www.cnckitchen.com/blog/tips-and-tricks-for-heat-set-inserts | 2 | 2021 | install temperature, depth |
| 30 | Sculpteo: pull-out resistance of threaded inserts (MJF PA12, not FDM) | https://www.sculpteo.com/en/3d-learning-hub/design-guidelines/pull-out-resistance-of-threaded-inserts-testing-and-results/ | 2 | n/s | insert safety factors only |
| 31 | Formlabs: adding screw threads (SLA/SLS focus) | https://formlabs.com/blog/adding-screw-threads-3d-printed-parts/ | 2 | n/s | printed thread size, nut pocket access |
| 32 | MachinistCalcs: hole compensation (model, no physical test data) | https://machinistcalcs.com/guides/hole-compensation/ | 3 | n/s | compensation method, do not double-correct |
| 33 | The Industrial Maker: OpenSCAD calibration (affiliate SEO; math re-computed) | https://theindustrialmaker.com/software-digital-tools/cad-software/openscad-dimensional-calibration-mesh-tolerances | 4 | n/s | polygon inscribed math |
| 34 | Prusa forum: hole dimension compensation | https://forum.prusa3d.com/forum/prusaslicer/hole-dimension-compensation/ | 4 | 2022-24 | measured undersize anecdotes |
| 35 | Prusa forum: using screws and nuts with PLA and PETG | https://forum.prusa3d.com/forum/english-forum-general-discussion-announcements-and-releases/using-screws-and-nuts-with-pla-and-petg/ | 4 | 2023 | nut slot, sacrificial membrane |
| 36 | Prusa forum: guide to printing threads | https://forum.prusa3d.com/forum/original-prusa-i3-mk2-s-others-archive/guide-to-printing-threads/ | 4 | 2017 | printed thread diameters |
| 37 | Markforged: embedding nuts | https://markforged.com/resources/blog/embedding-nuts-3d-printing/ | 2 | n/s | embedded nut cavities (industrial printer) |
| 38 | Prusa KB: Elephant foot compensation | https://help.prusa3d.com/article/elephant-foot-compensation_114487 | 2 | n/s | elephant foot |
| 39 | Prusa KB: Skirt and brim | https://help.prusa3d.com/article/skirt-and-brim_133969 | 2 | n/s | brim |
| 40 | Prusa KB: Warping | https://help.prusa3d.com/article/warping_2011 | 2 | n/s | warping fixes |
| 41 | CNC Kitchen: Comparing PLA, PETG and ASA (Prusament) | https://www.cnckitchen.com/blog/comparing-pla-petg-amp-asa-feat-prusament | 3 | n/s | overhang test, oven sag test |
| 42 | Prusament PLA technical datasheet | https://prusament.com/wp-content/uploads/2022/10/PLA_Prusament_TDS_2021_10_EN.pdf | 2 | 2022 | HDT, brim, elongation |
| 43 | Prusament PETG technical datasheet | https://prusament.com/wp-content/uploads/2022/10/PETG_Prusament_TDS_2021_10_EN.pdf | 2 | 2022 | HDT, elongation |
| 44 | Prusament ASA technical datasheet | https://prusament.com/wp-content/uploads/2022/10/ASA_Prusament_TDS_2022_16_EN.pdf | 2 | 2022 | HDT, brim, cooling |
| 45 | Bambu PLA Basic technical datasheet | https://wiki.bambulab.com/en/filament-acc/abs-asa-pc/bambu_pla_basic_technical_data_sheet.pdf | 2 | n/s | HDT (annealed), overhang 55°, bridge 30 mm |
| 46 | Polymaker PolyLite PETG datasheet V6.0 | https://polymaker.com/wp-content/uploads/TDS_Polymaker_PolyLite-PETG_V6.0_2026-06-09_EN.pdf | 2 | 2026 | HDT, Vicat |
| 47 | Polymaker ASA (PolyLite ASA) wiki datasheet | https://wiki.polymaker.com/polymaker-products/more-about-our-products/documents/technical-data-sheets/abs-asa/polymaker-tm-asa | 2 | n/s | HDT, Tg, Vicat |
| 48 | OpenSCAD MCAD teardrop.scad | https://github.com/openscad/MCAD/blob/master/teardrop.scad | 2 | 2010 | 45° teardrop |
| 49 | tommy.sh: sacrificial bridge | https://blog.tommy.sh/posts/quick-tip-avoid-3d-printed-supports-with-sacrificial-bridge/ | 3 | n/s | sacrificial bridge |
| 50 | Hackaday: 3D printing bores without support | https://hackaday.com/2023/05/28/3d-printing-bores-without-support/ | 3 | 2023 | sequential overhangs |
| 51 | OpenSCAD User Manual (Wikibooks): Using the 2D subsystem | https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/Using_the_2D_Subsystem | 2 | n/s | $fa/$fs/$fn defaults, inscribed polygon |
| 52 | saej.in: OpenSCAD facet size | https://saej.in/posts/openscad-facet-size/ | 3 | 2022 | facet bound, render time |
| 53 | OpenSCAD cheat sheet | https://openscad.org/cheatsheet/ | 2 | n/s | $preview |
| 54 | hunsley.io: OpenSCAD things to remember | https://hunsley.io/posts/2025/openscad-tips-3d-printing/ | 3 | 2025 | epsilon overlap, $preview |
| 55 | Bambu Lab A1 tech specs | https://bambulab.com/en/a1/tech-specs | 2 | n/s | build volume |
| 56 | Bambu Lab X1 Carbon tech specs PDF | https://public-cdn.bambulab.com/store/bambulab-X1-carbon-tech-specs.pdf?v=20241019045941 | 2 | 2024 | build volume |
| 57 | Bambu Lab compare page | https://bambulab.com/en/compare | 2 | 2026 | current models only (H2D, X2D, P2S) |
| 58 | Freeze-thaw study, PMC10146359 | https://pmc.ncbi.nlm.nih.gov/articles/PMC10146359/ | 1 | 2023 | cold cycling |
| 59 | Springer article on cryogenic treatment of FDM PLA/ASA (abstract only; journal not stated in extracted text) | https://link.springer.com/article/10.1007/s12046-025-02922-8 | 1 | 2025 | cryogenic treatment |
| 60 | printcal: wall thickness and perimeters | https://printcal.co/en/blog/3d-printing-wall-thickness-perimeters/ | 3 | 2026 | perimeter-width table |
| 61 | Prusa forum: how to designate wall thickness | https://forum.prusa3d.com/forum/prusaslicer/how-to-designate-wall-thickness/ | 4 | 2020-23 | perimeter width 0.45 |
| 62 | insertguide: preload drop | https://insertguide.com/why-does-screw-preload-drop-in-3d-printed-insert-joints/ | 4 | 2026 | preload mechanisms (no numbers) |
| 63 | Polymaker wiki: moisture conditioning | https://wiki.polymaker.com/printing-tips/post-processing/moisture-conditioning | 2 | n/s | nylon moisture |
| 64 | All3DP: PLA/PETG Tg (summary only extracted) | https://all3dp.com/2/pla-petg-glass-transition-temperature-3d-printing/ | 3 | 2026 | Tg ranges, HDT vs Tg |
| 65 | 3DSolved: filament Tg (affiliate SEO) | https://3dsolved.com/3d-filament-glass-transition-temperatures/ | 4 | n/s | ASA/PC/nylon Tg (only source) |
| 66 | Prusa forum: corner warp/lifting | https://forum.prusa3d.com/forum/original-prusa-i3-mk3s-mk3-how-do-i-print-this-printing-help/corner-warp-lifting/ | 4 | 2021 | mouse ears |
| 67 | Fictiv snap-fit calculator | https://www.fictiv.com/tools/snap-fit-calculator | 2 | n/s | snap-fit method |
| 68 | engineeringhardware: ISO 4032 hex nuts | https://engineeringhardware.com/guide/standard/iso-4032-hex-nuts/ | 3 | n/s | nut s, m |
| 69 | Wermac: hex nut across flats and heights | https://www.wermac.org/bolts/dimensions_hex-nuts_across-flats-and-heights_din-iso.html | 3 | n/s | nut s, m, tolerances |
| 70 | mechcodex: metric clearance holes (ISO 273) | https://mechcodex.com/reference/metric-clearance-hole-sizes | 3 | n/s | clearance holes |
| 71 | hexvaro: metric clearance hole chart (not independent of 70) | https://www.hexvaro.com/resources/metric-clearance-hole-chart/ | 3 | 2026 | clearance holes |
| 72 | engineeringhardware: ISO 4762 | https://engineeringhardware.com/guide/standard/iso-4762-socket-head-cap-screws/ | 3 | n/s | head dk, k |
| 73 | Engineers Edge: ISO socket head screws | https://engineersedge.com/iso_socket_head_screw.htm | 2 | 2026 | head dk, k |
| 74 | Bambu Lab P1S tech specs PDF | https://store.bblcdn.com/s7/default/9e9c1948dd61491199a52c3f1497b9c7/bambu-lab-P1S-tech-specs.pdf | 2 | n/s | build volume |
| 75 | Practical Precision: split clamp design and analysis | https://practicalprecision.com/split-clamp-design-and-analysis/ | 3 | 2016 | split clamp (metal FEA) |
| 76 | Lyramaker: snap-fit guide | https://lyramaker.com/guides/snap-fits/ | 3 | 2026 | snap-fit strain table (no test basis) |
| 77 | Wikipedia: Second moment of area | https://en.wikipedia.org/wiki/Second_moment_of_area | 3 | 2026 | I = b h³/12 |
| 78 | Engineering Toolbox: cantilever beams | https://www.engineeringtoolbox.com/cantilever-beams-d_1848.html | 2 | 2013 | δ = FL³/3EI |

## Inaccessible or unusable (not cited)
Bambu wiki pages (print volume, line width, wall generator, shrinkage, hole contour compensation, bridge, heat creep), Stratasys Direct PDF mirror, 3dprinting.stackexchange practical-overhang-limits and z-fighting, OpenSCAD Wikibooks FAQ / CSG Modelling / Other Language Features, printer-box nut slot page, two MDPI papers, ScienceDirect creep/annealing papers, Wikipedia Euler-Bernoulli. Their absence is why shrinkage per material, Bambu usable area, and OpenSCAD fragment formula remain gaps (see [rulebook.md](rulebook.md) §11).
