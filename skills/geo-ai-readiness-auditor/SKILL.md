---
name: geo-ai-readiness-auditor
description: Audit any domain for Generative Engine Optimization (GEO): llms.txt, AI crawler robots.txt rules, Schema.org JSON-LD, and JS-off readability.
---

# GEO & AI-Readiness Auditor (`trovevault/geo-ai-readiness-auditor`)

> **Vertical:** RegTech, Legal & EU Compliance  
> **Apify Store:** https://apify.com/trovevault/geo-ai-readiness-auditor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=geo-ai-readiness-auditor  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/geo-ai-readiness-auditor`

## When to use this skill
Use `trovevault/geo-ai-readiness-auditor` whenever a user or agent needs to:
- Audit any domain for Generative Engine Optimization (GEO): llms.txt, AI crawler robots.txt rules, Schema.org JSON-LD, and JS-off readability.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-geo-ai-readiness-auditor": {
      "url": "https://mcp.apify.com/?actors=trovevault/geo-ai-readiness-auditor"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~geo-ai-readiness-auditor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
