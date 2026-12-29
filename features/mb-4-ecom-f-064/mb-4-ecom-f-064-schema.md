---
title: "mb-4-ecom-f-064-schema"
updated: "2026-12-28"
doc-id: "mb-dc8f6570"
type: feature
tags: ["database", "payments"]
aliases: ["mb-dc8f6570"]
---
# mb-4-ecom-f-064 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `discounts`
A discount code or an automatic discount (f-064).

| Column | Type | Notes |
|---|---|---|
| `code` | string | Unique ignoring case, stored upper case; empty for an automatic discount |
| `title` | string | Shown to the customer |
| `is_automatic` | bool | True: applied without a code when the discount's conditions are met |
| `public_sale` | bool | Set on save (specification 1.1 step 2): applied through the price |
| `type` | string | `percentage` / `fixed_amount` / `free_shipping` / `buy_x_get_y` |
| `value` | number | Percentage, or amount in minor units of the system currency (per unit for product discounts), converted by f-034 |
| `applies_to` | string | `order` / `products` / `categories` / `collections` / `delivery` (for `free_shipping`) |
| `zone_ids` | links → sales_zones | For `free_shipping`: the zones it applies to; empty: all |
| `shipping_option_ids` | links → shipping_options | For `free_shipping`: the delivery options it applies to; empty: all |
| `product_ids` | links → products | For `products` |
| `category_ids` | links → product_categories | For `categories` |
| `collection_ids` | links → product_collections | For `collections` |
| `buy_quantity` | number | For `buy_x_get_y`: units to buy |
| `get_quantity` | number | For `buy_x_get_y`: units given at the `value` percentage off (100 = free) |
| `min_order_amount` | number | Optional, in the system currency; the items total needed, converted for display |
| `segment_id` | link → segments | Optional; only customers in this CRM segment |
| `first_order_only` | bool | Only a customer's first order |
| `usage_limit` | number | Optional; total uses allowed |
| `usage_limit_per_customer` | number | Optional |
| `combinable` | bool | True: may be used with other discounts |
| `status` | string | `draft` / `active` / `ended`; scheduled, expired and used up are worked out (specification 1.1 step 1) |
| `starts_at` | datetime | |
| `ends_at` | datetime | |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

## `discount_redemptions`
Each use of a discount by an order (f-064).

| Column | Type | Notes |
|---|---|---|
| `discount_id` | link → discounts | |
| `order_id` | link → sales_orders | |
| `contact_id` | link → contacts | |
| `amount` | number | Saving, in minor units of the order's currency |
| `status` | string | `held` (checkout open) / `applied` (order placed) / `released` |
| `code` | string | The code entered, as typed |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code); [[[default:shared-features/shared-f-034/scope]]](C:/dev/project-library-global/shared-features/shared-f-034/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-064/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-064/scope.md).
- **Topics:** database; payments.
