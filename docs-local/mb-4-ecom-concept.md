---
title: "mb-4-ecom-concept"
updated: "2026-12-28"
doc-id: "mb-2d42fd98"
type: project
tags: ["business"]
aliases: ["mb-2d42fd98"]
---
# Mybizz-Ecom — Concept

**Online shop and back office · mybizz.live**

---

## Purpose of this document

This document is the concept of Mybizz-Ecom: what the business is, who Mybizz-Ecom serves, what the product does, the rules Mybizz-Ecom never breaks and the price. Every statement in this document is a decision.

Mybizz-Ecom's features carry the numbers of the suite feature register (`project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md`); its own features are scoped and specified in their feature folders, `features/mb-4-ecom-f-nnn/`, and which shared features and parts it uses are in its column of the register, and `mb-4-ecom-feature-list.md` and `mb-4-ecom-commerce-lifecycles.md` describe how it uses them; all of these are placed in the architecture by `mb-4-ecom-architecture-reference.md`.

---

## 1. What Mybizz-Ecom Is

Mybizz-Ecom is an online shop and a complete back office for businesses that sell goods, sold as a subscription. Mybizz-Ecom is one of the four Mybizz applications (Mybizz-FDA, Mybizz-Subs, Mybizz-CS and Mybizz-Ecom), with the slug `mb-4-ecom`. Each application is separate and shares nothing with another at runtime; features common to several applications are designed once.

Mybizz-Ecom is built from two parts:

- **The common part**, designed once in `project-library-global` for every Mybizz application (the shared features of the suite feature register): website, blog and landing pages, CRM, email on the client's own domain with a team inbox, marketing sequences, invoicing and payments with invoice terms, built-in accounts, the Clause Builder, reviews, AI assists and voice, the customer portal, the dashboard, backups and data ownership, security with two-factor authentication, design and support.
- **The Ecom part** (the trade part): the global selling module (catalogue, stock, orders including counter sales, collection and digital downloads: f-038 to f-041), the global shipping feature, by Easyship (f-042), and the features that only Mybizz-Ecom has (f-059 to f-069): pricing, cart, checkout, storefront, returns, discounts, delivery zones, product feeds to Google, Facebook, Instagram and TikTok, gift cards, the Returns and Delivery policies, and website layouts for shops.

**Promise:** one subscription runs the whole shop business: the shop, the customers, the marketing, the email and the books, with nothing extra to buy.

---

## 2. The Problem Mybizz-Ecom Solves

- A business that sells online pays for a shop platform, then for a stack of add-on apps: email marketing, reviews, customer service inbox, accounting, legal policies, tax calculation, label printing and business email. The add-ons often cost more than the shop platform.
- The add-ons do not share one customer record, so the business has no single view of a customer.
- Shop platforms add a surcharge on every sale when the business uses Stripe instead of the platform's own payment service.
- Business customers who pay on invoice terms (for example 30 days net) are poorly served by consumer shop platforms.
- The business does not own the business's data: leaving the platform means losing history.

---

## 3. Who Mybizz-Ecom Serves

- **Any business that sells goods online,** physical or digital, of any kind except property, in the UK, Europe, the USA and Canada.
- **Sales model:** to private customers (B2C), to business customers (B2B), or both.
- **Size:** from a business taking the business's first orders to an established business with a large catalogue and a full team. A client whose shop outgrows a standard client instance moves to Mybizz-Ecom Enterprise (section 7).
- **Typical client:** a business that sells on a shop platform with a stack of paid apps, and wants one system the whole team runs.

---

## 4. Parties

| Party | Who |
|---|---|
| Mybizz | The business that provides Mybizz-Ecom to clients |
| Client | The business that subscribes to Mybizz-Ecom and runs a shop |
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

The product is the common part of every Mybizz application plus the Ecom part. The Ecom part, in the numbers and names of the suite feature register, is described in the feature folders of Mybizz-Ecom's own features (f-059 to f-069) and in the designs of the shared features (f-033 to f-042):

| Feature | Name |
|---|---|
| f-038 | Catalogue of physical and digital products |
| f-039 | Stock |
| f-040 | Orders and counter sales |
| f-041 | Collection and digital downloads |
| f-042 | Shipping by Easyship |
| f-033 | Tax by Stripe Tax Basic |
| f-034 | System and display currencies |
| f-036 | Stripe disputes |
| f-037 | Consumer protection rule sets |
| f-059 | Pricing and price lists |
| f-060 | Cart |
| f-061 | Checkout |
| f-062 | Storefront |
| f-063 | Returns and refunds of shipped goods |
| f-064 | Discounts |
| f-065 | Delivery zones |
| f-066 | Product feeds to Google Shopping, Facebook, Instagram and TikTok |
| f-067 | Gift cards |
| f-068 | Returns Policy and Delivery Policy clauses |
| f-069 | Website layouts for shops |

The common part is defined in `project-library-global` (the suite feature register and `mybizz-suite-design.md`). It includes email by forwarding or domain mailboxes, as the client chooses (f-018), and the front desk (f-043 to f-049). The shared features and parts Mybizz-Ecom uses are those of its column in [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md).

---

## 7. Price and Terms

- Prices, plans, terms, assisted setup and the Enterprise plan: [[[default:adr-global/adr-tiers-model]]](C:/dev/project-library-global/adr-global/adr-tiers-model.md).
- Unlimited team members at no extra cost; no Mybizz transaction fee and no add-ons.
- Billing through Paddle and the referral credit: [[[default:shared-features/shared-f-013/scope]]](C:/dev/project-library-global/shared-features/shared-f-013/scope.md).

---

## 8. Market Position

The market position, the competitor prices and the comparison Mybizz-Ecom sells on are in [[[data-mybizz-mgt:business/mybizz-ecom/mybizz-ecom-market-position]]](C:/data-mybizz-mgt/business/mybizz-ecom/mybizz-ecom-market-position.md).

---

## 9. What Mybizz-Ecom Is Not

- Not a marketplace: each client runs the client's own shop on the client's own domain.
- Not a merchant of record: the client is the seller, collects the client's own payments and accounts for the client's own tax.
- Not an enterprise platform: no headless storefronts, no custom code by clients.
- Not a builder for hobby sellers.
- **Marketplace selling** (Amazon, eBay, Etsy), **company buying teams** (several people buying on one business customer's account, with spending limits and approvals) and **built-in demand forecasting** are product directions of `mb-4-ecom` (`mb-4-ecom-architecture-reference.md`, section 9).
- **Tax filing.** Mybizz-Ecom works out and records tax; the client files the client's own tax returns, or has a filing service or an accountant file the returns.
- **Selling inside other platforms' own checkouts** (TikTok Shop, marketplace checkouts): customers buy in the client's own shop.
- **Subscriptions, memberships and subscription boxes,** which belong to Mybizz-Subs.

---

## 10. Architectural Parameters

`mb-4-ecom-architecture-reference.md` states the architecture: the five-app structure, one instance and one database per client, client data in the client's own R2 storage, the heartbeat to Mgmt, resilience and Anvil's accepted limits. Client instances (App 4) are hosted as every Mybizz client instance is hosted.

---

## 11. How Mybizz-Ecom Is Built

1. Every Mybizz application is scoped, and the schema of every feature it uses is final in that feature's `{folder}-schema.md`, before any application is built.
2. The build method is set in `project-library-global/docs-platform/project-suite-scope/mybizz-suite-design.md`, section 3.
3. PDLF builds `mb-4-ecom` from this concept, the Ecom documents and the common designs in `project-library-global`, and runs it through every phase to release.

---

## 12. Success Measures

- Time from sign-up to first order taken in the client's shop: under 14 days.
- Share of clients connecting Easyship and Stripe Tax.
- Client instance health in Mgmt: no client instance at the limit of the instance's plan tier without a raise scheduled.
- Mybizz's business measures for Mybizz-Ecom are in [[[data-mybizz-mgt:business/mybizz-ecom/mybizz-ecom-business-plan]]](C:/data-mybizz-mgt/business/mybizz-ecom/mybizz-ecom-business-plan.md).

---

## 13. Risks and How Mybizz-Ecom Answers Them

| Risk | Answer |
|---|---|
| A client's sales spike slows the client's shop | Each client runs in a separate container; Mgmt raises a busy container's memory automatically, and a shop that outgrows a standard client instance moves to Mybizz-Ecom Enterprise on a dedicated server |
| Tax and consumer law vary by country | Stripe Tax Basic for automatic rates, consumer rule sets per zone, and the client's acceptance of the client's own legal and tax responsibility |
| Providers change terms or prices | The client's own provider accounts carry the providers' terms. Stripe is the one payment provider of every Mybizz application. Easyship reaches many couriers, and the client's own courier can be linked through Easyship or entered by hand, so no single courier is essential |
| Disputes and chargebacks | Disputes arrive automatically with deadlines, alerts and an evidence pack built from the order, the accepted policies and the tracking record |

---

*End of `mb-4-ecom-concept`*

## Links

- **Uses:** [[[data-mybizz-mgt:business/mybizz-ecom/mybizz-ecom-business-plan]]](C:/data-mybizz-mgt/business/mybizz-ecom/mybizz-ecom-business-plan.md) (the business); [[[data-mybizz-mgt:business/mybizz-ecom/mybizz-ecom-market-position]]](C:/data-mybizz-mgt/business/mybizz-ecom/mybizz-ecom-market-position.md) (market); [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md) (feature numbers); [[[default:adr-global/adr-tiers-model]]](C:/dev/project-library-global/adr-global/adr-tiers-model.md) (pricing); [[[default:shared-features/shared-f-013/scope]]](C:/dev/project-library-global/shared-features/shared-f-013/scope.md) (billing); [[[mb-4-ecom-project-library:docs-local/mb-4-ecom-feature-list]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/docs-local/mb-4-ecom-feature-list.md) (every feature); [[[mb-4-ecom-project-library:docs-local/mb-4-ecom-architecture-reference]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/docs-local/mb-4-ecom-architecture-reference.md) (technical facts).
- **Topics:** business.
