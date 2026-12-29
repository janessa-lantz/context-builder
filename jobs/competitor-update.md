# Job: competitor-update

**When:** Step 2 of [weekly-run](weekly-run.md), after parse-sales-calls, or on demand ("Run the weekly competitor update").

**Needs:** Access to the workspace, and the web.

**Reads:** [competitors/README.md](../competitors/README.md), [watchlist.md](../competitors/watchlist.md), [competitor-template.md](../competitors/competitor-template.md), each competitor page, and this week's sales-call summaries.

**Writes:** One new weekly entry on every competitor page, plus a new page for any competitor added to the watchlist.

## Steps

1. Follow "The weekly run" in [competitors/README.md](../competitors/README.md) for every competitor on the watchlist.
2. For the `buyer` rows, read the Competition section of every sales-call summary dated this week.
3. **Save:** in GitHub, commit and push `competitor-update <YYYY-MM-DD>: <N> competitors, <N> changes`.

## Done when

- [ ] Every watchlist competitor has an entry for this week, even if it says "Quiet week."
- [ ] Every row has a source.
- [ ] Every competitor mentioned on this week's calls has a `buyer` row.

## Report

One line per competitor that changed (its "So what" line), plus a count of quiet weeks.
