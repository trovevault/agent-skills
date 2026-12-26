---
name: swiggy-scraper
description: "Extract Swiggy restaurant listings, cuisines, INR cost for two, ratings, delivery times, locality, and images across Indian cities by keyword or direct URL. Use when the user asks for this data or task, or mentions Swiggy Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/swiggy-scraper
---

# Swiggy Scraper

Runs the `trovevault/swiggy-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/swiggy-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=swiggy-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `searchTerms` (array): Keywords to search on Swiggy (for example dish, cuisine, or restaurant name). Leave empty to collect top restaurants in the selected city. Format: one keyword or phrase per line. Examples: biryani, pizza, dosa, burgers.
- `searchUrls` (array): Direct Swiggy city or restaurant URLs to scrape alongside or instead of keyword searches. Format: full https:// URLs on swiggy.com.
- `city` (string): Indian city to search for Swiggy restaurants. What it does: targets restaurant availability, delivery times, and pricing for the selected city. Default: bangalore.
- `minRating` (number): Minimum average star rating (0 to 5). What it does: excludes restaurants rated below this threshold. Format: decimal or integer between 0 and 5. Examples: 3.5, 4.0, 4.5, or leave empty for no minimum. Default: unset.
- `sortBy` (string): Sort order applied to collected Swiggy restaurants. What it does: controls how returned restaurants are ordered. Format: enum value.
- `maxResultsPerSearch` (integer): Maximum number of unique restaurants to collect per search term or direct URL. What it does: caps collection to control runtime and cost. Format: positive integer between 1 and 500. Examples: 20, 60, 100. Default: 60.
- `proxyConfiguration` (object): Optional Apify Proxy settings used as an automatic fallback when direct requests receive HTTP 403 or 429. Format: standard Apify proxyConfiguration JSON object. Default: {"useApifyProxy": false}.
- `maxConcurrency` (integer): Maximum number of concurrent search or listing requests. What it does: controls parallel throughput while avoiding rate limits. Format: integer between 1 and 20. Default: 5.

Example:
```json
{
  "searchTerms": [
    "biryani"
  ],
  "maxResultsPerSearch": 20
}
```

## Output
Each result can include: `title`, `price`, `currency`, `costForTwo`, `url`, `featuredImage`, `country`, `city`, `locality`, `areaName`, `cuisines`, `rating`, `ratingCount`, `deliveryTimeMinutes`, `isOpen`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/swiggy-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~swiggy-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "searchTerms": [
    "biryani"
  ],
  "maxResultsPerSearch": 20
}'
```
