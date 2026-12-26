---
name: e-commerce-tech-stack-detector
description: "Instantly detect which e-commerce platform any online store is running and which apps and technologies are installed, all from a simple URL input. No API key required. Use when the user asks for this data or task, or mentions E-Commerce Tech Stack Detector."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/e-commerce-tech-stack-detector
---

# E-Commerce Tech Stack Detector

Runs the `trovevault/e-commerce-tech-stack-detector` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/e-commerce-tech-stack-detector?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=e-commerce-tech-stack-detector).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `startUrls` (array, required): Homepage URLs of e-commerce stores to analyse. Use the store homepage, not a product, category, or checkout page.
- `proxyConfiguration` (object): Optional proxy settings. Use Apify Residential proxies if stores block datacenter IPs.

Example:
```json
{
  "startUrls": [
    {
      "url": "https://www.allbirds.com"
    },
    {
      "url": "https://www.brooklinen.com"
    },
    {
      "url": "https://www.kyliecosmetics.com"
    }
  ]
}
```

## Output
Each result can include: `url`, `domain`, `platform`, `platformConfidence`, `totalAppsDetected`, `allApps`, `scrapedAt`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/e-commerce-tech-stack-detector"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~e-commerce-tech-stack-detector/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "startUrls": [
    {
      "url": "https://www.allbirds.com"
    },
    {
      "url": "https://www.brooklinen.com"
    },
    {
      "url": "https://www.kyliecosmetics.com"
    }
  ]
}'
```
