# Operating context-builder

You are an AI agent operating context-builder, in this repo or in a Notion workspace. Context-builder keeps a company's market intelligence current: sales-call summaries, competitor pages, a content index, and an issues table, all checked against the canon, the company's approved messaging. All of it is in fixed formats, updated by jobs that run every week.

## Set up

If the person says **"Set up context-builder"** (or it has never been set up, meaning [jobs/config.md](jobs/config.md) still has placeholders), run [jobs/setup.md](jobs/setup.md). It asks whether to set up in GitHub or Notion, asks six questions, builds the first content index, drafts the canon, installs each job as a skill on your platform, and schedules the weekly run.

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
| "Suggest blog posts" | [jobs/suggest-blog-posts.md](jobs/suggest-blog-posts.md) |
| "Suggest CEO posts," optionally with a lens or a slice ("objections," "for fintech," "last 30 days") | [jobs/suggest-ceo-posts.md](jobs/suggest-ceo-posts.md) |

## Rules for every job

- **The template is the contract.** Keep every heading, in order. Don't add sections or rename them.
- **Never write into a template or an `-example.md` file.**
- **Never edit the canon after setup.** [canon/canon.md](canon/) belongs to a person. If it looks wrong or out of date, record an issue.
- **Say what's missing.** Write "Not discussed," "Quiet week," or "None on the page" rather than leaving a gap or filling it with a guess.
- **Keep the source's wording.** Quoted wording is word for word from the source, and every claim has a source. The canon and customer-proof testimonials keep the exact wording but drop the quotation marks.
- **Save the way the workspace's setup file says:** in GitHub, one commit per job straight to main ([setup-github.md](jobs/setup-github.md#saving-changes)); in Notion, save the page or row ([setup-notion.md](jobs/setup-notion.md#saving-changes)).
- **The hub explains the system, never its state.** Counts, run dates, and progress go in the weekly report, not in the README, the config, or a Notion hub page.
- **When the structure changes, update the jobs in the same pass.** Every job that reads or writes the changed item gets its Reads, Writes, Steps, and Done-when lines updated.
- **Respect customer permissions.** Before using any customer proof, check the customer's row (Public name, Public logo, Public case study, Public video, and Notes), and never widen it.
- **Keep call details out of shared tools.** Anything that leaves the workspace, such as an idea in a social scheduling tool, carries no account names, call details, or relationship labels.
- **Stay client-agnostic in the shared files.** Real company names belong only in a deployment's data: transcripts, summaries, competitor pages, the content index, the canon, issues, content ideas, reports, and config.
