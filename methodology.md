---
title: "Methodology"
description: "Why Cadre's outputs are trustworthy, and how you can verify each claim yourself, from measured volume to geometry-grounded AI flags."
---

# Methodology — trust, and how to check it

Cadre makes a small number of concrete claims. Each one is verifiable by you,
without taking our word for it. This page gives the claim and the check.

## Claim: measurements come from the geometry, not a guess

Volume, surface area, and bounding dimensions are computed from the model
itself.

**Check it.** Build a 10 mm cube. The Property panel reports a volume of
1000 mm³ and a surface area of 600 mm². Scale or combine shapes and the numbers
track the geometry.

## Claim: AI flags are grounded in measured values

An AI manufacturability flag of a measured kind — thin wall, overhang, enclosed
void, non-watertight solid — must cite the kernel's own measured number. A flag
the measurement does not support is dropped before you see it.

**Check it.** Open a review and read any measured flag: it states the value and
the threshold (for example, "wall 0.42 mm, threshold 0.80 mm" for FDM). Export
the review as JSON and confirm each flag carries its number.

## Claim: an accepted fix is one reversible change

For a part with a feature tree, an accepted parameter suggestion applies as one
typed edit (`old → new`) and one history entry.

**Check it.** Accept a suggestion, read the one-line history entry it created,
then undo it and watch the model revert.

## Claim: a fix is verified, not asserted

When a measured flag is fixed — by accepting the suggestion or by editing the
flagged feature yourself — the flagged condition is measured again on the changed
part, and the flag reports the outcome against the threshold it was judged
against rather than simply disappearing.

**Check it.** Take a flag that names a measured value, apply the fix, and read the
flag again: it now carries a verdict and both numbers, before and after. Fixes
that only partly close the gap are reported as improved rather than fixed, and a
change that made the measurement worse says so.

## Claim: exports match the model

A mesh export (STL, OBJ, 3MF, GLB) comes from the same geometry the kernel
measured; volume and surface area match within the format's mesh representation.
A STEP export goes further: for the geometry Cadre authored — primitives,
transforms, and their boolean combinations — it carries exact analytic surfaces,
so a cylinder opened in another CAD tool arrives as a true cylinder of that
radius, with volume and area matching. A curved surface that cannot be carried
analytically exports as a faithful mesh in the same file.

**Check it (mesh).** Export to STL or OBJ, re-import, and compare the
measurements. Either file comes back the way it left: an STL is written Z-up for
slicers and read back Z-up, and an OBJ is written and read Y-up. Volume, surface
area and bounding dimensions match.

**Check it (STEP).** Bore a hole through a box, export to STEP, and open the file in a CAD tool that reads STEP (FreeCAD, Fusion, Onshape) — Cadre itself imports meshes, so the round-trip is checked in the receiving tool:
the bore returns as a true cylindrical face, volume matching.

## What we deliberately do not claim

- Wall thickness is sampled, not analytically perfect: on a dense mesh it is
  measured from a capped, evenly-strided set of surface points rather than every
  one, so a thin patch smaller than that spacing can be missed. Overhang angle
  and area are measured on every triangle, and edges, shells and sealed cavities
  are counted exhaustively. All of them are measured, not estimated on screen.
- Two kinds of flag carry no measured number: a sharp internal corner and a
  small feature are read from the shape by the reviewer, not measured by the
  kernel, so they are never given a value, a threshold, or a verdict. The
  absence of a number is the signal.
- Collaboration is link sharing and asynchronous suggestions, not live
  simultaneous co-editing, and there is no live session surface today. See
  **[Collaboration](features/collaboration.md)**.
