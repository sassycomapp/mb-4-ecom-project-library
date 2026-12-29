---
title: "mb-4-ecom-f-024-a-schema"
updated: "2026-12-28"
doc-id: "mb-9af15143"
type: feature
tags: ["database", "website pages"]
aliases: ["mb-9af15143"]
---
# mb-4-ecom-f-024-a — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `product_reviews`
Attaches a common review to the product the review is about (f-062).

| Column | Type | Notes |
|---|---|---|
| `review_id` | link → reviews | Unique; the review, with the review's rating, text and approval |
| `product_id` | link → products | |
| `order_item_id` | link → order_items | The purchase reviewed; marks the review as a verified purchase; one review per product per order |
| `created_at` | datetime | |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-062/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-062/scope.md) (reviews shown on product pages).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-024-a/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-024-a/scope.md) (the adaptation's rules).
- **Varies:** [[[default:shared-features/shared-f-024/shared-f-024-schema]]](C:/dev/project-library-global/shared-features/shared-f-024/shared-f-024-schema.md).
- **Topics:** database; website pages.
