---
title: "mb-4-ecom-f-060-tests"
updated: "2026-12-28"
doc-id: "mb-bdf63ab6"
type: test
tags: ["payments", "testing"]
aliases: ["mb-bdf63ab6"]
---
# mb-4-ecom-f-060 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-060-AT-01 | An empty browser | Add a variant | Cart created; cookie set; only the token's hash stored | 1 | SC |
| f-060-AT-02 | A cart line | Send a price from the browser | Ignored; the server price shown | 1 | SC |
| f-060-AT-03 | A bulk price from 10 (f-059) | Change quantity 9 → 10 | Line re-priced | 1 | BR |
| f-060-AT-04 | A visitor in Spain; GBP business | View the cart | Prices in EUR including VAT; "Delivery and any tax at checkout" | 1 | IN |
| f-060-AT-05 | 3 in stock, no backorder | Set quantity 5 | Lowered to 3 with "Only 3 left" | 3 | BR |
| f-060-AT-06 | 100 lines | Add another | `cart_full` | 3 | BR |
| f-060-AT-07 | A product unpublished after adding | View the cart | "No longer available"; left out of the subtotal | 1 | BR |
| f-060-AT-08 | A signed-in customer's cart on a laptop | Open the shop on a phone and sign in | Same cart | 2 | LG |
| f-060-AT-09 | A guest cart and an existing customer cart | Sign in | Lines merged, quantities summed; guest cart `merged` | 2 | LG |
| f-060-AT-10 | A cart at checkout | The draft order expires unpaid | Cart `active` again with its lines | 4 | BR |
| f-060-AT-11 | A cart at checkout | Payment succeeds | Cart `completed` | 4 | LG |
| f-060-AT-12 | A cart at checkout | Change a quantity | Draft cancelled, hold released, cart `active` | 4 | DM |
| f-060-AT-13 | A cart with an email, 4 hours idle, contact with marketing consent | Run `find_abandoned_carts` | `cart_abandoned` fired once; the sequence email has a working restore link | 5 | LG |
| f-060-AT-14 | Same, contact without marketing consent | Run the task | Event fired; email stopped `no_consent` | 5 | SC |
| f-060-AT-15 | A cart whose order was placed | Run the task | No event | 5 | BR |
| f-060-AT-16 | `abandoned_cart_hours` 0 | Run the task | No event | 5 | BR |
| f-060-AT-17 | A cart unchanged 31 days | Run `expire_carts` | `expired`; restore link refused | 2 | LG |

## Links

- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-060/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-060/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-060/specification]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-060/specification.md).
- **Topics:** payments; testing.
