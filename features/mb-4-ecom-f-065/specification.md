---
title: "mb-4-ecom-f-065-specification"
updated: "2026-12-28"
doc-id: "mb-5e05d3b6"
type: feature
tags: ["outside services", "business"]
aliases: ["mb-5e05d3b6"]
---
# mb-4-ecom-f-065 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 Zones (f-065.1)

1. When no zone exists (the shop's first run after onboarding), f-065 creates the home zone from `business_profile.country` (f-004): `name` the business country's name, `country_codes` that country, `is_home` true, `is_active` true.
2. Settings → Shipping → Zones lists zones with their countries and options. `save_zone` checks the codes against ISO 3166-1 alpha-2, refuses a country already in another zone (`country_in_zone`, naming the zone) and a second "Rest of world" zone (`rest_of_world_exists`). A "Rest of world" zone has `rest_of_world` true and no `country_codes`.
3. `delete_zone` is refused for the home zone (`home_zone`); otherwise the zone and its option assignments are removed, and the options stay.
4. `zone_for(country)`: the active zone whose `country_codes` hold the country, else the active "Rest of world" zone, else none.

### 1.2 Delivery by zone (f-065.2)

1. A zone's options are its `shipping_option_ids`, chosen on the zone and shown on each option as the zones it serves.
2. f-065 registers with f-042 `register_option_filter(fn, chooser)` (f-042 specification 1.4 step 1): `fn(option, country)` is true when the option is in `zone_for(country)`'s options, so `delivery_choices` offers only those; the option screen shows the zones in place of `countries`.
3. f-061 calls `zone_for` for the shipping country: none, or a zone with no active option, shows "We do not deliver to {country}" and disables posting (f-061 specification 1.1 step 4).
4. A `free_shipping` discount names zones (f-064 `zone_ids`); f-064 reads `zone_for`.

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `list_zones` | Team members | — | Zones | — |
| `save_zone`, `delete_zone` | Owner, Manager | Zone | Zone | `invalid`, `country_in_zone`, `rest_of_world_exists`, `home_zone` |

Server-only: `zone_for`, the f-042 option filter.

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `sales_zones` | Checkout (f-061), delivery choices (f-042), discounts (f-064) | This feature |
| `shipping_options` (f-042) | Zone screen | f-042 |

## 4. Integrations

None of its own.

## 5. Security

- Zones are worked out on the server from the shipping country at every checkout change and again at Pay (f-061).

## 6. Text and languages

Zone names as the client writes them; country names in the reader's language (f-006).

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles); [[[default:specifications-global/spec-translation]]](C:/dev/project-library-global/specifications-global/spec-translation.md) (texts in five languages).
- **Uses:** [[[default:shared-features/shared-f-006/specification]]](C:/dev/project-library-global/shared-features/shared-f-006/specification.md) (languages); [[[default:shared-features/shared-f-004/scope]]](C:/dev/project-library-global/shared-features/shared-f-004/scope.md); [[[default:shared-features/shared-f-042/scope]]](C:/dev/project-library-global/shared-features/shared-f-042/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-061/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-061/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-064/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-064/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-065/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-065/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-065/mb-4-ecom-f-065-schema]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-065/mb-4-ecom-f-065-schema.md).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-065/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-065/tests.md).
- **Topics:** outside services; business.
