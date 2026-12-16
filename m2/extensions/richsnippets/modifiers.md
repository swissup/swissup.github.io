---
layout: default
title: Rich Snippets Additional Property Modifiers
description: Modifiers that transform product attribute values for additionalProperty structured data
keywords: >
    magento2 additionalProperty, magento2 product structured data,
    rich snippets modifiers
category: Rich Snippets
---

# Additional Property Modifiers
{:.no_toc}

* TOC
{:toc}

Modifiers transform a product attribute value before it goes into the
`additionalProperty` of the product snippet. Use them to clean HTML, shorten
long text or skip empty values. Set them up for every property in
[Additional Property](../configuration/#additional-property) configuration.

Modifiers run one by one, in the order they are listed. Each modifier gets the
result of the previous one. Drag modifiers in the list to change the order.

### Available modifiers

| Modifier | What it does | Options |
|----------|--------------|---------|
| `strip_tags` | Removes all HTML tags | none |
| `strip_pagebuilder` | Removes Page Builder styles, scripts and data attributes | none |
| `decode_html_entities` | Converts HTML entities to characters | none |
| `normalize_whitespace` | Replaces line breaks and repeated spaces with a single space | none |
| `suppress_if_empty` | Skips the property when the value is empty | none |
| `truncate` | Shortens the value without breaking words | `length` |
| `extract_href` | Takes the URL from the first link | none |
| `number_format` | Formats a number | `decimals` |
| `regex` | Finds and replaces text with a regular expression | `pattern`, `replacement` |

When a modifier returns no value, the module stops processing and doesn't add
the property to structured data.

### Modifier details

#### strip_tags

Removes all HTML tags.

**Input:** `<p>Hello <b>world</b></p>`<br>
**Output:** `Hello world`

#### strip_pagebuilder

Removes Page Builder markup: `<style>` and `<script>` blocks, `data-pb-*`,
`data-content-*` and other Page Builder data attributes, and wrapper tags that
become empty after cleanup. Use it before `strip_tags` for attributes edited
with Page Builder.

**Input:** `<style>.x{color:red}</style><div data-pb-style="ABC"><span>Text</span></div>`<br>
**Output:** `<div><span>Text</span></div>`

#### decode_html_entities

Converts HTML entities to characters.

**Input:** `Hello &amp; goodbye &copy; 2024`<br>
**Output:** `Hello & goodbye © 2024`

#### normalize_whitespace

Replaces line breaks and repeated spaces with a single space.

**Input:** `Hello    ⏎⏎    world`<br>
**Output:** `Hello world`

#### suppress_if_empty

Skips the property when the value is empty or contains only spaces.

#### truncate

Shortens the value to `length` characters at a word boundary.

**Input:** `This is a long text that needs truncation`<br>
**Output with length 10:** `This is a`

#### extract_href

Takes the URL from the first link. Skips the property when there is no link.

**Input:** `<a href="/products/123">Link</a>`<br>
**Output:** `/products/123`

#### number_format

Formats a number with `decimals` decimal places (2 by default).

**Input:** `1234.5`<br>
**Output with decimals 2:** `1234.50`

#### regex

Replaces text that matches a [PCRE](https://www.php.net/manual/en/reference.pcre.pattern.syntax.php)
pattern.

-  `pattern`: full pattern with delimiters and flags, such as `/foo/i`.
-  `replacement`: replacement text. Leave it empty to delete matches. Use
   `$1`, `$2` to insert captured groups.

The admin panel checks the pattern when you save the modifier. On the
storefront, an invalid pattern leaves the value unchanged. You can add several
`regex` modifiers to the same property.

### Examples

#### Clean a description

Property `description` from the `short_description` attribute:

1. `strip_pagebuilder`
2. `strip_tags`
3. `decode_html_entities`
4. `normalize_whitespace`
5. `truncate` with length `500`

#### Optional property

Property `manufacturer`: `strip_tags`, then `suppress_if_empty`. The property
isn't output for products where the attribute is empty.

#### Order matters

Remove tags and decode entities **before** `truncate`. Otherwise `truncate`
counts markup as text and can cut an entity in half.

### Regex recipes

**Keep only text of markdown links**, such as `[anchor](http://example.com)` → `anchor`:

-  pattern: `/\[([^\]]+)\]\([^)]+\)/`
-  replacement: `$1`

**Remove a prefix**, such as `SPEC: Cotton blend` → `Cotton blend`:

-  pattern: `/^SPEC:\s*/i`
-  replacement: empty

**Normalize separators**, such as `Red / Blue | Green` → `Red, Blue, Green`:

-  pattern: `/\s*[/|]\s*/`
-  replacement: `, ` (comma and space)

**Remove notes in parentheses**, such as `Cotton blend (ask us)` → `Cotton blend`:

-  pattern: `/\s*\([^)]+\)/`
-  replacement: empty

**Remove punctuation at the start and end**, such as `— Cotton blend —` → `Cotton blend`:

-  pattern: `/^[[:punct:]]+|[[:punct:]]+$/u`
-  replacement: empty

**Replace non-breaking and zero-width spaces** with a regular space. Add
`normalize_whitespace` after it:

-  pattern: `/[\x{00A0}\x{200B}\x{FEFF}]+/u`
-  replacement: a single space
