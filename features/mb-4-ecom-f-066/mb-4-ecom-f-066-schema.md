---
title: "mb-4-ecom-f-066-schema"
updated: "2026-12-28"
doc-id: "mb-85bc07fa"
type: feature
tags: ["database", "marketing"]
aliases: ["mb-85bc07fa"]
---
# mb-4-ecom-f-066 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `product_feeds`
A product feed: the list of the shop's products that a sales channel reads on a schedule (f-066). One row per channel and target country.

| Column | Type | Notes |
|---|---|---|
| `channel` | string | `google` (Google Merchant Center: Google Shopping and free listings) / `meta` (Facebook and Instagram shops) / `tiktok` (TikTok catalogue) |
| `country_code` | string | ISO 3166-1 alpha-2; the target country, whose currency, prices, tax display and delivery the feed shows |
| `feed_token` | string | 32 random bytes, URL-safe; the feed's address part; replaceable |
| `enabled` | bool | |
| `built_at` | datetime | |
| `last_read_at` | datetime | When the channel last fetched the feed |
| `item_count` | number | Lines in the latest feed (f-008 `feeds/{feed_id}`) |
| `warnings` | simpleObject | Lines left out and their reasons; delivery and language warnings |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code); [[[default:shared-features/shared-f-008/scope]]](C:/dev/project-library-global/shared-features/shared-f-008/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-066/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-066/scope.md).
- **Topics:** database; marketing.
