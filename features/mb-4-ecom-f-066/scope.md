---
title: "mb-4-ecom-f-066-scope"
updated: "2026-12-28"
doc-id: "mb-91e77c65"
type: feature
tags: ["marketing", "outside services"]
aliases: ["mb-91e77c65"]
---
# mb-4-ecom-f-066 — Scope

## Purpose

Lists the shop's products on Google Shopping, Facebook, Instagram and TikTok through product feeds: one feed per channel and target country, rebuilt every hour from the catalogue, with the prices, availability, images and delivery charges a shopper in that country would see. The client pastes each feed's web address into the channel once; shoppers who click buy in the client's own shop.

## Parts

- .1 Feeds
- .2 What a feed contains

## Rules

1. A feed is for one channel (Google Merchant Center, Meta Commerce Manager for Facebook and Instagram, TikTok Catalog Manager) and one target country in an active delivery zone (f-065). Google and Meta read the Google product feed format; TikTok reads its own catalogue format.
2. A feed lists each active variant of every published product marked for feeds that has a price, an image and physical delivery. Digital-only items and sample products (f-015) are left out, and a demo app builds no feed.
3. A feed's price is exactly what an anonymous shopper in the target country sees and pays: in that country's currency, including tax where the shop shows tax-inclusive prices (f-033, f-034). Customer-group prices are never in a feed.
4. A sale price is given only as f-037's reference price allows: the earlier price is the reference price, and with none the current price is given alone.
5. Changes reach the feed within an hour; the channel picks them up on its own schedule.
6. The feed's address holds a random part; the client can replace it, which stops the old address.

## Limits

- 20 feeds; 50,000 lines per feed. Feeds are in the language the products are written in (f-038). No direct uploads through the channels' interfaces: the channels fetch the feed.

## Depends on

- f-008 storage; f-014 demo mode; f-015 sample data; f-009 rate limits; f-029 images; f-033 tax display; f-034 currencies; f-037 reference prices; f-038 products; f-039 stock; f-042 delivery options; f-065 delivery zones.

## Links

- **Uses:** [[[default:shared-features/shared-f-008/scope]]](C:/dev/project-library-global/shared-features/shared-f-008/scope.md) (storage); [[[default:shared-features/shared-f-014/scope]]](C:/dev/project-library-global/shared-features/shared-f-014/scope.md) (demo mode); [[[default:shared-features/shared-f-015/scope]]](C:/dev/project-library-global/shared-features/shared-f-015/scope.md) (sample data); [[[default:shared-features/shared-f-009/scope]]](C:/dev/project-library-global/shared-features/shared-f-009/scope.md) (rate limits); [[[default:shared-features/shared-f-029/scope]]](C:/dev/project-library-global/shared-features/shared-f-029/scope.md) (images); [[[default:shared-features/shared-f-033/scope]]](C:/dev/project-library-global/shared-features/shared-f-033/scope.md) (tax display); [[[default:shared-features/shared-f-034/scope]]](C:/dev/project-library-global/shared-features/shared-f-034/scope.md) (currencies); [[[default:shared-features/shared-f-037/scope]]](C:/dev/project-library-global/shared-features/shared-f-037/scope.md) (reference prices); [[[default:shared-features/shared-f-038/scope]]](C:/dev/project-library-global/shared-features/shared-f-038/scope.md) (products); [[[default:shared-features/shared-f-039/scope]]](C:/dev/project-library-global/shared-features/shared-f-039/scope.md) (stock); [[[default:shared-features/shared-f-042/scope]]](C:/dev/project-library-global/shared-features/shared-f-042/scope.md) (delivery options); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-065/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-065/scope.md) (delivery zones).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-066/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-066/tests.md) (acceptance tests).
- **Topics:** marketing; outside services.
