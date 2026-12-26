---
name: email-subject-line-evaluator
description: Compare and rank email subject lines by clarity, specificity, attention, mobile fit, trust, and context, then generate a controlled A/B test pair.
---

# Email Subject Line A/B Test Evaluator (`trovevault/email-subject-line-evaluator`)

> **Vertical:** Agent-to-Agent & MCP Infrastructure  
> **Apify Store:** https://apify.com/trovevault/email-subject-line-evaluator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=email-subject-line-evaluator  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/email-subject-line-evaluator`

## When to use this skill
Use `trovevault/email-subject-line-evaluator` whenever a user or agent needs to:
- Compare and rank email subject lines by clarity, specificity, attention, mobile fit, trust, and context, then generate a controlled A/B test pair.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-email-subject-line-evaluator": {
      "url": "https://mcp.apify.com/?actors=trovevault/email-subject-line-evaluator"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~email-subject-line-evaluator/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
