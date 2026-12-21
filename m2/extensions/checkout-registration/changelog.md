---
layout: default
title: Checkout Registration Changelog
description: Checkout Registration changelog
category: Checkout Registration
---

# Changelog

### Version 1.3.0

> December 21, 2026

 -  New account email is now sent by cron when "Asynchronous sending" of
    sales emails is enabled, so order placement is faster now.
    Respects "Limit per cron run" and "Maximum attempts" settings.

### Version 1.2.5

> November 19, 2026

 -  Security: password strength is now enforced on the server side.
 -  Fixed incorrect API request detection when checkout is opened via direct link.
 -  Do not try creating account when order already has a customer assigned (compatibility with order import extensions).
 -  Do not try creating account if email is already registered (when guest login if disabled).

### Version 1.2.4

> October 8, 2026

 -  Security: High — improved protection of account passwords set during registration at checkout.

### Version 1.2.3

> December 18, 2025

 -  Improved API request detection to also check the `HTTP_REFERER` header.
 -  Compatibility update for Checkout module 1.5.3.

### Version 1.2.2

> September 1, 2025

 -  Fixed invalid PHPDoc annotation in the page class name observer.

### Version 1.2.1

> April 9, 2025

 -  PHP 8.4 support added.
 -  Magento 2.4.8 support added.

### Version 1.2.0

> Mar 6, 2024

 -  Added ability to [disable module](/m2/extensions/checkout-registration/configuration/)
    for orders created via API call.

### Version 1.1.12

> Sep 14, 2023

 -  Fixed error when quoteId is outdated.

### Version 1.1.9

> Aug 5, 2022

 -  Fixed possible undefined 'async' error.

### Version 1.1.8

> Jul 12, 2022

 -  Fixed compatibility with VRPay payment method.

### Version 1.1.7

> Feb 8, 2022

 -  Fixed possible "Invalid state change" error at initial page load

### Version 1.1.5

> Feb 1, 2022

 -  [Breeze Theme](https://breezefront.com) integration added

### Version 1.1.4

> Jun 11, 2020

 -  Magento_InventoryInStorePickup integration added

### Version 1.1.3

> Jun 2, 2020

 -  Added compatibility with new [Firecheckout feature](/m2/extensions/firecheckout/):
    email on separate step

### Version 1.1.0

> Sep 2, 2020

 -  Assign address to the created account when registering new customer.
    Previously, customer was created without saved addresses.
 -  Use proper password requirements according to
    _Stores > Configuration > Customer > Password Options_ settings.

### Version 1.0.0

> May 22, 2020

Initial Release with the following registration modes support:

 -  Default mode (No changes to Magento logic)
 -  Guest checkout only
 -  Optional registration at checkout page
 -  Required registration at checkout page
 -  Automatic registration in background
