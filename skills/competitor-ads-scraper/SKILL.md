---
name: competitor-ads-scraper
description: "Find competitor ads across Google, Meta, TikTok, LinkedIn, and Microsoft/Bing with normalized creative text, headlines, dates, landing pages, creative media URLs, formats, and ad links. Use when the user asks for this data or task, or mentions Competitor Ads Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/competitor-ads-scraper
---

# Competitor Ads Scraper

Runs the `trovevault/competitor-ads-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/competitor-ads-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=competitor-ads-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `targets` (array, required): Brand names, company names, domains, or ad keywords to search. Examples: Nike, Shopify, nike.com, running shoes. Use specific brand names for cleaner competitor monitoring.
- `country` (string, required): Market to search using ISO 3166-1 alpha-2 country codes. Use an EU/EEA country such as FR, DE, PT, or ES for the broadest five-platform coverage. US returns platforms that support US public ad library results.
- `maxAdsPerPlatform` (integer): Maximum ad records to request from each selected platform per target. Use 5-25 for quick competitor checks and higher values for deeper monitoring. Higher values increase runtime and compute cost.
- `platforms` (array): Ad library platforms to include. Default: all five. Some platforms only support specific countries; unsupported platform-country combinations are skipped and reported in RUN_SUMMARY.
- `shownSince` (string): Only keep ads shown on or after this date when the platform exposes compatible dates. Use YYYY-MM-DD, for example 2026-07-01. Leave empty to keep the platform default range.
- `firstShownAfter` (string): Only keep ads first shown on or after this date when the platform exposes compatible first-shown dates. Use YYYY-MM-DD, for example 2026-01-01. Leave empty to keep all returned dates.

Example:
```json
{
  "targets": [
    "Nike"
  ],
  "country": "FR",
  "platforms": [
    "google",
    "meta",
    "tiktok",
    "linkedin",
    "bing"
  ]
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/competitor-ads-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~competitor-ads-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "targets": [
    "Nike"
  ],
  "country": "FR",
  "platforms": [
    "google",
    "meta",
    "tiktok",
    "linkedin",
    "bing"
  ]
}'
```
