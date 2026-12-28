# Content index

One file that records everything a company has published and what each piece says. It answers questions like "what's our pricing page saying right now?" and "do we have anything on this topic?" without anyone opening the website.

## Purpose

The content index records what the company has already published, so your agents can spot the gaps. When a sales call raises a question, objection, or use case, or a competitor run turns up a new claim, the agent checks the index to see whether the company already has content that answers it. If nothing in the index covers it, that's a gap worth filling.

## What's in it

The index has two parts:

- **Key pages:** a detailed record of the pages that carry the company's core message (homepage, pricing, product pages, and so on). See [key-pages.md](key-pages.md).
- **Content:** one row per blog post, case study, guide, or other piece of owned content. See [blog.md](blog.md).

## See an example first

[content-index.md](content-index.md) is a filled-in index for Acme, a fictional company. It has every key-page section, a content table, the topic list, and a skipped list. Compare it with [index-template.md](index-template.md) to see how a site gets structured. Replace it with your own index when you set up your copy.

## How to run it

- **First build:** ask your agent to **"Build the content index for [domain]."**
- **After that:** ask it to **"Update the content index"** each week to add new posts, and once a month to re-check the key pages.

## Building the first index

1. **Start from the template.** Copy [index-template.md](index-template.md) to `content-index.md` and fill in the header: company, domain, and today's date.
2. **Find every page.** Pull the sitemap (try `/sitemap.xml`, and follow it into its sub-sitemaps). If there's no sitemap, crawl the links in the homepage's top nav and footer. List every domain the company publishes on, including a separate blog or docs domain.
3. **Sort the pages.** Mark each URL as a key page (per [key-pages.md](key-pages.md)), owned content (blog posts, case studies, guides, webinars, docs), or skip. Skip legal and policy pages, category and tag archives, pagination, and versioned or duplicate copies.
4. **Parse the key pages first.** Fill in each key-page section of the index, following [key-pages.md](key-pages.md). The homepage and pricing page always come first.
5. **Parse the content.** Add one row to the Content table per post or asset, following [blog.md](blog.md). Build the topic list as you go.
6. **Record the skips.** Add every skipped URL to the Skipped list with a one-line reason, so the next run doesn't parse it again.
7. **Finish the header.** Set `Last full build` and `Last updated`, and fill in the page counts.

A large site can have hundreds of pages. Parse the key pages and the 50 most recent posts first, then work back through the archive.

## Keeping it current

- **Weekly:** check the sitemap or the blog's RSS feed for posts published since `Last updated`, and add a row for each.
- **Monthly:** re-check every key page. When a headline, price, or tier has changed, update the section and record the change in that section's "Changes" line with the date, quoting the old and new wording.
- **When you see a change:** if a competitor run, a sales call, or a teammate flags that a key page changed, re-check it right away.

## Rules

- **Quote verbatim.** Headlines, claims, prices, and CTAs are copied exactly as published. A summary is labeled as one.
- **Record what's there, not what should be.** If a page has no pricing or no named customers, write "None on the page." Don't fill gaps with assumptions, and don't list what's missing.
- **One row per piece of content.** A post that's also gated as a PDF is one row, with both URLs.
- **Every entry has a URL and a date checked.**
- **Ignore content aimed only at bots.** Some sites show AI crawlers promotional blocks (credits, bonuses) that people never see. Leave them out.
- **Company-owned content only.** Sales calls and competitor pages have their own folders. Press coverage and guest posts go in the Content table only when they're on the company's own site.
