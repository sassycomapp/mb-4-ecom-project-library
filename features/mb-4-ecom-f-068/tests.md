---
title: "mb-4-ecom-f-068-tests"
updated: "2026-12-28"
doc-id: "mb-77f98377"
type: test
tags: ["personal data and law", "testing"]
aliases: ["mb-77f98377"]
---
# mb-4-ecom-f-068 — Tests

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-068-AT-01 | A new Mybizz-Ecom instance | Open Settings → Legal pages | Returns Policy and Delivery Policy listed as not made, beside the common policies | 1 | LG |
| f-068-AT-02 | No Returns Policy | Create it and open the editor | The 15 suggested clauses show in the business language | 2 | LG |
| f-068-AT-03 | `return_window_days` 45 | Add clause 1 | The clause reads "within 45 days of delivery" | 3 | LG |
| f-068-AT-04 | `return_shipping_paid_by` `business` | Add clause 6 | The clause states the business pays return postage | 3 | LG |
| f-068-AT-05 | Two active zones and one inactive; one inactive option | Add Delivery clause 1 | The table lists the home zone first, only active zones and options, with prices, "Free" and "free on orders over" as set | 3 | LG |
| f-068-AT-06 | A published Returns Policy | Change `return_window_days` from 30 to 45 | The next alert run raises one review alert for the Returns Policy; publishing it again clears the alert | 4 | DM |
| f-068-AT-07 | A published Delivery Policy | Deactivate a delivery option | One review alert for the Delivery Policy | 4 | DM |
| f-068-AT-08 | Returns Policy published, Delivery Policy draft | Open checkout | Only the Returns Policy link shows, beside the acceptance box, with no box of its own | 5 | IN |
| f-068-AT-09 | Business language German | Add Returns clause 2 | The German suggestion is copied | 2 | LG |
| f-068-AT-10 | A clause copied before a release that changes its suggestion | Install the release | The client's clause is unchanged | 2 | DM |
| f-068-AT-11 | A Staff member | Open the Returns Policy editor | Refused | 1 | SC |

## Links

- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-068/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-068/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-068/specification]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-068/specification.md).
- **Topics:** personal data and law; testing.
