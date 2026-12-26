---
name: mcp-server-risk-auditor
description: Audits MCP server manifests for tool, permission, credential, prompt-injection, exfiltration, and execution risks. Export data, run via API, schedule and monitor runs, or integrate with other tools.
---

# MCP Server Risk Auditor (`trovevault/mcp-server-risk-auditor`)

> **Vertical:** Agent-to-Agent & MCP Infrastructure  
> **Apify Store:** https://apify.com/trovevault/mcp-server-risk-auditor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=mcp-server-risk-auditor  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/mcp-server-risk-auditor`

## When to use this skill
Use `trovevault/mcp-server-risk-auditor` whenever a user or agent needs to:
- Audits MCP server manifests for tool, permission, credential, prompt-injection, exfiltration, and execution risks. Export data, run via API, schedule and monitor runs, or integrate with other tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-mcp-server-risk-auditor": {
      "url": "https://mcp.apify.com/?actors=trovevault/mcp-server-risk-auditor"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~mcp-server-risk-auditor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
