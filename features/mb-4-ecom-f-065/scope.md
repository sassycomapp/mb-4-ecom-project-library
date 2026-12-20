---
title: "mb-4-ecom-f-065-scope"
updated: "2026-12-20"
doc-id: "mb-1e305526"
---
# mb-4-ecom-f-065 — Scope

## Purpose

Lets the client decide where the shop posts goods: countries are grouped into delivery zones, each zone with its own delivery options, and an address in no active zone cannot check out with posting. Consumer rules follow the customer's country (f-037), and tax follows Stripe Tax (f-033); zones decide delivery only.

## Parts

- .1 Zones
- .2 Delivery by zone

## Rules

1. A zone is a named group of countries; a country belongs to at most one zone. One zone may be "Rest of world", covering every country in no other zone.
2. The home zone, holding the business's own country, is made when the shop first runs and is active; it cannot be deleted.
3. Each zone offers the delivery options (f-042) the client assigns to it; an option may serve several zones.
4. At checkout the shipping country decides the zone: an address in no active zone, or in a zone with no active option, cannot check out with posting (f-061); collection and download are not affected.
5. Zones never change prices, tax or consumer rights.

## Limits

- 50 zones. Whole countries only: no regions, states or postcodes.

## Depends on

- f-004 business profile; f-033 tax; f-037 consumer rules; f-042 delivery options; f-061 checkout; f-064 free-delivery discounts.
