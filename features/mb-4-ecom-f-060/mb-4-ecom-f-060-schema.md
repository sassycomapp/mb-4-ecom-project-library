---
title: "mb-4-ecom-f-060-schema"
updated: "2026-12-28"
doc-id: "mb-12c3660c"
type: feature
tags: ["database", "payments"]
aliases: ["mb-12c3660c"]
---
# mb-4-ecom-f-060 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `carts`
A shopping cart. Checkout (f-061) turns it into an f-040 order; address, delivery, discounts, tax and payment are on that order.

| Column | Type | Notes |
|---|---|---|
| `cart_token_hash` | string | SHA-256 of the cookie token |
| `restore_token_hash` | string | SHA-256 of the restore link's token |
| `restore_token` | string | The restore link's random token (specification 1.3) |
| `contact_id` | link → contacts | Signed-in customer, or found by email at abandonment |
| `email` | string | Given at checkout (f-061) |
| `status` | string | `active` / `checking_out` / `completed` / `merged` / `expired` |
| `currency` | string | The storefront currency (f-034) |
| `country` | string | The country used for prices and display |
| `order_id` | link → sales_orders | The draft or placed order while `checking_out` or `completed` |
| `abandoned_fired_at` | datetime | `cart_abandoned` fired |
| `last_activity_at` | datetime | Last change by the shopper |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## `cart_items`
One line of a cart. The price is worked out at every read, never stored.

| Column | Type | Notes |
|---|---|---|
| `cart_id` | link → carts | |
| `variant_id` | link → product_variants | Unique within the cart, except gift card lines |
| `quantity` | number | 1 to 999; 1 for a gift card line |
| `gift_details` | simpleObject | Gift card line only: recipient name and email, message, sending date (f-067) |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-061/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-061/scope.md); [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md); [[[default:shared-features/shared-f-034/scope]]](C:/dev/project-library-global/shared-features/shared-f-034/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-067/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-067/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-060/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-060/scope.md).
- **Topics:** database; payments.
