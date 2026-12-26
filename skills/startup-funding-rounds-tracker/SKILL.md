---
name: startup-funding-rounds-tracker
description: "Track recent startup funding rounds. Export company names, announcement dates, funding amounts, round stages, investors, categories, and regions. Use when the user asks for this data or task, or mentions Fundraising Scraper: Startup Funding Rounds Tracker."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/startup-funding-rounds-tracker
---

# Fundraising Scraper: Startup Funding Rounds Tracker

Runs the `trovevault/startup-funding-rounds-tracker` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/startup-funding-rounds-tracker?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=startup-funding-rounds-tracker).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `dateRange` (string, required): Controls how far back the actor keeps funding announcements by publication date.
- `stages` (array): Optional funding stages to keep. Select one or more stages such as Seed, Series A, Growth, Debt, or Undisclosed.
- `minFundingAmount` (integer): Optional minimum funding amount in USD. Examples: 1000000, 10000000, 50000000. Rows with a lower parsed USD amount are removed; non-USD or undisclosed amounts are kept only when this field is empty.
- `maxResults` (integer): Optional cap on returned rows after filters and deduplication. Use a smaller value for fast lead samples or scheduled smoke tests. Default: 50.

Example:
```json
{
  "dateRange": "last_7_days",
  "stages": [
    "Seed",
    "Series A",
    "Series B"
  ]
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/startup-funding-rounds-tracker"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~startup-funding-rounds-tracker/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "dateRange": "last_7_days",
  "stages": [
    "Seed",
    "Series A",
    "Series B"
  ]
}'
```
