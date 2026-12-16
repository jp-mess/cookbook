# Agent conventions for this repo

## The website is the cookbook; the logbook is read-only scratch

`cookbook/` (the website) is the official cookbook — the place for recipes,
R&D, and references. Every new recipe, change, note, and finding goes into its
pages (and `cookbook/index.html`).

`logbook-readonly-scratch/` is the old logbook, kept as **read-only scratch**.
Don't edit, add, rename, or delete anything in it. Read it for history and
background when that helps, but never treat it as the source of truth, and
never write findings back into it — they go on the website page.

## Push often

Multiple agents work this repo in parallel. Pull before you start work, and
commit + push after each completed change — don't batch edits locally or wait
for an explicit "push". When the remote has reshaped something you wrote
(renames, splits, rule reversals), accept the remote version as the new
baseline rather than re-asserting your old one.

## bootload.py

`bootload.py` builds the database from `raw/` and the read-only scratch
recipes. Since the scratch no longer changes, it no longer gates pushes; run it
only if you change `raw/` or the loader itself.

## No meta-commentary on the website

Website recipe pages never comment on the state of the scratch logbook or on
how the page was made. No "the logbook has notes but no written steps; this method is
assembled from them", no "not yet recorded in the logbook", no "this is a
basic method", no inline "time/temperature not yet recorded" markers. The
reader gets the recipe, not the editorial process. If a detail isn't
recorded, write the step without it (vibes). The `todo` CSS class is retired
— don't reintroduce it.

## No serving sizes, no amount apologies

Do not add "serves N" lines or "amounts not yet recorded" notes (or variants:
"filling amounts not yet recorded", "wrap amounts not yet recorded", etc.) to
recipe pages or recipe JSONs.

**If amounts aren't specified, it's vibes.** Write the recipe without amounts
and without apologizing for their absence. Only include quantities that were
actually recorded — a source cookbook's amounts, or amounts the user dictated.

This applies to `cookbook/` website pages (bylines, ingredient lists, method
steps, tips).

(Removed across the whole site 2026-12-14; don't reintroduce them.)
