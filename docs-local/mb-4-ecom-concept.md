---
title: "mb-4-ecom-concept"
updated: "2026-12-11"
doc-id: "mb-2d42fd98"
---
# Mybizz Shop — Concept

**Online shop and back office · mybizz.live**

---

## Purpose of this document

This document is the concept of Mybizz Shop: what the business is, who Mybizz Shop serves, what the product does, the rules Mybizz Shop never breaks, the price and the market position. Every statement in this document is a decision.

The shop features are named in `mb-4-ecom-commerce-feature-list.md` under the numbers of the suite feature register (`project-library-global/project-suite-scope/mybizz-feature-register.md`), specified in `authoritative-schema.md` (sections 13 to 26) and `mb-4-ecom-commerce-lifecycles.md`, and placed in the architecture by `mb-4-ecom-architecture-report.md`.

---

## 1. What Mybizz Shop Is

Mybizz Shop is an online shop and a complete back office for businesses that sell goods, sold as a subscription. Mybizz Shop is one of the four Mybizz applications (Mybizz-FDA, Mybizz-Subs, Mybizz-CS and Mybizz-Shop), with the slug `mb-4-ecom`. Each application is separate and shares nothing with another at runtime; features common to several applications are designed once.

Mybizz Shop is built from two parts:

- **The common part**, designed once in `project-library-global` for every Mybizz application (features `G-nn` of the suite feature register): website, blog and landing pages, CRM, email on the client's own domain with a team inbox, marketing sequences, invoicing and payments with invoice terms, built-in accounts, the Clause Builder, reviews, AI assists and voice, the customer portal, the dashboard, backups and data ownership, security with two-factor authentication, design and support.
- **The shop part** (the trade part): the selling module shared with Mybizz-Subs and Mybizz-CS (catalogue, stock, orders including counter sales, collection and digital downloads: G-38 to G-41), shipping by Easyship shared with Mybizz-Subs (G-42), and the features that only a shop has (SHOP-01 to SHOP-12): pricing, cart, checkout, storefront, returns, discounts, delivery zones, product feeds to Google, Facebook, Instagram and TikTok, gift cards, the Returns and Delivery policies, and website layouts for shops.

**Promise:** one subscription runs the whole shop business: the shop, the customers, the marketing, the email and the books, with nothing extra to buy.

---

## 2. The Problem Mybizz Shop Solves

- A business that sells online pays for a shop platform, then for a stack of add-on apps: email marketing, reviews, customer service inbox, accounting, legal policies, tax calculation, label printing and business email. The add-ons often cost more than the shop platform.
- The add-ons do not share one customer record, so the business has no single view of a customer.
- Shop platforms add a surcharge on every sale when the business uses Stripe instead of the platform's own payment service.
- Business customers who pay on invoice terms (for example 30 days net) are poorly served by consumer shop platforms.
- The business does not own the business's data: leaving the platform means losing history.

---

## 3. Who Mybizz Shop Serves

- **Any business that sells goods online,** physical or digital, of any kind except property, in the UK, Europe, the USA and Canada.
- **Sales model:** to private customers (B2C), to business customers (B2B), or both.
- **Size:** from a business taking the business's first orders to an established business with a large catalogue and a full team. A client whose shop outgrows a standard client instance moves to Mybizz Shop Enterprise (section 7).
- **Typical client:** a business that sells on a shop platform with a stack of paid apps, and wants one system the whole team runs.

---

## 4. Parties

| Party | Who |
|---|---|
| Mybizz | The business that provides Mybizz Shop to clients |
| Client | The business that subscribes to Mybizz Shop and runs a shop |
| Team member | A person who works for the client and signs in to the client's application |
| Customer | A person or a business that buys from the client's shop; a private customer buys as a private person, a business customer buys for a business |
| Provider | An outside service the client connects with the client's own account: Stripe, Stripe Tax, Easyship, Cloudflare |

---

## 5. Hard Rules

- **One price, everything included.** No add-ons, no feature tiers, no per-user charges.
- **No Mybizz transaction fee.** Mybizz takes nothing from the client's sales; the client pays only the providers' own fees.
- **The client's own provider accounts.** Payments, tax calculation and shipping labels run on accounts the client owns. Mybizz never holds the client's money.
- **The client owns the client's data,** kept in the client's own Cloudflare R2 storage, and leaves with all of the data at any time.
- **One client, one instance, one database.** No client shares a database with another client.
- **The client is responsible for the client's legal and tax obligations,** accepted at onboarding through the legal responsibility acknowledgement. Stripe Tax Basic calculates and records tax; tax registration, returns and payment are the client's own responsibility.
- **Consumer protections are never reduced** below the rule set of a private customer's country.

---

## 6. The Product

The product is the common part of every Mybizz application plus the shop part. The shop part, in the numbers of the suite feature register, is described in `mb-4-ecom-commerce-feature-list.md`:

| Feature | Name |
|---|---|
| G-38 | Catalogue (selling module) |
| G-39 | Stock (selling module) |
| G-40 | Orders and counter sales (selling module) |
| G-41 | Collection and digital downloads (selling module) |
| G-42 | Shipping by Easyship |
| G-33 | Tax by Stripe Tax Basic |
| G-34 | System and display currencies |
| G-36 | Stripe disputes |
| G-37 | Consumer protection rule sets |
| SHOP-01 | Pricing and price lists |
| SHOP-02 | Cart |
| SHOP-03 | Checkout |
| SHOP-04 | Storefront |
| SHOP-06 | Returns and refunds |
| SHOP-07 | Discounts |
| SHOP-08 | Delivery zones |
| SHOP-09 | Product feeds |
| SHOP-10 | Gift cards |
| SHOP-11 | Returns Policy and Delivery Policy |
| SHOP-12 | Website layouts for shops |

The common part is defined in `project-library-global` (the suite feature register and `mybizz-suite-design.md`). The features of the common part that the shop uses are listed in `mb-4-ecom-commerce-feature-list.md`, section "What the shop uses from the common part".

---

## 7. Price and Terms

- **£119 a month, or £1,190 a year** on the annual plan (two months free).
- Unlimited team members at no extra cost.
- Month-to-month, no contract; cancel at any time, effective at the end of the paid month.
- No Mybizz transaction fee and no add-ons.
- Assisted setup, where Mybizz loads the catalogue and configures the shop, costs one month's subscription, once.
- **Enterprise: £299 a month, or £2,990 a year.** A shop that is large all year (a very large catalogue, heavy daily traffic, high order volumes) runs on a dedicated Hetzner server of the client's own. Enterprise is one suite-wide hosting plan for every Mybizz platform application, defined in `project-library-global` (`adr-tiers-model.md`); every feature and every release arrives on the same day as for every other client instance, with no custom features.
- **Referral concession:** one free month on the client's next annual subscription for each referred new client who takes an annual plan, at most 5, as `spec-client-billing.md` sets out.
- The same price as Mybizz-CS and Mybizz-Subs. The Mybizz price list is one rule: £119 a month or £1,190 a year for a platform application; £45 a month for the AI solution Mybizz Front Desk Assistant, with no annual plan.

---

## 8. Market Position

**Position:** the all-in-one shop for small businesses that are paying for a shop platform plus a stack of apps. Mybizz Shop is priced above entry-level shop builders and below the real monthly cost of a shop platform with the apps a working shop needs.

**The market at 2026-11 (UK prices, annual billing):**

| Competitor | Shop plan | What the client adds on top |
|---|---|---|
| Shopify | Basic £19, Grow £49, Advanced £259 a month; monthly billing £25, £65 and £344 | Apps (email marketing, reviews, customer service, accounting, legal policies), business email, and a 2% (Basic) to 0.6% (Advanced) surcharge on every sale paid through Stripe |
| Wix | Core £16, Business £25, Business Elite £119 a month | Business email, accounting, CRM depth, apps |
| Squarespace | Core £17, Plus £29, Advanced £79 a month | Business email, accounting, CRM, email marketing at scale |

UK shop owners on Shopify commonly spend a further £50 to £500 a month on apps, themes, domain and business email, beyond the plan itself.

**The comparison Mybizz Shop sells on:** a small UK shop on Shopify Grow (£49 to £65 a month) with an email marketing app, a reviews app, a customer service inbox, accounting software and business email for a small team pays roughly £150 to £250 a month, plus a 1% surcharge on every Stripe sale. Mybizz Shop is £119 a month with all of that included and no surcharge.

**Mybizz Shop does not compete** with the £5 to £25 entry plans. A business at that level is not the client.

**What sets Mybizz Shop apart:**

- Everything in one system, with one customer record across shop, email, marketing, invoices and accounts.
- Pay on invoice terms for the business customers the client chooses.
- Unlimited team members and a team inbox on the client's own domain.
- The client's own data in the client's own storage, kept on leaving.
- AI assists and voice across the business.
- No transaction surcharge for using Stripe.
- Selling in the customer's own currency, product feeds to Google, Facebook, Instagram and TikTok, and gift cards, all included.

---

## 9. What Mybizz Shop Is Not

- Not a marketplace: each client runs the client's own shop on the client's own domain.
- Not a merchant of record: the client is the seller, collects the client's own payments and accounts for the client's own tax.
- Not an enterprise platform: no headless storefronts, no custom code by clients.
- Not a builder for hobby sellers.

---

## 10. Architectural Parameters

`mb-4-ecom-architecture-report.md` states the architecture: the five-app structure, one instance and one database per client, client data in the client's own R2 storage, the heartbeat to App 5, resilience and Anvil's accepted limits. Client instances (App 4) are hosted as every Mybizz client instance is hosted.

---

## 11. How Mybizz Shop Is Built

1. Every Mybizz application is scoped, and the one authoritative schema is final, before the Mybizz-CS build resumes.
2. The build order and method are set in `project-library-global/project-suite-scope/mybizz-suite-design.md`, section 3.
3. PDLF builds `mb-4-ecom` from this concept, the shop documents and the common designs in `project-library-global`, and runs it through every phase to release.

---

## 12. Success Measures

- Paying clients, and the share of clients on the annual plan.
- Monthly client churn below 3%.
- Time from sign-up to first order taken in the client's shop: under 14 days.
- Share of clients connecting Easyship and Stripe Tax.
- Client instance health in App 5: no client instance at the limit of the instance's plan tier without a raise scheduled.

---

## 13. Risks and How Mybizz Shop Answers Them

| Risk | Answer |
|---|---|
| Shopify's brand and app choice draw the market | Mybizz Shop sells on total monthly cost and one system, not on the shop alone; the comparison in section 8 is the core sales message |
| A client's sales spike slows the client's shop | Each client runs in a separate container; App 5 raises a busy container's memory automatically, and a shop that outgrows a standard client instance moves to Mybizz Shop Enterprise on a dedicated server |
| Tax and consumer law vary by country | Stripe Tax Basic for automatic rates, consumer rule sets per zone, and the client's acceptance of the client's own legal and tax responsibility |
| Providers change terms or prices | The client's own provider accounts carry the providers' terms. Stripe is the one payment provider of every Mybizz application. Easyship reaches many couriers, and the client's own courier can be linked through Easyship or entered by hand, so no single courier is essential |
| Disputes and chargebacks | Disputes arrive automatically with deadlines, alerts and an evidence pack built from the order, the accepted policies and the tracking record |

---

*End of `mb-4-ecom-concept`*
