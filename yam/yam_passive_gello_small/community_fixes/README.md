# Community fit improvements for the passive small YAM GELLO

This folder contains optional replacement and add-on parts developed while
building the passive small YAM GELLO.  They are **not** drop-in replacements
for every YAM variant: use them only with `yam_passive_gello_small` and test
fit one part at a time on your own printer.

## Files

| File | Purpose |
| --- | --- |
| `L1_corrected_v2.stl` | Alternative L1.  It preserves the original first-layer outline and holes, while removing the interfering portion of the second disc on the rectangular-arm side. |
| `xl330_back_horn_2.9mm.stl` | Thin (2.9 mm) XL/XC-330 back-horn / auxiliary-disc part.  It uses the 16 mm outer diameter and four-hole, 12 mm bolt-circle layout of the compatible servo. |
| `base_servo_bracket_suspended_v2.stl` | Suspended base-to-servo bracket.  The central cable pass-through is open; it attaches to the servo rear-case mounting holes rather than relying on the horn for load transfer. |
| `l2_leveling_support.stl` | Four-pin L2 leveling support for the base's central bosses.  It targets a 50 mm global Z height for the bottom of a horizontal L2. |

## Printing and assembly notes

- Print the XL/XC-330 back horn flat, using PETG, PA, or PA-CF with 5--6
  walls and 100% infill.  Print and test one before printing the full set.
- The base bracket has four 2.2 mm M2 through holes for the servo rear case
  and eight 2.4 mm side holes with M2 nut pockets for the base.  Verify screw
  length against the printed wall thickness before assembly.
- The L2 support uses 7.5 mm locating pins for nominal 8 mm base holes.  If
  your printer produces undersized holes, adjust the fit by reaming the holes
  or scaling only after a test print.
- OEM CAD reference files are deliberately not included in this contribution.

These are community-provided mechanical files.  Please report fit results,
printer/material settings, and any interference observations in the pull
request discussion so the models can be improved further.
