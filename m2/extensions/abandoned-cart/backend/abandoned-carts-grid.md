---
layout: default
title: Abandoned Carts Grid
description: magento 2 abandoned carts grid
keywords: magento abandoned carts grid
category: Abandoned Cart
---

# Abandoned Carts Grid

Abandoned Carts grid is located at _Swissup > Abandoned Cart > Abandoned Carts_.
It lists the abandoned carts of registered customers and guests, the same carts
the [dashboard](../dashboard/) counts, ordered ones included.

[![Abandoned Carts Grid](/images/m2/abandoned-cart/backend/carts-grid.webp)](/images/m2/abandoned-cart/backend/carts-grid.webp)

The toolbar has the same **Scope** and **Period** filters as the
[dashboard](../dashboard/#toolbar), plus **All time**.

### Tabs

The tabs filter the carts by reminder status and show how many carts each has:

Tab | Carts
----|------
All | All abandoned carts
Recoverable | Carts that can still be recovered. Its dropdown splits them into: Not emailed yet, In queue, Emailed no response and Returned not ordered
Recovered | Carts ordered after a reminder
Ordered without reminder | Carts ordered before any reminder was sent

The **Reminder Status** column shows the status of every cart. If a cart belongs
to a registered customer, the **Customer** column links to the customer account.
**Subtotal** is shown in the currency of the cart.

The **Guest Carts Without Email** tile of the dashboard opens the list of guest
carts that can't be reminded, because the guest left no email.

### Cart view

Click **Details** to open the cart. It shows the cart items, the reminders sent
for the cart with their status and email preview, and the order placed from it.

![Abandoned Cart View](/images/m2/abandoned-cart/backend/cart-view.webp)

##### Next Up

 -  [Emails History](../emails-history/)
 -  [Back to Admin Interfaces](/m2/extensions/abandoned-cart/backend/)
