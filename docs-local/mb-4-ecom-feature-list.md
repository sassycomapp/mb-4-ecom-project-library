---
title: "mb-4-ecom-feature-list"
updated: "2026-12-28"
doc-id: "mb-3bf9089c"
type: project
tags: ["business"]
aliases: ["mb-3bf9089c"]
---
# Mybizz-Ecom — Feature List

Every feature of Mybizz-Ecom: the trade part of `mb-4-ecom`, the part that makes a Mybizz application an online shop. Feature numbers are those of the suite feature register, `project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md`, which leads the build to each feature's folder.

**Part:** trade. Everything else a client of `mb-4-ecom` receives (website, team and roles, CRM, email, marketing, invoicing and payments, accounts, AI and voice, the front desk, customer portal, dashboard, data ownership, security, design and support) is the common part of every Mybizz application, designed once in `project-library-global` for every Mybizz application.

Mybizz-Ecom's own features, f-059 to f-069, are scoped in their feature folders, `features/mb-4-ecom-f-nnn/scope.md`; this list holds how Mybizz-Ecom uses the shared features. The parties are named in `mb-4-ecom-architecture-reference.md`.

**Model.** Mybizz-Ecom's domain and workflows follow Medusa (`medusajs.com`, v2.22.1), a proven open-source commerce platform. Mybizz takes the commerce structure that suits small and growing businesses and builds that structure fresh in Python on Anvil, under the common aspects of every Mybizz application.

---

## Products

- **f-038 Catalogue** (global selling module): physical and digital products, each with up to three options (such as Size and Colour) and a variant for each combination, with the variant's own SKU, barcode, price, weight, images and stock. Products sit in a category tree and in hand-picked collections, carry tags, and are draft, published or archived. Each product has a web address and search-engine title and description. Products import and export by CSV.
- **f-039 Stock** (global selling module): stock counted per variant at each location (shop, store room, warehouse). Stock is held for a customer during payment, so the last item is never sold twice. Backorders are allowed per variant. A low-stock alert goes to the Owner and Managers. Every stock change has a reason and a history: goods received, shipped, returned, written off, counted or moved between locations.

## After the sale

- **f-040 Orders and counter sales** (global selling module): every order with the order number, customer, lines, totals, payments and history, shown with three clear statuses: the order, the payment and the delivery. Team members create orders for phone and in-person customers and for business customers, paid by a payment link, by a QR code that opens Stripe Checkout on the customer's phone, or by cash or bank transfer to the client's own account. Orders are cancelled, never deleted. Each paid order issues an invoice through the common invoicing feature, so the accounts and tax reports include every sale. The dashboard shows units sold, revenue, returns, views and add-to-cart figures per product.
- **f-041 Collection and digital downloads** (global selling module): collection from the client's own location, and digital products delivered as download links with a download limit and an expiry date.
- **f-042 Shipping** (global): Easyship is built in, on the client's own free Easyship account, whose API token the client enters in the Vault. Checkout shows live courier prices for the customer's address; team members buy and print labels from the order; the customer is emailed the tracking link, and tracking updates arrive automatically and show in the customer portal; prepaid return labels are sent to customers. Royal Mail, Evri, DPD, DHL, UPS, FedEx, Canada Post, USPS and many more are reached this way, in the UK, the EU, the USA and Canada. The client's own courier account links through Easyship, or a team member types the carrier and tracking number by hand. Orders ship in one parcel or several, and packing slips print from the order. Without Easyship connected, delivery options are flat rates, weight bands or free over a set order value.

## Rules of sale

- **f-033 Tax:** Stripe Tax Basic on the client's own Stripe account works out the correct rate for every address and records every sale and refund for the client's tax returns. Each product has a Stripe tax code. VAT numbers of business customers are accepted, with reverse charge where reverse charge applies. UK and EU private customers see prices including VAT; every other customer sees prices excluding tax, with tax added at checkout. Tax is shown on every order and invoice with the client's tax label and registration number.
- **f-034 Currency:** the client prices every product once, in the system currency. On the Settings page the client chooses what customers see and pay in: the system currency, one nominated currency, or the currency of the customer's region. Other currencies are converted daily at the official rate, with the client's rounding and margin. Customers are refunded in the currency paid. Each payment enters the client's books at the system-currency amount actually received.

## The law and the website

- **f-037 Consumer protection:** at onboarding the client chooses who the shop sells to (private customers, business customers or both), and the Terms are governed by the client's own country's law. Private customers in each zone receive at least the consumer protections of the customer's own country, from rule sets Mybizz supplies for the UK, the EU, the USA and Canada; the client may be more generous, never less. Digital items carry the customer's waiver of the cancellation period where the law requires the waiver.
- **f-036 Disputes:** Stripe disputes arrive automatically, with the evidence deadline, an alert, and an evidence pack built from the order, the accepted policies and the tracking record.

---

## What Mybizz-Ecom uses from the common part

| Common feature | What Mybizz-Ecom uses |
|---|---|
| Contacts and CRM (f-016) | Every customer is a contact; orders count towards lifetime value and total transactions; segments limit price lists and discounts |
| Email and sequences (f-018, f-019) | Order confirmation, shipping, return and abandoned-cart emails, sent from the client's own domain; Owners and Managers can change the wording of the automatic emails |
| Invoicing and payments (f-032) | Stripe, payments and refunds, Credit Notes, the invoice issued for every order, invoice terms (f-032) and overdue reminders |
| Reviews (f-024) | Product reviews, approved by the client |
| Legal documents and consents (f-026) | The Clause Builder, the legal acknowledgement at onboarding, and the record of every acceptance at checkout |
| Customer portal (f-025) | My Orders, order tracking, downloads and return requests |
| Front desk (f-043 to f-049) | Every enquiry from email, the website form, webchat with voice, WhatsApp and SMS in one place, with a reply drafted from approved knowledge and approved by the team before sending unless the client chooses otherwise |
| Dashboard and reports (f-005) | Sales figures alongside the common revenue and customer figures |
| Files and R2 storage (f-008, f-029) | Digital product files in the client's R2 storage; product images in the media library (f-029) |
| Sample data (f-015) | One sample business per trade group (decision 29): a physical goods shop, a digital goods shop and a trade supplier, each with a catalogue, stock, customers and three months of orders; the demo app uses the physical goods shop |

---

*End of `mb-4-ecom-feature-list`*

## Links

- **Uses:** [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md) (feature numbers); [[[mb-4-ecom-project-library:docs-local/mb-4-ecom-concept]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/docs-local/mb-4-ecom-concept.md) (the product); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-059/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-059/scope.md) (price lists); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-060/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-060/scope.md) (cart); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-061/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-061/scope.md) (checkout); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-062/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-062/scope.md) (storefront); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-063/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-063/scope.md) (returns); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-064/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-064/scope.md) (discounts); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-065/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-065/scope.md) (delivery zones); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-066/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-066/scope.md) (product feeds); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-067/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-067/scope.md) (gift cards); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-068/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-068/scope.md) (policies); [[[mb-4-ecom-project-library:features/mb-4-ecom-f-069/scope]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/features/mb-4-ecom-f-069/scope.md) (shop layouts).
- **Topics:** business.
