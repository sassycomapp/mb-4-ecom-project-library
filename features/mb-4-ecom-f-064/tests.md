---
title: "mb-4-ecom-f-064-tests"
updated: "2026-12-28"
doc-id: "mb-4e020a30"
type: test
tags: ["payments", "testing"]
aliases: ["mb-4e020a30"]
---
# mb-4-ecom-f-064 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-064-AT-01 | Code SAVE10, 10% off the order | Enter "save10" | 10% off shown and charged; Stripe amount equals checkout total | 1, 7 | LG |
| f-064-AT-02 | A code already entered | Enter a second code | The second replaces the first | 1 | BR |
| f-064-AT-03 | Automatic 20% off a category, no conditions | View a product page | Shown as the price; struck price only as `reference_price` returns; price history has start and end rows | 2 | LG |
| f-064-AT-04 | Automatic £5 off orders over £50 | View a product page | Product price unchanged; discount shows in the cart once over £50 | 2 | BR |
| f-064-AT-05 | Minimum £50, cart £42 | Enter the code | `minimum_not_met` with £8 still needed | 3 | BR |
| f-064-AT-06 | A segment code; guest typing a member's email | Enter the code | `sign_in_needed` | 3 | SC |
| f-064-AT-07 | First-order code; contact with a placed order | Enter the code | `not_eligible` | 3 | BR |
| f-064-AT-08 | A not-discountable product and a 10% order code | Apply | Only the other lines discounted | 3 | BR |
| f-064-AT-09 | Combinable 10% order and combinable free delivery; non-combinable 25% | Apply | The set saving more is used | 4 | BR |
| f-064-AT-10 | £10 off a £6 line | Apply | Line at zero, not below | 4 | BR |
| f-064-AT-11 | Price list price £8 (f-059); 10% code | Apply | £7.20 | 5 | BR |
| f-064-AT-12 | Buy 2 get 1 free; 3 eligible units at £10, £8, £6 | Apply | £6 unit free | 1 | BR |
| f-064-AT-13 | Usage limit 1; two checkouts press Pay together | Both | One holds the use; the other sees "changed" | 6 | DM |
| f-064-AT-14 | A held use | The checkout expires | Use released and available again | 6 | DM |
| f-064-AT-15 | £10 order discount over lines £30 and £20 | Apply | Shares £6 and £4; invoice and tax on net amounts | 7 | DM |
| f-064-AT-16 | 3 units, line total after discount £10.00 | Open Stripe Checkout | One item "Name × 3" at £10.00 | 7 | IN |
| f-064-AT-17 | EUR visitor, £5 fixed code | Apply | Converted at the price rate and rounding | 3 | IN |
| f-064-AT-18 | 21 wrong codes from one address in an hour | Enter another | `rate_limited` | — | SC |
| f-064-AT-19 | A £100 product, £80 on a signed-in customer's price list; a live 25% public sale | View the product; set the list price to £70 and view again | £75, then £70; never £60 | 5 | BR |

## Links

- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-064/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-064/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-064/specification]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-064/specification.md).
- **Topics:** payments; testing.
