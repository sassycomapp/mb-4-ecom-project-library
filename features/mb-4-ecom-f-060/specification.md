---
title: "mb-4-ecom-f-060-specification"
updated: "2026-12-16"
doc-id: "mb-aa2a0fbe"
---
# mb-4-ecom-f-060 — Specification

The record's lifecycle, under the rules for every lifecycle in `mb-4-ecom-commerce-lifecycles.md`.

`carts.status`: `active`, `at_payment`, `completed`, `abandoned`, `expired`.

- **Created `active`** when a customer first adds an item. The browser keeps `cart_token`. A signed-in customer's cart also carries `contact_id`, so the cart follows the customer to another device.
- **Currency.** The cart's currency is the storefront display currency: the system currency, one nominated currency, or the currency of the customer's region. In customer-region mode the country comes from the delivery address, or before an address is given, from the shop's country selector. Prices are the system prices, converted at the official rate with the client's rounding and margin. The customer sees, pays, is invoiced and is refunded in the cart's currency, at exactly the price shown.
- **Every change** (item added, quantity changed, address, delivery option or discount code changed) recomputes the line prices, discounts, delivery charge, tax and totals on the server, in that order. The browser never sends a price.
- **Tax.** Stripe Tax works out all tax: the server sends the lines, tax codes, delivery charge and address to the Stripe Tax calculation service once the address is complete. A business customer who gives a valid VAT number is charged tax as Stripe Tax returns it (reverse charge where reverse charge applies). UK and EU private customers see prices including VAT; every other customer sees prices excluding tax, with tax added at checkout. The customer's country is confirmed before payment.
- **Who is buying.** When `selling_settings.sells_to` is `both`, checkout asks whether the customer is buying as a private person or for a business. A business customer gives a company name and may give a VAT number. When `sells_to` is `consumers` or `businesses`, the question is not asked.
- `active` → `at_payment`: the customer presses Pay, having accepted the Terms, the Privacy Policy, the Returns Policy and the Delivery Policy, and, for a consumer buying digital items in a zone whose rule set requires the waiver, having ticked the waiver that releases the items before the cancellation period ends. The server checks that the shop is open, that every line is still for sale, that the delivery option applies to the address, and that every discount is still valid; the server then reserves stock (section 2) and opens a payment with the payment provider (section 5). If any check fails, the cart stays `active` and the customer sees what changed.
- `at_payment` → `active`: the customer returns to the cart, or the payment fails. Reservations are released.
- `at_payment` → `completed`: the payment succeeds. The order is placed (section 4) and `order_id` is set.
- `at_payment` → `active` on hold expiry: when `expires_at` passes without a succeeded payment, reservations are released. A payment that succeeds after this runs the late-payment path in section 5.
- `active` → `abandoned`: the cart holds an email and no change for `selling_settings.abandoned_cart_hours`. The abandoned-cart email is sent once, through the common email sequences, with a link that restores the cart. `abandoned` → `active` when the customer returns through that link or changes the cart.
- `active` / `abandoned` → `expired`: no change for 30 days. Terminal.
- `completed` and `expired` are terminal.
