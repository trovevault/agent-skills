---
name: ai-commerce-agent-readiness-auditor
description: Audits e-commerce sites for AI-agent shopping readiness with machine access, product schema, search, cart, policy, task friction, and fixes.
---

# AI Commerce Agent Readiness Auditor (`trovevault/ai-commerce-agent-readiness-auditor`)

> **Vertical:** RegTech, Legal & EU Compliance  
> **Apify Store:** https://apify.com/trovevault/ai-commerce-agent-readiness-auditor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ai-commerce-agent-readiness-auditor  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/ai-commerce-agent-readiness-auditor`

## When to use this skill
Use `trovevault/ai-commerce-agent-readiness-auditor` whenever a user or agent needs to:
- Audits e-commerce sites for AI-agent shopping readiness with machine access, product schema, search, cart, policy, task friction, and fixes.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-ai-commerce-agent-readiness-auditor": {
      "url": "https://mcp.apify.com/?actors=trovevault/ai-commerce-agent-readiness-auditor"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~ai-commerce-agent-readiness-auditor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
