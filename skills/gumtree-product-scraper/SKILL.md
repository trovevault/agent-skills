---
name: gumtree-product-scraper
description: "Extract Gumtree UK classifieds listings, GBP prices, descriptions, locations, and images by keyword or direct URL. Export structured datasets to JSON, CSV, Excel, or API. Use when the user asks for this data or task, or mentions Gumtree Product Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/gumtree-product-scraper
---

# Gumtree Product Scraper

Runs the `trovevault/gumtree-product-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/gumtree-product-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=gumtree-product-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `searchTerms` (array): Keywords to search on Gumtree UK. What it does: runs a keyword search for each term. Format: one keyword or phrase per line. Examples: iphone, nintendo switch, road bike, or dyson vacuum.
- `searchUrls` (array): Direct Gumtree UK search, category, or listing detail URLs to scrape alongside or instead of keyword searches. What it does: extracts listings directly from pasted Gumtree URLs while preserving URL filters.
- `minPrice` (integer): Lower bound for listing sale price in GBP. What it does: excludes listings priced below this threshold on keyword searches. Format: non-negative integer. Examples: 50, 150, 300, or leave empty for no minimum.
- `maxPrice` (integer): Upper bound for listing sale price in GBP. What it does: excludes listings priced above this threshold on keyword searches. Format: positive integer greater than or equal to minPrice.
- `sortBy` (string): Sort order applied to Gumtree keyword search results. What it does: controls how Gumtree ranks returned listings. Format: enum value. Examples: date, price_lowest_first, price_highest_first, or distance. Default: date.
- `maxResultsPerSearch` (integer): Maximum number of unique listings to collect per keyword or direct search URL. What it does: caps pagination to control runtime and cost. Format: positive integer between 1 and 2000. Examples: 20, 60, 100, or 500.
- `proxyConfiguration` (object): Optional Apify Proxy settings for routing requests. What it does: routes requests through Apify Proxy when enabled. Format: standard Apify proxyConfiguration JSON object. Default: {"useApifyProxy": false}.
- `maxConcurrency` (integer): Maximum number of parallel HTTP requests processed by the crawler. What it does: limits concurrent connections to avoid rate limiting. Format: positive integer between 1 and 20. Default: 5.

Example:
```json
{
  "searchTerms": [
    "iphone"
  ],
  "maxResultsPerSearch": 20
}
```

## Output
Each result can include: `title`, `price`, `currency`, `formattedPrice`, `url`, `featuredImage`, `description`, `country`, `location`, `postedAt`, `images`, `id`, `platform`, `searchTerm`, `scrapedAt`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/gumtree-product-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~gumtree-product-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "searchTerms": [
    "iphone"
  ],
  "maxResultsPerSearch": 20
}'
```
