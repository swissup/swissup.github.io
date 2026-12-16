---
layout: default
title: Rich Snippets configuration
description: magento 2 snippet module configuration
keywords: " magento rich snippet extension, magento
google rich snippets extension, google rich snippets magento extension, google
rich snippets tool "
category: Rich Snippets
---

# Configuration
{:.no_toc}

* TOC
{:toc}

### General

![General settings](/images/m2/rich-snippets/config-general.png)

`Enabled` - select **Yes** to enable a module.

`Product Page structured data format` - provides you control over format for structured data at product page. By default it is JSON-LD. But you can switch it back to Magento implementation of microdata or turn off structured data at product page at all.

We minify JSON-LD data to reduce page size. You can turn it off with `Minify structured data` option. This can be helpful if you need to debug something.

### Breadcrumbs

![Breadcrumbs settings](/images/m2/rich-snippets/config-breadcrumbs.png)

`Enabled` - select **Yes** to enable a breadcrumbs in structured data.

### Product Structured Data

> Settings works only with structured data format JSON-LD.

![Product structured data settings](/images/m2/rich-snippets/config-product-v5.png)

Structured data for product contains a lot of information.

With option `Structured Data` you can configurate basic data snippets. Such as  name, sku, mpn (gtin8, gtin13, gtin14, isbn). Just set data property name as select related product attribute for it.

Values of attributes with HTML content are output as plain text: the module removes HTML tags and decodes HTML entities.

Google highly appreciate product with customer reviews. Option "Add review data" includes data from Magento. Some times third-party modules provide data snippets about reviews for Google. Then turn off this option to avoid conflicts.

Option "Add availablity data" includes information about product stock status in product data snippet.

#### Image

![Product structured data settings. Image.](/images/m2/rich-snippets/config-product-image-v2.png)

In `Image identifier` dropdown you can choose identifier to set width and height of the product image for product snippet. The dropdown has list of all media identifiers with type "image" in your storefront theme. Value in the brackets is width and height. When there are no brackets then original image sizes are used.

Identifiers defined in `view.xml` file. More details about the file you can find in [Magento docs](https://developer.adobe.com/commerce/frontend-core/guide/themes/configure/#configure-image-properties).

You can create custom theme and add new image identifier in its `view.xml` with own sizes. Eventhough we recommend to use one of default.

By default, the module uses `product_page_image_large` identifier, so Google gets a large product image.

The same image is output as `primaryImageOfPage` of the product page (`mainEntityOfPage` property). It tells search engines which image represents the page. Products without their own image don't get this property.

`Use for Open Graph image` - select **Yes** (default) to output the same image in `og:image` meta tag on product page. Social networks and messengers then show the same large image as search engines. Select **No** to keep Magento's `og:image`, which uses small `product_base_image`.

#### Price valid

![Product structured data settings. Price valid.](/images/m2/rich-snippets/config-product-price-valid.png)

`Price Valid Until` sets default value for *priceValidUntil* property in *Offers* data snippet. It applies for all product without special price. When special price has expiration date then it will be used.

We offer two strategies for "Price Valid Until":
  - *Static Date* - fixed date from field `Static date`.
  - *Dynamic Date* - date in future. Magento calculates this date every time page is rendered. It uses value from field `Days from today` as offset from current date.

#### Brand

![Product structured data settings. Brand.](/images/m2/rich-snippets/config-product-brand.png)

Use option `Product Brand Attribute` to setup brand data snippet. Different stores can name product brand differently (producer, manufacturer, brand, etc.). So with this option you select wich product attribute structered data should use as "brand".

#### Condition

![Product structured data settings. Condition.](/images/m2/rich-snippets/config-product-condition.png)

Other useful information for structed data of product is its condition. By default, product condition is "New". To specify attribute that should be consider as condition use option "Product Condition Attribute". Options below help you to setup its proper values.

#### Merchant Shipping Details

![Product structured data settings. Merchant shipping details.](/images/m2/rich-snippets/config-product-shipping-details.png)

Settings in this section adds data to product data snippet that Google uses in merchant listings. Shipping Details enables people to see shipping costs and estimated delivery timeframes based on their location and your company's shipping policies.

Select country, shipping method and set handling and transit time to each case of shipping configuration you want Google to know. Shipping cost will be calculated base of your store settings for specified shipping methods.

Keep in mind, you don't need to specify here all possible shippings cases. Figure out what are where are your target buyers and what are most common shipping methods they use. If your store has multiple languages then it is wise to setup separate shipping configurations for each store view.

#### Merchant Return Policy

![Product structured data settings. Merchant return policy.](/images/m2/rich-snippets/config-product-return-policy-v2.png)

Return policies are managed in [organization profiles](../organizations/#return-policies). Google applies the organization return policy to all products of the store, so product offers don't have to repeat it.

`Return Policy in Product Offers` controls the `hasMerchantReturnPolicy` property of product offers:

  - *Use organization policy* (default) - offers don't include the policy. Google takes it from the Organization snippet.
  - *Copy organization policy to offers* - every offer includes the organization policy as well.
  - *Don't output* - offers don't include any return policy.

To set a different policy for some products, map product attributes to `hasMerchantReturnPolicy` properties in the `Structured data` option. Such attributes override the organization policy for a product in any mode except *Don't output*.

#### Additional Property

![Product structured data settings. Additional property.](/images/m2/rich-snippets/config-product-additional-property.png)

`additionalProperty` describes product characteristics that have no dedicated property in Schema.org vocabulary: material, size details, compatibility and so on. Every row of `Properties` adds a `PropertyValue` to the product snippet:

  - `Name` - name of the characteristic, such as `material`.
  - `Property ID` - optional identifier of the characteristic. It's output as `propertyID`.
  - `Product Attribute` - attribute the value is taken from.
  - `Modifiers` - transformations applied to the attribute value: remove HTML, truncate, skip empty values and others. Add modifiers in this column and drag them to change their order. Read more about [modifiers](../modifiers/).

### Organization

![Organization settings](/images/m2/rich-snippets/config-organization-v3.png)

The module adds the Organization snippet to the home page.

`Organization Profile` selects data for the snippet in the current scope:

  - *Use Store Information* (default) - the snippet is built from *General > Store Information*: store name, phone, VAT number and address.
  - an organization profile - the snippet is built from the profile.

Organization profiles are managed at *Swissup > SEO Suite > Organizations*. You can also assign a profile to store views right in the profile form. Read more about [organizations](../organizations/).

> Social links are now part of organization profiles. Old *Organization* and *Social Links* settings are moved into profiles when you upgrade the module.

### Website

![website settings](/images/m2/rich-snippets/config-website-v2.png)

WebSite structured data tells Google the name of your site. Google shows it in search results.

  - `Site Name` - organization name or store name is used when empty.
  - `Site Alternate Name` - another name Google may show for the site, such as an abbreviation.
  - `Site Url` - store base URL is used when empty.

WebSite snippet references the Organization snippet as its publisher.
