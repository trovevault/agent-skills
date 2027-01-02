---
name: mobile-apps-reviews-downloads-data-scraper
description: "Extracts mobile app reviews, ratings, installs, metadata, versions, sentiment, themes, and competitor signals. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions Mobile Apps Reviews, Downloads and Data."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/mobile-apps-reviews-downloads-data-scraper
---

# Mobile Apps Reviews, Downloads and Data

Runs the `trovevault/mobile-apps-reviews-downloads-data-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/mobile-apps-reviews-downloads-data-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=mobile-apps-reviews-downloads-data-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `apps` (array, required): One or more mobile apps to analyze. The actor detects the store from each value and accepts Google Play URLs such as `https://play.google.com/store/apps/details?id=com.duolingo`, App Store URLs such as...
- `countries` (array): Country codes to query for store-specific ratings, rankings, metadata, and reviews.
- `maxReviewsPerApp` (integer): Maximum number of public review rows to collect for each app and country. The actor uses this cap separately for each detected store-country pair and also uses the sampled reviews for sentiment, complaint themes, and...
- `includeReviews` (boolean): When enabled, the actor collects public written reviews for each app and country. Reviews are useful for sentiment, theme clustering, complaint monitoring, and support triage.
- `includeAppMetadata` (boolean): When enabled, the actor emits one app-level row per app and country with rating, rating count, approximate Play Store installs, category, developer, price, version, and update metadata.
- `analysisMode` (string): Controls how much interpretation is added to the raw store data. `basic` returns store fields and simple review sentiment. `sentiment` adds app-level rating health and review sentiment summaries.
- `maxConcurrency` (integer): Maximum number of app-country jobs processed in parallel. The actor uses this to keep 500-app runs fast without opening browsers. Use 3 to 8 for stable public scraping and lower it if stores throttle requests.
- `requestDelayMillis` (integer): Small delay before each app-country job starts. The actor uses this to reduce request bursts against public store endpoints.
- `proxyConfiguration` (object): Proxy settings for public store requests. The actor passes this setting to supported HTTP clients when available and still soft-fails individual blocked app-country jobs.

Example:
```json
{
  "apps": [
    "https://play.google.com/store/apps/details?id=com.duolingo",
    "https://apps.apple.com/us/app/duolingo-language-lessons/id570060128"
  ],
  "countries": [
    "us"
  ],
  "maxReviewsPerApp": 5
}
```

## Output
Each result can include: `entityType`, `store`, `country`, `appName`, `developerName`, `rating`, `ratingCount`, `reviewCount`, `installsText`, `downloadsAvailable`, `version`, `updatedAtStore`, `reviewRating`, `reviewTitle`, `reviewText`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/mobile-apps-reviews-downloads-data-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~mobile-apps-reviews-downloads-data-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "apps": [
    "https://play.google.com/store/apps/details?id=com.duolingo",
    "https://apps.apple.com/us/app/duolingo-language-lessons/id570060128"
  ],
  "countries": [
    "us"
  ],
  "maxReviewsPerApp": 5
}'
```
