---
name: geo-ai-readiness-auditor
description: "Audit any domain for Generative Engine Optimization (GEO): llms.txt, AI crawler robots.txt rules, Schema.org JSON-LD, and JS-off readability. Use when the user asks for this data or task, or mentions GEO & AI-Readiness Auditor."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/geo-ai-readiness-auditor
---

# GEO & AI-Readiness Auditor

Runs the `trovevault/geo-ai-readiness-auditor` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/geo-ai-readiness-auditor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=geo-ai-readiness-auditor).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `domains` (array): List of domain names or full URLs to audit (for example: apify.com, https://stripe.com).
- `items` (array): Optional structured JSON array of items (strings or objects with id, domain, or url). When non-empty, this overrides the Domains list above.
- `includeMetadata` (boolean): When enabled, includes an ISO 8601 auditedAt timestamp on every result.
- `maxItems` (integer): Safety cap on how many domains to audit in a single batch run (1 to 10000).
- `timeoutMs` (integer): Per-resource HTTP fetch timeout in milliseconds (3000 to 30000).

Example:
```json
{
  "domains": [
    "apify.com",
    "stripe.com"
  ]
}
```

## Output
Each result can include: `domain`, `geoScore`, `grade`, `scoreBreakdown`, `llmsTxt`, `aiCrawlerAccess`, `schemaOrg`, `jsOffReadability`, `issues`, `recommendedFixes`, `origin`, `homepageUrl`, `id`, `auditedAt`, `runId`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/geo-ai-readiness-auditor"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~geo-ai-readiness-auditor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "domains": [
    "apify.com",
    "stripe.com"
  ]
}'
```
