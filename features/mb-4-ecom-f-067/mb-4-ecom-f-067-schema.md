---
title: "mb-4-ecom-f-067-schema"
updated: "2026-12-28"
doc-id: "mb-1b6da449"
type: feature
tags: ["database", "payments"]
aliases: ["mb-1b6da449"]
---
# mb-4-ecom-f-067 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `gift_cards`
A gift card sold by the shop or issued by a team member (f-067). Its balance is the sum of its transactions (specification 1.2 step 3).

| Column | Type | Notes |
|---|---|---|
| `code_hash` | string | SHA-256 of the code; unique; empty until the card's email is sent |
| `code_last4` | string | Shown to team members; empty until the card's email is sent |
| `currency` | string | The currency it was bought or issued in; spent only in this currency |
| `initial_amount` | number | In minor units of the card's currency |
| `status` | string | `active` / `blocked` |
| `order_item_id` | link → order_items | The purchase; empty when issued by a team member |
| `purchaser_contact_id` | link → contacts | |
| `recipient_name` | string | |
| `recipient_email` | string | |
| `recipient_message` | string | Up to 300 characters |
| `send_at` | datetime | When the email is due |
| `sent_at` | datetime | |
| `issued_by` | link → users | For a card issued by a team member |
| `issue_reason` | string | |
| `replaces_id` | link → gift_cards | For a reissued code |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## `gift_card_transactions`
Every change to a gift card's balance (f-067).

| Column | Type | Notes |
|---|---|---|
| `gift_card_id` | link → gift_cards | |
| `change` | number | In minor units; negative when spent or moved out |
| `reason` | string | `issued` / `spent` / `refunded` / `adjusted` / `moved_out` / `moved_in` |
| `status` | string | `held` (checkout open) / `done` / `released` |
| `order_id` | link → sales_orders | For `spent` and `refunded` |
| `payment_id` | link → payments | The `voucher` payment, for `spent` and `refunded` |
| `user_id` | link → users | For `issued` by a team member and `adjusted` |
| `note` | string | The reason given |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## Settings

Keys of the common `config` table (f-004) that this feature owns.

| Key | Type | Notes |
|---|---|---|
| `gift_card_account_code` | string | The client's liability account for gift cards in its accounting package (f-035 exports) |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code); [[[default:shared-features/shared-f-004/scope]]](C:/dev/project-library-global/shared-features/shared-f-004/scope.md); [[[default:shared-features/shared-f-035/scope]]](C:/dev/project-library-global/shared-features/shared-f-035/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-067/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-067/scope.md).
- **Topics:** database; payments.
