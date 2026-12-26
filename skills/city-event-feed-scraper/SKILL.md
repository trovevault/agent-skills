---
name: city-event-feed-scraper
description: "Scrape upcoming events across any city simultaneously, no API key, no registration, no credit card. Returns event schedules, venue data, ticket price ranges, and demand signals in structured JSON ready to feed hotel revenue management systems, hospitality workflows, and transport planning tools. Use when the user asks for this data or task, or mentions City Event Feed Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/city-event-feed-scraper
---

# City Event Feed Scraper

Runs the `trovevault/city-event-feed-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/city-event-feed-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=city-event-feed-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `cities` (array): Select one or more cities to monitor for upcoming events. Both Eventbrite and Songkick are scraped for each city selected.
- `startDate` (string): Start of the date range to monitor (YYYY-MM-DD). Defaults to today if left blank.
- `endDate` (string): End of the date range to monitor (YYYY-MM-DD). Defaults to 30 days from today if left blank.
- `sources` (array): Which sources to scrape. Leave empty or include both to scrape all sources (recommended).
- `maxEventsPerCity` (integer): Maximum number of events to return per city (after deduplication across sources). Set to 0 for no limit.

Example:
```json
{
  "cities": [
    "London"
  ],
  "sources": [
    "eventbrite",
    "songkick"
  ],
  "maxEventsPerCity": 25
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/city-event-feed-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~city-event-feed-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "cities": [
    "London"
  ],
  "sources": [
    "eventbrite",
    "songkick"
  ],
  "maxEventsPerCity": 25
}'
```
