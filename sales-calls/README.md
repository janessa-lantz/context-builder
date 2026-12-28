# Sales calls

Every sales call becomes one summary in the same format, so a quarter of calls can be read side by side.

## See an example first

Each folder holds its template and one fictional example of the same call: the [raw transcript](transcripts/2026-11-12-globex.md) and the [summary](summaries/2026-11-12-globex.md) the agent writes from it. Read the two side by side to see exactly how a call gets structured. Delete both files when you set up your own copy.

## How to run it

1. Save the transcript in [transcripts/](transcripts/) in the format of [the transcript template](transcripts/transcript-template.md), named `YYYY-MM-DD-account-name.md`. Any source works: a call recorder export, a meeting-notes tool, or pasted text. When an agent saves it, the template tells the agent to fill in the source details and remove small talk.
2. Ask your agent: **"Parse the new sales calls."**
3. The agent writes one summary per transcript to [summaries/](summaries/), using the same filename, in the exact format of [the summary template](summaries/summary-template.md).

A transcript counts as new when it has no summary with the same filename yet.

## Rules for the summary

- **Follow the template exactly.** Keep every heading, in order, even when the section is empty. Don't add sections.
- **Say when something wasn't covered.** Use "Not discussed." or "Not identified." rather than leaving a section blank or guessing, so a reader knows you looked.
- **Quote verbatim.** Killer Quotes are the prospect's exact words, never a paraphrase. Fix only obvious transcription errors, and say so.
- **The prospect's words beat the seller's.** When the seller describes the product, record it as the seller's claim, under Interesting Tidbits if it's unconfirmed. Seller framing is not approved messaging.
- **Every competitor goes under Competition**, including an internal build or "do nothing." Note what the prospect said about each one. The weekly [competitor](../competitors/) run picks these up.
- **One call per summary.** Never mention another call, customer, or prospect by name inside a summary, even when the link seems obvious. Patterns across calls are a separate review.
- **How they heard about the company means first touch:** how they originally found the company, not how they got to this meeting.
- **No invention.** If a MEDDPICC element wasn't said, don't infer it from the account's size or industry.

## Before you finish

- The title line, metadata block, and every section heading match [the summary template](summaries/summary-template.md).
- Every quote under Killer Quotes appears word for word in the transcript.
- Every vendor or alternative named on the call is listed under Competition.
- Follow-ups have an owner and a date, or say "No owner or date set."

> **Private data.** Transcripts and summaries hold customer conversations. Keep them in a private copy of this repo, never in a public fork.
