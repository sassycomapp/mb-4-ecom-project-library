---
title: "mb-4-ecom-f-062-tests"
updated: "2026-12-28"
doc-id: "mb-8afeb752"
type: test
tags: ["website pages", "testing"]
aliases: ["mb-8afeb752"]
---
# mb-4-ecom-f-062 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-062-AT-01 | 40 products, some in "Red" and size "M" | Filter Colour Red and Size M | Only products with a Red and an M variant; counts updated | 1 | LG |
| f-062-AT-02 | Colour Red and Blue chosen | View results | Products in either colour | 1 | BR |
| f-062-AT-03 | A visitor in France; GBP business | Filter price €20–€40 | Matches the shown EUR prices including VAT | 2 | IN |
| f-062-AT-04 | Any filter applied | Read the page head | `noindex` and canonical to the unfiltered page | 2 | SC |
| f-062-AT-05 | Sort price high to low | View page 2 | Order continues correctly across pages | 1 | BR |
| f-062-AT-06 | A variant in a 2-week sale with a lower 30-day price | View the card | Earlier price shown only as f-037 `reference_price` returns | 3 | BR |
| f-062-AT-07 | Customer-region mode | Change the country selector to Spain | Page re-priced in EUR | 4 | IN |
| f-062-AT-08 | Filter value not an existing option value | Request it | Ignored | — | SC |
| f-062-AT-09 | An online order completed | Wait 3 days | One review request for the order, listing each product | 5 | LG |
| f-062-AT-10 | A counter sale to "Counter customer" | Complete it | No `order_delivered` event | 5 | BR |
| f-062-AT-11 | A product review awaiting approval | View the product page | Not shown | 5 | BR |
| f-062-AT-12 | Two approved reviews of the product, one of another | View the product page | Two reviews, "Verified purchase", average of the two; structured data matches | 6 | LG |
| f-062-AT-13 | No approved reviews | View the structured data | No `aggregateRating` | 6 | SC |
| f-062-AT-14 | 700 listing calls from one address in an hour | Call again | `rate_limited` | — | SC |

## Links

- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-062/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-062/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-062/specification]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-062/specification.md).
- **Topics:** website pages; testing.
