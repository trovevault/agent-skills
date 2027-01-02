---
name: autoscout24-scraper
description: "Extract AutoScout24 car and vehicle listings across European markets, including EUR prices, make, model, year, mileage, fuel type, transmission, power, location, and seller details. Use when the user asks for this data or task, or mentions AutoScout24 Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/autoscout24-scraper
---

# AutoScout24 Scraper

Runs the `trovevault/autoscout24-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/autoscout24-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=autoscout24-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `searchTerms` (array): Keywords or car models to search on AutoScout24, one per line. What it does: runs a separate search for each keyword using the selected country, price range, and sort order.
- `searchUrls` (array): Direct AutoScout24 search or regional domain URLs to scrape. What it does: scrapes filtered search pages on autoscout24.com or regional domains (such as autoscout24.de or autoscout24.it) while preserving all URL...
- `country` (string): Target European country market for keyword searches. What it does: restricts keyword search results to listings located in the selected country, or searches across all European markets. Format: AutoScout24 country code.
- `minPrice` (integer): Exclude listings priced below this amount in EUR for keyword searches. What it does: passes the pricefrom filter to AutoScout24 and verifies returned rows against the minimum. Format: non-negative integer in EUR.
- `maxPrice` (integer): Exclude listings priced above this amount in EUR for keyword searches. What it does: passes the priceto filter to AutoScout24 and verifies returned rows against the maximum. Format: positive integer in EUR.
- `sortBy` (string): Order in which AutoScout24 returns keyword search results. What it does: sets the sort parameter on AutoScout24 search requests. Format: enum value.
- `maxResultsPerSearch` (integer): Maximum number of unique listings to collect for each keyword or direct search URL. What it does: caps pagination per search input to control runtime and cost. Format: positive integer between 1 and 2000.
- `proxyConfiguration` (object): Apify Proxy settings used for AutoScout24 HTTP requests. What it does: routes requests through Apify Proxy when enabled, or runs directly when disabled. Format: standard Apify proxyConfiguration JSON object.
- `maxConcurrency` (integer): Maximum number of parallel HTTP requests to AutoScout24. What it does: controls crawler concurrency to balance speed and rate limits. Format: integer between 1 and 20.

Example:
```json
{
  "searchTerms": [
    "volkswagen golf"
  ],
  "country": "",
  "maxResultsPerSearch": 20
}
```

## Output
Each result can include: `title`, `price`, `currency`, `formattedPrice`, `url`, `featuredImage`, `country`, `location`, `city`, `zip`, `make`, `model`, `year`, `firstRegistration`, `mileageKm`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/autoscout24-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~autoscout24-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "searchTerms": [
    "volkswagen golf"
  ],
  "country": "",
  "maxResultsPerSearch": 20
}'
```
