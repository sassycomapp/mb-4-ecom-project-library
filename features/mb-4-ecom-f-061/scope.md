---
title: "mb-4-ecom-f-061-scope"
updated: "2026-12-28"
doc-id: "mb-a65a691c"
type: feature
tags: ["payments", "website pages"]
aliases: ["mb-a65a691c"]
---
# mb-4-ecom-f-061 — Scope

## Purpose

Turns a cart into a paid order on one page: who is buying, where it goes, how it gets there, any discount or gift card, the order summary, the agreements, and payment on the client's own Stripe account, or Pay on invoice for a business the client allows. The order, stock hold, payment and invoice are f-040's and f-032's; this feature is the page and its order of steps.

## Parts

- .1 The checkout page
- .2 Payment and the return

## Rules

1. One page, in this order: email (or the signed-in customer), private or business buyer where the shop sells to both, delivery method and address, the country confirmed for tax, delivery option with its price, discount code and gift card, the order summary, the agreements, then Pay.
2. Guest checkout follows the client's setting (f-040); with it off, the shopper signs in or creates an account first (f-025). Every buyer becomes or is matched to a contact (f-016).
3. Beside the email field, an unticked box asks for marketing email; a tick records consent as pending, confirmed only from the confirmation email (f-016). Nothing else gives marketing consent.
4. An address outside every active delivery zone cannot check out (f-065). Delivery options and their prices, live courier rates included, come from f-042; collection is offered where the shop has a pickup point (f-041).
5. A business buyer gives a company name. A tax number is never typed at checkout: it is held and verified on the customer's company (f-033), so reverse charge applies only to a signed-in business customer with a verified number.
6. The agreements are the Terms and Privacy Policy box (f-026) and, for a consumer buying a digital item, the early-access acceptance (f-037); the published Returns Policy and Delivery Policy (f-068) are linked beside them as information.
7. The final button states the obligation to pay, in f-037's wording. Pay re-checks everything on the server and drafts the order from the cart; card and bank details are entered only in Stripe's embedded payment form. The amount charged equals the amount shown (f-034).

## Limits

- One currency per checkout, the cart's. No express wallets beyond those Stripe Checkout itself offers. No order notes longer than 500 characters.

## Depends on

- f-009 rate limits; f-016 contacts and consent; f-025 accounts; f-026 agreements; f-032 Checkout; f-033 tax; f-034 currencies; f-037 consumer rules; f-040 orders; f-041 collection; f-042 delivery; f-060 cart; f-064 discounts; f-065 delivery zones; f-067 gift cards; f-068 policies.

## Links

- **Uses:** [[[default:shared-features/shared-f-009/scope]]](C:/dev/project-library-global/shared-features/shared-f-009/scope.md) (rate limits); [[[default:shared-features/shared-f-016/scope]]](C:/dev/project-library-global/shared-features/shared-f-016/scope.md) (contacts and consent); [[[default:shared-features/shared-f-025/scope]]](C:/dev/project-library-global/shared-features/shared-f-025/scope.md) (accounts); [[[default:shared-features/shared-f-026/scope]]](C:/dev/project-library-global/shared-features/shared-f-026/scope.md) (agreements); [[[default:shared-features/shared-f-032/scope]]](C:/dev/project-library-global/shared-features/shared-f-032/scope.md) (Stripe Checkout); [[[default:shared-features/shared-f-033/scope]]](C:/dev/project-library-global/shared-features/shared-f-033/scope.md) (tax); [[[default:shared-features/shared-f-034/scope]]](C:/dev/project-library-global/shared-features/shared-f-034/scope.md) (currencies); [[[default:shared-features/shared-f-037/scope]]](C:/dev/project-library-global/shared-features/shared-f-037/scope.md) (consumer rules); [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md) (orders); [[[default:shared-features/shared-f-041/scope]]](C:/dev/project-library-global/shared-features/shared-f-041/scope.md) (collection); [[[default:shared-features/shared-f-042/scope]]](C:/dev/project-library-global/shared-features/shared-f-042/scope.md) (delivery); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-060/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-060/scope.md) (cart); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-064/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-064/scope.md) (discounts); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-065/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-065/scope.md) (delivery zones); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-067/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-067/scope.md) (gift cards); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-068/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-068/scope.md) (policies).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-061/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-061/tests.md) (acceptance tests).
- **Topics:** payments; website pages.
