---
name: federal-contracts-scraper
description: "Search US federal contract awards by keyword, agency, recipient, NAICS code, and date. Export award values, recipients, agencies, and performance details. Use when the user asks for this data or task, or mentions US Federal Contracts Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/federal-contracts-scraper
---

# US Federal Contracts Scraper

Runs the `trovevault/federal-contracts-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/federal-contracts-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=federal-contracts-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `startDate` (string, required): Required beginning of the inclusive search period. USAspending search endpoints cover 2007-10-01 onward.
- `endDate` (string, required): Required end of the inclusive search period. The range may cover at most 366 days.
- `keywords` (array): Optional award-description search terms, such as cybersecurity or laboratory equipment. Up to 10 terms.
- `recipientSearchText` (string): Optional recipient company or organization name. USAspending performs a text search across recipient records.
- `naicsCodes` (array): Optional NAICS industry codes, for example 541512 for computer systems design. Up to 25 codes.
- `agencies` (array): Optional top-tier awarding agency names, such as Department of Veterans Affairs. Up to 25 names.
- `newAwardsOnly` (boolean): When true, use the award base transaction date so results focus on awards first established in the period. This can exclude later modifications to older awards.
- `dateType` (string): Date used by USAspending: action date (latest transaction), signed date, last modified date, or new award base transaction date. Usually leave the default.
- `awardTypeCodes` (array): Optional USAspending award codes. The default selects procurement contracts; change only when you intentionally need other award types.
- `maxResults` (integer): Maximum rows returned in this run. Larger values increase output size and API work.

Example:
```json
{
  "startDate": "2026-01-01",
  "endDate": "2026-01-31",
  "keywords": [
    "cybersecurity"
  ],
  "newAwardsOnly": true,
  "maxResults": 3
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/federal-contracts-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~federal-contracts-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "startDate": "2026-01-01",
  "endDate": "2026-01-31",
  "keywords": [
    "cybersecurity"
  ],
  "newAwardsOnly": true,
  "maxResults": 3
}'
```
