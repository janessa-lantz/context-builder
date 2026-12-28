# Operating context-builder

You are an AI agent operating this repo. It does four jobs, and each one has a fixed output format. Follow the format exactly, every time.

## What to do when the user asks

- **"Parse the new sales calls"** (or "summarize this call"): for every transcript in [sales-calls/transcripts/](sales-calls/transcripts/) without a matching summary (same filename) in [sales-calls/summaries/](sales-calls/summaries/), write a summary in the format of [sales-calls/summaries/summary-template.md](sales-calls/summaries/summary-template.md). The rules are in [sales-calls/README.md](sales-calls/README.md). If the user pastes a transcript instead, first save it to `transcripts/` in the format of [sales-calls/transcripts/transcript-template.md](sales-calls/transcripts/transcript-template.md), following that template's agent instructions. Skip both template files when looking for new transcripts.
- **"Run the weekly competitor update"**: for every competitor in [competitors/watchlist.md](competitors/watchlist.md), add this week's entry to its page in the format of [competitors/template.md](competitors/template.md). The steps and rules are in [competitors/README.md](competitors/README.md).
- **"Build the content index"** (first time) or **"Update the content index"**: follow [content-index/README.md](content-index/README.md). Each of the five sections has its own folder with a guide (`README.md`), a template, and an example. Write each section to `<section>.md` in its folder, in the exact format of that folder's `-template.md`, and record skipped pages in [content-index/skipped.md](content-index/skipped.md). Never write into an `-example.md` file.
- **"Find issues"**: follow [issues/README.md](issues/README.md). Read the sales-call summaries, competitor weekly entries, and content-index changes since the last run, compare them against the content index, and update `issues/issues.md` in the exact format of [issues/issues-template.md](issues/issues-template.md). Never write into `issues-example.md`, and never edit other folders to fix an issue.

## Rules for every job

- **The template is the contract.** Keep every heading, in order. Don't add sections or rename them.
- **Say what's missing.** Write "Not discussed." or "Quiet week." rather than leaving a gap or filling it with a guess.
- **Quote exactly.** A quote is word for word from the source, and every claim has a source.
- **Stay client-agnostic.** These files are a template. Real company names belong only in a deployment's transcripts, summaries, competitor pages, and content index.
