---
name: olx-marketplace-listings-scraper
description: "Search public OLX listings by keyword across 11 country marketplaces. Extract titles, prices, locations, sellers, clean descriptions, attributes, images, and listing URLs. Use when the user asks for this data or task, or mentions OLX Marketplace Listings Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/olx-marketplace-listings-scraper
---

# OLX Marketplace Listings Scraper

Runs the `trovevault/olx-marketplace-listings-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/olx-marketplace-listings-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=olx-marketplace-listings-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `query` (string, required): Keyword or phrase to search for in listing titles and descriptions, for example iPhone 15, mountain bike, or apartment Lisbon.
- `countries` (array, required): OLX country marketplaces to search with the same keyword. Results from every selected country are normalized into one dataset.
- `category` (string): Optional normalized category filter. The Actor maps this selection to the closest category available in every chosen OLX marketplace.
- `location` (string): Optional city, region, state, or district name. Listings are filtered when the marketplace exposes a matching public location.
- `minPrice` (number): Optional minimum listing price, applied independently in each marketplace's local currency.
- `maxPrice` (number): Optional maximum listing price, applied independently in each marketplace's local currency.
- `sort` (string): Choose the preferred result order. Availability depends on the selected marketplace; the Actor preserves marketplace order when a native sort is unavailable.
- `maxResults` (integer): Maximum number of listings to save from each selected country. The total can reach this value multiplied by the number of countries, so higher values take longer and cost more.
- `proxyConfiguration` (object): Proxy settings used for Brazil, India, and Pakistan. The default residential proxy improves access but adds proxy usage charges; it is ignored for other marketplaces.

Example:
```json
{
  "query": "iPhone 15",
  "countries": [
    "pt"
  ]
}
```

## Output
Each result can include: `title`, `price`, `country`, `location`, `imageUrl`, `url`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/olx-marketplace-listings-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~olx-marketplace-listings-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "query": "iPhone 15",
  "countries": [
    "pt"
  ]
}'
```
