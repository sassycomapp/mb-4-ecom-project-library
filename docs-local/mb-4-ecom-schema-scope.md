---
title: "mb-4-ecom-schema-scope"
updated: "2026-12-10"
doc-id: "mb-d26e12e6"
---
# Mybizz Shop — Schema Scope

The schema of every Mybizz application is held once, in [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) in `project-library-global`. This document records which of its tables and columns Mybizz Shop applies.

**Tables applied:** 39 trade tables, all columns, plus the common tables below.

| Group | Table | Columns applied |
|---|---|---|
| Shop Settings | `shop_settings` | All columns |
| Shop Settings | `shop_counters` | All columns |
| Shop Settings | `product_feeds` | All columns |
| Shop Settings | `courier_connections` | All columns |
| Catalogue | `products` | All columns |
| Catalogue | `product_options` | All columns |
| Catalogue | `product_option_values` | All columns |
| Catalogue | `product_variants` | All columns |
| Catalogue | `product_images` | All columns |
| Catalogue | `product_categories` | All columns |
| Catalogue | `product_collections` | All columns |
| Pricing | `price_lists` | All columns |
| Pricing | `price_list_prices` | All columns |
| Stock | `stock_locations` | All columns |
| Stock | `stock_levels` | All columns |
| Stock | `stock_reservations` | All columns |
| Stock | `stock_movements` | All columns |
| Zones, Tax and Delivery | `sales_zones` | All columns |
| Zones, Tax and Delivery | `consumer_rule_sets` | All columns |
| Zones, Tax and Delivery | `shipping_options` | All columns |
| Cart | `carts` | All columns |
| Cart | `cart_items` | All columns |
| Orders | `shop_orders` | All columns |
| Orders | `order_items` | All columns |
| Orders | `order_disputes` | All columns |
| Shipments | `shipments` | All columns |
| Shipments | `shipment_items` | All columns |
| Returns | `returns` | All columns |
| Returns | `return_items` | All columns |
| Discounts | `discounts` | All columns |
| Discounts | `discount_redemptions` | All columns |
| Credit Accounts | `credit_applications` | All columns |
| Credit Accounts | `customer_accounts` | All columns |
| Gift Cards | `gift_cards` | All columns |
| Gift Cards | `gift_card_transactions` | All columns |
| Reviews and Performance | `product_reviews` | All columns |
| Reviews and Performance | `product_performance` | All columns |
| Shop Policies | `returns_policy` | All columns |
| Shop Policies | `delivery_policy` | All columns |

## Common tables applied

The common part of every application comes from the project template. Mybizz Shop applies these common tables with all of their columns:

- `contacts`
- `users`
- `payments`
- `credit_notes`
- `invoice`
- `files`
- `segments`
- `reviews`
- `business_profile`
- `vault`
