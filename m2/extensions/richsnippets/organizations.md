---
layout: default
title: Rich Snippets Organizations
description: Manage Organization structured data profiles in Rich Snippets
keywords: >
    magento2 organization structured data, magento2 organization schema,
    merchant return policy, local business schema
category: Rich Snippets
---

# Organizations
{:.no_toc}

* TOC
{:toc}

Organization structured data tells Google who runs the store: name, logo,
contacts, addresses, social profiles, opening hours, return policies and legal
identifiers. Google uses it for the knowledge panel and for merchant
listings.

The module adds the Organization snippet to the home page only, as Google
recommends. WebSite and Product snippets reference it by `@id`, so Google can
tell they belong to the same organization.

### How it works

Organization data is kept in **profiles**. A profile is a set of organization
properties. Every store view uses either one profile or Store Information:

-  **Use Store Information** (default). The module builds the snippet from
   *Stores > Configuration > General > General > Store Information*: store
   name, phone, VAT number and address. The logo is the store header logo.
-  **Organization profile.** The snippet is built from the profile. A profile
   can be assigned to the whole installation, a website or a single store
   view. Store views without their own value inherit it.

Manage profiles at *Swissup > SEO Suite > Organizations*.

### Organizations grid

![Organizations grid](/images/m2/rich-snippets/organization-grid.png)

The grid shows all profiles with their logo, type and the store views that
use them. Use the actions column to:

-  `Edit` a profile;
-  `Test in Google Rich Results`: open the [Rich Results Test](https://search.google.com/test/rich-results)
   for the home page of a store view that uses the profile;
-  `Delete` a profile. Store views that used it get the inherited
   `Organization Profile` value from the parent scope (another profile or Store
   Information). The module lists these store views after the deletion.

You can delete several profiles at once with the mass action.

### Profile form

![Organization profile form](/images/m2/rich-snippets/organization-form.png)

The *General*, *Identity* and *Contacts* sections are expanded when you
open the form. The other sections are collapsed and show a summary of what
they contain.

#### General

`Title`: profile name in the admin panel. The organization name is used when
it's empty.

`Use Store Information for Empty Fields`: when enabled, empty name, URL,
telephone, VAT ID and address are taken from Store Information of the current
store view. Hints under these fields show the values that will be used. This
lets you keep one profile for several store views and still get their own
contacts.

`Type`: use the most specific type. For an online shop select
**Online Store**. For a physical store, select one of the *Local Business*
types, such as `ClothingStore`, `ElectronicsStore` or `BookStore`. Local
Business types require an address.

`Store Views`: the scopes that use this profile. The form saves it as the
`Organization Profile` option in [module configuration](../configuration/#organization),
so you don't have to go there.

#### Identity

-  `Name`: should match the site name.
-  `Alternate Name`: another common name, such as an abbreviation.
-  `Legal Name`: registered legal name, if it differs from the name.
-  `Description`: HTML tags are removed.
-  `URL`
-  `Logo`: at least 112x112 px, and it should look good on a white
   background. When empty, the store header logo is used.

#### Contacts

-  `Telephone`: international format with the country and area code, such as
   `+1-401-555-1212`.
-  `Email`.
-  Address: street, city, region, postal code and country.
-  `Additional Addresses`: other locations of the organization.
-  `Contact Points`: customer service, sales, technical support and other
   departments, each with its own telephone, email and languages.

#### Social and Other Profiles

URLs of the organization's pages on other sites: social networks, Wikipedia,
review platforms and others. They are output as `sameAs`.

#### Opening Hours

Days of the week with opening and closing time in `HH:MM` format. Useful for
physical stores.

#### Return Policies

![Organization return policies](/images/m2/rich-snippets/organization-return-policies.png)

A return policy describes how customers can return products bought in the
listed countries. Add one policy per group of countries with the same rules.
Every policy has:

-  `Countries`: where products are sold and the policy applies. Up to 50.
-  `Policy Category`: a number of days to return, unlimited time, or returns
   aren't permitted.
-  `Return Policy Page URL`: absolute URL of the page that describes the
   policy. Google accepts the link alone, without a category.
-  `Days to Return`: number of days from delivery.
-  `Return Method`: by mail, in store or at a kiosk.
-  `Return Fees`: free return, a return shipping fee set by the merchant, or
   the customer arranges and pays for return shipping.
-  `Return Shipping Fee` and `Currency`: a single amount or a range, such as
   `5` or `5-10`. The store currency is used when the currency is empty.
-  `Refund Type`, `Return Label`, `Accepted Item Condition`.
-  `Restocking Fee Type` and `Restocking Fee`: percentage of the price or fixed
   amount.
-  `Return To Country`: where products must be sent. Leave it empty when it
   matches the countries above.

Google applies the organization return policy to all products of the store.
To also output it in product offers, see
[Merchant Return Policy](../configuration/#merchant-return-policy) in the
module configuration.

#### Legal & Trust

-  `VAT ID`: Google considers it an important trust signal.
-  `Tax ID`: should match the country of the address.
-  `ISO 6523 Code Type`, `ICD` and `ISO 6523 Identifier`: use them for DUNS,
   LEI and other registry identifiers, as Google recommends.
-  `NAICS`: North American Industry Classification System code.
-  `Global Location Number`: GS1 GLN of the organization location.

#### Company

-  `Founding Date`: `YYYY`, `YYYY-MM` or `YYYY-MM-DD`.
-  `Number of Employees`: an exact number or a range.

### Preview and validation

![Organization structured data preview](/images/m2/rich-snippets/organization-preview.png)

Click `Preview` in the profile form to see the JSON-LD the profile produces,
before you save it. The preview also lists problems:

-  **errors**: the snippet is invalid, such as a Local Business without an
   address or a return policy without countries;
-  **warnings**: the snippet is valid, but some data is missing or ignored,
   such as a relative URL, a telephone without country code or a founding date
   in the wrong format.

After saving, check the live page with the `Test in Google Rich Results`
action in the grid.

### Upgrade from version 1.8 and older

Earlier versions kept organization data in module configuration, in the
*Organization* and *Social Links* sections. When you upgrade, the module
moves this data into profiles:

-  store views with the same organization data share one profile;
-  social links become profile URLs (Google+ is dropped);
-  the product return policy becomes a return policy of the profile, and
   product offers get the *Copy organization policy to offers* mode, so the
   storefront output stays the same;
-  store views without organization data use Store Information.

Check the created profiles in *Swissup > SEO Suite > Organizations* after
the upgrade.
