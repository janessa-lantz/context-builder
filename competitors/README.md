# Competitors

One page per competitor, updated every week in the same format. The page holds a stable **Profile** (who they are right now) and a **Weekly log** (what changed, week by week).

## See an example first

[ledgerly.md](ledgerly.md) is a fictional competitor page with three weeks of entries: an active week, a week with a sales-call mention, and a quiet week. Its `buyer` row comes from the example sales call in [../sales-calls/summaries/](../sales-calls/summaries/). Delete the page and its watchlist row when you set up your own copy.

## How to run it

1. List the competitors in [watchlist.md](watchlist.md), with the sources to check for each.
2. Once a week, ask your agent: **"Run the weekly competitor update."**
3. The agent adds a dated entry to every page on the watchlist, in the format of [template.md](template.md).

## The weekly run

For each competitor on the watchlist:

1. **Create the page** from [template.md](template.md) if it doesn't exist yet. Fill the Profile from their homepage and pricing page.
2. **Check their own surfaces:** homepage, pricing page, blog or changelog. Compare the homepage headline, pricing, and claimed differentiators against the Profile.
3. **Check outside sources** for the past 7 days: news and press, funding announcements, partnerships, job postings, review sites.
4. **Check this week's sales calls:** read the Competition section of every summary in [../sales-calls/summaries/](../sales-calls/summaries/) dated in the week, and log each mention as a `buyer` row.
5. **Write the week's entry** at the top of the Weekly log: a one-sentence "So what" and one table row per change.
6. **Update the Profile** only where something changed, and set `last_updated`.

## Signals

Every row gets exactly one signal:

| Signal | Means |
|--------|-------|
| `product` | a new feature, product, or integration |
| `pricing` | a change to price, tiers, or packaging |
| `messaging` | a change to the homepage headline, category, or claimed differentiators |
| `funding` | a raise, acquisition, or layoff |
| `partnership` | a new partner, alliance, or marketplace listing |
| `hiring` | job postings that point to strategy (a new segment, region, or function) |
| `press` | coverage, analyst mentions, awards |
| `buyer` | what a prospect said about them on one of our sales calls |

## Rules

- **Every week gets an entry, even a quiet one.** Write "Quiet week." with no rows, so a reader knows the competitor was checked.
- **Every row has a source:** a link, or the sales-call summary's filename.
- **Only what changed this week.** Don't re-log something already in an earlier entry.
- **Facts, not speculation.** "What changed" states what happened. Interpretation goes in the single "So what" line.
- **Verbatim for messaging.** When the headline or a claim changes, quote the old and new wording.
- **Raw intelligence, not a battlecard.** Nothing on these pages is approved for customer-facing use until a human rewrites it.
