---
name: rumble-creator-video-signal-monitor
description: "Monitors Rumble creators, videos, views, followers, rankings, and momentum signals. Export data, run via API, schedule runs, or integrate with other tools. Use when the user asks for this data or task, or mentions Rumble Creator & Video Signal Monitor."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/rumble-creator-video-signal-monitor
---

# Rumble Creator & Video Signal Monitor

Runs the `trovevault/rumble-creator-video-signal-monitor` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/rumble-creator-video-signal-monitor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=rumble-creator-video-signal-monitor).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `channelUrls` (array): Rumble channel URLs to inspect. Use this when you already know the creators or publishers you want to monitor. Some channel pages may require stronger proxy settings than search pages.
- `queries` (array): Keywords, creator names, brand terms, or topics to search on Rumble. Use this for influencer discovery, brand monitoring, or emerging-topic tracking.
- `lookbackDays` (integer): Number of recent days to treat as current activity when scoring video momentum. Older public videos may still be returned, but they receive lower recency scores.
- `maxResults` (integer): Maximum enriched video or search-result rows to return per channel or query. The actor may inspect extra candidates and suppress blocked detail pages so the final dataset stays clean.
- `proxyConfiguration` (object): Proxy settings for Rumble page requests. Residential Apify Proxy is recommended for cloud runs because Rumble may return HTTP 403 to datacenter traffic.

Example:
```json
{
  "queries": [
    "technology news"
  ],
  "lookbackDays": 14,
  "maxResults": 1
}
```

## Output
Each result can include: `entityType`, `query`, `rank`, `channelName`, `verified`, `followers`, `videoTitle`, `videoDescription`, `views`, `commentCount`, `publishedText`, `publishedAtApprox`, `durationText`, `momentumScore`, `influencerRelevanceScore`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/rumble-creator-video-signal-monitor"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~rumble-creator-video-signal-monitor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "queries": [
    "technology news"
  ],
  "lookbackDays": 14,
  "maxResults": 1
}'
```
