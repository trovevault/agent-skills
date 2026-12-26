---
name: kleinanzeigen-product-scraper
description: "Extract Kleinanzeigen.de classifieds listings, EUR prices, VB negotiable flags, shipping badges, locations, images, and seller info by keyword or direct URL. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions Kleinanzeigen Product Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/kleinanzeigen-product-scraper
---

# Kleinanzeigen Product Scraper

Runs the `trovevault/kleinanzeigen-product-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/kleinanzeigen-product-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=kleinanzeigen-product-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `searchTerms` (array): Keywords to search on Kleinanzeigen.de, one per line. What it does: runs a keyword search for each term with optional price bounds. Format: plain German or international product keywords.
- `searchUrls` (array): Direct Kleinanzeigen.de search, category, location, or individual ad (/s-anzeige/...) URLs.
- `minPrice` (number): Minimum listing price in EUR for keyword searches. What it does: encodes preis:{min}:{max} in the search URL and filters out cheaper items. Format: non-negative number in EUR.
- `maxPrice` (number): Maximum listing price in EUR for keyword searches. What it does: encodes preis:{min}:{max} in the search URL and filters out higher-priced items. Format: non-negative number in EUR.
- `includeDetails` (boolean): Visit each search result's individual /s-anzeige/ page to enrich full descriptions, gallery images, seller name, and item attributes. What it does: queues detail pages after parsing search cards.
- `maxResultsPerSearch` (integer): Maximum number of ads to collect for each keyword or direct search URL. What it does: stops pagination once the limit is reached for that search input. Format: positive integer between 1 and 1000.
- `proxyConfiguration` (object): Apify Proxy settings used for Kleinanzeigen.de requests. What it does: routes HTML requests through Apify Proxy to reduce HTTP 403 blocks. Format: Apify proxy configuration object.

Example:
```json
{
  "searchTerms": [
    "fahrrad"
  ],
  "maxResultsPerSearch": 25
}
```

## Output
Each result can include: `title`, `price`, `currency`, `featuredImage`, `url`, `description`, `country`, `location`, `negotiable`, `shippingText`, `scrapedAt`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/kleinanzeigen-product-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~kleinanzeigen-product-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "searchTerms": [
    "fahrrad"
  ],
  "maxResultsPerSearch": 25
}'
```
