# Customer proof

The customer proof index is `customer-proof.md`, built from [customer-proof-template.md](customer-proof-template.md). See [customer-proof-example.md](customer-proof-example.md) for a finished one.

It has one row for every customer the company shows on its website, and says exactly what can be used in public. It's the section agents check first when a sales call asks "who else like us uses this?", and the one every job checks before it uses any proof.

## Where to look

The website only:

- The customers or case-studies page (`/customers`, `/case-studies`, `/customer-stories`) and every story linked from it.
- Logo bars, metrics, and testimonials on every key page.
- Customer-story posts on the blog. Index them here, not in the Blog section.
- Customer videos on the site or embedded from YouTube.

Approvals and restrictions that aren't on the website, such as a contract's publicity clause or an approval email, are recorded by a person in the Notes column.

## One row per customer

Never one row per asset. A customer with a logo, a quote, and a case study has one row.

| Column | What to write |
|--------|---------------|
| **Customer** | The customer's name, spelled the way the website spells it. |
| **Active** | `yes`, `no`, or `unknown`: whether it's a current customer. Decide it only from public sources, never from confidential sales-call data. If no public source says, write `unknown`. |
| **Public name** | `yes` or `no`: whether the name can be used in public. |
| **Public logo** | `yes` or `no`: whether the logo can be used in public. |
| **Public case study** | A link to the approved, published case study, or blank. |
| **Public video** | A link to the approved, published video, or blank. |
| **Notes** | See below. |

### Notes

Start with "No approval on record." unless a person has recorded one, in which case start with what was approved, by whom, and when. Then add:

- Any required naming, for example "Company (acquired by X)."
- Placement rules, such as competitors whose logos must never sit next to each other.
- What the website shows today.

Proof that's on the website with no restriction on record is marked `yes`, and its Notes start "No approval on record." so a person can confirm it.

## Assets

Below the table, every customer with more than a logo gets an Assets section, under its name:

- **Case study and video:** the links.
- **Metrics:** each customer-specific number, as published, with every page it appears on.
- **Testimonials:** the text, without quotation marks, then the speaker's name and title, and every page it appears on.
- **Logo placements:** every page that shows the logo.

Logo-only customers have no Assets section. Their Notes say where the logo appears.

Company-level numbers ("400+ customers," "1M invoices processed") aren't customer proof. Leave them out.

## New proof

A new case study, logo, quote, metric, or video goes on that customer's existing row and its Assets section. A new customer gets a new row.

## Rules

- **Check the row before using proof.** Any agent or person pulling proof into a deck, page, or email checks Public name, Public logo, Public case study, Public video, and Notes first, and uses the proof only where they allow.
- **Never widen a permission.** An agent never changes a `no` to `yes` or adds a link to a public column. Only a person can, when the customer approves it, and the person records the approval in Notes.
- **Proof used beyond what its row allows** is always a misaligned issue at `high` confidence.
- **Links go only to approved, published assets,** never to drafts or internal files.
- **List every customer.** Name all of them, not a sample. Note any logos that appear only as images, which a text scrape can miss.
- **Keep metrics exact.** A "3-day close" stays "3-day close," not "faster close."
