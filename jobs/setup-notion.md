# Setup: Notion

How context-builder lives in a Notion workspace. Read this alongside [setup.md](setup.md), which has the steps that are the same everywhere. The formats and rules in each folder's README still apply: this file only says where each thing lives and how it's shown.

## Before you start

1. **Ask where the hub page should go,** and check that you can create pages and databases there.
2. **Check who can see it.** Sales calls and customer proof don't belong in a page shared outside the team. If the parent page is public, or you can't tell, stop and ask the person to restrict it first.
3. **Ask about databases the team already has,** such as a content library or a transcripts database from a meeting-notes tool. Link those rather than making copies.

## The hub page

One page, named "Context Builder," that explains how the system works. It never reports what the system looks like right now.

- **Keep on it:** the config table, the rules for every job, what each database holds, and what each job does.
- **Never put on it:** row counts ("12 summaries," "5 open issues"), run dates ("Last run," "first build"), approval counts ("9 approved, 2 draft"), change history ("themes removed on…"), setup progress ("Steps 1 to 6 done"), or notes about pending decisions.
- **The config table** holds only settings a job reads. Leave out rows that record state, such as "Set up on" or "Run day and time: Not set yet." Once the weekly run is scheduled, its day and time go back in as a setting.
- **State goes elsewhere.** Counts, run dates, and progress go in the weekly report, or on the page of the job that produced them.

## Databases

Under a **Databases** heading on the hub, list each one as a link to a full-page database, never as an inline table.

| Item | In Notion |
|------|-----------|
| Transcripts | A database with one row per call, listed under Databases next to Call Summaries. If the team's meeting-notes tool already keeps one, link it with a plain mention, and add no note about where it lives. |
| Call Summaries | A database, one row per call, with the summary as the row's page. |
| Competitors | A database, one row per competitor, with the profile and weekly log as the row's page. The watchlist columns are the database's properties. |
| Key Pages | A plain page that only lists links, under Databases next to the databases. Nothing else goes on it. |
| Customer Proof | A database, one row per customer. See below. |
| Blog, Product Releases, Other | One database each, with the columns from each section's template as properties. |
| Canon | A page, linked under Databases. |
| Issues | A database, one row per issue. |
| Blog Ideas | A database, one row per idea, with the idea as the row's page. If the team already keeps a content library, ideas go there as rows instead, using its existing fields and statuses, and the library is linked with a plain mention. |
| CEO Post Ideas | A database, one row per idea, with the idea as the row's page. If config sends ideas to a social scheduling tool, there's no database: list the tool on the hub instead. |
| Reports | A database, one row per weekly report. |

A database the team owns elsewhere, such as a content library, is linked with a plain mention. Don't add notes about where it lives.

## Customer Proof

- **Properties:** Customer (title), Active (select: yes, no, unknown), Public name (checkbox), Public logo (checkbox), Public case study (URL), Public video (URL), Notes (text).
- **Row page body:** a customer with more than a logo gets an Assets section on its row's page, with the case study and video links, each metric and where it appears, each testimonial and where it appears, and the logo placements. A logo-only customer has Notes only.
- **The canon has no Proof section.** Customer Proof is its own database, linked from the hub.

## The canon page

- **Intro note:** the note at the top says how the page was made and who approved it, and nothing else: "Agents draft this page from the company's key website pages. Each component's Source line links to the pages its wording came from. A person reviews every component and marks it approved." Leave out edit history, draft and edit dates, links to the databases used to build it, and the rules about who edits it, which belong on the hub and the job pages.
- **Status:** an approved component's Status line has a green background (`green_bg`). A draft's Status line is plain.
- **No counts.** The canon page and the hub don't count approved and draft components. The status on each component is the only record.

## Jobs

- **Each job is a page** under the hub, holding the job file's text: When, Needs, Reads, Writes, Steps, Done when, and Report.
- **When the structure changes,** update every job page that reads or writes the changed item in the same pass: its Reads, Writes, Steps, and Done-when lines.

## Saving changes

There are no commits in Notion. Where a job says to commit and push, save the page or row instead, and use the commit message as that job's line in the report's run log.

## Done when

- [ ] The hub lists every database under Databases as a link, with no inline tables.
- [ ] The hub holds no counts, run dates, setup progress, or change history.
- [ ] The config table holds only settings a job reads.
- [ ] Key Pages is a plain page of links.
- [ ] Customer Proof is a database with one row per customer, and the canon has no Proof section.
- [ ] The canon's intro note says only how it was made and who approves it.
