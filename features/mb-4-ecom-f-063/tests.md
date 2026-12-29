---
title: "mb-4-ecom-f-063-tests"
updated: "2026-12-28"
doc-id: "mb-f15638cf"
type: test
tags: ["payments", "testing"]
aliases: ["mb-f15638cf"]
---
# mb-4-ecom-f-063 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-063-AT-01 | A UK consumer, goods delivered 5 days ago | Choose "Cancel these items" in the portal | f-037 withdrawal recorded; return `cancellation` `approved`; no reason asked | 1 | LG |
| f-063-AT-02 | A cancellation | Press Reject | `cannot_reject` | 1 | BR |
| f-063-AT-03 | Delivered 40 days ago, window 30 | Request with reason `changed_mind` | `window_ended` | 1 | BR |
| f-063-AT-04 | Delivered 8 months ago | Request with reason `faulty` | Return `fault` opened | 1 | BR |
| f-063-AT-05 | Faulty and changed-mind lines in one request | Submit | Two returns, one of each kind | 1 | DM |
| f-063-AT-06 | 2 of 3 units shipped, 1 returned before | Request 2 | `not_returnable` (only 1 left) | 2 | BR |
| f-063-AT-07 | A cancellation of the whole order, proof of posting on day 3 | Run alerts on day 13 | `refund_due` alert; `refund_due_by` = day 17 | 3 | LG |
| f-063-AT-08 | A cancellation received | Close with a deduction and reason | Refund less deduction; reason emailed | 3 | BR |
| f-063-AT-09 | A policy return | Close with a deduction | `deduction_not_allowed` | 3 | BR |
| f-063-AT-10 | A whole-order cancellation, express delivery paid | Close | Refund includes the standard delivery price, not express | 3 | BR |
| f-063-AT-11 | A fault return | Close as refund | Refund includes the delivery charged; Credit Note linked | 4, 5 | LG |
| f-063-AT-12 | A refund closing | Check payments | Refund on the original Stripe payment, through f-040 `refund_order` | 5 | IN |
| f-063-AT-13 | A received fault return | Close as replacement | New order channel `replacement`, zero amount, no invoice, shipped | 5 | LG |
| f-063-AT-14 | 2 units received: 1 restock, 1 damaged | Receive | `on_hand` +1 at the return location; damaged unit no change | 6 | DM |
| f-063-AT-15 | Fault return, Easyship connected | Approve | Prepaid label bought, stored, emailed | 7 | IN |
| f-063-AT-16 | Another customer's order | Request a return | Refused `not_found` | — | SC |
| f-063-AT-17 | A return photo | Open its link after 6 minutes | Refused | — | SC |
| f-063-AT-18 | A UK consumer, fault found on day 20 after delivery | Request, receive, close | Only a full refund offered; no deduction; delivery refunded | 4 | BR |
| f-063-AT-19 | An EU consumer, fault at month 18 | Request in the portal | Accepted as `fault` | 1 | BR |
| f-063-AT-20 | A fault return | Close with no remedy and no reason | Refused; with a reason, the customer is emailed the reason and the customer's rights | 4 | SC |
| f-063-AT-21 | A return closed 91 days ago with photos | Run `remove_return_photos` | Photos deleted; `files` rows marked removed | — | DM |

## Links

- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-063/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-063/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-063/specification]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-063/specification.md).
- **Topics:** payments; testing.
