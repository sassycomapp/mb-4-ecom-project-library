---
title: "mb-4-ecom-f-065-schema"
updated: "2026-12-16"
doc-id: "mb-8f253931"
---
# mb-4-ecom-f-065 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `sales_zones`
A group of countries the shop sells to, with the zone's own delivery options (f-041, f-042, f-033, f-065). Every country the shop sells to belongs to exactly one zone.

| Column | Type | Notes |
|---|---|---|
| `name` | string | e.g. `United Kingdom`, `European Union`, `Rest of World` |
| `country_codes` | simpleObject | List of ISO 3166-1 alpha-2 codes |
| `is_home` | bool | True for exactly one zone: the zone of `business_profile.country` |
| `consumer_rule_set_id` | link → consumer_rule_sets | The consumer protection rules applied to private customers in this zone |
| `is_active` | bool | Inactive: checkout is closed to addresses in the zone |
| `created_at` | datetime | |
| `updated_at` | datetime | |
