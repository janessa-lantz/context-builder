# Job: setup

**When:** Once, when someone says "Set up context-builder."

**Needs:** Read and write access to the repo, the web, and a person to answer questions. To install the schedule, the platform also needs skills and scheduled tasks (see [Installing on your platform](README.md#installing-on-your-platform)).

**Reads:** [jobs/](.), every folder README.

**Writes:** [config.md](config.md), [competitors/watchlist.md](../competitors/watchlist.md), the five content-index sections, and the skills and schedule on the platform.

## Steps

1. **Check that the repo is private.** Sales calls and customer proof don't belong in public. If the repo is public, or you can't tell, stop and ask the person to make it private first.
2. **Ask the five questions,** one message at a time:
   1. "What's the company, and what's its website? Include any separate blog, docs, or changelog domains."
   2. "Which competitors should I track? Give me names, and websites if you have them."
   3. "Where do your sales call transcripts come from? You can drop them into a folder, or I can pull them from a connected meeting-notes tool or call recorder."
   4. "What day and time should the weekly run happen, and in what time zone?"
   5. "The weekly report is always saved as markdown in the repo. Do you also want it emailed, posted to Slack, both, or neither? If so, to which address or channel?"
3. **Write [config.md](config.md)** with the answers, plus today's date and the platform you're on.
4. **Check the connections.** For each thing the answers need (the transcript source, email, Slack, the web), check that you can use it. If you can't, tell the person what's missing and how to connect it, and record "Not connected" in config.
5. **Fill the watchlist.** For each competitor, find its homepage, pricing page, and blog or changelog, and add a row to [competitors/watchlist.md](../competitors/watchlist.md). Remove the placeholder and fictional Ledgerly rows.
6. **Build the content index** with [build-content-index](build-content-index.md).
7. **Remove the fictional data files:** `sales-calls/transcripts/2026-11-12-globex.md`, `sales-calls/summaries/2026-11-12-globex.md`, and `competitors/ledgerly.md`. Otherwise the jobs would count them as real calls and competitors. Keep every `-example.md` file. They're reference only, and the jobs never read them as data.
8. **Install the jobs.** Create one skill per job file, and one schedule for [weekly-run](weekly-run.md) on the configured day and time. If the platform can't schedule a job that writes to the repo, explain the [fallback](README.md#installing-on-your-platform) and ask the person how they want to proceed.
9. **Do a first run.** Run [weekly-run](weekly-run.md) once now, so the person sees a real report.

## Done when

- [ ] config.md has no placeholders left, except settings the person turned down.
- [ ] Every competitor has a watchlist row with at least a homepage.
- [ ] All five content-index sections exist as `<section>.md` files.
- [ ] The fictional data files are deleted.
- [ ] Each job is installed as a skill, and weekly-run is scheduled, or the person has agreed to the fallback.
- [ ] The first weekly report is in [reports/](../reports/).

## Report

Tell the person what was set up, what isn't connected yet, when the first scheduled run will happen, and where to find the first report.
