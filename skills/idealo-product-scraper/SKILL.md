---
name: idealo-product-scraper
description: "Extract Idealo product listings, prices, offer counts, brands, categories, ratings, and images across 6 European Idealo marketplaces by keyword or direct URL. Use when the user asks for this data or task, or mentions Idealo Product Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/idealo-product-scraper
---

# Idealo Product Scraper

Runs the `trovevault/idealo-product-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/idealo-product-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=idealo-product-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `searchTerms` (array): Keywords to search on Idealo across each selected country market. What it does: runs a keyword search for each term in every selected Idealo domain. Format: one keyword or phrase per line.
- `searchUrls` (array): Direct Idealo search, category, or product detail URLs to scrape alongside or instead of keyword searches. What it does: extracts products directly from pasted Idealo URLs while preserving URL filters.
- `countries` (array): Idealo country markets to query for each search term. What it does: runs every keyword against all selected European Idealo domains with localized currency and headers. Format: select one or more countries.
- `minPrice` (integer): Lower bound for product price in the local market currency (EUR or GBP). What it does: excludes products priced below this threshold. Format: non-negative integer. Examples: 50, 200, 500, or leave empty for no minimum.
- `maxPrice` (integer): Upper bound for product price in the local market currency (EUR or GBP). What it does: excludes products priced above this threshold. Format: positive integer greater than or equal to minPrice.
- `sortBy` (string): Sort order applied to Idealo search results. What it does: controls how returned products are ordered. Format: enum value. Examples: relevance, discount, price_asc, price_desc, or newest. Default: relevance.
- `maxResultsPerSearch` (integer): Maximum number of unique products to collect per keyword and country or per direct search URL. What it does: caps pagination to control runtime and cost. Format: positive integer between 1 and 2000.
- `proxyConfiguration` (object): Optional Apify Proxy settings used as an automatic fallback if direct requests receive HTTP 403 or 429. What it does: routes blocked requests through Apify Proxy. Format: standard Apify proxyConfiguration JSON object.
- `maxConcurrency` (integer): Maximum number of parallel HTTP requests. What it does: controls crawl speed and rate limit pressure. Format: integer between 1 and 20. Examples: 3, 5, or 10. Default: 5.

Example:
```json
{
  "searchTerms": [
    "iphone 16"
  ],
  "countries": [
    "de"
  ],
  "maxResultsPerSearch": 20
}
```

## Output
Each result can include: `title`, `price`, `currency`, `formattedPrice`, `url`, `featuredImage`, `description`, `country`, `brand`, `category`, `rating`, `reviewCount`, `offerCount`, `id`, `platform`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/idealo-product-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~idealo-product-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "searchTerms": [
    "iphone 16"
  ],
  "countries": [
    "de"
  ],
  "maxResultsPerSearch": 20
}'
```
