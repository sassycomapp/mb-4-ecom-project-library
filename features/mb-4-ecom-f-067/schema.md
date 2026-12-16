---
title: "mb-4-ecom-f-067-schema"
updated: "2026-12-16"
doc-id: "mb-1b6da449"
---
# mb-4-ecom-f-067 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `gift_cards`
A gift card sold by the shop or issued by a team member (f-067).

| Column | Type | Notes |
|---|---|---|
| `code` | string | Unique, random, 16 characters; shown in full only to the purchaser and the recipient |
| `currency` | string | The currency of the order that bought the gift card; the gift card is spent only in carts in this currency |
| `initial_amount` | number | In cents of the gift card's currency |
| `balance` | number | In cents of the gift card's currency |
| `status` | string | `active` / `used` / `expired` / `disabled` |
| `expires_at` | datetime | Optional; empty: no expiry |
| `order_item_id` | link → order_items | The purchase; empty when issued by a team member |
| `purchaser_contact_id` | link → contacts | |
| `recipient_email` | string | |
| `recipient_message` | string | |
| `issued_by` | link → users | For a gift card issued by a team member |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## `gift_card_transactions`
Every change to a gift card's balance (f-067).

| Column | Type | Notes |
|---|---|---|
| `gift_card_id` | link → gift_cards | |
| `change` | number | In cents; negative when spent, positive when issued or refunded |
| `reason` | string | `issued` / `spent` / `refunded` / `adjusted` / `expired` |
| `order_id` | link → sales_orders | For `spent` and `refunded` |
| `user_id` | link → users | For `adjusted` |
| `created_at` | datetime | |
