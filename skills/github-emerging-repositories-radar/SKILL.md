---
name: github-emerging-repositories-radar
description: Find and prioritize public GitHub repositories using topic fit, adoption, activity, maintenance, license, and momentum signals.
---

# GitHub Emerging Repositories Radar (`trovevault/github-emerging-repositories-radar`)

> **Vertical:** Sales Ops & Revenue Intelligence  
> **Apify Store:** https://apify.com/trovevault/github-emerging-repositories-radar?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=github-emerging-repositories-radar  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/github-emerging-repositories-radar`

## When to use this skill
Use `trovevault/github-emerging-repositories-radar` whenever a user or agent needs to:
- Find and prioritize public GitHub repositories using topic fit, adoption, activity, maintenance, license, and momentum signals.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-github-emerging-repositories-radar": {
      "url": "https://mcp.apify.com/?actors=trovevault/github-emerging-repositories-radar"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~github-emerging-repositories-radar/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
