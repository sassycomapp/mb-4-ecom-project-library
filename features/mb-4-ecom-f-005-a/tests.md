---
title: "mb-4-ecom-f-005-a-tests"
updated: "2026-12-28"
doc-id: "mb-18bef9b5"
type: test
tags: ["reports", "testing"]
aliases: ["mb-18bef9b5"]
---
# mb-4-ecom-f-005-a — Acceptance tests

The tests this adaptation adds to those of `shared-f-005`. Rule numbers are those of this folder's `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-005-a-AT-01 | Paid orders for two products yesterday | The summary task runs, then runs again for the same day | One `product_performance` row per product for the day; the second run changes no figure | 1 | DM |
| f-005-a-AT-02 | The adaptation's function fails for one product | The summary task runs | No `product_performance` row of that day is half written; the earlier rows are unchanged | 1 | DM |
| f-005-a-AT-03 | An order in a second currency with a discount, and a refund | Read the day's row | `revenue` and `refunded` are in cents of the system currency, from `system_amount`, net of the discount and without tax | 2 | BR |
| f-005-a-AT-04 | A product page viewed three times and added to the cart once | Read the day's row | `views` 3 and `add_to_cart_count` 1 | 3 | BR |
| f-005-a-AT-05 | A product page open in the browser | Watch the network requests | No request to an outside analytics service | 3 | SC |
| f-005-a-AT-06 | An Owner; then a Staff member | Open the dashboard | The Owner sees the `product_sales` card with units sold, top products and returns; the Staff member does not | 4 | SC |
| f-005-a-AT-07 | `product_performance` rows for 30 days | Open the analytics view `product_performance` | Sales, returns, views and cart additions per product, equal to the rows | 4 | LG |

## Links

- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-005-a/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-005-a/scope.md) (the adaptation's rules).
- **Varies:** [[[default:shared-features/shared-f-005/tests]]](C:/dev/project-library-global/shared-features/shared-f-005/tests.md).
- **Topics:** reports; testing.
