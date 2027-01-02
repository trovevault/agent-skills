---
name: vinted-scraper-monitor
description: "Monitor multiple Vinted searches across countries and return only listings discovered since the previous successful run. Use when the user asks for this data or task, or mentions Vinted Scraper & New Listing Monitor."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/vinted-scraper-monitor
---

# Vinted Scraper & New Listing Monitor

Runs the `trovevault/vinted-scraper-monitor` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/vinted-scraper-monitor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=vinted-scraper-monitor).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `mode` (string): Scrape current listings on every run, or keep a private baseline and return only newly discovered listings on later runs.
- `searchTerms` (array): Keywords to scrape or monitor, such as a brand, model, or product description. Every term is checked in every selected country.
- `countries` (array): Vinted markets in which every search term should run. Select several countries to search across markets.
- `searchUrls` (array): Complete Vinted catalog URLs to scrape or monitor when you need filters such as brand, category, size, color, or condition. Create the search in Vinted, copy its URL, and paste it here.
- `minPrice` (number): Exclude listings below this price for keyword-based searches. Currency follows the selected country.
- `maxPrice` (number): Exclude listings above this price for keyword-based searches. Currency follows the selected country.
- `sortBy` (string): Sort order for scrape_current runs. Monitor mode always uses newest_first to keep new-listing detection accurate.
- `conditions` (array): Filter keyword-based searches by Vinted item condition.
- `excludeKeywords` (array): Case-insensitive keywords to exclude from output when found in the listing title or brand (for example: replica, broken, box only).
- `brandFilter` (array): Only keep listings whose displayed brand matches any of these values (case-insensitive substring match).

The Actor has 4 more optional fields, described on its Store page.

Example:
```json
{
  "mode": "scrape_current",
  "searchTerms": [
    "barbour jacket"
  ],
  "countries": [
    "fr"
  ],
  "maxResultsPerSearch": 20,
  "firstRunMode": "return_current"
}
```

## Output
Each result can include: `itemId`, `title`, `brand`, `size`, `condition`, `price`, `priceWithBuyerProtection`, `currency`, `country`, `url`, `imageUrl`, `favouriteCount`, `sellerUsername`, `isPromoted`, `matchedSearches`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/vinted-scraper-monitor"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~vinted-scraper-monitor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "mode": "scrape_current",
  "searchTerms": [
    "barbour jacket"
  ],
  "countries": [
    "fr"
  ],
  "maxResultsPerSearch": 20,
  "firstRunMode": "return_current"
}'
```
