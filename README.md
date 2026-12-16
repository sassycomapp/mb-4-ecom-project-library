---
title: "README"
document: README — project-library [mb4ecom]
doc-id: "mb-41a7b3cc"
updated: "2026-12-16"
state: Live
date-created: 2026-07-27T115406+0200
---

# Mybizz-Ecom (mb-4-ecom) — Project Library

The documentation repository of Mybizz-Ecom, the e-commerce application of Mybizz. The code is built by PDLF into the `mb-4-ecom` app repositories.

## Context documents

| Document | What the document holds |
|---|---|
| `docs-local/mb-4-ecom-concept.md` | What Mybizz-Ecom is, who Mybizz-Ecom serves, the hard rules, the price (£119 a month, £1,190 a year; Enterprise £299 a month, £2,990 a year) and the market position |
| `docs-local/mb-4-ecom-architecture-reference.md` | The architecture decisions and facts that govern mb-4-ecom: the build standard |
| `docs-local/mb-4-ecom-architecture-explainer.md` | How Mybizz-Ecom is built and why, in plain language |
| `docs-local/mb-4-ecom-feature-list.md` | How Mybizz-Ecom uses the shared features, in the numbers of the suite feature register |
| `docs-local/mb-4-ecom-commerce-lifecycles.md` | The rules for every lifecycle, and the lifecycles of products, stock reservations, orders, payments, shipments and disputes; the other records' lifecycles are in their feature folders |

## Folders

| Folder | What the folder holds |
|---|---|
| `docs-local/` | The context documents above |
| `features/` | Mybizz-Ecom's own features and its adaptations of shared features, one folder each (`docstd-feature-organisation` in `project-library-global`) |
| `docs/agents/` | Agent working notes |
| `adr/` | Architecture decision records of mb-4-ecom |
| `pre-project/` | Pre-project documents |
| `ui/` | User interface material |
| `pdlf-outputs/` | One folder per PDLF step, for the reports each step produces |
| `pdlf-temp/` | Temporary PDLF working files |
| `wip/` | Work in progress; git-ignored, never committed |

## Status

The Ecom part and the concept of Mybizz-Ecom are fully scoped. Mybizz-Ecom builds every global feature it uses from its one design in `project-library-global`.
