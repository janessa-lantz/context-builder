# Blog

The blog index (`blog.md`, built from [blog-template.md](blog-template.md)) has one row per blog post. See [blog-example.md](blog-example.md) for a finished one. Customer stories go under [Customer proof](../customer-proof/), and posts announcing a release go under [Product releases](../product-releases/). Every other post goes here.

## Finding the posts

1. **Use the sitemap first.** Most blogs have their own sub-sitemap (`/blog/sitemap.xml`, or listed in `/sitemap.xml`), with a date for each post.
2. **Then the feed.** Try `/blog/rss`, `/blog/feed`, `/feed`, or `/rss.xml`. A feed usually holds only the latest 10 to 50 posts, so it's best for weekly updates.
3. **Then the archive.** If there's no sitemap or feed, page through the blog index (`/blog?page=2`, `/blog/page/2`) until you reach the oldest post.
4. **Check for a second blog.** Some companies run a separate engineering blog or a blog on its own domain.

Don't index category pages, tag pages, author pages, or blog index pages. They list posts and aren't posts themselves.

## The row for each post

| Column | What to write |
|--------|---------------|
| **Title** | The title exactly as published. |
| **URL** | The canonical URL. |
| **Type** | One of: `thought-leadership`, `how-to`, `company-news`, `comparison`, `glossary-seo`, `engineering`. |
| **Published** | The publish date, `YYYY-MM-DD`. If there's only an "updated" date, use it and add "(updated)". |
| **Author** | The byline, as shown, or "None" if there isn't one. |
| **Topics** | One to three topics from the topic list (see Topics below). |
| **Audience** | Who it's written for, when the post makes that clear (a role, a team, a company size). Otherwise, "General." |
| **Main point** | One sentence giving the post's argument or takeaway, in its own words where possible. |
| **CTA** | The call to action at the end of the post, verbatim, or "None" if there isn't one. |
| **Last checked** | The date you parsed it. |

## Topics

Topics make the index searchable ("what do we have on month-end close?"). The Blog and [Other](../other/) indexes use the same topic names.

- **Build the list from the first pass.** Read the first 20 or so posts, write down the subjects that keep coming up, and turn them into 8 to 15 short topic names.
- **Reuse topics instead of inventing new ones for each post.** Add a topic only when several posts need one the list doesn't have.
- **Keep the count.** The Topics table at the bottom of `blog.md` lists each topic and how many posts carry it, and `other.md` has its own. It shows at a glance what the company writes about most and what it never writes about.

## What to skip

- Near-duplicates of a post already indexed, such as a republished copy, or a translation when only one language is in scope.
- Posts with no real content, such as a single image or a redirect.
- Hiring and careers posts.

Add every skip to [skipped.md](../skipped.md) with a one-line reason.

## Weekly update

1. Read the sitemap or feed for anything published or updated since the `Last updated` date at the top of `blog.md`.
2. Add a row for each new post, using the existing topic list.
3. For a post that was updated, refresh its row and its `Last checked` date.
4. Update the topic counts.
