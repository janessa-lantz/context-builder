# Job: build-content-index

**When:** Once, during [setup](setup.md), or on demand ("Build the content index for [domain]").

**Needs:** Read and write access to the repo, and the web.

**Reads:** [config.md](config.md), [content-index/README.md](../content-index/README.md), and each section's README and template.

**Writes:** `<section>.md` in each of the five content-index folders, and [skipped.md](../content-index/skipped.md).

## Steps

1. Follow "Building the first index" in [content-index/README.md](../content-index/README.md), for the domains in config.
2. **Commit and push** after each section, so a long build isn't lost partway through: `build-content-index <YYYY-MM-DD>: <section>, <N> entries`.
3. Customer proof that isn't on the website (sales-only logos and quotes, references) can only come from a person. Ask for the company's approved-logo and reference lists, approval emails, and the sales decks that use customer proof. If none are available yet, record that under "Needs a human" in the report.

## Done when

- [ ] All five `<section>.md` files exist, each with a filled-in header.
- [ ] Every URL from the sitemap is in a section or in skipped.md.
- [ ] Every customer-proof row has an Authorization cell. Proof found only on the website is marked `public` · "On the website," with "No record" under Approval.

## Report

The count of entries in each section, the number of skipped pages, and any customer proof that's waiting on a person.
