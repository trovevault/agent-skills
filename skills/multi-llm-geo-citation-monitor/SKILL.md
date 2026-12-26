---
name: multi-llm-geo-citation-monitor
description: Track brand mentions, domain citations, and competitor Share-of-Voice across OpenAI, Gemini, and Perplexity using BYOK API keys.
---

# Multi-LLM Brand Citation & Share-of-Voice Tracker (GEO Monitor) (`trovevault/multi-llm-geo-citation-monitor`)

> **Vertical:** Agent-to-Agent & MCP Infrastructure  
> **Apify Store:** https://apify.com/trovevault/multi-llm-geo-citation-monitor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=multi-llm-geo-citation-monitor  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/multi-llm-geo-citation-monitor`

## When to use this skill
Use `trovevault/multi-llm-geo-citation-monitor` whenever a user or agent needs to:
- Track brand mentions, domain citations, and competitor Share-of-Voice across OpenAI, Gemini, and Perplexity using BYOK API keys.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-multi-llm-geo-citation-monitor": {
      "url": "https://mcp.apify.com/?actors=trovevault/multi-llm-geo-citation-monitor"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~multi-llm-geo-citation-monitor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
