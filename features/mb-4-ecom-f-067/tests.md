---
title: "mb-4-ecom-f-067-tests"
updated: "2026-12-28"
doc-id: "mb-80fa2345"
type: test
tags: ["payments", "testing"]
aliases: ["mb-80fa2345"]
---
# mb-4-ecom-f-067 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-067-AT-01 | A £50 gift card product | Buy it for a recipient | Order placed; card created in GBP; recipient emailed the code; buyer's copy has no code; only hash and last 4 stored | 1 | LG |
| f-067-AT-02 | Sending date 10 days ahead | Run `send_gift_cards` daily | Sent on the day | 1 | BR |
| f-067-AT-03 | A card bought 6 years ago | Use it | Accepted (no expiry) | 2 | BR |
| f-067-AT-04 | A GBP card, EUR checkout | Enter the code | `wrong_currency` | 2 | BR |
| f-067-AT-05 | £30 card, £80 order (£66.67 + £13.33 VAT) | Pay | Stripe charges £50 as one line, tax off; invoice shows £13.33 VAT on the full goods; payments £50 Stripe + £30 voucher | 3, 6 | IN |
| f-067-AT-06 | £100 card, £80 order | Pay | Placed without Stripe; invoice issued with tax; balance £20 | 3 | LG |
| f-067-AT-07 | £30 balance; two checkouts use it together | Both press Pay | One holds; the other sees "changed" | 4 | DM |
| f-067-AT-08 | A held amount | Checkout expires | Released; balance restored | 4 | DM |
| f-067-AT-09 | Order paid £50 Stripe + £30 card | Refund £60 | £50 to Stripe, £10 to the card | 5 | BR |
| f-067-AT-10 | Gift card sale £50 | Run the profit and loss | No income from the sale; £50 income when spent | 6 | DM |
| f-067-AT-11 | A redemption | Export for Xero | No bank line for the voucher; a negative "Gift card ····1234" line on the invoice coded to the gift-card account | 6 | DM |
| f-067-AT-12 | A blocked card | Reissue | New code with the balance; old code `blocked` | 7 | SC |
| f-067-AT-13 | 21 code checks from one address in an hour | Check again | `rate_limited` | — | SC |
| f-067-AT-14 | A gift card and a discount code in one order | Apply the code | Gift-card line not discounted | — | BR |

## Links

- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-067/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-067/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-067/specification]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-067/specification.md).
- **Topics:** payments; testing.
