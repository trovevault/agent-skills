---
name: job-posting-age-anomaly-detector
description: Find job postings that have stayed open unusually long in a city and function area. Returns posting age, anomaly flag, hard-to-fill signal, salary when available, and job URL.
---

# Job Posting Age Anomaly Detector (`trovevault/job-posting-age-anomaly-detector`)

> **Vertical:** Sales Ops & Revenue Intelligence  
> **Apify Store:** https://apify.com/trovevault/job-posting-age-anomaly-detector?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=job-posting-age-anomaly-detector  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/job-posting-age-anomaly-detector`

## When to use this skill
Use `trovevault/job-posting-age-anomaly-detector` whenever a user or agent needs to:
- Find job postings that have stayed open unusually long in a city and function area. Returns posting age, anomaly flag, hard-to-fill signal, salary when available, and job URL.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-job-posting-age-anomaly-detector": {
      "url": "https://mcp.apify.com/?actors=trovevault/job-posting-age-anomaly-detector"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~job-posting-age-anomaly-detector/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
