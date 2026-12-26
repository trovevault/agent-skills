---
name: instacart-scraper
description: "Extract Instacart.com grocery product listings, USD prices, sizes, brands, retailer names, and images by keyword or direct URL. Use when the user asks for this data or task, or mentions Instacart Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/instacart-scraper
---

# Instacart Scraper

Runs the `trovevault/instacart-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/instacart-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=instacart-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `searchTerms` (array): Keywords or product names to search on Instacart. What it does: runs a cross-retailer keyword search on instacart.com in USD. Format: one keyword or phrase per line. Examples: milk, organic eggs, avocados, olive oil.
- `searchUrls` (array): Direct Instacart search, store, or product detail URLs to scrape alongside or instead of keyword searches. What it does: extracts products directly from the provided Instacart URLs.
- `minPrice` (number): Lower bound for product price in USD. What it does: excludes products priced below this threshold. Format: non-negative number. Examples: 2, 5.5, or leave empty for no minimum. Default: unset.
- `maxPrice` (number): Upper bound for product price in USD. What it does: excludes products priced above this threshold. Format: positive number greater than or equal to minPrice. Examples: 15, 50, or leave empty for no maximum.
- `maxResultsPerSearch` (integer): Maximum number of unique products to collect per search term or direct Instacart URL. What it does: caps product expansion to control runtime and cost. Format: positive integer between 1 and 2000.
- `proxyConfiguration` (object): Optional Apify Proxy settings for routing requests. What it does: routes requests through Apify Proxy when enabled. Format: standard Apify proxyConfiguration JSON object. Default: {"useApifyProxy": false}.
- `maxConcurrency` (integer): Maximum number of parallel HTTP requests processed by the scraper. What it does: limits concurrent connections to avoid rate limiting. Format: positive integer between 1 and 20. Default: 5.

Example:
```json
{
  "searchTerms": [
    "milk"
  ],
  "maxResultsPerSearch": 20
}
```

## Output
Each result can include: `title`, `price`, `currency`, `formattedPrice`, `size`, `url`, `featuredImage`, `description`, `country`, `brand`, `retailer`, `retailerSlug`, `category`, `images`, `id`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/instacart-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~instacart-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "searchTerms": [
    "milk"
  ],
  "maxResultsPerSearch": 20
}'
```
