---
name: encar-scraper
description: "Extract Encar.com Korean used car listings, KRW prices, make, model, badge, year, mileage, fuel type, location, and images by keyword or direct URL. Use when the user asks for this data or task, or mentions Encar Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/encar-scraper
---

# Encar Scraper

Runs the `trovevault/encar-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/encar-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=encar-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `searchTerms` (array): Keywords to search on Encar.com, one per line. What it does: matches manufacturer, model, badge, or fuel type using Korean or common English names. Format: plain Korean or English vehicle keywords.
- `searchUrls` (array): Direct Encar.com search list URLs or individual car detail URLs to scrape alongside or instead of keyword searches. What it does: extracts listings from pasted Encar search URLs or individual car detail pages.
- `minPrice` (number): Lower bound for vehicle price in KRW (South Korean Won). What it does: excludes listings priced below this amount on searches. Format: non-negative number in KRW.
- `maxPrice` (number): Upper bound for vehicle price in KRW (South Korean Won). What it does: excludes listings priced above this amount on searches. Format: non-negative number in KRW greater than or equal to minPrice.
- `sortBy` (string): Sort order applied to Encar.com search results. What it does: controls how Encar ranks returned vehicle listings. Format: enum value. Examples: ModifiedDate, PriceAsc, PriceDesc, MileageAsc, or YearDesc.
- `maxResultsPerSearch` (integer): Maximum number of unique listings to collect per keyword or per direct search URL. What it does: caps pagination to control runtime and cost. Format: positive integer between 1 and 2000. Examples: 20, 60, 150, or 500.
- `proxyConfiguration` (object): Apify Proxy settings for Encar requests. Residential proxies are enabled by default for reliable Cloud extraction. Format: standard Apify proxyConfiguration JSON object.
- `maxConcurrency` (integer): Maximum number of concurrent HTTP requests. What it does: controls parallel request throughput against Encar.com. Format: positive integer between 1 and 20. Examples: 3, 5, or 10. Default: 5.

Example:
```json
{
  "searchTerms": [
    "현대"
  ],
  "maxResultsPerSearch": 20
}
```

## Output
Each result can include: `title`, `price`, `currency`, `url`, `featuredImage`, `country`, `location`, `make`, `model`, `badge`, `year`, `mileageKm`, `fuelType`, `sellType`, `id`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/encar-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~encar-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "searchTerms": [
    "현대"
  ],
  "maxResultsPerSearch": 20
}'
```
