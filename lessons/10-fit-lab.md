# Mission 10: Make parts fit

[Previous](09-strength-lab.md) | [Home](../README.md) | [Next](11-print-rescue.md)

**Level:** Hero | **Hands-on:** 25-30 minutes, plus print/cooldown

**Your quest:** Find a useful clearance instead of expecting exact-size parts
to fit perfectly.

## Gather your gear

CAD, Studio, PLA, ruler, and journal. Calipers are optional.
These small samples stay away from younger children and pets.

## Predict

Would a 10 mm peg fit easily into a nominal 10 mm printed hole?
Real prints have small variations. Designers leave deliberate space.

## Design a fit coupon

1. In CAD, create a base Box **60 x 20 x 4 mm**.
2. Add three **cylindrical Hole** shapes, with diameters **10.0, 10.4,
   and 10.8 mm**. Make each hole 6 mm tall and extend it through both faces
   of the 4 mm base.
3. Place their centers along the 60 mm direction at **12, 30, and 48 mm**,
   all centered across the 20 mm width. Group the base and holes.
4. Keep a drawing that labels the holes from smallest to largest.
5. Separately, create a solid cylinder **10 mm in diameter and 10 mm high**.
   Keep it separate from the coupon.
6. Use the same cylinder side-count/resolution for the peg and holes. Use a
   reasonably smooth setting; do not compare a triangle-like hole with a round peg.
7. Export the coupon and peg as separate STLs. Import both into Studio,
   arrange them apart, and put the coupon flat and peg upright on its end.
8. Use the baseline, one color, no supports. Slice and confirm all three
   holes remain open and the parts do not overlap.
9. Save `mission-10-fit-coupon-v1.3mf`. Follow the
   [checklist](../guides/print-checklist.md), then print with adult approval.

## Test after cooldown and adult removal

Try the peg gently in each hole. Never force it, hammer it, or use a tool.
If it sticks, ask the adult and stop that test.

| Hole diameter | Diametral clearance vs. 10 mm peg | Result: won't enter / snug / loose |
| --- | --- | --- |
| 10.0 mm | 0.0 mm | |
| 10.4 mm | 0.4 mm | |
| 10.8 mm | 0.8 mm | |

Diametral clearance is the difference between the two diameters. The nominal
gap on **each side** is half that: 0.4 mm diametral means 0.2 mm per side.

## Badge check

Choose a hole for a removable peg and explain your evidence. Your result applies
to this setup and orientation; it is not a universal clearance for every printer.
