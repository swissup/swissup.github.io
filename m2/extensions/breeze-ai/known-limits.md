---
layout: default
title: Known limits
description: What Breeze AI does not do
keywords: breeze ai limits, breeze ai limitations
category: Breeze AI
---

# Known limits

AI makes mistakes. Read the texts and look at the pages before you publish them. Below is what
the module does not do, so that it is not a surprise.

* TOC
{:toc}

### Chat and pages

-   The chat works on CMS pages in Breeze Content Builder only.
-   A page built from a screenshot looks close to the design, but it is not an exact copy.
-   The same request can give a different result each time.
-   One screenshot can be attached to a message.
-   **Undo build** works for the last build only. The conversation is lost when you reload the
    page.
-   A request that takes longer than ten minutes is stopped in the browser. Each section of a build
    is a request of its own. Choose a faster model if this happens.

### Products

-   "Best", "new" and "popular" do not mean best-selling, newest or most viewed. The AI looks for
    products by name and category only.
-   Search by words shows products in stock only, 24 at most.
-   The list of products found by words or SKUs does not grow by itself. New products are not added
    to it. A section with a category shows what is in the category.

### Translation

-   Text inside pictures is not translated.
-   Custom HTML, sliders and static blocks on a page are not translated.
-   Links on a translated page still open the original pages.
-   Content Builder does not show a preview of a disabled page, and a translated page is disabled
    until you enable it.
-   Only the admin who made the translation sees its draft.
-   **AI Translate** with **All Store Views** saves at once and cannot be undone from
    **AI Run History**.

### Images

-   Claude does not draw images. You need an OpenAI or a Gemini model for this.
-   Pictures cut out of a screenshot are only as sharp as the screenshot. Replace important ones
    with originals.
-   Pictures over the limit in the settings are left as placeholders.

### Bulk runs

-   A bulk run needs the Magento message queue.
-   A cancelled run cannot be continued.
-   **Build Landing Page** uses one description for all selected pages.
-   A restore replaces edits made by hand after the run.
