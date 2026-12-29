---
title: "mb-4-ecom-f-068-specification"
updated: "2026-12-28"
doc-id: "mb-df4600e1"
type: feature
tags: ["personal data and law", "website pages"]
aliases: ["mb-df4600e1"]
---
# mb-4-ecom-f-068 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 The two standard policies (f-068.1)

1. At start-up f-068 calls f-026 `register_standard_policy("returns", "returns_policy", returns_values)` and `register_standard_policy("delivery", "delivery_policy", delivery_values)`; the phrase keys name the policies in the five languages ("Returns Policy", "Delivery Policy"). Settings → Legal pages then lists both among the standard policies the client has not made yet (f-026 specification 1.1 step 1).
2. The suggested clauses of Appendices A and B ship as `clause_library` rows with `policy_key` `returns` or `delivery` and `library_key` `returns_{n}` or `delivery_{n}`, `n` being the clause number. The English texts are below; the French, German, Spanish and Italian texts are translations of them, with the legal terms of each country's own law.
3. The clauses titled for a zone (UK, EU) are picked by the client for the zones it sells to; the editor shows them all.

### 1.2 Filled values (f-068.2)

1. `returns_values()` returns, in the business language:

| Placeholder | Value |
|---|---|
| `{return_window_days}` | f-040 `selling_settings.return_window_days` |
| `{return_postage}` | `return_shipping_paid_by` `business`: "We pay for the return postage, and send a prepaid label where we can."; `customer`: "You pay for the return postage, unless the goods are faulty or not as described." |
| `{cancellation_days}` | The goods cancellation period of the `GB` and `EU` rule sets (f-037 specification 1.1), 14 |
| `{refund_days}` | The refund deadline of the same rule sets, 14 |

2. `delivery_values()` returns `{delivery_table}`: for each active delivery zone (f-065), the home zone first, then by name, and the rest-of-world zone last, the zone name, its countries (or "All other countries" for `rest_of_world`) and each of its active delivery options (f-042) with its name and price in the system currency, "Free" for a price of 0, and "free on orders over {amount}" where `free_over_amount` is set; a `live_rate` option shows "Price shown at checkout".
3. The common placeholders `{business_name}`, `{contact_email}` and `{policy_date}` are filled by f-026.
4. f-026 fills these values when a suggestion is copied, keeps their fingerprint at each publish, and alerts the Owner and Managers when they change (f-026 specification 1.2 step 5; scope rule 4).

### 1.3 Where the policies show

1. f-061 checkout links "Returns Policy" and "Delivery Policy" beside the f-026 acceptance box while each is published (f-061 specification 1.1 step 9); the links are never a box to tick.
2. The public footer links both while published, through f-026 `get_published_policies()`.
3. f-063 applies return postage from the same `return_shipping_paid_by` (f-063 scope rule 7), so the policy and the returns process agree.

## 2. Server functions

f-068 has no server function of its own. Server-only: `returns_values`, `delivery_values` (called by f-026).

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `selling_settings` (f-040) | `returns_values` | Settings → Selling |
| `sales_zones` (f-065), `shipping_options` (f-042) | `delivery_values` | Settings → Shipping |
| `clause_library` (f-026) | Policy editor | Releases only |
| `policies`, `policy_clauses` (f-026) | Editor, footer, checkout | Owner, Manager |

## 4. Integrations

None of its own.

## 5. Security

- The values functions read settings only and return plain text; f-026 escapes every clause at publish.
- Only the Owner and Managers edit and publish the policies (f-026).

## 6. Text and languages

Every suggested clause, policy name and filled value exists in English, French, German, Spanish and Italian; a policy shows in the business language (f-006).

---

## Appendix A — Suggested Returns Policy clauses

The client picks, changes or leaves each one, and is responsible for the published content (f-026 rule 1).

| # | Category | Title |
|---|---|---|
| 1 | About returns | Our returns promise |
| 2 | Your right to cancel | Your right to cancel (UK and EU customers) |
| 3 | Your right to cancel | How to cancel |
| 4 | Your right to cancel | Cancellation form |
| 5 | Sending goods back | Sending the goods back |
| 6 | Sending goods back | Return postage |
| 7 | Refunds | Refunds |
| 8 | Refunds | Goods handled more than needed |
| 9 | Exceptions | Items that cannot be returned |
| 10 | Faulty goods | Faulty goods (UK customers) |
| 11 | Faulty goods | Faulty goods (EU customers) |
| 12 | Faulty goods | Faulty goods (other countries) |
| 13 | Other returns | Returns for any other reason |
| 14 | Other returns | Business customers |
| 15 | About this policy | Changes and contact |

**1. Our returns promise.** {business_name} wants you to be happy with your order. You can ask to return goods within {return_window_days} days of delivery. This policy explains how, and the rights the law gives you, which this policy never reduces.

**2. Your right to cancel (UK and EU customers).** If you live in the United Kingdom or the European Union and buy as a consumer, you may cancel your order within {cancellation_days} days of the day you, or a person you name, receive the goods, without giving a reason. Where an order arrives in several parcels, the period runs from the day the last parcel arrives.

**3. How to cancel.** To cancel, tell us clearly before the period ends: use the Withdraw from contract link at the bottom of every page where it shows, the Return button in My Orders in your account, or email {contact_email}. You may use the cancellation form below, but you do not have to. We confirm your cancellation by email at once.

**4. Cancellation form.** To {business_name}, {contact_email}: I hereby give notice that I cancel my contract of sale of the following goods: [goods]. Ordered on [date] / received on [date]. Name: [name]. Address: [address]. Date: [date].

**5. Sending the goods back.** Please send the goods back within 14 days of telling us you are cancelling, to the address we give you in our confirmation. Keep the proof of posting. Pack the goods carefully; they are your responsibility on the way back.

**6. Return postage.** {return_postage}

**7. Refunds.** When you cancel, we refund what you paid for the goods, and the cost of standard delivery when you return the whole order, within {refund_days} days of receiving the goods back or your proof of posting, whichever comes first. We refund through the payment you used, in the currency you paid in; any part paid by gift card goes back to the gift card. We never charge a fee for a refund.

**8. Goods handled more than needed.** You may handle the goods as you would in a shop, to see what they are and how they work. If they come back used beyond that, we may reduce the refund by the loss in value. We tell you the amount and the reason.

**9. Items that cannot be returned.** The right to cancel does not apply to goods made to your own specification, to sealed goods that are unsealed and cannot be returned for health or hygiene reasons, or to digital items you asked to access at once, knowing you then lose the right to cancel. Your rights for faulty goods still apply.

**10. Faulty goods (UK customers).** Goods must be as described, of satisfactory quality and fit for purpose. If they are not, you can reject them for a full refund within 30 days of delivery. After that, you can ask for a repair or a replacement, free of charge, and if that fails, a price reduction or a refund. A fault that appears within 6 months of delivery is taken to have been there at delivery, unless we show otherwise. You can make a claim up to 6 years after delivery. We pay the cost of returning faulty goods and refund the delivery charge you paid.

**11. Faulty goods (EU customers).** Goods must match the contract. If they do not, you are entitled to a repair or a replacement, free of charge, and if that is not possible or fails, a price reduction or a refund. A fault that appears within 1 year of delivery is taken to have been there at delivery, unless we show otherwise. Our responsibility lasts at least 2 years from delivery, longer where your country's law provides. We pay the cost of returning faulty goods.

**12. Faulty goods (other countries).** If goods arrive faulty or not as described, contact us within {return_window_days} days of delivery and we repair, replace or refund them, under the law of your country, which this policy never reduces.

**13. Returns for any other reason.** Outside the rights above, you may ask to return goods within {return_window_days} days of delivery, unused and in their original packaging. We tell you whether we accept the return and, once the goods are back, refund the goods. {return_postage}

**14. Business customers.** If you buy for your business, the right to cancel does not apply. Returns for any other reason and faulty goods are handled as this policy and our Terms and Conditions set out.

**15. Changes and contact.** We may update this policy; the version in force when you ordered applies to your order. Questions: {contact_email}. Last updated: {policy_date}.

## Appendix B — Suggested Delivery Policy clauses

| # | Category | Title |
|---|---|---|
| 1 | Where we deliver | Where we deliver and what it costs |
| 2 | Delivery times | Delivery times |
| 3 | Delivery times | Late delivery (UK customers) |
| 4 | Delivery times | Late delivery (EU customers) |
| 5 | Your parcel | Tracking |
| 6 | Your parcel | Customs and import charges |
| 7 | Your parcel | Lost parcels |
| 8 | Your parcel | Damaged parcels |
| 9 | Your parcel | Collection |
| 10 | About this policy | Changes and contact |

**1. Where we deliver and what it costs.** We deliver to the following places, with these delivery options and prices: {delivery_table}. The options and prices for your address are shown at checkout before you pay.

**2. Delivery times.** We send your order once payment is received. The times shown with each delivery option are estimates from dispatch. Unless we agree another time with you, we deliver within 30 days of your order.

**3. Late delivery (UK customers).** If we do not deliver within 30 days, or by a date we agreed and you told us was essential, you may cancel the order and we refund everything you paid for it.

**4. Late delivery (EU customers).** If we do not deliver within 30 days or by the date we agreed, you may set us a further reasonable period; if we still do not deliver, you may cancel the order and we refund everything you paid for it. Where the date was essential and you told us so, you may cancel at once.

**5. Tracking.** When your parcel leaves, we email you the carrier and, where the service offers it, a tracking link. My Orders in your account shows each parcel's status.

**6. Customs and import charges.** Orders sent to another customs territory may be charged import duty, tax or a handling fee by the destination country, payable by the recipient unless the checkout shows them as included.

**7. Lost parcels.** Your order is our responsibility until you, or a person you name, receive it. If it does not arrive, contact us at {contact_email}: we look into it with the carrier and then send the items again or refund them, with the delivery charge, as you prefer.

**8. Damaged parcels.** If a parcel arrives damaged, keep the packaging and tell us through My Orders or at {contact_email}, with photos if you can. Damaged goods are handled as faulty goods under our Returns Policy, at our cost.

**9. Collection.** Where a collection point is offered at checkout, we email you when your order is ready. Please bring the order number. We keep orders for collection for the time stated in that email.

**10. Changes and contact.** We may update this policy; the version in force when you ordered applies to your order. Questions: {contact_email}. Last updated: {policy_date}.

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles); [[[default:specifications-global/spec-translation]]](C:/dev/project-library-global/specifications-global/spec-translation.md) (texts in five languages).
- **Uses:** [[[default:shared-features/shared-f-006/specification]]](C:/dev/project-library-global/shared-features/shared-f-006/specification.md) (languages); [[[default:shared-features/shared-f-026/scope]]](C:/dev/project-library-global/shared-features/shared-f-026/scope.md); [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md); [[[default:shared-features/shared-f-037/scope]]](C:/dev/project-library-global/shared-features/shared-f-037/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-065/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-065/scope.md); [[[default:shared-features/shared-f-042/scope]]](C:/dev/project-library-global/shared-features/shared-f-042/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-061/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-061/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-063/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-063/scope.md).
- **Built from:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-068/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-068/scope.md); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-068/mb-4-ecom-f-068-schema]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-068/mb-4-ecom-f-068-schema.md).
- **Tested by:** [[[mb-4-ecom-project-library:features/mb-4-ecom-f-068/tests]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-068/tests.md).
- **Topics:** personal data and law; website pages.
