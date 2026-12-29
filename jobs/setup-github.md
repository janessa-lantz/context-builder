# Setup: GitHub

How context-builder lives in a GitHub repo. Read this alongside [setup.md](setup.md), which has the steps that are the same everywhere.

## Before you start

1. **Check that the repo is private.** Sales calls and customer proof don't belong in public. If the repo is public, or you can't tell, stop and ask the person to make it private first.
2. **Check that you can commit and push** to the main branch.

## Where everything lives

The repo is the structure. Every folder holds a README, a template, an example, and the live file the jobs write.

| Item | Where it lives |
|------|----------------|
| The hub | [README.md](../README.md) explains the system, and [AGENTS.md](../AGENTS.md) gives the agent its instructions. |
| Config | [jobs/config.md](config.md) |
| Transcripts | `sales-calls/transcripts/`, one file per call |
| Call summaries | `sales-calls/summaries/`, one file per call |
| Competitors | `competitors/watchlist.md`, and one `<competitor>.md` page each |
| Key pages | `content-index/key-pages/key-pages.md`, a list of links |
| Customer proof | `content-index/customer-proof/customer-proof.md`, one row per customer, with an Assets section below the table |
| Blog, product releases, other | `<section>.md` in each content-index folder |
| Canon | `canon/canon.md` |
| Issues | `issues/issues.md` |
| Blog ideas | `content-ideas/blog/<key>.md`, one file per idea, or the content library config names |
| CEO post ideas | `content-ideas/ceo-posts/<key>.md`, one file per idea, or the social scheduling tool config names |
| Reports | `reports/YYYY-MM-DD.md` |

## How things are shown

- **Canon status:** approved components show a green dot: `**Status:** 🟢 approved`. Drafts show plain `draft`.
- **The three header lines** end in a backslash, so they render one under the other.
- **Tables** are markdown tables. Checkbox columns hold `yes` or `no`.

## Saving changes

- **Commit directly to the main branch,** one commit per job, with a message in the form `<job> <YYYY-MM-DD>: <what changed>` (for example, `parse-sales-calls 2026-11-23: 2 new summaries`).
- **Pull before you start, and push when you finish.** If the push is rejected because someone else pushed first, pull, re-apply your changes, and push once more. If it fails again, stop and say so in the report.

## Done when

- [ ] The repo is private.
- [ ] Every live file in the table above exists.
- [ ] README.md and config.md hold no counts, run dates, or setup progress.
