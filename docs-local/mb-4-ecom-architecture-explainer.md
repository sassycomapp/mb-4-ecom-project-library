---
title: "mb-4-ecom-architecture-explainer"
updated: "2026-12-28"
doc-id: "mb-8d1d6cd2"
type: project
tags: ["hosting", "business"]
aliases: ["mb-8d1d6cd2"]
---
# Mybizz-Ecom — Architecture Explainer

This document explains, in plain language, how Mybizz-Ecom is built and why it is built that way. It is written for the developer. The build does not depend on it: the build standard is `mb-4-ecom-architecture-reference.md`.

---

## 1. The Big Picture

Mybizz-Ecom is the Mybizz project for businesses that sell products. Each client receives an online shop and a back office: catalogue, cart, checkout, orders, delivery, returns, customers, discounts and payments. Like every Mybizz project, it is made of five apps: App 1, where Mybizz-Ecom is developed; App 2, `master_template`, which holds all of Mybizz-Ecom's code; App 3, the client app every client instance runs; App 4, each client's own instance; and Mgmt, the management app `mb-5-mgmt`, shared by every project.

Everything Mybizz-Ecom shares with the other projects (website, team and roles, CRM, email, invoicing and payments, accounts, AI, security, design and support) is designed once in `project-library-global`. What is Mybizz-Ecom's own is the Ecom part: the catalogue, cart, checkout, delivery, returns, discounts, gift cards and product feeds.

## 2. Where the Design Comes From

Mybizz-Ecom's structure follows Medusa, a proven open-source commerce platform. Mybizz takes only the structure: the records a shop needs and the steps each record goes through. No Medusa code is used. Mybizz-Ecom is built fresh in Python on Anvil, because Python runs throughout every Mybizz project and Anvil's dependency model is what makes the five-app structure possible.

## 3. One Client, One Instance

Every client's instance is a separate copy with its own database. No two clients ever share a database, so one client's busy day, fault or heavy report cannot slow down or expose another client. Each copy runs in its own container on a Mybizz application server, with its database in Mybizz's managed database service. A shop that is large all year moves to the Enterprise hosting plan: a dedicated server of its own, running the same release image as every other client.

## 4. How a Sale Moves

Every Ecom record (cart, order, payment, shipment, return, dispute) moves through fixed states, set out in `mb-4-ecom-commerce-lifecycles.md` or in the record's feature folder. When a customer goes to payment, the stock is held so the last item is never sold twice; if the payment does not arrive in time, a scheduled task releases the hold. Payments and shipping updates arrive from Stripe and Easyship as messages Mybizz-Ecom answers at once and processes in the background, and each message is processed only once, so a repeated message never charges or ships an order twice.

## 5. The Client's Data

Digital files, raw provider messages and backups are kept in the client's own Cloudflare R2 storage, in a Cloudflare account in the client's own name; product images are held in the client instance. When a client leaves Mybizz, its data is written to that storage, except the product images, whose originals the client already holds, and Mybizz leaves the client's account.

## 6. Watching the Client Instances

Each client instance reports its health and use to Mgmt on a schedule; Mgmt never has to ask. When a client instance's memory runs high, Mgmt gives its container more memory and tells the developer. A client instance that stays near its limits is a candidate for the Enterprise plan.

## 7. What Anvil Does Not Do

Anvil cannot push updates to the browser, so screens that need near-live figures check for changes at intervals. During a sudden rush of shoppers, such as a flash sale, the client instance answers more slowly at the peak rather than failing, because its database connections are capped to protect the other clients on the server.

---

*End of `mb-4-ecom-architecture-explainer`*

## Links

- **Uses:** [[[mb-4-ecom-project-library:docs-local/mb-4-ecom-architecture-reference]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/docs-local/mb-4-ecom-architecture-reference.md) (the build standard); [[[mb-4-ecom-project-library:docs-local/mb-4-ecom-concept]]](C:/dev/dev-mb-4-ecom/mb-4-ecom-project-library/docs-local/mb-4-ecom-concept.md) (the product); [[[default:specifications-global/spec-client-instance-hosting]]](C:/dev/project-library-global/specifications-global/spec-client-instance-hosting.md) (one instance per client).
- **Topics:** hosting; business.
