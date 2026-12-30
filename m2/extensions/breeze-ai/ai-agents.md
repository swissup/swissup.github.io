---
layout: default
title: Files for AI agents and MCP server
description: llms.txt, ai-plugin.json and the MCP server of Breeze AI
keywords: llms.txt magento, ai-plugin.json, mcp server magento, claude code magento
category: Breeze AI
---

# Files for AI agents and MCP server

Breeze AI helps AI tools work with your store. Two small files tell them what the store has.
The MCP server lets your own tools, such as Claude Code, use the module.

* TOC
{:toc}

### llms.txt

`https://your-store.com/llms.txt` is a text file for AI agents. It has the name of your store
and examples of how to read your catalog with GraphQL. It has no customer data and no orders.

### ai-plugin.json

`https://your-store.com/.well-known/ai-plugin.json` describes the store for AI plugins: its
name, a description and the address of GraphQL.

### Turn a file off

Both files are on by default. To turn one off, go to
**Stores > Configuration > Swissup > Breeze AI > Files For AI Agents**, choose the store view
at the top if you need only one, set the file to **No** and flush the cache.

Or use the command line:

```bash
bin/magento config:set swissup_breezeai/ai_files/llms_txt 0
bin/magento config:set swissup_breezeai/ai_files/ai_plugin 0
bin/magento cache:flush
```

Turn ours off if another extension makes its own `llms.txt`.

### Mage-OS AEO

If the Mage-OS AEO module serves `llms.txt`, Breeze AI steps aside by itself. A message in the
admin tells you which module serves the file.

### MCP server

This part is for developers. MCP is a standard way to connect AI tools to other programs. The
server works at `https://your-store.com/rest/V1/breezeai/mcp`. For one store view use
`https://your-store.com/rest/<store_code>/V1/breezeai/mcp`.

#### Set up

Magento 2.4.4 and newer must be told to accept integration tokens:

```bash
bin/magento config:set oauth/consumer/enable_integration_as_bearer 1
bin/magento cache:flush
```

Then create a token:

```bash
bin/magento breezeai:mcp:setup
```

The command prints a ready line for Claude Code and an example for `.mcp.json`. The line looks
like this:

```bash
claude mcp add magento --transport http https://your-store.com/rest/V1/breezeai/mcp --header "Authorization: Bearer <token>"
```

Keep the token secret. Anyone who has it can use the server and spend your AI credit. To cancel
it, open **System > Extensions > Integrations**.

#### Tools

Tool | What it does | Saves changes
-----|--------------|--------------
`generate` | Writes a text for a product, category or page | No
`translate` | Translates a field | Only when it translates to all store views at once
`build_page` | Builds a page for Content Builder and returns it | No
`list_prompts` | Lists saved prompts | No
`graphql` | Reads the catalog with a GraphQL query | No, read only

#### Turn it off

```bash
bin/magento config:set swissup_breezeai/mcp/enabled 0
bin/magento cache:flush
```
