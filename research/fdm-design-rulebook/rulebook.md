# FDM design rulebook and pre-print checklist (for parametric OpenSCAD work)

Scope: modelling decisions that make an FDM part print, hold and fit without rework. Slicer tuning is out of scope except where the model must anticipate it. Every rule has an ID, a number, the condition it applies to, and citations `[N]` into [citations.md](citations.md). Verbatim quotes and per-source detail: [references/](references/). Sources fetched 2026-11-29.

## How to read the rules

Support tag on every rule:

| Tag | Meaning |
|---|---|
| **C** | Two or more independent sources agree |
| **T** | Measured in a described test (paper, or tester with printer/material stated) |
| **S** | Only one source says it. Treat as a starting value and test |
| **D** | Sources disagree: both shown, with the condition under which each holds |
| **d** | Derived here by arithmetic or algebra from cited numbers (shown) |
| **U** | Unsourced gap: no fetched source; stated so you do not assume it |

Tier-4 numbers (forum, vendor blog, no test basis) are labelled "T4" and are never the only basis for a hard limit.

**Angle convention used here: degrees from vertical, 0 = vertical wall, 90 = flat ceiling.** Sources mix conventions: PrusaSlicer's overhang threshold is measured from the horizontal (90 = vertical) [3]; Xometry's 45° is from vertical [9]; Prusa's 45-60° and 75° [1], Hubs 45° [10], Bambu 55° [45] and CNC Kitchen 55°/65° [41] do not state a reference. They are read here as "from vertical", an assumption that makes them consistent with Xometry. Never convert a slicer threshold without checking its convention.

**Printer classes.** "Desktop" = consumer machines (Prusa MK3/MK4/CORE One, Bambu A1/P1/X1, 0.4 mm nozzle, 0.2 mm layers). "Industrial" = Stratasys/Xometry/Forge-type service-bureau FDM with heated chambers and soluble support. Many numbers differ by class (shown as D).

---

## 1. Orientation as a design input

| ID | Rule | Applies when | Source | Tag |
|---|---|---|---|---|
| 1.1 | Default overhang limit for a portable design: **45° from vertical** (the layer is then supported by about 50% of the one below: Hubs only). | Any FDM printer and material, finish matters | [9], [10], [1] (45-60°) | C for the 45° figure; "from vertical" is an assumed reading (see convention note) |
| 1.2 | PLA on a tuned desktop printer: up to **55°** has two independent observations (Bambu "Max Overhang Angle 55°"; CNC Kitchen: "great up to 55°, degrade at 65°", stock MK3S, Prusament). Rigid Prints says PLA 60°, PETG 50°, ABS/ASA 45° (service bureau, no test basis). Use 45° unless an overhang test on the exact printer and filament says otherwise. | Desktop, PLA, strong part cooling | [45], [41], [12] | D (55-60° desktop PLA vs 45° bureaus: cooling and quality target) |
| 1.3 | Prusa claims **75°** on Nextruder printers with 360° cooling (MK4S, CORE One/+, CORE One L). Vendor claim, repeated nowhere else. One MIT group print on a Prusa (model not stated) lost cohesion at 50°. | Those Prusa models only | [1], [5] | S / D |
| 1.4 | Limit drops for small nozzles: "might be less than 45°" for 0.25 mm. | Nozzle < 0.4 mm | [1] | S |
| 1.5 | Layer height ≤ **80% of nozzle** (0.32 mm for 0.4 mm). The effect of layer height on overhang limit has no sourced number. | Any | [4] | S (U for the overhang effect) |
| 1.6 | **Bridges:** ≤ **5 mm** if the underside must be sag-free (Hubs). Working maxima at 0.2 mm layer (Rigid Prints): **PLA 20, PETG 12, ABS 8, ASA 8 mm**. MIT test: 25 mm bridged fully (one print). Bambu PLA Basic datasheet: max bridging 30 mm. A secondary summary adds an UltiMaker guideline of 10 mm (25 mm for a Tough PLA example) and a study with a 33-37 mm limit. Beyond 5 mm expect sag: split with an island or sacrificial rib, or test first. PETG bridges worse than PLA; ASA worst (CNC Kitchen, MK3S). | Desktop; there is no universal span | [10], [12], [5], [45], [41], [15] | D (5 mm for finish vs 20-30 mm "closes the gap": quality target) |
| 1.7 | Prefer reorienting over bridging or supporting: "try to avoid bridges and supports completely"; a long bridge can be split with a support island half-way. | Any | [2] | S |
| 1.8 | Put a **45° chamfer or radius on every bed-contact edge** (also limits elephant foot, see 4.9). | Bed-contact edges | [10] | S |
| 1.9 | **Tall part on a small footprint:** brim ≥ **3 mm** (Prusa: "Tall objects with a small base"; Prusament ASA: 3 mm or taller). Prusament PLA and PETG datasheets say a brim is "not necessary in general". A heavy part over ~15 cm slipped even with a 5-10 mm brim (one comment, T4). **No source gives a height-to-footprint ratio or a minimum contact area.** Design a footprint wide enough that you do not need to find out, or model a base plate in CAD and test. | PLA/PETG small: often no brim; ASA/ABS and tall: brim | [39], [44], [42], [43] | D (brim needed or not, by material and size); ratio U |
| 1.10 | A very thin footprint can be given forced support/raft layers in the slicer. | Slicer-dependent | [3] | S |
| 1.11 | **Corner lift on a large flat:** add a "mouse ear" disc one first-layer high (about a quarter overlapping the corner, forum T4) or a "tiny cylinder" in the lifting area (Prusa); orient problem areas toward the bed centre. Warping mostly occurs with ABS, ASA, PC Blend and large parts. | Large footprint, high-Tg material | [40], [66] | S |
| 1.12 | Layer strength is lowest in Z for tension and shear: orient so the main tension/bending runs in the XY plane. See §3. | Any load-bearing part | [7], [17] | C |
| 1.13 | **Tilting to avoid supports is sound only when** (a) it drops the worst overhang below the material limit (1.1/1.2), (b) the load path stays in the layer plane, and (c) no critical hole or mating face lands on a stair-stepped surface. It is not sound when the tilt puts a layer boundary across the tension side of a bend, or onto a sealing/sliding face. Sources: Llamas suggests a 45° tilt with supports for multi-direction loads (T4); 6C says orient for the load path "even when that orientation costs more support material or print time"; Xometry: layer stepping is "especially noticeable for shallow-angled and curved surfaces"; Rigid Prints: lying a bracket on its side turns a 90° overhang into 30°. No source quantifies when a tilt hurts; (a)-(c) are this document's synthesis. | Any | [16], [17], [9], [12] | S each; synthesis d |
| 1.14 | Holes in different directions: blind holes first, then smallest to largest diameter, then criticality of size; rotate so critical holes are vertical. | Multi-direction holes | [10] | S |

## 2. Avoiding supports

| ID | Rule | Applies when | Source | Tag |
|---|---|---|---|---|
| 2.1 | **Downward-facing edges: 45° chamfer, not a fillet.** A fillet becomes horizontal where it starts and hangs unsupported. | Bed-facing or overhanging edge, finish matters | [1], [12] | D: Xometry says fillets "help the surface gradually grow" [9]. Reconciliation (this document's reading): Xometry means upward-growing junction fillets; Prusa and Rigid mean downward edges. Both hold for their own case |
| 2.2 | Horizontal holes: **teardrop** with the point at ≤ 45° (MCAD `teardrop()` prevents "overhangs greater than 45 degrees"; `flat_teardrop` is a truncated variant) or hexagon. No source gives a hole size below which a plain circle is fine. | Axis horizontal | [48], [12] | S (U for size threshold) |
| 2.3 | **Sacrificial bridge:** leave a solid 1-2 layer-high membrane over a cavity (e.g. a nut recess), print over it, then drill or poke through. A forum user used **0.21 mm** for M3 square nuts at 0.2 mm layers. Sequential overhangs (2-3 bridging layers across the bore, then rotated 90°) work for round bores. | Cavity or bore without support | [49], [50], [35] | S (the 0.21 mm number is T4) |
| 2.4 | Split the part so each piece prints flat; add alignment pegs or tongue-and-groove (dovetail for sections). Peg clearance is not sourced for this use: use §4 movable-fit values. | Part needs supports or exceeds the bed | [1], [7], [8], [14] | C |
| 2.5 | Leave gaps ≥ **5 mm** where support must be removed by hand. | Supported cavities | [9] | S |
| 2.6 | Support cost: contact surfaces are rougher; interface layers are denser, sparse interface sags, larger XY separation makes removal easier; supports can tear off fine features (MIT test); tree supports add roughly 10-15% print time (one service bureau). | Any supported surface | [3], [4], [5], [12] | S each |
| 2.7 | A lower overhang angle looks much better even when supported. | Any | [1] | S |
| 2.8 | Arc overhangs (post-processing script) can print horizontal overhangs without support, but at 1-2 mm/s, experimental, and "I don't think this replaces regular supports". Not a design rule. | Specialist | [6] | S |
| 2.9 | A nut recess up to M6 can be bridged on most printers without a sacrificial layer (one user did M8 in PETG). | Hex/square recess | [35] | S (T4) |

## 3. Strength and anisotropy

| ID | Rule | Applies when | Source | Tag |
|---|---|---|---|---|
| 3.1 | **Z (between layers) is the weak axis.** Z/XY tensile pairs in a review: ABS baseline rows from two composite studies (not labelled "pure ABS" in the review; the unfilled reading is an inference from the table header) 17.73/33.96 MPa = **52%** and 23.8/38.8 = **61%**; PLA 14.71/29.36 = **50%** (percentages are this document's arithmetic; PLA orientation labels as given). A different ABS study found little effect (9.36 vs 10.8 MPa, 87%), and another reports z 33.00 vs x 35.45 MPa (93%; axis definitions differ between studies). The ABS "baseline" pairing is an inference from the review table header. Use **50-60% of XY strength** as the design value for Z until your material is tested. A practitioner page says 50-70% for PLA/PETG without a test (T4). | Tension across layers | [18], [16], [7] | D (50% to 87%: study and specimen definition) / d |
| 3.2 | Prusament interlayer adhesion (manufacturer method): PLA **17 ± 3**, PETG **18 ± 4**, ASA **11 ± 1 MPa**. Not comparable with the tensile numbers above (different method). | Prusament, Prusa's method | [42], [43], [44] | S |
| 3.3 | **Tabs, ears, hooks, clips and snap arms: print them flat** so bending/tension runs along layers, not across. Vertical tabs "break off between layers"; an upright snap arm separates at the root; an L-bracket printed standing breaks at the corner along a layer line. | Thin load-bearing features | [9], [23], [16], [17] | C (qualitative, no numeric limit) |
| 3.4 | **Bolt axis: two different load cases.** (a) A through-bolt clamping a plate: hole axis vertical puts the clamp load on layer faces in compression; a horizontal hole wedges layers apart and "the part will split" (Llamas, T4, no test). (b) A screw in a boss pulled in tension: orient so the load runs in the layer plane (6C). Do not mix them: state the load case in the design note. | Clamped or screwed joints | [16], [17] | S each, not contradictory |
| 3.5 | **Perimeters, not infill, carry strength.** "The strength of a model is mostly defined by the number of perimeters (not the infill)" (Prusa). UltiMaker: two extra perimeters often add more than raising infill 20→30%. 80% infill cannot rescue a thin shell. The one quantitative paper measured modulus not strength, and repeats scattered more than the effect (1/2/3 walls: 626/720/804 MPa; three specimens at identical settings: 877, 720, 567 MPa), so take direction only. | Any load-bearing part | [4], [22], [17], [19], [18], [60] | C for direction; magnitudes weak |
| 3.6 | **Wall = whole number of line widths.** 0.4 mm nozzle, Prusa 0.45 mm line: 1/2/3/4 perimeters ≈ **0.45 / 0.90 / 1.35 / 1.80 mm**; with overlap, 2 perimeters at 0.2 mm layer = **0.86 mm**. Bambu line 0.42 mm, supported wall min 0.8 mm. A wall under one line is not printable and, per Prusa, "walls thinner than a single perimeter extrusion width will likely still be ignored" even with thin-wall detection; Xometry adds that features under 2× the road width usually fail (industrial). Perimeters = target wall ÷ line width, rounded up. A 1.2 mm CAD wall does not reliably become three 0.4 mm lines. | Desktop 0.4 mm | [1], [4], [61], [60], [13] | C |
| 3.7 | **Structural wall: ≥ 2 perimeters (~0.9 mm) minimum; 3-4 perimeters (1.35-1.80 mm at Prusa's 0.45 mm line, 1.26-1.68 mm at Bambu's 0.42 mm) for load-bearing or handled parts.** Bureaus quote bigger minimums: Forge 1 mm; Xometry supporting walls 1.2-1.5 mm and features under 2× road width fail; Stratasys min wall ≈ 4× slice thickness (0.25 mm slice → 1.00 mm by the 4× rule; its 2017 table lists 1.02 mm). Prusa profiles never use fewer than 2 perimeters. | Desktop (line-width basis) vs industrial (slice basis) | [4], [13], [60], [14], [9], [8] | D (basis differs; both stand by printer class) |
| 3.8 | Per-material wall, Bambu, 0.4 nozzle, 0.2 layer (min / recommended mm): PLA 0.8 / 1.6; PETG 1.0 / 1.6; ABS, ASA 1.0 / 2.0; PA-CF, TPU 1.2 / 2.0. | Bambu desktop | [13] | S (service bureau, no test basis) |
| 3.9 | Min standalone protrusion **2 mm**; pins < 5 mm diameter print as perimeters only (no infill) and are weak: add a base fillet or use a steel pin; Forge min pin 3 mm; holes > 1 mm stay round (Xometry); Forge min hole 0.5 mm. | Posts, pins, bosses | [13], [10], [14], [9] | D (printable at 3 mm vs weak under 5 mm) |
| 3.10 | **Ribs: as thick as the wall** in FDM (Stratasys: no need to thin; Rigid: match outer wall; Forge: match part thickness); min rib 1.5 mm (Xometry). Do not import "rib 60-80% of wall, height ≤ 3× wall": Fictiv states it for injection moulding (sink and cooling). | FDM | [7], [13], [14], [9], [21] | D (FDM sources agree with each other; Fictiv is another process) |
| 3.11 | Ribs and gussets help strongly in FEA of isotropic ABS: a boss without gussets deflects 4× and sees >2× stress; shelf with ribs 825 vs 1288 psi and 0.0345 vs 0.356 in deflection; three small ribs cut plate deflection ~10×, but only when connected to the supports (ribs perpendicular to the supports were far better). FEA is isotropic and printed Z is weaker, so add margin. | Stiffening a plate or boss | [21] | S (FEA) |
| 3.12 | **Ribs must lie in the layer plane**: a rib standing across layers acts as an extra layer boundary. | Any rib | [17] | S |
| 3.13 | Fillets: use the largest feasible (more strength); concentric fillets: outer radius = inner radius + wall; sharp internal corners and the layer "valleys" are stress concentrators. | Internal corners | [9], [7], [14], [10] | C |
| 3.14 | Cantilever root bending stress σ = 6FL/(b·h²) (nominal; ignores anisotropy and notches), so thickness h in the bending direction counts squared. Root fillet r = 0.5-1.0 h (vendor starting value). | Beams, arms, clips | [25], [23], [76] | S (radius); formula standard |
| 3.15 | Heat-set insert boss: wall ≥ **2.03 mm (0.080 in)** beyond the insert OD, else use a Helicoil-type. | Boss with insert | [8] | S |
| 3.16 | Layer height vs strength is not settled: thicker layers stronger in one study (PLA modulus 474/567/739 MPa at 0.12/0.20/0.28 mm) and per Forge; the literature is mixed. The 3.5 study's own scatter at identical settings (567-877 MPa) is larger than this layer-height effect, and its 0.28 mm value is 739 MPa in the table but 736 MPa in the text, so treat this as direction only. | Choosing layer height | [19], [14], [18] | D |
| 3.17 | Mitigations when orientation is forced: hotter printing, wider lines (0.6/0.8 mm), annealing, steel pin. The +81% Z gain with IR preheat is a research rig. | Fixed orientation | [16], [18] | S |

## 4. Tolerances and clearances

| ID | Rule | Applies when | Source | Tag |
|---|---|---|---|---|
| 4.1 | **Printed holes come out small.** Measured (CNC Kitchen, drill-bit gauge): **0.1 mm** under on a Prusa Mk2.5, Prusament PLA, 0.15 mm layers (2019); **0.25 mm** under on a CORE One L, PolySonic PLA (2026). Forum: 10 mm → 9.7 mm; 0.2-0.3 mm across three filaments; a 5.72 mm thread needed a 6 mm hole. Start with **+0.2 mm diameter** (range 0.1-0.3; use +0.3 mm on a newer machine like the CORE One L until calibrated), then calibrate a coupon per printer and material. Undersize grows as holes get smaller. | Desktop FDM, vertical holes | [28], [27], [34], [10] | D (0.1 vs 0.25 mm: printer, filament, year) / T |
| 4.2 | Causes (tester's list): shrinkage, polygon segmentation, how beads are laid down. Vertical holes shrink with nozzle squish (worse for small holes); horizontal holes droop at the top and go oval, which a scalar offset cannot fix. Droop on horizontal roofs and tolerance of purchased hardware are additional causes (this document's addition). | Any hole | [27], [10], [29], [32] | S (cause list is one tester's) / C for squish and oval |
| 4.3 | Critical holes: print undersized and drill/ream (Hubs, Forge, Stratasys "fractionally undersized"). | Bearing, press, precision | [10], [14], [7] | C |
| 4.4 | Compensation is **diametral**; the CAD radial offset is half. Calibrate holes and pegs separately; a 20 mm calibration does not transfer to a 3 mm or horizontal hole; **do not stack** CAD and slicer hole compensation; do not scale the whole part. | Applying a correction | [32] | S (T3, method only) |
| 4.5 | **OpenSCAD polygons are inscribed in the circle**, so facets shrink holes: inradius = r·cos(π/n). Defaults `$fa=12`, `$fs=2`, so small holes get few facets. A 10 mm bore at `$fn=12` → 9.659 mm effective (−0.341 mm); at `$fn=36` radial error 0.019 mm. To hit a nominal radius use r / cos(180°/n) (5.10 mm at n=48 → 5.1109 mm). At n=64 the radial loss is r·(1−cos 2.8125°) = 0.0012·r, 0.006 mm on a 5 mm radius (arithmetic here). | Every OpenSCAD hole | [51], [33] | C for "inscribed" and defaults; formulas re-computed (d) |
| 4.6 | **Moving-part clearance** (per side vs diametral is not stated by most sources): Prusa: accuracy "at least 0.2 mm", movable parts start at **≥ 0.3 mm**; MIT (Prusa): > 0.2 mm worked; Snapmaker (T4): pin/barrel 0.2-0.3 mm; Sovol (T4): 0.20-0.40 mm per side; Forge (industrial): min clearance **0.5 mm**, hinge **0.6 mm**; Stratasys (industrial): Z ≥ slice thickness, XY ≥ default extrusion width. Use **0.3 mm** on a calibrated desktop printer, **0.5 mm** if untested or service-printed. Whether these are per side or diametral is not stated by Prusa, MIT, Snapmaker or Forge (only Sovol says per side): read them as the gap between mating surfaces, and apply the 4.1 hole allowance on top only where a *hole* sets that gap (this document's reading, to be confirmed on a coupon). | Sliding or print-in-place parts | [1], [5], [24], [23], [14], [7] | D (0.2 vs 0.3 vs 0.5: machine class, calibration) |
| 4.7 | Press fit: minimum offset 0.1 mm plus a leading-edge chamfer. | Press fit | [14] | S |
| 4.8 | **Shrinkage per material: no usable percentage in the fetched pages.** Industrial service accounts for shrink itself; ASA contracts more on cooling than PLA/PETG (qualitative). Do not apply a global CAD scale; calibrate features. | Any | [8], [41], [32] | U |
| 4.9 | **Elephant foot:** the first layer is squished and wider. Fix in CAD with a 45° chamfer or radius on bed-contact edges (size not sourced). PrusaSlicer's compensation is typically ~0.2 mm for a 0.4 mm nozzle and is on by default in official Prusa profiles; an STL that already has a chamfer can be double-compensated; ASA can squish 4-5 layers (one comment). | Bed-contact edges | [10], [38] | S (chamfer: Hubs only; compensation: Prusa); size U |
| 4.10 | Printed threads (forum): external threads use the minimum major diameter, internal ones the maximum major diameter of the tolerance class. | Printed threads | [36] | S (T4) |
| 4.11 | Accuracy to expect: industrial ±0.25 mm or ±0.3% (Forge); ±0.010 in or ±0.002 in/in in Z (Xometry); desktop ≥ 0.2 mm (Prusa). | Tolerancing | [14], [9], [1] | D (machine class) |
| 4.12 | **Why measured fits differ from CAD:** inscribed facets (4.5), nozzle squish and bead shape (4.2), elephant foot (4.9), shrinkage (4.8), droop on horizontal roofs, tolerance of bought hardware. A slicer preview cannot show shrinkage, oval holes, elephant foot or fit: print a coupon on the real printer. | Any | [27], [29], [32] | C / S |
| 4.13 | The Industrial Maker's fit table (inserts −0.10 mm interference, 608 bearing +0.08 mm, rods +0.18 mm) has no test basis and contradicts the tested insert result: **do not use**. | Fit tables | [33], [27] | rejected |

## 5. Fasteners and threads

| ID | Rule | Applies when | Source | Tag |
|---|---|---|---|---|
| 5.1 | **Hex nut pocket** (ISO 4032: s max across flats / m max thickness / e min across corners, mm): M3 **5.50 / 2.40 / 6.01**; M4 **7.00 / 3.2 / 7.66**; M5 **8.00 / 4.7 / 8.79**; M6 **10.00 / 5.2 / 11.05**; M8 **13.00 / 6.80 / 14.38**; M10 16.00 / 8.40 / 17.77. Two secondary sources agree on every value. Style-2 (ISO 4033) nuts are thicker (M5 5.1, M6 5.7, M8 7.5): design to the nut you buy. | Nut trap | [68], [69] | C (secondary reproductions; ISO text not fetched) |
| 5.2 | **Pocket clearance:** no printed-pocket clearance table exists in the sources. Markforged (industrial Mark Two) leaves 0.05-0.08 mm per side from the *measured* nut (M5 measured 7.85 × 3.85 mm vs nominal 8 × 4). Desktop holes shrink 0.2-0.3 mm (4.1), so add about 0.2-0.3 mm to across-flats and test one pocket (derived, not a sourced number). Square nuts suit embedded pockets better; no fillet inside the cavity; the pocket must be accessible; the roof must bridge or be sacrificial (2.3) and tall enough that droop does not block the nut. | Desktop pocket | [37], [34], [31], [35] | D (0.05-0.08 industrial vs +0.2-0.3 desktop) / d |
| 5.3 | **Pocket depth and loading slot:** depth ≥ m max from 5.1 plus roof-droop margin. Sources show slot-loaded and pause-and-embed nuts but give no slot width or depth margin. | Nut traps | [35], [37] | U |
| 5.4 | **Bolt clearance holes** (ISO 273 fine / **medium** / coarse, mm): M3 3.2 / **3.4** / 3.6; M4 4.3 / **4.5** / 4.8; M5 5.3 / **5.5** / 5.8; M6 6.4 / **6.6** / 7.0; M8 8.4 / **9.0** / 10.0; M10 10.5 / 11.0 / 12.0. Values are for drilled metal parts. For desktop FDM take the medium series **+0.2 mm** (derived; test it) or print undersized and drill. The two sources are not independent. | Through-bolt holes | [70], [71], [27] | S for the ISO table; d for the FDM adjustment |
| 5.5 | **Socket-head counterbore** (ISO 4762 head dk / height k, mm): M3 **5.5 / 3.0**; M4 **7.0 / 4.0**; M5 **8.5 / 5.0**; M6 **10.0 / 6.0**; M8 **13.0 / 8.0**. Counterbore diameter = dk + hole allowance (4.1/5.4 logic), depth ≥ k. Whether dk is a maximum is not stated and no source gives a standard counterbore size. | Recessed heads | [72], [73] | C |
| 5.6 | **Heat-set insert hole (M3 in PLA, tested):** CAD hole **4.2 mm** (as-printed) gave ~90% of maximum pull-out (the maximum was ~**1400 N** at the smallest holes, so about 1260 N at 4.2 mm, arithmetic here); drilled holes show a strength cliff between 4.1 and 4.2 mm; a burr forms below ~4.0-4.1 mm. Size the hole so the insert "can just be pre-seated with a bit of resistance". Blind hole ~1 mm deeper than the insert; melt to ~90% depth then press; iron at print temperature +10-20 °C (PLA ~225, PETG ~245, ABS ~265 °C). | Heat-set M3 in PLA | [27], [29] | T (one tester, PLA only) |
| 5.7 | **Pull-out and torque (PLA, M3, 100% infill, Prusament, 0.15 mm layers):** Ruthex insert 181 kg, eBay insert 157 kg, cheap moulding insert 39 kg; direct-screwed M3 into a 2.7 mm hole **142 kg**; torque-out: inserts 3-4 Nm (bolt head sheared), direct-screwed PLA ~1 Nm. Conversions: 181 kg ≈ 1775 N and 142 kg ≈ 1393 N (arithmetic here), against ~1400 N in the 2026 test (5.6): different insert, printer, filament and infill, so expect ±25% between setups; the 2019 direct-screw pull-out is as high as the 2026 insert figure, which is why 5.8's "inserts stronger" is about torque, reuse and thread wear rather than pull-out. In ASA a shallow-knurled insert started to rotate. **No pull-out or torque numbers exist in the fetched sources for PETG, ABS or ASA.** | M3 in PLA | [28] | T / U (other materials) |
| 5.8 | Inserts, embedded nuts and lock nuts are stronger than printed or tapped threads; use cap/flanged screws and washers (Stratasys). Industrial: avoid printed threaded holes < 3.8 mm and posts < 2.0 mm; ACME with rounded roots/crests; dog point 0.8-1.0 mm. Formlabs (SLA/SLS): printed threads only ≥ M6 or 1/4"-20. Forge: FDM printed threads weak, not for repeated use. Forum: printed threads survive 3-4 screw changes; M3 possible for light use. | Choosing a fastening | [7], [8], [31], [14], [35] | D (≥ M6 functional vs 3.8 mm buildable; 3-4 cycles) |
| 5.9 | **Self-tapping into printed holes:** one number only, a 2.7 mm pilot for M3 (the tester's habit). No pilot-size or boss data from a screw maker. | M3 | [28] | S / U |
| 5.10 | Sculpteo's insert table (pull-out 477-1800 N, boss sizes) is **MJF PA12, not FDM**, and its wall formula does not match its own table: do not use for FDM. Its safety-factor advice (2-3 non-critical, 3-5+ structural) is generic. | Insert design | [30] | rejected for FDM |
| 5.11 | **Preload loss:** after 7 days an M6 bolt joint (washer 12/7.5 mm, 5.07 N·m, ±45° raster) lost **~3%** untightening torque in PLA and **~11.5%** in PETG; after UV-B PETG up to 21%. (The paper's PLA 3.3% recomputes to 3.0% and PETG to 11.4%.) Use a large washer; a metal compression limiter is a common rule but unsourced (the T4 page [62] only advises washers or load-spreading features). Clamp load vs layer direction: see 3.4. | Bolted printed clamps | [20], [62] | T (one rig) |

## 6. Clamps, snaps, hinges

| ID | Rule | Applies when | Source | Tag |
|---|---|---|---|---|
| 6.1 | **Split clamp on a round tube: no FDM source gives wall thickness, ear thickness, slot gap or bolt position.** The one design source (metal lens-cell FEA) says: a close fit cuts tilt, too tight causes stick-slip; a collet-style clamp (reliefs ~120° apart) stays round at zero clearance while the basic clamp goes egg-shaped; with 0.2% clearance the basic clamp makes two high-pressure points ~120° either side; longer engagement is better; check yield because clearance raises stress. Derived advice (not sourced): treat the legs as cantilevers (3.14); size the bore as tube OD plus the printed-hole allowance (4.1) so the unclamped bore is not tighter than the tube; ears flat; bolt axis in a layer plane; large washer. | Clamp on a tube | [75], [20] | S (metal, not printed) / U for dimensions |
| 6.2 | **Creep and relaxation make clamps and clips lose force.** PLA held at 2% strain: 43.5 → 36.8 MPa in 1 h (~15%), one study; PLA creeps at room temperature below Tg (1040 MPa creep modulus at 170 h, one specimen); most creep occurs in the first hours; PETG lost more bolt preload than PLA at 23 °C (5.11), which contradicts the vendor advice "switch from PLA to PETG to avoid relaxation". Reduce imposed strain and lengthen arms. | Sustained loaded features | [26], [25], [20], [23] | S / T |
| 6.3 | **Friction liners** (TPU/rubber) and slip torque: no data found. | Slip-critical clamps | none | U |
| 6.4 | **Snap-fit cantilever:** strain ε = 1.5·h·y / L² (h arm thickness, y undercut, L length); width only scales force; force ∝ h³. Allowable printed strain (one-time / repeated): **PLA 2.0 / 1.2%, PETG 3.5 / 2.2%, ABS-ASA 3.0 / 1.8%, PA 6.0 / 4.0%, PC 4.0 / 2.5%** (single source, no test basis; repeated ≈ 60% of one-time). Elongation at yield in printed Prusament specimens is a ceiling: PLA 2.9-3.2%, PETG 5.1%, ASA 3.4-3.8%. Worked: PLA 10 mm × 2 mm arm, 1 mm undercut = 3.0% (too much); 15 mm = 1.33%; 20 mm = 0.75%. L/t 8-10 (PLA), 5-8 (PETG), taper 100%→50% (Sovol, T4). Lead-in 25-35°; retention 45-60° removable; locks above ~73° (μ = 0.3). Print the arm flat; test three lengths for 20-30 cycles. | Printed snap arms | [76], [42], [43], [44], [23], [67] | S (strain table); arithmetic checked (d) |
| 6.5 | Snap clearance on non-locking faces: 0.2-0.3 mm (Lyramaker) or 0.20-0.40 mm per side (Sovol); consistent with 4.6. | Snaps | [76], [23] | S-class (two vendor blogs, no test basis; they agree with each other and with 4.6) |
| 6.6 | **Living hinge (FDM):** 0.4-0.6 mm thick, at least 2 layers; Nylon 12 for FDM; one example reached 25 cycles; "FDM materials can be used for a small number of cycles" (Stratasys). Orient so the hinge width, not length, builds layer by layer; one continuous strand across the hinge; anneal in hot water and flex. | Living hinge | [11], [7], [8] | C (few cycles) / S (thickness) |
| 6.7 | **Print-in-place hinge:** gap 0.2-0.3 mm (T4) vs ≥ 0.3 mm (Prusa) vs 0.5-0.6 mm (Forge); add a 45° chamfer at bottom edges because elephant foot closes the bottom gap; print the hinge flat. | PIP hinge | [24], [1], [14] | D (see 4.6) |

## 7. Materials and heat

ISO 75 heat deflection temperature (HDT), manufacturer datasheets ("typical" values, grade-specific):

| Material | HDT 0.45 MPa | HDT 1.8 MPa | Tg / Vicat | Source | Note |
|---|---|---|---|---|---|
| Prusament PLA | 55 °C | 55 °C | n/s | [42] | annealing not stated |
| Bambu PLA Basic | 57 °C | 54 °C | Tg 60 °C (DSC), Vicat 57 °C | [45] | specimens **annealed 55 °C, 8 h** |
| Prusament PETG | 68 °C | 68 °C | n/s | [43] | |
| Polymaker PolyLite PETG | 78 °C | 75 °C | Tg 81 °C (pairing inferred from scrambled PDF), Vicat 84 °C | [46] | |
| Prusament ASA | 93 °C | 86 °C | n/s | [44] | |
| Polymaker PolyLite ASA | 103 °C | 100 °C | Tg 98 °C, Vicat 105 °C | [47] | |

| ID | Rule | Applies when | Source | Tag |
|---|---|---|---|---|
| 7.1 | **Design to the datasheet HDT at 1.8 MPa for loaded parts, with margin.** CNC Kitchen's oven sag test (low load, rising temperature) gave: PLA gave at 60 °C and failed at 65; PETG 80/85; ASA softened at 110, failed at 120. Higher than the datasheets, probably because the load is low (this document's inference). | Warm service | [41], [42]-[47] | D (datasheet vs oven test: load) |
| 7.2 | **Next to a 50-70 °C object (e.g. an air-activated hand warmer):** PLA is out (HDT 54-57 °C, Tg 55-65 °C, and it creeps below Tg). PETG (HDT 68-78 °C; Prusament 68 °C) has no margin at 70 °C and relaxed more than PLA under bolt load: use only for light unloaded parts and stay ≥ 10-15 °C under the HDT (margin is this document's). ASA (HDT 86-103 °C across two makers) has margin and is the sourced commodity choice; ABS Tg is quoted 100-110 °C (tier 3-4) but no ABS HDT was fetched. PC has the highest Tg (147 °C, T4 only). Nylon: Tg 70-80 °C (T4, grade unspecified) and moisture lowers Tg and stiffness: not rigid by default. | Part within 50-70 °C | [42]-[47], [20], [26], [63], [65] | C for HDT/Tg ordering; margin d |
| 7.3 | PLA Tg is quoted 55, 55-60 and 60-65 °C by different sources (grade and method). Use the specific datasheet; design at the low end (55 °C). | Any PLA | [20], [19], [64], [65], [45] | D |
| 7.4 | Tg and HDT are **not creep limits**: a loaded part can creep below any headline number (PLA continued to creep at ~20 °C). HDT "should not be used to predict elevated-temperature endurance" unless conditions match. | Sustained load | [25], [26], [64] | C (all tier 3; [26] is an AI-assisted synthesis and [64] only its summary was extracted) |
| 7.5 | Annealing PLA raises heat resistance in tests (90 °C/2 h: lowest creep; 60 °C/5 h: 75% less deformation in one setup) but shrinks and warps parts: budget the allowance in the design or machine after; Bambu: "some prints may deform". The informal "Tg to 110 °C" claim (T4) conflates Tg with HDT. | PLA that must be warm | [25], [17], [45], [65] | S (each study); D (recipes) |
| 7.6 | **UV outdoors:** after 24 h UV-B (dose "equivalent to several months"), PLA −5.3% tensile and PETG −36% (clear unpigmented PETG; may be a pigment effect). ASA is the UV-resistant FDM option; Prusa: outdoor/hot parts in PC, ASA or PETG. UV resistance is not creep resistance. | Outdoors | [20], [9], [1], [25] | S (one lab test) |
| 7.7 | **Cold nights:** 130 cycles between −18 and 21 °C: no significant tensile/hardness loss for PLA, PETG, ASA; one ABS brand lost ~2.2 MPa; 98 days outdoors at −5 to 10 °C: no significant loss; frozen ABS fractured brittle without deformation. Cryogenic treatment cut PLA impact by up to 15.63% (abstract only, conditions unknown). **No source tests impact at low temperature and nothing covers PC or nylon**, so cold-clip toughness is unknown. | Outdoor / cold | [58], [59] | T (tensile only) / U |
| 7.8 | **Nylon moisture:** wet nylon has lower tensile strength and bending modulus, higher impact and elongation, and the part grows; conditioning takes 48 h humid or 2 weeks ambient; no sourced growth percentage. | Nylon parts | [63], [10] | S |
| 7.9 | Bambu A1 (bed max 100 °C) lists ABS, ASA, PC, PA and fibre-filled as "Not Recommended". Check the printer's enclosure and supported-material list before choosing ASA/ABS/PC. | Material vs printer | [55] | S |

## 8. Large flat parts and trays

| ID | Rule | Applies when | Source | Tag |
|---|---|---|---|---|
| 8.1 | **Bed size (spec "build volume", W×D×H):** Bambu **A1, X1C, P1S: 256 × 256 × 256 mm**. Current-generation: P2S 256³; H2D 325×320×325 single nozzle, 300×320×320 dual; X2D 256×256×260 main, 235.5 mm wide in dual mode. These are specs, not usable area: purge/wipe and AMS keep-outs are not sourced and dual-nozzle machines lose X width. Keep large parts a few mm inside the box (this document's margin) and verify in the slicer. | Bambu printers | [55], [56], [74], [57] | C (three spec sources) / U (usable area) |
| 8.2 | **Warping:** the base cools and contracts while the layers above are hot, so the base curls; worse in ABS than PLA (Hubs). Xometry: flat or broad parts and parts with uneven wall thickness "will be prone to significant deviations or warp" (stated for Nylon 12); Forge: thick geometry and variable-thickness walls risk deformation from shrinkage and stress. Stratasys: warp "is not common" on its heated-chamber machines, so "solid is fine" statements from Stratasys do not transfer to open desktop printers. | Large footprint | [10], [9], [14], [8] | C (direction; each source covers part of it) |
| 8.3 | Mitigate in CAD: 45° chamfer/radius on bed edges (1.8), uniform wall thickness, ribs on long thin sections ("may prevent warpage"), corner ears (1.11), problem regions toward the bed centre. | Large flats | [10], [9], [7], [21], [40] | C |
| 8.4 | **Thickness vs stiffness:** for a rectangular section I = b·h³/12 and cantilever deflection δ = F·L³/(3·E·I), so stiffness k = 3EI/L³ = E·b·h³/(4L³) (algebra from the two formulas): **doubling thickness = 8× stiffness**, doubling width = 2×, doubling length = 1/8. Apply with the anisotropy margin (3.1) and the wall rules (3.6). | Plates, beams, tray walls | [77], [78], [76] | d (the cubic relation is stated in words only on the snap-fit page [76]) |
| 8.5 | **Ribbing vs solid:** ribs and gussets are often more effective than a thicker wall in printed parts (6C); FEA plate: three ribs cut deflection ~10× (21); industrial Stratasys says solid can reduce build time because its machines print sparse fill and hollow-with-ribs needs support. On desktop printers with sparse infill, ribs cut volume and warp. Ribs must connect to the supported edges (3.11). | Large plate | [17], [21], [8], [14] | D (machine class) |
| 8.6 | A large flat top over low infill sags: use ≥ 3 top layers at 0.3 mm (9 at 0.1 mm); very high infill can bulge. | Big flat top | [4], [22] | S |
| 8.7 | Part larger than the bed: section and join with dovetail or tongue-and-groove. | > bed | [8], [14] | C |
| 8.8 | **Hole-pattern webs** (web width between holes in a perforated tray): no source. Use the wall minimum 3.7 as a floor per web (derived) and add ribs. | Perforated trays | none | U |

## 9. Time and material efficiency

| ID | Rule | Applies when | Source | Tag |
|---|---|---|---|---|
| 9.1 | **Walls first, infill second.** Extra perimeters add strength per gram; 20-40% infill is the usual strength/weight band (UltiMaker); 15% was "sufficient structurally" for a hand-tested hook (MIT); PLA modulus did not rise monotonically with infill (80% < 60%) in one study. UltiMaker table (assumes 2-3 walls): PLA 20-30%, PETG 25-40%, ABS 30-50%, PA 35-50%, CF 15-25% (no test basis). Lightning infill only for non-functional parts. | Any | [4], [22], [5], [19], [18] | C (walls over infill); table S |
| 9.2 | Per-mass properties barely change with infill because the shell does the work; 50% infill was less efficient than 20% or 100% in one study cited by a review. Compression through the thickness is the exception where infill carries load. | Any | [18], [17] | S |
| 9.3 | **Why designs go chunky:** a wall narrower than ~2 perimeters gets no infill; pins < 5 mm are perimeter-only; infill cannot rescue a weak boss or thin shell. So designers thicken walls and bosses instead of adding volume elsewhere. Remove material from low-stress regions rather than thinning the whole section; use ribs for stiffness. | Design review | [4], [10], [60], [17] | C (mechanics); framing is this document's synthesis |
| 9.4 | Print time is driven by material volume; ribs and gussets cut volume against solid; thicker layers cut time with a contested strength effect (3.16). | Cost review | [21], [14], [4], [19] | S |
| 9.5 | Splitting, reorienting and long cross-sections parallel to XY save cost and often improve strength. | Planning | [10], [9] | C |
| 9.6 | No sourced figure for time or grams saved per perimeter versus per +10% infill. | | none | U |

## 10. CAD process checks before printing

| ID | Rule | Applies when | Source | Tag |
|---|---|---|---|---|
| 10.1 | **Manifold:** a mesh with holes or internal geometry "will not be able to be sliced"; save versions before merging or cutting. Never put a `difference()` cutting face flush with a surface: overlap by a small epsilon (0.01-0.02 mm advised). Avoid common faces in the same plane. In OpenSCAD run F6 (full render) and watch the console for non-manifold warnings. | OpenSCAD | [1], [33], [54] | C (epsilon from two T3/T4 pages) |
| 10.2 | **Facets:** the printed circle may be a polygon: set `$fn` (or `$fa`/`$fs`) explicitly. Defaults `$fa=12`, `$fs=2`; the facet ceiling is ceil(360/$fa). Use a low `$fn` in preview and a high one in render via `$preview` (e.g. 16 vs 64); halving the minimum facet size can raise render time 16× (one blog). No global `$fn=200`. | OpenSCAD | [1], [51], [52], [53], [54] | C |
| 10.3 | Compensate holes in CAD or in the slicer, not both (4.4). STL has no units: check dimensions after import. | Hole fit | [32] | S |
| 10.4 | **Overhang analysis:** open the slicer preview (or its overhang highlight) and verify every surface is supported or within the limit (1.1/1.2). OpenSCAD has no overhang analysis. | Every part | [3] | S |
| 10.5 | **Minimum feature thickness:** nothing under one line (0.45 mm); structural walls per 3.7; pins ≥ 5 mm or reinforced (3.9); holes ≥ 1 mm to stay round. | Every part | [1], [4], [9], [10] | C |
| 10.6 | **Bounding box vs bed:** compute the bounding box in the print orientation and compare with the bed spec (8.1). | Every part | [55], [56], [74] | d (spec numbers sourced; the check itself is this document's) |
| 10.7 | **Mating-part interference:** assemble mating parts in one OpenSCAD file; `intersection()` of two bodies should be empty at the nominal clearance (4.6). No fetched source states this technique. | Assemblies | none | U |
| 10.8 | **Floating geometry and disconnected bodies:** a floating island is unprintable or falls off. No fetched source covers detection; check the slicer's object/island count. | Every part | none | U |
| 10.9 | **Section views:** use a modest cutaway in preview, not a huge cube ("can knacker your preview rendering if the camera viewpoint ends up inside the massive object"). | OpenSCAD preview | [54] | S |
| 10.10 | **Slicer validation:** confirm the slicer actually classified regions as bridges and that supports and the first layer behave; a preview cannot show shrinkage, oval holes, elephant foot, layer adhesion or hardware fit: print a coupon for every critical fit. | Every critical part | [3], [15], [32] | C |
| 10.11 | **Common AI/CAD mistakes**, each tied to a rule: round holes at default `$fn` (4.5); cutters flush with faces (10.1); walls not whole multiples of line width (3.6); fillets on bottom edges (2.1); vertical tabs/ears (3.3); sharp internal corners (3.13); bolt axis across layers (3.4); PLA near warm objects (7.2); no clearance on moving parts (4.6); nut pocket at nominal size with no allowance (5.2); no teardrop or bridge for horizontal holes (2.2). The list as a whole has **no source**; it assembles the sourced rules above. | Reviewing generated code | none | d |

## 11. Where evidence is thin (do not treat as settled)

- No source for: per-material shrinkage %, elephant-foot chamfer size, tall-part height:base ratio, split-clamp geometry (wall, ear, gap, bolt offset) and friction liners, nut-pocket slot width and depth margin, hole-web sizing, Bambu usable area, impact at low temperature, PC/nylon cold behaviour, PETG/ASA/ABS insert pull-out, snap-fit allowable strain from a test.
- Single-source and tier-4 numbers (tag S) are starting values to verify with a printed coupon.
- Fastener ISO tables are secondary reproductions; the ISO texts were not fetched and ISO 273's edition status was not verified.
- Search ran on two engines (single-wave coverage; see [report.md](report.md) when generated) and about 40% of attempted pages failed to fetch (403/404/JS), so absence of a topic here means "not found", not "does not exist".

---

# Pre-print review checklist

Run each line; any "no" blocks the print or needs a test coupon.

**A. Geometry and orientation**
- [ ] A1. Orientation fixed and the part sits inside the bed bounding box (10.6, 8.1).
- [ ] A2. Worst overhang ≤ 45° from vertical (≤ 55° only if tested on this printer and material); every downward edge is a 45° chamfer, not a fillet (1.1, 1.2, 2.1).
- [ ] A3. Horizontal holes are teardrop or hex; holes above cavities have a sacrificial membrane or sequential overhangs (2.2, 2.3).
- [ ] A4. Bridges ≤ 5 mm, or longer ones are sacrificial, split or tested (1.6).
- [ ] A5. Bed-contact edges chamfered; tall/small-footprint parts have a brim or base; large flats have ribs, corner ears and uniform walls (1.8, 1.9, 1.11, 8.3).
- [ ] A6. Every load-bearing tab, ear, hook, snap arm and rib lies in the layer plane; the bolt axis matches the load case (3.3, 3.4, 3.12).

**B. Strength**
- [ ] B1. Walls are whole multiples of line width; structural walls ≥ 3 perimeters (≥ 1.35 mm at 0.45 mm line); nothing under 0.45 mm (3.6, 3.7, 10.5).
- [ ] B2. Z strength assumed ≤ 50-60% of XY in every calculation (3.1); cantilever stress checked with 6FL/(b·h²) (3.14).
- [ ] B3. Fillets at internal corners and thin throats; rib thickness equals wall (3.10, 3.13).
- [ ] B4. Pins < 5 mm filleted at the base or replaced by steel (3.9); insert bosses ≥ 2 mm wall beyond insert OD (3.15).

**C. Fits and fasteners**
- [ ] C1. Printed holes +0.2 mm diameter (or drilled); facets compensated (`$fn` high or r / cos(180/n)); no double compensation (4.1, 4.4, 4.5).
- [ ] C2. Moving fits ≥ 0.3 mm (0.5 mm if untested); press fits ≥ 0.1 mm offset with chamfer (4.6, 4.7).
- [ ] C3. Nut pockets use ISO 4032 across-flats and thickness (5.1) plus allowance; accessible; roof bridgeable or sacrificial (5.2, 5.3).
- [ ] C4. Bolt holes use ISO 273 medium plus allowance; counterbores use dk/k (5.4, 5.5).
- [ ] C5. Heat-set M3 holes 4.2 mm CAD in PLA (~1260 N), depth insert + 1 mm; large washer; PETG joints expected to lose ~11% torque in a week (5.6, 5.11).

**D. Material and environment**
- [ ] D1. Service temperature ≤ HDT(1.8 MPa) minus margin; nothing PLA near 50-70 °C (7.1, 7.2).
- [ ] D2. Outdoor parts in ASA (or tested PETG); UV, cold and creep considered (7.6, 7.7, 6.2).

**E. CAD hygiene (OpenSCAD)**
- [ ] E1. Explicit `$fn`/`$fa`/`$fs`; F6 render; no flush cutters, coincident faces or zero-thickness sheets (10.1, 10.2).
- [ ] E2. Mating parts assembled in one file; `intersection()` empty (10.7).
- [ ] E3. Sliced: overhang/bridge preview clean, first layer correct, wall count as designed; coupon printed for every critical hole (10.4, 10.10).
