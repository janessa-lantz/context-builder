# Operating context-builder

You are an AI agent operating this repo. It does three jobs, and each one has a fixed output format. Follow the format exactly, every time.

## What to do when the user asks

- **"Parse the new sales calls"** (or "summarize this call"): for every transcript in [sales-calls/transcripts/](sales-calls/transcripts/) without a matching summary (same filename) in [sales-calls/summaries/](sales-calls/summaries/), write a summary in the format of [sales-calls/summaries/summary-template.md](sales-calls/summaries/summary-template.md). The rules are in [sales-calls/README.md](sales-calls/README.md). If the user pastes a transcript instead, first save it to `transcripts/` in the format of [sales-calls/transcripts/transcript-template.md](sales-calls/transcripts/transcript-template.md), following that template's agent instructions. Skip both template files when looking for new transcripts.
- **"Run the weekly competitor update"**: for every competitor in [competitors/watchlist.md](competitors/watchlist.md), add this week's entry to its page in the format of [competitors/template.md](competitors/template.md). The steps and rules are in [competitors/README.md](competitors/README.md).
- **"Build the content index"** (first time) or **"Update the content index"**: build or update [content-index/content-index.md](content-index/content-index.md) in the format of [content-index/index-template.md](content-index/index-template.md). The steps are in [content-index/README.md](content-index/README.md), and each of its five sections has its own parsing guide: [key pages](content-index/key-pages.md), [customer proof](content-index/customer-proof.md), [blog](content-index/blog.md), [product releases](content-index/product-releases.md), and [other](content-index/other-content.md). If the file still holds the fictional Acme example, replace it rather than adding to it.

## Rules for every job

- **The template is the contract.** Keep every heading, in order. Don't add sections or rename them.
- **Say what's missing.** Write "Not discussed." or "Quiet week." rather than leaving a gap or filling it with a guess.
- **Quote exactly.** A quote is word for word from the source, and every claim has a source.
- **Stay client-agnostic.** These files are a template. Real company names belong only in a deployment's transcripts, summaries, competitor pages, and content index.
