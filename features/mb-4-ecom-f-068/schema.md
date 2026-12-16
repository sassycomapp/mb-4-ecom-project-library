---
title: "mb-4-ecom-f-068-schema"
updated: "2026-12-16"
doc-id: "mb-b78a9961"
---
# mb-4-ecom-f-068 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `returns_policy`
The shop's Returns Policy: the cancellation period, how a return is started, return delivery costs, the refund deadline and the refund currency.

| Column | Type | Notes |
|---|---|---|
| `category` | string | |
| `title` | string | |
| `clause` | string | |
| `sort_order` | number | Order within the category |
| `is_seeded` | bool | Seeded clauses can be edited, not deleted |
| `is_active` | bool | Published |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## `delivery_policy`
The shop's Delivery Policy: the countries delivered to, delivery options and times, delivery charges, and what happens to a lost or damaged parcel.

| Column | Type | Notes |
|---|---|---|
| `category` | string | |
| `title` | string | |
| `clause` | string | |
| `sort_order` | number | Order within the category |
| `is_seeded` | bool | Seeded clauses can be edited, not deleted |
| `is_active` | bool | Published |
| `created_at` | datetime | |
| `updated_at` | datetime | |
