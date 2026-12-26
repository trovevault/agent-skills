---
name: mcp-tool-description-optimizer
description: Optimizes MCP tool descriptions and input schemas with scores, risks, rewrites, and warnings. Export data, run via API, schedule and monitor runs, or integrate with other tools.
---

# MCP Tool Description Optimizer (`trovevault/mcp-tool-description-optimizer`)

> **Vertical:** Agent-to-Agent & MCP Infrastructure  
> **Apify Store:** https://apify.com/trovevault/mcp-tool-description-optimizer?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=mcp-tool-description-optimizer  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/mcp-tool-description-optimizer`

## When to use this skill
Use `trovevault/mcp-tool-description-optimizer` whenever a user or agent needs to:
- Optimizes MCP tool descriptions and input schemas with scores, risks, rewrites, and warnings. Export data, run via API, schedule and monitor runs, or integrate with other tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-mcp-tool-description-optimizer": {
      "url": "https://mcp.apify.com/?actors=trovevault/mcp-tool-description-optimizer"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~mcp-tool-description-optimizer/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
