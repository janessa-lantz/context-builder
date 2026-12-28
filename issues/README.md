# Issues

## Purpose

One table of the places where the company's content and messaging need attention. The agent builds it by scanning across the three other folders: [sales calls](../sales-calls/), [competitors](../competitors/), and the [content index](../content-index/). It surfaces what's **mismatched**, **missing**, or **misaligned** so a human can decide what to fix.

## What's in it

```
issues-template.md      the exact table format
issues-example.md       a finished table for Acme (fictional)
issues.md               the live table, created on the first run
```

The [find-issues](../jobs/find-issues.md) job follows "The run" below once a week, after the other jobs.

## See the example

[issues-example.md](issues-example.md) has seven issues built entirely from the other fictional examples, covering all three kinds, every confidence level, and one closed issue.

## The three kinds of issue

| Kind | Definition | What it compares | Example |
|------|------------|------------------|---------|
| **mismatched** | How the market talks about something doesn't match how the company talks about it. | What prospects say on sales calls and what competitors claim, against the company's key pages. | Prospects call the product "AP automation," but the homepage calls it a "spend platform." Or a competitor's new headline makes the same claim as the company's. |
| **missing** | The market asks for something the company hasn't published. | Questions, objections, use cases, and competitor claims, against everything in the content index. | Prospects keep asking about SOC 2, and no page in the content index covers security. |
| **misaligned** | The company's own content disagrees with itself. | Any part of the content index against the key pages, or two key pages against each other. Also customer proof used somewhere its authorization doesn't allow. | The pricing page lists a feature as Enterprise-only, but a blog post says every plan has it. |

Each issue has exactly one kind. If a finding seems to fit two, pick the one that names the fix: missing means "publish something," misaligned means "make our content agree," and mismatched means "change how we say it."

## The run

1. **Gather what's new** since the `Last run` date at the top of `issues.md`:
   - **Sales-call summaries:** read Identify Pain, Decision Criteria, Competition, Killer Quotes, and the marketing topics.
   - **Competitor weekly entries:** read every row, especially `messaging`, `product`, `pricing`, and `buyer`.
   - **Content index changes:** read new or changed entries in every section, including Changes lines on key pages and new customer-proof rows.
2. **Compare each new item against the content index.**
   - Does the company already say this, in the same terms? If it says it differently, that's **mismatched**.
   - Does any entry in the content index answer it? If nothing does, that's **missing**.
   - Does this entry agree with the key pages and with customer-proof authorization? If not, that's **misaligned**.
3. **Update the table.** If a finding matches an existing open issue, add the new evidence and raise the confidence if the pattern has grown. If it matches nothing, add a new issue at `low`.
4. **Leave closed issues closed.** Never reopen an `actioned` or `dismissed` issue. If the same problem comes back, open a new issue and mention the old ID.
5. **Stamp the dates.** Set `Last updated` on every issue you touched, and `Last run` at the top of the file.

## The row for each issue

| Column | What to write |
|--------|---------------|
| **ID** | `iss-NNN`, numbered in order. Never reuse an ID. |
| **Kind** | `mismatched`, `missing`, or `misaligned`. |
| **Issue** | One sentence that names the gap or conflict. |
| **Evidence** | Links to every source: sales-call summaries (with the section), competitor pages (with the week), and content-index entries. Quote the key words. |
| **Sources** | Which folders the evidence comes from: `sales-calls`, `competitors`, `content-index`. |
| **Confidence** | `low`, `medium`, or `high` (see below). |
| **Affects** | The page or content-index entry that would change if this were fixed, or "New content" for a missing issue. |
| **Suggested fix** | One sentence. A suggestion for a human to judge, not a decision. |
| **Status** | `open`, `actioned`, or `dismissed`. Only a human changes it from `open`. |
| **First seen** | The date the issue was opened, `YYYY-MM-DD`. |
| **Last updated** | The date evidence or status last changed. |

## Confidence

- **low:** one piece of evidence so far. Watch for it again.
- **medium:** two or three pieces of evidence, or evidence from two different folders.
- **high:** four or more pieces of evidence, or evidence from all three folders. Also use `high` for a misaligned issue you can verify directly on the pages, such as two pages stating different prices.

## Rules

- **Patterns, not one-offs.** The same finding in five sales calls is one issue with five pieces of evidence, not five issues.
- **Evidence or it doesn't go in.** Every issue links to at least one source. No issue comes from a hunch.
- **Quote, don't paraphrase,** when the exact words are the point, as with a mismatched term or a conflicting price.
- **Find problems, don't fix them.** The agent never edits a key page, a content-index entry, or customer proof to resolve an issue. It records the issue, and a human decides.
- **Humans can seed issues.** A person can add a row by hand. The agent then looks for evidence in past summaries, competitor pages, and the content index, and tracks the issue from then on.
- **Respect authorization.** When an issue involves customer proof, check its Authorization cell. Proof used where it isn't allowed is always a misaligned issue at `high`.
