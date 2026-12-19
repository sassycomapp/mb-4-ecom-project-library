---
title: "mb-4-ecom-commerce-lifecycles"
updated: "2026-12-19"
doc-id: "mb-d483b49a"
---
# Mybizz-Ecom — Commerce Lifecycles

The states every Ecom record passes through, what moves the record from one state to the next, and what each state allows. Tables and columns are those of each feature's `schema.md`; feature numbers are those of the suite feature register. The lifecycles of the cart, return, discount, price list, gift card and product feed are in those features' folders.

**Part:** trade.

---

## Parties

The parties are named in `mb-4-ecom-architecture-reference.md`.

## Rules for every lifecycle

- **One server function per transition.** Each transition below is one server function. The function checks the current state, applies the change and writes the `activity_log` entry, all inside one Data Tables transaction. A transition that is not listed is refused with a clear message.
- **Terminal states stay terminal.** A record in a terminal state is never changed again, except where a lifecycle names an exception.
- **Payments come from the payment provider.** A payment is `succeeded` only when the payment provider's signed webhook says so, never because the browser says so. Webhooks follow Webhook Architecture: answered at once, processed in a background task, and refused when the webhook's event id has already been processed.
- **Timed changes run as scheduled tasks.** Every "after N minutes" or "when the date passes" below is a scheduled task that runs every 5 minutes, unless the lifecycle states another interval.

---

## 1. Product

`products.status`: `draft`, `published`, `archived`.

- `draft` → `published`: the product has a title, a handle, at least one active variant with a price, and an image. Sets `published_at`.
- `published` → `draft`: hidden from the storefront; carts holding the product's variants show the product as unavailable at the cart's next change.
- `draft` / `published` → `archived`: hidden everywhere except in past orders and reports.
- `archived` → `draft`: brought back for editing.

A product is deleted only when the product has never been in a cart or an order. Otherwise the product is archived.

---

## 2. Stock reservation

Designed in [[[default:shared-features/shared-f-039/specification]]](C:/dev/project-library-global/shared-features/shared-f-039/specification.md) 1.2: a cart going to payment reserves its lines `held` until the checkout expires, `committed` when the order is placed, `released` when the payment fails or expires, the order is cancelled or the goods leave.

---

## 4. Order

Designed in [[[default:shared-features/shared-f-040/specification]]](C:/dev/project-library-global/shared-features/shared-f-040/specification.md): statuses, placing, counter and team orders, pay on invoice, cancellation, completion and the order viewer. Mybizz-Ecom adds:

- **Created from the cart.** The order is drafted from the cart when the cart goes to payment, in place of Buy now (specification 1.2 step 7), and placed when the payment succeeds or when gift cards cover the whole total.
- **At placing**, in the same transaction: discount redemptions are recorded and `used_count` raised; gift-card amounts are taken.
- **At cancellation**: discount redemptions are reversed and `used_count` lowered.
- **Fulfilment status** is worked out from the order's shipments every time a shipment changes; `delivered` when every shipment is delivered or collected.

---

## 5. Payment

Designed in [[[default:shared-features/shared-f-040/specification]]](C:/dev/project-library-global/shared-features/shared-f-040/specification.md) 1.4 with the common payments feature: Checkout opened for the order's total less any gift-card amount, the order placed by Stripe's signed webhook, a late payment re-reserved or refunded, refunds with Credit Notes, and the order's `system_amount`.

---

## 6. Shipment

`shipments.status`: `preparing`, `shipped`, `delivered`, `cancelled`.

- **Created `preparing`** when a team member chooses which unshipped units of an order go in a parcel, and from which location. A packing slip can be printed.
- **Buying the label.** When Easyship is connected (f-042), the team member presses Buy label: the server sends the parcel's weight, size, addresses and chosen courier service to Easyship, and stores the returned label, tracking number, tracking link and label cost on the shipment. The label prints from the shipment. Easyship charges the client's own Easyship account; a label on the client's own courier account, linked through Easyship, is charged by that courier. When Easyship is not connected, the team member types the carrier and tracking number.
- `preparing` → `shipped`: the team member enters the carrier and tracking number (or the collection is handed over). In one transaction, `on_hand` falls at the shipment's location, the reservations are released, `stock_movements` rows of reason `shipped` are written, `order_items.shipped_quantity` rises, and the customer receives the shipping email with the tracking link.
- `shipped` → `delivered`: set when Easyship's tracking webhook reports delivery; marked by a team member; or automatically 14 days after shipping when neither has happened.
- `preparing` → `cancelled`: the parcel is not sent; the parcel's units become unshipped again.
- `delivered` and `cancelled` are terminal.

**Collection orders** follow the same states: `shipped` means "ready for collection" (the customer is emailed), and `delivered` means collected.

**Digital lines** need no shipment. When the order is placed, the customer receives a download link for each digital line. Each download is served by the server from the client's R2 bucket, counted in `download_count`, and refused after `selling_settings.digital_download_limit` downloads or after `download_expires_at`. A team member can reset the count and the date for a customer.

---

## 10. Dispute

Designed in [[[default:shared-features/shared-f-036/specification]]](C:/dev/project-library-global/shared-features/shared-f-036/specification.md): the dispute follows Stripe's statuses, and a lost or accepted dispute is a chargeback with a Credit Note.

---
