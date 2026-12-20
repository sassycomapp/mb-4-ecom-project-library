---
title: "mb-4-ecom-f-024-a-schema"
updated: "2026-12-20"
doc-id: "mb-9af15143"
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
