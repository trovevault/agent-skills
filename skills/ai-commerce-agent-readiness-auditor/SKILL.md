---
name: ai-commerce-agent-readiness-auditor
description: "Audits e-commerce sites for AI-agent shopping readiness with machine access, product schema, search, cart, policy, task friction, and fixes. Use when the user asks for this data or task, or mentions AI Commerce Agent Readiness Auditor."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/ai-commerce-agent-readiness-auditor
---

# AI Commerce Agent Readiness Auditor

Runs the `trovevault/ai-commerce-agent-readiness-auditor` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/ai-commerce-agent-readiness-auditor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ai-commerce-agent-readiness-auditor).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `startUrls` (array, required): One or more public e-commerce site URLs to audit. Use homepages or storefront entry points for the clearest signal. The actor runs browser-based checks and returns a readiness score with evidence and recommended fixes.
- `shoppingTasks` (array): Natural-language shopping jobs to test. Use tasks that match how a shopper or AI agent would ask for products, policies, or purchase help. Keep the list short for routine monitoring.
- `proxyConfiguration` (object): Proxy settings for browser visits. Leave disabled for open stores. Enable Apify Proxy when a store blocks datacenter traffic, returns 403 or 429, or shows regional shopping flows only from specific locations.

Example:
```json
{
  "startUrls": [
    {
      "url": "https://demo.saleor.io/",
      "label": "Saleor demo storefront"
    }
  ],
  "shoppingTasks": [
    "Find a product suitable as a gift",
    "Find shipping or delivery information"
  ]
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/ai-commerce-agent-readiness-auditor"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~ai-commerce-agent-readiness-auditor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "startUrls": [
    {
      "url": "https://demo.saleor.io/",
      "label": "Saleor demo storefront"
    }
  ],
  "shoppingTasks": [
    "Find a product suitable as a gift",
    "Find shipping or delivery information"
  ]
}'
```
