---
layout: default
title: Product and category content
description: Generate and translate product and category texts with AI
keywords: ai product description magento, ai translate product, ai prompts
category: Breeze AI
---

# Product and category content

Buttons next to the text fields write or translate one text at a time. For many
products at once use [AI Bulk Action](../bulk-action/).

![AI buttons at the product name](/images/m2/breeze-ai/field-buttons.png)

* TOC
{:toc}

### Where the buttons are

Where | Fields
------|-------
Product | Name, description, short description, meta title, meta keywords, meta description, and your own text attributes that can differ by store view
Category | Name, description, meta title, meta keywords, meta description
CMS page | Content heading, meta title, meta keywords, meta description (no **AI Translate** here, see [Translate a page](../translate-page/))

Save a new product or category first. The AI needs its data to write about it.

### AI Generate

 1. Press **AI Generate** next to the field.
 2. Read the text in the **AI Generated Content** window. Press **OK** to put it in
    the field.
 3. Save the product or category.

The button uses the first [prompt](#prompts) made for this field. If there is no
such prompt, the **AI Assistant** window opens, and you can write your request
there.

### AI Chat for a field

Press the small button next to **AI Generate**. In the **AI Assistant** window you
can choose a saved prompt or write your own request, and then ask for changes:
"shorter", "add the material". Press **Apply** to put the answer in the field, then
save.

### AI Translate

The source is always the **saved** text of **All Store Views**. Save your changes
there before you translate.

**One store view.** Choose the store view at the top of the page, then press
**AI Translate**. The translation appears in the field. Check it and save the
product.

**All store views.** Stay on **All Store Views** and press **AI Translate**. The
field is translated for every store view, except the one with the code `default`.

> **Please note:** with **All Store Views** the translations are saved at once.
> There is no preview, and [AI Run History](../run-history/) does not keep the old
> texts. If you may need them back, use [AI Bulk Action](../bulk-action/) instead.

The language comes from the **Locale** setting of each store view.

### Prompts

A prompt is a saved instruction for the AI. The module comes with ready prompts.
To change them or add your own, go to **Swissup > Breeze AI > Prompts**.

Field | Description
------|------------
**Name** | Shown in lists of prompts.
**Enabled** | Only enabled prompts are offered.
**Type** | **Field prompt** fills one field. **System prompt** sets the tone and rules for a whole [bulk run](../bulk-action/).
**Target Fields** | The fields this prompt is for.
**AI Model** | The model for this prompt. Leave empty to use the default model.
**Content** | The instruction itself.

### Placeholders in prompts

A placeholder is replaced with real data of the product or category.

{% raw %}
Placeholder | Replaced with
------------|--------------
`{{attribute code="name"}}` | One attribute. Use any attribute code.
`{{attribute code="name,color,material"}}` | Several attributes.
`{{attribute code="*"}}` | All attributes that have a value.
`{{attribute code="*" exclude="price,sku"}}` | All attributes except these.
`{{categories}}` | Categories of the product.
`{{subcats}}` | Subcategories of the category.
`{{langCode}}` | Language of the store view.

Example:

```
Write a product description of 80-100 words in {{langCode}}.
Product: {{attribute code="name"}}
Categories: {{categories}}
Facts: {{attribute code="material,color,size"}}
Use only these facts. Do not invent anything.
```

Use placeholders exactly in this form. Placeholders in single brackets, such as
`{product_name}`, are not replaced.
{% endraw %}
