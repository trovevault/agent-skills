---
name: google-ads-transparency-scraper
description: "Extract public Google advertiser creatives with advertiser IDs, creative IDs, first and last shown dates, formats, preview assets, and available ad text. Use when the user asks for this data or task, or mentions Google Ads Transparency Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/google-ads-transparency-scraper
---

# Google Ads Transparency Scraper

Runs the `trovevault/google-ads-transparency-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/google-ads-transparency-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=google-ads-transparency-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `targets` (array, required): Advertiser names, website domains, or Google advertiser IDs to resolve in the selected country. Examples: Nike, nike.com, AR16735076323512287233. Use a direct advertiser ID for the most stable scheduled runs.
- `country` (string, required): Country whose public Ads Transparency Center results should be checked. Supported values include US, GB, DE, FR, PT, and more. Default: US.
- `maxAds` (integer): Maximum number of ad creatives to return per target. Use 5-50 for quick checks and higher values for deeper monitoring. Default: 40; maximum: 1000.
- `shownSince` (string): Only keep ads last shown on or after this date. Use YYYY-MM-DD, for example 2026-07-01. Leave empty to keep all returned last-shown dates.
- `firstShownAfter` (string): Only keep ads first shown on or after this date. Use YYYY-MM-DD, for example 2026-01-01. Leave empty to keep all returned first-shown dates.

Example:
```json
{
  "targets": [
    "Nike"
  ],
  "country": "US",
  "maxAds": 5
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/google-ads-transparency-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~google-ads-transparency-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "targets": [
    "Nike"
  ],
  "country": "US",
  "maxAds": 5
}'
```
