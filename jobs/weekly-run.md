# Job: weekly-run

**When:** Weekly, on the day and time in [config.md](config.md). This is the only job with its own schedule.

**Needs:** Read and write access to the repo, and the web. A transcript-source connector, email, and Slack only if config turns them on.

**Reads:** [config.md](config.md), and whatever each step reads.

**Writes:** Whatever each step writes, plus this week's report in [reports/](../reports/).

## Steps

1. **Pull the latest** from the main branch.
2. **Run each job, in this order.** Each one commits and pushes when it finishes.
   1. [parse-sales-calls](parse-sales-calls.md)
   2. [competitor-update](competitor-update.md)
   3. [update-content-index](update-content-index.md)
   4. [find-issues](find-issues.md)
3. **Write the report** to `reports/YYYY-MM-DD.md` in the format of [report-template.md](../reports/report-template.md), using the Report notes from each job. Commit it with the message `weekly-run <YYYY-MM-DD>: report`, and push.
4. **Send the report** by email and to Slack if config turns them on. Send the "This week" section and the link to the full report, not the whole file.

If a job fails, record what failed in the report and go on to the next job. Stop only if the repo can't be read or written.

## Done when

- [ ] All four jobs ran, or each failure is recorded in the report.
- [ ] The report is committed and pushed.
- [ ] The email and Slack messages went out, if they're turned on.

## Report

This job writes the report. See [reports/README.md](../reports/README.md).
