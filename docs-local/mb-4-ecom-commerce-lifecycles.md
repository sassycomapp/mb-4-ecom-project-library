---
title: "mb-4-ecom-commerce-lifecycles"
updated: "2026-12-16"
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

`stock_reservations.status`: `held`, `committed`, `released`.

- **Created `held`** when a cart goes to payment, one row per cart line of a variant with `manage_stock` set. `stock_levels.reserved` rises by the quantity. `expires_at` = now + `selling_settings.cart_hold_minutes`.
- `held` → `committed`: the cart's payment succeeds and the order is placed. The row gains `order_item_id`.
- `held` → `released`: the hold expires, the payment fails, or the customer goes back to the cart. `reserved` falls by the quantity.
- `committed` → `released`: the order line is shipped (the shipment also lowers `on_hand`) or the order is cancelled. `reserved` falls by the quantity.

**Choosing the location.** Stock is reserved at `selling_settings.default_stock_location_id` when that location holds enough. Otherwise the stock is reserved at the active location with the most available stock. For a collection order, the stock is reserved at the pickup location.

**Backorder.** A variant with `allow_backorder` set may be reserved beyond the variant's available stock. The order line is then shown to team members as awaiting stock.

**Low-stock alert.** When available stock falls to or below the variant's threshold, the Owner and Managers receive one notification, and `low_stock_alerted_at` is set. The alert is not repeated until stock has risen above the threshold.

---

## 4. Order

An order has three statuses, each answering one question:

| Column | Question | Values |
|---|---|---|
| `status` | Where is the order as a whole? | `draft`, `placed`, `completed`, `cancelled` |
| `payment_status` | Has the order been paid? | `unpaid`, `paid`, `partially_refunded`, `refunded` |
| `fulfilment_status` | Has the order been sent? | `not_shipped`, `partially_shipped`, `shipped`, `delivered` |

### 4.1 Status

- **Created `placed`** when an online cart's payment succeeds, or when gift cards cover the cart's whole total. In the same transaction: the order number is taken from `selling_counters`, the order's currency is recorded, the lines are copied with the lines' snapshots, reservations are committed, discount redemptions are recorded and `used_count` raised, the customer is matched to a contact by email or a new contact is created (source `order`), the paid invoice is issued through the common invoicing feature, and the order confirmation email is queued.
- **Created `placed` on invoice** when a signed-in business customer whose contact has `pay_on_invoice_allowed` set chooses Pay on invoice (f-032). No payment provider payment is opened. In one transaction the order is placed as above, with `payment_status` `unpaid` and `pay_on_invoice` set, and the invoice is issued with the contact's `payment_terms_days` and sent. The common invoicing feature sends overdue reminders, and the recorded payment of the invoice moves the order to `paid`. Mybizz offers no credit applications, credit accounts or credit limits; whether a customer may pay on invoice terms is the client's decision, per contact.
- **Created `draft`** when a team member builds an order for a customer (by phone, in person or for a trade customer). A draft holds no stock and can be edited freely.
- `draft` → `placed`: the team member places the order. Stock is reserved and committed at once. The order is either paid by a payment link sent to the customer, or marked paid by cash or bank transfer through the common payments feature.
- `placed` → `completed`: every physical line is delivered or collected, and every digital line has been made available. Sets `completed_at`. Returns remain possible within the return window.
- `draft` → `cancelled`: discarded.
- `placed` → `cancelled`: only while nothing has been shipped. Reservations are released, discount redemptions are reversed and `used_count` lowered, a paid order is refunded in full (section 5), and the customer is emailed. Sets `cancelled_at` and `cancel_reason`.
- `completed` and `cancelled` are terminal.

### 4.2 Payment status

- `unpaid` → `paid`: the order's payments reach the order total.
- `paid` → `partially_refunded`: a refund less than the amount paid succeeds.
- `paid` / `partially_refunded` → `refunded`: refunds reach the amount paid.

### 4.3 Fulfilment status

Worked out from the order's shipments every time a shipment changes:

- `not_shipped`: no line shipped.
- `partially_shipped`: some physical units shipped, some not.
- `shipped`: every physical unit shipped.
- `delivered`: every shipment delivered or collected.

An order with only digital lines goes straight to `delivered` when the order is placed.

### 4.4 Permitted actions in the order viewer

| Status | Edit lines | Place | Create shipment | Mark delivered | Refund | Start return | Cancel | Resend confirmation |
|---|---|---|---|---|---|---|---|---|
| Draft | Yes | Yes | No | No | No | No | Yes | No |
| Placed, not shipped | No | No | Yes | No | Yes | No | Yes | Yes |
| Placed, partly or fully shipped | No | No | Yes, for unshipped units | Yes | Yes | Yes | No | Yes |
| Completed | No | No | No | No | Yes | Yes, within the return window | No | Yes |
| Cancelled | No | No | No | No | No | No | No | No |

---

## 5. Payment

Mybizz-Ecom uses the common payments feature and the payment provider Stripe. Every payment, refund and chargeback is a row of the common `payments` table, linked from `sales_orders.payment_ids`. Financial records never link back to orders.

- **Opening a payment.** When the cart goes to payment, the server creates a checkout with the payment provider for the cart's total, less any gift card amount, in the cart's currency and stores the checkout reference in `carts.gateway_session_ref`. Card details never reach Mybizz ([[[default:adr-global/adr-payment-security-boundary-vault|Payment Security Boundary]]](C:/dev/project-library-global/adr-global/adr-payment-security-boundary-vault.md)).
- **The books.** When Stripe reports a payment or refund, the common payments feature records the system-currency amount the provider paid in or took out (`payments.system_amount`), and the order's `system_amount` follows. The client's accounts and reports use `system_amount` only.
- **Charged at once.** The payment is captured when the customer pays. Mybizz does not hold authorised-but-uncaptured payments.
- **Tax record.** With `stripe_tax`, the order's tax calculation is recorded as a Stripe Tax transaction when the order is placed, and reversed in proportion with every refund, so the client's tax reports in Stripe match Mybizz-Ecom.
- **Succeeded.** The payment provider's webhook marks the payment `succeeded`. The webhook's background task places the order (section 4.1) in one transaction.
- **Failed.** The payment is `failed`, the cart returns to `active` and the customer may try again.
- **Late payment.** If a payment succeeds after the cart's hold has expired, the server tries to reserve the stock again inside the same transaction that places the order. If the stock is still available, the order is placed as normal. If not, the payment is refunded in full at once, and the customer and the Owner are emailed.
- **Refunds.** A refund is made from the order or from a return, for any amount up to the amount paid less earlier refunds. The refund is made in the order's currency, through the payment provider that took the payment, or recorded as a manual refund for cash or bank transfer, and is a `payments` row of `kind` `refund`. A Credit Note is issued and linked in `sales_orders.credit_note_ids`; the invoice is never changed. `sales_orders.refunded_total` and `payment_status` follow.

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

`order_disputes.status`: `open`, `evidence_submitted`, `won`, `lost`, `accepted`.

- **Created `open`** when Stripe reports a dispute or chargeback by webhook. The Owner and Managers are alerted with the evidence deadline, and the order shows a dispute banner.
- **Evidence.** The dispute screen gathers the order, the invoice, the accepted policy versions and acceptance time from the common consents record, the shipment's tracking number and delivery confirmation, and the customer's messages, ready to send to the payment provider.
- `open` → `evidence_submitted`: a team member sends the evidence through the payment provider.
- `open` → `accepted`: a team member accepts the dispute without contest. The disputed amount is recorded as a refund.
- `evidence_submitted` → `won` / `lost`: set by the payment provider's webhook. A lost dispute is recorded as a refund. Terminal.
- The Owner and Managers are reminded two days before `evidence_due_at` while the dispute is `open`.

---
