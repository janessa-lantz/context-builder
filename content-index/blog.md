# Parsing the blog and other content

Everything that isn't a key page and that the company owns goes in the Content table: blog posts, case studies, guides, ebooks, webinars, docs landing pages, and newsroom posts. Each gets one row.

## Finding the posts

1. **Use the sitemap first.** Most blogs have their own sub-sitemap (`/blog/sitemap.xml`, or listed in `/sitemap.xml`), with a date for each post.
2. **Then the feed.** Try `/blog/rss`, `/blog/feed`, `/feed`, or `/rss.xml`. A feed usually holds only the latest 10 to 50 posts, so it's best for weekly updates.
3. **Then the archive.** If there's no sitemap or feed, page through the blog index (`/blog?page=2`, `/blog/page/2`) until you reach the oldest post.
4. **Check other homes for content:** a separate blog domain, a resources or library page, a newsroom, and gated content behind a "Resources" nav item.

Don't add category pages, tag pages, author pages, or blog index pages. They list content and aren't content themselves.

## The row for each piece

| Column | What to write |
|--------|---------------|
| **Title** | The title exactly as published. |
| **URL** | The canonical URL. For gated content, give the landing page and note "gated." |
| **Type** | One of: `thought-leadership`, `how-to`, `product-news`, `customer-story`, `company-news`, `comparison`, `glossary-seo`, `report`, `webinar`. |
| **Published** | The publish date, `YYYY-MM-DD`. If there's only an "updated" date, use it and add "(updated)". |
| **Author** | The byline, as shown. "None" if there's no byline. |
| **Topics** | One to three topics from the index's topic list. |
| **Audience** | Who it's written for, when the post makes that clear (a role, a team, a company size). Otherwise "General." |
| **Main point** | One sentence: the post's argument or takeaway, in its own words where possible. |
| **CTA** | The call to action at the end of the post, verbatim. "None" if there isn't one. |
| **Last checked** | The date you parsed it. |

## Topics

Topics make the index searchable ("what do we have on month-end close?").

- **Build the list from the first pass.** Read the first 20 or so posts, write down the subjects that keep coming up, and turn them into 8 to 15 short topic names.
- **Reuse topics, don't invent new ones per post.** Add a topic only when several posts need one the list doesn't have.
- **Keep the count.** The Topics section of the index lists each topic and how many pieces carry it. It shows at a glance what the company writes about most, and what it never writes about.

## What to skip

- Near-duplicates of a post already indexed (a republished copy, or a translated version when only one language is in scope).
- Pages with no real content: an empty event listing, a single image, a redirect.
- Legal, policy, and careers posts.

Add every skip to the index's Skipped list with a one-line reason.

## Weekly update

1. Read the sitemap or feed for anything published or updated since the index's `Last updated` date.
2. Add a row for each new piece, using the existing topic list.
3. For a post that was updated, refresh its row and its `Last checked` date.
4. Update the topic counts and the `Last updated` date.
