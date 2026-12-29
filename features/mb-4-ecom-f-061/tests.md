---
title: "mb-4-ecom-f-061-tests"
updated: "2026-12-28"
doc-id: "mb-be4627c6"
type: test
tags: ["payments", "testing"]
aliases: ["mb-be4627c6"]
---
# mb-4-ecom-f-061 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-061-AT-01 | A cart with two physical lines; guest checkout on | Complete checkout and pay by test card | One f-040 order placed on the webhook; cart `completed`; result page shows the order number | 1, 7 | LG |
| f-061-AT-02 | Guest checkout off | Open checkout as a guest | Sign in or create account first | 2 | BR |
| f-061-AT-03 | Marketing box ticked | Pay | Contact consent `pending`; confirmation email sent; no marketing until confirmed | 3 | SC |
| f-061-AT-04 | Marketing box not ticked | Pay | No marketing consent recorded | 3 | SC |
| f-061-AT-05 | An address in a country outside every zone | Enter it | "We do not deliver to {country}"; Pay disabled | 4 | BR |
| f-061-AT-06 | A pickup point exists | Choose collection | No address asked; billing country confirmed for tax | 4 | LG |
| f-061-AT-07 | A business guest | Look for a tax number field | None; company name only | 5 | SC |
| f-061-AT-08 | A signed-in business customer with a verified EU number | Pay | Reverse charge on Stripe's tax result | 5 | IN |
| f-061-AT-09 | A digital line, GB consumer | Pay without the early-access box | Order placed; download released only after the cancellation period | 6 | BR |
| f-061-AT-10 | The agreements | Pay without the Terms box | `acceptance_needed` | 6 | SC |
| f-061-AT-11 | A price list ends between page load and Pay | Pay | "Prices or availability have changed"; new total shown | 7 | DM |
| f-061-AT-12 | A visitor in France | Pay | EUR amount in Stripe's payment form equals the summary | 7 | IN |
| f-061-AT-13 | A gift card covering the total | Pay | Order placed without Stripe Checkout | 7 | LG |
| f-061-AT-14 | A contact allowed to pay on invoice, signed in | Choose Pay on invoice | Order placed unpaid; invoice issued with the contact's terms | 1 | LG |
| f-061-AT-15 | Payment form shown on `/checkout` | Press back | Checkout with the cart; draft released on expiry | 7 | BR |
| f-061-AT-16 | 21 Pay attempts from one address in an hour | Pay again | `rate_limited` | 7 | SC |
| f-061-AT-17 | The result page | Webhook delayed 10 seconds | "Confirming your order", then the order number | 7 | IN |
| f-061-AT-18 | Business language German | View the final button | Reads "Zahlungspflichtig bestellen" (f-037 `order_and_pay`) | 7 | SC |

## Links

- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-061/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-061/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-061/specification]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-061/specification.md).
- **Topics:** payments; testing.
