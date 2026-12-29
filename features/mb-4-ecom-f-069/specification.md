---
title: "mb-4-ecom-f-069-specification"
updated: "2026-12-28"
doc-id: "mb-ad61ca83"
type: feature
tags: ["website pages", "screens"]
aliases: ["mb-ad61ca83"]
---
# mb-4-ecom-f-069 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 Homepage layouts (f-069.1)

1. The values of `business_profile.homepage_template` (f-004) in Mybizz-Ecom are `storefront` (default), `catalogue`, `single_product` and `brand`. Each layout's section order, with the sections always shown marked *:

| Layout | Sections, in order |
|---|---|
| `storefront` | hero*, showcase*, categories, collection, testimonials, text, cta, contact* |
| `catalogue` | hero*, categories, showcase*, collection, features, testimonials, contact* |
| `single_product` | hero*, showcase*, features, video, gallery, testimonials, cta, contact* |
| `brand` | hero*, text, showcase*, gallery, video, testimonials, cta, map, contact* |

2. Pages → Homepage (f-027 1.2 step 3) shows the four layouts with a preview and the on/off switch of each optional section. `set_homepage_layout(layout)` rebuilds the order and keeps the content of every section by its type (f-027 1.2 step 2).
3. The `showcase` section lists up to 6 published products chosen in edit mode; with none chosen, the products marked `featured` in `sort_order`; with none featured, the 6 newest. The `single_product` layout's showcase defaults to 1 product. The `testimonials` section uses f-024 `get_homepage_testimonials`.
4. The header call to action (f-027 1.4 step 1) is Shop, leading to `/shop`; the hero's button in every layout leads there too.
5. Each layout's default texts (hero heading, call to action) are phrase keys in the five languages (f-006), shown until the client edits them; sample content follows f-015.

### 1.2 Categories and Collection sections (f-069.2)

1. f-069 registers two section types with f-027 `register_section_type(type, feature, label_key, data_fn)`: `categories` and `collection`.
2. `categories` data: f-038's active top-level categories in `sort_order`, each with its name, image and link to `/shop/c/{handle}`. Section settings: the categories to show (all by default) and the heading. With no active category the section is hidden (f-027 1.2 step 4).
3. `collection` data: one active collection chosen in the section settings (the first active collection by `sort_order` by default), with its title and description and up to 8 of its published products in the collection's order, and a "View all" link to `/shop/collection/{handle}`. With no active collection or no published product in it, the section is hidden.
4. Product cards in the showcase and Collection sections come from f-038 `product_cards(products, visitor)`, the same cards as the catalogue page: image, title, price in the visitor's currency, the struck-through earlier price only where f-037 `reference_price` returns one, and the link to `/shop/{handle}`. Sample products are left out outside demo mode (f-027 1.6 step 2).
5. Both sections can be added to any page from the section picker of edit mode (f-027 1.3).

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `set_homepage_layout` | Owner, Manager | Layout | Page sections | `invalid` |

Server-only: the two section type registrations; their `data_fn` read through f-038 `product_cards` and f-038's public category and collection reads.

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `business_profile.homepage_template` (f-004) | Home page | `set_homepage_layout` |
| `pages.components` (f-027) | Every page | Edit mode, `set_homepage_layout` |
| `products`, `product_categories`, `product_collections`, `product_collection_items` (f-038) | Showcase, Categories, Collection | f-038 |

## 4. Integrations

None of its own.

## 5. Security

- Section data returns only published products and active categories and collections, and public fields only.
- Layout changes are the Owner's and Managers', audited (f-001).

## 6. Text and languages

Default section texts and the sections' fixed words ("View all") in the business language (f-006); product, category and collection names in the business language.

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles); [[[default:specifications-global/spec-translation]]](C:/dev/project-library-global/specifications-global/spec-translation.md) (texts in five languages).
- **Uses:** [[[default:shared-features/shared-f-001/specification]]](C:/dev/project-library-global/shared-features/shared-f-001/specification.md) (audit); [[[default:shared-features/shared-f-004/scope]]](C:/dev/project-library-global/shared-features/shared-f-004/scope.md); [[[default:shared-features/shared-f-027/scope]]](C:/dev/project-library-global/shared-features/shared-f-027/scope.md); [[[default:shared-features/shared-f-024/scope]]](C:/dev/project-library-global/shared-features/shared-f-024/scope.md); [[[default:shared-features/shared-f-006/scope]]](C:/dev/project-library-global/shared-features/shared-f-006/scope.md); [[[default:shared-features/shared-f-015/scope]]](C:/dev/project-library-global/shared-features/shared-f-015/scope.md); [[[default:shared-features/shared-f-038/scope]]](C:/dev/project-library-global/shared-features/shared-f-038/scope.md); [[[default:shared-features/shared-f-037/scope]]](C:/dev/project-library-global/shared-features/shared-f-037/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-069/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-069/scope.md).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-069/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-069/tests.md).
- **Topics:** website pages; screens.
