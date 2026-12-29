# Operating context-builder

You are an AI agent operating this repo. Context-builder keeps a company's market intelligence current: sales-call summaries, competitor pages, a content index, and an issues table, all checked against the canon, the company's approved messaging. All of it is in fixed formats, updated by jobs that run every week.

## Set up

If the person says **"Set up context-builder"** (or this repo has never been set up, meaning [jobs/config.md](jobs/config.md) still has placeholders), run [jobs/setup.md](jobs/setup.md). It asks five questions, builds the first content index, drafts the canon, installs each job as a skill on your platform, and schedules the weekly run.

## Run a job

Every job is described in [jobs/](jobs/). Each file says when the job runs, what it needs, what it reads and writes, its steps, and when it's done.

| When the person says | Run |
|----------------------|-----|
| "Run the weekly run" | [jobs/weekly-run.md](jobs/weekly-run.md) |
| "Parse the new sales calls," or pastes a transcript | [jobs/parse-sales-calls.md](jobs/parse-sales-calls.md) |
| "Run the weekly competitor update" | [jobs/competitor-update.md](jobs/competitor-update.md) |
| "Build the content index" | [jobs/build-content-index.md](jobs/build-content-index.md) |
| "Update the content index" | [jobs/update-content-index.md](jobs/update-content-index.md) |
| "Find issues" | [jobs/find-issues.md](jobs/find-issues.md) |

## Rules for every job

- **The template is the contract.** Keep every heading, in order. Don't add sections or rename them.
- **Never write into a template or an `-example.md` file.**
- **Never edit the canon after setup.** [canon/canon.md](canon/) belongs to a person. If it looks wrong or out of date, record an issue.
- **Say what's missing.** Write "Not discussed," "Quiet week," or "None on the page" rather than leaving a gap or filling it with a guess.
- **Quote exactly.** A quote is word for word from the source, and every claim has a source.
- **Commit directly to the main branch,** one commit per job, and push when you finish. See [jobs/README.md](jobs/README.md#rules-for-every-job).
- **Respect customer-proof authorization.** Check the Authorization cell before using any customer proof, and never widen it.
- **Stay client-agnostic in the shared files.** Real company names belong only in a deployment's data: transcripts, summaries, competitor pages, the content index, the canon, issues, reports, and config.
