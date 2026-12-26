---
name: bestbuy-product-scraper
description: "Extract Best Buy Canada product listings, regular and sale prices, promotions, customer ratings, SKUs, and images by keyword or direct URL. Use when the user asks for this data or task, or mentions Best Buy Product Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/bestbuy-product-scraper
---

# Best Buy Product Scraper

Runs the `trovevault/bestbuy-product-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/bestbuy-product-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=bestbuy-product-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `searchTerms` (array): Keywords to search on Best Buy Canada. What it does: runs a keyword search for each term in Canada (CAD). Format: one keyword or phrase per line. Examples: wireless headphones, air fryer, gaming laptop, or smart tv.
- `searchUrls` (array): Direct Best Buy Canada search, category, or product detail URLs to scrape alongside or instead of keyword searches. Format: full https:// URLs on bestbuy.ca.
- `minPrice` (integer): Lower bound for product price in Canadian Dollars (CAD). What it does: excludes products priced below this threshold. Format: non-negative integer. Examples: 50, 100, 500, or leave empty for no minimum. Default: unset.
- `maxPrice` (integer): Upper bound for product price in Canadian Dollars (CAD). What it does: excludes products priced above this threshold. Format: positive integer greater than or equal to minPrice.
- `sortBy` (string): Sort order applied to Best Buy Canada search results. What it does: controls how Best Buy Canada ranks returned products. Format: enum value. Examples: relevance, priceLowToHigh, priceHighToLow, or highestRated.
- `maxResultsPerSearch` (integer): Maximum number of unique products to collect per search term or direct search URL. What it does: caps pagination to control runtime and cost. Format: positive integer between 1 and 2000. Examples: 20, 60, 120, or 500.
- `proxyConfiguration` (object): Optional Apify Proxy settings used as an automatic fallback when direct requests receive HTTP 403 or 429. Format: standard Apify proxyConfiguration JSON object. Default: {"useApifyProxy": false}.
- `maxConcurrency` (integer): Maximum number of concurrent search or product requests. What it does: controls parallel throughput while avoiding rate limits. Format: integer between 1 and 20. Default: 5.

Example:
```json
{
  "searchTerms": [
    "wireless headphones"
  ],
  "maxResultsPerSearch": 20
}
```

## Output
Each result can include: `title`, `price`, `currency`, `regularPrice`, `salePrice`, `hasPromotion`, `isClearance`, `url`, `featuredImage`, `description`, `country`, `category`, `rating`, `reviewCount`, `isMarketplace`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/bestbuy-product-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~bestbuy-product-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "searchTerms": [
    "wireless headphones"
  ],
  "maxResultsPerSearch": 20
}'
```
