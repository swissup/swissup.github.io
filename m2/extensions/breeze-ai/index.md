---
layout: default
title: Breeze AI
description: AI page builder, content generation and translation for Magento 2 — pages, products and categories, powered by OpenAI, Claude or Gemini
keywords: magento 2 ai, ai page builder, ai content generation, ai translation, breeze ai, openai, claude, gemini
category: Breeze AI
extension_id: breeze-ai
---

# Breeze AI

AI assistant for the Magento 2 admin. It builds pages, writes texts and
translates them. It works with OpenAI, Anthropic Claude and Google Gemini. You
use your own API key and pay the AI provider directly.

### What it does

-   **[Builds pages in a chat](ai-chat/).** Describe a page or attach a
    screenshot of a design, check the plan, and get a page in Breeze Content
    Builder. Add, change, move and remove sections the same way.
-   **[Shows your real products](ai-chat/#show-real-products).** Ask for "a
    section with our jackets", and the section is filled from your catalog.
-   **[Translates a page to another store view](translate-page/).** The
    translation is a separate, disabled page that you review first.
-   **[Writes product and category texts](product-category-content/).** Buttons
    next to the fields generate or translate one text at a time.
-   **[Works on many items at once](bulk-action/).** Generate or translate texts
    for many products and categories, or build many pages, in the background.
-   **[Keeps the old values](run-history/).** See what a bulk run changed and
    restore a field, a product or the whole run.
-   **[Speaks to AI agents](ai-agents/).** `llms.txt`, `ai-plugin.json` and an
    MCP server for tools such as Claude Code.

### Contents

 1. [Installation](installation/)
 2. [Getting started](getting-started/)
 3. [Breeze AI Chat](ai-chat/)
 4. [Translate a page to another store view](translate-page/)
 5. [Product and category content](product-category-content/)
 6. [AI Bulk Action](bulk-action/)
 7. [AI Run History](run-history/)
 8. [Configuration](configuration/)
 9. [Files for AI agents and MCP server](ai-agents/)
10. [Known limits](known-limits/)
11. [Changelog](changelog/)

### Quick start

 1. [Install](installation/) the module.
 2. Go to **Swissup > Breeze AI > Models**, press **Add New Model**, choose a
    provider and a model, paste your API key, set **Enabled** and
    **Set as Default** to **Yes**, and save.
 3. Open a CMS page in Content Builder and press **Breeze AI Chat**, or open a
    product and press **AI Generate** next to a field.

[Getting started](getting-started/) explains each step.

### Requirements

-   Magento 2.4.x
-   PHP 8.2 or newer
-   `swissup/module-core`
-   An API key of at least one provider: OpenAI, Claude or Gemini
-   Breeze Content Builder, for the chat, page translation and page building.
    Version 1.3.0 or newer is recommended. Product and category texts work
    without it.

### Support

-   **Issues**: [GitHub Issues](https://github.com/breezefront/module-breeze-ai/issues)
-   **Source Code**: [GitHub Repository](https://github.com/breezefront/module-breeze-ai)
