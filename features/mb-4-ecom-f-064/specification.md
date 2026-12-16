---
title: "mb-4-ecom-f-064-specification"
updated: "2026-12-16"
doc-id: "mb-ef045ccd"
---
# mb-4-ecom-f-064 — Specification

The record's lifecycle, under the rules for every lifecycle in `mb-4-ecom-commerce-lifecycles.md`.

`discounts.status`: `draft`, `active`, `ended`.

- `draft` → `active`: activated by a team member. A discount with a future `starts_at` is active but does not apply until that time.
- `active` → `ended`: ended by a team member, when `ends_at` passes, or when `used_count` reaches `usage_limit`.
- `ended` → `active`: reactivated by a team member, with a new end date or a raised limit.
- A discount that has been used is never deleted.

**How discounts apply.** On every cart change, automatic discounts whose conditions are met are applied, then entered codes. A discount that is not `combinable` is applied alone: when several apply, the one that saves the customer the most is used. A discount never takes a line or the delivery charge below zero.
