---
title: "mb-4-ecom-f-059-tests"
updated: "2026-12-28"
doc-id: "mb-ce1bba41"
type: test
tags: ["payments", "testing"]
aliases: ["mb-ce1bba41"]
---
# mb-4-ecom-f-059 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-059-AT-01 | A variant at £20 for 60 days | Activate a sale list at £15 | Product page £15 with £20 struck through; history row opened | 1, 5 | LG |
| f-059-AT-02 | A variant at £20 for 10 days after £18 | Activate a sale at £15 | Struck-through price £18 (lowest of the 30 days before) | 5 | BR |
| f-059-AT-03 | A sale list with `ends_at` | Time passes `ends_at` | `ended`; price back to £20; history row closed | 1, 2 | LG |
| f-059-AT-04 | A wholesale segment list at £12 | A signed-in segment member views the product | £12 shown as the normal price, no strike-through | 2, 4, 5 | LG |
| f-059-AT-05 | Same list | A visitor types the member's email at checkout | £20 charged | 4 | SC |
| f-059-AT-06 | A team member builds an order for the segment member | Add the variant | £12 | 3, 4 | LG |
| f-059-AT-07 | A list price £16 from quantity 10 | Cart with 9, then 10 | £20 at 9; £16 each at 10 | 2, 3 | BR |
| f-059-AT-08 | A sale £15 and a segment price £17 for a member | Member views | £15 (the lowest) | 3 | BR |
| f-059-AT-09 | A visitor in France; GBP business; sale £15 | View and pay | EUR amount shown equals EUR amount charged | 6 | IN |
| f-059-AT-10 | A `sale` list with a segment set | Save | `invalid` | 1 | BR |
| f-059-AT-11 | 20 active lists | Activate another | `limit_reached` | 1 | BR |
| f-059-AT-12 | A CSV with an unknown SKU | Import | `unknown_sku` naming the row; nothing imported | 1 | DM |
| f-059-AT-13 | A Staff member | Save a price list | Refused | 1 | SC |
| f-059-AT-14 | A scheduled list | `starts_at` passes | `active` within 5 minutes; `activity_log` row | 2 | LG |

## Links

- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-059/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-059/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-059/specification]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-059/specification.md).
- **Topics:** payments; testing.
