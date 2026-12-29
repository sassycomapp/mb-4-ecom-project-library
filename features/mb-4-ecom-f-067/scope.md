---
title: "mb-4-ecom-f-067-scope"
updated: "2026-12-28"
doc-id: "mb-0db71dcf"
type: feature
tags: ["payments", "business"]
aliases: ["mb-0db71dcf"]
---
# mb-4-ecom-f-067 — Scope

## Purpose

Lets a shop sell gift cards in amounts the client sets, emailed to the recipient with a message, and accept them at checkout as part or full payment. Team members can issue gift cards and see every card's balance and history. The money is paid into the client's own Stripe account, like any sale; Mybizz never holds it.

## Parts

- .1 Selling and issuing
- .2 Spending and refunds
- .3 Tax and the accounts

## Rules

1. A gift card is sold as a product of kind `gift_card` (f-038) in the amounts the client sets, or issued by a team member with a reason. It is created when its order is placed and emailed with its code to the recipient, or to the buyer when no recipient is given.
2. A gift card never expires (decision 38). Its balance is in the currency it was bought in and can be spent only in that currency.
3. At checkout a customer may enter one gift card; it pays the lower of its balance and the amount due, and the rest is paid by Stripe. A card that covers the whole order needs no Stripe payment.
4. The amount is held while the customer pays, taken when the order is placed, and given back if the checkout expires or the order is cancelled; a balance never goes below zero.
5. A refund of an order paid partly by gift card returns money to the card last: first to the Stripe payment, then to the gift card.
6. A gift card is a multi-purpose voucher: no tax is charged when it is sold, and tax is charged on the goods it pays for (Stripe tax code `txcd_10502000`). Selling a gift card is not income: the money is held for the customer until the card is spent.
7. A lost or misused card can be blocked and its balance moved to a new code; a balance can be adjusted only with a reason, recorded.

## Limits

- Electronic gift cards only. Gift cards cannot buy gift cards or be bought with a discount. No cash-out in Mybizz. One gift card per order.

## Depends on

- f-009 rate limits; f-018 email; f-032 payments and refunds; f-033 tax; f-035 accounts; f-038 products; f-040 orders; f-061 checkout; f-064 discounts.

## Links

- **Uses:** [[[default:shared-features/shared-f-009/scope]]](C:/dev/project-library-global/shared-features/shared-f-009/scope.md) (rate limits); [[[default:shared-features/shared-f-018/scope]]](C:/dev/project-library-global/shared-features/shared-f-018/scope.md) (email); [[[default:shared-features/shared-f-032/scope]]](C:/dev/project-library-global/shared-features/shared-f-032/scope.md) (payments and refunds); [[[default:shared-features/shared-f-033/scope]]](C:/dev/project-library-global/shared-features/shared-f-033/scope.md) (tax); [[[default:shared-features/shared-f-035/scope]]](C:/dev/project-library-global/shared-features/shared-f-035/scope.md) (accounts); [[[default:shared-features/shared-f-038/scope]]](C:/dev/project-library-global/shared-features/shared-f-038/scope.md) (products); [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md) (orders); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-061/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-061/scope.md) (checkout); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-064/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-064/scope.md) (discounts).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-067/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-067/tests.md) (acceptance tests).
- **Topics:** payments; business.
