---
title: "mb-4-ecom-f-059-schema"
updated: "2026-12-28"
doc-id: "mb-d6c242fb"
type: feature
tags: ["database", "payments"]
aliases: ["mb-d6c242fb"]
---
# mb-4-ecom-f-059 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `price_lists`
A set of prices that replaces variant base prices: a timed sale for everyone, or special prices for one customer segment such as wholesale business customers.

| Column | Type | Notes |
|---|---|---|
| `title` | string | |
| `description` | string | |
| `type` | string | `sale` (every customer; shown as a reduction where f-037 `reference_price` allows) / `override` (shown as the normal price) |
| `status` | string | `draft` / `scheduled` / `active` / `ended` |
| `starts_at` | datetime | Empty: from activation |
| `ends_at` | datetime | Empty: until ended |
| `segment_id` | link → segments | `override` lists only; empty: every customer |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

## `price_list_prices`
One price for one variant in one price list. Unique by list, variant and `min_quantity`.

| Column | Type | Notes |
|---|---|---|
| `price_list_id` | link → price_lists | |
| `variant_id` | link → product_variants | |
| `price` | number | Minor units of the system currency, excluding tax |
| `min_quantity` | number | `override` lists only; empty, or 2 or more: the price applies from this quantity on the line |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code); [[[default:shared-features/shared-f-037/scope]]](C:/dev/project-library-global/shared-features/shared-f-037/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-059/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-059/scope.md).
- **Topics:** database; payments.
