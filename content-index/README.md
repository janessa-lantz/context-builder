# Content index

## Purpose

The content index records what the company has already published, so your agents can spot the gaps. It answers questions like "what's our pricing page saying right now?", "which customers can we point to?", and "do we have anything on this topic?" without anyone opening the website. When a sales call raises a question, objection, or use case, or a competitor run turns up a new claim, the agent checks the index to see whether the company already has content that answers it. If nothing in the index covers it, that's a gap worth filling.

## What's in it

The content index has five sections, one folder each. Every piece of published content belongs in exactly one of them:

| Section | What goes in it | Folder |
|---------|-----------------|--------|
| **Key pages** | A list of links to the pages that state the company's core messaging: the homepage, product pages, pricing, the demo page, solution pages, and the announcements the canon cites. No copy of the pages. | [key-pages/](key-pages/) |
| **Customer proof** | One row per customer shown on the website, saying exactly what can be used in public, with its case studies, metrics, quotes, and logo placements. | [customer-proof/](customer-proof/) |
| **Blog** | Blog posts, except customer stories (customer proof) and release announcements (product releases). | [blog/](blog/) |
| **Product releases** | The changelog, release notes, and announcements of new products, features, and integrations. | [product-releases/](product-releases/) |
| **Other** | Everything else the company owns: guides, ebooks, reports, webinars, events, podcasts, the about page, comparison pages, docs landing pages, and newsroom posts. | [other/](other/) |

When a piece could fit two sections, use the most specific one. Key pages are the one exception: an announcement the canon cites is listed under key pages and still indexed in its own section. A blog post that's a customer story goes in customer proof, and a blog post announcing a feature goes in product releases.

Each folder holds the same three things:

- **`README.md`:** how to find and parse that kind of content.
- **`<section>-template.md`:** the exact format. The agent copies it to `<section>.md` (for example, `key-pages/key-pages.md`) and fills it in.
- **`<section>-example.md`:** a finished example for Acme, a fictional company.

Pages that are deliberately left out go in [skipped.md](skipped.md), so the next run doesn't parse them again.

The [build-content-index](../jobs/build-content-index.md) job builds it once, following "Building the first index" below. The [update-content-index](../jobs/update-content-index.md) job keeps it current every week, following "Keeping it current."

## See the example

Each folder's `-example.md` file shows that section filled in for Acme, the same fictional company as the example sales call and competitor page. Read an example next to its template to see exactly how a site gets structured.

## Building the first index

1. **Start from the templates.** In each section folder, copy `<section>-template.md` to `<section>.md` and fill in the company name.
2. **Find every page.** Pull the sitemap (try `/sitemap.xml`, and follow it into its sub-sitemaps). If there's no sitemap, crawl the links in the homepage's top nav and footer. List every domain the company publishes on, including a separate blog, docs, or changelog domain.
3. **Sort the pages.** Assign each URL to one of the five sections, using the table above, or mark it as skipped. Skip legal and policy pages, careers pages, category and tag archives, pagination, and versioned or duplicate copies.
4. **List the key pages first,** using the rule in [update-content-index](../jobs/update-content-index.md#what-counts-as-a-key-page). Link each one; don't copy its wording.
5. **Build customer proof,** one row per customer, following [customer-proof/README.md](customer-proof/README.md). Include the logos, metrics, and testimonials on the key pages.
6. **Parse the blog, product releases, and other content,** following each folder's README. Build the topic list as you go, and use the same topic names in Blog and Other.
7. **Record the skips.** Add every skipped URL to [skipped.md](skipped.md) with a one-line reason.
8. **Finish the headers.** In the blog, product releases, and other sections, set `Last updated` and the count.

A large site can have hundreds of pages. Parse the key pages, all the customer proof, the last 12 months of releases, and the 50 most recent blog posts first, then work back through the archive.

## Keeping it current

- **Weekly:** check the sitemap, the blog's RSS feed, and the changelog for anything published since the last run, and add each new piece to its section. If a new page counts as a key page, add it to the list.
- **Monthly:** re-check every key page. Report any changed wording, quoting the old and new text, in the weekly report. Re-check the customers page for new logos, metrics, quotes, and case studies, and put each on its customer's row.
- **When you see a change:** if a competitor run, a sales call, or a teammate flags that a key page changed, re-check it right away.

## Rules

- **Quote verbatim.** Headlines, claims, prices, results, and CTAs are copied exactly as published. A summary is labeled as one.
- **Record what's there, not what should be.** If a page has no pricing or no named customers, write "None on the page." Don't fill gaps with assumptions, and don't list what's missing.
- **One entry per piece, in one section.** A post that's also gated as a PDF is one entry, with both URLs.
- **Every entry has a URL.** Blog, product releases, and other entries also have a date checked.
- **Ignore content aimed only at bots.** Some sites show AI crawlers promotional blocks (credits, bonuses) that people never see. Leave them out.
- **Company-owned content only.** Sales calls and competitor pages have their own folders. Third-party reviews, press coverage, and guest posts go in the index only when they're republished on the company's own site.
