---
layout: default
title: SubscribeAtCheckout Changelog
description: What's new in SubscribeAtCheckout for Magento 2
keywords: SubscribeAtCheckout updates
category: SubscribeAtCheckout
---

# Changelog

## Version 1.4.0

> December 21, 2026

 -  Newsletter subscription email for guests is now sent by cron when
    "Asynchronous sending" of sales emails is enabled, so order placement is
    faster now.

## Version 1.3.8

> November 19, 2026

 -  Security: added proper admin permissions for the module configuration.

## Version 1.3.7

> October 8, 2026

 -  Security: Medium — guest newsletter subscription now happens only after the order is placed.
 -  Improved: the subscription checkbox follows the module and Magento newsletter settings and is hidden when guest subscription isn't allowed.
 -  Improved: the subscription is linked to the customer account when the guest registers during checkout.

## Version 1.3.6

> April 9, 2025

 -  PHP 8.4 support added.
 -  Magento 2.4.8 support added.

## Version 1.3.4

> Jun 11, 2021

 -  Magento_InventoryInStorePickup integration added

## Version 1.3.3

> Jan 13, 2021

  - Checkout modules dropdown over module config at System Configuration.
  - Convert section "Swissup Checkout" into item "Checkout" under section "Swissup" at System Config page.

### Version 1.3.2

> Jun, 2020

 -  Fixed default checkbox state when it has to be checked

### Version 1.3.1

> May 22, 2020

 -  Remove duplicate label above the checkbox
 -  Persist checkbox state between page reloads

### Version 1.3.0

> Jan 8, 2020

 -  16 locales added to translate backend and frontend phrases:
    - Arabic
    - Chinese
    - Dutch
    - French
    - Hebrew
    - Italian
    - German
    - Japanese
    - Norwegian
    - Korean
    - Polish
    - Portuguese
    - Russian
    - Spanish
    - Swedish
    - Ukrainian

### Version 1.2.2

 -  Fixed too large margin below checkbox

### Version 1.2.1

 -  Move subscribe checkbox out of shipping section.
    This improves compatibility with third-party store-pickup modules
    that hide shipping section.

### Version 1.1.0

 -  Use standard html markup for checkbox element

### Version 1.0.1

 -  Fixed js error for registered users
 -  Fixed js error when module is disabled in configuration

### Version 1.0.0

 -  Initial release
