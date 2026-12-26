---
name: email-domain-blacklist-checker
description: Check any domain against 15 email blacklists (Spamhaus, SURBL, SpamCop, Barracuda and more) and validate SPF, DMARC and MX records. No API keys required. Export data, run via API, schedule and monitor runs, or integrate with other tools.
---

# Email Domain Blacklist Checker (`trovevault/email-domain-blacklist-checker`)

> **Vertical:** Data Validation & Stateless ETL  
> **Apify Store:** https://apify.com/trovevault/email-domain-blacklist-checker?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=email-domain-blacklist-checker  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/email-domain-blacklist-checker`

## When to use this skill
Use `trovevault/email-domain-blacklist-checker` whenever a user or agent needs to:
- Check any domain against 15 email blacklists (Spamhaus, SURBL, SpamCop, Barracuda and more) and validate SPF, DMARC and MX records. No API keys required. Export data, run via API, schedule and monitor runs, or integrate with other tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-email-domain-blacklist-checker": {
      "url": "https://mcp.apify.com/?actors=trovevault/email-domain-blacklist-checker"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~email-domain-blacklist-checker/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
