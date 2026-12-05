---
title: "Trust and data"
description: "No install, offline-capable, local-first, and open formats in and out. How Cadre keeps your models yours."
---

# Trust & data

## No install, any modern browser

Cadre is a web application. There is nothing to download or update: open the page
and model. It runs on current desktop browsers with WebAssembly support.

## Offline-capable

The editor works fully offline. Modeling, boolean operations, measurement,
import, and export all run locally in your browser with no network connection.
The app installs as a Progressive Web App and caches itself for offline use.

Features that inherently need a network — accounts, cloud save,
collaboration, and AI review — are the only ones that require connectivity. When
no cloud backend is configured, those surfaces are simply absent, and everything
else still works.

## Local-first, your model stays yours

Your work autosaves locally in your browser and restores when you reopen the tab.
Cadre does not require an account to model, measure, or export. When you are
signed in, Cadre also autosaves your open project to your private cloud workspace
so you never lose work; signed out, nothing about your model leaves your machine
unless you deliberately share it.

- **Your model is private to you.** Signed in, your open project is autosaved
  to your own cloud workspace, and the first save creates an unlisted link to
  it. Anyone who has that link can open the latest saved version without an
  account. Cadre also sends usage statistics and error reports to keep
  the service reliable — anonymous when you are signed out, tied to your account
  when you are signed in. These never include your model geometry. In the EU, EEA
  and UK nothing is collected until you say yes; elsewhere it is on by default and
  can be turned off on request — see the privacy policy.
- **Your files are open formats.** What you import and export are standard files
  you can open in other tools, so your geometry is never locked inside Cadre.

## Formats & interop

| Direction | Formats |
|---|---|
| **Import** | STL (binary and ASCII), OBJ — auto-welded, with a report of open and non-manifold edges |
| **Export** | STL, OBJ, STEP (analytic surfaces), 3MF, glTF/GLB |
| **Share**  | A review link, and a structured JSON export of any review for downstream tools |

STL, OBJ, 3MF, and glTF/GLB are triangle meshes. STEP export additionally carries
true curved surfaces for the shapes that support them, so a cylinder exports as a
cylinder rather than a facet approximation. See
**[Export & interop](features/export-interop.md)** for what each format
preserves.

## Data ownership, as a principle

You own your models. Cadre is a place to make and review them, not a vault that
holds them hostage: every model can leave as an open file. Signed out, nothing
about your model leaves your machine unless you deliberately share it; signed in,
it is autosaved to your own private cloud workspace and nowhere else.
