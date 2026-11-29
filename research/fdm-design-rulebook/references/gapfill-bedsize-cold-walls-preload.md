# Group F analysis

Files checked (fetched\, "# Status:" header):
- OK and used: bambulab.com/en/compare, bambulab.com/en/x1, pmc PMC10146359, link.springer.com s12046-025-02922-8 (abstract only, paywalled), forum.prusa3d.com how-to-designate-wall-thickness, printcal.co wall-thickness-perimeters, insertguide.com preload-drop.
- OK, outside the assigned batch but used for (a) because the assigned pages lack X1/A1 volumes: bambulab.com/en/a1/tech-specs, public-cdn.bambulab.com X1-carbon tech-specs PDF.
- FAILED (not used): wiki.bambulab.com print-volume-limitations (JS page, empty), en.wikipedia.org Euler-Bernoulli beam theory (429), sciencedirect S1350630725003097 (403), bambulab.com/en/p1/tech-specs (404).

---

## (a) Bambu X1 / P1 / A1 build volumes and usable-area caveats

| ID | Value | Condition | Quote (verbatim) | URL | Tier | Year |
|---|---|---|---|---|---|---|
| A1 | 256 x 256 x 256 mm (W x D x H) | X1 Carbon, official spec sheet | "Build Volume(W D H) 256 x 256 x 256 mm³" | https://public-cdn.bambulab.com/store/bambulab-X1-carbon-tech-specs.pdf?v=20241019045941 | 2 | 2024 (file version param) |
| A2 | 256 x 256 x 256 mm | A1 (not mini), official tech specs | "Build Volume: 256mm*256mm*256mm" | https://bambulab.com/en/a1/tech-specs | 2 | n/a |
| A3 | 256 x 256 x 256 mm | P2S (current-gen successor shown on compare page; not P1) | "256*256*256 mm³ Build Volume" | https://bambulab.com/en/compare | 2 | 2026 (copyright) |
| A4 | Main 256 x 256 x 260; auxiliary 235.5 x 256 x 256; dual 235.5 x 256 x 256 mm | X2D (dual nozzle) | "Auxiliary Nozzle Printing: 235.5*256*256 mm³ Dual Nozzle Printing: 235.5*256*256 mm³" | https://bambulab.com/en/compare | 2 | 2026 |
| A5 | Single 325 x 320 x 325; dual 300 x 320 x 320; total 350 x 320 x 320 mm | H2D (dual nozzle) | "Single Nozzle Printing: 325*320*325 mm³ Dual Nozzle Printing: 300*320*320 mm³" | https://bambulab.com/en/compare | 2 | 2026 |
| A6 | X1 marketing page gives no build volume | X1 series page | (tech-spec table lists body, nozzle, cooling, weight only; no volume) | https://bambulab.com/en/x1 | 2 | n/a |

Usable-area caveat (the only one in these pages): on dual-nozzle machines the usable X width shrinks when the second nozzle is used (X2D 256 to 235.5 mm; H2D 325 to 300 mm single vs dual). That is an inference from A4/A5 (my reading of the numbers, not a sentence on the page). No fetched page covers single-nozzle X1/P1/A1 keep-out zones (purge/wipe area, the A1 bed edge, the X1 lidar or first-layer scan area).

Note: the compare page (fetched 2026-11-29) lists only H2D, X2D and P2S. X1/P1/A1 are no longer on it.

### Disagreements
- None among the fetched pages. X1C and A1 both say 256^3.

### Single-source claims
- X1C 256^3 (A1 row) comes only from the PDF; the X1 web page has no number.
- A1 256^3 comes only from the a1 tech-specs page.
- P1S/P1P: no fetched source (the p1 tech-specs page returned 404). P2S 256^3 is a different model.

### Gaps
- P1P/P1S build volume: search "Bambu Lab P1S tech specs build volume".
- A1 mini build volume: search "Bambu Lab A1 mini tech specs build volume".
- Usable-area caveats (purge chute, excluded bed zones, tall-print limits): the wiki print-volume-limitations page is JS-rendered. Try a headless or rendered fetch, or search "Bambu Studio printable area excluded area X1".

### Follow-up URLs
- https://wiki.bambulab.com/en/knowledge-sharing/print-volume-limitations (needs a JS-capable fetch)
- https://bambulab.com/en/p1/tech-specs returned 404. Try https://bambulab.com/en/p1s/tech-specs (not verified)
- https://bambulab.com/en/a1-mini/tech-specs (not verified)

Confidence: 0.6. X1C and A1 are solid. P1 and the usable-area caveats are missing.

---

## (b) Beam bending stiffness vs thickness (cubic)

| ID | Value | Condition | Quote | URL | Tier | Year |
|---|---|---|---|---|---|---|
| - | none | - | The Euler-Bernoulli Wikipedia fetch failed (429). No other assigned OK page states I = b·h³/12 or that stiffness scales with h³. | - | - | - |

Related but not the cubic statement: printcal says "adding perimeters improves the outer load path more efficiently than raising infill across the entire model" (https://printcal.co/en/blog/3d-printing-wall-thickness-perimeters/, tier 3, 2026). There is no formula and no test basis.

### Disagreements
- None (no data).

### Single-source claims
- n/a

### Gaps
- Need a citable source for I = b·h³/12 (rectangular section) and deflection δ = F·L³/(3·E·I) (cantilever), which gives stiffness ∝ E·b·h³/L³. Search: "second moment of area rectangle b h^3/12", "cantilever deflection PL^3/3EI". Candidates: retry Wikipedia "Second moment of area" and "Euler–Bernoulli beam theory", engineeringtoolbox.com beam deflection, MIT OCW 2.001 notes.

### Follow-up URLs
- https://en.wikipedia.org/wiki/Euler%E2%80%93Bernoulli_beam_theory (retry, was rate-limited)
- https://en.wikipedia.org/wiki/Second_moment_of_area

### UNSOURCED (not citable)
- Rectangular second moment of area I = b·h³/12, so doubling thickness gives about 8x bending stiffness. This must be cited from the retried source.

Confidence: 0.1 (nothing sourced).

---

## (c) Cold-temperature behaviour of PLA / PETG / ABS / ASA / PC / nylon

| ID | Value | Condition | Quote | URL | Tier | Year |
|---|---|---|---|---|---|---|
| C1 | Test cycle: -18 °C (±1) to 21 °C (±2), 130 cycles, 16 h per cycle | PLA, PETG, ABS, ASA from 3 makers each; Prusa MK2S/MK3S, 0.4 mm nozzle, 0.15 mm layers, 3 perimeters, 100% rectilinear ±45°, flat; ISO 527-2 1BA bars | "alternating exposure to frost at −18 °C (±1 °C) and room temperature at 21 °C (±2 °C)... a total of 130 such cycles" | https://pmc.ncbi.nlm.nih.gov/articles/PMC10146359/ | 1 | 2023 |
| C2 | Freeze-thaw: no significant UTS or hardness change except ABS (Fillamentum), where UTS dropped | same | "there were no statistically significant changes in the ultimate tensile strength or hardness... with the exception of ABS Fillamentum plastic" | same | 1 | 2023 |
| C3 | ABS UTS after cycles vs reference: Plasty Mladeč 37.20 to 36.00 MPa; Fillamentum 38.50 to 36.30; Gembird 45.20 to 44.10 | Table 7 | "Ultimate tensile strength (MPa) ... Fillamentum 38.50 ± 0.74 ... 36.30 ± 0.96" (reference, then temperature cycles column) | same | 1 | 2023 |
| C4 | PLA UTS after cycles: Plasty Mladeč 59.10 to 56.70; Spectrum 51.30 to 53.10; Prusament 52.50 to 50.90 MPa | Table 5 | "PLA Reference Sample ... Temperature Cycles" (table columns) | same | 1 | 2023 |
| C5 | PETG UTS after cycles: 49.90 to 51.70; 49.50 to 50.40; 49.90 to 51.40 MPa (slight rise) | Table 6 | "ultimate tensile strength was not negatively affected for the PETG, ASA, and PLA materials" | same | 1 | 2023 |
| C6 | ASA UTS after cycles: 46.20 to 46.40; 44.90 to 45.70; 45.30 to 45.90 MPa | Table 8 | same quote as C5 | same | 1 | 2023 |
| C7 | ABS after freezer: brittle fracture with no shape deformation | fracture surfaces | "after being placed in the freezer and condensation chamber, fractured without any shape deformation" | same | 1 | 2023 |
| C8 | Outdoor 98 days (2400 h) at -5 to 10 °C, 30-97% RH: no significant UTS loss; slight ductility drop for PETG and ABS | covered outdoor area | "There was no significant decrease in the mechanical properties after the samples were exposed to the weather" | same | 1 | 2023 |
| C9 | Room-temperature reference Charpy impact (datasheet values, not measured): PLA 16.5, ABS 28, PETG 52, ASA 34.5 kJ/m² | Table 2, cited from makers' sheets | "Impact strength Charpy ( k J / m 2 ) 16.5 28 52 34.5" | same | 1 (values secondary) | 2023 |
| C10 | Cryogenic treatment: impact strength fell in all ASA and PLA samples; PLA "18 CT" fell most, -15.63% | ASA, PLA FDM samples; treatment temperature and duration NOT in abstract ("18 CT"/"24 CT" codes unexplained); tested after treatment, apparently at room temperature (abstract unclear) | "Impact strengths decreased in all materials compared to room temperature samples... PLA samples with code 18 CT showed the greatest decrease... 15.63%" | https://link.springer.com/article/10.1007/s12046-025-02922-8 | 1 (abstract only) | 2025 |
| C11 | Cryogenic treatment: UTS rose in all; ASA "24 CT" +13.27%; PLA hardness +17.43% | same | "The ASA material 24 CT coded samples reached the highest tensile strength value with a 13.27% increase" | same | 1 | 2025 |

PC and nylon: no cold-temperature data in the fetched pages. The Springer reference list names Cruz et al. 2015 (polyamide in LN2), Bartolomé 2017 (ABS cryogenic), Stan 2019 (PETG low temperature) and Weiss 2015. Those are titles only, not fetched.

Design reading: neither study tests impact AT low temperature. PMC tests at room temperature after freeze-thaw. Springer tests after a cryogenic treatment. Neither gives in-service cold toughness. That is the number that matters for clips and snap-fits in winter.

### Disagreements
- Springer (C10) reports impact loss after cold exposure. PMC (C2) reports no strength loss after freeze-thaw, but it measured UTS and hardness only, not impact. The two are not contradictory: different property, different exposure (cryogenic vs -18 °C cycles). Both agree tensile strength does not fall (PMC: unchanged or up for PLA/PETG/ASA; Springer: up).

### Single-source claims
- ABS is the only material losing UTS after freeze-thaw (PMC only, one maker, about 2.2 MPa).
- Cryogenic -15.63% impact for PLA (Springer abstract only; conditions unknown).

### Gaps
- Impact or toughness tested AT -20 to -40 °C for PLA, PETG, ABS, ASA, PC, PA. Searches: "Charpy impact low temperature 3D printed PETG -20 °C", "FDM ABS ASA impact -30 °C", "polycarbonate FDM low temperature impact", "nylon PA12 FDM cold temperature impact". Also "Stan 2019 low and extreme-low temperature PETG 3D printed".
- Ductile-brittle transition or glass transition context for PC and nylon.

### Follow-up URLs
- https://doi.org/10.1016/j.cryogenics.2017.01.005 (Bartolomé, ABS cryogenic)
- https://doi.org/10.1016/j.cryogenics.2021.103409 (Liu 2022, cryogenic tensile of filament polymers)
- Stan et al. 2019, Roman. J. Tech. Sci. Appl. Mech. 64(1):21-41 (PETG at low temperature; no DOI on the page)

Confidence: 0.45. Good freeze-thaw data for 4 materials. No in-cold impact data. Nothing for PC or nylon.

---

## (d) Wall thickness vs line width / perimeter count

| ID | Value | Condition | Quote | URL | Tier | Year |
|---|---|---|---|---|---|---|
| D1 | Default perimeter width 0.45 mm; 2 perimeters ≈ 0.9 mm; 3 ≈ 1.3 mm | PrusaSlicer, 0.4 mm nozzle, Prusa moderator | "the default perimeter width for a 0.4mm nozzle, is 0.45mm, so the default 2 perimeter setting will give a wall thickness in the region of 0.9mm" | https://forum.prusa3d.com/forum/prusaslicer/how-to-designate-wall-thickness/ | 4 (moderator) | 2020 |
| D2 | Perimeters needed = target wall / perimeter width, rounded up (2.1 / 0.45 = 4.67, so 5) | same, for an M4 insert boss | "If you want a 2.1mm thick perimeter then you look at your perimeter extrusion width setting and then divide 2.1 by that" | same | 4 | 2023 |
| D3 | A 0.4 mm nozzle can do about 0.8 mm extrusion width (thicker single wall) | vase mode, external perimeter width | "A 0.4mm nozzle should easily do 0.8mm extrusion width." | same | 4 | 2022 |
| D4 | Vase mode is limited to 1 perimeter | PrusaSlicer | "Vase can only be done with ONE perimeter" | same | 4 | 2022 |
| D5 | Table for a 0.4 mm nozzle: 1 = 0.42-0.48; 2 = 0.84-0.96; 3 = 1.26-1.44; 4 = 1.68-1.92 mm | general starting point | "1 0.42–0.48 mm Vase, membrane or unloaded detail" | https://printcal.co/en/blog/3d-printing-wall-thickness-perimeters/ | 3 | 2026 |
| D6 | A 1.2 mm CAD wall does not reliably become 3 x 0.4 lines; may get gap fill or vanish | general | "A 1.2 mm CAD wall does not automatically become three 0.4 mm lines." | same | 3 | 2026 |
| D7 | Use: 2 perimeters for decorative shells; 3-4 for enclosures, fixtures, handled parts | general | "Three or four are a better starting point for enclosures, fixtures and handled parts." | same | 3 | 2026 |
| D8 | Infill cannot fix a thin boss or shell; add local thickness or ribs | general | "80% infill cannot rescue a weak screw boss or a shell that is too thin" | same | 3 | 2026 |

### Disagreements
- 3 perimeters: about 1.3 mm (D1, allowing for squish) vs 1.26-1.44 mm (D5) vs 1.35 mm (printcal citing Prusa's 0.45 x 3). Consistent within rounding. D1 notes overlap makes it slightly less than n x width.

### Single-source claims
- 0.8 mm extrusion width from a 0.4 nozzle (D3, one forum moderator).
- The 1-5 perimeter use-case table (D5/D7, printcal only, no test basis; tier 3 bordering tier 4).

### Gaps
- Bambu Studio default line widths for 0.4 nozzle (the line-width wiki page failed, JS). Search "Bambu Studio default outer wall line width 0.42".
- The Arachne wall generator's handling of walls that are not multiples of the width (the wall-generator wiki page failed). Note: help.prusa3d.com layers-and-perimeters is OK in fetched\ but outside this batch; another group should cite it as primary for D1.

### Follow-up URLs
- https://help.prusa3d.com/article/layers-and-perimeters_1748 (OK in fetched, other group)
- https://wiki.bambulab.com/en/software/bambu-studio/parameter/line-width (retry with a rendered fetch)

Confidence: 0.7 for the Prusa 0.4/0.45 case. The Bambu defaults are unsourced.

---

## (e) Preload loss in printed joints

| ID | Value | Condition | Quote | URL | Tier | Year |
|---|---|---|---|---|---|---|
| E1 | Mechanism: creep or relaxation of plastic under clamp load lowers preload without the screw backing out | heat-set insert joints, general | "Preload drop is not always caused by screw back-out... the printed structure has relaxed" | https://insertguide.com/why-does-screw-preload-drop-in-3d-printed-insert-joints/ | 4 (no test data) | 2026 |
| E2 | PETG relaxes under sustained clamping; PLA may creep less but cracks; ABS tolerates heat better | qualitative | "PETG is a common example because it can relax under sustained clamping load" | same | 4 | 2026 |
| E3 | Boss deformation (thin, tall, unsupported or edge-adjacent wall) is a leading cause | qualitative | "Boss deformation is one of the most common reasons preload drops in functional printed assemblies." | same | 4 | 2026 |
| E4 | Over-torque speeds relaxation; aim for controlled preload | qualitative | "A reliable joint needs controlled preload, not maximum torque." | same | 4 | 2026 |
| E5 | Surface embedding under the head or washer lowers preload; use washers or load spreaders | qualitative | "If the clamped plastic surface compresses or embeds slightly under the screw head... preload can drop." | same | 4 | 2026 |
| E6 | Moderate temperature rise (near motors, batteries, outdoors) speeds relaxation | qualitative | "A moderate increase in temperature can reduce stiffness and increase relaxation under clamping load." | same | 4 | 2026 |

No numbers (torque, % preload loss, time) in any fetched page. The sciencedirect S1350630725003097 page failed (403).

### Disagreements
- None (one source).

### Single-source claims
- All of E1-E6 (insertguide.com only: an SEO-style knowledge site, no test basis or citations, has an affiliate disclosure). Tier 4.

### Gaps
- Measured preload or torque retention over time for PLA/PETG/ABS/PA clamped joints; effect of a metal compression limiter or sleeve. Searches: "preload relaxation 3D printed bolted joint PLA PETG measured", "clamp load loss FDM creep compression limiter", "bolt preload retention additively manufactured polymer".
- Get S1350630725003097 via DOI, an open preprint, or the abstract on Scopus or Semantic Scholar.

### Follow-up URLs
- https://www.sciencedirect.com/science/article/pii/S1350630725003097 (403; try the DOI resolver or Semantic Scholar API for the abstract)

### UNSOURCED (not citable)
- Compression limiters (metal sleeves) carry clamp load so the plastic is not in the clamp path. This is a common design rule; search to cite it.

Confidence: 0.3. The mechanisms are plausible, but there is only one tier-4 source and no numbers.

---

## Confidence summary
| Dimension | Confidence |
|---|---|
| (a) build volumes | 0.6 |
| (b) cubic stiffness | 0.1 |
| (c) cold behaviour | 0.45 |
| (d) wall vs perimeters | 0.7 |
| (e) preload loss | 0.3 |
