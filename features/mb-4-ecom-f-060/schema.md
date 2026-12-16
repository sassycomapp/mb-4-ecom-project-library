---
title: "mb-4-ecom-f-060-schema"
updated: "2026-12-16"
doc-id: "mb-12c3660c"
---
# mb-4-ecom-f-060 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `carts`
A shopping cart (f-060, f-061). A cart becomes an order when the cart's payment succeeds.

| Column | Type | Notes |
|---|---|---|
| `cart_token` | string | Random, unguessable id held in the customer's browser |
| `contact_id` | link → contacts | When the customer is signed in or has given an email |
| `email` | string | |
| `status` | string | `active` / `at_payment` / `completed` / `abandoned` / `expired` |
| `shipping_address` | simpleObject | Keys as `stock_locations.address`, plus `first_name`, `last_name`, `phone` |
| `billing_address` | simpleObject | As `shipping_address`; empty: same as shipping |
| `zone_id` | link → sales_zones | Set from the shipping country; decides delivery |
| `shipping_option_id` | link → shipping_options | |
| `currency` | string | The storefront display currency |
| `discount_codes` | simpleObject | List of codes entered |
| `gift_card_ids` | links → gift_cards | Gift cards applied to the cart |
| `items_subtotal` | number | Recomputed on every change; all totals in cents of the cart's currency |
| `discount_total` | number | |
| `shipping_total` | number | |
| `tax_total` | number | |
| `total` | number | |
| `gateway_session_ref` | string | The payment provider's checkout or payment intent id while `at_payment` |
| `abandoned_email_sent_at` | datetime | |
| `order_id` | link → sales_orders | Set when the cart is completed |
| `last_activity_at` | datetime | |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4); extra checkout fields |

## `cart_items`
One line of a cart (f-060).

| Column | Type | Notes |
|---|---|---|
| `cart_id` | link → carts | |
| `variant_id` | link → product_variants | |
| `quantity` | number | |
| `unit_price` | number | The price that applies now, in the cart's currency, recomputed on every cart change |
| `price_list_id` | link → price_lists | When a price list set the price |
| `created_at` | datetime | |
| `updated_at` | datetime | |
