---
title: "Collaboration"
description: "Share a model and get suggestions back: host-authoritative link sharing and asynchronous fork-and-suggest review (not live co-editing)."
---

# Collaboration

Cadre lets you share a model and get suggestions back — without handing over your
file. Collaboration is asynchronous: one person owns the model, and everyone else
proposes changes the owner accepts or discards.

## What it is (and is not)

Collaboration in Cadre is **host-authoritative link sharing plus asynchronous
suggestions**. One person owns the model; others open it, fork a copy, and send
suggestions back.

It is **not** live, simultaneous, two-people-editing-one-model co-editing. Two
people do not type into the same model at once, and there is no shared live
session: nothing streams between people as they work. The pattern is "share a
link, get suggestions back," and the owner always stays in control of what lands.

## Share a link

A saved model gets a stable share link. Open it and you see the owner's latest
saved version — the real model in a browser, with no install and no account. One
link, for anyone you send it to.

## Fork, suggest, accept

1. A viewer **forks** the model into their own local copy.
2. They **edit** freely and **submit** a suggestion.
3. The suggestion lands in the owner's **[review inbox](review-inbox.md)** with a
   visual diff of what changed.
4. The owner **accepts or discards** it.

For a parametric part, a suggestion is a typed parameter change that applies as a
single, reversible history entry — the same path an
**[AI suggestion](ai-review.md)** takes.

The owner sees a waiting suggestion the next time they open the project. There is
no notification today, so agree out of band when a review matters.

## Working notes

Both of these are private to your own browser session and are not shared with
anyone:

- **Pinned notes** — double-click any surface to attach a note anchored to that
  point in 3D. Notes last for the session and are not saved with the project.
- **Named checkpoints** — save a snapshot during a working session to compare
  against and return to, with a thumbnail. Snapshots last for the browser
  session, and restoring one replaces the current scene.

## Why this shape

The suggestion inbox keeps every change reviewable and reversible, and
host-authority means your model is never edited out from under you. Human review
and AI review share one pipeline, so feedback from a person and feedback from the
reviewer are handled with the same care.
