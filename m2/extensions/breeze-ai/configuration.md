---
layout: default
title: Configuration
description: All settings of the Breeze AI module
keywords: breeze ai configuration, breeze ai settings
category: Breeze AI
---

# Configuration

Go to **Stores > Configuration > Swissup > Breeze AI**. AI models and keys are not here,
they are in **Swissup > Breeze AI > Models**.

Flush the Magento cache after you change a setting.

* TOC
{:toc}

### General

Setting | Default | Description
--------|---------|------------
**Enabled** | Yes | **No** hides the menu, the buttons and the chat, and turns off the MCP server and the files for AI agents. Runs that wait in the queue end without any work. **AI Run History** stays available, so you can still restore old texts.
**Default Timeout Per AI Request (seconds)** | 180 | How long to wait for an answer. You can set another value for each model.

### MCP Server

See [MCP server](../ai-agents/#mcp-server). Can differ by store view.

Setting | Default | Description
--------|---------|------------
**Enabled** | Yes | Turns the MCP server on or off.
**GraphQL Endpoint Override** | empty | Only for servers where the usual GraphQL address does not work from inside.

### Files For AI Agents

See [files for AI agents](../ai-agents/). Can differ by store view.

Setting | Default | Description
--------|---------|------------
**Serve /llms.txt** | Yes | Turns this file on or off.
**Serve /.well-known/ai-plugin.json** | Yes | Turns this file on or off.

### Bulk Runs

Setting | Default | Description
--------|---------|------------
**Declare an Operation Interrupted After (minutes)** | 120 | An item that got no result in this time is marked as failed. `0` turns this off.

### Value Backup

Setting | Default | Description
--------|---------|------------
**Enabled** | Yes | Saves old texts before a bulk run changes them. Without it a run cannot be restored.
**Keep Versions Per Field** | 5 | `0` keeps all versions.
**Keep For (days)** | 90 | `0` keeps them forever.

### Page Builder

These settings are for pages built by the [chat](../ai-chat/) and by
[AI Bulk Action](../bulk-action/#build-landing-page). All of them except
**Keep Unused Images For** can differ by store view. A page that belongs to several store
views uses the default values.

Setting | Default | Description
--------|---------|------------
**Take Images From The Screenshot** | Yes | Cuts pictures out of the screenshot you attach. With **No** you get placeholders.
**Maximum Images Per Page** | 8 | `0` means no limit.
**Keep Unused Images For (days)** | 30 | Pictures that no page uses are deleted after this time. `0` keeps them forever.
**Widgets The Builder May Place** | empty | Widgets the AI may use on pages, for example a testimonials slider. When empty, the AI uses only Content Builder elements. Choose just the few you need: each one makes requests longer and more expensive.
**Section-Plan Model** | empty | The model for the plan. When empty, the plan uses the same model as the build.

### Page Builder: Generated Images

Setting | Default | Description
--------|---------|------------
**Generate Images** | Yes | Nothing is drawn until you choose a model below.
**Image Generation Model** | empty | See [how to add an image model](../getting-started/#add-an-image-model).
**Quality** | Medium | Better quality costs more. Roughly $0.01, $0.04 and $0.17 per picture for low, medium and high. Check the current price at your provider.
**Maximum Generated Pictures Per Page** | 3 | The rest are placeholders.
**Maximum Generated Icons Per Page** | 4 | The rest are placeholders.
**Price Per Image (USD)** | empty | Used in the usage log only.
**Timeout Per Image (seconds)** | 60 | How long to wait for one picture.

### Usage log and costs

Each paid request is written to `var/log/breezeai_usage.log`: the provider, the model, the
number of tokens, the time and the cost. The cost is an estimate from known prices. For your
own prices fill in **Input Price per 1M Tokens** and **Output Price per 1M Tokens** in the
**Advanced** group of the model. The exact amount is in your account at the provider.
