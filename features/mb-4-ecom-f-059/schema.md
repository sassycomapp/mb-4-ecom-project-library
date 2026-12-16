---
title: "mb-4-ecom-f-059-schema"
updated: "2026-12-16"
doc-id: "mb-d6c242fb"
---
# mb-4-ecom-f-059 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `price_lists`
A set of prices that replaces variant base prices: a timed sale, or prices for one customer segment such as wholesale business customers (f-059).

| Column | Type | Notes |
|---|---|---|
| `title` | string | |
| `description` | string | |
| `type` | string | `sale` (prices shown as reductions, with the base price struck through) / `override` (prices shown as the normal price) |
| `status` | string | `draft` / `active` / `ended` |
| `starts_at` | datetime | Empty: from activation |
| `ends_at` | datetime | Empty: until ended |
| `segment_id` | link → segments | Optional; empty: every customer |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

## `price_list_prices`
One price for one variant in one price list (f-059).

| Column | Type | Notes |
|---|---|---|
| `price_list_id` | link → price_lists | |
| `variant_id` | link → product_variants | |
| `price` | number | In cents of the system currency |
| `min_quantity` | number | Optional; the price applies from this quantity in the cart (bulk pricing) |
| `created_at` | datetime | |
| `updated_at` | datetime | |
