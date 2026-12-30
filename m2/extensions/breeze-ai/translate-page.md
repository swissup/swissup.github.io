---
layout: default
title: Translate a page to another store view
description: Translate a Content Builder page to another store view with AI and review it before publishing
keywords: translate cms page magento, store view translation, ai page translation
category: Breeze AI
---

# Translate a page to another store view

The **Translate to Store View** button makes a translated copy of a CMS page. The
copy is disabled, so visitors do not see it until you publish it. The original
page does not change.

* TOC
{:toc}

### Before you start

The button is on the edit page of a CMS page. You see it when:

-   the page is built in Content Builder, and Content Builder is enabled for it;
-   the page has published content, or a draft of your own if it was never
    published;
-   the store has another store view to translate to.

Set the right language for the target store view in
**Stores > Configuration > General > General > Locale Options > Locale**. The page
is translated to this language.

The **published** version is translated. If you have newer changes in a draft,
publish them first. If the page was never published, your draft is translated.

If a live page has only a Content Builder draft, publish this draft **before** you
enable Content Builder for the page. Otherwise visitors may see an empty page.

### Translate a page

 1. Go to **Content > Pages** and open the page.
 2. Press **Translate to Store View**.
 3. Choose the store view and press **OK**.

![Translate to Store View](/images/m2/breeze-ai/translate-dialog.png)

When it is ready, you see "Translation is ready for review" with links to the new
page. Under **Check these before publishing** you find texts and blocks that need
your attention.

The new page keeps the URL key of the original when it is free in the target store
view. If it is not, a language code is added, for example `about-us-de`.

### What is translated

-   Page title, content heading, meta title, meta keywords and meta description.
-   Texts of the page: headlines, headings, rich text, button texts, captions and
    image alt texts.
-   Questions and answers in a FAQ, titles of tabs, running lines and titles of
    widgets.

### What is not translated

-   **Text inside pictures.** Replace such pictures by hand.
-   **Custom HTML blocks.**
-   **Sliders and static blocks.** The copy shows the same slider or block as the
    original page. Make a separate one for the new language if you need it.
-   **Links.** They still open the original pages.
-   **Product names and prices.** They are not page texts. The page shows what your
    catalog has for this store view.
-   **Custom layout update.** It is not copied to the new page.

If the AI breaks the formatting of a text, this text is left in the original
language and listed for you.

### Review and publish

 1. Press **Open in Content Builder** and check the texts, pictures and links.
 2. Press **Publish**.
 3. Open the page in **Content > Pages**, set **Enable Page** to **Yes** and
    save.

Two things to know:

-   **The draft is yours.** Drafts belong to one admin user. A colleague does not
    see your translated texts until you publish them.
-   **A disabled page has no preview** in Content Builder. You edit its texts in
    the editor. To see the page itself, enable it after you publish the draft.

### Translate again

Press **Translate to Store View** and choose the same store view. A warning says
that a translation exists. If you go on, only your **draft** of the translated page
is replaced. Its published version, title and URL key stay as they are until you
publish.
