---
name: zomato-scraper
description: "Extract Zomato restaurant listings, INR cost for two, ratings, review counts, cuisines, locality, and images across Indian cities by keyword or direct URL. Use when the user asks for this data or task, or mentions Zomato Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/zomato-scraper
---

# Zomato Scraper

Runs the `trovevault/zomato-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/zomato-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=zomato-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `searchTerms` (array): Optional keywords or cuisine names to search on Zomato. What it does: searches matching cuisine or restaurant listings in the selected city, or leaves empty to browse top restaurants in that city.
- `searchUrls` (array): Direct Zomato city, cuisine, delivery, or restaurant URLs to scrape alongside or instead of keyword searches. What it does: extracts restaurant listings directly from pasted Zomato URLs.
- `city` (string): Indian city to search when using search terms or browsing top restaurants. What it does: targets Zomato listings for the chosen metropolitan area. Format: full city name. Default: Mumbai.
- `minRating` (number): Lower bound for restaurant rating between 0 and 5. What it does: excludes restaurants rated below this threshold. Format: decimal or integer between 0 and 5. Examples: 3.5, 4.0, or 4.5. Default: unset.
- `maxResultsPerSearch` (integer): Maximum number of unique restaurants to collect per keyword or per direct Zomato URL. What it does: caps pagination to control runtime and cost. Format: positive integer between 1 and 2000.
- `proxyConfiguration` (object): Apify Proxy settings for Zomato requests. Residential proxies are enabled by default for reliable Cloud extraction. Format: standard Apify proxyConfiguration JSON object.
- `maxConcurrency` (integer): Maximum number of concurrent search tasks to process in parallel. Format: integer between 1 and 20. Default: 5.

Example:
```json
{
  "searchTerms": [
    "pizza"
  ],
  "maxResultsPerSearch": 20
}
```

## Output
Each result can include: `title`, `price`, `currency`, `costForTwo`, `url`, `featuredImage`, `country`, `city`, `locality`, `cuisines`, `rating`, `ratingCount`, `deliveryTime`, `isOpen`, `id`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/zomato-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~zomato-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "searchTerms": [
    "pizza"
  ],
  "maxResultsPerSearch": 20
}'
```
