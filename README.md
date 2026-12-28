# context-builder

This is a lightweight collection of templates and skills to help marketing teams better manage their customer intelligence. Context builder uses sale call transcripts, regular competitive intel scans, and a context index to identify gaps and issues in your messaging and content. 

1. **[Sales calls](sales-calls/)**: Give context-builder your sales call transcripts (or connect a tool like Granola) and it will build clean, formatted summaries that pull information marketers care about
2. **[Competitors](competitors/)**: Give context-builder your competitor list and it will track key changes on each one and alert you to the most important changes
3. **[Content index](content-index/)**: a record of what the company has published and the key messages. This is what context-builder uses to find gaps (without burning through tons of tokens every time). One important index here is customer proof which provides a simple template to track what customer proof you are authorized to use in what contexts. 
4. **[Issues](issues/)**: one table that scans across the other three and surfaces content and messaging that's mismatched, missing, or misaligned.


## Why it exists

This project is built and maintained by [Janessa Lantz](https://www.linkedin.com/in/janessalantz/) (that's me!). I built a communications team at HubSpot (post-IPO), built the dbt Labs marketing team from <$1M to close to $100M in revenue, and now work with earlier-stage companies as a fractional marketing leader and consultant. I use these templates in every client engagement. If anything here is useful for your own work, take it!

## How to use it

1. Make a **private** copy of this repo. Sales calls contain customer conversations and don't belong in a public fork.
2. Point an AI agent at it (Claude, ChatGPT, Grok, or another that can read and write a repo). The agent reads [AGENTS.md](AGENTS.md) for its instructions.
3. Say **"Set up context-builder."** The agent asks five questions, builds your first content index, installs each job as a skill, and schedules a weekly run that commits the updates and writes a [report](reports/). See [jobs/](jobs/) for what runs and when.

You can also run any job by hand: "Parse the new sales calls," "Run the weekly competitor update," "Update the content index," or "Find issues."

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
jobs/
  README.md                the jobs, the run order, and how to install them on your platform
  config.md                the setup answers every job reads
  setup.md                 one-time setup
  weekly-run.md            the scheduled automation that runs the four jobs below in order
  parse-sales-calls.md
  competitor-update.md
  build-content-index.md
  update-content-index.md
  find-issues.md
reports/
  README.md                what the weekly report contains
  report-template.md       the exact report format
  report-example.md        a finished report for Acme (fictional)
  YYYY-MM-DD.md            one report per weekly run
```

The earlier, larger version of this project (messaging canon, parser, analyzer, and design skills) is tagged [`v1`](https://github.com/janessa-lantz/context-builder/tree/v1).
