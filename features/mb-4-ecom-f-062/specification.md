---
title: "mb-4-ecom-f-062-specification"
updated: "2026-12-28"
doc-id: "mb-d2d84938"
type: feature
tags: ["website pages", "screens"]
aliases: ["mb-d2d84938"]
---
# mb-4-ecom-f-062 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 Browsing (f-062.1)

1. At start-up f-062 calls f-038 `register_storefront(filters_fn, reviews_fn)` (f-038 specification 1.3 step 6), so the f-038 catalogue pages carry f-062's filters and the f-038 product page carries f-062's reviews.
2. `filters_fn(listing, query)` takes the listing f-038 has chosen (all, category, collection, tag or search) and the query string, and returns the matching products and the filter counts:
   - **Price:** a range in the visitor's currency over each product's lowest active-variant price, from f-034 `price_in` for that currency and display, so price lists (f-059) and public sales (f-064) are included and the filter matches the shown prices.
   - **Option values:** grouped by option name across the listing (for example all "Colour" values), each with its count; a product matches if any active variant has the value.
   - **Tags** and **In stock only** (any variant available, f-039).
   - Filters combine with AND across groups and OR within a group; counts are of the listing with the other groups applied.
3. Sorting: featured (`sort_order`), newest (`published_at`), price low to high and high to low (the same prices as the filter). 24 products a page.
4. Filters and sorting are query parameters, so a filtered page can be shared; a page with any filter or a sort other than featured carries `noindex` and a canonical link to the unfiltered page.
5. Search (`/shop/search?q=`) uses f-038's text search over title, SKU and tags, then the filters; with no results it shows the shop's categories.
6. The shop header (f-069's layouts) shows the search box, the mini-cart with its line count (f-060) and the country selector (f-033 specification 1.4 step 1), whose change re-prices the page.
7. A product card shows the thumbnail, title, price (from the lowest active variant, "From" when variants differ) and the struck-through earlier price only as f-038 shows it (rule 3), and "Out of stock" when no variant is available.

### 1.2 Product reviews (f-062.2)

1. f-062 registers with f-021 `register_event("order_delivered", …, {order_id, channel})` and with f-040 `register_order_completed(fn)`: when an order becomes `completed` and its contact is not the "Counter customer", `fn` calls f-021 `fire_event("order_delivered", contact, order_id, …)`.
2. f-024 makes the review request 3 days later (`register_review_trigger("order_delivered", 3, "order")`); the per-product form, the review rows and `product_reviews` are the adaptation's (`mb-4-ecom-f-024-a`).
3. `reviews_fn(product)` returns the product's approved reviews (newest first, 10 a page, first name and initial of the surname, "Verified purchase") and its count and average, from `product_reviews` joined to approved f-024 `reviews`. f-038 shows them below the description with f-024's fixed line, and adds `aggregateRating` and `review` to the page's `Product` structured data only when the product has at least one approved review.

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `get_listing` | Public | Listing, filters, sort, page | Products, filter counts | `rate_limited` |
| `get_product_reviews` | Public | Product, page | Reviews and summary | — |

Server-only: `filters_fn`, `reviews_fn` (registered with f-038), the `order_delivered` firing function (registered with f-040). `get_listing` counts against f-009 `check_rate("listing:"+IP hash, 600, 1 hour)`.

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| Products, variants, categories, collections (f-038) | Listings | f-038 |
| Prices from f-034 | Price filter and sort | f-034 |
| `reviews` (f-024), `product_reviews` (`mb-4-ecom-f-024-a`) | Product pages | f-024 and its adaptation |

## 4. Integrations

None of its own.

## 5. Security

- Only published products, active variants and approved reviews are returned; reviews show no surname, email or order details.
- Filter values are matched against known option values and tags; any other value is ignored.

## 6. Text and languages

Filter labels and fixed texts in the business language (f-006); option names and values, tags and review texts as written.

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles); [[[default:specifications-global/spec-translation]]](C:/dev/project-library-global/specifications-global/spec-translation.md) (texts in five languages).
- **Uses:** [[[default:anvil-docs/client/navigation/routing/parameters]]](C:/dev/project-library-global/anvil-docs/client/navigation/routing/parameters.md) (filtered catalogue addresses); [[[default:shared-features/shared-f-006/specification]]](C:/dev/project-library-global/shared-features/shared-f-006/specification.md) (languages); [[[default:shared-features/shared-f-009/specification]]](C:/dev/project-library-global/shared-features/shared-f-009/specification.md) (personal data); [[[default:shared-features/shared-f-021/specification]]](C:/dev/project-library-global/shared-features/shared-f-021/specification.md) (events); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-059/specification]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-059/specification.md) (sale prices); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-064/specification]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-064/specification.md) (discounts); [[[default:shared-features/shared-f-038/scope]]](C:/dev/project-library-global/shared-features/shared-f-038/scope.md); [[[default:shared-features/shared-f-034/scope]]](C:/dev/project-library-global/shared-features/shared-f-034/scope.md); [[[default:shared-features/shared-f-039/scope]]](C:/dev/project-library-global/shared-features/shared-f-039/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-069/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-069/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-060/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-060/scope.md); [[[default:shared-features/shared-f-033/scope]]](C:/dev/project-library-global/shared-features/shared-f-033/scope.md); [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md); [[[default:shared-features/shared-f-024/scope]]](C:/dev/project-library-global/shared-features/shared-f-024/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-062/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-062/scope.md).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-062/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-062/tests.md).
- **Topics:** website pages; screens.
