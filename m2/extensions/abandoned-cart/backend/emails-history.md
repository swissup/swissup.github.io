---
layout: default
title: Abandoned Emails History
description: magento 2 abandoned carts emails history
keywords: magento abandoned carts emails history
category: Abandoned Cart
---

# Abandoned Emails History

Abandoned Carts Emails History grid is located at _Swissup > Abandoned Cart > History_.
It lists every reminder email with its rule, cart, customer email and status.

![Emails History Grid](/images/m2/abandoned-cart/backend/history-grid.webp)

The toolbar has the same **Scope** and **Period** filters as the
[dashboard](../dashboard/#toolbar), plus **All time**.

### Statuses and tabs

 -  **Pending** - email won't be sent until approved
 -  **Approved** - email will be sent on the next cron run
 -  **Sent, no response** - email was sent, the customer didn't act on it yet
 -  **Returned** - customer opened the cart with the link from the email
 -  **Successful** - customer placed an order
 -  **Canceled** - email won't be sent, e.g. the customer unsubscribed

Each status has a tab with the number of emails. **All sent** sums up Sent,
Returned and Successful: its dropdown opens them one by one.

### Actions

 -  **Preview Email** - check how the email looks
 -  **Send Email** - send the email now
 -  Mass actions: **Change status** to Pending, Approved or Canceled, and **Delete**

The history is kept for 180 days, even after Magento deletes the cart.
A deleted cart is shown as a grey id without a link.

##### Next Up

 -  [Abandoned Carts Rules](../abandoned-cart-rules/)
 -  [Back to Admin Interfaces](/m2/extensions/abandoned-cart/backend/)
