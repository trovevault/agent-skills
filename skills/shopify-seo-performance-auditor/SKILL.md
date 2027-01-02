---
name: shopify-seo-performance-auditor
description: "Audits public Shopify stores for prioritized technical SEO, canonical, duplicate-content, structured-data, image, Lighthouse, and third-party bloat findings. Use when the user asks for this data or task, or mentions Shopify SEO & Performance Auditor."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/shopify-seo-performance-auditor
---

# Shopify SEO & Performance Auditor

Runs the `trovevault/shopify-seo-performance-auditor` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/shopify-seo-performance-auditor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=shopify-seo-performance-auditor).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `startUrls` (array, required): One to ten public Shopify storefront homepages to audit. Examples: https://www.deathwishcoffee.com and https://shop.example.com. The actor deduplicates URLs and samples public templates without Shopify admin access.
- `maxPagesPerStore` (integer): Maximum representative pages audited per store, from 5 to 500. The five-page quick audit measures Lighthouse on the homepage; larger audits measure up to three templates. Default: 25 pages.
- `proxyConfiguration` (object): Controls network access. Leave disabled for open stores. Enable Apify Proxy only when a storefront returns access-denied, rate-limit, or region-specific responses. Default: disabled.

Example:
```json
{
  "startUrls": [
    {
      "url": "https://www.deathwishcoffee.com",
      "label": "Public Shopify storefront"
    }
  ],
  "maxPagesPerStore": 5
}
```

## Output
Each result can include: `recordType`, `storeUrl`, `healthScore`, `grade`, `categoryScores`, `priority`, `category`, `severity`, `issueCode`, `issue`, `affectedPages`, `affectedPercent`, `sampleUrls`, `pageTypes`, `evidence`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/shopify-seo-performance-auditor"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~shopify-seo-performance-auditor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "startUrls": [
    {
      "url": "https://www.deathwishcoffee.com",
      "label": "Public Shopify storefront"
    }
  ],
  "maxPagesPerStore": 5
}'
```
