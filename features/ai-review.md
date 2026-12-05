---
title: "AI review"
description: "AI manufacturability review grounded in the kernel's measured geometry (thin walls, overhangs, enclosed voids) with concrete parameter fixes."
---

# AI review

Cadre's AI reviewer reads your actual model — the geometry the kernel holds, not
a screenshot — and flags the things that ruin a print, grounding the measurable
ones in a checkable number and proposing a concrete fix.

## Manufacturability flags

The reviewer surfaces issues as clickable markers that frame the problem in the
viewport:

- **Thin walls** — a wall too thin to survive the process.
- **Steep overhangs** — surfaces that will sag or need support in FDM.
- **Sharp internal corners** — stress risers and hard-to-machine features.
- **Small features** — details below what the process can hold.
- **Enclosed voids** — sealed internal cavities that would trap uncured resin or
  unfused powder and cannot drain.
- **Non-watertight solids** — non-manifold geometry that will not print cleanly.

Thin walls, overhangs and non-watertight solids cite a kernel
measurement and carry a threshold you can check. An enclosed void is raised only
when the kernel has actually counted a sealed cavity — it reports the fact rather
than a number. Sharp corners and small features are the reviewer's judgment call
and carry no measurement.

## Grounded in measured geometry

A flag of a measured kind must cite the kernel's own measured value. If the
measurement does not support the flag, the flag is dropped before it reaches you.

So a thin-wall flag reads "wall 0.42 mm, threshold 0.80 mm" — a number you can
check against a caliper — not a vague "looks thin." See
**[Methodology](../methodology.md)** for how to verify this yourself.

## Parameter fixes

For a part you modeled in Cadre, the reviewer proposes the fix as a typed
parameter change shown as `old → new` (for example, "wall 0.8 → 2.1 mm"). Accept
it and it applies as a single reversible edit through the
**[review inbox](review-inbox.md)**. For an imported mesh with no feature tree,
you still get the measured flag and the number to fix by hand.

## Verified fixes

Accepting a fix is not the end of the loop. For a flag backed by a measurement —
thin wall, overhang, watertightness — Cadre re-measures that exact condition
after the change lands and stamps the outcome on the flag: *Verified fixed*,
*Improved*, *No measured change*, or *Moved the wrong way*, with the before and
after values shown against the threshold they were judged against. Editing the
flagged feature yourself earns the same verdict as accepting a suggestion.

This is what separates a fix from a claim of a fix: you are not asked to trust
that the change worked, you are shown the new measurement. Where the underlying
measurement is sampled rather than exhaustive, the verdict says so.

Run the review a second time and each flag is tagged against the previous run —
resolved, still present, or new — so a follow-up review reads as a diff rather
than a fresh list.

## Process presets

Choose a material and process — FDM, SLA, machined, or sheet metal — and the
part is judged the way you actually intend to make it: a wall flagged as thin on
a machined part may not be flagged on a resin print. The measurement does not
change — a wall is the same thickness whoever makes it — but the bar it is held
to moves with the process, and a check that has no meaning for a process is not
applied at all. An overhang angle is not a way a milled part fails, so a milled
part is not judged on one.

## Honest scope

The reviewer explains, prioritizes, and suggests. Detection and grounding are
the kernel's; the AI turns measured numbers into plain-language flags and
suggestions. It is not a generate-a-part-from-text tool, and it never edits your
model on its own — it proposes, you accept. You choose when to run it, and can
turn it off entirely.

It is also not a sign-off. Automated checks miss things and can raise false
positives; verify anything critical before you commit it to manufacture.
