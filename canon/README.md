# Canon

## Purpose

The company's approved messaging: what it says about itself, written down once. The content index records what the company *has* published. The canon records what it *means* to say. Every other folder gets checked against it. Issues are found by comparing what the market says, and what the company has published, against the canon.

The canon belongs to a person. An agent drafts it once during setup, and after that only a human edits it.

## What's in it

```
canon-template.md       the exact format, with all eleven components
canon-example.md        a finished canon for Acme (fictional)
canon.md                the live canon, drafted during setup
```

## See the example

[canon-example.md](canon-example.md) is Acme's canon a few weeks after setup: nine components approved and two still in draft.

## The eleven components

| Group | Component | What it holds | Draft it from |
|-------|-----------|---------------|---------------|
| Who we are | **point-of-view** | What changed in the market, why it's hard, and what builders must do differently. | The company's own long-form argument: the funding announcement post or the founder's launch post. Never a product or pricing page. |
| | **positioning** | What the company does, who it's for, and why it does it better, in one or two sentences. | The homepage. |
| | **company-description** | A one-liner, a 50-word version, and a 100-word version. | See [Company description](#company-description). |
| What we do | **category** | The name for what the product is, as the company wants buyers to say it. | The homepage and nav. |
| | **products** | Each product, in one line, and how they fit together. | The current product pages. |
| | **value-proposition** | The homepage's key messages, each with the customer results that prove it. | See [Value proposition](#value-proposition). |
| | **differentiators** | The few things the company does that competitors don't, each with the customer stories behind it. | See [Differentiators](#differentiators). |
| Who it's for | **icp** | The accounts the company sells to: size, industry, systems, and the trigger that starts a search. | Solution pages, pricing, and case studies. |
| | **buying-committee** | Each role in the deal: title, what they care about, and their usual objection. | Solution pages and sales-call summaries. |
| Proof | **customer-proof** | One row per customer, saying exactly what can be used in public. | See [Customer proof](#customer-proof). |
| Pricing | **pricing-and-packaging** | How the company charges, the tiers, and what changes between them. | The pricing page. |

## The component header

Every component opens with three lines, one under the other:

```
**Status:** draft
**Source:** [Homepage](https://example.com), H1 and subhead
**Last reviewed:** Not yet
```

- **Status:** `draft` or `approved`. Only a person approves a component, one component at a time. An agent never approves anything.
- **Approved components** show a green dot, `**Status:** 🟢 approved`, and Last reviewed is the date it was approved.
- **Draft components** show plain `draft`, and Last reviewed is `Not yet`.
- **Source:** link the exact page, then name the section the wording came from, such as "Homepage H1 and subhead" or "Pricing FAQ 4." For dated sources, such as blog posts and press releases, add the publish date. When a component draws on several pages, list each one.
- **The count at the top of the file** (approved and draft) changes whenever a status does.

## What stays off the canon

- **No discrepancy or audit notes.** A note like "the product page title still says X" goes in [issues](../issues/), never here.
- **No commentary on how a component was put together,** such as "No single page states the ICP, so this is assembled from…".
- **No quotation marks.** Keep the source's wording exactly, but drop the quote marks and any attribution on the line. The Source line is the only attribution.
- **No proof section apart from the claims.** Proof goes under the claim it supports, in value-proposition and differentiators, plus the customer-proof table.

## Point of view

- **Shape:** three short paragraphs.
  1. **The shift:** what changed in the market.
  2. **The problem:** why it's hard. Use the company's own name for the problem, if it has one.
  3. **The conclusion:** what builders must do differently.
- **Wording:** use the source's own sentences, in the brand's voice, not the first person.
- **Leave out:** the founder's personal story, funding details, and customer names.

## Company description

| Version | Source |
|---------|--------|
| One-liner | The homepage H1 and subhead. |
| About 50 words | The funding press release: the lead paragraph, the body, and the About section at the end. |
| About 100 words | The same press release sections. |

- **50 words:** what the company is, who uses it, what it lets them do, and what makes it different.
- **100 words:** the same, plus the problem, how the company solves it, and the full offering, then the founders and location.
- **Leave out anything that dates:** funding amounts, investors, round names, customer quotes, and metrics.
- **Use current product names.** If the press release uses an old name, use the name on the current product page.

## Value proposition

- **Source:** the homepage's key messages, meaning its section headlines.
- **Wording:** each headline with its full body copy, not one sentence picked out of it.
- **Proof:** under each claim, one sub-bullet per customer result. Link the customer's name to its case study and give one metric, for example `[Customer](case-study-url): 400+ engineering hours saved a year`.
- **A claim with no public metric** gets no sub-bullets.

## Differentiators

- **One sub-bullet per customer** under each differentiator. Link the customer's name to the proof, then write two or three sentences on how that customer's story supports the differentiator.
- **Write the summaries from public case studies.** No quotes.
- **No metrics.** The value proposition carries the numbers, and the differentiators carry the stories, so don't repeat a metric here.
- **No public proof?** Write "No public customer story speaks to this yet." Never leave it blank.

## Customer proof

A table under the Proof heading, with one row per customer. It's a summary of public use, built from the [customer proof](../content-index/customer-proof/) section of the content index, which keeps the full authorization record.

| Column | What goes in it |
|--------|-----------------|
| **Customer** | The company's name. |
| **Active** | `yes`, `no`, or `unknown`: whether it's a current customer. |
| **Public name** | `yes` or `no`: whether the name can be used in public. |
| **Public logo** | `yes` or `no`: whether the logo can be used in public. |
| **Public case study** | A link to the approved case study, or blank. |
| **Public video** | A link to the approved video, or blank. |
| **Notes** | How the name, logo, or story can be used: whether an approval is on record, any required naming (for example "Company (acquired by X)"), placement rules such as competitors that must never appear side by side, and what the website shows today. |

- **Links go only to approved, published assets,** never to drafts or internal files.
- **Include logo-only customers,** with only Public name and Public logo filled in.
- **Fill the table only from public sources.** Never decide whether a customer is Active from confidential sales-call data. If no public source says, write `unknown`.

## Other formatting

- **Link names that have their own pages.** When a component lists items with their own pages, such as the segments in the ICP, link each one.
- **Use current product names,** from the current product page, even where older pages use a different name.

## Drafting the first canon

During [setup](../jobs/setup.md), after the content index is built:

1. Copy [canon-template.md](canon-template.md) to `canon.md`.
2. Draft each component from the sources in the table above, following the section for that component. Mark every component `draft`, with Last reviewed `Not yet`.
3. If nothing published supports a component, leave it `draft`, write "Nothing published to draft this from yet," and say so in the setup report. Don't invent one.
4. Tell the person the canon is drafted and that each component needs their review.

## Rules

- **Only a human edits the canon after setup.** Agents read it and never write to it. When an agent thinks the canon is wrong or out of date, it records an issue.
- **Approval is a person's call,** one component at a time.
- **Draft from published content, never from memory.** Every drafted line keeps the source's own wording.
- **A draft still counts.** find-issues checks content against `draft` components too, and says so in the issue, so a person knows the comparison rests on unreviewed messaging.
- **Respect authorization.** Nothing goes on the canon as public proof unless the content index marks it `public`.
