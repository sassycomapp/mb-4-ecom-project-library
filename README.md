---
title: "README"
document: README — project-library [mb4ecom]
doc-id: "mb-41a7b3cc"
updated: "2026-12-13"
state: Live
date-created: 2026-07-27T115406+0200
---

# Mybizz Shop (mb-4-ecom) — Project Library

The documentation repository of Mybizz Shop, the e-commerce application of Mybizz. The code is built by PDLF into the `mb-4-ecom` app repositories.

## Context documents

| Document | What the document holds |
|---|---|
| `docs-local/mb-4-ecom-concept.md` | What Mybizz Shop is, who Mybizz Shop serves, the hard rules, the price (£119 a month, £1,190 a year; Enterprise £299 a month, £2,990 a year) and the market position |
| `docs-local/mb-4-ecom-architecture-reference.md` | The architecture decisions and facts that govern mb-4-ecom: the build standard |
| `docs-local/mb-4-ecom-architecture-explainer.md` | How Mybizz-Shop is built and why, in plain language |
| `docs-local/mb-4-ecom-feature-list.md` | Every feature of the shop part, in the numbers of the suite feature register |
| `docs-local/mb-4-ecom-schema-scope.md` | The tables and columns Mybizz Shop applies (the schema itself is in `project-library-global/docs-platform/authoritative-schema.md`, sections 13 to 26) |
| `docs-local/mb-4-ecom-commerce-lifecycles.md` | Every state and transition of carts, orders, payments, shipments, returns, discounts, disputes and the tax method |

## Folders

| Folder | What the folder holds |
|---|---|
| `docs-local/` | The context documents above |
| `docs/agents/` | Agent working notes |
| `adr/` | Architecture decision records of mb-4-ecom |
| `pre-project/` | Pre-project documents |
| `ui/` | User interface material |
| `pdlf-outputs/` | One folder per PDLF step, for the reports each step produces |
| `pdlf-temp/` | Temporary PDLF working files |
| `wip/` | Work in progress; git-ignored, never committed |

## Status

The shop part and the concept of Mybizz Shop are fully scoped. Mybizz Shop enters PDLF once Mybizz CS is finished and the common part of Mybizz CS is in the project template.
