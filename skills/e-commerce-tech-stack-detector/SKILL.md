---
name: e-commerce-tech-stack-detector
description: Instantly detect which e-commerce platform any online store is running and which apps and technologies are installed, all from a simple URL input. No API key required.
---

# E-Commerce Tech Stack Detector (`trovevault/e-commerce-tech-stack-detector`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/e-commerce-tech-stack-detector?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=e-commerce-tech-stack-detector  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/e-commerce-tech-stack-detector`

## When to use this skill
Use `trovevault/e-commerce-tech-stack-detector` whenever a user or agent needs to:
- Instantly detect which e-commerce platform any online store is running and which apps and technologies are installed, all from a simple URL input. No API key required.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-e-commerce-tech-stack-detector": {
      "url": "https://mcp.apify.com/?actors=trovevault/e-commerce-tech-stack-detector"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~e-commerce-tech-stack-detector/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
