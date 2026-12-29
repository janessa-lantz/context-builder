# Canon

## Purpose

The company's approved messaging: what it says about itself, written down once. The content index records what the company *has* published. The canon records what it *means* to say. Every other folder gets checked against it. Issues are found by comparing what the market says, and what the company has published, against the canon.

The canon belongs to a person. An agent drafts it once during setup, and after that only a human edits it.

## What's in it

```
canon-template.md       the exact format, with all twelve components
canon-example.md        a finished canon for Acme (fictional)
canon.md                the live canon, drafted during setup
```

## See the example

[canon-example.md](canon-example.md) is Acme's canon. Most components are approved, two are still drafts, and one hasn't been defined yet, which is how a real canon looks a few weeks after setup.

## The twelve components

| Group | Component | What it holds |
|-------|-----------|---------------|
| Who we are | **point-of-view** | What the company believes is changing in the world, and why that makes its success inevitable. |
| | **positioning** | What the company does, who it's for, and why it does it better, in one or two sentences. |
| | **company-description** | The boilerplate: a one-liner, a 50-word version, and a 100-word version. |
| What we do | **category** | The name for what the product is, as the company wants buyers to say it. |
| | **products** | Each product, in one line, and how they fit together. |
| | **value-proposition** | The one-line promise, then the two to four kinds of value behind it. |
| | **differentiators** | The few things the company does that competitors don't, each with the proof that backs it. |
| Who it's for | **icp** | The accounts the company sells to: size, industry, systems, and the trigger that starts a search. |
| | **buying-committee** | Each role in the deal: title, what they care about, and their usual objection. |
| Proof | **proof-points** | The claims the company backs with customer proof or numbers, each linked to its row in [customer proof](../content-index/customer-proof/) and its authorization. |
| Pricing | **pricing-and-packaging** | How the company charges, the tiers, and what changes between them. |
| Themes | **themes** | The two to four subjects the company wants to be known for, which its content is built around. |

## Each component

Every component has a status line, then the statement.

- **Status:** `draft` (written by the agent and not reviewed yet), `approved` (a person has signed off), or `not defined` (nothing on the site to draft from, and no person has written it yet).
- **Source:** where the draft came from (a key page, with the quote), or `human` if a person wrote it.
- **Last reviewed:** the date a person last checked it.

## Drafting the first canon

During [setup](../jobs/setup.md), after the content index is built:

1. Copy [canon-template.md](canon-template.md) to `canon.md`.
2. Fill each component from the key pages, quoting the page word for word and naming it as the source. Mark every component `draft`.
3. For **proof-points**, use only customer proof whose authorization is `public` or `sales-only`, and copy the authorization into the line.
4. If the key pages say nothing for a component, mark it `not defined` and leave the statement empty. Don't infer one.
5. Tell the person the canon is drafted and needs their review.

## Rules

- **Only a human edits the canon after setup.** Agents read it and never write to it. When an agent thinks the canon is wrong or out of date, it records an issue.
- **Approval is a person's call.** Only a person changes a status to `approved`.
- **Draft from the site, never from memory.** Every drafted line is a quote from a key page, with its source.
- **A draft still counts.** find-issues checks content against `draft` components too, and says so in the issue, so a person knows the comparison rests on unreviewed messaging.
- **Respect authorization.** A proof point carries the authorization of the customer proof it comes from. A proof point that's `sales-only` must never be used on the website.
