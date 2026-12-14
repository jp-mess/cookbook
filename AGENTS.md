# Agent conventions for this repo

## Push often

Multiple agents work this repo in parallel. Pull before you start work, and
commit + push after each completed change — don't batch edits locally or wait
for an explicit "push". When the remote has reshaped something you wrote
(renames, splits, rule reversals), accept the remote version as the new
baseline rather than re-asserting your old one.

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
