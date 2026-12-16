---
title: "mb-4-ecom-f-066-schema"
updated: "2026-12-16"
doc-id: "mb-85bc07fa"
---
# mb-4-ecom-f-066 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `product_feeds`
A product feed: the list of the shop's products that a sales channel reads on a schedule (f-066). One row per channel and target country.

| Column | Type | Notes |
|---|---|---|
| `channel` | string | `google` (Google Merchant Center: Google Shopping and free listings) / `meta` (Facebook and Instagram shops) / `tiktok` (TikTok catalogue) |
| `country_code` | string | ISO 3166-1 alpha-2; the target country, whose currency, prices, tax and delivery the feed shows |
| `feed_token` | string | Random, unguessable part of the feed's web address |
| `enabled` | bool | |
| `file_id` | link → files | The latest feed file, rebuilt every hour |
| `built_at` | datetime | |
| `last_read_at` | datetime | When the channel last fetched the feed |
| `item_count` | number | Products in the latest feed |
| `created_at` | datetime | |
| `updated_at` | datetime | |
