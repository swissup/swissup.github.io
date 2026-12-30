---
layout: default
title: Getting started
description: Add an AI model and API key, choose the default model and update Breeze AI
keywords: breeze ai setup, ai model, api key, openai key magento
category: Breeze AI
---

# Getting started

After [installation](../installation/) the module is on, but it cannot do
anything until you add an AI model with an API key.

* TOC
{:toc}

### Add an AI model

 1. Get an API key from your provider: OpenAI, Anthropic (Claude) or Google
    (Gemini). The provider bills you for each request, so check that your
    account there has credit.
 2. In Magento admin go to **Swissup > Breeze AI > Models** and press
    **Add New Model**.
 3. Fill in the form and press **Save**.

![New AI model](/images/m2/breeze-ai/model-form.png)

Field | Description
------|------------
**Name** | Any name. You see it in lists where you choose a model.
**Enabled** | Set to **Yes**, or the model is not used.
**Set as Default** | The default model is used when nothing else is chosen.
**Provider** | OpenAI, Claude (Anthropic) or Gemini (Google).
**Model** | A model from the list. If yours is not there, choose **Custom (specify below)** and type its name in **Custom Model ID**.
**API Key** | Your key. It is stored encrypted. When you edit the model later, leave the field blank to keep the saved key.

The **Advanced** group is optional. Most stores leave it as it is. It holds the
request timeout, the length of the answer, prices for the usage log, and
**Image Input** and **Image Generation**, which tell the module what the model
can do when it cannot work this out itself.

### Choose the default model

Set **Set as Default** to **Yes** on one model. The default model is used:

-   by the **AI Generate** and **AI Translate** buttons, when the prompt has no
    model of its own;
-   by [Translate to Store View](../translate-page/).

If no model is marked as default, the first enabled one is used.

You can add several models: for example, a cheap one for product texts and a
strong one for pages.

### Which model to pick

-   **Product and category texts.** A cheap model, such as GPT-4o mini, is
    usually enough.
-   **Pages.** Take a stronger model. In our tests GPT-4o mini could build a page
    from a screenshot, but returned empty sections when it had only a text
    description.
-   **Breeze AI Chat needs a model that accepts images.** Without at least one
    such enabled model the chat button is not shown.

### Add an image model

The builder can also draw new pictures and icons. This needs a separate model,
from OpenAI or Gemini. Claude does not draw images.

 1. Add one more model in **Swissup > Breeze AI > Models**. Choose **OpenAI** or
    **Gemini (Google)**, set **Model** to **Custom (specify below)** and type the
    name in **Custom Model ID**, for example `gpt-image-1` or
    `gemini-2.5-flash-image`.
 2. In **Advanced**, set **Image Generation** to **Supported**.
 3. Go to **Stores > Configuration > Swissup > Breeze AI > Page Builder:
    Generated Images** and choose this model in **Image Generation Model**.

Until you choose a model there, no pictures are drawn and nothing is billed for
them. Do not make the image model your default model.

### Update the module

```bash
composer update swissup/module-breeze-ai -w
bin/magento setup:upgrade --safe-mode=1
bin/magento setup:di:compile
bin/magento setup:static-content:deploy
bin/magento cache:flush
```

`setup:static-content:deploy` is needed in production mode only. Read the
"Please note" lines in the [changelog](../changelog/) before you update.

### Admin permissions

Set them in **System > Permissions > User Roles**, for each role:

Permission | What it allows
-----------|---------------
**Make Request** | Breeze AI Chat and Translate to Store View. The role also needs permission to save CMS pages.
**Manage AI Models** | The list of models. It also covers the **AI Generate** and **AI Translate** buttons next to fields.
**Bulk AI Action** | The AI Bulk Action wizard. The role also needs permission to save the products, categories or pages it works on.
**AI Jobs** | The list of bulk runs. **Cancel AI Jobs** and **Remove Unrecorded AI Jobs** are separate.
**AI Run History** | The list of changed values. **Restore Overwritten Values** is separate.
**Breeze AI Prompts** | The list of prompts. Saving and deleting are separate.
**Breeze AI Configuration** | The module settings.
