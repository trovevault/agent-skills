---
name: email-list-hygiene
description: Validate and clean email lists before sending campaigns. Checks format validity, MX records, disposable domains, role-based addresses, and domain blacklists — with one record per email and full breakdown of every check performed.
---

# Email List Hygiene (`trovevault/email-list-hygiene`)

> **Vertical:** Sales Ops & Revenue Intelligence  
> **Apify Store:** https://apify.com/trovevault/email-list-hygiene?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=email-list-hygiene  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/email-list-hygiene`

## When to use this skill
Use `trovevault/email-list-hygiene` whenever a user or agent needs to:
- Validate and clean email lists before sending campaigns. Checks format validity, MX records, disposable domains, role-based addresses, and domain blacklists — with one record per email and full breakdown of every check performed.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-email-list-hygiene": {
      "url": "https://mcp.apify.com/?actors=trovevault/email-list-hygiene"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~email-list-hygiene/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
