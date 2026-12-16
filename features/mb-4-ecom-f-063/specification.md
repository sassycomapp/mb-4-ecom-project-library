---
title: "mb-4-ecom-f-063-specification"
updated: "2026-12-16"
doc-id: "mb-0b8d068a"
---
# mb-4-ecom-f-063 — Specification

The record's lifecycle, under the rules for every lifecycle in `mb-4-ecom-commerce-lifecycles.md`.

`returns.status`: `requested`, `approved`, `received`, `closed`, `rejected`, `cancelled`.

- **Created `requested`** by the customer in the customer portal, for delivered units, within `selling_settings.return_window_days` of delivery, with a reason per line; or by a team member at any time.
- **Cancellation by a consumer.** A return requested by a consumer within the `min_cancellation_days` of the order's consumer rule set is a cancellation (`is_cancellation` set). A cancellation needs no reason, cannot be rejected, and is approved automatically with resolution `refund`. The refund covers the items and, when `refund_basic_delivery` is set and every item of the order comes back, the standard delivery charge. `refund_due_by` is set as soon as the goods are received or the customer gives proof of posting, whichever is first; the Owner and Managers are alerted two days before `refund_due_by` passes.
- `requested` → `approved`: a team member approves the return, sets the resolution (`refund` or `replacement`) and, for a refund, the refund amount. The customer is emailed the return address and instructions, and a prepaid return label when `selling_settings.return_shipping_paid_by` is `business` and Easyship is connected.
- `requested` → `rejected`: a team member declines the return, with a reason emailed to the customer. A cancellation cannot be rejected. Terminal.
- `approved` → `received`: the items arrive. For each line the team member records the quantity received and the condition of the items. `restock` units raise `on_hand` with a `returned` stock movement; `damaged` units are recorded on the return line only and do not change stock. `order_items.returned_quantity` rises.
- `received` → `closed`: the resolution is carried out. For `refund`, the refund is made (section 5) and linked in `refund_payment_id`. For `replacement`, a new order is placed for the same items at a price of zero, linked in `replacement_order_id`, and shipped as normal. The customer is emailed.
- `requested` / `approved` → `cancelled`: withdrawn by the customer or a team member. Terminal.
- `closed`, `rejected` and `cancelled` are terminal.

## Permitted actions in the return viewer

| Status | Approve | Reject | Mark received | Close | Cancel |
|---|---|---|---|---|---|
| Requested | Yes | Yes, except a cancellation | No | No | Yes |
| Approved | No | No | Yes | No | Yes |
| Received | No | No | No | Yes | No |
| Closed, Rejected, Cancelled | No | No | No | No | No |
