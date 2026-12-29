# Job: build-content-index

**When:** Once, during [setup](setup.md), or on demand ("Build the content index for [domain]").

**Needs:** Access to the workspace (see [setup](setup.md)), and the web.

**Reads:** [config.md](config.md), [content-index/README.md](../content-index/README.md), each section's README and template, and the key-page rule in [update-content-index](update-content-index.md#what-counts-as-a-key-page).

**Writes:** `<section>.md` in each of the five content-index folders, and [skipped.md](../content-index/skipped.md).

## Steps

1. Follow "Building the first index" in [content-index/README.md](../content-index/README.md), for the domains in config.
2. **Save after each section,** so a long build isn't lost partway through. In GitHub, commit and push `build-content-index <YYYY-MM-DD>: <section>, <N> entries`.
3. **Ask for approvals on record.** Customer proof comes from the website only, but approvals and restrictions (a contract's publicity clause, an approval email) can only come from a person. Ask for them, and record each in that customer's Notes. If none are available yet, record that under "Needs a human" in the report.

## Done when

- [ ] All five `<section>.md` files exist.
- [ ] Every key page is listed with its URL.
- [ ] Customer proof has one row per customer, and every row's Notes say whether an approval is on record.
- [ ] Every URL from the sitemap is in a section or in skipped.md.

## Report

The number of key pages listed, the customers in customer proof, the count of entries in each other section, the number of skipped pages, and any customer whose approval is waiting on a person.
