---
title: "mb-4-ecom-f-066-tests"
updated: "2026-12-28"
doc-id: "mb-470da443"
type: test
tags: ["marketing", "testing"]
aliases: ["mb-470da443"]
---
# mb-4-ecom-f-066 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-066-AT-01 | GB shop, feed Google/FR | Build and fetch | Valid RSS; EUR prices including French VAT equal the product page for a French visitor | 1, 3 | IN |
| f-066-AT-02 | Country not in an active zone | Save a feed for it | `no_delivery` | 1 | BR |
| f-066-AT-03 | A digital-only product, a draft product, a product with no image | Build | None listed; warnings name the image case | 2 | BR |
| f-066-AT-04 | A segment price list (f-059) | Build | Feed shows the anonymous price | 3 | SC |
| f-066-AT-05 | A sale with a 30-day lower price on record | Build | `price` = reference price, `sale_price` = current | 4 | BR |
| f-066-AT-06 | Compare-at price set, no reference price returned | Build | Current price alone, no `sale_price` | 4 | BR |
| f-066-AT-07 | A variant sells out | Run the next build | `out_of_stock` | 5 | LG |
| f-066-AT-08 | A feed address | Replace the address; fetch the old one | 404 | 6 | SC |
| f-066-AT-09 | 61 fetches of one feed in an hour | Fetch again | Refused | 6 | SC |
| f-066-AT-10 | Barcode with a wrong check digit | Build | No `gtin`; `identifier_exists` `no` | — | DM |
| f-066-AT-11 | Option "Farbe" on a German shop | Build | Values in `color` | — | IN |
| f-066-AT-12 | Zone with live-rate options only | Build | No `shipping`; warning shown | — | BR |
| f-066-AT-13 | TikTok feed | Build | CSV with `sku_id`; a title beginning "=" is prefixed with ' | 1 | SC |
| f-066-AT-14 | A sample product not cleared, outside demo mode | Build | Not listed | 2 | SC |
| f-066-AT-15 | A demo app with an enabled feed | Run `build_feeds` | No file written | 2 | SC |

## Links

- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-066/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-066/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-066/specification]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-066/specification.md).
- **Topics:** marketing; testing.
