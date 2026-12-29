---
title: "mb-4-ecom-f-064-specification"
updated: "2026-12-28"
doc-id: "mb-ef045ccd"
type: feature
tags: ["payments", "business"]
aliases: ["mb-ef045ccd"]
---
# mb-4-ecom-f-064 — Specification

Rule numbers are those of `scope.md`. Transitions follow the rules for every lifecycle in `mb-4-ecom-commerce-lifecycles.md`.

## 1. Behaviour

### 1.1 Discounts (f-064.1)

1. Marketing → Discounts lists discounts with their state: draft, scheduled, live, expired, used up (worked out from `status`, the times and the redemptions), uses and total saved. `save_discount` checks: a code of 4 to 32 letters, digits or hyphens, unique ignoring case; a percentage of 1 to 100; a fixed amount above zero, in the system currency; `buy_quantity` and `get_quantity` at least 1 for `buy_x_get_y`; `ends_at` after `starts_at`.
2. A discount that is automatic, of type `percentage` or `fixed_amount`, `applies_to` products, categories or collections, with no segment, minimum, first-order condition or limits, is marked `public_sale` on save (rule 2).
3. `set_discount_status`: `draft` → `active` → `ended`; `ended` → `active` with a new end or a raised limit. A discount with redemptions is never deleted; a draft without them can be.

### 1.2 Applying discounts (f-064.2)

1. **Public sales.** f-064 registers with f-034 `register_price_rule(fn)`: for a variant in a live `public_sale` discount and `discountable`, `fn` returns the base price less the discount, so the product pages, cards (f-062), cart and checkout show and charge it as the price (lowest rule wins, f-034). When a public sale goes live or ends (on save, and the task `advance_discounts` every 5 minutes), f-064 calls f-038 `record_public_price(variant, price, at)` for each variant it covers.
2. **Other discounts.** `price_discounts(draft, code)` (f-061 calls it at each checkout change and at Pay) takes the priced lines (after f-059 prices and the member discount), the delivery line, the contact and the code, and returns the discount shares per line and on delivery, the total and the names shown, or the code's refusal: `code_unknown`, `not_started`, `ended`, `used_up`, `limit_reached_for_you`, `minimum_not_met` (with the amount still needed), `not_eligible` (segment or first order), `sign_in_needed` (a segment discount for a guest). A newly entered code replaces the one entered before.
3. Eligibility: `active` and within its times; uses held and placed below `usage_limit`, and for the contact (found by email, f-016) below `usage_limit_per_customer`; the contact in the segment (`segment_contact_ids`, signed-in customers only); for `first_order_only`, the contact has no placed order that was not cancelled; the items total, after product discounts, at least `min_order_amount`.
4. Amounts in the checkout currency: a fixed amount and a minimum are converted from the system currency by f-034 at the same rate, margin and rounding as prices.
5. Calculation, in order (rule 4):
   - product discounts on the lines they apply to (`buy_x_get_y`: for every `buy_quantity` units of the eligible items in the order, the next `get_quantity` cheapest eligible units are reduced by `value` per cent);
   - order discounts on the remaining items total of discountable lines;
   - delivery discounts (`free_shipping`) on the delivery line, for the zones and options it names, or all.
   Every combinable discount that applies is applied together; each non-combinable one is tried alone; the set with the largest saving is used.
6. Sharing out (rule 7): an order discount is shared across its eligible lines in proportion to their amounts, rounded to minor units with the remainder on the largest line; each line's share is its `discount_amount` (f-040). The delivery discount reduces the delivery line.

### 1.3 Redemptions (f-064.3)

1. f-064 registers with f-040 `register_order_adjustment("discount", on_drafted, on_placed, on_released)` (f-040 specification 1.2 step 7):
   - `on_drafted(order)`, in the transaction that drafts the order at Pay, re-checks each discount used and adds a `discount_redemptions` row `held`; a limit reached meanwhile refuses, and checkout shows "Prices or availability have changed" (f-061);
   - `on_placed(order)` sets `applied`;
   - `on_released(order)` (the draft discarded or expired, or the order cancelled) sets `released`.
2. Usage counts are the `held` and `applied` rows, worked out when needed; the transactions are serializable (Anvil's default), so two checkouts cannot both take the last use.
3. A refund after a return (f-063) does not give a use back; the refund is of the amounts actually paid (net of discounts).

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `list_discounts`, `get_discount` | Owner, Manager, Admin | Filters | Discounts with uses and savings | — |
| `save_discount`, `set_discount_status`, `delete_discount` | Owner, Manager | Discount | Discount | `invalid`, `code_taken`, `in_use` |
| `check_code` | Public (cart cookie) | Cart, code | Saving or refusal | The refusals of 1.2 step 2, `rate_limited` |

Server-only: `price_discounts`, the price rule, the order adjustment functions, the task `advance_discounts` (every 5 minutes). `check_code`, and every f-061 `checkout_quote` that carries a newly entered code, counts against f-009 `check_rate("code:"+IP hash, 20, 1 hour)`, so codes cannot be guessed.

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `discounts`, `discount_redemptions` | Checkout, Marketing → Discounts | This feature |
| `order_items.discount_amount`, `sales_orders.discount_total` (f-040) | Invoices, refunds, reports | f-040, from `price_discounts` |
| `variant_price_history` (f-038) | f-037 reference prices | f-038 `record_public_price` |

## 4. Integrations

Stripe Checkout receives each line at its amount after its discount share (stripe-reference 3.3), so Stripe Tax works on the discounted amounts.

## 5. Security

- Discounts are worked out on the server; the browser sends only a code. Code checks are rate-limited.
- A segment discount needs a signed-in customer; an email typed at checkout never unlocks one.

## 6. Text and languages

Discount titles as the client writes them; refusals and fixed texts in the business language (f-006).

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles); [[[default:specifications-global/spec-translation]]](C:/dev/project-library-global/specifications-global/spec-translation.md) (texts in five languages).
- **Uses:** [[[default:docs-platform/stripe-reference]]](C:/dev/project-library-global/docs-platform/stripe-reference.md) (line amounts after discount); [[[default:anvil-docs/data-tables/transactions]]](C:/dev/project-library-global/anvil-docs/data-tables/transactions.md) (usage limits); [[[default:shared-features/shared-f-006/specification]]](C:/dev/project-library-global/shared-features/shared-f-006/specification.md) (languages); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-062/specification]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-062/specification.md) (sale labels); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-063/specification]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-063/specification.md) (returned discounted items); [[[default:shared-features/shared-f-034/scope]]](C:/dev/project-library-global/shared-features/shared-f-034/scope.md); [[[default:shared-features/shared-f-038/scope]]](C:/dev/project-library-global/shared-features/shared-f-038/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-061/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-061/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-059/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-059/scope.md); [[[default:shared-features/shared-f-016/scope]]](C:/dev/project-library-global/shared-features/shared-f-016/scope.md); [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md); [[[default:shared-features/shared-f-009/scope]]](C:/dev/project-library-global/shared-features/shared-f-009/scope.md); [[[default:shared-features/shared-f-037/scope]]](C:/dev/project-library-global/shared-features/shared-f-037/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-064/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-064/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-064/mb-4-ecom-f-064-schema]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-064/mb-4-ecom-f-064-schema.md).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-064/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-064/tests.md).
- **Topics:** payments; business.
