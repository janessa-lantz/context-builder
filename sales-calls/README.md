# Sales calls

## Purpose

Every sales call becomes one summary in the same format, so a quarter of calls can be read side by side. The summaries feed the competitor pages (every competitor a prospect names) and the [issues](../issues/) table (questions and objections the company's content doesn't answer yet).

## What's in it

```
transcripts/
  transcript-template.md   the transcript format, with agent instructions
  transcript-example.md    a fictional call
  YYYY-MM-DD-account.md    one transcript per call
summaries/
  summary-template.md      the exact summary format
  summary-example.md       the summary of the fictional call
  YYYY-MM-DD-account.md    one summary per transcript, with the same filename
```

The [parse-sales-calls](../jobs/parse-sales-calls.md) job collects transcripts and writes the summaries. A transcript counts as new when there's no summary with the same filename. Template and example files are never treated as calls.

## See the example

Read the [example transcript](transcripts/transcript-example.md) next to its [summary](summaries/summary-example.md) to see exactly how a call gets structured.

## Rules

- **Follow the template exactly.** Keep every heading, in order, even when the section is empty. Don't add sections.
- **Say when something wasn't covered.** Use "Not discussed." or "Not identified." rather than leaving a section blank or guessing, so a reader knows you looked.
- **Quote verbatim.** Killer Quotes are the prospect's exact words, never a paraphrase. Fix only obvious transcription errors, and say so.
- **The prospect's words beat the seller's.** When the seller describes the product, record it as the seller's claim, under Interesting Tidbits if it's unconfirmed. Seller framing is not approved messaging; that lives in the [canon](../canon/).
- **Every competitor goes under Competition**, including an internal build or "do nothing." Note what the prospect said about each one.
- **One call per summary.** Never mention another call, customer, or prospect by name inside a summary, even when the link seems obvious. Patterns across calls belong in [issues](../issues/).
- **How they heard about the company means first touch:** how they originally found the company, not how they got to this meeting.
- **No invention.** If a MEDDPICC element wasn't said, don't infer it from the account's size or industry.
- **Follow-ups need an owner and a date,** or say "No owner or date set."
- **Private data.** Transcripts and summaries hold customer conversations. Keep them in a private workspace, never a public one.
