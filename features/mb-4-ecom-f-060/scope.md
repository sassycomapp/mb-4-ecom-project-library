---
title: "mb-4-ecom-f-060-scope"
updated: "2026-12-19"
doc-id: "mb-5ff416df"
---
# mb-4-ecom-f-060 — Scope

## Purpose

Holds what a shopper means to buy, from the first item added until checkout turns it into an order: lines priced on the server at every change, kept between visits and across devices for a signed-in customer, and recovered by one reminder when a cart with an email is left behind. Address, delivery, discounts, gift cards, tax and payment are checkout's (f-061).

## Parts

- .1 The cart
- .2 Checkout handover
- .3 Abandoned carts

## Rules

1. A cart holds variant lines with quantities. Every change re-prices every line on the server through f-034 `price_in` with the customer and quantity, so price lists (f-059) and the visitor's currency apply; the browser never sends a price.
2. A cart is kept for 30 days after its last change. A signed-in customer's cart follows the customer to every device; a guest cart signed in to is merged into the customer's cart.
3. The cart shows each line's availability (f-039) but reserves nothing; stock is reserved at payment (f-040).
4. Checkout drafts the f-040 order from the cart; the cart then shows that order's outcome: completed when it is placed, back to the cart when it expires or is cancelled unpaid.
5. A cart with an email whose owner has left it for the shop's chosen hours (`abandoned_cart_hours`, f-040; default 4; 0 turns it off) fires one `cart_abandoned` event; the reminder is a marketing email through the client's sequences (f-019), sent only with marketing consent (f-018), with a link that restores the cart. It is never sent once the cart's order is placed.

## Limits

- 100 lines per cart; quantity 1 to 999 per line, and never above the available stock of a variant without backorder. No saved-for-later lists or wish lists. One cart per browser and per signed-in customer.

## Depends on

- f-009 rate limits; f-016 contacts; f-018 email consent; f-019 sequences; f-021 events; f-025 customer accounts; f-026 cookies; f-034 currencies; f-038 products; f-039 stock; f-040 orders; f-059 price lists; f-061 checkout.
