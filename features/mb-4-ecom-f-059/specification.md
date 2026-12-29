---
title: "mb-4-ecom-f-059-specification"
updated: "2026-12-28"
doc-id: "mb-567faf0c"
type: feature
tags: ["payments", "business"]
aliases: ["mb-567faf0c"]
---
# mb-4-ecom-f-059 — Specification

Rule numbers are those of `scope.md`. Transitions follow the rules for every lifecycle in `mb-4-ecom-commerce-lifecycles.md`.

## 1. Behaviour

### 1.1 Price lists (f-059.1)

1. Products → Price lists (Owner, Manager) lists price lists by status. `save_price_list(list)` sets title, description, `type` (`sale` / `override`), `segment_id` (empty: every customer), `starts_at` and `ends_at`; `save_list_prices(list, rows)` sets per variant a `price` in minor units of the system currency excluding tax, and an optional `min_quantity` (2 or more). A CSV import takes SKU, price and minimum quantity, and is refused while f-012 `imports_paused()`. A `sale` list has no segment and no minimum quantity (`invalid`).
2. Lifecycle of `price_lists.status`:
   - `draft` → `scheduled` by `activate_price_list` when `starts_at` is in the future, or → `active` when it is empty or past;
   - `scheduled` → `active` when `starts_at` passes;
   - `active` → `ended` by `end_price_list` or when `ends_at` passes; `ended` is terminal.
   The task `advance_price_lists` runs every 5 minutes. Every transition writes `activity_log` (f-001).
3. At most 20 lists `scheduled` or `active` and 10,000 `price_list_prices` rows (`limit_reached`). An `active` list's prices can be changed; each change of a `sale` price is a price change of rule 5.
4. When a `sale` list becomes `active`, and when it ends, f-059 records each of its variants' new public price with f-038 `record_public_price(variant, price, at)`, so `variant_price_history` holds every price the public saw.

### 1.2 Which price applies (f-059.2)

1. f-059 registers `price_for(item, contact, quantity)` with f-034 `register_price_rule(fn)`. For a variant it returns the lowest system price among the base price (f-038) and the `price_list_prices` of `active` lists whose `segment_id` is empty or holds the contact (f-016 `segment_contact_ids`, read once per call), with `min_quantity` empty or at most `quantity`; and whether that price comes from a `sale` list.
2. `contact` is the signed-in customer (f-025), or the order's contact for an order a team member builds; for an anonymous visitor or a checkout matched only by email, `contact` is empty and only lists without a segment apply (rule 4).
3. f-034 `price_in(item, currency, country, contact, quantity)` converts that system price as it converts base prices, so pages, cart, checkout and f-040 `add_line` all show and charge the same amount.
4. A line whose quantity changes is re-priced (f-040 `add_line`); a product page shows each bulk step as "From {n}: {price}".

### 1.3 Showing reductions (f-059.3)

1. The product page, cart and feeds show an earlier price only when f-037 `reference_price(variant)` returns one, struck through beside the current price, with the saving worked from the same figure (f-037 specification 1.2 step 8).
2. An `override` price, and any price that applies only through a segment or minimum quantity, is shown as the normal price, with no earlier price.

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `list_price_lists`, `get_price_list` | Owner, Manager | Filters | Lists with prices | — |
| `save_price_list`, `save_list_prices`, `import_list_prices` | Owner, Manager | List, rows | List | `invalid`, `limit_reached`, `unknown_sku`, `imports_paused` |
| `activate_price_list`, `end_price_list` | Owner, Manager | List | List | `invalid_transition` |

Server-only: `price_for` and its registration; the task `advance_price_lists` (every 5 minutes).

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `price_lists`, `price_list_prices` | `price_for` | Price lists screens |
| `variant_price_history` (f-038) | f-037 reference prices | f-038 `record_public_price` at sale start and end |
| `segments` (f-016) | `price_for` | f-016 |

## 4. Integrations

None of its own.

## 5. Security

- Prices are worked out on the server only; the browser never states a price.
- Segment prices need a signed-in customer (rule 4); price list changes are the Owner's and Managers' and audited.

## 6. Text and languages

List names are internal; the "From {n}" and saving texts are in the business language (f-006).

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles); [[[default:specifications-global/spec-translation]]](C:/dev/project-library-global/specifications-global/spec-translation.md) (texts in five languages).
- **Uses:** [[[default:anvil-docs/data-tables/transactions]]](C:/dev/project-library-global/anvil-docs/data-tables/transactions.md) (price changes); [[[default:shared-features/shared-f-006/specification]]](C:/dev/project-library-global/shared-features/shared-f-006/specification.md) (languages); [[[default:shared-features/shared-f-012/specification]]](C:/dev/project-library-global/shared-features/shared-f-012/specification.md) (usage limits); [[[default:shared-features/shared-f-001/scope]]](C:/dev/project-library-global/shared-features/shared-f-001/scope.md); [[[default:shared-features/shared-f-038/scope]]](C:/dev/project-library-global/shared-features/shared-f-038/scope.md); [[[default:shared-features/shared-f-034/scope]]](C:/dev/project-library-global/shared-features/shared-f-034/scope.md); [[[default:shared-features/shared-f-016/scope]]](C:/dev/project-library-global/shared-features/shared-f-016/scope.md); [[[default:shared-features/shared-f-025/scope]]](C:/dev/project-library-global/shared-features/shared-f-025/scope.md); [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md); [[[default:shared-features/shared-f-037/scope]]](C:/dev/project-library-global/shared-features/shared-f-037/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-059/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-059/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-059/mb-4-ecom-f-059-schema]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-059/mb-4-ecom-f-059-schema.md).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-059/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-059/tests.md).
- **Topics:** payments; business.
