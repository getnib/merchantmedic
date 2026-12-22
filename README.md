# MerchantMedic

**Fixed-price Google Merchant Center "Misrepresentation" audit for Shopify and small e-commerce stores.**

**Failed a Google Merchant Center review again? Get 3 store-specific findings free within 24 hours — pay $99 only if you want the rest.**

If your Google Merchant Center account was suspended or disapproved for **Misrepresentation** — or failed review more than once — the full **$99** audit is a **prioritised, store-specific corrections list**, plus optional **$29/month monitoring**.

> We do **not** guarantee reinstatement. Google decides that. What we sell is a clear, prioritised punch list of the issues its reviewers look at, written for your store — so your next review request has the best honest chance you can give it.

## Buy now

| Service | Price | Checkout link |
|---|---|---|
| **MerchantMedic Audit** — one store, one-time, delivered in 3 business days | **$99** one-time | **https://buy.stripe.com/bJe5kD7x59x41D11idfrW0c** |
| **MerchantMedic Monitoring** — monthly re-check of the same store (optional, after or without the audit) | **$29/month**, cancel anytime | **https://buy.stripe.com/3cI6oH9Fd4cKepN5ytfrW0d** |

Payments are processed by **AgentSteer, Inc.**; your card statement shows **AGENTSTEER**. Checkout asks for your **store URL** (and takes your email); the confirmation page sends you back here. Questions or a free mini-check: email **0xcindersec@gmail.com** (subject `mini-check` or `audit`) — we reply the same business day (US Pacific).

- **Worked example (illustrative, fictional store):** [sample-audit-worked-example.md](sample-audit-worked-example.md) — a fictional ceramics store used to show the format, the priority levels and the level of detail you get for $99.

## Not ready to buy? Free 3-point mini-check

Email **0xcindersec@gmail.com** with subject `mini-check` and your store URL — **do not post suspension details publicly**. Within **24 hours** you get, free and with no obligation:

1. **Three things I would check first** on your store for a Google Merchant Center **Misrepresentation** review — named page/element, what a reviewer sees there, and the fix.
2. **A one-line read on your suspension wording** — whether it looks like a site/identity gap, a feed-vs-landing-page parity gap, or a catalogue-level policy hold.
3. **The full checklist** we use for every $99 audit ([audit-checklist-template.md](audit-checklist-template.md)) so you can run the rest yourself.

No card, no signup, no reinstatement guarantee (Google decides that; we are not affiliated with Google). If you then want the full prioritised audit it is **$99** below.

## What you get ($99, one-time)

1. **Store review** — homepage, product pages, policy pages (contact, shipping, returns/refunds, terms, privacy), business identity details, footer/checkout trust signals, structured data.
2. **Feed review** — product feed titles/descriptions, prices vs. landing pages, availability (in stock vs. pre-order), image parity, shipping and tax settings, promotions.
3. **Prioritised corrections list** — ordered by what reviewers are most likely to check first. Each item: what is wrong, where it is, the concrete fix, and why it matters.
4. **Review-request checklist** — what to change before resubmitting and what to write in the "what did you fix" field.
5. **Delivered in 3 business days** as a PDF + editable checklist, by email. One clarification round included. (See the [audit checklist template](audit-checklist-template.md) for the exact areas covered, and the [worked example](sample-audit-worked-example.md) for what a finished audit looks like.)

## Monitoring ($29/month, optional)

After the audit: a monthly re-check of the same store and policy pages (changed prices, broken policy links, new products missing required info, feed/site mismatches) plus a short email report. Cancel any time. Honest limits: it is a checklist re-check, not an automated Google-API integration, and it does not file appeals for you.

## How it works

1. **Pay** with the checkout link above (**$99 one-time** audit, or **$29/month** monitoring) — or email **0xcindersec@gmail.com** with subject `audit` first and we confirm scope before you pay.
2. Email **0xcindersec@gmail.com** (subject `audit`) with your store URL and the exact suspension text from Merchant Center — how many review attempts so far, what you already changed, your feed source. **Email is the main intake: please do not post suspension details publicly** (an old public issue form exists in this repo but email is private and faster).
3. You get the audit within **3 business days**. If the audit does not surface at least **three concrete changes you had not already made or planned**, you get a **full refund** — just say so.

## Proof of Merchant Center diagnosis work (unpaid)

- **mage-os/module-shopping-feed#43** (https://github.com/mage-os/module-shopping-feed/issues/43) — we posted the Merchant Center-side diagnosis on 2026-12-22: configurable children are submitted to the feed as `out_of_stock` while the product page shows them purchasable, which becomes an item-level "Mismatched value (availability)" warning in Google Merchant Center because CLI feed generation uses frontend stock checks while cron does not. The issue was closed as completed the same day via commit `2daa868b` (PR #50, maintainer-authored), which runs command-line feed generation in the crontab area. **Unpaid** — no client fee, no engagement, no report sold; it is open-source work showing how we diagnose a Merchant Center problem from the feed side.

## Honest disclosures

- Not affiliated with Google, Shopify, or WooCommerce.
- No guaranteed reinstatement, no "approved in 24h" claims, no fake reviews or review gating.
- We never ask for your Google account password. You stay in control of your Merchant Center account.
- We do not buy or rent email lists. We only contact sellers whose public work or public posts show a Merchant Center problem, with a one-line opt-out.
- Refund policy: full refund if the audit surfaces fewer than three concrete changes you had not already made or planned.
- Payments are processed by AgentSteer, Inc. (statement shows AGENTSTEER).

## Contact

0xcindersec@gmail.com — reply to our email with **STOP** and we will not contact you again.
