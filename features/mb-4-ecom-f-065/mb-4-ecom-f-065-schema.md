---
title: "mb-4-ecom-f-065-schema"
updated: "2026-12-28"
doc-id: "mb-8f253931"
type: feature
tags: ["database", "outside services"]
aliases: ["mb-8f253931"]
---
# mb-4-ecom-f-065 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `sales_zones`
A group of countries the shop posts to, with the zone's own delivery options (f-065). A country belongs to at most one zone.

| Column | Type | Notes |
|---|---|---|
| `name` | string | e.g. `United Kingdom`, `European Union`, `Rest of World` |
| `country_codes` | simpleObject | List of ISO 3166-1 alpha-2 codes; empty for "Rest of world" |
| `rest_of_world` | bool | True: covers every country in no other zone; at most one zone |
| `is_home` | bool | True for exactly one zone: the zone of `business_profile.country` |
| `shipping_option_ids` | links → shipping_options | The delivery options offered in the zone (f-042) |
| `is_active` | bool | Inactive: posting to the zone's countries is not offered |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code); [[[default:shared-features/shared-f-042/scope]]](C:/dev/project-library-global/shared-features/shared-f-042/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-065/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-065/scope.md).
- **Topics:** database; outside services.
