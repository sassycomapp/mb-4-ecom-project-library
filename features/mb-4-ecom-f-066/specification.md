---
title: "mb-4-ecom-f-066-specification"
updated: "2026-12-28"
doc-id: "mb-3caaed1f"
type: feature
tags: ["marketing", "outside services"]
aliases: ["mb-3caaed1f"]
---
# mb-4-ecom-f-066 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 Feeds (f-066.1)

1. Marketing → Product feeds lists feeds with channel, country, line count, last built, last read and warnings. `save_feed(channel, country)` refuses a country with no active zone or no active posting option (`no_delivery`, f-065 `zone_for`) and a second feed for the same channel and country (`exists`). On save, `feed_token` is 32 random bytes, URL-safe; the screen shows the address `/_/api/feeds/{feed_token}` and the steps for the channel.
2. `new_feed_address(feed)` replaces the token; the old address answers 404.
3. The task `build_feeds` runs hourly, and does nothing in demo mode (f-014): for each enabled feed it writes the file to f-008 `feeds/{feed_id}` (replacing the last), and sets `built_at`, `item_count` and `warnings` (lines left out, with the reason: no image, no price, live-rate delivery only).
4. The endpoint `/_/api/feeds/{token}` returns the latest file with its content type, sets `last_read_at`, and counts against f-009 `check_rate("feed:"+token, 60, 1 hour)`. A feed not read for 30 days shows a warning.

### 1.2 What a feed contains (f-066.2)

1. Lines: each `active` variant of each `published` product with `in_product_feeds`, with at least one image and a price above zero, that requires shipping (rule 2), and is not a sample row (f-015 `is_sample`; f-015 specification 1.3 leaves sample rows out of feeds).
2. Fields, Google format (RSS 2.0 with the `g:` namespace; Google and Meta):
   - `id`: the SKU, else the variant id; `item_group_id`: the product id; `title` (product title and the variant's option values), `description` (text only, 5,000 characters), `link` (the product page with the variant chosen), `image_link` and up to 10 `additional_image_link` (the images' public addresses, f-029);
   - `availability`: `in_stock`, `out_of_stock` or `backorder` (f-039); `condition`, `brand`, `google_product_category` (f-038);
   - `gtin` when `barcode` is a valid GTIN-8, -12, -13 or -14 (check digit), else `identifier_exists` `no`;
   - `color`, `size`, `material`, `pattern` from options with those names in any of the five languages (f-006 phrase keys);
   - `price` and `sale_price` (rules 3 and 4): f-034 `price_in(variant, customer_currency(country), country)` with no contact and quantity 1; when f-037 `reference_price(variant)` returns a price, `price` is it, converted at the same rate, and `sale_price` the current price;
   - `shipping` (country, service, price): the lowest-priced flat or weight-band option of the country's zone for the variant's `weight_grams`, 0 where the item's price reaches its `free_over_amount`; left out where the zone has live-rate options only (a warning tells the client to set delivery in the channel);
   - `shipping_weight` from `weight_grams`.
3. Fields, TikTok format (CSV with TikTok's catalogue parameter names): the same values under TikTok's names (`sku_id`, `item_group_id`, `title`, `description`, `availability`, `condition`, `price`, `sale_price`, `link`, `image_link`, `additional_image_link`, `brand`, `gtin`), without `shipping`.
4. Text is escaped for XML or quoted for CSV; a CSV cell beginning with `=`, `+`, `-`, `@`, a tab or a carriage return is prefixed with `'`.

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `list_feeds` | Owner, Manager, Admin | — | Feeds | — |
| `save_feed`, `set_feed_enabled`, `new_feed_address`, `delete_feed` | Owner, Manager | Feed | Feed with address | `no_delivery`, `exists`, `too_many` |

Server-only: the task `build_feeds` (hourly); the endpoint `/_/api/feeds/{token}`.

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| Products, variants, images (f-038, f-029), stock (f-039), prices (f-034, f-037), delivery (f-042, f-065) | `build_feeds` | Their features |
| `product_feeds` | Feed screen, endpoint | This feature |
| f-008 `feeds/{feed_id}` | Endpoint | `build_feeds` |

## 4. Integrations

| Service | Use | When it fails |
|---|---|---|
| Google Merchant Center, Meta Commerce Manager, TikTok Catalog Manager | Fetch the feed on their schedules | Mybizz is not told; the screen shows "not read for 30 days" |

## 5. Security

- A feed holds only public catalogue data. Its address has a random part so it is not crawled, can be replaced, and is rate-limited.

## 6. Text and languages

Feed text in the language the products are written in (f-038); a warning shows when the target country's main language differs, since a channel may refuse it.

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles); [[[default:specifications-global/spec-translation]]](C:/dev/project-library-global/specifications-global/spec-translation.md) (texts in five languages).
- **Uses:** [[[default:anvil-docs/server/scheduled-tasks]]](C:/dev/project-library-global/anvil-docs/server/scheduled-tasks.md) (hourly rebuild); [[[default:anvil-docs/external-resources/http-apis/creating-http-endpoints/quickstart]]](C:/dev/project-library-global/anvil-docs/external-resources/http-apis/creating-http-endpoints/quickstart.md) (feed addresses); [[[default:shared-features/shared-f-006/specification]]](C:/dev/project-library-global/shared-features/shared-f-006/specification.md) (languages); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-065/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-065/scope.md); [[[default:shared-features/shared-f-014/scope]]](C:/dev/project-library-global/shared-features/shared-f-014/scope.md); [[[default:shared-features/shared-f-008/scope]]](C:/dev/project-library-global/shared-features/shared-f-008/scope.md); [[[default:shared-features/shared-f-009/scope]]](C:/dev/project-library-global/shared-features/shared-f-009/scope.md); [[[default:shared-features/shared-f-015/scope]]](C:/dev/project-library-global/shared-features/shared-f-015/scope.md); [[[default:shared-features/shared-f-029/scope]]](C:/dev/project-library-global/shared-features/shared-f-029/scope.md); [[[default:shared-features/shared-f-039/scope]]](C:/dev/project-library-global/shared-features/shared-f-039/scope.md); [[[default:shared-features/shared-f-038/scope]]](C:/dev/project-library-global/shared-features/shared-f-038/scope.md); [[[default:shared-features/shared-f-034/scope]]](C:/dev/project-library-global/shared-features/shared-f-034/scope.md); [[[default:shared-features/shared-f-037/scope]]](C:/dev/project-library-global/shared-features/shared-f-037/scope.md); [[[default:shared-features/shared-f-042/scope]]](C:/dev/project-library-global/shared-features/shared-f-042/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-066/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-066/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-066/mb-4-ecom-f-066-schema]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-066/mb-4-ecom-f-066-schema.md).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-066/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-066/tests.md).
- **Topics:** marketing; outside services.
