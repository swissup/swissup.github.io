---
layout: default
title: AI Run History
description: See what an AI bulk run changed and restore the old values
keywords: restore ai changes, undo bulk ai, value backup magento
category: Breeze AI
---

# AI Run History

Before a bulk run changes a text, the module saves the old one. You can see what was
changed and bring it back. Go to **Swissup > Breeze AI > AI Run History**.

![AI Run History](/images/m2/breeze-ai/run-history.png)

* TOC
{:toc}

### What is recorded

Recorded | Not recorded
---------|-------------
Product and category fields changed by [AI Bulk Action](../bulk-action/) | Texts from the **AI Generate** and **AI Translate** buttons next to fields
Image labels and customizable options changed by a bulk translation | Pages built or translated by AI. Use drafts and versions in Content Builder.
Restores, so you can undo them | Runs made while the backup was off

### Restore old values

What | How
-----|----
The whole run | **Restore Run** in the list of runs
One product or category | **What It Changed**, then **Restore Whole Entity**
Several fields | **What It Changed**, tick the rows, then **Restore Selected Fields**
One field | **What It Changed**, then **Restore** in the row

Press **Full Value** to read a long text before you restore it.

> **Please note:** the old value replaces what is in the field **now**. If somebody
> edited the text by hand after the run, this edit is replaced too.

The restore works in the background, like a bulk run, and may take some time.

### Undo a restore

A restore is saved in the history as a separate run. Find it at the top of the list and
restore it.

### How long values are kept

By default the module keeps the last 5 versions of each field for 90 days. Change this in
the [configuration](../configuration/#value-backup). Old values are removed once a day.
