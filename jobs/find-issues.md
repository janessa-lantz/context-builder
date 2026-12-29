# Job: find-issues

**When:** Step 4 of [weekly-run](weekly-run.md), after the other three, or on demand ("Find issues").

**Needs:** Read and write access to the repo.

**Reads:** [issues/README.md](../issues/README.md), [issues-template.md](../issues/issues-template.md), `issues/issues.md`, [canon/canon.md](../canon/), and everything the other jobs changed this week.

**Writes:** `issues/issues.md`. On the first run, it creates the file from the template.

## Steps

1. Follow "The run" in [issues/README.md](../issues/README.md).
2. **Commit and push:** `find-issues <YYYY-MM-DD>: <N> new, <N> updated`.

## Done when

- [ ] Every new or updated issue links to its evidence.
- [ ] `Last run` is set to today.
- [ ] No other folder was edited, including the canon.

## Report

Every new issue, every issue whose confidence went up, the open-issue count by kind, and the number of canon components still `draft` or `not defined`. Put `high` issues first.
