# context-builder

Four templates for the market intelligence a marketing team should collect and keep current, in a format any AI agent can follow:

1. **[Sales calls](sales-calls/)**: every call becomes one summary in the same structure: marketing intelligence, killer quotes, MEDDPICC, and the tidbits that don't fit anywhere else.
2. **[Competitors](competitors/)**: one page per competitor, with a stable profile and a weekly log of what changed.
3. **[Content index](content-index/)**: a record of what the company has published, in five sections: key pages, customer proof, blog, product releases (including the changelog), and other content.
4. **[Issues](issues/)**: one table that scans across the other three and surfaces content and messaging that's mismatched, missing, or misaligned.

The value is in the consistency. When every call, every week, and every page looks the same, a quarter's worth can be read side by side, by a person or by an AI.

## Why it exists

This project is built and maintained by [Janessa Lantz](https://www.linkedin.com/in/janessalantz/) (that's me!). I built a communications team at HubSpot (post-IPO), built the dbt Labs marketing team from <$1M to close to $100M in revenue, and now work with earlier-stage companies as a fractional marketing leader and consultant. I use these templates in every client engagement. If anything here is useful for your own work, take it!

## How to use it

1. Make a **private** copy of this repo. Sales calls contain customer conversations and don't belong in a public fork.
2. Open it with an AI coding agent (Claude Code, Codex, Cursor, or similar). The agent reads [AGENTS.md](AGENTS.md) for its instructions.
3. Ask for one of the jobs:
   - **"Parse the new sales calls."** Drop transcripts in `sales-calls/transcripts/` first.
   - **"Run the weekly competitor update."** List your competitors in `competitors/watchlist.md` first.
   - **"Build the content index for [domain]."** Once, to start. Then **"Update the content index"** each week.
   - **"Find issues."** Each week, after the sales calls, competitors, and content index are up to date.

## What's here

```
AGENTS.md                  instructions for the agent
sales-calls/
  README.md                how to run it, and the rules
  transcripts/
    transcript-template.md the transcript format, with agent instructions
    <call>.md              one transcript per call (includes one fictional example)
  summaries/
    summary-template.md    the exact summary format
    <call>.md              one summary per transcript (includes the example's summary)
competitors/
  template.md              the exact competitor page format
  README.md                the weekly run, signals, and rules
  watchlist.md             who to track and where to look
  <competitor>.md          one page per competitor (includes one fictional example)
content-index/
  README.md                purpose, how to build the first index, and how to keep it current
  key-pages/               homepage, product, solution, pricing, and demo or sign-up pages
  customer-proof/          case studies, testimonials, logos, and results
  blog/                    blog posts
  product-releases/        the changelog and launch announcements
  other/                   guides, webinars, events, and everything else
  skipped.md               pages deliberately left out
                           (each section folder: README.md guide, -template.md, -example.md)
issues/
  README.md                the three kinds of issue, the run, and the rules
  issues-template.md       the exact table format
  issues-example.md        a finished table for Acme (fictional)
```

The earlier, larger version of this project (messaging canon, parser, analyzer, and design skills) is tagged [`v1`](https://github.com/janessa-lantz/context-builder/tree/v1).
