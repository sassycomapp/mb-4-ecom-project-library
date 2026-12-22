---
title: "mb-4-ecom-f-024-a-tests"
updated: "2026-12-22"
doc-id: "mb-1ee5bb9a"
---
# mb-4-ecom-f-024-a — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md). The shared tests of f-024 apply as well, except those of rules this adaptation sets aside.

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-024-a-AT-01 | An order of three products | Complete it and advance 3 days | One review request for the order, subject "Order {number}" | 1 | IN |
| f-024-a-AT-02 | The review form of an order of twelve products | Open it | The first 10 distinct products, each with its own rating and comment | 2 | LG |
| f-024-a-AT-03 | Two products rated, one left out | Submit | Two reviews, each with one `product_reviews` row | 3 | BR |
| f-024-a-AT-04 | A review awaiting approval | Approve it, then open each product | It shows on its own product only and counts in that average | 4 | BR |
