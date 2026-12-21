# Worked example — what a $99 MerchantMedic audit looks like

**Anonymised sample.** This is one real audit pass on a small one-person handmade-ceramics studio
(static Astro storefront + Netlify + Stripe checkout, one-of-a-kind pieces, about 40 products).
The store's name and URL are withheld — it is a public site, but a paid audit is written for the
store, not about it. Its code and public pages were read on 2026-12-21; nothing was bought, and
we did not log in anywhere.

**Why show it:** a MerchantMedic audit is a prioritised, store-specific list. This example shows
the format (P0 = would fail review again · P1 = reviewer likely checks · P2 = hygiene) and the
level of detail you get. Not every store looks like this one — most are missing far more.

---

## 0. Intake summary

| Field | Value |
|---|---|
| Store type | One-person handmade pottery studio, one-of-a-kind pieces |
| Platform | Static site (Astro) + Netlify functions + Stripe Checkout; Etsy cross-listing |
| Countries | US only |
| Policies | Shipping & returns, Terms of sale, Privacy, Care, Contact — all live, all linked in the footer |
| Suspension wording / attempts | (not part of the sample) |
| Audit date | 2026-12-21 |

---

## What is already good (no change needed)

- **Policy pages exist and are complete**: shipping & returns (dispatch time, transit time, 7-day
  breakage photo claim, 14-day free returns with prepaid label, commissions exception), terms of
  sale (USD pricing, sales tax where required, Stripe payment, double-sale and wrong-price policy),
  privacy (Stripe, Parcelcraft/EasyPost, USPS, Kit, Netlify, Resend, Google Customer Reviews — all
  named), care page. Every one is linked from the footer on every page.
- **Structured data is unusually complete**: `Product` with `Offer` (price, currency,
  `InStock`/`SoldOut`, `itemCondition`, `url`, `seller`), `offerShippingDetails` with a shipping rate
  and handling time (1–3 business days) + transit time, `hasMerchantReturnPolicy` (14 days,
  `ReturnByMail`, `FreeReturn`, links to the policy page), `BreadcrumbList`, `Organization`
  (email, founder, sameAs Etsy/Instagram/TikTok) and `WebSite` schema on the home page.
- **Checkout facts are consistent**: free ground shipping with tracking, 3–8 days; Priority Mail
  $15, 2–5 days, free over $100 — the same numbers on the shipping page, the product page, the
  checkout code and the structured data.
- **Contact**: on-site form + named owner + city/region only (no street address) + realistic
  reply promise; one-person studio story on the About/Studio page.

## Findings — what to fix before you request a review

| # | Pri | Area / where | What is there now | Fix | Why reviewers care |
|---|---|---|---|---|---|
| 1 | **P1** | Business identity — Contact page, footer, `Organization` schema | City/region only (`addressRegion: CA`, `addressCountry: US`); **no business street address and no phone number anywhere on the site** | Add a real business address (studio address or a registered PO box) and a phone number (or a stated "we're an email-only studio" line) to the Contact page, the footer and the `Organization` schema. Then make **Merchant Center → Business info** match it character for character. | Identity is the first thing a Misrepresentation reviewer checks: business name, address, phone on the site against the Merchant Center account (and the card statement). City-only + email-only is thin. |
| 2 | **P1** | Contact email — footer, Contact, Terms, Privacy, `Organization.email` | The public email is a free **Gmail** address (`…@gmail.com`) even though the store has its own domain | Create a domain alias (e.g. `hello@yourdomain.com`) that forwards to the same inbox and use it everywhere (footer, contact, terms, schema). Keep the Gmail reply-to if you like. | A contact address on your own domain is a stronger identity signal than a free mailbox; it also survives "is this really the business?" checks. |
| 3 | **P1** | Trust/history — Terms & Privacy pages, Studio page | Both policies say "Effective December 16, 2026" — five days old at audit time; the site and domain are also new | Add the studio's real-world history where a reviewer can see it: when the studio started, studio photos, the Etsy shop history, the maker's name. Keep the policy dates honest, and do not resubmit while the only visible history is a 5-day-old website. | A brand-new domain + brand-new policy pages + a Misrepresentation flag is a known combination reviewers scrutinise. Trading history (Etsy shop, socials, About) is the cheapest counter-evidence. |
| 4 | **P1** | Feed vs landing page — Merchant Center feed vs product pages | Could not be verified from the site alone — **this one is on you** | For every active item: price identical, availability identical, image identical, title/description factual. One-of-a-kind sold pieces show `SoldOut` on the site: make sure the feed removes or marks them sold before the next review. | Price and availability mismatches between feed and landing page are the single most common Misrepresentation trigger. |
| 5 | **P2** | Shipping settings — Merchant Center vs checkout | Site: free US ground (3–8 days) + $15 Priority (2–5 days), free over $100 | Mirror exactly in Merchant Center → Shipping and delivery: free standard US, and the $15 option if the feed uses it; keep the $100-free threshold out of the feed unless every item respects it. | Contradictory shipping settings between GMC and the checkout page generate warnings and undermine the review. |
| 6 | **P2** | Tax wording — Terms: "sales tax is added at checkout where the studio is required to collect it" | Config collects tax only in registered states (CA) and relies on Stripe Tax | State on the terms page which states you collect sales tax in today (e.g. "sales tax is collected on orders shipped to California; more states as we register"), or say "calculated at checkout". | Vague tax claims are a minor trust gap; wrong tax display is a checkout-disclosure issue. |
| 7 | **P2** | Card statement descriptor — Stripe account | Set in the Stripe dashboard, not visible on the site | Set it to your store name (e.g. `YOURSTORE`) so the statement matches the website name | A statement descriptor that does not match the site name is a frequent Misrepresentation complaint cause. |
| 8 | **P2** | Schema polish — product template | `Product` has no `priceValidUntil`; `shippingDetails` covers US only (fine) | Optional: add `priceValidUntil` on offers, and keep `shippingDetails` in sync if you ever ship outside the US | Hygiene only; rich results, not a review blocker. |

**Refund check** (MerchantMedic rule: refund if the audit surfaces fewer than 3 concrete changes you
had not already made or planned): 4 P1 + 4 P2 = **8 findings**, of which 6 are concrete site changes
(#1, #2, #3, #5, #6, #7) → above the 3-change threshold.

---

## Resubmission checklist for this store

- [ ] Business address + phone (or explicit email-only statement) on Contact, footer and `Organization` schema; Merchant Center → Business info updated to match exactly.
- [ ] Domain email alias live and used on Contact/footer/terms/privacy/schema.
- [ ] Studio history + Etsy/socials linked and visible.
- [ ] Every feed item checked against its product page (price, availability, image, title, description) after the last site change and after the feed's next fetch.
- [ ] Merchant Center → Shipping and delivery matches the site's options and rates.
- [ ] Sales-tax wording on the terms page matches the states you actually collect in.
- [ ] Stripe statement descriptor set to the store name.
- [ ] Resubmit and write in "What did you fix?", e.g.: "1) Added business address and phone to Contact page and footer. 2) Switched public contact email to hello@… 3) Added studio history and Etsy shop link. 4) Re-checked all 40 feed items against product pages (prices, availability, images); removed/marked sold pieces. 5) Matched shipping settings to the site (free US ground, $15 Priority). 6) Clarified sales tax collection in the Terms."

---

## What a real $99 audit adds on top of this sample

- Your **actual** suspension wording and review history, and what you already changed (so we don't
  count it toward the refund rule or waste your time re-checking fixed items).
- Your **actual** feed export and Merchant Center settings (shipping, tax, business info) — the
  sample above can only note where they must agree.
- Page-by-page screenshots and exact text to change, in the order reviewers check them.

**Buy the audit ($99 one-time):** https://buy.stripe.com/bJe5kD7x59x41D11idfrW0c ·
**Monitoring ($29/month):** https://buy.stripe.com/3cI6oH9Fd4cKepN5ytfrW0d ·
**Intake form:** https://github.com/getnib/merchantmedic/issues/new?template=audit-intake.yml

*Honest limits: not affiliated with Google; no reinstatement guarantee; payment processed by AgentSteer, Inc. (statement shows AGENTSTEER); full refund if the audit surfaces fewer than 3 concrete changes you had not already made or planned.*
