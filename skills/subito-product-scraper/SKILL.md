---
name: subito-product-scraper
description: "Extract Subito.it product listings, EUR prices, images, Italian regions, TuttoSubito shipping flags, and seller details by keyword or direct URL. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions Subito.it Product Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/subito-product-scraper
---

# Subito.it Product Scraper

Runs the `trovevault/subito-product-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/subito-product-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=subito-product-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `searchTerms` (array): Keywords to search on Subito.it, one per line. What it does: runs a separate search for each keyword using the selected region, price range, and sort order. Format: plain Italian or international product keywords.
- `searchUrls` (array): Direct Subito.it search, category, or individual listing (.htm) URLs to scrape. What it does: scrapes filtered search pages or extracts full details directly from listing pages while preserving all URL filters.
- `region` (string): Target Italian region for keyword searches. What it does: restricts keyword search results to listings in the chosen region or across all of Italy. Format: lowercase region slug.
- `minPrice` (number): Exclude listings priced below this amount in EUR for keyword searches. What it does: passes the ps minimum price filter to Subito.it and verifies returned rows against the threshold. Format: non-negative number in EUR.
- `maxPrice` (number): Exclude listings priced above this amount in EUR for keyword searches. What it does: passes the pe maximum price filter to Subito.it and verifies returned rows against the cap. Format: non-negative number in EUR.
- `shippingOnly` (boolean): Return only listings that offer TuttoSubito shipping. What it does: applies the shp=true filter to keyword searches so local-pickup-only listings are excluded. Format: boolean true or false.
- `sortBy` (string): Order in which Subito.it returns keyword search results. What it does: sets the sort parameter on Subito.it search requests. Format: enum value.
- `maxResultsPerSearch` (integer): Maximum number of listings to collect for each keyword or direct search URL. What it does: caps pagination per search input to control runtime and cost. Format: positive integer between 1 and 1000.
- `proxyConfiguration` (object): Apify Proxy settings used for Subito.it requests. What it does: routes API and HTML requests through Apify Proxy, retrying with proxy automatically if direct requests receive HTTP 403 or 429.

Example:
```json
{
  "searchTerms": [
    "iphone 15"
  ],
  "region": "italia",
  "maxResultsPerSearch": 30
}
```

## Output
Each result can include: `title`, `price`, `currency`, `featuredImage`, `url`, `description`, `country`, `location`, `shippingAvailable`, `sellerType`, `scrapedAt`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/subito-product-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~subito-product-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "searchTerms": [
    "iphone 15"
  ],
  "region": "italia",
  "maxResultsPerSearch": 30
}'
```
