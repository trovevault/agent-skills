---
name: eu-withdrawal-button-auditor
description: "Audits websites for observable EU withdrawal-button risk signals, including withdrawal function visibility, confirmation flow, acknowledgement signals, friction, findings, and evidence. Use when the user asks for this data or task, or mentions EU Withdrawal Button Compliance Auditor."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/eu-withdrawal-button-auditor
---

# EU Withdrawal Button Compliance Auditor

Runs the `trovevault/eu-withdrawal-button-auditor` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/eu-withdrawal-button-auditor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=eu-withdrawal-button-auditor).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `startUrls` (array, required): One or more public website URLs to audit. Use homepages for full-site triage, or specific checkout, account, subscription, terms, cancellation, or withdrawal pages when you already know the relevant flow.
- `proxyConfiguration` (object): Proxy settings for browser visits. Leave disabled for open websites. Enable Apify Proxy when a target blocks datacenter traffic, shows regional EU behavior only from specific locations, or returns 403, 429, CAPTCHA, or...

Example:
```json
{
  "startUrls": [
    {
      "url": "https://example.com/",
      "label": "Example website"
    }
  ]
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/eu-withdrawal-button-auditor"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~eu-withdrawal-button-auditor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "startUrls": [
    {
      "url": "https://example.com/",
      "label": "Example website"
    }
  ]
}'
```
