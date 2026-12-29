---
title: "mb-4-ecom-f-060-specification"
updated: "2026-12-28"
doc-id: "mb-aa2a0fbe"
type: feature
tags: ["payments", "website pages"]
aliases: ["mb-aa2a0fbe"]
---
# mb-4-ecom-f-060 — Specification

Rule numbers are those of `scope.md`. Transitions follow the rules for every lifecycle in `mb-4-ecom-commerce-lifecycles.md`.

## 1. Behaviour

### 1.1 The cart (f-060.1)

1. `add_to_cart(cart_token, variant, quantity, gift_details)` (`gift_details` for a gift card only; each gift card makes its own line) creates the cart on the first add: `cart_token` is 32 random bytes, URL-safe, kept in a first-party cookie (Necessary, f-026) and stored only as `cart_token_hash`. Calls count against `check_rate("cart:"+IP hash, 120, 1 hour)` (f-009). Each add also adds one to the product's `product_performance.add_to_cart_count` for the day (`mb-4-ecom-f-005-a` rule 3).
2. `update_line`, `remove_line` and every read re-price the cart: for each line f-034 `price_in(variant, cart.currency, country, contact, quantity)` (`contact`: the signed-in customer only, never a contact found by email), giving `unit_price`; the subtotal is the sum. The currency is f-034 `customer_currency(country)`, the country being the shop's country selector or the visit country (f-033 specification 1.4 step 1). A product that is unpublished or a variant no longer sold shows as "No longer available" and is left out of the subtotal.
3. Quantities are 1 to 999; for a variant with `manage_stock` and no backorder, a quantity above available stock (f-039) is lowered to it with the message "Only {n} left". At most 100 lines (`cart_full`).
4. The cart page and the mini-cart show lines, availability, the subtotal as f-033 displays it (including VAT for UK and EU consumers), and "Delivery and any tax are worked out at checkout".
5. Signing in (f-025) attaches the cart to the contact (`contact_id`). If the contact already has an `active` cart, the guest cart's lines are added to it (quantities summed, then rule 3 applied) and the guest cart becomes `merged`.
6. The task `expire_carts` (hourly) sets `expired` on carts unchanged for 30 days.

### 1.2 Checkout handover (f-060.2)

1. Checkout (f-061) calls `cart_lines_for_order(cart)` for the priced lines, drafts the f-040 order with them, and calls `attach_order(cart, order)`: the cart becomes `checking_out` with `order_id`.
2. A `checking_out` cart's state follows its order, read whenever the cart is read and by the abandonment task: order `placed` or `completed` → cart `completed` (terminal); order `cancelled` while unpaid (expiry or the customer's return) → cart `active`, `order_id` cleared, lines unchanged.
3. While `checking_out`, a change to the cart cancels the unpaid draft through f-040 (releasing its hold) and returns the cart to `active`.

### 1.3 Abandoned carts (f-060.3)

1. f-060 registers `cart_abandoned` with f-021 `register_event` (fields `subtotal`, `currency`, `line_count`), and `cart_recovered`.
2. The task `find_abandoned_carts` runs every 15 minutes: an `active` or `checking_out` cart with an email or a contact, whose order (if any) is not placed, unchanged for `selling_settings.abandoned_cart_hours` (when above 0), and not yet `abandoned_fired_at`, gets `abandoned_fired_at`, a contact found or created by email (f-016 `find_or_create_contact`, source `cart`), a restore link, and `fire_event("cart_abandoned", contact, cart_id, fields)`.
3. The restore link `/cart/restore/{token}` carries a random token kept in `carts.restore_token`, so that every reminder carries the same link, and looked up by `restore_token_hash`; it is valid while the cart is not `completed` or `expired`; opening it sets the cart cookie and shows the cart. f-060 registers it with f-019 `register_merge_field("cart_link", "cart_abandoned", fn)`; `fn(contact_id, cart_id)` returns the link.
4. The reminder is the client's f-019 sequence or automation on `cart_abandoned`, sent as `marketing` through f-018, so it goes only to a contact with marketing consent and never after opting out. The status stays `active`; `cart_abandoned` fires once per cart. `cart_recovered` is the reminder sequence's exit event: f-060 registers with f-040 `register_order_adjustment("cart_recovery", …)`, whose `on_placed(order)` fires it for the contact of every `online` order placed, so no reminder follows a purchase.

### 1.4 Lifecycle

`carts.status`: `active`, `checking_out`, `completed`, `merged`, `expired`; `completed`, `merged` and `expired` are terminal. Each transition is one server function writing `activity_log` (f-001) only for transitions made by a team member; shopper transitions are not audited.

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `get_cart`, `add_to_cart`, `update_line`, `remove_line` | Public (cart cookie) | Token, variant, quantity, gift details | Priced cart | `not_for_sale`, `cart_full`, `rate_limited` |
| `restore_cart` | Public | Restore token | Cart | `link_expired` |
| `list_carts` | Owner, Manager | Filters | Carts with values | — |

Server-only: `set_cart_email(cart, email)` (called by f-061 `checkout_quote`), `cart_lines_for_order`, `attach_order`, the tasks `expire_carts` (hourly) and `find_abandoned_carts` (every 15 minutes).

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

Cart texts in the business language (f-006).

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles); [[[default:specifications-global/spec-translation]]](C:/dev/project-library-global/specifications-global/spec-translation.md) (texts in five languages).
- **Uses:** [[[default:anvil-docs/data-tables/transactions]]](C:/dev/project-library-global/anvil-docs/data-tables/transactions.md) (cart changes and order creation); [[[default:anvil-docs/server/scheduled-tasks]]](C:/dev/project-library-global/anvil-docs/server/scheduled-tasks.md) (abandoned cart reminder); [[[default:shared-features/shared-f-001/specification]]](C:/dev/project-library-global/shared-features/shared-f-001/specification.md) (audit); [[[default:shared-features/shared-f-005/specification]]](C:/dev/project-library-global/shared-features/shared-f-005/specification.md) (dashboard figures); [[[default:shared-features/shared-f-006/specification]]](C:/dev/project-library-global/shared-features/shared-f-006/specification.md) (languages); [[[default:shared-features/shared-f-033/specification]]](C:/dev/project-library-global/shared-features/shared-f-033/specification.md) (tax codes); [[[default:shared-features/shared-f-026/scope]]](C:/dev/project-library-global/shared-features/shared-f-026/scope.md); [[[default:shared-features/shared-f-009/scope]]](C:/dev/project-library-global/shared-features/shared-f-009/scope.md); [[[default:shared-features/shared-f-034/scope]]](C:/dev/project-library-global/shared-features/shared-f-034/scope.md); [[[default:shared-features/shared-f-039/scope]]](C:/dev/project-library-global/shared-features/shared-f-039/scope.md); [[[default:shared-features/shared-f-025/scope]]](C:/dev/project-library-global/shared-features/shared-f-025/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-061/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-061/scope.md); [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md); [[[default:shared-features/shared-f-021/scope]]](C:/dev/project-library-global/shared-features/shared-f-021/scope.md); [[[default:shared-features/shared-f-016/scope]]](C:/dev/project-library-global/shared-features/shared-f-016/scope.md); [[[default:shared-features/shared-f-019/scope]]](C:/dev/project-library-global/shared-features/shared-f-019/scope.md); [[[default:shared-features/shared-f-018/scope]]](C:/dev/project-library-global/shared-features/shared-f-018/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-059/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-059/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-060/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-060/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-060/mb-4-ecom-f-060-schema]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-060/mb-4-ecom-f-060-schema.md).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-060/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-060/tests.md).
- **Topics:** payments; website pages.
