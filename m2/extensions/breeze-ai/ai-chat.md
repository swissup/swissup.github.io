---
layout: default
title: Breeze AI Chat
description: Build and edit pages in Breeze Content Builder with an AI chat
keywords: ai page builder magento, breeze content builder ai, build page from screenshot, ai chat
category: Breeze AI
---

# Breeze AI Chat

Build a page by describing it or by attaching a screenshot of a design. The chat
works inside Breeze Content Builder.

* TOC
{:toc}

### Open the chat

 1. Open a CMS page and press **Open in Content Builder**, or go to
    **Swissup > Breeze > Content Builder** and choose the page at the top.
 2. Make sure that Content Builder is switched to **Enabled** for this page.
 3. Press **Breeze AI Chat** in the corner, or **AI Chat** in the left column.

![Breeze AI Chat button in Content Builder](/images/m2/breeze-ai/chat-button.png)

The chat opens on the right. Press **+** at the top to start a new conversation.
The conversation is not kept when you reload the page or switch to another one.
The result on your page stays.

![Empty chat](/images/m2/breeze-ai/chat-panel.png){:width="380" height="900"}

No button? Check that:

-   the module is on and at least one enabled model accepts images;
-   your role has the **Make Request** permission and can save CMS pages.

### Build a page

On an empty page the chat makes a plan first. You check it, and only then the
page is built.

#### From text

Write what the page is for and which sections it needs, then press **Plan**:

> A landing page for our summer sale: a banner, three reasons to shop with us,
> jackets and a FAQ

#### From a screenshot

Attach a picture with the paper clip, or drop it anywhere on the chat. Then press
**Plan**. You can add a comment, for example "Use our brand name, not the one in
the picture".

-   JPEG, PNG, GIF or WebP, up to 5 MB. Your server may allow less.
-   One screenshot at a time.
-   Take the screenshot of the full page, 1600 pixels wide or more. Small text in
    a narrow picture is hard to read.

#### Check the plan

![Section plan](/images/m2/breeze-ai/chat-plan.png){:width="380" height="480"}

-   **Untick** the sections you do not need. A site header or footer from the
    screenshot is already unticked, because your theme shows its own.
-   **Answer the questions**, if there are any, in the list next to them.
-   **Press the arrow** on a section to change what it is built from, its
    heading, **Full width** or **Dark background**.
-   **Type a wish** in the message field, such as "make the FAQ shorter". It is
    used when the page is built.

Press **Build 4 sections** (the number is yours). This usually takes two or three
minutes. Keep the tab open and wait. The chat shows which section is being built,
such as "section 4 of 9", and which ones are ready. The page changes once, when
all sections are built.

#### If the build stops

When the AI service does not answer, your balance runs out or your admin session
ends, the build pauses. The sections that are ready are kept, and the chat tells
you the reason. Then choose:

-   **Continue** builds the sections that are left.
-   **Use the 3 built** (the number is yours) puts only the ready sections on the
    page.
-   **Back to the plan** drops the ready sections. Building them again is billed
    again, so the chat asks first.

If your admin session has ended, do not reload the page, because the ready
sections would be lost. Sign in again in another tab, come back and press
**Continue**.

#### Check the result

![Result of a build](/images/m2/breeze-ai/chat-result.png){:width="380" height="595"}

The list shows each section and whether it is fine. The yellow box, "1 thing to
check", names what needs your eye, for example a picture that is still a placeholder. Press
**Show on page** to jump to that section.

### Add a section

 1. Press **+ Section** under the message field.
 2. Choose the place in **Position**.
 3. Describe the section and press **Add**.

![Add a section and choose its position](/images/m2/breeze-ai/chat-add-section.png)

You can choose:

-   below the section that is selected on the page (this is the default);
-   at the top of the page;
-   below any other section;
-   at the end of the page (the default when nothing is selected).

You can also name the place in the message: "Add a FAQ under the hero". If you
chose a place in **Position** yourself, your choice wins. If the chat cannot find
the place you named, it uses the default one and tells you.

The rest of the page stays as it was. To add a section from a design, attach its
screenshot to the message.

### Change, remove and reorder sections

Write what you want. Name the section by its heading or by its place:

-   "Make the headline in the first section shorter"
-   "Remove the FAQ"
-   "Move the products above the banner"

Only the sections you name are changed. If the request is not clear, the chat
says so and changes nothing. Then write it again with the name of the section.

### Start a new page

Say it plainly: "Make a new page about our winter sale". This **replaces
everything** on the page you have open. If you do not like the result, press
**Undo build**.

To keep the current page, create a new CMS page first and open the chat there.

### Show real products

Ask for products in your message. The section shows real products from your
catalog, with real prices.

![Section with real products](/images/m2/breeze-ai/chat-products.png)

You write | You get
----------|--------
"Add a section with our jackets" | The category with this name, if it has products in stock. If there is none, products in stock with this word in the name.
"Show products from Women > Tops" | Products of this category.
"Show products from category 14" | Products of the category with this ID.
"Show WJ01, WJ02 and MJ01" | Exactly these products. SKUs that do not exist are left out, and the chat names them.

You get 8 products unless you ask for another number. The maximum is 24.

**When nothing matches**, the section is added with an empty product list, and
the chat tells you. Choose the products in the editor, or ask again with other
words.

**"Best", "new" and "popular" do not sort products.** "Our best jackets" shows
jackets, not your best-selling ones.

A page that belongs to several store views, or to all of them, is searched in the
default store view.

### Choose where pictures come from

Use the list under the message field. It works for the next build only.

Option | Result
-------|-------
**Store setting** | What is set in the [configuration](../configuration/#page-builder).
**From screenshot** | Pictures are cut out of your screenshot.
**Placeholders** | Grey pictures. You add your own later.
**Generate** | New pictures drawn by the [image model](../getting-started/#add-an-image-model). Each one is billed by the provider.

Check that you have the right to use pictures cut out of somebody else's design.

### Choose a model

Press the gear and choose a model. The choice is used in this conversation only.
The gear is shown when you have two or more enabled models that accept images.
The plan always uses the model from the **Section-Plan Model** setting, if one is
set.

### Undo build

Press **Undo build** under the result. The page goes back to what it was before
this build. Only the last build can be undone. If you edited the page after the
build, the chat asks first, because these edits are lost too.

**Copy log** copies the details of the build. Send them to our support if
something went wrong.

### Generate one text field

Select an element on the page. Fields such as **Heading**, **Text**,
**Button Text** or **Alt Text** have an **AI Generate** button. The new text
replaces the old one at once, without a preview. Press Ctrl+Z to bring the old
text back.

This button needs Breeze Content Builder 1.2.3 or newer and uses your default
model.

### Save and publish

The chat never publishes anything. Content Builder saves the result as a draft
after a few seconds. Visitors see it only after you press **Publish**.

If a design has a slider, the module may create a new slider for it. You find it
in the EasySlide list and can edit it there.

### Example requests

-   "A page about our delivery and returns: a short intro, three columns with
    delivery options, a FAQ with six questions"
-   "Add a dark banner with a button to the sale category at the top"
-   "Add a section with 4 products from Bags under the first banner"
-   "Rewrite all texts in a friendlier tone"
-   "Make the banner full width"
-   "Remove the last section"
