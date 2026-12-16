---
title: "mb-4-ecom-f-067-specification"
updated: "2026-12-16"
doc-id: "mb-62b76943"
---
# mb-4-ecom-f-067 — Specification

The record's lifecycle, under the rules for every lifecycle in `mb-4-ecom-commerce-lifecycles.md`.

`gift_cards.status`: `active`, `used`, `expired`, `disabled`.

- **Sold** as a product of kind `gift_card`, in amounts the client sets. When the order is placed, the gift card is created `active` in the order's currency, and the code is emailed to the recipient, or to the purchaser when no recipient is given. A team member can also issue a gift card, for example as a goodwill gesture; that issue is recorded with the team member.
- **Spent at checkout.** The customer enters the code; the server checks that the gift card is `active`, in the cart's currency and not expired, and applies the lower of the balance and the amount due. The rest is paid through a payment provider, or nothing is due when the gift card covers the whole order. The amount is taken from the balance, with a `spent` transaction, inside the transaction that places the order.
- **Refunds.** A refund of an order paid partly by gift card returns the gift card part to the gift card first, with a `refunded` transaction, and the rest through the payment provider.
- `active` → `used`: the balance reaches zero. `used` → `active` when a refund raises the balance.
- `active` → `expired`: `expires_at` passes; the remaining balance is recorded with an `expired` transaction.
- `active` → `disabled`: a team member stops a lost or misused code. `disabled` → `active`: a team member restores the gift card.
- **Tax.** The sale of a gift card carries no tax: tax is charged on the goods the gift card later pays for. The gift card product carries Stripe's non-taxable tax code.
- **The money.** A gift card is paid for through the client's own payment provider account, like any order. Mybizz never holds gift card money.
