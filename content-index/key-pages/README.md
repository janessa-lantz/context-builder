# Key pages

The key pages index is `key-pages.md`, built from [key-pages-template.md](key-pages-template.md). See [key-pages-example.md](key-pages-example.md) for a finished one.

## What is a key page?

A key page is one of the few pages that carry a company's core message: what it is, who it's for, what it costs, and how to buy. Buyers read them before they talk to sales, and AI tools quote them when someone asks about the company. If a key page changes, the company's message has changed.

There are exactly five kinds of key page:

| Key page | What it is | Where to find it |
|----------|------------|------------------|
| **Homepage** | The front page of the site. | `/` |
| **Product page** | A page for one product, platform, or product area. | Every product page linked under "Product" or "Platform" in the top nav. |
| **Solution page** | A page aimed at one audience, use case, or industry. | Every page linked under "Solutions," "Use cases," "Industries," or "Who we serve" in the top nav (`/solutions/...`, `/startups`, `/enterprise`). |
| **Pricing page** | The page that lists plans and prices. | `/pricing`, or the "Pricing" link in the nav. |
| **Demo request or sign-up page** | The page behind the main CTA, where a buyer asks for a demo or creates an account. | Follow the main CTA button ("Book a demo," "Get started," "Start free trial"). |

**Nothing else is a key page.** The about page, comparison pages, and docs go under [Other](../other/). The customers page and case studies go under [Customer proof](../customer-proof/).

## How to parse each key page

For every key page, record the URL and the date you checked it. Quote headlines, claims, prices, and CTAs exactly. When the page doesn't have something, write "None on the page." Each entry ends with a "Changes" line, which starts as "None since first build."

### Homepage

- **Headline:** the H1 and the subhead under it, verbatim.
- **Primary CTA:** the main button text and where it goes.
- **Category:** what the company calls the space it's in, in its own words.
- **Sections, in order:** one line per section down the page: its heading, verbatim, and what it covers.
- **Proof shown:** customer logos, metrics, awards, and testimonials. Each customer item also gets an entry under Customer proof.
- **Nav:** the products and solutions listed in the top navigation, as named there.

### Product page

One entry per product page.

- **Product name** as the company writes it.
- **Headline:** the H1 and subhead, verbatim.
- **What it does:** the page's own one-sentence description of the product, verbatim if there is one. Otherwise, write a summary and label it "Summary."
- **Capabilities:** the features or capabilities the page lists, by their headings.
- **Integrations:** every named integration or platform.
- **Proof shown:** customers, quotes, and metrics on this page.
- **CTA:** the main button text.

### Solution page

One entry per solution page.

- **Solution type:** `audience` (a role, team, or company size), `use-case`, or `industry`.
- **Audience:** who the page is for, in its own words.
- **Headline:** the H1 and subhead, verbatim.
- **Pains named:** the problems the page says this audience has, verbatim.
- **Products featured:** which products the page points this audience to.
- **How it differs from the homepage:** one line on what this page claims that the homepage doesn't, labeled "Summary."
- **Proof shown:** customers, quotes, and metrics on this page.
- **CTA:** the main button text.

### Pricing page

Pricing changes more often than any other page, so the date checked matters most here.

- **Model:** how it's priced (per seat, per usage unit, flat fee, custom, or a mix) and the unit of pricing, in the page's words.
- **Tiers:** one line per tier, in the order shown: its name, the price exactly as shown (including "/user/month" or "billed annually"), who the page says it's for, and its CTA.
- **What changes between tiers:** the features or limits that move a buyer up a tier, verbatim from the comparison table.
- **Free tier or trial:** what's offered, any limits, and whether a credit card is needed.
- **Add-ons and services:** anything sold on top, such as implementation, support plans, or extra usage.
- **Enterprise:** what the top tier promises when the price is "Contact sales."
- **FAQ:** each question on the page, verbatim, with a one-line summary of the answer. FAQs show the objections the company expects.
- **No public pricing:** if there's no public pricing, write "No public pricing" and record what the page says instead.

### Demo request or sign-up page

- **Type:** `demo-request` or `sign-up`. If the site has both, give each its own entry.
- **Headline and promise:** what the page says you'll get, verbatim ("See it in 30 minutes").
- **Form fields:** list them in order. They show who the company wants to talk to (company size, role, current tool).
- **What happens next:** anything the page says about the follow-up.
