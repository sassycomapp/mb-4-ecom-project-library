---
title: "mb-4-ecom-f-005-a-schema"
updated: "2026-12-24"
doc-id: "mb-fdc5f2f8"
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
