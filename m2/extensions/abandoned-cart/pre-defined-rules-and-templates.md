---
layout: default
title: Pre-defined rules and templates
description: Magento Abandoned Cart Pre-defined Rules and Templates
keywords: abandoned cart pre-defined rules, abandoned cart pre-defined templates
category: Abandoned Cart
---

# Pre-defined rules and templates

### Pre-defined rules

A new installation creates three reminder rules without coupons:

Rule                | Sent after | Template
--------------------|------------|---------------------
Friendly Reminder   | 1 hour     | Friendly Reminder
Customer Assistance | 1 day      | Customer Assistance
Final Reminder      | 3 days     | Final Reminder

Change them, add a coupon or create new rules in the
[Rules grid](../backend/abandoned-cart-rules/). When the module is updated,
existing rules are kept.

### Email templates

Template            | Subject | When to use
--------------------|---------|------------
Friendly Reminder   | You left something in your cart | A gentle first reminder
Customer Assistance | Can we help you complete your order? | Offers help with products, delivery or payment: the customer can reply to the email
Final Reminder      | Still interested in your items? | The last reminder
Special Offer       | A special offer for you | A discount coupon to complete the purchase. Requires a coupon in the rule: a rule with this template can't be saved without one
Personal Assistance | Can I help you with your purchase? | A personal message signed with the sender name

Every email:

 -  lists the cart items and totals in the currency the customer chose;
 -  shows the discount coupon and its expiration date, when the rule has a coupon;
 -  has a button that restores the cart. When a design is set in
    [Mail Templates](/m2/extensions/email-templates/), the button uses its style;
 -  greets the customer by name, or with "Hi there," when the name is unknown;
 -  has an unsubscribe link. It cancels the reminders not sent yet.

Emails are not sent for carts without products.

{% include gallery.html images=site.data.gallery.m2.abandoned-cart.templates class="phone-up-2 tablet-up-3 photoswipe scroll" %}

The Administrator Notification template is used for the
[admin notification](../configuration/#admin-notification) about emails waiting
for approval.

##### Next Up

 -  [Back to Home](/m2/extensions/abandoned-cart/)
 -  [Rules Grid](/m2/extensions/abandoned-cart/backend/abandoned-cart-rules/)
