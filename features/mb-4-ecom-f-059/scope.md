---
title: "mb-4-ecom-f-059-scope"
updated: "2026-12-28"
doc-id: "mb-0de5ca62"
type: feature
tags: ["payments", "business"]
aliases: ["mb-0de5ca62"]
---
# mb-4-ecom-f-059 — Scope

## Purpose

Lets a shop run timed sales and give special prices to chosen customers, such as wholesale business customers, with optional bulk prices from a minimum quantity, on top of each variant's base price (f-038). The customer always pays the lowest price that applies, and every reduction shown is honest under consumer law (f-037).

## Parts

- .1 Price lists
- .2 Which price applies
- .3 Showing reductions

## Rules

1. A variant's base price and its optional compare-at price are f-038's. A price list holds replacement prices for chosen variants, of one of two kinds: a sale (shown as a reduction) or a special price (shown as the normal price).
2. A price list applies to every customer or to the members of one CRM segment (f-016); it may start and end at set times, and may set a price that applies only from a minimum quantity on the order line.
3. The price of a line is the lowest of the variant's base price and the price of every active price list that applies to the customer and whose minimum quantity the line meets. One rule, everywhere a price is shown or charged: product pages, the cart, checkout, counter sales and orders added by a team member.
4. A segment's prices apply only to a customer who is signed in (f-025), or to an order a team member builds for that contact; an email typed at checkout never unlocks them.
5. A reduction is shown with an earlier price only as f-037's reference price allows (the lowest price of the 30 days before the sale began); otherwise the sale price is shown alone. A special price is never shown as a reduction.
6. Prices in other currencies follow f-034 from the system price that applies, so the amount charged equals the amount shown.

## Limits

- At most 20 active price lists and 10,000 prices across them. No price lists by country or channel; no percentage-off lists (discount codes are f-064). Prices are entered in the system currency.

## Depends on

- f-001 audit; f-016 segments; f-025 customer accounts; f-034 currencies; f-037 reference prices; f-038 products and price history; f-040 orders; f-060 cart; f-061 checkout; f-062 storefront.

## Links

- **Uses:** [[[default:shared-features/shared-f-001/scope]]](C:/dev/project-library-global/shared-features/shared-f-001/scope.md) (audit); [[[default:shared-features/shared-f-016/scope]]](C:/dev/project-library-global/shared-features/shared-f-016/scope.md) (customer segments); [[[default:shared-features/shared-f-025/scope]]](C:/dev/project-library-global/shared-features/shared-f-025/scope.md) (customer accounts); [[[default:shared-features/shared-f-034/scope]]](C:/dev/project-library-global/shared-features/shared-f-034/scope.md) (currencies); [[[default:shared-features/shared-f-037/scope]]](C:/dev/project-library-global/shared-features/shared-f-037/scope.md) (reference prices); [[[default:shared-features/shared-f-038/scope]]](C:/dev/project-library-global/shared-features/shared-f-038/scope.md) (products and price history); [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md) (orders); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-060/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-060/scope.md) (cart); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-061/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-061/scope.md) (checkout); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-062/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-062/scope.md) (storefront); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-064/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-064/scope.md).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-059/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-059/tests.md) (acceptance tests).
- **Topics:** payments; business.
