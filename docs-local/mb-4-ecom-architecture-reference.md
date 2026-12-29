---
title: "mb-4-ecom-architecture-reference"
updated: "2026-12-28"
doc-id: "mb-c54ed60b"
type: project
tags: ["hosting", "database"]
aliases: ["mb-c54ed60b"]
---
# Mybizz-Ecom — Architecture Reference

## Authority

This document is the build standard for the architecture of Mybizz-Ecom (`mb-4-ecom`). Agents build from this document. Where `mb-4-ecom-concept.md` or `mb-4-ecom-architecture-explainer.md` differs from this document on a technical fact, this document is correct. Where this document differs from `mb-4-ecom-concept.md` on intent, the concept is correct and this document is corrected.

This document states the architecture decisions and facts that govern `mb-4-ecom`, the e-commerce application of Mybizz. Everything `mb-4-ecom` shares with the other Mybizz projects is governed by [[[default:policy-global/pol-common-aspects-for-mybizz-anvil-applications|Common Aspects for Mybizz Anvil Applications]]](C:/dev/project-library-global/policy-global/pol-common-aspects-for-mybizz-anvil-applications.md); this document states only how those aspects apply to e-commerce and what is particular to e-commerce.

Mybizz-Ecom's own features are specified in their feature folders, `features/mb-4-ecom-f-nnn/`. How Mybizz-Ecom uses the shared features is in `mb-4-ecom-feature-list.md` and `mb-4-ecom-commerce-lifecycles.md`.

## Parties

| Party | Who |
|---|---|
| Mybizz | The business that provides the application to clients |
| Client | The business that subscribes to Mybizz and runs a shop |
| Team member | A person who works for the client and signs in to the client's application; the Owner and the Managers are team members |
| Customer | A person or a business that buys from a client's shop. A private customer buys as a private person (a consumer, in law); a business customer buys for a business |
| Provider | An outside service the client connects with the client's own account: Stripe, Stripe Tax, Easyship, Cloudflare |

## 1. What mb-4-ecom is

`mb-4-ecom` is Mybizz-Ecom, the e-commerce application that Mybizz provides to businesses that sell products. The concept, price and market position are in `mb-4-ecom-concept.md`. Each client receives an online shop and a back office: catalogue, cart, checkout, orders, delivery, returns, customers, discounts and payments. `mb-4-ecom` is built on Anvil.works, in Python, by PDLF.

`mb-4-ecom` shares the architecture and infrastructure of every Mybizz application (`mb-1-fda`, `mb-2-subs`, `mb-3-cs`, `mb-4-ecom`). The applications differ in the trade part: `mb-4-ecom` centres on selling goods. Every feature common to several applications is designed once in `project-library-global` and built the same way in each application, which shares nothing with another at runtime ([[[default:adr-global/adr-common-architecture-across-mybizz-applications|Common Architecture Across Mybizz Applications]]](C:/dev/project-library-global/adr-global/adr-common-architecture-across-mybizz-applications.md)).

## 2. The reference platform

Mybizz-Ecom's commerce structure follows Medusa (`medusajs.com`, v2.22.1), an open-source commerce platform written in TypeScript on Node.js. Mybizz takes only the commerce structure, the domain and the workflows; no Medusa code is used. The Ecom documents and feature folders hold the full design, so Medusa is not part of the context.

**How Medusa's layers map to Anvil:**

| Medusa | In `mb-4-ecom` |
|---|---|
| API routes | Anvil server functions called by the application's forms; HTTP endpoints for provider webhooks and the management endpoints |
| Workflows | Server functions built on pure-logic modules, so the business rules are tested separately |
| Commerce modules and data models | Anvil Data Tables with model classes; behaviour that belongs to one table lives on the table's model class |
| Event bus and subscribers | Anvil background tasks |
| Scheduled jobs | Anvil scheduled tasks |
| Locking | Anvil Data Tables transactions |
| File storage | The client's own R2 buckets |
| Notifications | Amazon SES; Anvil's system email through SES |
| Analytics | The application's own metrics tables, reported to Mgmt |
| Admin dashboard | The application's admin forms, in Material 3 |

## 3. The five-app structure for e-commerce

`mb-4-ecom` uses the five-app structure exactly as every Mybizz application does ([[[default:specifications-global/spec-five-app-architecture-model|Five-App Architecture Model]]](C:/dev/project-library-global/specifications-global/spec-five-app-architecture-model.md)).

- **Never multi-tenant.** Each client is a separate client instance (App 4) with a separate database ([[[default:specifications-global/spec-client-instance-hosting|Client Instance Hosting]]](C:/dev/project-library-global/specifications-global/spec-client-instance-hosting.md)).
- **Where a client instance runs.** Each client instance is a Docker container running the Anvil App Server on a Mybizz Hetzner Cloud application server (`CPX42`: 8 vCPU, 16 GB memory), with the client's own database in Mybizz's Ubicloud managed PostgreSQL service. An application server holds 12 places; a standard container has 1 GiB of memory and takes one place, and Mgmt raises a busy container to 2 GiB (two places) automatically. Each standard client database user holds at most 3 database connections (10 for Enterprise), with a 60-second statement timeout.
- **Load stays in each client instance.** A client's transactions run in the client's own instance. App 2 is a code dependency and carries no client traffic, so 100 clients running 100 transactions each place 100 transactions on each instance and none on App 2.
- **Isolation.** One client's traffic, fault or heavy query cannot slow down or expose another client.
- **Enterprise.** A shop that is large all year runs on the suite-wide Enterprise hosting plan, a dedicated server of the client's own, as `adr-tiers-model.md` in `project-library-global` sets out. The client instance is built from the same release image as every other client instance, so App 2 and every release stay the same.

## 4. Data design

- The schema is designed in App 1, published through App 2 and carried by App 3. No code creates or alters tables.
- The schema is designed up front for the whole commerce domain (the `{folder}-schema.md` of each feature it uses, as the feature register lists them), with room to grow:
  - every core table (products, variants, orders and so on) carries a metadata column for client-level attributes, such as extra checkout fields;
  - product choices such as colour or size use option tables: an option table and an option value table, with each variant linked to the option values the variant carries.
- A later schema change adds only new tables or nullable columns. The change reaches App 3 at release and every client instance through the release image, whose build stops on any table or column removed, renamed or retyped ([[[default:specifications-global/spec-deployment|Deployment]]](C:/dev/project-library-global/specifications-global/spec-deployment.md)).
- Lifecycles (cart, order, payment, shipment, return, dispute) are explicit state machines, set out in `mb-4-ecom-commerce-lifecycles.md` and, for the cart and the return, in the f-060 and f-063 folders.

## 5. Storage and client exit

- Storage, backups, history and leaving Mybizz with the data are designed in [[[default:shared-features/shared-f-008/scope]]](C:/dev/project-library-global/shared-features/shared-f-008/scope.md).

## 6. Management and health

- Each client instance pushes a heartbeat of the instance's health and resource use (release, errors, running tasks, database size, last team sign-in and daily usage figures, f-012) to Mgmt on a schedule. Mgmt never polls the instances, so Mgmt does not slow down as the number of clients grows.
- Resizing and the Enterprise plan: [[[default:shared-features/shared-f-011/scope]]](C:/dev/project-library-global/shared-features/shared-f-011/scope.md). A client instance that stays near the 2 GiB limit or the database connection limit is a candidate for Enterprise.

## 7. Resilience

- **Webhooks** from providers (payments, shipping, tax, disputes) return 200 at once, are processed in a background task, and are idempotent by event id, so a provider's retry never charges or ships an order twice.
- **Outbound calls** to providers retry with backoff when rate-limited. Rate limits apply per client instance.
- **Background tasks** (stock alerts, product feeds, reports, imports) run inside the client's container and share the container's memory and database connections with the live client instance, so heavy tasks run in the quiet hours.
- **Traffic spikes.** Digital files are served from the client's R2 bucket, outside the container; product images are held and served by the client instance (f-029). A sudden spike of shoppers (for example a flash sale) queues on the container's 3 database connections, so the client instance responds slowly at the peak; Mgmt raises the container to 2 GiB when the spike pushes memory use past 80%. The Enterprise hosting plan is for a shop that is large all year, not for a short spike.

## 8. Anvil's limits, accepted

- No push connections to the browser: near-real-time updates use polling.
- Each standard client instance shares an application server with up to 11 other client instances, with the memory and database connection limits of section 3.
- The application is bound to Anvil: the forms and the server-call layer would be rewritten to move elsewhere. Anvil is chosen for Python throughout and the dependency model that makes the five-app structure possible; the Anvil App Server runs each client instance on Mybizz's own servers.

## 9. Product directions

These are candidate features that use the five-app structure and Python to set `mb-4-ecom` apart. Which of these features enter the application is decided at PDLF Steps 12 and 14.

- **Company buying teams:** several people buying on one business customer's account, with spending limits and approvals; customer-specific catalogues.
- **Built-in analytics:** demand forecasting, reorder alerts and product recommendations, computed in each client's own instance with Python, so customer data never leaves the client's instance.
- **No-code storefront configuration:** the client arranges home-page sections, colours, navigation and features, and adds custom checkout fields stored in the metadata columns, all through settings.
- **Multi-channel selling:** stock and orders synchronised with external marketplaces (for example Amazon, eBay and Takealot) by background tasks.

## 10. What is particular to mb-4-ecom

Sections 3 to 8 apply the common aspects. What is particular to `mb-4-ecom` is the Ecom part: the commerce domain mapped to Anvil (section 2), the schema, the lifecycles and the features of the Ecom documents and feature folders, and the product directions (section 9).

## 11. App 3 and `mb-4-ecom-deploy`

The method is [[[default:specifications-global/spec-client-app-and-deploy]]](C:/dev/project-library-global/specifications-global/spec-client-app-and-deploy.md). App 3 holds no form, no server module and no data; App 3's repository and `mb-4-ecom-deploy` carry a README stating this rule, and the image build stops if App 3 holds a form or server module. Mybizz-Ecom's own contents:

| Item | Mybizz-Ecom |
|---|---|
| Tables applied | the tables of the features and parts the feature register gives it, each in its feature's `{folder}-schema.md` |
| Startup form | `auth.LoginForm` in `master_template` |
| Anvil dependencies | `master_template`; through it, `m3` and Anvil Routing |
| Users service settings | f-001 |
| Python packages | `pyotp` (the Vault code), `reportlab` (invoices and quotes) |
| Container and address | `[client-name]-ecom` at the client's own domain |

Scheduled tasks, in addition to those every App 3 holds:

| Task | Schedule (UTC) | Feature |
|---|---|---|
| Demo reset: as [[[default:shared-features/shared-f-014/specification]]](C:/dev/project-library-global/shared-features/shared-f-014/specification.md) section 1.3 | Daily at 00:30 | f-014 |
| Overdue invoices: marks each overdue invoice and sends its reminder | Hourly in UTC, once per local date | f-032 |
| Exchange rates fetched when published; storefront prices in other currencies recalculated at the official rate | Hourly in UTC; prices once per local date | f-034 |
| Stock holds: `release_expired_stock_holds` releases each hold past its checkout's expiry (f-039 specification 1.2) | Every 5 minutes | f-039 |
| Abandoned carts: `find_abandoned_carts` fires `cart_abandoned` once per cart (f-060 specification 1.3) | Every 15 minutes | f-060 |
| Cart expiry: `expire_carts` expires carts unchanged for 30 days | Hourly | f-060 |
| Email sequences and broadcasts: sends each due sequence step and scheduled broadcast | Every 15 minutes | f-019 |
| Automation: runs each due automation rule and task reminder | Every 15 minutes | f-021 |
| Quote expiry: `expire_quotes` | Hourly | f-017 |
| Review requests: `send_review_requests` | Hourly | f-024 |
| Blog: `publish_scheduled_posts` | Every 15 minutes | f-030 |
| Stripe status: `refresh_stripe_status` | Daily | f-032 |
| Stripe events: `retry_stripe_events` | Every 5 minutes | f-032 |
| Tax: `refresh_tax_display` (once per local date) and `refresh_tax_numbers` | Hourly | f-033 |
| Disputes: `remind_disputes` | Hourly | f-036 |
| Consumer notices: `send_subscription_notices` | Hourly | f-037 |
| Downloads: `release_downloads` | Hourly | f-041 |
| Shipment tracking: `check_tracking` | Daily at 05:30 | f-042 |
| Courier events: `retry_easyship_events` | Every 5 minutes | f-042 |
| Price lists: `advance_price_lists` | Every 5 minutes | f-059 |
| Return photos: `remove_return_photos`, once per local date | Hourly | f-063 |
| Discounts and sales: `advance_discounts` | Every 5 minutes | f-064 |
| Product feeds: `build_feeds` | Hourly | f-066 |
| Gift cards: `send_gift_cards` | Every 15 minutes | f-067 |
| Lead follow-up: `run_followups` | Hourly | f-021 |
| Device check: `check_sms_device` | Every 15 minutes | f-047 |

## 12. Schema Rules

Rules every Mybizz-Ecom table follows, in addition to the suite rules of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

- **The common rules apply.** One instance per client, UTC datetimes, money in whole cents of the currency named on the record, credentials only in the Vault, and the naming and standard columns of [[[default:specifications-global/spec-nomenclature|Nomenclature]]](C:/dev/project-library-global/specifications-global/spec-nomenclature.md).
- **One direction.** An Ecom table may link to a common table. No common table links to an Ecom table, except `stock_movements.return_id` (f-039). Where an Ecom record needs a common record (a payment, an invoice, a contact), the Ecom table holds the link.
- **Currencies.** One system currency, derived from the tax country at onboarding and fixed, for books, reports and tax returns; the client prices every product once, in the system currency; the storefront shows and charges the system currency, one nominated currency, or the currency of the customer's region; refunds are paid in the currency the customer paid in.
- **Display prices.** Product prices, delivery charges, fixed-amount discounts and minimum order amounts are set in the system currency and converted for display at the official rate, with the client's rounding and margin.
- **The books.** Carts, orders, refunds and gift cards carry the customer's `currency`, and the amounts of those records are in that currency. Each order's `system_amount` is the sum of the `system_amount` of the order's payments less refunds, as Stripe reports the payments through the common `payments` table. Accounts, reports and performance figures use the system currency only.
- **Snapshots.** An order line stores the product title, variant title, SKU, unit price and tax rate as these were when the order was placed. Later changes to the product never change a placed order.
- **Never deleted.** Rows of `sales_orders`, `order_items`, `shipments`, `returns`, `stock_movements` and `discount_redemptions` are never deleted, apart from a line removed from a draft order and sample rows cleared under f-015; a change of state is a change of status. A product or variant that has been sold is archived, never deleted; a discount that has been used is never deleted, and is ended to stop it.
- **Stock changes in transactions.** Every change to `stock_levels` runs inside one Anvil Data Tables transaction together with the `stock_movements` or `stock_reservations` row that explains the change, so stock can never be sold twice.
- **Customers are contacts.** An Ecom customer is one row of the common `contacts` table ([[[default:adr-global/adr-single-contacts-table|Single Contacts Table]]](C:/dev/project-library-global/adr-global/adr-single-contacts-table.md)), created or matched by email at checkout.

## Links

- **Governs:** [[[default:policy-global/pol-common-aspects-for-mybizz-anvil-applications]]](C:/dev/project-library-global/policy-global/pol-common-aspects-for-mybizz-anvil-applications.md) (common aspects); [[[default:specifications-global/spec-five-app-architecture-model]]](C:/dev/project-library-global/specifications-global/spec-five-app-architecture-model.md) (the five apps); [[[default:specifications-global/spec-client-instance-hosting]]](C:/dev/project-library-global/specifications-global/spec-client-instance-hosting.md) (client instances); [[[default:specifications-global/spec-nomenclature]]](C:/dev/project-library-global/specifications-global/spec-nomenclature.md) (names); [[[default:adr-global/adr-single-contacts-table]]](C:/dev/project-library-global/adr-global/adr-single-contacts-table.md) (one contacts table).
- **Uses:** [[[mb-4-ecom-project-library:docs-local/mb-4-ecom-concept]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/docs-local/mb-4-ecom-concept.md) (the features built); [[[mb-4-ecom-project-library:docs-local/mb-4-ecom-architecture-explainer]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/docs-local/mb-4-ecom-architecture-explainer.md) (plain explanation); [[[mb-4-ecom-project-library:docs-local/mb-4-ecom-commerce-lifecycles]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/docs-local/mb-4-ecom-commerce-lifecycles.md) (record states); [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (tables); [[[default:shared-features/shared-f-008/scope]]](C:/dev/project-library-global/shared-features/shared-f-008/scope.md) (storage and exit); [[[default:specifications-global/spec-deployment]]](C:/dev/project-library-global/specifications-global/spec-deployment.md) (releases); [[[default:anvil-docs/deployment/dependencies]]](C:/dev/project-library-global/anvil-docs/deployment/dependencies.md) (dependency apps).
- **Topics:** hosting; database.
