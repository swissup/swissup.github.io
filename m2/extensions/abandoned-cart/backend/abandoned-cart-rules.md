---
layout: default
title: Abandoned Carts Rules
description: magento 2 abandoned carts rules
keywords: magento abandoned carts rules
category: Abandoned Cart
---

# Abandoned Carts Rules

### Grid

Abandoned Carts Rules grid is located at _Swissup > Abandoned Cart > Rules_.

A new installation creates
[three pre-defined rules](/m2/extensions/abandoned-cart/pre-defined-rules-and-templates/):
Friendly Reminder, Customer Assistance and Final Reminder.

![Abandoned Carts Rules](/images/m2/abandoned-cart/backend/rules-grid.webp)

The results of every rule are shown in the Campaign Performance block of the
[dashboard](../dashboard/#campaign-performance).

### Form

Click `Add New Rule` button to open rule edit page. It contains four sections.

#### General

![Rule Form General](/images/m2/abandoned-cart/backend/rule-form-general.webp)

Field            | Description
-----------------|------------------------------------------------------
Enabled          | Enable/Disable the rule
Name             | Rule Name
Send Email After | Delay before abandoned email will be sent **(the minimum value is 10 minutes)**
Do NOT send an email if it was sent to the client in the last ? days | Here you can specify a number of days to wait until the next email will be sent to customer
Websites         | Select websites where rule can be applied
Customer Groups  | Select customer groups for which rule can be applied
Priority         | Rule sort order

#### Email

![Rule Form Email](/images/m2/abandoned-cart/backend/rule-form-email.png)

Field    | Description
---------|------------------------------------------------------
Template | Email template: Friendly Reminder, Customer Assistance, Final Reminder, Special Offer or Personal Assistance. See [email templates](/m2/extensions/abandoned-cart/pre-defined-rules-and-templates/#email-templates)
Sender   | Select email sender

#### Conditions

![Rule Form Conditions](/images/m2/abandoned-cart/backend/rule-form-conditions.png)

Configure conditions to limit the rule to specific carts.

#### Coupon

![Rule Form Coupon](/images/m2/abandoned-cart/backend/rule-form-coupon.png)

Field                    | Description
-------------------------|------------------------------------------------------
Shopping Cart Price Rule | Select shopping cart price rule which will be used to generate coupon with discount. Only rules with coupon *auto-generation* will be available here.
Coupon Expires In        | Set the number of days the coupon is valid. The email shows the expiration date

The Special Offer template requires a coupon: a rule with this template can't
be saved without a Shopping Cart Price Rule.

Check Magento manual about creating cart price rule here:
[Create a Cart Price Rule](https://experienceleague.adobe.com/en/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-create)

##### Next Up

 -  [Back to Home](/m2/extensions/abandoned-cart/)
 -  [Back to Admin Interfaces](/m2/extensions/abandoned-cart/backend/)
