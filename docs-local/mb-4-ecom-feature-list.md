---
title: "mb-4-ecom-feature-list"
updated: "2026-12-13"
doc-id: "mb-3bf9089c"
---
# Mybizz-Ecom — Feature List

Every feature of the shop: the trade part of `mb-4-ecom`, the part that makes a Mybizz application an online shop. Feature numbers come from the suite feature register (`project-library-global/project-suite-scope/mybizz-feature-register.md`): `G-nn` is a feature shared with another Mybizz application and designed once; `SHOP-nn` belongs to Mybizz-Ecom alone. The same numbers are used by `authoritative-schema.md` and `mb-4-ecom-commerce-lifecycles.md`.

**Part:** trade. Everything else a client of `mb-4-ecom` receives (website, team and roles, CRM, email, marketing, invoicing and payments, accounts, AI and voice, customer portal, dashboard, data ownership, security, design and support) is the common part of every Mybizz application, designed once in `project-library-global` for every Mybizz application.

**Model.** The shop's domain and workflows follow Medusa (`medusajs.com`, v2.22.1), a proven open-source commerce platform. Mybizz takes the commerce structure that suits small and growing businesses and builds that structure fresh in Python on Anvil, under the common aspects of every Mybizz application.

---

## Parties

Every document of the shop names the parties by these terms only.

| Party | Who |
|---|---|
| Mybizz | The business that provides the shop application to clients |
| Client | The business that subscribes to Mybizz and runs the shop |
| Team member | A person who works for the client and signs in to the client's application; the Owner and the Managers are team members |
| Customer | A person or a business that buys from the client's shop. A private customer buys as a private person (a consumer, in law); a business customer buys for a business |
| Provider | An outside service the client connects with the client's own account: the payment provider Stripe, the tax provider Stripe Tax, and the shipping provider Easyship |

---

## Products

- **G-38 Catalogue** (selling module, shared with Mybizz-Subs and Mybizz-CS): physical and digital products, each with up to three options (such as Size and Colour) and a variant for each combination, with the variant's own SKU, barcode, price, weight, images and stock. Products sit in a category tree and in hand-picked collections, carry tags, and are draft, published or archived. Each product has a web address and search-engine title and description. Products import and export by CSV.
- **ECOM-01 Pricing and price lists:** a base price per variant, with an optional compare-at price shown struck through. Price lists set timed sale prices, or special prices for one CRM segment such as wholesale business customers, with optional bulk prices from a minimum quantity. The customer always gets the lowest price that applies.
- **G-39 Stock** (selling module, shared with Mybizz-Subs and Mybizz-CS): stock counted per variant at each location (shop, store room, warehouse). Stock is held for a customer during payment, so the last item is never sold twice. Backorders are allowed per variant. A low-stock alert goes to the Owner and Managers. Every stock change has a reason and a history: goods received, shipped, returned, written off, counted or moved between locations.

## Buying

- **ECOM-02 Cart:** a cart that follows a signed-in customer across devices, with prices, discounts, delivery and tax worked out on the server at every change. An abandoned cart with an email address triggers one recovery email, through the common email sequences, with a link that restores the cart.
- **ECOM-03 Checkout:** one page: email, delivery address, private or business customer, delivery option with live courier prices, discount code, order summary, acceptance of the Terms, Privacy, Returns and Delivery policies, and payment through the client's own Stripe account, or Pay on invoice for a business customer the client has allowed to pay on invoice terms (G-32), with gift cards accepted as part or full payment. Guest checkout can be switched on or off. Card details never touch Mybizz. Every customer becomes, or is matched to, a contact in the CRM.
- **ECOM-04 Storefront:** shop home with featured products, category and collection pages with filters (price, option values, tags) and sorting, search, product pages with an image gallery and variant picker, cart and checkout. Verified-purchase product reviews, approved by the client before the reviews show, through the common reviews feature. Prices shown in the storefront display currency, with a country selector for customer-region mode.

## After the sale

- **G-40 Orders and counter sales** (selling module, shared with Mybizz-Subs and Mybizz-CS): every order with the order number, customer, lines, totals, payments and history, shown with three clear statuses: the order, the payment and the delivery. Team members create orders for phone and in-person customers and for business customers, paid by a payment link, by a QR code that opens Stripe Checkout on the customer's phone, or by cash or bank transfer to the client's own account. Orders are cancelled, never deleted. Each paid order issues an invoice through the common invoicing feature, so the accounts and tax reports include every sale. The dashboard shows units sold, revenue, returns, views and add-to-cart figures per product.
- **G-41 Collection and digital downloads** (selling module, shared with Mybizz-Subs and Mybizz-CS): collection from the client's own location, and digital products delivered as download links with a download limit and an expiry date.
- **G-42 Shipping** (shared with Mybizz-Subs): Easyship is built in, on the client's own free Easyship account, whose API token the client enters in the Vault. Checkout shows live courier prices for the customer's address; team members buy and print labels from the order; tracking updates arrive automatically, are emailed to the customer and show in the customer portal; prepaid return labels are sent to customers. Royal Mail, Evri, DPD, DHL, UPS, FedEx, Canada Post, USPS and many more are reached this way, in the UK, the EU, the USA and Canada. The client's own courier account links through Easyship, or a team member types the carrier and tracking number by hand. Orders ship in one parcel or several, and packing slips print from the order. Without Easyship connected, delivery options are flat rates, weight bands or free over a set order value.
- **ECOM-06 Returns and refunds:** customers request a return in the customer portal within the client's return window, with a reason per item. Team members approve the return, receive and inspect the items, return good stock to the shelf, and close the return with a refund or a free replacement. Full and partial refunds go back through the payment provider that took the payment. A private customer's cancellation within the statutory period of the customer's country needs no reason and cannot be refused, and the refund deadline the law sets is tracked and alerted.

## Rules of sale

- **G-33 Tax:** Stripe Tax Basic on the client's own Stripe account works out the correct rate for every address and records every sale and refund for the client's tax returns. Each product has a Stripe tax code. VAT numbers of business customers are accepted, with reverse charge where reverse charge applies. UK and EU private customers see prices including VAT; every other customer sees prices excluding tax, with tax added at checkout. Tax is shown on every order and invoice with the client's tax label and registration number.
- **ECOM-07 Discounts:** codes and automatic discounts: a percentage off, a fixed amount off, free delivery, or buy X get Y. A discount can apply to the whole order or to chosen products, categories or collections, with a minimum order value, a CRM segment, first orders only, start and end dates, a total usage limit and a per-customer limit. Team members choose whether a discount combines with others.
- **ECOM-08 Delivery zones:** the client groups the countries the shop sells to into zones, each zone with the zone's own delivery options. An address outside every active zone cannot check out.
- **G-34 Currency:** the client prices every product once, in the system currency. On the Settings page the client chooses what customers see and pay in: the system currency, one nominated currency, or the currency of the customer's region. Other currencies are converted daily at the official rate, with the client's rounding and margin. Customers are refunded in the currency paid. Each payment enters the client's books at the system-currency amount actually received.

## Selling further

- **ECOM-09 Product feeds:** the shop's products listed on Google Shopping, Facebook, Instagram and TikTok through product feeds, one per channel and target country, rebuilt every hour with prices, stock, images and delivery charges. The client pastes each feed's web address into the channel once. Shoppers who click a product on any channel buy in the client's own shop.
- **ECOM-10 Gift cards:** gift cards sold in the shop in amounts the client sets, emailed to the recipient with a message, and spent at checkout as part or full payment. Team members can issue gift cards and see every gift card's balance and history. Gift card money is paid into the client's own payment provider account, like any sale.

## The law and the website

- **G-37 Consumer protection:** at onboarding the client chooses who the shop sells to (private customers, business customers or both), and the Terms are governed by the client's own country's law. Private customers in each zone receive at least the consumer protections of the customer's own country, from rule sets Mybizz supplies for the UK, the EU, the USA and Canada; the client may be more generous, never less. Digital items carry the customer's waiver of the cancellation period where the law requires the waiver.
- **ECOM-11 Returns Policy and Delivery Policy:** the Clause Builder (G-26) adds a Returns Policy and a Delivery Policy to the legal documents the client writes, linked at checkout and in Stripe's checkout settings. The client writes and accepts responsibility for the client's own policies through the common legal acknowledgement at onboarding; Mybizz never dictates a policy.
- **G-36 Disputes:** Stripe disputes arrive automatically, with the evidence deadline, an alert, and an evidence pack built from the order, the accepted policies and the tracking record.
- **ECOM-12 Website layouts for shops:** the common website (G-27) with layouts and page templates made for shops: shop home, category, collection and product pages.

---

## What the shop uses from the common part

| Common feature | What the shop uses |
|---|---|
| Contacts and CRM (G-16) | Every customer is a contact; orders count towards lifetime value and total transactions; segments limit price lists and discounts |
| Email and sequences (G-18, G-19) | Order confirmation, shipping, return and abandoned-cart emails, sent from the client's own domain |
| Invoicing and payments (G-32) | Stripe, payments and refunds, Credit Notes, the invoice issued for every order, invoice terms (G-32) and overdue reminders |
| Reviews (G-24) | Product reviews, approved by the client |
| Legal documents and consents (G-26) | The Clause Builder, the legal acknowledgement at onboarding, and the record of every acceptance at checkout |
| Customer portal (G-25) | My Orders, order tracking, downloads and return requests |
| Dashboard and reports (G-05) | Shop figures alongside the common revenue and customer figures |
| Files and R2 storage (G-08) | Product images and digital product files |
| Sample data (G-15) | A shop sample set: a catalogue, stock, customers and three months of orders |

---

## Outside the shop part

- **Marketplace selling** (Amazon, eBay, Etsy), **company buying teams** (several people buying on one business customer's account, with spending limits and approvals) and **built-in demand forecasting** are product directions of `mb-4-ecom` (`mb-4-ecom-architecture-reference.md`, section 9).
- **Tax filing.** The shop works out and records tax; the client files the client's own tax returns, or has a filing service or an accountant file the returns.
- **Selling inside other platforms' own checkouts** (TikTok Shop, marketplace checkouts): customers buy in the client's own shop.
- **Subscriptions, memberships and subscription boxes,** which belong to Mybizz-Subs.

---

*End of `mb-4-ecom-feature-list`*
