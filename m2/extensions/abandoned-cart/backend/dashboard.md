---
layout: default
title: Revenue Recovery Dashboard
description: Magento 2 abandoned cart dashboard with recovered revenue, recovery rate and reminder performance
keywords: magento 2 abandoned cart dashboard, abandoned cart recovery rate, recovered revenue report
category: Abandoned Cart
---

# Revenue Recovery Dashboard

The dashboard shows how much revenue your abandoned cart reminders bring back
and where more can be recovered. Open it at _Swissup > Abandoned Cart > Dashboard_.

![Revenue Recovery Dashboard](/images/m2/abandoned-cart/backend/dashboard.webp)

### Toolbar

The toolbar is shown on all module pages:

 -  **Dashboard**, **Abandoned Carts**, **History** and **Rules** tabs switch
    between the module pages.
 -  **Scope** limits the figures to a website or store view. With several
    websites, values are converted to one currency.
 -  **Period**: Today, Last 7 days, Last 30 days or Last 90 days. The grids
    also offer All time. The chosen scope and period are kept for the next visit.
 -  **Configuration** opens the module settings.

The notice above the tiles shows how many abandoned carts can still be recovered
and their total value.

### Key figures

Each tile compares the period with the previous one and opens the grid with the
records it counts.

Tile | Description
-----|------------
Abandoned Carts | Carts abandoned in the period
Recoverable Value | Value of the carts that can still be recovered, and the average cart value
Recovered Orders | Orders placed after a reminder email
Recovered Revenue | Revenue of the recovered orders
Recovery Rate | Share of abandoned carts recovered by reminders
Emails Sent | Reminder emails sent, and the number of carts they were sent to
Guest Carts Without Email | Guest carts that can't be reminded, because the guest left no email
Coupon Usage | Share of recovered orders placed with a reminder coupon

### Charts

 -  **Cart Outcomes**: what happened to the abandoned carts. Recovered by
    reminder, ordered without reminder, returned but not ordered yet,
    emailed with no response, not emailed yet.
 -  **Recovered Revenue Over Time**, by reminder rule.
 -  **Emails and Orders**: reminder emails sent and orders they brought, by date.

### Key Insights and Recovery Funnel

**Key Insights** sums up the period: recovery rate and revenue compared with the
previous period, the value that can still be recovered, the reminder rule that
turns most emails into orders, and the main reason of abandoned checkouts.

**Recovery Funnel** follows the carts abandoned in the period: abandoned,
emailed, returned with the email link and ordered.

### Recovery Opportunities

Lists of carts worth your attention, each with the number of carts and their value:

 -  **High-value abandoned carts**: worth twice the average cart or more.
 -  **Returned but not ordered**: the customer opened the cart from the email,
    but didn't place an order.
 -  **Not emailed yet**: no reminder is sent or queued yet.

### Why Checkouts Were Abandoned

When [Checkout Doctor](/m2/extensions/checkout-doctor/) is installed, the dashboard
shows why customers left the checkout: left at shipping or payment, left early,
technical checkout error, payment failure, discount coupon or sign-in problem.
For every reason you see the number of checkouts, how many were recovered and
the recovery rate. The links open the sessions in Checkout Doctor.

### Campaign Performance

Results of every reminder rule in the period: emails sent, customers who returned
to the cart, orders, revenue and recovery rate. **Manage rules** opens the
[Rules grid](../abandoned-cart-rules/).

**Recently Recovered Orders** lists the latest orders placed after a reminder,
with the rule that brought them.

## Admin dashboard widget

The **Revenue Recovery** widget on the Magento admin dashboard shows the recovered
and recoverable revenue for the chosen period, and why checkouts were abandoned
when Checkout Doctor is installed. **View dashboard** opens the Revenue Recovery
dashboard.

![Revenue Recovery widget](/images/m2/abandoned-cart/backend/dashboard-widget.webp)

To turn the widget off or change its period, go to _Stores > Configuration >
Swissup > Abandoned Carts > Admin Dashboard_:

![Admin Dashboard settings](/images/m2/abandoned-cart/configuration/admin-dashboard.webp)

Option | Description
-------|------------
Show Revenue Recovery Widget | Show the widget on the Magento admin dashboard, under the sales totals
Widget Period | Today, Last 7 days, Last 30 days or Last 90 days

Access to the dashboard and the widget is controlled by the
_Swissup > Abandoned Cart > Dashboard_ ACL resource in admin user roles.

##### Next up

 -  [Abandoned Carts Grid](../abandoned-carts-grid/)
 -  [Back to Main Page](../../)
