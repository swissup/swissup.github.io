---
layout: default
title: Checkout Doctor Changelog
description: Checkout Doctor changelog
category: Checkout Doctor
---

# Changelog

### Version 1.0.18

> December 30, 2026

 -  Fix possibility of the cart becoming empty after signing in during checkout.
 -  Track logged warnings that carry an exception as errors.
 -  Show the blocked inline code in CSP errors.
 -  Catch CSP violations raised before the tracker is loaded.

### Version 1.0.17

> December 2, 2026

 -  Group Mollie errors that differ only by payment id (`tr_...`, `ord_...`) the same way as Stripe ones.

### Version 1.0.16

> December 2, 2026

 -  Group Stripe errors that differ only by payment id (`pi_...`, `req_...`) into one error,
    shown as `pi_…` in the error title. Session events keep the real id.

### Version 1.0.14

> December 1, 2026

 -  Show the refused coupon code on the session event.
 -  Do not report false positive CSP violation caused by client's ad blocker.

### Version 1.0.13

> November 24, 2026

 -  Better ignoring of the third-party fetch request blocked by adblockers.
 -  Store longer backtraces for js errors.

### Version 1.0.12

> November 23, 2026

 -  Show the broken ajax response for `[object Object]` errors.
 -  Do not report customer-data errors caused by a page redirect (Magento < 2.4.8).

### Version 1.0.11

> November 20, 2026

 -  Fix admin panel parse error when HTML minification is enabled.

### Version 1.0.10

> November 20, 2026

 -  Do not treat AdBlocked cookie bars, banners and popups as errors.
    They are now reported as blocked scripts and doesn't affect error rate.

### Version 1.0.9

> November 19, 2026

 -  Better handling of the `PaymentFailures` during order placing.

### Version 1.0.7

> November 16, 2026

 -  Initial release.
