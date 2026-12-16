---
title: "mb-4-ecom-f-063-schema"
updated: "2026-12-16"
doc-id: "mb-17ff643e"
---
# mb-4-ecom-f-063 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `returns`
A return of items from one order (f-063).

| Column | Type | Notes |
|---|---|---|
| `return_number` | string | `RET-{year}-{sequence}` |
| `order_id` | link → sales_orders | |
| `contact_id` | link → contacts | |
| `status` | string | `requested` / `approved` / `received` / `closed` / `rejected` / `cancelled` |
| `requested_by` | string | `customer` / `team` |
| `resolution` | string | `refund` / `replacement` |
| `return_location_id` | link → stock_locations | Where the items are sent back to |
| `return_tracking_number` | string | |
| `refund_amount` | number | In cents of the order's currency; set at approval, confirmed at receipt |
| `refund_shipping` | bool | True: the original delivery charge is refunded too |
| `is_cancellation` | bool | True: a consumer's cancellation within the statutory period of the order's consumer rule set |
| `return_label_file_id` | link → files | A prepaid return label bought through the courier practitioner |
| `proof_of_posting_at` | datetime | When the customer gave proof of sending the goods back |
| `refund_due_by` | datetime | For a cancellation: the earlier of received date and proof of posting, plus `refund_deadline_days` |
| `refund_payment_id` | link → payments | The refund, once made |
| `replacement_order_id` | link → sales_orders | For `replacement` |
| `customer_note` | string | |
| `internal_note` | string | |
| `handled_by` | link → users | |
| `requested_at` | datetime | |
| `approved_at` | datetime | |
| `received_at` | datetime | |
| `closed_at` | datetime | |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

## `return_items`
The order lines and quantities in one return (f-063).

| Column | Type | Notes |
|---|---|---|
| `return_id` | link → returns | |
| `order_item_id` | link → order_items | |
| `quantity` | number | Requested |
| `received_quantity` | number | |
| `reason` | string | `wrong_size` / `not_as_described` / `damaged` / `faulty` / `changed_mind` / `other` |
| `condition` | string | Set at receipt: `restock` / `damaged` |
| `note` | string | |
| `created_at` | datetime | |
| `updated_at` | datetime | |
