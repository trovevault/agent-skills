---
name: ad-pixel-id-extractor
description: "Extract advertising pixel IDs from any website. Get the actual pixel ID values for Facebook Pixel, TikTok Pixel, Google Ads, Google Analytics, GTM, LinkedIn, Pinterest, Snapchat, Twitter/X, Bing Ads, HotJar, Criteo, Klaviyo, Segment, Heap, and Mixpanel from a plain list of URLs. Use when the user asks for this data or task, or mentions Ad Pixel Id Extractor."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/ad-pixel-id-extractor
---

# Ad Pixel Id Extractor

Runs the `trovevault/ad-pixel-id-extractor` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/ad-pixel-id-extractor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ad-pixel-id-extractor).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `urls` (array, required): List of website URLs to scan for advertising pixel IDs. Enter full URLs (https://example.com) or bare domains (example.com) — https:// is added automatically.
- `maxConcurrency` (integer): Number of URLs to process in parallel. Default: 5. Increase for faster runs on large batches (max 20).

Example:
```json
{
  "urls": [
    "https://www.allbirds.com"
  ]
}
```

## Output
Each result can include: `domain`, `url`, `facebookPixelIds`, `googleTagManagerIds`, `googleAnalyticsIds`, `googleAdsIds`, `tiktokPixelIds`, `linkedinPartnerIds`, `pinterestTagIds`, `snapchatPixelIds`, `twitterPixelIds`, `bingAdsIds`, `hotjarIds`, `criteoIds`, `klaviyoIds`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/ad-pixel-id-extractor"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~ad-pixel-id-extractor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "urls": [
    "https://www.allbirds.com"
  ]
}'
```
