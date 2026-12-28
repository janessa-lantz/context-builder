# Job: update-content-index

**When:** Step 3 of [weekly-run](weekly-run.md), or on demand ("Update the content index"). The first weekly run of each month also does the monthly checks.

**Needs:** Read and write access to the repo, and the web.

**Reads:** [content-index/README.md](../content-index/README.md), each section's README and `<section>.md`, and the sitemap, blog feed, and changelog.

**Writes:** The five `<section>.md` files and [skipped.md](../content-index/skipped.md).

## Steps

1. **Every week:** follow "Keeping it current" in [content-index/README.md](../content-index/README.md). Check the sitemap, blog feed, and changelog for anything published since each section's `Last updated` date, and add each new piece to its section.
2. **First run of the month:** also re-check every key page and the customers page. Record each change on the entry's "Changes" line with the date, quoting the old and new wording.
3. **When something else flags a change:** if this week's competitor entries or sales-call summaries mention a change to one of the company's key pages, re-check that page now.
4. Set `Last updated` and the count at the top of every section you changed.
5. **Commit and push:** `update-content-index <YYYY-MM-DD>: <N> new, <N> changed`.

## Done when

- [ ] Everything published since the last run is in a section or in skipped.md.
- [ ] On the monthly run, every key page has a new Checked date.

## Report

The new pieces by section, every key-page change (old and new wording), and any new customer proof that needs an authorization check.
