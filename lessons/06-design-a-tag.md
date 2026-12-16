# Mission 06: Design a secret-identity tag

[Previous](05-ams-color-crew.md) | [Home](../README.md) | [Next](07-two-color-design.md)

**Level:** Builder | **Hands-on:** 25-30 minutes, plus print/cooldown

**Your quest:** Turn a sketch into your own measured CAD design.

## Gather your gear

Paper, a ruler, and an adult-approved CAD workspace such as Tinkercad.
Your adult arranges parent-approved or classroom access; never fake an age.
Use a nickname such as **NOVA**, not a full name, school, or address.

## Sketch first

Design a flat desk tag with a **60 x 25 x 3 mm** base and chunky raised letters.
Draw a top view and side view. Mark the dimensions in millimeters.
This is a desk label, not a wearable or a safety tag.

## Build in CAD

1. Start a new design in millimeters. Drop a solid Box onto the workplane.
2. Set its length to **60 mm**, width to **25 mm**, and height to **3 mm**.
3. Place a new workplane on the top face of the base.
4. Add a solid Text shape. Enter a short nickname and set the text's extrusion
   height to **1 mm**.
5. Resize the text to fit within about **50 x 15 mm**. Use a chunky font and
   avoid very thin strokes. Shorten the nickname if necessary.
6. Use a top view to center the text over the base. From the side, check that
   the letters start at the base's top surface and end at **Z = 4 mm**.
   No floating letters!
7. Restore the normal workplane. Keep an editable copy of the design.
8. Select the base and letters, group them into one solid design, and export
   the selection as **STL**. An adult helps with downloads and filenames.

## From design to print

Import the STL into a fresh Studio project. Check that the base still measures
60 x 25 mm and the total height is 4 mm. STL imports do not replace the need to
choose the right printer, plate, nozzle, and filament settings.

Put the flat base down. Use one PLA color and the baseline process; slice and
check that the letters join the base without supports.
Save as `mission-06-tag-v1.3mf`, then use the
[print checklist](../guides/print-checklist.md).

## Observe and earn your badge

After adult removal and cooldown, read the letters from arm's length.
If they are hard to read, sketch a version with fewer or thicker letters.

Explain: CAD makes **geometry**; the slicer makes the **printing plan**.
Save the CAD design and STL for Mission 07.
