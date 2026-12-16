---
title: "mb-4-ecom-f-066-specification"
updated: "2026-12-16"
doc-id: "mb-3caaed1f"
---
# mb-4-ecom-f-066 — Specification

The record's lifecycle, under the rules for every lifecycle in `mb-4-ecom-commerce-lifecycles.md`.

- **Built every hour** by a scheduled task, for every enabled feed: one line per published variant of each product with `in_product_feeds` set, with the title, description, link to the product page, image, price and sale price in the target country's currency, availability from stock, brand, condition, barcode, Google product category, and the delivery charge of the zone and the Stripe Tax figure for the target country. The file is stored in the client's R2 bucket through `files`.
- **Read by the channel.** The client pastes the feed's web address into Google Merchant Center, Meta Commerce Manager or TikTok Catalog Manager once. Each channel then fetches the feed on the channel's own schedule, and `last_read_at` records each fetch.
- **Selling.** Shoppers who click a product on Google, Facebook, Instagram or TikTok land on the product page of the client's own shop and buy there, through the client's own checkout.
- **Changes reach the channels** within an hour plus the channel's own fetch interval: a price change, a sold-out variant or an archived product.

---

*End of `mb-4-ecom-commerce-lifecycles`*
