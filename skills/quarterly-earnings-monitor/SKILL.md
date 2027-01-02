---
name: quarterly-earnings-monitor
description: "Track quarterly revenue, EPS, margin, cash flow, and trend signals for public company tickers. Use when the user asks for this data or task, or mentions Quarterly Earnings Monitor."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/quarterly-earnings-monitor
---

# Quarterly Earnings Monitor

Runs the `trovevault/quarterly-earnings-monitor` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/quarterly-earnings-monitor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=quarterly-earnings-monitor).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `tickers` (array, required): Public company ticker symbols to monitor. Use common US exchange tickers such as AAPL, MSFT, NVDA, AMZN, or TSLA.
- `period` (string, required): How many recent fiscal quarters to return for each ticker. Longer ranges are useful for trend analysis but produce more rows.

Example:
```json
{
  "tickers": [
    "AAPL",
    "MSFT",
    "NVDA"
  ],
  "period": "last_4_quarters"
}
```

## Output
Each result can include: `ticker`, `companyName`, `fiscalYear`, `fiscalPeriod`, `periodEndDate`, `filingDate`, `revenue`, `revenueYoYPercent`, `dilutedEps`, `quarterSignalScore`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/quarterly-earnings-monitor"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~quarterly-earnings-monitor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "tickers": [
    "AAPL",
    "MSFT",
    "NVDA"
  ],
  "period": "last_4_quarters"
}'
```
