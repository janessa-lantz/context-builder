# Content ideas

## Purpose

Turn what the market keeps saying on sales calls into ideas for content: blog posts, and posts for the CEO to publish under their own name. Each idea builds up evidence week after week, so a person can see which topics buyers keep asking about and pick the strongest. Agents suggest ideas. People decide what gets written.

Both are optional. [Config](../jobs/config.md) turns each one on or off.

## What's in it

```
README.md               this file: the rules both kinds of idea share
blog/                   blog ideas, one file per idea
  README.md             the format, the statuses, and how ideas are matched
  blog-idea-template.md the exact format
  blog-idea-example.md  a finished idea for Acme (fictional)
ceo-posts/              post ideas for the CEO, one file per idea, or in a social tool
  README.md             the channels, the ways to find topics, and where ideas go
  ceo-post-template.md  the exact format
  ceo-post-example.md   a finished idea for Acme's CEO (fictional)
```

Two jobs write here: [suggest-blog-posts](../jobs/suggest-blog-posts.md) and [suggest-ceo-posts](../jobs/suggest-ceo-posts.md). In Notion, or when the team already keeps a content library or a social scheduling tool, the ideas live there instead (see [setup-notion.md](../jobs/setup-notion.md) and each section's README).

## Customers, prospects and partners

Label every call before using it. What a customer says about the company itself is account feedback, not market evidence.

| Relationship | How to tell | What counts as evidence |
|--------------|-------------|-------------------------|
| **Prospect** | Not a customer yet: discovery, demo, technical, or negotiating a first contract. | Their problems, needs, and objections, in their words. Fit decides whether it counts toward the signal. |
| **Customer** | Already pays the company: the summary says so, the stage is customer success, renewal, or expansion, or the account has a [customer-proof](../content-index/customer-proof/) row. | Problems in their own product and market. Never what they say about the company. |
| **Partner** | The stage or the summary says partner. | Their view of the market and of their own customers. Not the terms of the partnership. |
| **Customer's customer** | A call with a customer's own client, such as an onboarding call the company joins. | Problems in that business. Only the company's customer is named, and only in private evidence. |

- **Never use what a customer says about the company** (price, contract, renewal, usage, support, or roadmap) as evidence for an idea, even reworded as a general trend. On a renewal or negotiation call, treat everything commercial this way.
- **A customer's own deals are fine.** A customer describing a deal with its own prospect is evidence. Its deal with the company is not.
- **Account feedback goes in the report.** If a topic rests on what a customer says about the company, don't create an idea or add evidence. List it in the report under "Account feedback (not content)" for a person to pass on.
- **Praise is proof, not a topic.** A customer saying the product saved them time belongs in customer proof.
- **When it's unclear,** check customer proof and the account's earlier summaries. If it's still unclear, treat the account as a prospect and say so under Limits.

## Qualified calls first

A prospect's fit decides how much its call counts. Judge fit against the canon's [icp component](../canon/), plus anything config adds under **Qualified calls**.

- **Qualified:** matches the ICP. Its calls are the evidence, and only they count toward the signal.
- **Borderline:** matches some of it. Its calls can support an idea that qualified calls already carry, but never start one.
- **Not qualified:** left out, except for lines from the company's own people. Even then, a line only counts if a qualified buyer reacted to it.

Customers count like qualified prospects when they talk about their own product or market. Partner calls are context, never the main evidence.

## Signal

Every idea carries a signal: how strongly the market is asking for it.

- **low:** one piece of evidence.
- **medium:** two or three pieces, or evidence from two sources (sales calls, issues, competitors).
- **high:** four or more, or evidence from all three sources.

Count accounts, not calls: several calls with one account are one piece of evidence. Keep old evidence when adding new.

## Rules

- **Add before you create.** Evidence goes on an existing idea whenever the point is the same. A new idea is created only when nothing matches.
- **Evidence or it doesn't go in.** Every idea cites at least one source.
- **Quote, don't paraphrase.** Copy every quote from the transcript or the live page, never from a summary.
- **Calls are confidential.** Name an account only in private evidence, never in a title, an outline, or anything meant to be published. Keep pricing and deal terms out, including the company's own.
- **Respect customer permissions.** A customer can appear in published copy only if its customer-proof row allows it and a person approves.
- **Find, don't decide.** Only a person moves an idea forward, assigns it, or dismisses it. A dismissed idea is never raised again, as a new idea or as evidence on another one.
- **Follow the canon's wording.**
