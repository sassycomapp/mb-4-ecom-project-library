---
title: "mb-4-ecom-f-024-a-tests"
updated: "2026-12-28"
doc-id: "mb-54227c3f"
type: test
tags: ["testing", "website pages"]
aliases: ["mb-54227c3f"]
---
# mb-4-ecom-f-024-a — Acceptance tests

The tests this adaptation adds to those of `shared-f-024`. Rule numbers are those of this folder's `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-024-a-AT-01 | An order completed 3 days ago | The review request task runs | One request email for the order, with the subject "Order {number}" | 1 | IN |
| f-024-a-AT-02 | An order of 12 distinct products | Open the review form | The first 10 products in line order, each with its own rating and optional comment | 2 | LG |
| f-024-a-AT-03 | An order of three products | Rate two and leave one out | The form is accepted; the product left out has no review | 2 | BR |
| f-024-a-AT-04 | The same submission | Read `reviews` and `product_reviews` | Two `reviews` rows, both `awaiting_approval` with the same contact; two `product_reviews` rows, each with its product and order line; `subject` is the product's name | 3 | DM |
| f-024-a-AT-05 | The second review's row fails to save | Submit | Nothing of the submission is saved | 3 | DM |
| f-024-a-AT-06 | One of two reviews approved | Open both product pages | The approved review and its average show on its own product only; the other product shows no review | 4 | BR |

## Links

- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-024-a/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-024-a/scope.md) (the adaptation's rules).
- **Varies:** [[[default:shared-features/shared-f-024/tests]]](C:/dev/project-library-global/shared-features/shared-f-024/tests.md).
- **Topics:** testing; website pages.
