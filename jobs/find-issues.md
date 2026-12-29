# Job: find-issues

**When:** Step 4 of [weekly-run](weekly-run.md), after the other three, or on demand ("Find issues").

**Needs:** Access to the workspace, and the web, to check a key page directly.

**Reads:** [issues/README.md](../issues/README.md), [issues-template.md](../issues/issues-template.md), the issues table, the [canon](../canon/), the customer proof rows, the key-page changes in update-content-index's report from this run, and everything else the other jobs changed this week.

**Writes:** The issues table. On the first run, it creates it from the template.

## Steps

1. Follow "The run" in [issues/README.md](../issues/README.md).
2. **Save:** in GitHub, commit and push `find-issues <YYYY-MM-DD>: <N> new, <N> updated`.

## Done when

- [ ] Every new or updated issue links to its evidence.
- [ ] Every issue you touched has today's date under Last updated.
- [ ] No other folder was edited, including the canon.

## Report

Every new issue, every issue whose confidence went up, the open-issue count by kind, and the number of canon components still `draft`. Put `high` issues first.
