---
title: "mb-4-ecom-f-068-scope"
updated: "2026-12-28"
doc-id: "mb-f73f2e44"
type: feature
tags: ["personal data and law", "website pages"]
aliases: ["mb-f73f2e44"]
---
# mb-4-ecom-f-068 — Scope

## Purpose

Gives every Mybizz-Ecom client a Returns Policy and a Delivery Policy to write in the Clause Builder (f-026), from suggested clauses that state the shop's own settings and the customer's legal rights, linked at checkout as information.

## Parts

- .1 The two standard policies and their suggested clauses
- .2 Filled values

## Rules

1. Mybizz-Ecom's standard policies include the Returns Policy (`returns`) and the Delivery Policy (`delivery`). Each is optional; the client writes, publishes and answers for it (f-026 rules 1 and 8).
2. The suggested clauses are those of the specification's appendices, in the five languages, shipped in `clause_library`. The client picks, changes or leaves each one.
3. A suggested clause is filled, when copied, from the shop's own settings: the return window and who pays return postage (f-040), the cancellation and refund periods of the customer's rule set (f-037), and the delivery zones and options (f-065, f-042). The text never states a figure the system does not apply.
4. When a value filled into a published policy changes in the settings, the Owner and Managers are alerted to review and publish the policy again (f-026).
5. Checkout links the published Returns Policy and Delivery Policy as information, never as an acceptance (f-061); the footer of every public page links them while published (f-026).

## Limits

- Mybizz gives no legal advice and never checks a client's policy.
- The Terms and Conditions and the Privacy Policy are f-026's common policies; f-068 adds only returns and delivery.

## Depends on

- f-005 alerts; f-026 Clause Builder; f-037 consumer rules; f-040 selling settings; f-042 delivery options and lost parcels; f-061 checkout; f-063 returns; f-065 delivery zones; f-067 gift cards.

## Links

- **Uses:** [[[default:shared-features/shared-f-005/scope]]](C:/dev/project-library-global/shared-features/shared-f-005/scope.md) (alerts); [[[default:shared-features/shared-f-026/scope]]](C:/dev/project-library-global/shared-features/shared-f-026/scope.md) (Clause Builder); [[[default:shared-features/shared-f-037/scope]]](C:/dev/project-library-global/shared-features/shared-f-037/scope.md) (consumer rules); [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md) (selling settings); [[[default:shared-features/shared-f-042/scope]]](C:/dev/project-library-global/shared-features/shared-f-042/scope.md) (delivery options and lost parcels); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-061/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-061/scope.md) (checkout); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-063/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-063/scope.md) (returns); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-065/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-065/scope.md) (delivery zones); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-067/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-067/scope.md) (gift cards).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-068/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-068/tests.md) (acceptance tests).
- **Topics:** personal data and law; website pages.
