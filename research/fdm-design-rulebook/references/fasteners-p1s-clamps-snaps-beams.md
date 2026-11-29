# Group G: fastener geometry, P1S specs, split clamps, snap-fits, beam formulas

Sources (all Status OK, fetched 2026-11-29):
- S1 https://engineeringhardware.com/guide/standard/iso-4032-hex-nuts/ (tier 3: fastener vendor, Shenzhen; no year)
- S2 https://www.wermac.org/bolts/dimensions_hex-nuts_across-flats-and-heights_din-iso.html (tier 2/3: established piping reference site; no year)
- S3 https://mechcodex.com/reference/metric-clearance-hole-sizes (tier 3: reference-table site; "Values per ISO 273"; no year)
- S4 https://www.hexvaro.com/resources/metric-clearance-hole-chart/ (tier 3: fastener vendor; "Last reviewed 4 November 2026"; it cites S3 as a source, so S3/S4 are NOT independent)
- S5 https://engineeringhardware.com/guide/standard/iso-4762-socket-head-cap-screws/ (tier 3: vendor; no year)
- S6 https://engineersedge.com/iso_socket_head_screw.htm (tier 2: established engineering reference; (c) 2000-2026)
- S7 https://store.bblcdn.com/s7/default/9e9c1948dd61491199a52c3f1497b9c7/bambu-lab-P1S-tech-specs.pdf (tier 2: manufacturer; no year)
- S8 https://practicalprecision.com/split-clamp-design-and-analysis/ (tier 3: consultant blog with own FEA; Rob Campbell, Mar 4 2016)
- S9 https://lyramaker.com/guides/snap-fits/ (tier 3: maker-tool site; updated 16 Oct 2026; no test basis stated)
- S10 https://en.wikipedia.org/wiki/Second_moment_of_area (tier 3 general reference citing textbooks; last edited 7 Mar 2026)
- S11 https://www.engineeringtoolbox.com/cantilever-beams-d_1848.html (tier 2: established reference; cite-as year 2013)

None of the standards bodies' own texts (ISO 4032, ISO 273, ISO 4762) were fetched; all fastener numbers are secondary reproductions.

---

## 1. ISO 4032 hex nut across-flats s and thickness m

| ID | Size | s max (mm) | s min | m max (mm) | m min | Condition | Quote | URL | Tier | Year |
|---|---|---|---|---|---|---|---|---|---|---|
| N1 | M3 | 5.50 | 5.32 | 2.40 | 2.15 | ISO 4032 | "Metric Nut Dimensions Chart according to ISO 4032" ... "M3 0.5 5.50 5.32 6.01 2.40 2.15" | S2 | 2/3 | - |
| N2 | M4 | 7.00 | 6.78 | 3.2 | 2.9 | ISO 4032 | "M4 0.7 7.00 6.78 7.66 3.2 2.9" | S2 | 2/3 | - |
| N3 | M5 | 8.00 | 7.78 | 4.7 | 4.4 | ISO 4032 | "M5 0.8 8.00 7.78 8.79 4.7 4.4" | S2 | 2/3 | - |
| N4 | M6 | 10.00 | 9.78 | 5.2 | 4.9 | ISO 4032 | "M6 1 10.00 9.78 11.05 5.2 4.9" | S2 | 2/3 | - |
| N5 | M8 | 13.00 | 12.73 | 6.80 | 6.44 | ISO 4032 | "M8 1.25 13.00 12.73 14.38 6.80 6.44" | S2 | 2/3 | - |
| N6 | M10 | 16.00 | 15.73 | 8.40 | 8.04 | ISO 4032 | "M10 1.5 16.00 15.73 17.77 8.40 8.04" | S2 | 2/3 | - |
| N7 | M3 | 5.5 | - | 2.4 (style 1) | - | ISO 4032 / ISO 4033 table, s not labelled max/min | "M3 0.5 5.5 6.01 2.4 -" | S1 | 3 | - |
| N8 | M4 | 7.0 | - | 3.2 (style 1) | - | same | "M4 0.7 7.0 7.66 3.2 -" | S1 | 3 | - |
| N9 | M5 | 8.0 | - | 4.7 (style 1); 5.1 (style 2) | - | same | "M5 0.8 8.0 8.79 4.7 5.1" | S1 | 3 | - |
| N10 | M6 | 10.0 | - | 5.2 (style 1); 5.7 (style 2) | - | same | "M6 1.0 10.0 11.05 5.2 5.7" | S1 | 3 | - |
| N11 | M8 | 13.0 | - | 6.8 (style 1); 7.5 (style 2) | - | same | "M8 1.25 13.0 14.38 6.8 7.5" | S1 | 3 | - |
| N12 | M10 | 16.0 | - | 8.4 (style 1); 9.3 (style 2) | - | same | "M10 1.5 16.0 17.77 8.4 9.3" | S1 | 3 | - |
| N13 | scope | M1.6-M64 | | | | ISO 4032 title | "'Fasteners — Hexagon regular nuts (style 1) — Product grades A and B'. It covers M1.6 to M64." | S1 | 3 | - |
| N14 | equivalence | | | | | claim | "ISO 4032 hex nuts correspond to DIN 934 (style 1)." | S1 | 3 | - |
| N15 | e min (corners) | M3 6.01, M4 7.66, M5 8.79, M6 11.05, M8 14.38, M10 17.77 | | | | both sources identical | "Width Across Corners ... min." | S1, S2 | | - |

CAD use: a hex nut trap must clear s max and e (corners) and m max; the s min/m min columns (S2 only) give the tolerance band.

### Disagreements
- None in numbers: S1 and S2 agree for every ISO 4032 value M3-M10 (s, e min, m style 1).
- S1 adds an ISO 4033 (style 2, thicker) column: M5 5.1, M6 5.7, M8 7.5, M10 9.3 mm m. A nut trap sized for ISO 4032 m will not fit an ISO 4033 nut; design to the nut actually bought.
- S1 claims ISO 4032 "correspond[s] to DIN 934". Neither page gives DIN 934 dimensions, so this cannot be checked here. S2's related-post line says "Wrench sizes M10, M12, M14 and M22 are different..." (about DIN 931/933 vs ISO 4014/4017 bolts, not nuts). See UNSOURCED.

### Single-source claims
- s min and m min tolerances (S2 only).
- ISO 4033 style-2 heights (S1 only).
- DIN 934 equivalence (S1 only, and suspect: see UNSOURCED).

### Gaps
- DIN 934 across-flats for M8/M10 (and M12) versus ISO 4032. Query: "DIN 934 vs ISO 4032 width across flats M10 17 mm 16 mm".
- Primary ISO 4032:2012 table (iso.org OBP preview). Query: "ISO 4032:2012 table 1 dimensions".

### UNSOURCED (not citable)
- From memory: DIN 934 uses s = 17 mm for M10 (ISO 4032 16 mm) and s = 19 mm for M12 (ISO 18 mm); DIN 934 M5-M8 heights differ from ISO 4032 (e.g. DIN 934 M8 m = 6.5 mm). Needs a fetched source before use.

### Follow-up URLs
- https://www.iso.org/obp/ui/#iso:std:iso:4032:ed-4:v1:en (preview, may be partial)

---

## 2. ISO 273 clearance holes (fine / medium / coarse)

| ID | Size | Fine (mm) | Medium (mm) | Coarse (mm) | Quote | URL | Tier | Year |
|---|---|---|---|---|---|---|---|---|
| C1 | M3 | 3.2 | 3.4 | 3.6 | "M3 3.2 3.4 3.6" | S3, S4 | 3 | S4 2026 |
| C2 | M4 | 4.3 | 4.5 | 4.8 | "M4 4.3 4.5 4.8" | S3, S4 | 3 | |
| C3 | M5 | 5.3 | 5.5 | 5.8 | "M5 5.3 5.5 5.8" | S3, S4 | 3 | |
| C4 | M6 | 6.4 | 6.6 | 7.0 | "M6 6.4 6.6 7.0" | S3, S4 | 3 | |
| C5 | M8 | 8.4 | 9.0 | 10.0 | "M8 8.4 9.0 10.0" | S3, S4 | 3 | |
| C6 | M10 | 10.5 | 11.0 | 12.0 | "M10 10.5 11.0 12.0" | S3, S4 | 3 | |
| C7 | tolerances | H12 / H13 / H14 | | | "Recommended hole tolerances: fine series H12, medium series H13, coarse series H14." | S3 (S4: "usually") | 3 | |
| C8 | selection | | medium = default | | "The medium (normal) series is the general-purpose default; use the fine series for dowel-located or closely toleranced joints" | S3 | 3 | |
| C9 | head bearing | | | | "A larger hole reduces the bearing area under the bolt head. If the hole is coarse or the material is soft, add a flat washer." | S4 | 3 | 2026 |
| C10 | standard edition | ISO 273:1979 | | | "ISO 273:1979 Fasteners: clearance holes for bolts and screws (ISO record)" | S4 | 3 | 2026 |

Note for FDM: ISO 273 values are for machined/drilled holes in metal; neither page addresses printed holes (which typically print undersize). The rulebook must combine these with the printed-hole compensation from other groups.

### Disagreements
- None: S3 and S4 identical M3-M10. Not independent (S4 lists S3 under "Sources for technical review").
- S4 caveat: "Some older company charts round M12 and above differently" (outside M3-M10).

### Single-source claims
- Washer advice for coarse holes / soft material (S4 only). "Chamfer the hole edge where interference with the under-head fillet of the bolt must be avoided" (S3 only).

### Gaps
- An independent ISO 273 reproduction (not derived from S3), and the current edition status (ISO 273 was replaced by ISO 20273:1991?, unverified). Query: "ISO 20273 clearance holes replaces ISO 273".

### UNSOURCED (not citable)
- That ISO 273 has been withdrawn/replaced by ISO 20273: memory only, verify.

---

## 3. ISO 4762 socket head cap screw head dk and k (counterbore basis)

| ID | Size | dk (mm) | k (mm) | Hex key s (mm) | t min (mm) | Quote | URL | Tier |
|---|---|---|---|---|---|---|---|---|
| H1 | M3 | 5.5 | 3.0 | 2.5 | 1.3 | "M3 0.5 5.5 3.0 2.5 1.3 ISO 4762 / DIN 912" | S5 | 3 |
| H2 | M4 | 7.0 | 4.0 | 3.0 | 2.0 | "M4 0.7 7.0 4.0 3.0 2.0 ISO 4762 / DIN 912" | S5 | 3 |
| H3 | M5 | 8.5 | 5.0 | 4.0 | 2.5 | "M5 0.8 8.5 5.0 4.0 2.5" | S5 | 3 |
| H4 | M6 | 10.0 | 6.0 | 5.0 | 3.0 | "M6 1.0 10.0 6.0 5.0 3.0" | S5 | 3 |
| H5 | M8 | 13.0 | 8.0 | 6.0 | 4.0 | "M8 1.25 13.0 8.0 6.0 4.0" | S5 | 3 |
| H6 | M3 | 5.5000 | 3.0000 | 2.5800 (hex width) | - | "M3 x 0.5 3.0000 5.5000 3.0000 2.5800" | S6 | 2 |
| H7 | M4 | 7.0000 | 4.0000 | 3.0800 | - | "M4 x 0.7 4.0000 7.0000 4.0000 3.0800" | S6 | 2 |
| H8 | M5 | 8.5000 | 5.0000 | 4.0950 | - | "M5 x 0.8 5.0000 8.5000 5.0000 4.0950" | S6 | 2 |
| H9 | M6 | 10.0000 | 6.0000 | 5.1400 | - | "M6 x 1 6.0000 10.0000 6.0000 5.1400" | S6 | 2 |
| H10 | M8 | 13.0000 | 8.0000 | 6.1400 | - | "M8 x 1.25 8.0000 13.0000 8.0000 6.1400" | S6 | 2 |
| H11 | M10 (extra) | 16.0 | 10.0 | 8.0 / 8.1750 | 5.0 (S5) | "M10 1.5 16.0 10.0 8.0 5.0" | S5, S6 | |
| H12 | scope | M1.6-M64, product grade A | | | | "specifies the characteristics of hexagon socket head cap screws with coarse pitch thread from M1,6 up to and including M64 and product grade A" | S6 | 2 |

Neither page says whether dk/k are max or nominal values (columns just say "Head diameter"/"Head height"). Counterbore sizing must therefore add clearance on top; neither page gives an ISO counterbore diameter/depth for SHCS.

### Disagreements
- Head dk and k: S5 and S6 agree exactly for M3-M10.
- Hex socket size: S5 gives nominal key size (2.5/3/4/5/6), S6 gives "Hex Width" 2.58/3.08/4.095/5.14/6.14 (apparently socket max). Different quantity, not a conflict; irrelevant for counterbores.
- Product grade: S6 "product grade A" vs S5 "ISO 4762 does not divide socket head cap screws into product grades." Direct contradiction in wording; S6 (tier 2) matches the standard's scope wording as quoted. Does not affect dimensions.

### Single-source claims
- Socket depth t min (S5 only).

### Gaps
- Counterbore diameter/depth recommendation for ISO 4762 (e.g. DIN 974-1). Query: "DIN 974-1 counterbore diameter ISO 4762 M3 M4 M5 M6 M8".
- Whether dk is a max value (tolerance). Query: "ISO 4762 dk max dk min table".

### UNSOURCED (not citable)
- From memory: ISO 4762 dk values above are dk max for plain heads (knurled heads have larger dk max), and DIN 974-1 counterbores for M3/M4/M5/M6/M8 are about 6.5/8/10/11/15 mm. Verify.

---

## 4. Bambu Lab P1S specs (manufacturer PDF)

| ID | Value | Quote | URL | Tier |
|---|---|---|---|---|
| B1 | Build volume 256 x 256 x 256 mm | "Build Volume(W × D × H) 256 x 256 x 256 mm³" | S7 | 2 |
| B2 | Nozzle 0.4 mm included; 0.2/0.6/0.8 optional | "Nozzle Diameter (Included) 0.4 mm" / "(Optional) 0.2 mm, 0.6 mm, 0.8 mm" | S7 | 2 |
| B3 | Hot end max 300 (unit symbol lost in extraction; presumably °C) | "Max Hot End Temperature 300" | S7 | 2 |
| B4 | Build plate max 100 (unit lost) | "Max Build Plate Temperature 100" | S7 | 2 |
| B5 | Filament 1.75 mm | "Filament Diameter 1.75 mm" | S7 | 2 |
| B6 | Max toolhead speed 500 mm/s; accel 20 m/s² | "Max Speed of Toolhead 500 mm/s" / "Max Acceleration of Toolhead 20 m/s 2" | S7 | 2 |
| B7 | Max hot end flow 32 mm³/s | "32 mm³/s @ABS(Model: 150*150mm single wall; Material: Bambu ABS; Temperature: 280" | S7 | 2 |
| B8 | Filaments: ideal PLA, PETG, TPU, ABS, ASA, PVA, PET; capable PA, PC; CF/GF "Not Recommended" | "Carbon/Glass Fiber Reinforced Polymer Not Recommended" | S7 | 2 |
| B9 | Plate: dual-sided textured PEI included; Cool/Engineering/High Temp optional | "Build Plate (Included) Bambu Dual-Sided Textured PEI Plate" | S7 | 2 |
| B10 | Hot end all-metal; stainless steel nozzle; steel extruder gears | "Hot End All-Metal" / "Stainless SteelNozzle" | S7 | 2 |
| B11 | Machine 389 x 389 x 458 mm, 12.95 kg | "389*389*458 mm³" / "12.95 kg" | S7 | 2 |

PDF text extraction scrambled the layout (column order); the Ideal/Capable/Not-Recommended grouping in B8 is my reading of the column order and should be confirmed against the rendered PDF. Stainless nozzle + "Not Recommended" for CF/GF is the manufacturer's statement.

### Disagreements
- None (single manufacturer source).

### Single-source claims
- All of B1-B11 (manufacturer is the authoritative source; fine).

### Gaps
- Whether the 256 mm volume is fully usable with AMS / purge area; recommended first-layer/XY accuracy. Query: "Bambu Lab P1S printable area excluded zone wiki".

---

## 5. practicalprecision split-clamp design

| ID | Value / rule | Condition | Quote | URL | Tier | Year |
|---|---|---|---|---|---|---|
| P1 | Design principle: lock must not disturb adjustment | split clamp for axial/rotational adjustment | "A locking mechanism's action should not influence the sensitive adjustment that it is intended to secure." | S8 | 3 | 2016 |
| P2 | Fit trade-off: close fit cuts tilt, too tight gives stick-slip | | "too tight can create stick-slip operation and a frustrating tendency to bounce around the ideal set point" | S8 | 3 | 2016 |
| P3 | Alternative: undersize bore sprung open | | "the bore could be produced slightly under-sized and sprung open with a lever when making the adjustment" | S8 | 3 | 2016 |
| P4 | Two forms: basic (compact) vs collet-style with reliefs ~120 deg apart | | "The reliefs, spaced approximately 120 degrees apart, are intended to allow the clamp to act like a collet" | S8 | 3 | 2016 |
| P5 | Geometry variables that set performance | | "the nominal diameter, the nominal clearance, the location of the hinge points and the actuating screw, and the thickness of the hinge" | S8 | 3 | 2016 |
| P6 | Hand-calc model: legs as cantilever beams; then FEA | | "using simple approximations such as cantilever beams for the legs of the basic clamp" | S8 | 3 | 2016 |
| P7 | Engagement length: longer is better | analysed 25 mm OD / 21 mm ID cell, 15 mm clamp thickness | "Longer engagement and a larger aspect ratio are desirable because they reduce angular errors and the tendency to cock" | S8 | 3 | 2016 |
| P8 | Clearance cases: 0 and 0.05 mm diametral (0.2% of OD) | FEA, metal (material not stated in fetched text) | ".05 mm diametral clearance (0.2% of the nominal OD)" | S8 | 3 | 2016 |
| P9 | Result: zero clearance, collet-style stays round; basic clamp makes the cell egg-shaped | FEA, zero clearance | "the collet-style clamp approaches this ideal, with the lens cell appearing round even at 100X scale" | S8 | 3 | 2016 |
| P10 | Result: with 0.2% clearance basic clamp gives two high-pressure points ~120 deg either side | FEA | "two distinct high-pressure points and corresponding impressions at about 120 degrees to either side of the peak" | S8 | 3 | 2016 |
| P11 | Check yield: clearance raises stress | | "Split clamps can develop significant stress, especially in cases with relatively large clearance" | S8 | 3 | 2016 |

NOT in the fetched page: slot gap width, bolt position/edge distance, wall/hinge thickness numbers, any formula. The page text ends at the heading "Yield Stress Analysis of Split Clamp Design" (the stress section and the symmetry details were not captured, or are in images).

### Disagreements
- S8 vs Kittell (cited within S8): Kittell rates the basic clamp "relatively tight in the horizontal plane but relatively loose in the vertical plane"; S8's FEA leads it to "expect the basic clamp to be stiffer against vertical loads than horizontal loads". Expert opinion vs single FEA, metal, no test.

### Single-source claims
- All P1-P11 (one author, FEA on a metal lens-cell geometry; not FDM-specific).

### Gaps
- Quantitative split-clamp rules for printed parts (slot width, bolt offset from bore, wall thickness, clamp force from screw torque). Queries: "3D printed split clamp design slot width bolt position wall thickness", "split collar clamp force formula torque bore friction", "Roark split ring clamp".

### Follow-up URLs
- Re-fetch S8 with images/full text if the stress section is HTML (it may simply be cut off).

---

## 6. lyramaker snap-fit guide (tier 3, no test basis stated)

| ID | Value | Condition | Quote | URL | Tier | Year |
|---|---|---|---|---|---|---|
| L1 | ε = 1.5 h y / L² | straight arm, constant rectangular section; h = thickness in bending direction, y = undercut | "the strain at the root is: ε = 1.5 × h × y ÷ L²" | S9 | 3 | 2026 |
| L2 | y_max = ε L² / (1.5 h) | rearranged | "the largest undercut an arm can clear is y = ε × L² ÷ (1.5 × h)" | S9 | 3 | 2026 |
| L3 | PLA: E ≈ 3,000 MPa; 2.0% once; 1.2% repeated | printed parts | "PLA 3,000 MPa 2.0 % 1.2 %" | S9 | 3 | 2026 |
| L4 | PETG: 2,000 MPa; 3.5%; 2.2% | printed | "PETG 2,000 MPa 3.5 % 2.2 %" | S9 | 3 | 2026 |
| L5 | ABS/ASA: 2,000 MPa; 3.0%; 1.8% | printed | "ABS / ASA 2,000 MPa 3.0 % 1.8 %" | S9 | 3 | 2026 |
| L6 | Nylon (PA): 1,400 MPa; 6.0%; 4.0% | printed; softer when moist | "Nylon (PA) 1,400 MPa 6.0 % 4.0 %" | S9 | 3 | 2026 |
| L7 | PC: 2,200 MPa; 4.0%; 2.5% | printed | "PC 2,200 MPa 4.0 % 2.5 %" | S9 | 3 | 2026 |
| L8 | Basis of strain values: none stated beyond "conservative" | | "The values below are the conservative printed-part figures the calculator works with. They are lower than datasheet values for moulded plastic" | S9 | 3 | 2026 |
| L9 | Repeated ≈ 60% of one-time | | "The repeated-use column in the table is roughly 60 % of the one-time value" | S9 | 3 | 2026 |
| L10 | Worked example: PLA 10 mm long, 2 mm thick, 1 mm undercut = 3.0%; 15 mm 1.33%; 20 mm 0.75% | | "1.5 × 2 × 1 ÷ 100 = 3.0 % strain — well over PLA's limit" | S9 | 3 | 2026 |
| L11 | Thickness: strain ∝ h, force ∝ h³ | | "the force needed to bend the arm is proportional to the thickness cubed" | S9 | 3 | 2026 |
| L12 | Width does not affect strain, only force | | "Width does not appear in the strain at all; it only scales the force." | S9 | 3 | 2026 |
| L13 | Taper to ~half root thickness allows deeper undercut; straight formula stays conservative | | "The straight-arm formula stays on the safe side for a tapered arm" | S9 | 3 | 2026 |
| L14 | Insertion force factor (μ + tan α)/(1 − μ tan α), μ = 0.3; 30° = 1.06, 45° = 1.86; use 25-35° | | "Angles of 25–35° give a smooth push." | S9 | 3 | 2026 |
| L15 | Retention 60° factor ≈ 4.2; locks above ≈ 73°; 45-60° removable, 90° permanent | μ = 0.3 | "As the angle approaches the point where 0.3 × tan β reaches 1, about 73°, the removal force grows without limit" | S9 | 3 | 2026 |
| L16 | Root fillet ≈ 0.5 h, must be modelled | | "A fillet of about half the arm thickness is the cheapest improvement available." | S9 | 3 | 2026 |
| L17 | Clearance 0.2-0.3 mm around hook and arm | | "Leave 0.2–0.3 mm between the hook and its catch, and between the arm and the walls beside it" | S9 | 3 | 2026 |
| L18 | Arm thickness = multiple of line width (XY) or whole layers (Z) | | "make it a multiple of your line width" | S9 | 3 | 2026 |
| L19 | Orientation: arm flat, layers along the arm; never upright | | "Upright arms crack at a fraction of the strain a flat arm survives." | S9 | 3 | 2026 |
| L20 | PLA softens ~55-60 °C; avoid loaded snaps (creep) | | "PLA creeps noticeably in warm places and softens around 55–60 °C" | S9 | 3 | 2026 |
| L21 | Test protocol: 3 lengths (calc, ±20%), real orientation, 20-30 cycles | | "Assemble and release each version 20–30 times." | S9 | 3 | 2026 |

Arithmetic checked: L10 (3.0%, 1.33%, 0.75%), PETG example 0.85% and y ≈ 2.1 mm, FAQ lengths 7.4 mm / 9.3 mm (page says "about 7.5" / "about 9.5"), L14/L15 factors 1.06 / 1.86 / 4.23 and 73° all recompute correctly.

### Disagreements
- None within the fetched set (no second snap-fit source in group G). Must be cross-checked against moulded-plastic guides (BASF/Bayer snap-fit manuals) from other groups; S9 itself says its values are lower than moulded datasheet values.

### Single-source claims
- The entire per-material printed strain table (L3-L7), the 60% repeated-use factor, and "upright arms crack at a fraction" (no number). No test data, sample count or print settings given: treat as practitioner estimates (tier 3, effectively tier 4 for the numbers).

### Gaps
- Measured strain-to-failure of printed PLA/PETG/ABS by orientation. Queries: "3D printed PLA strain at break XY vs Z orientation tensile test", "snap fit 3D printed permissible strain test PETG".
- Origin of ε = 1.5 h y / L² (BASF / Bayer snap-fit design manual). Query: "Bayer snap-fit joints for plastics permissible strain formula 1.5 h y l2".

---

## 7. Second moment of area and cantilever deflection

| ID | Formula | Condition | Quote | URL | Tier | Year |
|---|---|---|---|---|---|---|
| M1 | I_x = b h³ / 12 | rectangle base b, height h, centroidal x-axis | "Consider a rectangle with base b and height h whose centroid is located at the origin" ... "= b h 3 12" | S10 | 3 | 2026 |
| M2 | I_y = b³ h / 12 | same rectangle, y-axis | "I y = ... = b 3 h 12" | S10 | 3 | 2026 |
| M3 | J_z = b h (b² + h²) / 12 | polar | "J z = I x + I y = b h 3 12 + h b 3 12 = b h 12 ( b 2 + h 2 )" | S10 | 3 | 2026 |
| M4 | I governs bending deflection and stress | | "the second moment of area of a beam is an important property used in the calculation of the beam's deflection" | S10 | 3 | 2026 |
| M5 | δ_B = F L³ / (3 E I) | cantilever, point load F at free end | "δ B = F L 3 / (3 E I)" | S11 | 2 | 2013 |
| M6 | σ = y M / I; σ_max = y_max F L / I | cantilever end load | "σ max = y max F L / I" | S11 | 2 | 2013 |
| M7 | δ_B = q L⁴ / (8 E I) | uniform load q | "δ B = q L 4 / (8 E I)" | S11 | 2 | 2013 |
| M8 | δ_C = (F a³ / 3EI)(1 + 3b/2a) | point load at distance a, tip at a+b | "δ C = (F a 3 / (3 E I)) (1 + 3 b / 2 a)" | S11 | 2 | 2013 |
| M9 | Thickness-cubed stated in words | snap arm | "the force needed to bend the arm is proportional to the thickness cubed" | S9 | 3 | 2026 |

Thickness-cubed relation: neither S10 nor S11 states it in words. It follows from M1 + M5: stiffness k = F/δ = 3EI/L³ = E b h³ / (4 L³) (my algebra from the two cited formulas, not a quoted statement). So doubling wall/rib thickness h in the bending direction gives 8x stiffness; doubling width b gives 2x; doubling length L gives 1/8. S9 states the h³ relation verbally (M9). S11 states no rectangle I formula on this page.

### Disagreements
- None.

### Single-source claims
- Each formula appears in only one of the two pages, but they are standard textbook results (S10 cites Hibbeler 2004; Pilkey 2002).

### Gaps
- Effect of FDM anisotropy/infill on effective E and I (a printed wall is not solid). Query: "effective flexural modulus 3D printed PLA infill perimeters beam".

---

## Confidence (0-1)
1. ISO 4032 nut s/m: 0.85 (two agreeing secondary sources; DIN 934 difference unverified)
2. ISO 273 clearance holes: 0.75 (agreeing but non-independent secondary sources; edition status unverified)
3. ISO 4762 dk/k: 0.85 (two agreeing sources; max vs nominal not stated)
4. Bambu P1S specs: 0.9 (manufacturer PDF; units/columns partly scrambled in extraction)
5. Split-clamp rules: 0.4 (qualitative only; no slot gap, bolt position, wall thickness or formula in fetched text)
6. Snap-fit strain values: 0.45 (formula sound and arithmetic checks; per-material printed strain values have no stated test basis, single source)
7. I = bh³/12 and cantilever deflection: 0.95 (standard formulas, two references)
