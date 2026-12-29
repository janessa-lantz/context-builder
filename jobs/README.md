# Jobs

The recurring work that keeps context-builder current. Each job is written so any agent (Claude, ChatGPT, Grok, or another) can install it as a **skill** (how to do the job) plus a **schedule** (when to run it), and then run it without a person in the loop.

New here? Ask your agent to **"Set up context-builder."** It follows [setup.md](setup.md), then the setup file for where context-builder will live: [setup-github.md](setup-github.md) for a GitHub repo, or [setup-notion.md](setup-notion.md) for Notion. Those two files say where each thing lives, how it's shown, and how changes are saved. Everything else, including every format and rule, is the same in both.

## The jobs

| Job | When | What it does |
|-----|------|--------------|
| [setup](setup.md) | Once | Asks where context-builder should live and six questions, builds the structure, writes [config.md](config.md), builds the first content index, drafts the canon, fills the watchlist, and installs everything below. |
| [build-content-index](build-content-index.md) | Once, during setup | Builds all five content-index sections from the company's site. |
| [weekly-run](weekly-run.md) | Weekly, on the day in config | The main automation. It runs the jobs below in order, then writes the report. |
| [parse-sales-calls](parse-sales-calls.md) | Weekly (step 1 of the weekly run), or on demand | Collects the week's transcripts and writes one summary per call. |
| [competitor-update](competitor-update.md) | Weekly (step 2), or on demand | Adds this week's entry to every competitor page. |
| [update-content-index](update-content-index.md) | Weekly (step 3), or on demand | Adds new content. The first run of each month also re-checks every key page. |
| [find-issues](find-issues.md) | Weekly (step 4), or on demand | Updates the issues table from everything that changed this week. |
| [suggest-blog-posts](suggest-blog-posts.md) | Weekly (step 5) if config turns it on, or on demand | Turns what buyers keep asking into blog ideas, adding evidence to existing ideas before creating new ones. |
| [suggest-ceo-posts](suggest-ceo-posts.md) | Weekly (step 6) if config turns it on, or on demand | Drafts post ideas for the CEO from sales calls and the CEO's best-performing posts, in a folder or a social scheduling tool. |

The order matters. Competitor updates read that week's sales-call summaries, find-issues reads everything, and the two suggest jobs read the issues find-issues just updated. That's why there's one weekly automation that runs the jobs in sequence, not separate schedules. Each job is still its own skill, so a person can run any one of them by itself.

## What every job file contains

- **When:** its schedule or trigger.
- **Needs:** the capabilities the agent must have.
- **Reads** and **Writes:** the files it uses and changes.
- **Steps:** what to do. The steps point to each folder's README rather than repeat it.
- **Done when:** a checklist that has to pass before the job counts as finished.
- **Report:** what the job adds to the weekly report.

## Installing on your platform

Install each job file in the table above as one skill on your platform, named after the file. [config.md](config.md), [setup-github.md](setup-github.md), and [setup-notion.md](setup-notion.md) are reference files that the jobs read, not skills. Then create one schedule for **weekly-run**, on the day and time in [config.md](config.md). The other jobs need no schedule of their own.

Platforms change quickly, so check what yours supports today:

| What the job needs | What to look for on your platform |
|--------------------|-----------------------------------|
| A skill | Reusable instructions the agent can load by name: a skill, a custom instruction set, a saved prompt, or a project file. In Claude Code, that's a skill in `.claude/skills/<job-name>/SKILL.md` that points to the job file. |
| A schedule | Scheduled or recurring tasks that start the agent without a person: a scheduled task, a routine, or a cron job. In Claude Code, use `/schedule`. |
| Read and write the workspace | In GitHub, access to the repo with permission to commit and push: a cloud agent needs a connection to GitHub, and a desktop agent needs the local folder. In Notion, a Notion connection that can create and edit pages and databases. |
| The web | Web search and page fetching, for competitor updates and the content index. |
| A transcript source | A connector to the meeting-notes tool or call recorder, if config names one. Otherwise, transcripts are dropped into `sales-calls/transcripts/` by hand. |
| A social scheduling tool | A connector that can read the CEO's posts and analytics and create ideas, only if config sends CEO post ideas there. Some of these connect only to a desktop agent, not a cloud schedule; if so, run suggest-ceo-posts by hand there. |
| Email or Slack | A connector that can send email or post to Slack, only if config turns them on. |

**If your platform can't do something,** say so during setup. Don't work around it. The most common gap is a schedule that can't write to the workspace. If that's the case, use the fallback below.

**Fallback for any platform:** run weekly-run from a cron job (or any scheduler) on a machine that has the repo checked out (or a Notion connection), using your agent's command-line mode with the prompt "Run the weekly-run job in jobs/weekly-run.md."

## Rules for every job

- **Save the way the workspace's setup file says.** In GitHub, that's one commit per job, straight to the main branch ([setup-github.md](setup-github.md#saving-changes)). In Notion, it's saving the page or row ([setup-notion.md](setup-notion.md#saving-changes)).
- **Never write into a template or an `-example` file, and never read an example as data.** Examples are reference only.
- **A failed step doesn't stop the run.** Record the failure in the report and go on to the next job. The one exception: if the workspace can't be read or written, stop.
- **Ask, don't guess, during setup.** During scheduled runs nobody is there to ask, so never guess. Record anything that needs a person under "Needs a human" in the report.
