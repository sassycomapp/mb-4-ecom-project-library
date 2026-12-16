---
title: "mb-4-ecom-f-059-specification"
updated: "2026-12-16"
doc-id: "mb-567faf0c"
---
# mb-4-ecom-f-059 — Specification

The record's lifecycle, under the rules for every lifecycle in `mb-4-ecom-commerce-lifecycles.md`.

`price_lists.status`: `draft`, `active`, `ended`.

- `draft` → `active`: activated by a team member; the price list applies between `starts_at` and `ends_at`.
- `active` → `ended`: ended by a team member or when `ends_at` passes.
- **Which price applies.** A variant's price in a cart is the lowest of: the variant's base price, and the price in every active price list that applies to the customer (no segment, or a segment the customer belongs to) whose `min_quantity` the line meets.
