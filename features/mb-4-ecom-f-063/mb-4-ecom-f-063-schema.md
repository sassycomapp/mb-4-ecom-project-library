---
title: "mb-4-ecom-f-063-schema"
updated: "2026-12-28"
doc-id: "mb-17ff643e"
type: feature
tags: ["database", "payments"]
aliases: ["mb-17ff643e"]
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
| `kind` | string | `cancellation` / `fault` / `policy` (scope rule 1) |
| `requested_by` | string | `customer` / `team` |
| `resolution` | string | `refund` / `replacement` / `repair` / `price_reduction` / `none` |
| `return_location_id` | link → stock_locations | Where the items are sent back to |
| `return_tracking_number` | string | |
| `refund_amount` | number | In cents of the order's currency; set at closing (also a price reduction) |
| `no_remedy_reason` | string | Required for `none` |
| `deduction_amount` | number | Cancellation only: loss of value from handling, in cents |
| `deduction_reason` | string | |
| `refund_shipping` | bool | True: delivery is refunded too (specification 1.2 step 3) |
| `return_label_file_id` | link → files | A prepaid return label (f-042) |
| `return_label_cost` | number | In cents of the system currency |
| `proof_of_posting_at` | datetime | When the customer gave proof of sending the goods back |
| `refund_due_by` | datetime | For a cancellation: the earlier of receipt and proof of posting, plus f-037's refund deadline days |
| `credit_note_id` | link → credit_notes | The refund's Credit Note (f-040 `refund_order`) |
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
| `reason` | string | `wrong_size` / `not_as_described` / `damaged` / `faulty` / `changed_mind` / `other`; empty for a cancellation |
| `condition` | string | Set at receipt: `restock` / `damaged` |
| `note` | string | |
| `photo_file_ids` | links → files | Up to 3, in `returns/{id}/` |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## Settings

Keys of the common `config` table (f-004) that this feature owns.

| Key | Type | Notes |
|---|---|---|
| `return_photos_last_run` | date | Local date of the last `remove_return_photos` run |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code); [[[default:shared-features/shared-f-042/scope]]](C:/dev/project-library-global/shared-features/shared-f-042/scope.md); [[[default:shared-features/shared-f-037/scope]]](C:/dev/project-library-global/shared-features/shared-f-037/scope.md); [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md); [[[default:shared-features/shared-f-004/scope]]](C:/dev/project-library-global/shared-features/shared-f-004/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-063/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-063/scope.md).
- **Topics:** database; payments.
