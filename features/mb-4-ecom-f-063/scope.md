---
title: "mb-4-ecom-f-063-scope"
updated: "2026-12-28"
doc-id: "mb-6a7b026f"
type: feature
tags: ["payments", "personal data and law"]
aliases: ["mb-6a7b026f"]
---
# mb-4-ecom-f-063 — Scope

## Purpose

Brings shipped goods back and settles them: a customer asks in the customer portal, the team approves, receives and inspects the goods, puts good stock back on the shelf, and closes the return with a refund or a free replacement. A consumer's legal cancellation and a fault claim are handled by the same record, under the law's terms, which the client cannot weaken.

## Parts

- .1 Requesting and approving a return
- .2 Receiving, refunding and replacing

## Rules

1. A return is one of three kinds, decided when it opens:
   - **Cancellation:** a consumer withdrawing within the legal cancellation period (f-037). It needs no reason, cannot be refused, and is opened through f-037's withdrawal (the `/withdraw` page or the portal), never separately.
   - **Fault:** goods faulty, damaged in transit or not as described. The portal accepts it for the claim period of the customer's zone (f-037: `GB` 6 years, `EU` 2 years); where f-037 supplies none (`US`, `CA`, business customers), within `return_window_days`; the team can open one at any time. The return delivery is at the business's cost.
   - **Policy return:** any other reason, within the client's return window (`return_window_days`, f-040; never shorter than the cancellation period). The client approves or refuses it, with a reason.
2. Only delivered or handed-over units can be returned, never more than were sent less those already returned.
3. A cancellation's refund is due within the legal deadline from the goods' arrival or proof of posting, whichever is first (f-037), and includes the least expensive standard delivery when the whole order comes back. A deduction is allowed only for loss of value from handling beyond what was needed to inspect the goods, with its amount and reason recorded and emailed. The Owner and Managers are alerted before the deadline.
4. A fault return's remedies are those f-037 sets for the customer's zone: in `GB` within the short-term period a full refund with no deduction; otherwise repair or replacement first, then a price reduction or a refund. A refund for a fault includes the original delivery charge. Closing a fault return with no remedy needs a recorded reason that the goods are not faulty, emailed to the customer with the customer's rights. A policy return's refund includes delivery when the team chooses.
5. Every refund or price reduction goes back through the payment that took the money, through the order (f-040), with a Credit Note. A replacement is a new order of the same items at no charge, shipped as usual.
6. Good units go back to stock at the return location (f-039); damaged units do not.
7. Who pays for posting back a cancellation or policy return follows `return_shipping_paid_by` (f-040), as stated in the Returns Policy (f-068). With Easyship connected, a return at the business's cost gets a prepaid label (f-042).

## Limits

- One return location per return. Repairs are done outside Mybizz and recorded on the return. No store credit.
- Customers' photos are kept until 90 days after the return ends, then deleted.

## Depends on

- f-005 alerts; f-008 storage; f-009 personal data; f-018 email; f-025 customer portal; f-032 refunds; f-037 consumer rules and withdrawal; f-039 stock; f-040 orders; f-042 return labels; f-068 Returns Policy.

## Links

- **Uses:** [[[default:shared-features/shared-f-005/scope]]](C:/dev/project-library-global/shared-features/shared-f-005/scope.md) (alerts); [[[default:shared-features/shared-f-008/scope]]](C:/dev/project-library-global/shared-features/shared-f-008/scope.md) (storage); [[[default:shared-features/shared-f-009/scope]]](C:/dev/project-library-global/shared-features/shared-f-009/scope.md) (personal data); [[[default:shared-features/shared-f-018/scope]]](C:/dev/project-library-global/shared-features/shared-f-018/scope.md) (email); [[[default:shared-features/shared-f-025/scope]]](C:/dev/project-library-global/shared-features/shared-f-025/scope.md) (customer portal); [[[default:shared-features/shared-f-032/scope]]](C:/dev/project-library-global/shared-features/shared-f-032/scope.md) (refunds); [[[default:shared-features/shared-f-037/scope]]](C:/dev/project-library-global/shared-features/shared-f-037/scope.md) (consumer rules and withdrawal); [[[default:shared-features/shared-f-039/scope]]](C:/dev/project-library-global/shared-features/shared-f-039/scope.md) (stock); [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md) (orders); [[[default:shared-features/shared-f-042/scope]]](C:/dev/project-library-global/shared-features/shared-f-042/scope.md) (return labels); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-068/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-068/scope.md) (Returns Policy).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-063/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-063/tests.md) (acceptance tests).
- **Topics:** payments; personal data and law.
