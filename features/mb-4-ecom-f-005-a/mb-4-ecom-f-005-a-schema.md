---
title: "mb-4-ecom-f-005-a-schema"
updated: "2026-12-28"
doc-id: "mb-fdc5f2f8"
type: feature
tags: ["database", "reports"]
aliases: ["mb-fdc5f2f8"]
---
# mb-4-ecom-f-005-a — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `product_performance`
Daily sales figures per product, written by f-005's hourly summary task for the dashboard and reports (f-040).

| Column | Type | Notes |
|---|---|---|
| `date` | date | |
| `product_id` | link → products | |
| `units_sold` | number | |
| `revenue` | number | In cents of the system currency, from the `system_amount` of the orders' payments, net of discounts, excluding tax |
| `units_returned` | number | |
| `refunded` | number | In cents of the system currency |
| `views` | number | Product page views |
| `add_to_cart_count` | number | |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code); [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-005-a/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-005-a/scope.md) (the adaptation's rules).
- **Varies:** [[[default:shared-features/shared-f-005/shared-f-005-schema]]](C:/dev/project-library-global/shared-features/shared-f-005/shared-f-005-schema.md).
- **Topics:** database; reports.
