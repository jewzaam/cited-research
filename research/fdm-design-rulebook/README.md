# FDM design rulebook and pre-print checklist

Last revised: 2026-11-29

A numbered, cited rulebook for modelling FDM parts in parametric CAD (OpenSCAD) so they print, hold and fit without rework: orientation and overhangs, support avoidance, anisotropy and strength, tolerances, fasteners, clamps/snaps/hinges, materials and heat, large flat parts, efficiency, and CAD checks. Every rule carries a condition, a source number and a support tag (corroborated, tested, single-source, disputed, derived, or unsourced gap). Where sources disagree, both are shown with the printer class or material under which each holds.

**Read first:** [rulebook.md](rulebook.md) (rules 1.1-10.11 and the pre-print checklist). Sources: [citations.md](citations.md). Verbatim extractions: [references/](references/). Audits: [audit/](audit/).

## The ten numbers to design with

| Topic | Design value | Rule | Strength of evidence |
|---|---|---|---|
| Overhang | 45° from vertical (55° only if tested on your printer, PLA) | 1.1, 1.2 | 45° corroborated, angle reference assumed; 55-75° are tested/vendor claims by printer |
| Bridge | ≤ 5 mm for a clean underside; 20 mm PLA only after a test | 1.6 | Disputed by quality target |
| Wall | Whole multiples of line width (0.45 mm on 0.4 nozzle); structural 3-4 perimeters (1.35-1.80 mm) | 3.6, 3.7 | Corroborated for line-width basis; bureaus quote 1.0-1.5 mm minimums |
| Z strength | Assume 50-60% of XY | 3.1 | Derived from ABS/PLA pairs; one study found 87% |
| Rib | Same thickness as the wall in FDM (not injection-moulding 60-80%) | 3.10 | FDM sources agree |
| Hole | +0.2 mm diameter (0.1-0.3), then calibrate; `$fn` high or r / cos(180/n) | 4.1, 4.5 | Tested on two printers; disputed range |
| Moving clearance | 0.3 mm calibrated desktop, 0.5 mm untested or service | 4.6 | Disputed by machine class |
| M3 heat-set insert | 4.2 mm CAD hole in PLA, ~90% of a ~1400 N maximum (~1260 N) pull-out | 5.6 | One tester, PLA only |
| Near a 50-70 °C object | PLA out; PETG marginal (HDT 68-78 °C); ASA/ABS (HDT 86-103 °C) | 7.2 | Datasheets (ISO 75) |
| Bed | Bambu A1/X1C/P1S 256³ mm (spec, not usable area) | 8.1 | Manufacturer specs |

## Quick decision flow

1. Fix the print orientation: load path in the layer plane, worst overhang ≤ 45°, bed edges chamfered (§1, §2).
2. Size walls and ribs in line-width multiples; keep thickness cubed in mind for stiffness (§3, 8.4).
3. Add hole allowances and nut/bolt/counterbore sizes from the tables (§4, §5); print a coupon.
4. Check the temperature against HDT, not Tg (§7).
5. Run the checklist at the end of [rulebook.md](rulebook.md).

## What is not known (do not rely on)

No sourced numbers were found for per-material shrinkage, elephant-foot chamfer size, tall-part height:footprint ratio, split-clamp geometry and friction liners, nut-pocket slot width, perforated-tray web size, Bambu usable print area, impact toughness at low temperature (and nothing on PC/nylon cold), and insert pull-out in PETG/ASA/ABS. See rulebook §11.

## Method and limits

Two search engines ran (single-wave coverage); about 40% of attempted pages failed (403/404/JavaScript-only). Fetching used a local shim because the skill's host fetch service is sandbox-only. Research agents extracted from fetched text only; a citation audit and a consistency review are in [audit/](audit/). Fastener standard tables (ISO 4032, 273, 4762) are secondary reproductions.
