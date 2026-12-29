# Job: setup

**When:** Once, when someone says "Set up context-builder."

**Needs:** Access to the workspace, the web, and a person to answer questions. To install the schedule, the platform also needs skills and scheduled tasks (see [Installing on your platform](README.md#installing-on-your-platform)).

**Reads:** [jobs/](.), every folder README, and the setup file for the chosen workspace: [setup-github.md](setup-github.md) or [setup-notion.md](setup-notion.md).

**Writes:** [config.md](config.md), the competitor watchlist, the five content-index sections, the first draft of the canon, the content-ideas folders or databases if they're turned on, and the skills and schedule on the platform.

This file covers the steps that are the same everywhere. The workspace's setup file says where each thing lives, how it's displayed, and how changes are saved. The formats and rules in every folder's README apply in both.

## Steps

1. **Ask where context-builder should live:** "Should I set this up in this GitHub repo or in Notion?" Then read that workspace's setup file, and do its "Before you start" steps.
2. **Ask the six questions,** one message at a time:
   1. "What's the company, and what's its website? Include any separate blog, docs, or changelog domains."
   2. "Which competitors should I track? Give me names, and websites if you have them."
   3. "Where do your sales call transcripts come from? You can drop them in by hand, or I can pull them from a connected meeting-notes tool or call recorder."
   4. "What day and time should the weekly run happen, and in what time zone?"
   5. "The weekly report is always saved in the workspace. Do you also want it emailed, posted to Slack, both, or neither? If so, to which address or channel?"
   6. "Do you want weekly content ideas from your sales calls? I can suggest blog posts, posts for your CEO, both, or neither. For blog ideas, do you already keep a content library I should add to? For CEO posts, whose name do they go out under, on which channels, and do you draft them in a social scheduling tool I can connect to?"
3. **Build the structure** the workspace's setup file describes, including the hub.
4. **Write the config** with the answers. Only settings a job reads go in it. Leave out setup dates and progress.
5. **Check the connections.** For each thing the answers need (the transcript source, a content library or social scheduling tool, email, Slack, the web), check that you can use it. If you can't, tell the person what's missing and how to connect it, and leave that setting off the config until it works.
6. **Fill the watchlist.** For each competitor, find its homepage, pricing page, and blog or changelog, and add a row to the [competitor watchlist](../competitors/watchlist.md).
7. **Build the content index** with [build-content-index](build-content-index.md): list the key pages, and build customer proof with one row per customer.
8. **Draft the canon.** Follow "Drafting the first canon" in [canon/README.md](../canon/README.md). Then ask the person to review it, one component at a time, and tell them that agents won't edit it again.
9. **Install the jobs.** Create one skill per job in [the jobs table](README.md#the-jobs), and one schedule for [weekly-run](weekly-run.md) on the configured day and time. If the platform can't schedule a job that writes to the workspace, explain the [fallback](README.md#installing-on-your-platform) and ask the person how they want to proceed.
10. **Do a first run.** Run [weekly-run](weekly-run.md) once now, so the person sees a real report.

## Done when

- [ ] The workspace's own done-when checks pass.
- [ ] The config has no placeholders left, except settings the person turned down.
- [ ] The hub explains the system and reports none of its state: no counts, run dates, or setup progress.
- [ ] Every competitor has a watchlist row with at least a homepage.
- [ ] Every key page is listed with its URL.
- [ ] Customer proof has one row per customer.
- [ ] The canon exists, and every component is `draft`.
- [ ] Each job is installed as a skill, and weekly-run is scheduled, or the person has agreed to the fallback.
- [ ] The first weekly report is saved.

## Report

Tell the person what was set up, which canon components need their review, what isn't connected yet, when the first scheduled run will happen, and where to find the first report.
