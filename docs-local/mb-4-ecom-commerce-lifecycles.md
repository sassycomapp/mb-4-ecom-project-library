---
title: "mb-4-ecom-commerce-lifecycles"
updated: "2026-12-28"
doc-id: "mb-d483b49a"
type: project
tags: ["database", "payments"]
aliases: ["mb-d483b49a"]
---
# Mybizz-Ecom — Commerce Lifecycles

The states every Ecom record passes through, what moves the record from one state to the next, and what each state allows. Tables and columns are those of each feature's `{folder}-schema.md`; feature numbers are those of the suite feature register. The lifecycles of the cart, return, discount, price list, gift card and product feed are in those features' folders.

**Part:** trade.

---

## Parties

The parties are named in `mb-4-ecom-architecture-reference.md`.

## Rules for every lifecycle

- **One server function per transition.** Each transition below is one server function. The function checks the current state, applies the change and writes the `activity_log` entry (a cart transition made by the shopper is not logged, `mb-4-ecom-f-060` specification 1.4), all inside one Data Tables transaction. A transition that is not listed is refused with a clear message.
- **Terminal states stay terminal.** The status of a record in a terminal state never changes again, except where a lifecycle names an exception.
- **Payments come from the payment provider.** A card payment is `succeeded` only when the payment provider's signed webhook says so, never because the browser says so. Webhooks follow Webhook Architecture: answered at once, processed in a background task, and refused when the webhook's event id has already been processed.
- **Timed changes run as scheduled tasks.** Every "after N minutes" or "when the date passes" below is a scheduled task that runs every 5 minutes, unless the lifecycle states another interval.

---

## 1. Product

`products.status`: `draft`, `published`, `archived`.

- `draft` → `published`: the product has a title, a handle, at least one active variant with a price, and an image. Sets `published_at`.
- `published` → `draft`: hidden from the storefront; carts holding the product's variants show the product as unavailable at the cart's next change.
- `draft` / `published` → `archived`: hidden everywhere except in past orders and reports.
- `archived` → `draft`: brought back for editing.

A product is deleted only when no variant of the product is on an order (f-038 rule 6). Otherwise the product is archived.

---

## 2. Stock reservation

Designed in [[[default:shared-features/shared-f-039/specification]]](C:/dev/project-library-global/shared-features/shared-f-039/specification.md) 1.2: a cart going to payment reserves its lines `held` until the checkout expires, `committed` when the order is placed, `released` when the payment fails or expires, the order is cancelled or the goods leave.

---

## 4. Order

Designed in [[[default:shared-features/shared-f-040/specification]]](C:/dev/project-library-global/shared-features/shared-f-040/specification.md): statuses, placing, counter and team orders, pay on invoice, cancellation, completion and the order viewer. Mybizz-Ecom adds:

- **Created from the cart.** The order is drafted from the cart when the cart goes to payment, in place of Buy now (specification 1.2 step 7), and placed when the payment succeeds, when gift cards cover the whole total, or at once for Pay on invoice (specification 1.2 step 5).
- **At drafting**, each discount used is held as a `discount_redemptions` row and the gift-card amount is held (`mb-4-ecom-f-064` specification 1.3, `mb-4-ecom-f-067` specification 1.2).
- **At placing**, in the same transaction, each redemption is set `applied` and the gift-card amount is taken.
- **When the draft is discarded or expires, or the order is cancelled**, the redemptions and a gift-card amount still held are set `released`, and a taken gift-card amount is refunded to the card; a discount's uses are counted from its `held` and `applied` rows.
- **Fulfilment status** is worked out from the order's shipments and handovers every time one changes: `delivered` when every physical line has been delivered, `handed_over` when every physical line has been taken at the counter or on collection (f-040 schema).

---

## 5. Payment

Designed in [[[default:shared-features/shared-f-040/specification]]](C:/dev/project-library-global/shared-features/shared-f-040/specification.md) 1.4 with the common payments feature: Checkout opened for the order's total less any gift-card amount, the order placed by Stripe's signed webhook, a late payment re-reserved or refunded, refunds with Credit Notes, and the order's `system_amount`.

---

## 6. Shipment

Designed in [[[default:shared-features/shared-f-042/specification]]](C:/dev/project-library-global/shared-features/shared-f-042/specification.md): a shipment moves `preparing`, `shipped`, `delivered`, `cancelled` or `lost`; Buy label through Easyship or tracking typed by hand; marking it shipped takes the goods out of stock and emails the tracking link; Easyship's tracking webhooks, a team member, or 14 days without news mark it delivered.

**Collection orders** and **digital lines** are designed in [[[default:shared-features/shared-f-041/specification]]](C:/dev/project-library-global/shared-features/shared-f-041/specification.md): collections move `preparing`, `ready`, `collected`, or `cancelled` while not collected; downloads are served from the client's storage by signed addresses, within the line's download count and expiry date.

---

## 10. Dispute

Designed in [[[default:shared-features/shared-f-036/specification]]](C:/dev/project-library-global/shared-features/shared-f-036/specification.md): the dispute follows Stripe's statuses, money taken by a dispute is a `chargeback` payment, reversed if the dispute is won, and a lost or accepted dispute issues a Credit Note.

---

## Links

- **Uses:** [[[mb-4-ecom-project-library:docs-local/mb-4-ecom-architecture-reference]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/docs-local/mb-4-ecom-architecture-reference.md) (the build standard); [[[default:shared-features/shared-f-039/specification]]](C:/dev/project-library-global/shared-features/shared-f-039/specification.md) (stock reservation); [[[default:shared-features/shared-f-040/specification]]](C:/dev/project-library-global/shared-features/shared-f-040/specification.md) (orders and payments); [[[default:shared-features/shared-f-042/specification]]](C:/dev/project-library-global/shared-features/shared-f-042/specification.md) (shipments); [[[default:shared-features/shared-f-041/specification]]](C:/dev/project-library-global/shared-features/shared-f-041/specification.md) (collection); [[[default:shared-features/shared-f-036/specification]]](C:/dev/project-library-global/shared-features/shared-f-036/specification.md) (disputes); [[[default:anvil-docs/data-tables/transactions]]](C:/dev/project-library-global/anvil-docs/data-tables/transactions.md) (state changes).
- **Topics:** database; payments.
