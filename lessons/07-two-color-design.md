# Mission 07: Give your design two colors

[Previous](06-design-a-tag.md) | [Home](../README.md) | [Next](08-gravity-and-supports.md)

**Level:** Designer | **Hands-on:** 20-30 minutes, plus print/cooldown

**Your quest:** Make the raised letters on your desk tag a second color.

## Gather your gear

Your Mission 06 tag model, two compatible PLA colors, and your slot map from
Mission 05.

## Predict

Your base ends at 3 mm; your letters extend above it. Could putting the second
color only in the upper part use fewer changes than a vertical two-color stripe?

## Make

1. Open the saved tag project and save a new version. Confirm the tag still
   has a 3 mm base and 1 mm raised letters.
2. Add the second correct PLA project filament, as in Mission 05.
3. Assign the tag to the base color. Open Color Painting and choose the
   second filament.
4. Use **height-range painting**, where available, to color the model above
   the base's top at **Z = 3 mm**. This colors the raised letters together.
   Alternatively, carefully paint all exposed letter faces with the
   face/fill tool, including their sides.
5. Slice. Move through the layer stack: the broad base should use the first
   color; the raised lettering should use the second. Inspect the transition
   near 3 mm, not just the rendered model.
6. If base layers use the second color or the letters remain the first color,
   undo the painting and adjust the range/selection. Do not print until
   Preview matches the intent.
7. Compare this slice's time and material with a fresh one-color slice of the
   same tag. Record any reported flushing/tower use separately when available.
8. Save `mission-07-two-color-tag-v1.3mf`. Complete the
   [checklist](../guides/print-checklist.md); the adult checks both physical AMS
   mappings, then supervises the print.

## Observe

After adult removal and cooldown, inspect the letter edges and color change.
Can you read the tag more easily? Did your color choices provide enough contrast?

Keep flushing and prime-tower defaults. A small project can still spend a
noticeable amount of material on changes.

## Badge check

Show someone your CAD geometry, your color assignment, and your physical AMS
slot map. Explain why an STL alone is not the complete two-color project.

**Stretch, preview only:** Rotate a copy upright, place it on the plate, and
compare color changes. Do not print the less-stable upright tag.
