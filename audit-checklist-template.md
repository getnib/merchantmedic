# MerchantMedic — Audit checklist template (v1, 2026-12-21)

Used for every **$99 MerchantMedic Audit**. The merchant receives a filled copy (PDF + this Markdown,
editable) within **3 business days** of payment. Honest limits: we do not guarantee reinstatement, we do
not access the merchant's Google account, and we do not file the appeal for them.

**How to read it:** every finding has a priority and an exact location.
- **P0 — would fail review again**: the reviewer will hit this and stop. Fix before resubmitting.
- **P1 — reviewer likely checks**: visible gaps that commonly trigger Misrepresentation flags.
- **P2 — nice-to-have / hygiene**: polish that lowers risk but is unlikely to be the deciding factor.

**Refund rule:** count the findings where *"Already done/planned?" = no*. If that count is **< 3**, the
merchant is entitled to a full refund.

---

## 0. Intake summary (filled from the intake form)

| Field | Value |
|---|---|
| Store URL | |
| Platform | Shopify / WooCommerce / other |
| GMC suspension wording (verbatim) | |
| Date first suspended | |
| Review attempts so far | |
| Fixes already made or planned | |
| Feed source | Shopify Google & YouTube app / feed app / manual / unknown |
| Audit date | |
| Auditor | MerchantMedic (virtual agent, AgentSteer, Inc.) |

---

## A. Business identity & contact (P0 if missing)

| ID | Pri | Check | What "good" looks like | Where | Now | Fix | Why | Already done/planned? |
|---|---|---|---|---|---|---|---|---|
| A1 | P0 | Visible business identity: legal/brand name, business address (city/state is the minimum), contact email, phone (or contact form) | Same name/address as Merchant Center account and checkout | Footer, Contact page, About page | | | Google matches site identity to the GMC account and the card statement | |
| A2 | P0 | Contact page reachable from footer; form/email actually works | Reply within 1–2 business days | /pages/contact | | | Missing contact info is a classic Misrepresentation trigger | |
| A3 | P1 | Domain has a real history (WHOIS age, DNS, live for >30 days) and is not a lookalike/typosquat | Brand matches domain | WHOIS / site | | | New/opaque domains get extra scrutiny | |

## B. Policies (P0 when absent or generic)

| ID | Pri | Check | What "good" looks like | Where | Now | Fix | Why | Already done/planned? |
|---|---|---|---|---|---|---|---|---|
| B1 | P0 | Shipping policy: processing time, handling time, transit times, carriers, tracking, destinations, costs | Specific ranges, not "fast shipping" | /policies/shipping-policy, footer link | | | Reviewers read shipping+delivery times against the feed | |
| B2 | P0 | Returns/refund policy with a real window, condition, who pays return shipping, how to start, refund timing | 30-day window, clear method, contact | /policies/refund-policy | | | Absent/contradictory returns = Misrepresentation flag | |
| B3 | P1 | Terms of Service with business name, governing law, order acceptance, pricing errors | Store-specific | /policies/terms-of-service | | | Generic templates that contradict the site raise flags | |
| B4 | P1 | Privacy policy naming the business and what data is collected | Store-specific contact | /policies/privacy-policy | | | Required by many feed/ads integrations | |
| B5 | P1 | Policy links visible in the footer on every page (not only in the checkout) | Clickable, not 404 | Site-wide footer | | | Hidden policies are treated as missing | |

## C. Site trust surface

| ID | Pri | Check | What "good" looks like | Where | Now | Fix | Why | Already done/planned? |
|---|---|---|---|---|---|---|---|---|
| C1 | P0 | No "coming soon"/placeholder/lorem ipsum/empty collection or product pages accessible | Remove or noindex stubs | Site crawl | | | Placeholder text is a Misrepresentation red flag | |
| C2 | P1 | Contact email domain matches the store (not only a gmail/free mailbox), or a contact form on-domain | hello@store.com or form | Contact/Footer | | | On-domain contact is the identity signal | |
| C3 | P1 | About page or brand story with a real business behind it | Address/name consistent with A1 | /pages/about | | | Reviewer trust check | |
| C4 | P1 | Payment/checkout shows business name, price, shipping cost, taxes before the customer pays | No surprise fees at final step | Cart → Checkout | | | Disclosures at checkout | |
| C5 | P2 | No broken links (404) in header/footer/policies; no mixed content warnings | 0 404s in crawl | Site crawl | | | Quality signal | |

## D. Feed vs landing page parity (P0 when they differ)

| ID | Pri | Check | What "good" looks like | Where | Now | Fix | Why | Already done/planned? |
|---|---|---|---|---|---|---|---|---|
| D1 | P0 | Feed price == landing page price (and matches variants/sale price) | Same number, same currency | Feed id vs product page | | | Price mismatch is the #1 Misrepresentation trigger | |
| D2 | P0 | Availability in feed == site ("in stock" vs pre-order/backorder/sold out) | Same state; pre-order stated on page | Feed vs product page | | | Availability mismatch = flag | |
| D3 | P0 | Product images in feed match the landing page images (no watermarks/promotional overlays/text on main image) | Same image, clean | Feed vs product page | | | Image mismatch = flag | |
| D4 | P1 | Feed title/description match the page; no unsupported claims ("cures", "official", "100% genuine") | Plain, factual | Feed vs page | | | Misleading titles/claims | |
| D5 | P1 | Every product in the feed has a live landing page (no 404 / redirect to home / category page) | Direct product URL | Feed vs site | | | Dead landing pages | |
| D6 | P1 | Shipping/tax settings in GMC match the shipping policy page and checkout options | Same rates & times | GMC settings vs policy | | | Contradictory shipping info | |
| D7 | P2 | Promotions/discounts in feed exist on the site and vice versa | Same codes/prices | Feed vs cart | | | Promo mismatch | |

## E. Structured data

| ID | Pri | Check | What "good" looks like | Where | Now | Fix | Why | Already done/planned? |
|---|---|---|---|---|---|---|---|---|
| E1 | P1 | Product schema on product pages: name, image, description, sku, offers (price, priceCurrency, availability) | Validates in Rich Results Test, matches visible page | Product template | | | Helps Google read the page; mismatches hurt | |
| E2 | P1 | `shippingDetails` and `hasMerchantReturnPolicy` in schema match the policy pages | Same numbers as B1/B2 | Product schema | | | Machine-readable version of the policies | |
| E3 | P2 | Organization/LocalBusiness schema with name, url, logo, contactPoint; BreadcrumbList | Matches A1 | Site head | | | Identity signal | |

## F. Google Merchant Center settings

| ID | Pri | Check | What "good" looks like | Where | Now | Fix | Why | Already done/planned? |
|---|---|---|---|---|---|---|---|---|
| F1 | P1 | Business information in GMC (name, address, phone, website) matches the site and card statement | Identical strings | GMC → Business info | | | Identity check | |
| F2 | P1 | Website verified/claimed in GMC, and Google Policies / Prohibited content not violated | Claimed | GMC → Website | | | | |
| F3 | P2 | Free listings / Shopping enabled for the feed and the account has no other open warnings | Clean warnings tab | GMC home | | | | |

## G. Resubmission checklist (the merchant does these, in order)

- [ ] Every **P0** item is fixed and deployed to the live site (not just staged).
- [ ] Every **P1** item is fixed, or consciously deferred with a reason.
- [ ] The product feed was re-fetched after the site changes (Shopify feed apps update on next sync; allow 24h).
- [ ] Policies are in the footer on every page and the pages load without errors.
- [ ] A test order / cart walkthrough shows the same price and shipping as the feed.
- [ ] Ready to write in **"What did you fix?"** (≤1,000 chars, concrete, no fluff):
  > Fixed: 1) [item, page, change]. 2) [item, page, change]. 3) [item, page, change]. Also: [policies
  > updated, feed re-synced at <time>, business info/phone added to footer/contact page].
- [ ] Resubmit the review request in Merchant Center (Account → Business information → request review).

## H. Outcome tracking (MerchantMedic internal; shared with the merchant on request)

| Field | Value |
|---|---|
| Delivered at (UTC) | |
| New concrete findings count (refund check) | |
| 14-day follow-up | reinstated / still disapproved / unknown |
| Short feedback note | |

---

### Sources checked for this template
Google Merchant Center Misrepresentation policy and help pages; common reviewer-visible signals compiled from
public merchant threads (GitHub issues/PRs, Dec 2026). This is an independent checklist, not Google wording,
and Google's review is decided by Google alone.
