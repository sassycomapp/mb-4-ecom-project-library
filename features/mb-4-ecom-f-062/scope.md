---
title: "mb-4-ecom-f-062-scope"
updated: "2026-12-20"
doc-id: "mb-9aeb538a"
---
# mb-4-ecom-f-062 — Scope

## Purpose

Makes Mybizz-Ecom's shop easy to browse and trustworthy to buy from: filters on the catalogue, product reviews from verified buyers on each product page, the currency selector in the shop header, and the path from product to cart and checkout. The catalogue, product pages and routes are f-038's; the home page is the shop layout's (f-069); this feature adds what a shop needs on top.

## Parts

- .1 Browsing: filters, sorting and search
- .2 Product reviews

## Rules

1. Catalogue pages (all products, a category, a collection, a tag, search results) offer filters by price, by option value (for example size or colour), by tag and by "in stock", combined freely, and sorting by featured order, newest, price low to high and price high to low.
2. Filters work on the price the visitor sees, in the visitor's currency (f-034), and a filtered page is never indexed by search engines; the unfiltered page is.
3. Every price on a card or product page follows f-038: the earlier price is struck through only when f-037 `reference_price` returns one.
4. The shop header carries search, the mini-cart (f-060) and the country selector that sets the currency and price display (f-033, f-034).
5. After an order is completed, the customer is asked, once, to review each product bought (f-024, its adaptation `mb-4-ecom-f-024-a`); a review shows on the product's page only after the client approves it, marked as a verified purchase.
6. A product page shows its approved reviews and their average, and the same rating in its structured data, only from reviews of that product.

## Limits

- Up to 5,000 published products. No recommendations, recently-viewed lists or wish lists. No reviews from people who did not buy the product. No incentive for a review.

## Depends on

- f-024 reviews; f-027 public pages; f-033 tax display; f-034 currencies; f-037 reference prices; f-038 catalogue; f-039 stock; f-040 orders; f-060 cart; f-061 checkout; f-069 shop layouts.
