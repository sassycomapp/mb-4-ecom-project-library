---
title: "mb-4-ecom-f-061-specification"
updated: "2026-12-28"
doc-id: "mb-65cd91cc"
type: feature
tags: ["payments", "website pages"]
aliases: ["mb-65cd91cc"]
---
# mb-4-ecom-f-061 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 The checkout page (f-061.1)

1. `/checkout` opens from a cart with at least one available line (f-060); `get_checkout(cart_token)` returns the cart's priced lines and the steps below. With `selling_settings.selling_open` false it shows the shop's closed message; with `guest_checkout` off and no signed-in customer it shows Sign in or Create account (f-025) first.
2. **Email.** For a guest, the email is stored on the cart (f-060); beside it an unticked box "Send me news and offers by email". A tick, at Pay, passes `consent` `pending` to f-016 `find_or_create_contact`, which sends the confirmation email (f-016 specification 1.1 step 4).
3. **Buyer.** With `sells_to` `both`, the shopper chooses private person or business; a business gives the company name (`buyer_type`, f-040). With `consumers` or `businesses` the question is not asked. A signed-in business customer's company and its tax number status (f-033 specification 1.3) are shown read-only, with a link to the portal to change them.
4. **Delivery method.** Posting (when any line needs it), collection at a pickup point (f-041) when one exists, or none for digital-only carts. For posting: the address, checked against the active zones (f-065); outside every zone the page says "We do not deliver to {country}" and Pay is disabled.
5. **Country.** The shipping country, or for collection and digital the billing country, is the confirmed country for tax (f-033 specification 1.4 step 4). Changing it re-prices the cart (f-060) and the display (f-033).
6. **Delivery option.** `delivery_choices(draft, address)` (f-042) lists the options for the zone and weight with their prices; the chosen one is a `shipping` line.
7. **Discount and gift card.** One discount code field and one gift card field; each entry is priced by its feature (f-064, f-067) on the server and shown as a line of the summary; a refused code shows the feature's reason.
8. **Summary.** Lines, delivery, discounts, gift card, and the total: for a UK or EU consumer with VAT included; otherwise "plus any tax, shown on the payment page".
9. **Agreements.** f-026 `acceptance_box()`; for a consumer with a digital line, the f-037 early-access box; the links "Returns Policy" and "Delivery Policy" to the published f-068 policies.
10. An optional order note, up to 500 characters.
11. The final button reads f-037's `order_and_pay` in the language of the page (f-037 specification 1.2 step 9); with Pay on invoice it reads the same, since the order is still an obligation to pay.

### 1.2 Payment and the return (f-061.2)

1. Pay calls `place_checkout(cart_token, choices)`, counted against `check_rate("place_checkout:"+IP hash, 20, 1 hour)` (f-009). On the server it:
   - re-reads the cart and re-prices every line (f-060), the delivery option (f-042), the discount (f-064) and the gift card (f-067); a change is shown to the shopper with "Prices or availability have changed" and Pay must be pressed again;
   - checks the zone, the acceptances (`acceptance_needed`) and the f-037 box where needed;
   - calls f-040 `start_order_checkout` with the cart's lines (f-060 `cart_lines_for_order`), the buyer, delivery method, address, delivery line, the discount shares (f-064 `price_discounts`), the gift-card amount (f-067) and the note; f-040 drafts the order, holds stock, records the acceptances and opens Stripe Checkout (f-032) with `expires_at`;
   - calls f-060 `attach_order(cart, order)` and returns the embedded Checkout Session, which the page mounts (f-032 specification 1.3 step 1).
2. A gift card covering the whole total, or Pay on invoice for a signed-in contact with `pay_on_invoice_allowed`, places the order without Checkout (f-040 specification 1.2 step 5; f-067).
3. Stripe returns the shopper to `/checkout/done/{order_token}` (the order's id signed by the server, so no column stores it), which shows "Payment received, confirming your order" until f-040 places the order on the signed webhook, then the order number and summary; the page polls every 3 seconds for up to 2 minutes, then says the confirmation email will follow. Going back from the payment form returns to `/checkout` with the cart.
4. The browser never decides that payment succeeded (f-032 webhook). Stock out at placing is handled by f-040 (full refund and email).

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `get_checkout` | Public (cart cookie) | Cart token | Checkout data | `cart_empty`, `shop_closed`, `sign_in_required` |
| `checkout_quote` | Public | Cart token, choices so far | Priced summary | `no_zone`, `rate_limited`, `code_refused` |
| `place_checkout` | Public | Cart token, choices, acceptances | Checkout Session to mount, or placed order | `acceptance_needed`, `changed`, `no_zone`, `out_of_stock`, `rate_limited` |
| `get_checkout_result` | Public | Order token | Order status and summary | `not_found` |

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `carts` (f-060) | The page | Email, through f-060 |
| `sales_orders`, `order_items` (f-040) | Result page | f-040 `start_order_checkout` |
| Delivery choices (f-042), zones (f-065), discounts (f-064), gift cards (f-067) | The page | Their features |

## 4. Integrations

| Service | Use | When it fails |
|---|---|---|
| Stripe Checkout (client's account, through f-032) | Payment | The page says "Payment could not be started, please try again"; the draft and hold are released (f-040) |
| Easyship rates (through f-042) | Live delivery prices | Other options remain; with none, `no_options` |

## 5. Security

- Every amount is worked out again on the server at Pay; the browser never sends a price or a payment result.
- Card and bank details only in Stripe's embedded form; the tax number only on the company (f-033); segment prices only for a signed-in customer (f-059).

## 6. Text and languages

The page in the business language (f-006); Stripe Checkout in the language of the screen that opens it (f-006).

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles); [[[default:specifications-global/spec-translation]]](C:/dev/project-library-global/specifications-global/spec-translation.md) (texts in five languages).
- **Uses:** [[[default:anvil-docs/data-tables/transactions]]](C:/dev/project-library-global/anvil-docs/data-tables/transactions.md) (order and stock hold); [[[default:docs-platform/stripe-reference]]](C:/dev/project-library-global/docs-platform/stripe-reference.md) (Checkout calls); [[[default:shared-features/shared-f-006/specification]]](C:/dev/project-library-global/shared-features/shared-f-006/specification.md) (languages); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-059/specification]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-059/specification.md) (price lists); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-060/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-060/scope.md); [[[default:shared-features/shared-f-025/scope]]](C:/dev/project-library-global/shared-features/shared-f-025/scope.md); [[[default:shared-features/shared-f-016/scope]]](C:/dev/project-library-global/shared-features/shared-f-016/scope.md); [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md); [[[default:shared-features/shared-f-033/scope]]](C:/dev/project-library-global/shared-features/shared-f-033/scope.md); [[[default:shared-features/shared-f-041/scope]]](C:/dev/project-library-global/shared-features/shared-f-041/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-065/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-065/scope.md); [[[default:shared-features/shared-f-042/scope]]](C:/dev/project-library-global/shared-features/shared-f-042/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-064/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-064/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-067/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-067/scope.md); [[[default:shared-features/shared-f-026/scope]]](C:/dev/project-library-global/shared-features/shared-f-026/scope.md); [[[default:shared-features/shared-f-037/scope]]](C:/dev/project-library-global/shared-features/shared-f-037/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-068/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-068/scope.md); [[[default:shared-features/shared-f-009/scope]]](C:/dev/project-library-global/shared-features/shared-f-009/scope.md); [[[default:shared-features/shared-f-032/scope]]](C:/dev/project-library-global/shared-features/shared-f-032/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-061/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-061/scope.md).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-061/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-061/tests.md).
- **Topics:** payments; website pages.
