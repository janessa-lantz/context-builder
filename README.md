# context-builder

This is a lightweight collection of templates and skills to help marketing teams better manage their customer intelligence. Context builder uses sales call transcripts, regular competitive intel scans, and a content index to identify gaps and issues in your messaging and content. 

1. **[Sales calls](sales-calls/)**: Give context-builder your sales call transcripts (or connect a tool like Granola) and it will build clean, formatted summaries that pull information marketers care about
2. **[Competitors](competitors/)**: Give context-builder your competitor list and it will track key changes on each one and alert you to the most important changes
3. **[Content index](content-index/)**: a record of what the company has published and the key messages. This is what context-builder uses to find gaps (without burning through tons of tokens every time). One important index here is customer proof, with one row per customer, which tracks exactly what you're allowed to use in public. 
4. **[Canon](canon/)**: your approved messaging (point of view, positioning, value proposition, differentiators, ICP, and pricing) in one place. An agent drafts it from your key website pages during setup, and after that only you edit it. It's the standard everything else is checked against.
5. **[Issues](issues/)**: one table that checks sales calls, competitors, and the content index against the canon and surfaces content and messaging that's mismatched, missing, or misaligned.
6. **[Content ideas](content-ideas/)** (optional): blog ideas and post ideas for your CEO, built from what buyers keep saying on calls. Each idea collects evidence week after week, so you can see which topics the market keeps asking for. CEO post ideas can go straight into a social scheduling tool, and the job can look at which of the CEO's posts performed best and find new quotes and data for a fresh take.


## Why it exists

This project is built and maintained by [Janessa Lantz](https://www.linkedin.com/in/janessalantz/) (that's me!). I built a communications team at HubSpot (post-IPO), built the dbt Labs marketing team from <$1M to close to $100M in revenue, and now work with earlier-stage companies as a fractional marketing leader and consultant. I use these templates in every client engagement. If anything here is useful for your own work, take it!

## How it fits together

```mermaid
flowchart LR
    calls["Sales calls<br/>one summary per call"] --> issues
    calls --> competitors["Competitors<br/>a weekly log per competitor"]
    competitors --> issues
    index["Content index<br/>what's already published"] --> issues["Issues<br/>mismatched, missing, misaligned"]
    canon["Canon<br/>what the company means to say"] --> issues
    issues --> report["Weekly report"]
    calls --> ideas["Content ideas<br/>blog and CEO posts"]
    issues --> ideas
    index --> ideas
    ideas --> report
```

Sales calls and competitor scans show what the market is saying. The content index shows what the company has already published. The canon says what the company means to say. The issues table checks the first three against the canon and finds the gaps. If they're turned on, the content-ideas jobs turn those gaps and the strongest lines from calls into blog and CEO post ideas. A [weekly job](jobs/weekly-run.md) runs all of it in order and writes a [report](reports/report-example.md).

## Meet the examples

Every folder has a template and a filled-in example, and the examples share one fictional cast, so they link to each other:

- **Acme** is the company. It sells accounts-payable automation. The [content index examples](content-index/) describe its website, and the [canon example](canon/canon-example.md) is its approved messaging.
- **Globex** is a prospect. Its discovery call is the [sales-call example](sales-calls/summaries/summary-example.md).
- **Ledgerly** is Acme's competitor. Globex mentions it on the call, and it has its own [competitor page](competitors/competitor-example.md).
- **Jordan Pike** is Acme's CEO. The [CEO post example](content-ideas/ceo-posts/ceo-post-example.md) is a fresh take on one of Jordan's posts, built from the Globex call.

The [issues example](issues/issues-example.md) and the [report example](reports/report-example.md) are built entirely from the three. Start with the report to see what context-builder produces.

## How to use it

Context-builder can live in a GitHub repo or in Notion. The formats and rules are the same in both; only where things live changes.

1. **For GitHub,** click **Use this template** at the top of the GitHub page and create a **private** repo. Sales calls and customer proof don't belong in public. **For Notion,** you'll still point the agent at this repo for its instructions, and it builds everything in your Notion workspace.
2. Point an AI agent at the repo (Claude, ChatGPT, Grok, or another that can read it). The agent reads [AGENTS.md](AGENTS.md) for its instructions.
3. Say **"Set up context-builder."** The agent asks whether to set up in GitHub or Notion, asks six questions, builds the structure ([GitHub](jobs/setup-github.md) or [Notion](jobs/setup-notion.md)), builds your first content index, drafts your canon for you to review, installs each job as a skill, and schedules a weekly run that saves the updates and writes a [report](reports/). See [jobs/](jobs/) for what runs and when.

You can also run any job by hand: "Parse the new sales calls," "Run the weekly competitor update," "Update the content index," "Find issues," "Suggest blog posts," or "Suggest CEO posts."

## What's here

```
AGENTS.md                  instructions for the agent
sales-calls/
  README.md                purpose, what's in it, and the rules
  transcripts/             transcript-template.md, transcript-example.md, one file per call
  summaries/               summary-template.md, summary-example.md, one summary per call
competitors/
  README.md                the weekly update, signals, and rules
  watchlist.md             who to track and where to look
  competitor-template.md   the exact page format
  competitor-example.md    a fictional competitor
  <competitor>.md          one page per competitor
content-index/
  README.md                purpose, how to build the first index, and how to keep it current
  key-pages/               a list of links to the pages that state the core messaging
  customer-proof/          one row per customer: what can be used in public, and its assets
  blog/                    blog posts
  product-releases/        the changelog and launch announcements
  other/                   guides, webinars, events, and everything else
  skipped.md               pages deliberately left out
                           (each section folder: README.md guide, -template.md, -example.md)
canon/
  README.md                the ten components, their format, and how the first draft is made
  canon-template.md        the exact format
  canon-example.md         Acme's approved messaging (fictional)
  canon.md                 the live canon, drafted at setup, edited only by people
issues/
  README.md                the three kinds of issue, the run, and the rules
  issues-template.md       the exact table format
  issues-example.md        a finished table for Acme (fictional)
content-ideas/
  README.md                customers versus prospects, qualified calls, signal, and the rules
  blog/                    blog ideas, one file per idea (or in your content library)
  ceo-posts/               CEO post ideas and the ways to find topics (or in your social tool)
jobs/
  README.md                the jobs, the run order, and how to install them on your platform
  config.md                the setup answers every job reads
  setup.md                 one-time setup, the same everywhere
  setup-github.md          where everything lives in a GitHub repo
  setup-notion.md          where everything lives in Notion
  weekly-run.md            the scheduled automation that runs the jobs below in order
  parse-sales-calls.md
  competitor-update.md
  build-content-index.md
  update-content-index.md
  find-issues.md
  suggest-blog-posts.md
  suggest-ceo-posts.md
reports/
  README.md                what the weekly report contains
  report-template.md       the exact report format
  report-example.md        a finished report for Acme (fictional)
  YYYY-MM-DD.md            one report per weekly run
```

Every folder works the same way: a `README.md` that explains it, a `-template.md` with the exact format, and an `-example.md` filled in for Acme. Agents never write into templates or examples.

## Glossary

- **Job:** a piece of recurring work, such as parsing sales calls. Each job is a file in [jobs/](jobs/) that an agent installs as a skill. One scheduled job, the weekly run, runs the rest in order.
- **Key page:** a page that states the company's core messaging: the homepage, product pages, pricing, the demo page, solution pages by team and by industry, and the announcements the canon cites.
- **Canon:** the company's approved messaging. An agent drafts it once, and only people edit it after that. Issues are measured against it.
- **Customer proof:** what the website shows about a customer: its name, logo, quotes, metrics, case studies, and videos. One row per customer.
- **Customer permissions:** what a customer allows in public, recorded on its customer-proof row: Public name, Public logo, Public case study, Public video, and Notes.
- **Mismatched:** how the market talks about something doesn't match the canon.
- **Missing:** the market asks for something the company hasn't published.
- **Misaligned:** the company's published content disagrees with the canon or with itself.

The earlier, larger version of this project (the 24-component canon, parser, analyzer, and design skills) is tagged [`v1`](https://github.com/janessa-lantz/context-builder/tree/v1).
