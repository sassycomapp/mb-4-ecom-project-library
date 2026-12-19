---
title: "mb-4-ecom-f-060-specification"
updated: "2026-12-19"
doc-id: "mb-aa2a0fbe"
---
# mb-4-ecom-f-060 — Specification

Rule numbers are those of `scope.md`. Transitions follow the rules for every lifecycle in `mb-4-ecom-commerce-lifecycles.md`.

## 1. Behaviour

### 1.1 The cart (f-060.1)

1. `add_to_cart(cart_token, variant, quantity)` creates the cart on the first add: `cart_token` is 32 random bytes, URL-safe, kept in a first-party cookie (Necessary, f-026) and stored only as `cart_token_hash`. Calls count against `check_rate("cart:"+IP hash, 120, 1 hour)` (f-009).
2. `update_line`, `remove_line` and every read re-price the cart: for each line f-034 `price_in(variant, cart.currency, country, contact, quantity)`, giving `unit_price`; the subtotal is the sum. The currency is f-034 `customer_currency(country)`, the country being the shop's country selector or the visit country (f-033 specification 1.4 step 1). A product that is unpublished or a variant no longer sold shows as "No longer available" and is left out of the subtotal.
3. Quantities are 1 to 999; for a variant with `manage_stock` and no backorder, a quantity above available stock (f-039) is lowered to it with the message "Only {n} left". At most 100 lines (`cart_full`).
4. The cart page and the mini-cart show lines, availability, the subtotal as f-033 displays it (including VAT for UK and EU consumers), and "Delivery and any tax are worked out at checkout".
5. Signing in (f-025) attaches the cart to the contact (`contact_id`). If the contact already has an `active` cart, the guest cart's lines are added to it (quantities summed, then rule 3 applied) and the guest cart becomes `merged`.
6. The task `expire_carts` (hourly) sets `expired` on carts unchanged for 30 days.

### 1.2 Checkout handover (f-060.2)

1. Checkout (f-061) calls `cart_lines_for_order(cart)` for the priced lines, drafts the f-040 order with them, and calls `attach_order(cart, order)`: the cart becomes `checking_out` with `order_id`.
2. A `checking_out` cart's state follows its order, read whenever the cart is read and by the abandonment task: order `placed` or `completed` → cart `completed` (terminal); order `cancelled` while unpaid (expiry or the customer's return) → cart `active`, `order_id` cleared, lines unchanged.
3. While `checking_out`, a change to the cart cancels the unpaid draft through f-040 (releasing its hold) and returns the cart to `active`.

### 1.3 Abandoned carts (f-060.3)

1. f-060 registers `cart_abandoned` with f-021 `register_event` (fields `subtotal`, `currency`, `line_count`).
2. The task `find_abandoned_carts` runs every 15 minutes: an `active` or `checking_out` cart with an email or a contact, whose order (if any) is not placed, unchanged for `selling_settings.abandoned_cart_hours` (when above 0), and not yet `abandoned_fired_at`, gets `abandoned_fired_at`, a contact found or created by email (f-016 `find_or_create_contact`, source `cart`), a restore link, and `fire_event("cart_abandoned", contact, cart_id, fields)`.
3. The restore link `/cart/restore/{token}` carries a random token stored only as `restore_token_hash`, valid while the cart is not `completed` or `expired`; opening it sets the cart cookie and shows the cart. The link is offered to f-019 as the merge field `{cart_link}`.
4. The reminder is the client's f-019 sequence or automation on `cart_abandoned`, sent as `marketing` through f-018, so it goes only to a contact with marketing consent and never after opting out. The status stays `active`; `cart_abandoned` fires once per cart.

### 1.4 Lifecycle

`carts.status`: `active`, `checking_out`, `completed`, `merged`, `expired`; `completed`, `merged` and `expired` are terminal. Each transition is one server function writing `activity_log` (f-001) only for transitions made by a team member; shopper transitions are not audited.

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `get_cart`, `add_to_cart`, `update_line`, `remove_line` | Public (cart cookie) | Token, variant, quantity | Priced cart | `not_for_sale`, `cart_full`, `rate_limited` |
| `restore_cart` | Public | Restore token | Cart | `link_expired` |
| `list_carts` | Owner, Manager | Filters | Carts with values | — |

Server-only: `cart_lines_for_order`, `attach_order`, the tasks `expire_carts` (hourly) and `find_abandoned_carts` (every 15 minutes).

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `carts`, `cart_items` | Cart pages, checkout, reports | This feature only |
| `sales_orders` (f-040) | Cart state | f-040 through checkout |
| Prices (f-034, f-059) | Every cart read | Their features |

## 4. Integrations

None of its own.

## 5. Security

- Cart and restore tokens are random and stored only as hashes; prices are worked out on the server; segment prices need a signed-in customer (f-059 rule 4).

## 6. Text and languages

Cart texts in the visitor's language (f-006).
