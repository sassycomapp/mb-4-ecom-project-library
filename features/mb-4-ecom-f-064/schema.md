---
title: "mb-4-ecom-f-064-schema"
updated: "2026-12-16"
doc-id: "mb-dc8f6570"
---
# mb-4-ecom-f-064 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `discounts`
A discount code or an automatic discount (f-064).

| Column | Type | Notes |
|---|---|---|
| `code` | string | Unique, upper case; empty for an automatic discount |
| `title` | string | Shown to the customer |
| `is_automatic` | bool | True: applied without a code when the discount's conditions are met |
| `type` | string | `percentage` / `fixed_amount` / `free_shipping` / `buy_x_get_y` |
| `value` | number | Percentage, or amount in cents of the system currency, converted for display |
| `applies_to` | string | `order` / `products` / `categories` / `collections` |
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
| `used_count` | number | |
| `combinable` | bool | True: may be used with other discounts |
| `status` | string | `draft` / `active` / `ended` |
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
| `amount` | number | In cents of the order's currency |
| `status` | string | `applied` / `reversed` (the order was cancelled) |
| `created_at` | datetime | |
| `updated_at` | datetime | |
