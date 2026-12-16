# Mission 08: Defeat the gravity monster

[Previous](07-two-color-design.md) | [Home](../README.md) | [Next](09-strength-lab.md)

**Level:** Designer | **Hands-on:** 25-30 minutes, plus print/cooldown

**Your quest:** Use orientation to avoid unnecessary support.

## Gather your gear

CAD, Studio, one PLA color, and a ruler. Use the design skills from Mission 06.

## Make an arch

1. In CAD, create a solid Box **30 x 10 x 20 mm** on the workplane.
2. Create a Hole Box **14 x 12 x 12 mm**. Center it across the 30 mm width
   and the 10 mm depth, with its bottom on the workplane.
3. Group the solid and hole. You should have two **8 mm-wide legs** joined
   by an **8 mm-tall roof**. The cutout goes all the way through the depth.
4. Export the arch as STL and import it into a fresh Studio project.
   Check its dimensions and use the one-color baseline.

## Two possible printing plans

1. Keep the arch standing on its two feet. With supports off, slice and inspect
   the first layer of the roof. It spans a **14 mm gap**: that is a bridge.
   Preview only; do not send yet.
2. On a copy or separate plate, enable automatic supports and slice again.
   Inspect whether the slicer actually adds support. It may decide this short
   bridge can print without it; do not claim support appeared if it did not.
3. Return to the original geometry. Use **Lay on Face** to place one broad,
   flat arch-shaped front/back face on the plate. The printed height should
   now be **10 mm**.
4. Turn supports off and slice again. Inspect the whole layer stack.
   The arch-shaped outline now grows straight up from the plate, with no roof
   being drawn across open air.
5. Compare time, material, and support needs for these orientations.
6. Save the flat, support-free version as `mission-08-flat-arch-v1.3mf`.
   Use the [checklist](../guides/print-checklist.md) and print with adult approval.

## Observe

After adult removal and cooldown, stand the arch on its feet on your desk.
The object has the same shape even though it was printed lying down.
Do not use it to hold anything valuable or heavy.

Supports can help difficult geometry but add cleanup and waste. This mission
does not require support removal or tools.

## Badge check

Point to a bridge in Preview and explain how rotating the same object removed
the printing challenge.
