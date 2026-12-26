---
name: wallapop-product-scraper
description: "Extract Wallapop listings, prices, coordinates, shipping flags, images, and seller info across Spain, Italy, Portugal, UK, and France by keyword or direct URL. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions Wallapop Product Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/wallapop-product-scraper
---

# Wallapop Product Scraper

Runs the `trovevault/wallapop-product-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/wallapop-product-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=wallapop-product-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `searchTerms` (array): Keywords to search on Wallapop across each selected country market. What it does: runs a keyword search for each term in every selected country. Format: one keyword or phrase per line.
- `searchUrls` (array): Direct Wallapop search URLs or individual item detail URLs to scrape alongside or instead of keyword searches. What it does: extracts listings directly from pasted Wallapop URLs while preserving URL filters.
- `countries` (array): Wallapop country markets to query for each search term. What it does: runs every keyword against all selected markets with localized currency and headers. Format: select one or more countries.
- `minPrice` (integer): Lower bound for listing sale price in the local market currency (EUR or GBP). What it does: excludes listings priced below this threshold on keyword searches. Format: non-negative integer.
- `maxPrice` (integer): Upper bound for listing sale price in the local market currency (EUR or GBP). What it does: excludes listings priced above this threshold on keyword searches. Format: positive integer greater than or equal to minPrice.
- `sortBy` (string): Sort order applied to Wallapop keyword search results. What it does: controls how Wallapop ranks returned listings. Format: enum value. Examples: most_relevance, newest, price_low_to_high, or price_high_to_low.
- `maxResultsPerSearch` (integer): Maximum number of unique listings to collect per keyword and country or per direct search URL. What it does: caps pagination to control runtime and cost. Format: positive integer between 1 and 2000.
- `proxyConfiguration` (object): Optional Apify Proxy settings used as an automatic fallback when direct requests receive HTTP 403 or 429. What it does: routes blocked requests through Apify Proxy. Format: standard Apify proxyConfiguration JSON object.

Example:
```json
{
  "searchTerms": [
    "iphone 15"
  ],
  "countries": [
    "es"
  ],
  "maxResultsPerSearch": 50
}
```

## Output
Each result can include: `title`, `price`, `currency`, `featuredImage`, `url`, `description`, `country`, `location`, `shippingAllowed`, `reserved`, `scrapedAt`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/wallapop-product-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~wallapop-product-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "searchTerms": [
    "iphone 15"
  ],
  "countries": [
    "es"
  ],
  "maxResultsPerSearch": 50
}'
```
