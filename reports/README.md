# Reports

One markdown report per weekly run, written by [weekly-run](../jobs/weekly-run.md) to `reports/YYYY-MM-DD.md` in the format of [report-template.md](report-template.md). See [report-example.md](report-example.md) for a finished one.

The report is always saved here. If [config](../jobs/config.md) turns them on, the "This week" section and a link to the full report are also emailed and posted to Slack.

## What goes in it

- **This week:** three to five bullets on what matters most. The person reading should be able to stop here.
- **Needs a human:** anything the agent couldn't or shouldn't decide: customer proof that needs approval, a connector that failed, a `high` issue to act on.
- **One section per job,** built from each job's Report notes.
- **Run log:** each job's status and commit message.

## Rules

- **Lead with what changed,** not with what was checked. A quiet week says so in one line.
- **Link everything** to the file in the repo where the detail lives.
- **Never leave out a failure.** If a job failed, the run log says what failed and why.
