---
title: "mb-4-ecom-f-005-a-tests"
updated: "2026-12-22"
doc-id: "mb-300e86fa"
---
# mb-4-ecom-f-005-a — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md). The shared tests of f-005 apply as well, except those of rules this adaptation sets aside.

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-005-a-AT-01 | Orders for two products yesterday | Run the summary task twice | One row per day and product | 1 | IN |
| f-005-a-AT-02 | A discounted, taxed order with a part refund | Run the task | Revenue and refunds are in system-currency cents, net of discounts and without tax | 2 | BR |
| f-005-a-AT-03 | A product page | View it and add to the cart | Both are counted on the instance; no outside analytics call is made | 3 | SC |
| f-005-a-AT-04 | Sales data | Open the dashboard and analytics | The `product_sales` card and the `product_performance` view show it | 4 | LG |
