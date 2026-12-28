# Product releases

The product release index is `product-releases.md`, built from [product-releases-template.md](product-releases-template.md). See [product-releases-example.md](product-releases-example.md) for a finished one.

The product release index records what the company has shipped and when, built from its changelog, release notes, and launch announcements. Agents check it when a sales call asks "can it do X yet?" or a competitor run turns up a new feature.

## Where to look

- **The changelog:** `/changelog`, `/release-notes`, `/whats-new`, `/updates`, or a changelog on its own domain or in the docs (`docs.company.com/changelog`).
- **Launch announcements:** blog posts and newsroom posts that announce a new product, feature, or integration. Index them here, not in the Blog section.
- **Launch pages:** a "What's new" or launch-week page on the site.
- **The integrations page:** a new integration listed there is a release, even when there's no announcement.

## The row for each release

One row per release. When a release has both a changelog entry and an announcement post, it's still one row, with both URLs.

| Column | What to write |
|--------|---------------|
| **Release** | The release name, exactly as the company writes it. |
| **Date** | The release date, `YYYY-MM-DD`. |
| **Type** | One of: `new-product`, `feature`, `integration`, `improvement`, `packaging` (a change to tiers or what's included). |
| **Product** | The product it belongs to, as named on the site. |
| **What it does** | The release's own one-sentence description, verbatim if there is one. Otherwise, write a summary and label it "Summary." |
| **Availability** | Which tiers or plans get it, and whether it's beta or generally available, as stated. Otherwise "Not stated." |
| **Changelog** | The changelog entry's URL, or "None." |
| **Announcement** | The announcement post's URL, or "None." |

## What to include

- **Include every customer-facing release:** new products, features, integrations, and changes to packaging.
- **Roll up the small stuff.** Group bug fixes, performance work, and minor UI changes into one `improvement` row per month ("12 fixes and improvements"), linking to that month's changelog.
- **Leave out internal or security-patch notes** that customers never see.

## Weekly update

1. Read the changelog and the blog or newsroom feed for anything since the `Last updated` date at the top of `product-releases.md`.
2. Add a row for each new release.
3. When a beta release becomes generally available, update its Availability and add the date: "GA 2026-12-01 (beta 2026-10-15)."
4. When a release changes a product page or the pricing page, re-check that key page.
