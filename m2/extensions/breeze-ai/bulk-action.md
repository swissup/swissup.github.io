---
layout: default
title: AI Bulk Action
description: Generate and translate content for many products, categories and pages with AI
keywords: bulk ai content magento, bulk translate products, bulk landing pages
category: Breeze AI
---

# AI Bulk Action

Generate or translate texts for many products and categories, or build many pages,
in one run. The work is done in the background, so you can close the page.

* TOC
{:toc}

### Before you start

Bulk runs use the Magento message queue. On most servers Magento cron starts it, and
you do not need to do anything. If a run stays in **In Progress** and nothing
changes, ask your developer to check that cron works and that these two consumers are
running:

```bash
bin/magento queue:consumers:start swissup.breezeai.bulk.consumer
bin/magento queue:consumers:start swissup.breezeai.restore.consumer
```

Try the run on two or three products first. Check the texts, then run it for the
rest. Each item is at least one paid request to your AI provider.

### The wizard step by step

Go to **Swissup > Breeze AI > AI Bulk Action**.

![AI Bulk Action](/images/m2/breeze-ai/bulk-action.png)

 1. **Select content type.** Products, categories or CMS pages. CMS pages need
    Breeze Content Builder.
 2. **Select AI task.** See the tasks below.
 3. **Select store view.** Where the result is saved.
 4. **Select fields**, or describe the page.
 5. **Model and instructions.** Choose the model. In **System prompt** you can add
    rules for the whole run, for example "Do not translate brand names". You can also
    load a saved system prompt.
 6. **Select items.** Use filters, tick the items and press **Run**.

The model and the instructions are fixed when the run starts. Changes you make later
work for the next run only.

### Generate Content

Choose a [prompt](../product-category-content/#prompts) for each field you want to
fill. Fields without a prompt are not touched.

> **Example.** Meta descriptions for all bags in the German store view: Products >
> Generate Content > store view "German" > a prompt at **Meta Description** > filter
> the bags > **Run**.

### Translate

Choose the source store view, the target store view (or all of them) and tick the
fields. Empty texts are skipped.

For products you can also translate your own text attributes, image labels, titles and
descriptions of videos, and customizable options.

### Build Landing Page

This task is for CMS pages. Describe the page once, and every selected page is built
from the same description.

-   The result is saved as **your draft** in Content Builder. It replaces the draft you
    already have for this page.
-   The published page does not change. Open each page, check it and press
    **Publish**.
-   If something on a page needs your attention, you see a note when you open this page
    in the admin.

### Follow a run in AI Jobs

Go to **Swissup > Breeze AI > AI Jobs**.

Status | Meaning
-------|--------
**In Progress** | The run is waiting or working.
**Finished** | All items are done.
**Finished with Failure** | Some items failed.
**Cancelled** | The run was stopped.
**Not Recorded** | Magento has no data about the items of this run. You can remove such a row.

**What It Changed** opens the list of changed values, see
[AI Run History](../run-history/). **Action Log** shows the result of each item.

### Cancel a run

Press **Cancel** next to the run, or tick several runs and choose
**Cancel Selected Jobs**. Items that are already done keep their new texts. A cancelled
run cannot be continued, start a new one for the rest.

### When something fails

Open **Action Log** to see the reason.

-   **The provider is busy or limits the number of requests.** Try these items again
    later with **Retry** in the log.
-   **The API key is wrong or the account has no credit.** Fix this first, then start a
    new run. A retry does not help.
