---
title: "mb-4-ecom-f-068-schema"
updated: "2026-12-28"
doc-id: "mb-b78a9961"
type: feature
tags: ["database", "personal data and law"]
aliases: ["mb-b78a9961"]
---
# mb-4-ecom-f-068 — Schema

f-068 owns no table. The Returns Policy and the Delivery Policy are the client's `policies` rows with `policy_key` `returns` and `delivery`, their clauses `policy_clauses` rows, and Mybizz-Ecom's suggestions `clause_library` rows with those keys, all owned by [[[default:shared-features/shared-f-026/shared-f-026-schema]]](C:/dev/project-library-global/shared-features/shared-f-026/shared-f-026-schema.md). The filled values are read from f-040 `selling_settings`, f-065 `sales_zones` and f-042 `shipping_options`.

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code); [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-065/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-065/scope.md); [[[default:shared-features/shared-f-042/scope]]](C:/dev/project-library-global/shared-features/shared-f-042/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-068/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-068/scope.md).
- **Topics:** database; personal data and law.
