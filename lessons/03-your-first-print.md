# Mission 03: Your first print

[Previous](02-ready-for-launch.md) | [Home](../README.md) | [Next](04-slicer-detective.md)

**Level:** Explorer | **Hands-on:** 20 minutes, plus print/cooldown

**Your quest:** Print a small cube, then compare its real size with your plan.

## Gather your gear

A ready printer from Mission 02, one PLA color, ruler, and
[print checklist](../guides/print-checklist.md).

## Predict

Draw a **20 x 20 x 10 mm** block. Which dimension is its height?
How many 0.20 mm layers would make 10 mm in a simplified model?
Your estimate is 50; the real slicer may use a different first-layer height.

## Make

1. In a new Bambu Studio project, add a cube primitive from the build plate's
   context menu (usually **Add primitive -> Cube**).
2. Select Scale/Size. Unlock uniform scaling so you can set **X = 20,
   Y = 20, Z = 10 mm** independently. Put its flat bottom on the plate.
3. Confirm the adult-approved P1S/nozzle/plate/PLA profiles.
   With a 0.4 mm nozzle, choose the matching **0.20 mm Standard** process.
   Leave other preset settings alone; supports should not be needed.
4. Slice the plate. In Preview, move the layer slider from bottom to top.
   Find the first layer, outside walls, inside pattern, and solid top.
5. Record the time and filament estimate. Save as `mission-03-block-v1.3mf`
   in a folder your adult chooses.
6. Complete the checklist together. In the send dialog, the adult checks the
   target printer and maps the project PLA to the correct physical AMS slot.
7. The adult starts the print. Watch the first layer without reaching in.
   If lines drag around or the block comes loose, ask the adult to stop.
8. After printing and cooldown, the adult removes the block. Measure it with
   the ruler. Keep it for later comparisons.

## Observe

Can you see layers on the sides? Does the top look different from the bottom?
Record measured X, Y, and Z. A ruler cannot reliably show tiny fractions of a
millimeter; do not call a small unreadable difference a printer fault.

## Badge check

Point to the model, the sliced preview, and the finished object. Explain how
they differ.

**Try next, without printing:** Double only X. Predict the new shape and preview it.
