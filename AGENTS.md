# Agent conventions for this repo

## Push often

Multiple agents work this repo in parallel. Pull before you start work, and
commit + push after each completed change — don't batch edits locally or wait
for an explicit "push". When the remote has reshaped something you wrote
(renames, splits, rule reversals), accept the remote version as the new
baseline rather than re-asserting your old one.

## Run bootload.py before pushing

Every recipe ingredient must exist as a canonical line in `raw/ingredients/`.
Before pushing, run `python3 bootload.py` and confirm every recipe verifies
(`✓ N/N recipe(s) verified successfully!`). If a recipe uses a new ingredient,
append it to the fitting `raw/ingredients/*.txt` file in the same commit —
next to its family (e.g. frisee beside endives/escarole), not just anywhere.

## No meta-commentary on the website

Website recipe pages never comment on the state of the logbook or on how the
page was made. No "the logbook has notes but no written steps; this method is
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

This applies to:
- `cookbook/` website pages (bylines, ingredient lists, method steps, tips)
- `logbook/recipes/*.json`

(Removed across the whole site 2026-12-14; don't reintroduce them.)
