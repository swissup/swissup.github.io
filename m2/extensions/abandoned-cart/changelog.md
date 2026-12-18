---
layout: default
title: Changelog
description: Recent updates in Abandoned Cart for Magento 2
keywords: abandoned cart updates, abandoned cart changelog
category: Abandoned Cart
---

# Changelog

### Version 1.2.3

> December 18, 2026

 -  Security improvements:
     -  Customer, rule and cart price rule names are escaped in the Abandoned Carts, History and Rules grids
     -  Email previews open in a sandboxed frame, scripts from email templates don't run in the admin
     -  Cart page shows links to rules, email previews and orders only to admins allowed to open them
     -  Send Email, Delete and mass actions accept POST requests only
     -  Stricter check of the restore and unsubscribe link hash
 -  Email from checkout and newsletter subscription is saved only to a guest cart, and only a valid email

### Version 1.2.2

> December 18, 2026

 -  Added [Revenue Recovery dashboard](../backend/dashboard/): abandoned carts, recoverable value, recovered orders and revenue, recovery rate compared with the previous period, charts, recovery funnel, opportunities and results of every reminder rule
 -  Added Revenue Recovery widget on the Magento admin dashboard. It can be disabled in _Stores > Configuration > Swissup > Abandoned Carts > Admin Dashboard_
 -  Added toolbar on all module pages with store and period filters
 -  Abandoned Carts grid: tabs by reminder status (Recoverable, Recovered, Ordered without reminder), Reminder Status column, list of guest carts without email
 -  History grid: tabs by status with "All sent"
 -  Cart page lists its reminders with email preview, and the order placed from it
 -  With [Checkout Doctor](/m2/extensions/checkout-doctor/) installed, the dashboard shows why checkouts were abandoned
 -  Rewritten reminder emails: Friendly Reminder, Customer Assistance and Final Reminder, new Special Offer and Personal Assistance templates, improved administrator notification. See [email templates](../pre-defined-rules-and-templates/#email-templates)
 -  Reminder emails show the coupon discount and use the currency the customer chose
 -  The email button uses the [Mail Templates](/m2/extensions/email-templates/) design when it is set for the store
 -  Special Offer template requires a coupon: a rule with it can't be saved without one
 -  Emails are not sent for carts without products
 -  New installations get three rules without coupons: 1 hour, 1 day and 3 days
 -  Restore link works on repeated clicks, unsubscribe link works after the customer returned or ordered
 -  Reminder history is kept for 180 days after Magento deletes the cart
 -  New ACL resource for the dashboard: _Swissup > Abandoned Cart > Dashboard_
 -  **Requires PHP 8.1 or later**

### Version 1.2.1

> July 13, 2026

 -  Fixed error when saving a rule with no coupon price rule selected

### Version 1.2.0

> Mar 25, 2026

 -  Fixed wrong totals when non-base currency used
 -  Display item price according to taxes configuration
 -  Added config to set coupon expiration
 -  Replaced deprecated `Zend_Db_Expr` with `Magento\Framework\DB\Sql\Expression`
 -  Fixed N+1 query loading full order model per order item
 -  Save coupon to quote only if email send was successful
 -  Fixed uninitialized variables
 -  Added module enabled check and JSON response to quote save controller
 -  Added missing foreign key on `coupon_rule_id`

### Version 1.1.9

> Oct 13, 2025

 -  Fixed unescaped output detected error

### Version 1.1.8

> April 9, 2025

 -  PHP 8.4 support added.
 -  Magento 2.4.8 support added.

### Version 1.1.7

> May 4, 2023

 -  Added check to prevent error when there are no active rules

### Version 1.1.6

> Apr 26, 2023

 -  Fixed Call to a member function create() on null

### Version 1.1.5

> Mar 17, 2023

 -  PHP 8.2: fixed dynamic properties creation

### Version 1.1.4

> Aug 11, 2022

 -  Fixed php error on Adobe Cloud with PHP 8.1
 -  Converted install script to declarative schema

### Version 1.1.3

> Oct 25, 2021

 -  Update unsubscribe message on frontent for more explanatory

### Version 1.1.2

> Oct 19, 2021

> The minimum supported Magento version is 2.3.1. For older versions, please check the [known issues section](/m2/extensions/abandoned-cart/known-issues/)

 -  Using correct email sender set on store view level

### Version 1.1.1

> Oct 7, 2021

 -  Fixed missing message when unsubscribing

### Version 1.1.0

> Oct 1, 2021

 -  Added export to CSV/Excel button in abandoned emails history grid
 -  Added unsubscribe link to abandoned emails

### Version 1.0.8

> Aug 19, 2021

 -  Decreased cron task CPU load: filter quotes by the oldest rule delivery

### Version 1.0.7

> Apr 9, 2021

 -  Fixed error during data installation: area code not set

### Version 1.0.6

> Apr 8, 2021

 -  Added rule config to limit email frequency per customer

### Version 1.0.5

> Feb 22, 2021

 -  Added email templates strict mode compatibility

### Version 1.0.4

 -  Added capture newsletter subscriber email
 -  Added notification for admin about pending abandoned carts emails

### Version 1.0.3

 -  Added collect totals in email preview to make it look like real email
 -  Fixed rule delete confirmation message

### Version 1.0.2

 -  Added note about minimum email delay value

### Version 1.0.1

 -  Fixed wrong quote updated date
 -  Fixed can't acquire coupon exception

### Version 1.0.0

 -  Initial release
