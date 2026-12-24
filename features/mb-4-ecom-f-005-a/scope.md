---
title: "mb-4-ecom-f-005-a-scope"
updated: "2026-12-24"
doc-id: "mb-a685c495"
---
# mb-4-ecom-f-005-a — Scope

`mb-4-ecom` adds product figures to the dashboard and analytics of [[[default:shared-features/shared-f-005/scope]]](C:/dev/project-library-global/shared-features/shared-f-005/scope.md).

## Rules

1. The adaptation registers a summary function with f-005's summary task; for each day and product it writes one `product_performance` row, keyed by day and product, in one transaction.
2. Revenue and refunds are in cents of the system currency, from the `system_amount` of the orders' payments, net of discounts, excluding tax.
3. Product page views and cart additions are counted on the instance's own pages (views from f-027 `page_views` for the product's route; cart additions by f-060 `add_to_cart`, kept by the summary function); no outside analytics service is used.
4. The card `product_sales` (units sold, top products and returns) and the analytics view `product_performance` are those of f-005 specification 1.2 and 1.4.

## Limits

- Orders and products belong to their own features (f-040 and `mb-4-ecom`'s product features).
