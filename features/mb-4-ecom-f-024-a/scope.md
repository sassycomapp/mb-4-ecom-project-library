---
title: "mb-4-ecom-f-024-a-scope"
updated: "2026-12-28"
doc-id: "mb-95544173"
type: feature
tags: ["messages", "website pages"]
aliases: ["mb-95544173"]
---
# mb-4-ecom-f-024-a — Scope

`mb-4-ecom` asks for a review of each product bought, under [[[default:shared-features/shared-f-024/scope]]](C:/dev/project-library-global/shared-features/shared-f-024/scope.md).

## Rules

1. The trigger is `order_delivered`, 3 days, `order` (fired by f-062 when an order is completed). f-024 makes one request for the order; its subject is "Order {number}".
2. The adaptation registers with f-024 `register_review_form("order", form_fn, submit_fn)`: the form lists each distinct product of the order (up to 10, lines in order), each with its own rating and optional comment; any product may be left out.
3. On submit, the first rated product's review is written on the request row, and each further rated product gets its own `reviews` row (same contact, `related_type` `order`, `trigger_reference` `{request's trigger_reference}:{product_id}`, status `awaiting_approval`); each review gets one `product_reviews` row with its product and order line. `subject` is the product's name.
4. Each review is approved, declined, shown and deleted as any f-024 review. A product's reviews and average come only from its own `product_reviews`.

## Limits

- Only products bought in the order can be reviewed, once each per order.

## Links

- **Uses:** [[[default:shared-features/shared-f-024/specification]]](C:/dev/project-library-global/shared-features/shared-f-024/specification.md) (registering the review form); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-062/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-062/scope.md) (order completion that fires the request).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-024-a/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-024-a/tests.md) (acceptance tests).
- **Varies:** [[[default:shared-features/shared-f-024/scope]]](C:/dev/project-library-global/shared-features/shared-f-024/scope.md).
- **Topics:** messages; website pages.
