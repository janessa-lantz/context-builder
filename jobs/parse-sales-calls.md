# Job: parse-sales-calls

**When:** Step 1 of [weekly-run](weekly-run.md), or on demand ("Parse the new sales calls," or a pasted transcript).

**Needs:** Access to the workspace. A connector to the transcript source, if config names one.

**Reads:** [config.md](config.md), [sales-calls/README.md](../sales-calls/README.md), both templates, and `sales-calls/transcripts/`.

**Writes:** New files in `sales-calls/transcripts/` and `sales-calls/summaries/`.

## Steps

1. **Collect new transcripts.**
   - If config's transcript source is a connected tool, pull every call since the last run that matches "Which calls count." Save each one to `sales-calls/transcripts/YYYY-MM-DD-account-name.md`, following the agent instructions in [transcript-template.md](../sales-calls/transcripts/transcript-template.md).
   - If someone pasted a transcript, save it the same way.
   - If the source is `folder`, use what's already there.
2. **Find the transcripts that need a summary:** every file in `sales-calls/transcripts/` with no summary of the same name in `sales-calls/summaries/`. Skip the template and example files.
3. **Write one summary per transcript,** in the exact format of [summary-template.md](../sales-calls/summaries/summary-template.md), following the rules in [sales-calls/README.md](../sales-calls/README.md).
4. **Save:** in GitHub, commit and push `parse-sales-calls <YYYY-MM-DD>: <N> new summaries`.

## Done when

- [ ] Every transcript has a summary with the same filename.
- [ ] Every Killer Quote appears word for word in its transcript.
- [ ] Every competitor named on a call is listed under Competition.
- [ ] Every heading matches [summary-template.md](../sales-calls/summaries/summary-template.md), in order.
- [ ] Every follow-up has an owner and a date, or says "No owner or date set."

## Report

The number of new calls, one line per call (account, stage, and the one thing worth knowing), and any call that couldn't be parsed and why.
