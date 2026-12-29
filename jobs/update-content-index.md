# Job: update-content-index

**When:** Step 3 of [weekly-run](weekly-run.md), or on demand ("Update the content index"). The first weekly run of each month also does the monthly checks.

**Needs:** Access to the workspace (see [setup](setup.md)), and the web.

**Reads:** [content-index/README.md](../content-index/README.md), each section's README and `<section>.md`, the [key pages list](../content-index/key-pages/), the [canon](../canon/), and the sitemap, blog feed, and changelog.

**Writes:** The key pages list, the customer proof rows, the blog, product releases, and other sections, and [skipped.md](../content-index/skipped.md).

## What counts as a key page

A key page states the company's core messaging. These count, and nothing else:

- The homepage, every product page, the pricing page, and the demo-request or sign-up page.
- Solution pages, by team and by industry.
- The announcement posts and press releases the [canon](../canon/) cites in a Source line.

The about page, comparison pages, and docs are not key pages. They go under [Other](../content-index/other/).

## Steps

1. **Every week:** follow "Keeping it current" in [content-index/README.md](../content-index/README.md). Add each new piece to its section.
2. **Keep the key pages list current.** When a new page fits the rule above, add it to the list. When the canon starts or stops citing a post or release, add or remove it. Say what you added or removed in the report.
3. **Put new customer proof on the customer's row.** A new case study, logo, quote, metric, or video goes on that customer's existing row and its Assets section. A new customer gets a new row, with Notes starting "No approval on record."
4. **First run of the month:** re-check every page on the key pages list and the customers page. Don't store what you find. Report each change in wording, quoting the old and new text.
5. **When something else flags a change:** if this week's competitor entries or sales-call summaries mention a change to one of the company's key pages, re-check that page now.
6. **Save:** in GitHub, commit and push `update-content-index <YYYY-MM-DD>: <N> new, <N> changed`.

## Done when

- [ ] Everything published since the last run is in a section or in skipped.md.
- [ ] Every page that fits the rule is on the key pages list, with its URL.
- [ ] No customer has more than one customer proof row.

## Report

The new pieces by section, key pages added to or removed from the list, every key-page wording change (old and new text), and any new customer proof with no approval on record.
