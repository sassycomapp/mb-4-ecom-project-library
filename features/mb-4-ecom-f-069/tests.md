---
title: "mb-4-ecom-f-069-tests"
updated: "2026-12-28"
doc-id: "mb-2cff5b6e"
type: test
tags: ["website pages", "testing"]
aliases: ["mb-2cff5b6e"]
---
# mb-4-ecom-f-069 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-069-AT-01 | A new client | Open the homepage | Storefront layout in its order | 1 | LG |
| f-069-AT-02 | Storefront with edited hero text | Change to Brand | Brand order; hero text kept | 1, 2 | LG |
| f-069-AT-03 | Pages → Homepage | Try to switch off the showcase | Not offered; optional sections switch off | 2 | BR |
| f-069-AT-04 | Two featured products, none chosen | View the showcase | The two featured products in `sort_order` | 3 | LG |
| f-069-AT-05 | No product chosen or featured; 10 published | View the showcase | The 6 newest | 3 | LG |
| f-069-AT-06 | Three active top-level categories, one inactive | View the Categories section | Three tiles in `sort_order`, each linking to its category page | 3 | LG |
| f-069-AT-07 | A collection of 12 published products and 1 draft | View the Collection section | 8 products in the collection's order; no draft; "View all" to the collection page | 3 | LG |
| f-069-AT-08 | No active collection | View the homepage | Collection section hidden | 3 | BR |
| f-069-AT-09 | A visitor in France; a GBP business; a product on a timed sale | View the showcase | Price in EUR; the earlier price struck through as on the product page | 4 | IN |
| f-069-AT-10 | A product whose price has never been reduced | View its card in the showcase | Its price alone, no struck-through price | 4 | BR |
| f-069-AT-11 | An About page in edit mode | Add a Categories section | Shown on the About page after saving | 5 | LG |
| f-069-AT-12 | Any layout | Click the header call to action | `/shop` opens | 6 | LG |
| f-069-AT-13 | Sample products, outside demo mode | View the homepage | No sample product shown | 3 | DM |
| f-069-AT-14 | A Staff member | Call `set_homepage_layout` | Refused | 2 | SC |
| f-069-AT-15 | Business language Italian | View the homepage defaults | Default texts in Italian | 1 | IN |

## Links

- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-069/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-069/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-069/specification]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-069/specification.md).
- **Topics:** website pages; testing.
