# Reports

## Purpose

One markdown report per weekly run, so a person can see what changed and what needs them in a two-minute read.

## What's in it

```
report-template.md      the exact report format
report-example.md       a finished report for Acme (fictional)
YYYY-MM-DD.md           one report per weekly run
```

The [weekly-run](../jobs/weekly-run.md) job writes each report in the format of [report-template.md](report-template.md). The report is always saved here. If [config](../jobs/config.md) turns them on, the "This week" section and a link to the full report are also emailed and posted to Slack.

## See the example

[report-example.md](report-example.md) is the report for one week at Acme, built from the other fictional examples.

## What each report covers

- **This week:** three to five bullets on what matters most. The person reading should be able to stop here.
- **Needs a human:** anything the agent couldn't or shouldn't decide: customer proof that needs approval, canon components still waiting for review, a connector that failed, a `high` issue to act on.
- **One section per job,** built from each job's Report notes.
- **Run log:** each job's status and save message (the commit message, in GitHub).

## Rules

- **Lead with what changed,** not with what was checked. A quiet week says so in one line.
- **Link everything** to the file or page where the detail lives.
- **Never leave out a failure.** If a job failed, the run log says what failed and why.
