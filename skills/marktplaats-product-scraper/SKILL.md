---
name: marktplaats-product-scraper
description: "Extract Marktplaats.nl product listings, EUR prices, descriptions, cities, seller verification, attributes, and images by keyword or direct URL. Export data to JSON, CSV, or Excel, or run via API. Use when the user asks for this data or task, or mentions Marktplaats Product Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/marktplaats-product-scraper
---

# Marktplaats Product Scraper

Runs the `trovevault/marktplaats-product-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/marktplaats-product-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=marktplaats-product-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `searchTerms` (array): Keywords to search on Marktplaats.nl, one per line. What it does: runs a separate search for each keyword using the selected price range and sort order. Format: plain Dutch or international product keywords.
- `searchUrls` (array): Direct Marktplaats.nl search (/q/...), category (/l/...), or individual listing (/v/...) URLs to scrape alongside or instead of keyword searches.
- `minPrice` (number): Lower bound for listing price in EUR. What it does: excludes listings priced below this amount on keyword searches. Format: non-negative number in EUR. Examples: 50, 150, 300, or leave empty for no minimum.
- `maxPrice` (number): Upper bound for listing price in EUR. What it does: excludes listings priced above this amount on keyword searches. Format: non-negative number in EUR greater than or equal to minPrice.
- `sortBy` (string): Sort order applied to Marktplaats.nl search results. What it does: controls how Marktplaats ranks returned listings. Format: enum value. Examples: relevance, newest, oldest, price_low_to_high, or price_high_to_low.
- `maxResultsPerSearch` (integer): Maximum number of unique listings to collect per keyword or per direct search URL. What it does: caps pagination to control runtime and cost. Format: positive integer between 1 and 2000. Examples: 20, 60, 150, or 500.
- `proxyConfiguration` (object): Optional Apify Proxy settings used if direct requests are blocked or rate-limited. What it does: routes requests through Apify Proxy when enabled. Format: standard Apify proxyConfiguration JSON object.
- `maxConcurrency` (integer): Maximum number of concurrent HTTP requests. What it does: controls parallel request throughput against Marktplaats.nl. Format: positive integer between 1 and 20. Examples: 3, 5, or 10. Default: 5.

Example:
```json
{
  "searchTerms": [
    "iphone 15"
  ],
  "maxResultsPerSearch": 20
}
```

## Output
Each result can include: `title`, `price`, `currency`, `priceType`, `url`, `featuredImage`, `description`, `country`, `location`, `city`, `countryName`, `categoryId`, `sellerId`, `sellerName`, `sellerVerified`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/marktplaats-product-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~marktplaats-product-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "searchTerms": [
    "iphone 15"
  ],
  "maxResultsPerSearch": 20
}'
```
