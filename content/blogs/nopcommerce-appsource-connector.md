---
date: '2026-12-25T00:00:00+06:00'
draft: false
title: 'My First AppSource App: Connecting nopCommerce with Business Central'
author: "Ajran Hossain"
tags:
  - AL
  - D365BC
  - AppSource
  - nopCommerce
image: /images/blogs/nopcommerce-appsource/header.svg
description: "A look at the nopCommerce connectors for Dynamics 365 Business Central: what syncs, which way it flows, and what the B2B edition adds."
toc: true
---
At Brain Station 23 I worked on connectors between [nopCommerce](https://www.nopcommerce.com/) and Microsoft Dynamics 365 Business Central, published under the nopStation name. It is my first product on AppSource, so I wanted to write down what it does.

## The problem

An online store and an ERP both care about the same things: products, customers, prices, stock and orders. Without a connection between them, someone types each order into Business Central by hand, and the store keeps showing yesterday's stock.

The connector moves that data between the two systems, so each team works where it already works.

## What syncs, and which way

| Data | Direction |
|------|-----------|
| Products, item categories, attributes | Both ways |
| Customers, including guests | Both ways |
| Inventory | Business Central to store |
| Item-level discounts | Business Central to store |
| Sales orders, with line discounts and tax | Store to Business Central |
| Payment transactions | Store to Business Central |

Shipments and tracking (including partial shipments), cancellations, returns and refunds are covered too. Returns and refunds are processed through Business Central credit memos, and payment transactions feed payment journal processing and reconciliation.

## Seeing what happened

A sync you cannot inspect is hard to trust. The connector supports full and incremental synchronization, with staging, history, status tracking and error monitoring, so a failed record can be found and dealt with instead of quietly going missing.

## The nopCommerce side

The [Business Central Connector plugin](https://www.nop-station.com/business-central-connector-plugin-for-nopcommerce) runs inside nopCommerce.

![Scheduled sync from Business Central through staging into nopCommerce, with retries](/images/projects/nopcommerce/plugin.svg)

Once an administrator sets up the connection, it runs scheduled background jobs for products, customers and discounts. Received records go to staging dashboards showing status, attempt count and error message. Failed records are retried up to a configurable limit, then left for manual review.

The plugin page documents the flow from Business Central into nopCommerce, for nopCommerce 4.90.

## The B2B edition

B2B selling is not one customer with one address and one price. A second app, the B2B nopCommerce Connector, builds on the first one and installs it as part of setup.

![B2B account with branches, and quote to order flow](/images/projects/nopcommerce/b2b-connector.svg)

It adds:

- B2B accounts with their users, roles, branches and shipping addresses, managed from Business Central
- Group prices, special prices and B2B discounts
- Warehouse and stock information
- Quotations, and converting an approved quote into a sales order
- Multi-store configuration

## Where to get it

Both apps are free on Microsoft Marketplace and support the Essentials and Premium editions of Business Central:

- [nopCommerce Connector](https://marketplace.microsoft.com/en-us/product/PUBID.brainstation23plc1786702821872%7CAID.nopcommerce_connector_by_nopstation%7CPAPPID.6bc97d71-15ed-4b8b-91a2-05e39b5196a6)
- [B2B nopCommerce Connector](https://marketplace.microsoft.com/en-us/product/PUBID.brainstation23plc1786702821872%7CAID.b2b_nopcommerce_connector_by_nopstation%7CPAPPID.3a5daff3-bb40-4285-b0f6-afd2f53642f1)

Seeing an app with my work in it listed there is a good first. If you run nopCommerce alongside Business Central, give it a try.
