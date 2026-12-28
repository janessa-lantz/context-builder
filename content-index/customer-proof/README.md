# Customer proof

The customer proof index is `customer-proof.md`, built from [customer-proof-template.md](customer-proof-template.md). See [customer-proof-example.md](customer-proof-example.md) for a finished one.

The customer proof index lists every customer the company can point to, every result it attributes to one, and exactly how each piece may be used. It's the section agents check first when a sales call asks "who else like us uses this?"

## What counts

| Proof type | What it is |
|------------|------------|
| `name` | The customer's name, in text, with no logo. |
| `logo` | The customer's logo, in a logo bar or a "trusted by" list. |
| `testimonial` | A quote attributed to a named person at a named customer. |
| `result` | A customer-specific number on its own ("Vandelay cut exceptions by 70%"), outside a case study. |
| `case-study` | A full customer story, on its own page, as a blog post, or as a PDF. |
| `video` | A customer story told on video. |
| `reference` | A customer who has agreed to take reference calls with prospects. |

Company-level numbers ("400+ customers," "1M invoices processed") aren't customer proof. Record them on the key page where they appear.

## Authorization

Every row says exactly how that piece of proof can be used. Customers approve different things for different places. A customer might allow its name in a sales deck but not its logo on the website, or approve a quote for a one-pager but not for an ad. So authorization belongs to each row, not to the customer.

The **Authorization** cell starts with one level, then says exactly what's allowed:

| Level | Means |
|-------|-------|
| `public` | Can be used anywhere: the website, ads, social, press, events, and sales materials. |
| `sales-only` | Can be used only in sales materials that go to prospects: decks, one-pagers, proposals, and sales emails. It never goes on the website or in public content. |
| `internal-only` | For the team's own reference. It can't appear in anything a prospect or the public sees. |
| `unknown` | No approval on record. Confirm it before using it anywhere new. |

After the level, write the specifics in plain words: which channels, what's excluded, and any conditions. For example:

- `public` · Logo and name anywhere.
- `sales-only` · Name in decks and one-pagers only. No logo, and never on the website.
- `sales-only` · Quote in decks and proposals, attributed to "VP Finance, mid-market distributor." Don't use the person's name.
- `public` · Case study anywhere, except paid ads, until 2027-06-30.

The **Approval** cell records who approved it, when, and where the approval lives (an email, a contract clause, a customer marketing agreement). If there's no record, write "No record."

## Where to look

Public proof:

- The customers or case-studies page (`/customers`, `/case-studies`, `/customer-stories`) and every story linked from it.
- Logo bars and testimonials on every key page.
- Customer-story posts on the blog. Index them here, not in the Blog section.
- Customer videos on the site or embedded from YouTube.

Proof that isn't on the website, which a human has to supply:

- The company's list of approved customer references and logos, usually kept by customer marketing, customer success, or sales.
- Customer contracts with a logo or publicity clause.
- Approval emails for quotes and case studies.
- Sales decks and one-pagers that already use customer proof.

When proof isn't on the website, write "Not published" under Where it appears, and name the file or deck it came from.

## The row for each piece

One row per piece of proof. A customer with an approved logo, a quote, and a case study gets three rows, because each one can have a different authorization.

| Column | What to write |
|--------|---------------|
| **Customer** | The customer's name, spelled the same way in every row. |
| **Type** | One of the proof types above. |
| **Industry** | The customer's industry, as the source states it. Otherwise "Not stated." |
| **Size** | Company size or segment, as the source states it. Otherwise "Not stated." |
| **Products** | The company's products the proof mentions. Otherwise "Not stated." |
| **Proof** | The headline result with its number, the quote, "Name only," or "Logo only," verbatim. For a testimonial, add the person's name and title. |
| **Authorization** | The level, then exactly how it can be used (see Authorization above). |
| **Approval** | Who approved it, when, and where the record lives, or "No record." |
| **Where it appears** | Every URL where this proof shows up, or "Not published" and the source file. |
| **Published** | The publish date for case studies and videos, `YYYY-MM-DD`. Otherwise "Not dated." |
| **Last checked** | The date you last checked this row. |

## Rules

- **Never upgrade an authorization.** The agent never moves a row to a broader level. Only a human can, when the customer approves it, and the human updates the Approval cell at the same time.
- **On the website doesn't mean approved.** Proof that's already on the site is `public` · "On the website," with "No record" under Approval until someone finds the approval. Flag it in your report so a human can confirm it.
- **Check authorization before using proof.** Any agent or person pulling proof into a deck, page, or email reads the Authorization cell first and uses the proof only where it's allowed.
- **Flag conflicts.** If `sales-only` or `internal-only` proof turns up on the website, flag it right away. It may be there without permission.
- **List every customer.** Name all of them, not a sample. Note any logos that appear only as images, which a text scrape can miss.
- **Quote results exactly.** A "3-day close" stays "3-day close," not "faster close."
