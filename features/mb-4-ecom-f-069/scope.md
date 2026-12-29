---
title: "mb-4-ecom-f-069-scope"
updated: "2026-12-28"
doc-id: "mb-76911bc4"
type: feature
tags: ["website pages", "screens"]
aliases: ["mb-76911bc4"]
---
# mb-4-ecom-f-069 — Scope

## Purpose

Gives a shop a website that sells from its first page: four homepage layouts made for the kinds of shop Mybizz-Ecom serves, and a Categories section and a Collection section. The pages, sections and editing are f-027's; the catalogue, category, collection and product pages are f-038's and f-062's; this feature chooses the homepage's sections and their order and adds the two shop sections.

## Parts

- .1 Homepage layouts
- .2 Categories and Collection sections

## Rules

1. Four homepage layouts, each an order and default visibility of f-027's sections and the two sections of rule 3: Storefront (a shop with a broad range), Catalogue (a large range browsed by category), Single product (a shop built around one product or a few) and Brand (a maker or brand leading with its story). A new client starts on Storefront.
2. Hero, the products showcase and Contact are always shown; every other section of a layout can be switched off. Changing the layout keeps every section's content (f-027).
3. The products showcase shows up to 6 published products chosen in edit mode, else the featured products, else the newest. The Categories section shows the active top-level categories as tiles, each linking to its category page. The Collection section shows one chosen active collection's products, up to 8, with a link to the whole collection. A section with nothing to show stays hidden (f-027).
4. Every product card shows the price as the visitor's currency displays it, with the earlier price struck through only where f-037 allows (f-038).
5. The Categories and Collection sections can be placed on any page, not only the homepage.
6. The header's call to action is Shop, leading to `/shop`.

## Limits

- Layouts choose and order sections; they add no colours, fonts or spacing of their own (f-010). No more than the four layouts.

## Depends on

- f-004 business profile; f-006 languages; f-010 theme; f-015 sample data; f-024 testimonials; f-027 website; f-034 currencies; f-037 reference prices; f-038 catalogue; f-062 storefront.

## Links

- **Uses:** [[[default:shared-features/shared-f-004/scope]]](C:/dev/project-library-global/shared-features/shared-f-004/scope.md) (business profile); [[[default:shared-features/shared-f-006/scope]]](C:/dev/project-library-global/shared-features/shared-f-006/scope.md) (languages); [[[default:shared-features/shared-f-010/scope]]](C:/dev/project-library-global/shared-features/shared-f-010/scope.md) (theme); [[[default:shared-features/shared-f-015/scope]]](C:/dev/project-library-global/shared-features/shared-f-015/scope.md) (sample data); [[[default:shared-features/shared-f-024/scope]]](C:/dev/project-library-global/shared-features/shared-f-024/scope.md) (testimonials); [[[default:shared-features/shared-f-027/scope]]](C:/dev/project-library-global/shared-features/shared-f-027/scope.md) (website); [[[default:shared-features/shared-f-034/scope]]](C:/dev/project-library-global/shared-features/shared-f-034/scope.md) (currencies); [[[default:shared-features/shared-f-037/scope]]](C:/dev/project-library-global/shared-features/shared-f-037/scope.md) (reference prices); [[[default:shared-features/shared-f-038/scope]]](C:/dev/project-library-global/shared-features/shared-f-038/scope.md) (catalogue); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-062/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-062/scope.md) (storefront).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-069/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-069/tests.md) (acceptance tests).
- **Topics:** website pages; screens.
