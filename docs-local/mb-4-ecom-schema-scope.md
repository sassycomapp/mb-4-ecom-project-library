---
title: "mb-4-ecom-schema-scope"
updated: "2026-12-11"
doc-id: "mb-d26e12e6"
---
# Mybizz-Shop — Schema Scope

The schema of every Mybizz application is held once, in [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) in `project-library-global`. This document records which of its tables and columns Mybizz-Shop applies. The selection follows the features Mybizz-Shop takes from the suite feature register (`project-library-global/project-suite-scope/mybizz-feature-register.md`).

**Tables applied:** 99

A table with listed columns applies only those columns; every other table is applied with all of its columns.

| Group | Table | Columns applied |
|---|---|---|
| Core and Configuration | `activity_log` | All columns |
| Core and Configuration | `business_profile` | `business_name`, `description`, `tagline`, `logo`, `business_logo`, `contact_email`, `phone`, `website_url`, `address_line_1`, `address_line_2`, `city`, `country`, `postal_code`, `timezone`, `system_currency`, `app_language`, `trade`, `entity_type`, `social_facebook`, `social_instagram`, `social_x`, `social_linkedin`, `accreditations`, `google_maps_embed_url`, `home_video_url`, `home_video_type`, `palette`, `palette_updated_at`, `homepage_template`, `blog_list_view`, `enable_comments`, `tax_country`, `home_tax_registered`, `rate_source`, `rate_timing`, `storefront_currency_mode`, `storefront_currency`, `storefront_rounding`, `storefront_margin_percent`, `tax_label`, `tax_registration_number`, `default_payment_terms_days`, `onboarding_status`, `onboarding_completed`, `onboarding_completed_at`, `legal_compliance_enabled`, `referral_banner_in_emails`, `referral_badge_on`, `referral_popup_on`, `legal_compliance_enabled_at`, `legal_ack_accepted`, `legal_ack_accepted_at`, `data_governance_ack_accepted`, `data_governance_ack_accepted_at`, `created_at`, `updated_at`, `metadata` |
| Core and Configuration | `config` | `key`, `value`, `category`, `created_at`, `updated_at`, `updated_by`, `marketing_enabled`, `blog_enabled`, `home_config`, `invoice_sequence`, `quote_sequence`, `order_sequence`, `r2_bucket`, `app5_endpoint`, `ses`, `demo_mode`, `legal_versions` |
| Core and Configuration | `email_config` | All columns |
| Core and Configuration | `files` | All columns |
| Core and Configuration | `payment_config` | All columns |
| Core and Configuration | `rate_limits` | All columns |
| Core and Configuration | `sample_rows` | All columns |
| Core and Configuration | `theme_config` | All columns |
| Core and Configuration | `users` | `email`, `enabled`, `password_hash`, `n_password_failures`, `confirmed_email`, `email_confirmation_key`, `signed_up`, `last_login`, `remembered_logins`, `mfa`, `full_name`, `phone`, `role`, `account_status`, `photo`, `contact_id`, `permissions`, `preferences`, `is_demo_visitor`, `language`, `tooltips_on`, `created_at`, `updated_at`, `metadata` |
| Core and Configuration | `vault` | All columns |
| Core and Configuration | `ai_usage` | All columns |
| Finance | `invoice` | All columns |
| Finance | `invoice_items` | All columns |
| Finance | `credit_notes` | All columns |
| Finance | `credit_note_items` | All columns |
| Finance | `payments` | All columns |
| Finance | `exchange_rates` | All columns |
| Finance | `financial_audit_log` | All columns |
| Finance | `expenses` | All columns |
| Finance | `expense_categories` | All columns |
| CRM and Marketing | `contacts` | `contact_id`, `first_name`, `last_name`, `email`, `phone`, `company_id`, `address`, `status`, `lifecycle_stage`, `source`, `tags`, `total_spent`, `total_transactions`, `average_order_value`, `last_contact_date`, `email_opt_out`, `internal_notes`, `pay_on_invoice_allowed`, `payment_terms_days`, `preferences`, `date_added`, `created_at`, `updated_at`, `metadata` |
| CRM and Marketing | `contact_counter` | All columns |
| CRM and Marketing | `contact_events` | All columns |
| CRM and Marketing | `contact_submissions` | All columns |
| CRM and Marketing | `segments` | All columns |
| CRM and Marketing | `tasks` | All columns |
| CRM and Marketing | `leads` | `lead_id`, `email`, `name`, `phone`, `source`, `landing_page_id`, `capture_id`, `converted_to_contact_id`, `status`, `captured_at`, `stage`, `summary`, `assigned_to_id`, `next_action`, `next_action_at`, `created_at`, `updated_at`, `metadata` |
| CRM and Marketing | `lead_captures` | All columns |
| CRM and Marketing | `email_campaigns` | All columns |
| CRM and Marketing | `contact_campaigns` | All columns |
| CRM and Marketing | `automation_rules` | All columns |
| CRM and Marketing | `automation_runs` | All columns |
| Sales | `companies` | All columns |
| Sales | `deals` | All columns |
| Sales | `quotes` | All columns |
| Sales | `quote_items` | All columns |
| Email and Webhooks | `email_templates` | All columns |
| Email and Webhooks | `email_log` | All columns |
| Email and Webhooks | `webhook_log` | All columns |
| Email and Webhooks | `email_addresses` | All columns |
| Email and Webhooks | `email_messages` | All columns |
| Email and Webhooks | `email_suppressions` | All columns |
| Content and Policy | `blog_categories` | All columns |
| Content and Policy | `blog_posts` | All columns |
| Content and Policy | `blog_comments` | All columns |
| Content and Policy | `landing_pages` | All columns |
| Content and Policy | `pages` | All columns |
| Content and Policy | `privacy_policy` | All columns |
| Content and Policy | `t_and_c` | All columns |
| Content and Policy | `cookie_policy` | All columns |
| Content and Policy | `consents` | All columns |
| Reviews | `reviews` | All columns |
| Reviews | `testimonials` | All columns |
| Summary and Health | `daily_summary` | `date`, `total_revenue`, `new_contacts`, `created_at`, `updated_at` |
| Summary and Health | `campaign_metrics` | All columns |
| Summary and Health | `health_log` | All columns |
| Summary and Health | `error_log` | All columns |
| Summary and Health | `plan_summary` | All columns |
| Notifications | `notifications` | All columns |
| Notifications | `user_preferences` | All columns |
| Notifications | `delivery_logs` | All columns |
| Shop Settings | `shop_settings` | All columns |
| Shop Settings | `shop_counters` | All columns |
| Shop Settings | `product_feeds` | All columns |
| Shop Settings | `courier_connections` | All columns |
| Catalogue | `products` | All columns |
| Catalogue | `product_options` | All columns |
| Catalogue | `product_option_values` | All columns |
| Catalogue | `product_variants` | All columns |
| Catalogue | `product_images` | All columns |
| Catalogue | `product_categories` | All columns |
| Catalogue | `product_collections` | All columns |
| Pricing | `price_lists` | All columns |
| Pricing | `price_list_prices` | All columns |
| Stock | `stock_locations` | All columns |
| Stock | `stock_levels` | All columns |
| Stock | `stock_reservations` | All columns |
| Stock | `stock_movements` | All columns |
| Zones, Tax and Delivery | `sales_zones` | All columns |
| Zones, Tax and Delivery | `consumer_rule_sets` | All columns |
| Zones, Tax and Delivery | `shipping_options` | All columns |
| Cart | `carts` | All columns |
| Cart | `cart_items` | All columns |
| Orders | `shop_orders` | All columns |
| Orders | `order_items` | All columns |
| Orders | `order_disputes` | All columns |
| Shipments | `shipments` | All columns |
| Shipments | `shipment_items` | All columns |
| Returns | `returns` | All columns |
| Returns | `return_items` | All columns |
| Discounts | `discounts` | All columns |
| Discounts | `discount_redemptions` | All columns |
| Gift Cards | `gift_cards` | All columns |
| Gift Cards | `gift_card_transactions` | All columns |
| Reviews and Performance | `product_reviews` | All columns |
| Reviews and Performance | `product_performance` | All columns |
| Shop Policies | `returns_policy` | All columns |
| Shop Policies | `delivery_policy` | All columns |

---

*End of `mb-4-ecom-schema-scope`*
