---
title: "mb-4-ecom-f-063-specification"
updated: "2026-12-28"
doc-id: "mb-0b8d068a"
type: feature
tags: ["payments", "personal data and law"]
aliases: ["mb-0b8d068a"]
---
# mb-4-ecom-f-063 — Specification

Rule numbers are those of `scope.md`. Transitions follow the rules for every lifecycle in `mb-4-ecom-commerce-lifecycles.md`.

## 1. Behaviour

### 1.1 Requesting and approving (f-063.1)

1. f-063 registers with f-025 `register_portal_section("returns", …)` the customer's returns and, for each delivered order, "Return items". The form lists the order's returnable units (rule 2) and asks, per line, the quantity and the reason: `changed_mind`, `wrong_size`, `faulty`, `damaged`, `not_as_described` or `other`, with an optional note and up to 3 photos (f-008 `returns/{id}/`, 5 MB each, images only; `files` rows of `kind` `return`).
2. If the customer is a consumer still inside the cancellation period of the sale's `consumer_rights` (f-037), the form first offers "Cancel these items (no reason needed)", which calls f-037 `withdraw` with the chosen lines; f-037 confirms it and f-040's withdrawal handler calls f-063 (step 4).
3. `request_return(order, lines)`: a line with reason `faulty`, `damaged` or `not_as_described` opens kind `fault`, within the claim period of f-037 `fault_remedies` (else within `return_window_days`, scope rule 1); otherwise kind `policy`, refused `window_ended` after `return_window_days`. One return holds one kind; a request mixing kinds makes one return of each. Status `requested`; the Owner and Managers see it in Sales → Returns, and the customer is emailed the number.
4. f-063 registers with f-040 `register_goods_return(open_fn)` (f-040 specification 1.4 step 6): for a withdrawal of delivered goods, `open_fn(order, lines, withdrawal)` opens kind `cancellation`, status `approved` at once with resolution `refund`, takes the default stock location (`selling_settings.default_stock_location_id`, else the only location) as the return location, buys the label as step 5 sets out when the business pays the return postage, and emails the return instructions.
5. `approve_return(return, resolution, return_location)`: resolution `refund`, `replacement` or `repair` (a cancellation is always `refund`; a fault return offers only the resolutions f-037 `fault_remedies(contact, delivered_at)` returns as open, 1.2 step 3); the customer is emailed the return address and instructions. When the return is at the business's cost (kind `fault`, or `return_shipping_paid_by` `business`) and Easyship is connected, f-042 `buy_return_label(from_address, location, parcel)` buys the label; f-063 stores the file and its cost and emails it.
6. `reject_return(return, reason)` for a `fault` or `policy` return; a cancellation cannot be rejected (`cannot_reject`). The reason is emailed.
7. `record_proof_of_posting(return, file or tracking)` from the portal or by the team sets `proof_of_posting_at`.

### 1.2 Receiving, refunding and replacing (f-063.2)

1. `receive_return(return, lines)`: per line the received quantity and condition (`restock` or `damaged`). `restock` units call f-039 `move_stock(variant, return_location, +n, "returned", return)`; `damaged` units change no stock. `order_items.returned_quantity` rises. Status `received`.
2. For a cancellation, `refund_due_by` is the earlier of `received_at` and `proof_of_posting_at` plus f-037's refund deadline days. f-063 registers with f-005 `register_alert("refund_due", "f-063", check_refunds)` for any cancellation not closed 4 days before `refund_due_by`, and alerts again when it has passed.
3. `close_return(return, resolution, amount, refund_delivery, deduction, deduction_reason, no_remedy_reason)`:
   - **Fault remedies:** f-037 `fault_remedies(contact, delivered_at)` gives the remedies open now. Within the `GB` short-term right to reject: `refund` in full, no deduction. Otherwise `repair` (done outside Mybizz and recorded, the goods sent back at the business's cost) or `replacement` first; then, once one has failed or is impossible, `price_reduction` (a partial refund) or `refund`. A refund of a fault includes the delivery charged.
   - **Refund:** the amount defaults to the received lines' paid amounts; `refund_delivery` is set for a cancellation of the whole order (the least expensive standard delivery, f-037) and for a fault return (the delivery charged), and is the team's choice for a policy return. A `deduction` is allowed only for a cancellation, with a reason, and is emailed. f-040 `refund_order(order, amount, reason, lines)` makes the refund and the Credit Note; f-063 links the Credit Note.
   - **Replacement:** f-040 `place_replacement(order, lines, location)` places an order of the same variants at no charge; it is shipped through f-042 as usual and linked.
   - **No remedy** (`none`): for a fault return only with a recorded reason that the goods are not faulty, emailed with the customer's rights under f-037; for a policy return with a reason.
   - Status `closed`; the customer is emailed.
4. The task `remove_return_photos` (hourly in UTC, once per local date at local 02:00 or later, `config.return_photos_last_run`) deletes the photos of returns closed, rejected or cancelled more than 90 days ago, keeping the `files` rows marked removed.
5. f-063 registers `return_items` with f-009 `register_personal_data`, found through the order's contact; erase mode `anonymise`: photos deleted from `returns/{id}/` and notes emptied, the rows kept with the order records (decision 34).
6. `cancel_return`: the customer or a team member withdraws a `requested` or `approved` `fault` or `policy` return; a cancellation can be withdrawn only by the customer before goods are received.

### 1.3 Lifecycle

`returns.status`: `requested`, `approved`, `received`, `closed`, `rejected`, `cancelled`; `closed`, `rejected` and `cancelled` are terminal. Each team transition writes `activity_log` (f-001).

| Status | Approve | Reject | Mark received | Close | Cancel |
|---|---|---|---|---|---|
| Requested | Yes | Yes, except a cancellation | No | No | Yes |
| Approved | No | No | Yes | No | Yes |
| Received | No | No | No | Yes | No |
| Closed, Rejected, Cancelled | No | No | No | No | No |

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `request_return`, `record_proof_of_posting`, `cancel_return` | Customer (own order), team members | Order, lines | Return | `not_found`, `not_returnable`, `window_ended`, `rate_limited` |
| `list_returns`, `get_return` | Team members | Filters | Returns | — |
| `approve_return`, `reject_return`, `receive_return` | Owner, Manager, Admin | Return | Return | `cannot_reject`, `invalid_transition`, `exceeds_quantity` |
| `close_return` | Owner, Manager | Return, amounts | Return | `deduction_not_allowed`, `remedy_not_open`, `reason_required`, `exceeds_paid`, `invalid_transition` |

Server-only: `open_fn` (registered with f-040), `check_refunds` (f-005 alert), `remove_return_photos`. `request_return` counts against f-009 `check_rate("return:"+contact, 10, 1 day)`.

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `returns`, `return_items` | Sales → Returns, portal | This feature |
| `sales_orders`, `order_items` (f-040) | Returnable units | f-040 (refund, replacement, `returned_quantity`) |
| `consumer_rights` (f-037) | Cancellation period and deadline | f-037 |
| `stock_movements` (f-039) | — | f-039 `move_stock` |

## 4. Integrations

| Service | Use | When it fails |
|---|---|---|
| Easyship (through f-042) | Prepaid return labels | The team emails instructions; the customer's posting cost is refunded for a return at the business's cost |
| Stripe (through f-032) | Refunds | f-032's refund failure handling; the alert stays until refunded |

## 5. Security

- A customer sees and acts only on returns of the customer's own orders; photos are in a private R2 folder with 5-minute signed links (f-008).
- Amounts are worked out on the server; a refund never exceeds what was paid less earlier refunds (f-040).

## 6. Text and languages

Portal texts and emails in the customer's language (f-006); reasons and notes as written.

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles); [[[default:specifications-global/spec-translation]]](C:/dev/project-library-global/specifications-global/spec-translation.md) (texts in five languages).
- **Uses:** [[[default:anvil-docs/how-to/upload-large-files-to-s3]]](C:/dev/project-library-global/anvil-docs/how-to/upload-large-files-to-s3.md) (return photos); [[[default:shared-features/shared-f-001/specification]]](C:/dev/project-library-global/shared-features/shared-f-001/specification.md) (audit); [[[default:shared-features/shared-f-006/specification]]](C:/dev/project-library-global/shared-features/shared-f-006/specification.md) (languages); [[[default:shared-features/shared-f-025/scope]]](C:/dev/project-library-global/shared-features/shared-f-025/scope.md); [[[default:shared-features/shared-f-008/scope]]](C:/dev/project-library-global/shared-features/shared-f-008/scope.md); [[[default:shared-features/shared-f-037/scope]]](C:/dev/project-library-global/shared-features/shared-f-037/scope.md); [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md); [[[default:shared-features/shared-f-042/scope]]](C:/dev/project-library-global/shared-features/shared-f-042/scope.md); [[[default:shared-features/shared-f-039/scope]]](C:/dev/project-library-global/shared-features/shared-f-039/scope.md); [[[default:shared-features/shared-f-005/scope]]](C:/dev/project-library-global/shared-features/shared-f-005/scope.md); [[[default:shared-features/shared-f-009/scope]]](C:/dev/project-library-global/shared-features/shared-f-009/scope.md); [[[default:shared-features/shared-f-032/scope]]](C:/dev/project-library-global/shared-features/shared-f-032/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-063/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-063/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-063/mb-4-ecom-f-063-schema]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-063/mb-4-ecom-f-063-schema.md).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-063/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-063/tests.md).
- **Topics:** payments; personal data and law.
