# Group E: gap-fill analysis (fetch2 + fetch3 pages)

Scope: only files marked OK in fetch2.log / fetch3.log. Tiers: 1 peer-reviewed/institutional, 2 manufacturer/established reference, 3 practitioner/industry blog, 4 forum/SEO.

## Status OK but no body text extracted (nothing citable; gaps stay open)
- forum.bambulab.com/t/how-to-design-screw-holes-for-3d-printing/217352 (image/link list only)
- wiki.bambulab.com/en/software/bambu-studio/xy-hole-contour-compensation (links only)
- wiki.bambulab.com/en/filament/abs_asa_pc (links only)
- wiki.bambulab.com/en/software/bambu-studio/parameter/bridge (links only)
- forum.bambulab.com/t/tall-prints-a-community-guide/50321 (user links only)
- help.prusa3d.com/filament-material-guide: the "Heat deflection" column is icons, no numbers in the text. Nozzle/bed temperatures are present but are not heat-resistance data.

Failed in these batches (not citable): printer-box nut slot, Bambu shrinkage wiki, Bambu auto circle compensation, Bambu material table, Bambu heat creep, two MDPI papers, Wikibooks "Other Language Features", printables pipe clamp, StackExchange z-fighting, Prusa "how do I print this" thread.

---

## E1. Fasteners: nut traps, clearance holes, printed-hole undersize

| ID | Value | Condition | Verbatim quote | URL | Tier | Year |
|---|---|---|---|---|---|---|
| E1-01 | 10 mm hole prints 9.7 mm; smaller holes deviate more | Prusa printer, PrusaSlicer, material not stated | "A circular hole with a diameter of 10 mm has an actual dimension of 9.7 mm" | https://forum.prusa3d.com/forum/prusaslicer/hole-dimension-compensation/ | 4 | 2022 |
| E1-02 | Internal holes 0.2-0.3 mm undersize across materials | Prusament, Fiberlogy, Print-Me filaments | "internal holes are still smaller by 0.2 or 0.3 mm, I tested it on different materials" | same | 4 | 2023 |
| E1-03 | 5.72 mm thread needed a 6 mm hole (+0.28 mm) | PLA, Prusa | "The size of the hole that it actually fit thru was 6mm" | same | 4 | 2024 |
| E1-04 | Round holes come out elliptical depending on orientation | general | "Depending on orientation a circular hole always comes out as ellipsis." | same | 4 | 2024 |
| E1-05 | SuperSlicer has a hole_size_compensation parameter (PrusaSlicer did not, per post) | slicer feature | "SuperSilcer has a parametr that enables set hole compensation (hole_size_compensation)" | same | 4 | 2023 |
| E1-06 | Sacrificial membrane between nut slot and screw hole sized 0.21 mm (just above layer height) = 1 bridge layer; screw goes through it | M3 square nuts, Prusa, user's usual layer height | "Those are sized at 0.21, so just above my usual layer height." | https://forum.prusa3d.com/forum/english-forum-general-discussion-announcements-and-releases/using-screws-and-nuts-with-pla-and-petg/ | 4 | 2023 |
| E1-07 | Nut slot must allow for nut manufacturing variance and bridge droop | square nuts | "you want the slot high enough that any slight droop doesn't stop the nut going in" | same | 4 | 2023 |
| E1-08 | Most printers can bridge an M6 nut recess without supports; one user did PETG up to M8 | PETG | "most printers should be able to print bridges which allows using M6 nuts without any supports at least" | same | 4 | 2023 |
| E1-09 | Printed threads survive 3-4 screw changes | metal screw in printed thread | "Printed threads will survive 3-4 screw changes, then they are gone." | same | 4 | 2023 |
| E1-10 | Printed internal threads used down to M3 for light use | general | "I have gone as small as M3 but bigger is easier." | same | 4 | 2023 |
| E1-11 | Embedded-nut cavity gap 0.05-0.08 mm per side, from MEASURED nut size | Markforged Mark Two (not desktop FDM) | "On the Mark Two, leaving a .05-.08 mm gap on all sides gets you a pretty nice close fit" | https://markforged.com/resources/blog/embedding-nuts-3d-printing/ | 2 | n/s |
| E1-12 | M5 hex nut measured 7.85 x 3.85 mm vs spec 8 x 4 mm; cavity rounded to 8 x 4 | Mark Two, M5 hex | "an M5 hexagonal nut with a width of 7.85 mm and a height of 3.85 mm" | same | 2 | n/s |
| E1-13 | Square nuts preferred for embedding (less likely to strip cavity faces) | embedded nuts | "square nuts are actually much more suited for this application" | same | 2 | n/s |
| E1-14 | No fillet/chamfer inside nut cavity | pause-and-embed | "want to fillet or chamfer any of the edges internal to the cavity" | same | 2 | n/s |
| E1-15 | Printed threads: external use MINIMUM major diameter, internal use MAXIMUM major diameter of the tolerance class | PLA, 0.4 mm nozzle, MK2, supports on | "you need to use the MINIMUM MAJOR DIAMETER for the diameter of the shaft" | https://forum.prusa3d.com/forum/original-prusa-i3-mk2-s-others-archive/guide-to-printing-threads/ | 4 | 2017 |
| E1-16 | Salt-remelted parts: threads come out tight (porous surface) though dims change <1 % | PLA/PETG/ABS remelted 180-210 °C | "My deformation analysis part also only showed dimensional changes below 1%" | https://www.cnckitchen.com/blog/testing-the-strength-of-3d-prints-re-melted-in-salt | 3 | n/s |

Note E1-16 is post-process remelt change, NOT print shrinkage.

### Disagreements
- Fit gap: Markforged 0.05-0.08 mm/side (E1-11, Mark Two industrial) vs Prusa forum 0.2-0.3 mm diametral undersize of holes (E1-02, desktop). Different printers and different quantities (cavity clearance vs hole undersize); do not merge. Desktop FDM: calibrate per printer (Prusa forum "If it matters, calibrate").

### Single-source claims
E1-03, E1-05, E1-06 (0.21 mm membrane), E1-08 (M6/M8), E1-09 (3-4 cycles), E1-11/12 (Markforged), E1-15.

### Gaps
- Nut-trap table M3-M8 (across-flats + clearance + depth): still none. ISO 4032 across-flats (M3 5.5, M4 7, M5 8, M6 10, M8 13) is UNSOURCED here; Markforged spec "8 mm x 4 mm" for M5 is the only sourced nominal. Query: "ISO 4032 hex nut dimensions table s m", "nut trap M3 5.5 mm printed clearance test".
- ISO 273 bolt clearance holes: none. Query: "ISO 273 clearance hole fine medium coarse table".
- Bambu hole compensation wiki: empty fetch. Retry with a JS-capable fetcher.

### Follow-up URLs
- https://forum.prusa3d.com/forum/prusaslicer/slicer-settings-for-screw-counterbores/ (cited in E1 thread: nut recess printable without sacrificial layer)
- https://www.printables.com/model/61996-nano-all-in-one-3d-printer-test (bridging test, cited in thread)
- http://www.engineersedge.com/hardware/metric-internal-thread-sizes0.htm and ...external-thread-sizes1.htm (cited in E1-15)

---

## E2. Elephant foot, shrinkage, warping, tall-part adhesion

| ID | Value | Condition | Verbatim quote | URL | Tier | Year |
|---|---|---|---|---|---|---|
| E2-01 | Elephant-foot compensation ~0.2 mm (a SETTING, not a measured foot size) | PrusaSlicer, 0.4 mm nozzle | "Values around 0.2 mm usually work well for the default 0.4 mm nozzle." | https://help.prusa3d.com/article/elephant-foot-compensation_114487 | 2 | n/s |
| E2-02 | Official Prusa profiles have it on by default | PrusaSlicer | "Official Prusa profiles have this setting turned on by default." | same | 2 | n/s |
| E2-03 | First layer is squished and wider | general | "it's usually a bit wider than it should be" | same | 2 | n/s |
| E2-04 | Practical upper bound ~half of first-layer extrusion width | 0.4 mm nozzle; comment on article | "you shouldn't need to set it higher than about half of your first layer extrusion width" | same (comments) | 4 | n/s |
| E2-05 | A pre-chamfered STL makes the compensation appear to do nothing (double compensation risk) | PETG thin wall | "the .stl file itself already had a chamfer" | same (comments) | 4 | n/s |
| E2-06 | ASA: 4-5 layers squished, beyond first-layer compensation | ASA, comment | "about 4 or 5 layers are squished" | same (comments) | 4 | n/s |
| E2-07 | Brim recommended for tall objects with a small base | PrusaSlicer | "Tall objects with a small base" | https://help.prusa3d.com/article/skirt-and-brim_133969 | 2 | n/s |
| E2-08 | Brim width at least 3 mm | PrusaSlicer | "Generally, it is advised to use at least a 3 mm brim to increase the adhesion." | same | 2 | n/s |
| E2-09 | Brim offset is applied after elephant-foot compensation | PrusaSlicer | "The offset is applied after the Elephant foot compensation." | same | 2 | n/s |
| E2-10 | Skirt as tall as tallest object = draft shield for ABS/ASA | PrusaSlicer | "This can be used to protect ABS, ASA, and other materials from warping" | same | 2 | n/s |
| E2-11 | Heavy, tall (>15 cm), small-footprint prints slip even with 5-10 mm brim | bronze-fill PLA, MK3, user comment | "the total hight of the model is beyond some 15cm" | same (comments) | 4 | n/s |
| E2-12 | Prusament ASA: 3 mm (or taller) brim improves edge/corner adhesion of larger objects | Prusament ASA TDS | "A 3 mm brim (or" [line break] "taller) can improve the adhesion of edges and corners of larger objects" | https://prusament.com/wp-content/uploads/2022/10/ASA_Prusament_TDS_2022_16_EN.pdf | 2 | 2022 |
| E2-13 | Prusament PLA and PETG: brim generally not needed | TDS | "The brim is not necessary in general." | Prusament PLA and PETG TDS (URLs below) | 2 | 2022 |
| E2-14 | Warping mostly in large parts of PC Blend/ASA/ABS; corners lift | Prusa | "mostly when printing with high-temperature materials such as PC Blend, ASA or ABS" | https://help.prusa3d.com/article/warping_2011 | 2 | n/s |
| E2-15 | Design-side fix: add a tiny helper cylinder a few layers tall at the lifting corner | Prusa | "try adding a small geometry (like a tiny cylinder) specifically to the culprit area" | same | 2 | n/s |
| E2-16 | Orient problem areas to bed centre | Prusa | "Try to orient the problematic parts of the objects towards the center of the heatbed." | same | 2 | n/s |
| E2-17 | ASA contracts more on cooling than PLA/PETG (step at Benchy floor) | Prusament on MK3S, no enclosure | "a good indication that it contracts more during cooling than the others" | https://www.cnckitchen.com/blog/comparing-pla-petg-amp-asa-feat-prusament | 3 | n/s |

### Disagreements
- E2-01 vs E2-06: 0.2 mm first-layer compensation assumes only layer 1 squishes; one ASA user saw 4-5 layers. Holds for PLA/PETG with Prusa defaults; hot ASA/large elephant foot may need a CAD chamfer or lower nozzle temperature (comment, tier 4).

### Single-source claims
E2-04, E2-05, E2-06, E2-11, E2-15 (tiny cylinder, Prusa only), E2-17.

### Gaps
- Shrinkage % by material: NO fetched source (Bambu shrinkage wiki failed, empty JS page). Query: "Bambu Lab wiki 3D prints shrinkage percentage", retry with browser fetch.
- Elephant foot SIZE (mm) and recommended CAD chamfer: none. Query: "elephant foot chamfer 0.4 mm 45 degree bottom edge design".
- Tall-part aspect ratio threshold: none (Bambu tall-prints thread empty). Query: "height to base ratio tall print brim rule of thumb".

### Follow-up URLs
- https://forum.bambulab.com/t/3-ways-to-fix-filament-sagging-in-supportless-holes/192129 (linked from screw-holes thread)
- retry https://wiki.bambulab.com/en/knowledge-sharing/3d-prints-shrinkage

---

## E3. Heat resistance: Tg / HDT / Vicat from manufacturer datasheets

All values are "typical". Annealing: ONLY the Bambu PLA Basic sheet states specimen treatment; all others: "not stated in the fetched text".

| ID | Material | Tg | HDT 0.45 MPa | HDT 1.8 MPa | Vicat | Method / annealed? | Verbatim quote | URL | Tier | Year |
|---|---|---|---|---|---|---|---|---|---|---|
| E3-01 | Prusament PLA | n/s | 55 °C | 55 °C | n/s | ISO 75; annealing not stated; listed under "Typical material properties" (not the printed-specimen table) | "Heat Deflection Temperature (0.45 MPa) [°C] 55 ISO 75" | https://prusament.com/wp-content/uploads/2022/10/PLA_Prusament_TDS_2021_10_EN.pdf | 2 | 2022 (Last update 16-02-2022) |
| E3-02 | Prusament PETG | n/s | 68 °C | 68 °C | n/s | ISO 75; annealing not stated | "Heat Deflection Temperature (0.45 MPa) [°C] 68 ISO 75" | https://prusament.com/wp-content/uploads/2022/10/PETG_Prusament_TDS_2021_10_EN.pdf | 2 | 2022 |
| E3-03 | Prusament ASA | n/s | 93 °C | 86 °C | n/s | ISO 75; annealing not stated | "Heat  Deflection Temperature (1.80 MPa) [°C] 86 ISO 75" | https://prusament.com/wp-content/uploads/2022/10/ASA_Prusament_TDS_2022_16_EN.pdf | 2 | 2022 |
| E3-04 | Bambu PLA Basic | 60 °C (DSC 10 °C/min) | 57 °C | 54 °C | 57 °C (ISO 306) | ISO 75; specimens ANNEALED 55 °C 8 h | "All the specimens were annealed and dried at 55 °C for 8 h before testing." | https://wiki.bambulab.com/en/filament-acc/abs-asa-pc/bambu_pla_basic_technical_data_sheet.pdf | 2 | n/s (TDS V3.0) |
| E3-05 | Polymaker PolyLite PETG | 81 °C (inferred pairing, PDF columns scrambled) | 78 °C | 75 °C | 84 °C (ISO 306) | ISO 75; annealing not stated; HDT curve labels 78.4/74.8 °C corroborate | "ISO 75 0.45MPa 78°C" | https://polymaker.com/wp-content/uploads/TDS_Polymaker_PolyLite-PETG_V6.0_2026-06-09_EN.pdf | 2 | 2026 |
| E3-06 | Polymaker / PolyLite ASA (page titled "Polymaker ASA", body and PDF link say PolyLite ASA, TDS V5.4) | 98 °C (DSC) | 103 °C | 100 °C | 105 °C (ISO 306) | ISO 75; annealing not stated | "Vicat softening temperature" ... "105 °C" (table cells on separate lines) | https://wiki.polymaker.com/polymaker-products/more-about-our-products/documents/technical-data-sheets/abs-asa/polymaker-tm-asa | 2 | n/s |
| E3-07 | Bambu PLA Basic: recommended annealing 50-60 °C for 6-12 h; prints may deform | Bambu | - | - | - | - | "some prints may deform and warp after annealing" | E3-04 URL | 2 | n/s |
| E3-08 | Oven sag test (not HDT): PLA gives 60 °C/fails 65; PETG gives 80/fails 85; ASA softens 110, fails 120 | Prusament, loaded jig in convection oven | - | - | - | improvised test | "PLA started to give at first when I reached a temperature of 60°C" | https://www.cnckitchen.com/blog/comparing-pla-petg-amp-asa-feat-prusament | 3 | n/s |

Printed-specimen elongation at yield (useful as a ceiling for snap-fit strain, see E5): Prusament PLA 2.9 ± 0.3 % (horizontal) / 3.2 ± 1.0 % (vertical xz); PETG 5.1 ± 0.1 % both; ASA 3.4 ± 0.2 % / 3.8 ± 0.2 %. Specimens on MK3/MK3S, 0.20 mm layers, 100 % rectilinear, 2 perimeters, ISO 527-1. Quote (PETG): "Elongation at Yield Point [%] 5.1 ± 0.1 5.1 ± 0.1 ISO 527-1".

Interlayer adhesion (Prusa Polymers method): PLA 17 ± 3 MPa, PETG 18 ± 4 MPa, ASA 11 ± 1 MPa.

### Disagreements
- PETG HDT: Prusament 68/68 °C vs Polymaker PolyLite PETG 78/75 °C (both ISO 75). Brand/grade difference; specimen prep not stated for either.
- PLA HDT: Prusament 55/55 vs Bambu PLA Basic 57/54 (annealed specimens) - close.
- ASA HDT: Prusament 93/86 vs Polymaker 103/100.
- CNC Kitchen oven test (E3-08) gives higher "give" temps than the HDT sheets (PETG 80 vs 68; ASA 110 vs 86-93; PLA 60 vs 55). Different test: low improvised load and rising oven temperature vs ISO 75 fixed stress. Design to the datasheet HDT at 1.8 MPa for loaded parts; the oven test shows unloaded/lightly loaded parts survive a few °C more.
- Prusament PLA and PETG list identical HDT at 0.45 and 1.8 MPa (55/55, 68/68); recorded exactly as printed.

### Single-source claims
Only Bambu states annealed specimens (E3-04). Polymaker PETG Tg 81 °C pairing is inferred from a scrambled PDF.

### Gaps
- Bambu PETG/ABS/ASA TDS: not fetched (Bambu material table failed). Query: "Bambu Lab PETG Basic technical data sheet pdf HDT".
- Polymaker PLA (PolyLite PLA) TDS HDT: not fetched.
- Whether Prusament specimens were annealed: not stated. Query: "Prusament HDT specimen preparation annealed".

### Follow-up URLs
- https://cdn.shopify.com/s/files/1/0548/7299/7945/files/PolyLite_ASA_TDS_EN_V5.4.pdf (linked from Polymaker wiki page)

---

## E4. Unsupported holes, teardrops, sacrificial bridges, bridging limits

| ID | Value | Condition | Verbatim quote | URL | Tier | Year |
|---|---|---|---|---|---|---|
| E4-01 | Teardrop shape keeps overhang at or below 45 deg | MCAD library teardrop() module (OpenSCAD) | "generates a teardrop shape at the appropriate angle to prevent overhangs greater than 45 degrees" | https://github.com/openscad/MCAD/blob/master/teardrop.scad | 2 | 2010 |
| E4-02 | MCAD also offers flat_teardrop (truncated tip) | MCAD | "Simple intersection method to implement a flat/truncated teardrop" | same | 2 | 2010 |
| E4-03 | Sacrificial solid bridge over a cavity (e.g. hex-nut recess), then drill out or melt back | designer practice | "a sacrificial, solid bridge over the cavity to ground the otherwise floating layers above" | https://blog.tommy.sh/posts/quick-tip-avoid-3d-printed-supports-with-sacrificial-bridge/ | 3 | n/s |
| E4-04 | Small hole over a larger counterbore: options = print over empty space, sacrificial bridge, 45 deg overhang, or "sequential overhangs" | Maker's Muse via Hackaday | "including printing the bore over empty space, adding a sacrificial bridge" [link] ", and making the overhang 45°" | https://hackaday.com/2023/05/28/3d-printing-bores-without-support/ | 3 | 2023 |
| E4-05 | Sequential overhangs: 2-3 bridging layers forming a rectangle the bore width, then bridges at 90 deg to make a square; larger holes: three sets at 60 deg offsets | same | "It starts with 2 or 3 bridging layers to create a rectangle the same width as the bore" | same | 3 | 2023 |
| E4-06 | Technique credited to Prusa Research parts and a 2014 nophead post | same | "he borrowed the idea from parts printed by Prusa Research" | same | 3 | 2023 |
| E4-07 | Sacrificial layer 1-2 layer heights thick, placed at an exact layer | Hackaday comment | "Just make a layer which is ~1 or 2 layer heights." | same (comments) | 4 | 2023 |
| E4-08 | Sacrificial membrane 0.21 mm (one bridge layer) for nut slot; see E1-06 | Prusa forum | (see E1-06) | E1-06 URL | 4 | 2023 |
| E4-09 | Bambu PLA Basic: max overhang 55 deg; max bridging 30 mm (angle reference not defined) | Bambu PLA Basic TDS | "Max Overhang Angle 55°" / "Max Bridging Length 30 mm" | https://wiki.bambulab.com/en/filament-acc/abs-asa-pc/bambu_pla_basic_technical_data_sheet.pdf | 2 | n/s |
| E4-10 | Prusament on MK3S: overhangs good to 55 deg, degrade at 65 deg (ASA still good); PLA best at bridging, ASA worst | stock MK3S, stock profiles | "Overhangs looked great up to 55° and started to degrade at 65°" | https://www.cnckitchen.com/blog/comparing-pla-petg-amp-asa-feat-prusament | 3 | n/s |
| E4-11 | Prusament ASA: cooling 30 % or higher in PrusaSlicer improves overhangs and bridges | ASA TDS | "To improve overhangs and bridges, set 30 % or higher cooling in PrusaSlicer." | ASA TDS URL | 2 | 2022 |

### Disagreements
- None numeric: Bambu 55 deg (E4-09) and CNC Kitchen 55 deg (E4-10) agree; MCAD's 45 deg is a conservative design limit, not a printer limit. Different printers (Bambu vs MK3S).

### Single-source claims
E4-05 (sequential bridge geometry), E4-07, E4-09 (30 mm bridge), E4-11.

### Gaps
- Bambu Studio bridge parameter wiki empty. Query: retry https://wiki.bambulab.com/en/software/bambu-studio/parameter/bridge with JS fetch.
- Teardrop hole-size threshold (below which a plain circle prints fine): none.

### Follow-up URLs
- https://makerworld.com/en/models/1916063-unsupported-bridge-experiments (linked from Bambu bridge wiki)
- https://www.thingiverse.com/thing:3457 (teardrop origin)

---

## E5. Snap-fit strain

| ID | Value | Condition | Verbatim quote | URL | Tier | Year |
|---|---|---|---|---|---|---|
| E5-01 | Method only: yield strain ≈ σy/E, divided by a safety factor = allowable strain; cantilever root strain and annular hoop strain | Fictiv calculator (numbers gated behind signup) | "the calculator estimates yield strain (εy ≈ σy/E) and applies a Safety Factor vs Yield (FoS)" | https://www.fictiv.com/tools/snap-fit-calculator | 2 | n/s |
| E5-02 | Validate high-cycle or critical snaps by test/FEA; creep, moisture, orientation matter | same | "For critical designs or high-cycle snaps, validate with testing and/or" | same | 2 | n/s |
| E5-03 | Ceiling: printed-specimen elongation at yield PLA 2.9-3.2 %, PETG 5.1 %, ASA 3.4-3.8 % | Prusament TDS, MK3/MK3S | see E3 elongation quote | Prusament TDS URLs | 2 | 2022 |

Note: E5-03 is elongation at YIELD, not a permissible design strain; apply a safety factor (E5-01).

### Gaps
- Numeric permissible strain per material for printed snaps: none. Query: "BASF snap-fit design permissible strain table", "Bayer snap-fit joints for plastics allowable strain".

---

## E6. OpenSCAD: $fn/$fa/$fs, coincident faces

| ID | Value | Condition | Verbatim quote | URL | Tier | Year |
|---|---|---|---|---|---|---|
| E6-01 | Defaults $fn=0, $fa=12, $fs=2 (confirms group C's unverified $fs=2 claim) | circle() docs | "circle($fn = 0, $fa = 12, $fs = 2, r = 1);" | https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/Using_the_2D_Subsystem | 2 | n/s |
| E6-02 | $fa min angle (deg) per fragment; $fs min circumferential length per fragment; $fn fixed count; $fn >= 3 overrides $fa/$fs | same | "Values of 3 or more override $fa and $fs." | same | 2 | n/s |
| E6-03 | Polygon is INSCRIBED in the circle, so the faceted hole is smaller than nominal (sourced reason low-$fn holes print undersize; magnitude not given) | circle($fn=n) | "the polygon is inscribed within the circle with all sides (and angles) equal" | same | 2 | n/s |
| E6-04 | One corner points along +X (matters for hex nut-trap orientation) | circle($fn=6) | "One corner points to the positive x direction." | same | 2 | n/s |
| E6-05 | convexity ~10 fine for most cases | linear_extrude/polygon | "Setting it to 10 should work fine for most cases." | same | 2 | n/s |
| E6-06 | Extrusion uses the XY projection of the 2D shape; keep 2D shapes on XY | linear/rotate_extrude | "It is recommended to perform extrusion on shapes that remains strictly on the X-Y plane." | same | 2 | n/s |
| E6-07 | $fa upper bound on facets = ceil(360/$fa); baseline $fa=0.01, $fs=0.3 | blog | "This bound is exactly ceil(360/$fa)" | https://saej.in/posts/openscad-facet-size/ | 3 | 2022 |
| E6-08 | Halving min facet size can raise render time 16x; avoid $preview-dependent resolution | blog | "halving the minimum facet size can increase the rendering time 16-fold!" | same | 3 | 2022 |
| E6-09 | Preview/render mismatch from float precision with huge plane + $fn=1024; fixed by double precision ~2024.09.19 (bug, not coincident-face advice) | OpenSCAD 2024.09.10 nightly, CGAL and Manifold | "This looks like a floating point precision issue, triggered by the large plane." | https://github.com/openscad/openscad/issues/5353 | 2 | 2024 |
| E6-10 | Cheatsheet: $fa min angle, $fs min size, $fn number of segments, $preview true in F5 | official cheatsheet | "$preview  ... true in F5 preview, false for F6" (link text interleaved in raw) | https://openscad.org/cheatsheet/ | 2 | n/s |

### Disagreements
- Resolution baseline: saej.in $fs=0.3 (fine) vs defaults $fs=2 (coarse, E6-01). Defaults give few facets on small holes; combined with E6-03 this undersizes small holes.

### Single-source claims
E6-07, E6-08 (16x), E6-09.

### Gaps
- Fragment formula (get_fragments_from_r): Wikibooks "Other Language Features" failed (429). Retry.
- Z-fighting / coincident faces / epsilon overlap advice: StackExchange 9794 failed (403); nothing in fetched pages. Query: "OpenSCAD CSG coincident faces difference epsilon 0.01 manual".

### Follow-up URLs
- https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/Other_Language_Features (retry)
- https://3dprinting.stackexchange.com/questions/9794 (retry)

---

## UNSOURCED (not citable, for searching)
- ISO 4032 hex nut across-flats M3 5.5 / M4 7 / M5 8 / M6 10 / M8 13 mm.
- ISO 273 clearance hole series.
- Polyhole compensation formula (nophead): referenced by Hackaday and earlier groups, not fetched.

## Confidence per dimension
- E1 fasteners/hole undersize: 0.45 (mostly tier 4; no nut/clearance table)
- E2 elephant foot/brim/warping: 0.65 (shrinkage % missing)
- E3 Tg/HDT/Vicat: 0.85
- E4 teardrop/sacrificial/bridging: 0.7
- E5 snap-fit strain: 0.3
- E6 OpenSCAD $fn/$fa/$fs: 0.75 (z-fighting missing)
