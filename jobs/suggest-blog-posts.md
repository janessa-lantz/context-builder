# Job: suggest-blog-posts

**When:** Step 5 of [weekly-run](weekly-run.md), after find-issues, if config turns blog ideas on, or on demand ("Suggest blog posts"). The first run of each month also writes the theme rollup.

**Needs:** Access to the workspace, and to the content library if config names one.

**Reads:** [config.md](config.md); the [canon](../canon/) first; then everything new since the last run: call summaries and the transcripts they come from, [issues](../issues/), and [competitor](../competitors/) entries. Every blog idea, whatever its status, the [blog](../content-index/blog/) and [other](../content-index/other/) indexes, and [customer proof](../content-index/customer-proof/).

**Writes:** Blog ideas only, in [content-ideas/blog/](../content-ideas/blog/) or the content library config names: new ideas, and evidence on existing ones.

## Steps

1. **Gather what's new** since the last run. Label every call Prospect, Customer, Partner, or Customer's customer, and judge each prospect's fit (see the [content-ideas README](../content-ideas/README.md)). Then read:
   - Call summaries: Topics useful for marketing materials, Killer Quotes, Identify Pain, Decision Criteria, and Competition.
   - Issues: new or strengthened `missing` issues (something to publish) and `mismatched` issues (the market's own words for something).
   - Competitors: this week's entries on messaging, launches, and positioning.
2. **Group the items into topics.** A topic is one question a reader wants answered or one point worth making.
3. **Match each topic** against every blog idea and the published content, as [the blog README](../content-ideas/blog/README.md#matching-a-topic) says: skip it if it's covered, add evidence to an open idea, drop it if it matches a dismissed idea, or create a new idea.
4. **Go back to the source.** For every call you cite, open its transcript and copy the quote from there.
5. **Set the signal** on every idea you touched (see [Signal](../content-ideas/README.md#signal)).
6. **Set the theme** if config lists themes. A topic that fits none gets a New theme candidate line.
7. **Create at most the number of new ideas a week that config sets** (three if it doesn't say), highest signal first. There's no limit on adding evidence. If nothing is strong enough, write "Quiet week."
8. **First run of the month:** write the theme rollup for the report.
9. **Save** the way the workspace's setup file says. In GitHub, commit as `suggest-blog-posts <YYYY-MM-DD>: <N> new, <N> updated`.

## Done when

- [ ] Every topic found this week added evidence to an existing idea, created a new one, or was skipped as covered or dismissed.
- [ ] Every idea touched has Signal and Last updated set to today.
- [ ] Every quote was copied from a transcript or a live page.
- [ ] Every call used is labelled, and nothing a customer said about the company itself became evidence.
- [ ] No account is named outside an Evidence entry, and nothing includes pricing or deal terms.
- [ ] Nothing changed on an idea a person wrote except its Evidence section, and no status was changed.
- [ ] In a content library, no new field, view, or status.

## Report

New ideas with their signal; ideas whose signal went up; ideas that got new evidence; topics skipped as already covered; Account feedback (not content): the account and one line on what they said, for a person to pass on. On the first run of the month, the theme rollup.
