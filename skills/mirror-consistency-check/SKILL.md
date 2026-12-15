---
name: mirror-consistency-check
description: Verify that a mirrored, migrated, republished, or reimplemented page, dashboard, document, or dataset actually matches its source. Use whenever someone says a copy should be "the same", "fully consistent", "aligned", or "migrated" — and before reporting that it is. Builds a source inventory first, checks the rendered output item by item, and forbids claiming consistency from data presence alone.
---

# Mirror Consistency Check

The failure this skill prevents: the data is in the repository, the build
succeeded, the agent reports "fully consistent" — and the rendered page is
missing half the charts, has different axes, or dropped the annotations.
Data presence is not rendering. A successful deploy is not a match.

## Rule zero

Never say "consistent", "aligned", "all present", or "migration complete"
until every item on the source inventory has been checked **in the rendered
output**, the way a reader sees it. Before that, report progress only:
"7 of 9 charts verified; 2 still unchecked."

## Step 1 — Inventory the source first

Before touching the mirror, list everything the source contains. Do not work
from memory or from the mirror's own structure.

For each element record:

- **Identity**: title / heading, in order
- **Type**: chart type, table, text block, image, control
- **Dimensions**: for charts — axis meaning and time granularity (annual
  bars vs monthly line is a different chart, even with identical numbers),
  series count, units, range
- **Values**: headline number, latest point, any total
- **Annotations**: key-node markers, threshold lines, footnote / note rows,
  "partial period" or "estimated value" flags
- **Affordances**: download buttons, links, filters, toggles — count them
- **Ordering**: sequence on the page; "latest first" if applicable

Write the inventory down (a table is fine). It is the checklist; nothing
outside it gets verified, so nothing outside it may be claimed.

## Step 2 — Check the rendered mirror, item by item

Open the actual rendered page / document / export — not the source code, not
the data files, not the build log. For every inventory row, mark one of:

- ✅ present and matching (type, dimensions, values, annotations, controls)
- ⚠️ present but different — write the exact difference
- ❌ missing or not rendered (blank chart area, broken image, empty table)

Count explicitly: "9/9 charts rendered, 9/9 note rows, 9/9 download
buttons." Fractions force honesty; adjectives don't.

## Step 3 — Treat these as differences, not improvements

Unless the user explicitly asked for a redesign, the following are defects:

- Chart type changed (bars → line, stacked → grouped, dual-axis dropped)
- Axis granularity changed (annual → monthly, cumulative → single-period)
- Window changed (series truncated, start year moved, gaps padded)
- Annotations, note rows, or partial-period flags dropped
- Rounding or unit changes that alter the headline number
- Ordering changed

"Better" is the user's call. A mirror's job is sameness. If you believe a
change is an improvement, ship the faithful version first and propose the
change separately.

## Step 4 — Fix, then re-verify the whole inventory

After each fix, re-check the full list, not just the item you touched.
Rendering bugs cluster: one broken note row can silently kill six charts.
A fix that restores item 3 may break item 7.

## Step 5 — Report with the checklist attached

Report in this shape:

```
Verified against source inventory (N items):
- Charts rendered: 9/9, types and axes match
- Annotations / note rows: 9/9
- Download controls: 9/9
- Values spot-checked: <headline numbers>
Differences remaining: none / <list>
```

If anything is unchecked, say so and say why. "Not yet verified" is a valid
status; a false "consistent" is not.

## Common traps

- **"The data is in the repo."** Irrelevant. Readers see rendering.
- **Checking at one viewport.** Responsive layouts hide elements; check the
  width the user actually uses.
- **Trusting the builder's report.** Whoever built the mirror (including
  another agent) reporting success is a claim, not evidence. Re-verify.
- **Sampling.** Checking 3 of 9 charts and generalizing is how the other 6
  stay broken. Inventories are usually short; check all of it.
- **Stale references.** After a migration, search for links to the old
  location and update them in the same pass — a perfect mirror nobody can
  reach is still a failed migration.
