---
name: e-commerce-store-data-enricher
description: "Takes a list of e-commerce store domains and extracts comprehensive public data from each store, including merchant info, contact details, social media profiles, platform detection, and more. Use when the user asks for this data or task, or mentions E-commerce Store Data Enricher."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/e-commerce-store-data-enricher
---

# E-commerce Store Data Enricher

Runs the `trovevault/e-commerce-store-data-enricher` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/e-commerce-store-data-enricher?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=e-commerce-store-data-enricher).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `domains` (array, required): List of e-commerce store domains to enrich. Enter domains without the https:// prefix (e.g., allbirds.com, gymshark.com).
- `platforms` (array): Only return stores running on the selected e-commerce platforms. Leave empty to return all stores regardless of platform.
- `maxConcurrency` (integer): How many store domains to process in parallel. Higher values make the run faster but use more memory. Recommended: 5-10 for most runs, up to 50 for large batches.

Example:
```json
{
  "domains": [
    "chubbiesshorts.com",
    "tentree.com",
    "ruggable.com"
  ]
}
```

## Output
Each result can include: `merchantName`, `domain`, `leadScore`, `hasDirectContact`, `ecommercePlatform`, `country`, `industry`, `productCount`, `socialCount`, `creationDate`, `emails`, `phones`, `platformSubdomain`, `facebook`, `instagram`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/e-commerce-store-data-enricher"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~e-commerce-store-data-enricher/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "domains": [
    "chubbiesshorts.com",
    "tentree.com",
    "ruggable.com"
  ]
}'
```
