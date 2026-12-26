---
name: bing-ads-library-scraper
description: "Extract public Microsoft and Bing ad creatives with advertiser IDs, titles, descriptions, landing pages, display URLs, and image assets. Use when the user asks for this data or task, or mentions Microsoft Bing Ads Library Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/bing-ads-library-scraper
---

# Microsoft Bing Ads Library Scraper

Runs the `trovevault/bing-ads-library-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/bing-ads-library-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=bing-ads-library-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `targets` (array, required): Advertiser names, search phrases, domains, or numeric advertiser IDs. Examples: Nike, nike.com, running shoes, 4295000966. Numeric IDs are used directly for stable scheduled runs.
- `country` (string, required): Country whose public Microsoft Ad Library results should be checked. The public library currently focuses on EU and EEA countries. Default: FR.
- `maxAds` (integer): Maximum number of ad creatives to return per target. Use 5-24 for quick checks and higher values for deeper monitoring. Default: 24; maximum: 1000.
- `shownSince` (string): Only request ads on or after this date when the source accepts date filtering. Use YYYY-MM-DD, for example 2026-07-01. Leave empty for the default source range.

Example:
```json
{
  "targets": [
    "Nike"
  ],
  "country": "FR"
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/bing-ads-library-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~bing-ads-library-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "targets": [
    "Nike"
  ],
  "country": "FR"
}'
```
