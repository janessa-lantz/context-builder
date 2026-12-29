# Job: weekly-run

**When:** Weekly, on the day and time in [config.md](config.md). This is the only job with its own schedule.

**Needs:** Access to the workspace, and the web. A transcript-source connector, a social scheduling tool, email, and Slack only if config turns them on.

**Reads:** [config.md](config.md), and whatever each step reads.

**Writes:** Whatever each step writes, plus this week's report in [reports/](../reports/).

## Steps

1. **Start from the latest.** In GitHub, pull the main branch.
2. **Run each job, in this order.** Each one saves its changes when it finishes, the way the workspace's setup file says.
   1. [parse-sales-calls](parse-sales-calls.md)
   2. [competitor-update](competitor-update.md)
   3. [update-content-index](update-content-index.md)
   4. [find-issues](find-issues.md)
   5. [suggest-blog-posts](suggest-blog-posts.md), if config turns blog ideas on
   6. [suggest-ceo-posts](suggest-ceo-posts.md), if config turns CEO posts on
3. **Write the report** for today's date in the format of [report-template.md](../reports/report-template.md), using the Report notes from each job, and save it. In GitHub, that's `reports/YYYY-MM-DD.md`, committed as `weekly-run <YYYY-MM-DD>: report`.
4. **Send the report** by email and to Slack if config turns them on. Send the "This week" section and the link to the full report, not the whole file.

If a job fails, record what failed in the report and go on to the next job. Stop only if the workspace can't be read or written.

## Done when

- [ ] Every job config turns on ran (the first four always do), or each failure is recorded in the report.
- [ ] The report is saved.
- [ ] The email and Slack messages went out, if they're turned on.

## Report

This job writes the report. See [reports/README.md](../reports/README.md).
