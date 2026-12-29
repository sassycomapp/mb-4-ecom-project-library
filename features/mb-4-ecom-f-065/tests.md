---
title: "mb-4-ecom-f-065-tests"
updated: "2026-12-28"
doc-id: "mb-be5febf4"
type: test
tags: ["outside services", "testing"]
aliases: ["mb-be5febf4"]
---
# mb-4-ecom-f-065 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-065-AT-01 | Zone "EU" holds FR | Add FR to another zone | `country_in_zone` naming "EU" | 1 | BR |
| f-065-AT-02 | A "Rest of world" zone | Add a second one | `rest_of_world_exists` | 1 | BR |
| f-065-AT-03 | Zones UK and Rest of world, both active | `zone_for("JP")` | Rest of world | 1 | LG |
| f-065-AT-04 | New shop in GB, no zones | Open Settings → Shipping → Zones | Home zone "United Kingdom", active | 2 | LG |
| f-065-AT-05 | The home zone | Delete it | `home_zone` | 2 | BR |
| f-065-AT-06 | Option "Express" in zone UK only | Checkout to FR (zone EU) | Express not offered | 3 | LG |
| f-065-AT-07 | FR in no active zone | Checkout with posting to FR | "We do not deliver to France"; posting disabled | 4 | BR |
| f-065-AT-08 | FR in no zone; a pickup point exists | Choose collection | Checkout continues | 4 | BR |
| f-065-AT-09 | A zone with no active option | Checkout to it | Posting disabled | 4 | BR |
| f-065-AT-10 | A German consumer in zone "Rest of world" | View consumer terms | EU rules apply (f-037, by country) | 5 | IN |
| f-065-AT-11 | Zone deleted with options | Look at the options | Options remain, unassigned | — | DM |

## Links

- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-065/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-065/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-065/specification]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-065/specification.md).
- **Topics:** outside services; testing.
