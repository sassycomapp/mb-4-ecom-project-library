---
title: "mb-4-ecom-f-064-scope"
updated: "2026-12-28"
doc-id: "mb-9948f615"
type: feature
tags: ["payments", "business"]
aliases: ["mb-9948f615"]
---
# mb-4-ecom-f-064 — Scope

## Purpose

Lets a shop give money off: discount codes and automatic discounts of a percentage, a fixed amount, free delivery, or buy X get Y, on the whole order or on chosen products, categories or collections, with the conditions shops use (minimum order, customer segment, first order, dates, usage limits). The customer always sees what is taken off, and the amount charged equals the amount shown.

## Parts

- .1 Discounts
- .2 Applying discounts
- .3 Redemptions

## Rules

1. A discount is a code the customer enters, or automatic. One code per order; automatic discounts apply without one.
2. An automatic percentage or fixed-amount discount on chosen products, categories or collections, open to everyone with no other condition, is a public sale: it is shown as the product's price on every page and charged through the price (f-034), its start and end are recorded in the price history (f-038), and an earlier price is shown only as f-037's reference price allows. Every other discount shows in the cart and at checkout as money taken off, never as a reduced product price.
3. Conditions: a minimum order value, a CRM segment (only for a signed-in customer, as f-059), first order only, start and end times, a total usage limit, a per-customer limit. Products marked not discountable (f-038) are never discounted.
4. When discounts compete, the customer gets the largest saving: discounts marked combinable apply together, and a non-combinable discount applies alone when it saves more. Product discounts apply first, then order discounts on what remains, then delivery discounts. No line and no delivery charge goes below zero.
5. Prices from price lists (f-059) and a member's plan discount come first; discounts apply to the price that results. A public sale is not taken off a price-list price: it is worked from the base price, and the customer pays the lower of the two.
6. A use is held when checkout starts, counted once the order is placed, and given back if the checkout expires or the order is cancelled; a usage limit is never exceeded.
7. A discount is shared out across the lines it applies to, so tax, the invoice, refunds and Stripe's page all use the same amounts.

## Limits

- 200 active discounts. One code per order. No stacking of codes, no discounts on gift cards (f-067), no tiered "spend more, save more" ladders.

## Depends on

- f-009 rate limits; f-016 contacts and segments; f-025 customer accounts; f-032 Checkout; f-033 tax; f-034 currencies and price rules; f-037 reference prices; f-038 products and price history; f-040 orders; f-059 price lists; f-060 cart; f-061 checkout.

## Links

- **Uses:** [[[default:shared-features/shared-f-009/scope]]](C:/dev/project-library-global/shared-features/shared-f-009/scope.md) (rate limits); [[[default:shared-features/shared-f-016/scope]]](C:/dev/project-library-global/shared-features/shared-f-016/scope.md) (contacts and segments); [[[default:shared-features/shared-f-025/scope]]](C:/dev/project-library-global/shared-features/shared-f-025/scope.md) (customer accounts); [[[default:shared-features/shared-f-032/scope]]](C:/dev/project-library-global/shared-features/shared-f-032/scope.md) (Stripe Checkout); [[[default:shared-features/shared-f-033/scope]]](C:/dev/project-library-global/shared-features/shared-f-033/scope.md) (tax); [[[default:shared-features/shared-f-034/scope]]](C:/dev/project-library-global/shared-features/shared-f-034/scope.md) (currencies and price rules); [[[default:shared-features/shared-f-037/scope]]](C:/dev/project-library-global/shared-features/shared-f-037/scope.md) (reference prices); [[[default:shared-features/shared-f-038/scope]]](C:/dev/project-library-global/shared-features/shared-f-038/scope.md) (products and price history); [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md) (orders); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-059/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-059/scope.md) (price lists); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-060/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-060/scope.md) (cart); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-061/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-061/scope.md) (checkout); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-067/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-067/scope.md).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-064/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-064/tests.md) (acceptance tests).
- **Topics:** payments; business.
