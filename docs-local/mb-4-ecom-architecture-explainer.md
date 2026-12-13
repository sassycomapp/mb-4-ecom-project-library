---
title: "mb-4-ecom-architecture-explainer"
updated: "2026-12-13"
doc-id: "mb-8d1d6cd2"
---
# Mybizz-Shop — Architecture Explainer

This document explains, in plain language, how Mybizz-Shop is built and why it is built that way. It is written for the developer. The build does not depend on it: the build standard is `mb-4-ecom-architecture-reference.md`.

---

## 1. The Big Picture

Mybizz-Shop is the Mybizz project for businesses that sell products. Each client receives an online shop and a back office: catalogue, cart, checkout, orders, delivery, returns, customers, discounts and payments. Like every Mybizz project, it is made of five apps: App 1, where the shop is developed; App 2, `master_template`, which holds all the shop's code; App 3, the client app every client instance runs; App 4, each client's own instance; and App 5, the management app `mb-5-mgmt`, shared by every project.

Everything Mybizz-Shop shares with the other projects (website, team and roles, CRM, email, invoicing and payments, accounts, AI, security, design and support) is designed once in `project-library-global`. What is Mybizz-Shop's own is the shop: the catalogue, cart, checkout, delivery, returns, discounts, gift cards and product feeds.

## 2. Where the Design Comes From

The shop's structure follows Medusa, a proven open-source commerce platform. Mybizz takes only the structure: the records a shop needs and the steps each record goes through. No Medusa code is used. The shop is built fresh in Python on Anvil, because Python runs throughout every Mybizz project and Anvil's dependency model is what makes the five-app structure possible.

## 3. One Client, One Shop

Every client's shop is a separate copy with its own database. No two clients ever share a database, so one shop's busy day, fault or heavy report cannot slow down or expose another shop. Each copy runs in its own container on a Mybizz application server, with its database in Mybizz's managed database service. A shop that is large all year moves to the Enterprise hosting plan: a dedicated server of its own, running the same release image as every other client.

## 4. How a Sale Moves

Every shop record (cart, order, payment, shipment, return, dispute) moves through fixed states, set out in `mb-4-ecom-commerce-lifecycles.md`. When a customer goes to payment, the stock is held so the last item is never sold twice; if the payment does not arrive in time, a scheduled task releases the hold. Payments and shipping updates arrive from Stripe and Easyship as messages the shop answers at once and processes in the background, and each message is processed only once, so a repeated message never charges or ships an order twice.

## 5. The Client's Data

Product images, digital files, raw provider messages and backups are kept in the client's own Cloudflare R2 storage, in a Cloudflare account set up for that client. When a client leaves Mybizz, all its data is written there and the account is handed to the client.

## 6. Watching the Shops

Each shop reports its health and use to App 5 on a schedule; App 5 never has to ask. When a shop's memory runs high, App 5 gives its container more memory and tells the developer. A shop that stays near its limits is a candidate for the Enterprise plan.

## 7. What Anvil Does Not Do

Anvil cannot push updates to the browser, so screens that need near-live figures check for changes at intervals. During a sudden rush of shoppers, such as a flash sale, the shop answers more slowly at the peak rather than failing, because its database connections are capped to protect the other clients on the server.

---

*End of `mb-4-ecom-architecture-explainer`*
