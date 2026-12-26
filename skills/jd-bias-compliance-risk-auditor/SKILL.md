---
name: jd-bias-compliance-risk-auditor
description: Audits job descriptions for bias, pay transparency, location clarity, legal-risk signals, rewrites, and evidence. Export data, run via API, schedule and monitor runs, or integrate with other tools.
---

# Job Description Bias And Risk Auditor (`trovevault/jd-bias-compliance-risk-auditor`)

> **Vertical:** RegTech, Legal & EU Compliance  
> **Apify Store:** https://apify.com/trovevault/jd-bias-compliance-risk-auditor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=jd-bias-compliance-risk-auditor  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/jd-bias-compliance-risk-auditor`

## When to use this skill
Use `trovevault/jd-bias-compliance-risk-auditor` whenever a user or agent needs to:
- Audits job descriptions for bias, pay transparency, location clarity, legal-risk signals, rewrites, and evidence. Export data, run via API, schedule and monitor runs, or integrate with other tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-jd-bias-compliance-risk-auditor": {
      "url": "https://mcp.apify.com/?actors=trovevault/jd-bias-compliance-risk-auditor"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~jd-bias-compliance-risk-auditor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
