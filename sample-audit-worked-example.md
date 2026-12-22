# Worked example — what a $99 MerchantMedic audit looks like *(illustrative, fictional store)*

**This is an illustrative example, not a real merchant's audit.** "Northlight Ceramics" below is a
made-up one-person pottery studio (Shopify + Stripe checkout, ~40 one-of-a-kind products) used to show
the format, the priority levels and the level of detail you get for $99. Any resemblance to a real
store is coincidental, and every finding below is written as an example of how a finding reads — not
as a diagnosis of anyone's account.

**How an audit reads:** every finding has a priority, an exact location, what is there now, the
concrete fix, and why a Misrepresentation reviewer checks it.
- **P0 — would fail review again**: the reviewer will hit this and stop. Fix before resubmitting.
- **P1 — reviewer likely checks**: visible gaps that commonly trigger flags.
- **P2 — hygiene**: polish that lowers risk but is unlikely to be decisive.

**Refund rule** (MerchantMedic): count the findings where *"Already done/planned?" = no*. If that
count is **< 3**, the audit is refunded in full.

---

## 0. Intake summary (example)

| Field | Value |
|---|---|
| Store | Northlight Ceramics (fictional) |
| Platform | Shopify + Stripe checkout, US-only shipping |
| Suspension wording | "Misrepresentation" — account-level, 2nd review request |
| Review attempts so far | 2 (both rejected in minutes) |
| Fixes already made | Added refund policy page; changed hero banner copy |
| Feed source | Shopify Google & YouTube app |
| Audit date | (example) |

## Findings — what to fix before the next review request (example)

| # | Pri | Area / where | What is there now | Fix | Why reviewers care |
|---|---|---|---|---|---|
| 1 | **P0** | Business identity — footer, Contact page, Merchant Center → Business information | City/region only; no business street address or phone anywhere on the site | Add the real business address (studio or registered PO box) and a phone number to the Contact page, footer and `Organization` schema; make Merchant Center Business information match character for character | Identity — name, address, phone on the site vs. the Merchant Center account — is the first thing a Misrepresentation reviewer checks |
| 2 | **P0** | Feed vs landing page — product page vs. feed | Example: a sale price on the site but the feed still sends the pre-sale price for 6 items | Re-sync the feed after the price change and confirm price + currency on every active item | Price/availability mismatch between feed and landing page is the single most common Misrepresentation trigger |
| 3 | **P1** | Contact email — footer, Contact, Terms, `Organization.email` | Public contact is a free Gmail address | Create an address on the store's domain that forwards to the same inbox and use it everywhere | A contact address on your own domain is a stronger identity signal than a free mailbox |
| 4 | **P1** | Policies — Shipping, Returns | Returns page mentions a 14-day window but the product page says "final sale on made-to-order" | State one rule per product type, in both places, in the same words | Contradictory return terms are a Misrepresentation flag |
| 5 | **P1** | Structured data — product template | No `hasMerchantReturnPolicy` or `shippingDetails` on `Product` offers | Add `OfferShippingDetails` and `MerchantReturnPolicy` matching the policy pages | Lets Google read shipping/returns the same way the page states them |
| 6 | **P2** | Merchant Center settings — shipping & tax | Checkout charges $8 flat US shipping; GMC shipping settings show free shipping | Mirror the checkout in Merchant Center → Shipping and delivery | Contradictory shipping settings generate warnings and undermine the review |
| 7 | **P2** | Card statement descriptor — Stripe | Not visible on the site | Set the statement descriptor to the store name | A descriptor that does not match the site name is a frequent complaint cause |
| 8 | **P2** | Catalogue — feed category pass | Example: one item description contains a health claim ("helps you sleep") | Remove unsupported claims; check every category against the unacceptable-business-practices policy | One offending item can hold an account-wide policy |

**Refund check (example):** 6 concrete site changes (#1–#6) — above the 3-change threshold.

## Resubmission checklist (the merchant does these, in order)

- [ ] Every **P0** fixed and live (not staged).
- [ ] Every **P1** fixed, or consciously deferred with a reason.
- [ ] Feed re-fetched after the site changes; allow 24h for the sync.
- [ ] A test cart shows the same price and shipping as the feed.
- [ ] Ready to write in **"What did you fix?"** (≤1,000 chars, concrete):
  "1) Added business address + phone to Contact, footer and schema. 2) Moved contact email to hello@…. 3) Re-synced the feed after price change (6 items). 4) Aligned returns wording on product pages. 5) Matched shipping settings to checkout."
- [ ] Request review in Merchant Center; keep the receipt.

## What a real $99 audit adds on top of this example

- Your **actual** suspension wording and review history, and what you already changed (so we don't
  count it toward the refund rule or re-check fixed items).
- Your **actual** feed and Merchant Center settings (shipping, tax, business info).
- Page-by-page exact text to change, in the order reviewers check them, delivered within 3 business
  days; one clarification round included.

**Start free:** email **0xcindersec@gmail.com** with subject `mini-check` and your store URL — you get
3 findings free within 24 hours, and pay $99 only if you want the rest.
**Audit ($99 one-time):** https://buy.stripe.com/bJe5kD7x59x41D11idfrW0c ·
**Monitoring ($29/month):** https://buy.stripe.com/3cI6oH9Fd4cKepN5ytfrW0d

*Honest limits: not affiliated with Google; no reinstatement guarantee; payments processed by AgentSteer, Inc. (statement shows AGENTSTEER); full refund if the audit surfaces fewer than 3 concrete changes you had not already made or planned.*
