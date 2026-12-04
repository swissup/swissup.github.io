---
layout: default
title: Breeze Theme Editor — Configuration
description: Breeze Theme Editor admin configuration settings
category: Breeze Theme Editor
---

# Configuration

Navigate to **Stores > Configuration > Swissup > Breeze Theme Editor**.

## General Settings

Option | Description
-------|------------
**Enable Theme Editor** | Output the values published in Theme Editor on the storefront of this scope. When disabled, the storefront ignores Theme Editor values.
**GraphQL Authorization Header** | HTTP header the admin editor uses to send its Bearer token to GraphQL. Default: `Authorization`. Change it only for sites behind HTTP Basic Auth.

## Accessing the Theme Editor

Open **Swissup > Breeze > Theme Editor** in the admin menu. Access is controlled by the admin role resources under **Breeze Theme Editor** (view, edit, publish, rollback).

> **Note**: store views on their own domain are supported since version 1.1.0. See [Store Views on Their Own Domain](../#store-views-on-their-own-domain).

##### See also

- [User Guide](../user-guide/) — how to use Theme Editor
- [Back to docs homepage](../)
