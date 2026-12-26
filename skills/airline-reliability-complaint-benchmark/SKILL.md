---
name: airline-reliability-complaint-benchmark
description: Rank U.S. airlines by on-time performance, cancellations, complaints, and mishandled baggage using the latest official DOT report.
---

# Airline Reliability & Complaint Benchmark (`trovevault/airline-reliability-complaint-benchmark`)

> **Vertical:** Sales Ops & Revenue Intelligence  
> **Apify Store:** https://apify.com/trovevault/airline-reliability-complaint-benchmark?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=airline-reliability-complaint-benchmark  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/airline-reliability-complaint-benchmark`

## When to use this skill
Use `trovevault/airline-reliability-complaint-benchmark` whenever a user or agent needs to:
- Rank U.S. airlines by on-time performance, cancellations, complaints, and mishandled baggage using the latest official DOT report.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-airline-reliability-complaint-benchmark": {
      "url": "https://mcp.apify.com/?actors=trovevault/airline-reliability-complaint-benchmark"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~airline-reliability-complaint-benchmark/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
