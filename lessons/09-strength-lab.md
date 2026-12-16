# Mission 09: Make it stronger

[Previous](08-gravity-and-supports.md) | [Home](../README.md) | [Next](10-fit-lab.md)

**Level:** Designer | **Hands-on:** 20-30 minutes, plus two prints/cooldown

**Your quest:** Run a fair test of wall loops without breaking anything.

## Gather your gear

Studio, one PLA spool, journal, and two identical small paper labels.
Your adult supervises handling and the gentle comparison.

## Predict

A printed part has outer walls and an inside pattern. If you add walls but keep
the shape the same, what might happen to material use and stiffness?

## Make a fair comparison

1. Create a **60 x 15 x 4 mm** cube primitive, flat on the plate.
2. Use the baseline profile, **15% infill**, one color, and no supports.
   Set **wall loops to 2**. Record the infill pattern and keep it unchanged.
3. Slice, record estimates, and save as `mission-09-strip-A.3mf`.
4. Save a copy as `mission-09-strip-B.3mf`; change **only wall loops to 4**.
   Slice again. Inspect Preview to see where extra wall paths appeared.
5. Record both estimates. Use the
   [checklist](../guides/print-checklist.md) for each print, on separate plates/jobs
   so global settings cannot accidentally make both versions the same.
6. After adult removal and cooldown, identify A and B with paper labels.
   Keep the same spool, geometry, orientation, and all other settings.

## Gentle comparison

With the adult, hold each strip in the same way, close over a tabletop, and
apply only a very small bend with your fingers. Stop at any whitening,
crack, sharp edge, or discomfort. **Do not try to snap the strips**, use weights,
or point them toward a face.

Record whether you can notice a difference. "I could not tell" is a valid result:
hand pressure is not a calibrated measurement, and thin solid top/bottom regions
can hide the effect of changing walls.

## What the evidence means

More walls can improve stiffness/strength in some designs, but material,
geometry, layer direction, and printing quality also matter. More infill is
not a magic fix. This classroom comparison is not a load rating.

## Badge check

Name the variable you changed and three variables you kept the same.
Explain why testing with different strip thicknesses would not isolate walls.

**Stretch, preview only:** Stand a copy on its narrow edge. Inspect the changed
layer direction and stability; do not assume it will be stronger.
