---
title: "mb-4-ecom-f-067-specification"
updated: "2026-12-28"
doc-id: "mb-62b76943"
type: feature
tags: ["payments", "business"]
aliases: ["mb-62b76943"]
---
# mb-4-ecom-f-067 — Specification

Rule numbers are those of `scope.md`. Transitions follow the rules for every lifecycle in `mb-4-ecom-commerce-lifecycles.md`.

## 1. Behaviour

### 1.1 Selling and issuing (f-067.1)

1. A gift card product is an f-038 product of kind `gift_card` whose variants are the amounts, in the system currency, with tax code `txcd_10502000`, no shipping, not discountable; its product page adds the recipient's name, email and a message of up to 300 characters, and the sending date (today or up to 90 days ahead).
2. f-067 registers with f-040 `register_order_item("gift_card", find_fn, on_placed, on_cancelled, fulfilled_fn)`: `on_placed` creates one `gift_cards` row per unit, in the order's currency, with the recipient, message and sending date of the line's `gift_details` (f-040 `order_items`), and an `issued` transaction of the line's amount; the line counts as fulfilled at placing. A line cannot be cancelled once a card from it has been spent (`card_spent`).
3. The code is 16 characters from an alphabet without look-alike characters (80 bits), shown in groups of four; the code is made only when the card's email is sent, and only its SHA-256 hash and last four characters are stored. The task `send_gift_cards` (every 15 minutes) sends each card due through f-018 (transactional) with the code, the amount, the message and the shop's link; the buyer gets a copy without the code.
4. `issue_gift_card(contact or email, amount, currency, reason)` (Owner, Manager) issues a card with an `issued` transaction and the user; it is emailed at once.
5. `block_gift_card(card, reason)` sets `blocked`; `reissue_gift_card(card)` blocks it and issues a new code with the balance moved (`moved_out` and `moved_in` transactions) and emails it to the recipient.
6. `adjust_gift_card(card, change, reason)` (Owner) adds an `adjusted` transaction; a result below zero is refused.

### 1.2 Spending and refunds (f-067.2)

1. `price_gift_card(draft, code)` (f-061 calls it at each checkout change and at Pay) returns the amount it pays, the lower of the balance and the amount due after discounts, or a refusal: `code_unknown`, `blocked`, `no_balance`, `wrong_currency`, `gift_card_in_order` (an order buying gift cards). `check_gift_card` counts against f-009 `check_rate("giftcard:"+IP hash, 20, 1 hour)`.
2. f-067 registers with f-040 `register_order_adjustment("gift_card", on_drafted, on_placed, on_released)`:
   - `on_drafted` re-reads the balance in the drafting transaction and adds a `spent` transaction with status `held`; a balance now too low refuses, and checkout shows "changed";
   - `on_placed` sets the transaction `done` and records the payment through f-032 `record_voucher_payment(invoice, amount, card)`;
   - `on_released` sets a `held` transaction `released`; a `done` one stays, and the cancellation's refund returns the money through `refund_fn` (step 4).
3. A card's balance is the sum of its `held` and `done` transactions, worked out when needed; the transactions are serializable (Anvil's default), so one balance cannot pay two orders.
4. f-067 registers with f-032 `register_voucher(refund_fn)`: a refund of a `voucher` payment (f-032 `refund_payment`) calls `refund_fn(payment, amount)`, which adds a `refunded` transaction. f-040 `refund_order` refunds the Stripe payment first and the voucher payment last (rule 5).
5. A public page `/gift-card` shows a card's balance from its code, counted against the same rate limit.

### 1.3 Tax and the accounts (f-067.3)

1. The sale of a card carries no tax (`txcd_10502000`, Stripe's code for an electronic multi-purpose gift card). When a card pays part of an order, the Checkout session is opened for the amount still due with the tax worked out on the full order (f-032 specification 1.3 step 1); when it pays all, the order is invoiced with its tax at placing (f-040 specification 1.2 step 7).
2. In the accounts (f-035), a card's sale is held as a liability on the account `config.gift_card_account_code`, not income; a card's payment of an order is income when it is made.
3. Settings → Gift cards states, in the client's language, that Mybizz treats gift cards as multi-purpose vouchers, and that a client whose cards are single-purpose under its law (one tax rate, one country) accounts for the tax at sale with its accountant.

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `list_gift_cards`, `get_gift_card` | Owner, Manager, Admin | Filters, last four | Cards with balance and history | — |
| `issue_gift_card`, `block_gift_card`, `reissue_gift_card` | Owner, Manager | Card or amount, reason | Card | `invalid`, `blocked` |
| `adjust_gift_card` | Owner | Card, change, reason | Card | `below_zero` |
| `check_gift_card` | Public | Code | Balance and currency | `code_unknown`, `blocked`, `rate_limited` |

Server-only: `price_gift_card`, the f-040 order item and adjustment functions, `refund_fn` (f-032), the task `send_gift_cards` (every 15 minutes).

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `gift_cards`, `gift_card_transactions` | Checkout, the gift-card screens, `/gift-card` | This feature |
| `payments` (f-032), method `voucher` | Invoices, accounts | f-032 `record_voucher_payment`, `refund_payment` |

## 4. Integrations

None of its own: the card's sale is paid through Stripe Checkout (f-032), and its email is sent through f-018.

## 5. Security

- Codes are random, stored only as hashes, shown in full only in the recipient's email; checks are rate-limited.
- Every balance change is a transaction with its reason and, for a team member, the user (f-001 audit).

## 6. Text and languages

Gift-card emails in the recipient's language when known, else the shop's; the message as written.

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles); [[[default:specifications-global/spec-translation]]](C:/dev/project-library-global/specifications-global/spec-translation.md) (texts in five languages).
- **Uses:** [[[default:anvil-docs/data-tables/transactions]]](C:/dev/project-library-global/anvil-docs/data-tables/transactions.md) (balance changes); [[[default:shared-features/shared-f-001/specification]]](C:/dev/project-library-global/shared-features/shared-f-001/specification.md) (audit); [[[default:shared-features/shared-f-038/scope]]](C:/dev/project-library-global/shared-features/shared-f-038/scope.md); [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md); [[[default:shared-features/shared-f-018/scope]]](C:/dev/project-library-global/shared-features/shared-f-018/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-061/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-061/scope.md); [[[default:shared-features/shared-f-009/scope]]](C:/dev/project-library-global/shared-features/shared-f-009/scope.md); [[[default:shared-features/shared-f-032/scope]]](C:/dev/project-library-global/shared-features/shared-f-032/scope.md); [[[default:shared-features/shared-f-035/scope]]](C:/dev/project-library-global/shared-features/shared-f-035/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-067/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-067/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-067/mb-4-ecom-f-067-schema]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-067/mb-4-ecom-f-067-schema.md).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-067/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-067/tests.md).
- **Topics:** payments; business.
