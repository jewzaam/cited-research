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
