---
layout: default
title: Configuration
description: magento 2 abandoned cart module configuration
keywords: magento abandoned cart configuration
category: Abandoned Cart
---

# Configuration

Abandoned Cart configuration is located at
_Stores > Configuration > Swissup > Abandoned Carts_. The **Configuration**
button in the toolbar of the module pages opens it too.

### General

![General section](/images/m2/abandoned-cart/configuration/general.webp)

Option                    | Description
--------------------------|-------------------------------------------
Enabled                   | Enable/Disable Abandoned Cart module
Capture Email on Checkout | Save the email when a guest enters it on the checkout page
Capture Newsletter Email  | Save the email when a customer with items in the cart subscribes to the newsletter
Default Status            | Default status for new abandoned cart emails:
| `Approved` - emails will be sent automatically;
| `Pending` - emails won't be sent until an admin approves them in the [History grid](../backend/emails-history/).

Guest carts without a captured email can't be reminded. The dashboard shows
how many of them there are.

### Admin Dashboard

![Admin Dashboard section](/images/m2/abandoned-cart/configuration/admin-dashboard.webp)

Option                       | Description
-----------------------------|-------------------------------------------
Show Revenue Recovery Widget | Show recovered and recoverable revenue on the Magento admin dashboard, under the sales totals
Widget Period                | Today, Last 7 days, Last 30 days or Last 90 days

See [Revenue Recovery Dashboard](../backend/dashboard/#admin-dashboard-widget).

### Admin Notification

If you approve emails manually, enable a daily notification about pending
abandoned cart emails. The email has a link to the pending emails in the
History grid.

![Admin Notification section](/images/m2/abandoned-cart/configuration/admin-notification.png)

Option                       | Description
-----------------------------|-------------------------------------------
Enabled                      | Enable/Disable Admin Notification
Send Email From              | Notification email sender
Administrator Email          | Email of administrator
Administrator Email Template | Notification email template

##### Next Up

 -  [Back to Home](/m2/extensions/abandoned-cart/)
