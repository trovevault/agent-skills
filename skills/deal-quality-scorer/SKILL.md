---
name: deal-quality-scorer
description: "Track marketplaces and storefront product pages, build price history, detect fake discounts, and score whether deals are real, weak, or inflated. Use when the user asks for this data or task, or mentions Product Price History & Deal Quality Scorer."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/deal-quality-scorer
---

# Product Price History & Deal Quality Scorer

Runs the `trovevault/deal-quality-scorer` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/deal-quality-scorer?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=deal-quality-scorer).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `productUrls` (array): One or more product page URLs to score. Use real product-detail-page URLs, not category or search pages.
- `historyDatasetName` (string): Name of the shared dataset that stores price observations across runs. Keep the same value over time to turn one-off checks into a reusable price-history product.
- `historyDatasetId` (string): Existing dataset ID to use instead of the named history dataset. Best when another workflow already owns the history dataset for a client, category, or long-running monitor.
- `historyLookbackDays` (integer): Number of days of stored observations to use when scoring each deal. Use 90 for campaign monitoring or 365 for stronger fake-markup detection.
- `minimumHistoryPoints` (integer): Minimum number of prior observations before the actor treats a score as mature instead of provisional. Lower values make the actor faster to trust, but less conservative.
- `dedupeWindowHours` (integer): If the latest saved observation for a product has the same current price and claimed reference price within this many hours, the actor skips writing a duplicate history row.
- `persistObservation` (boolean): When enabled, each successful extraction is appended to the history dataset so future runs become smarter. Leave this on unless you only want a one-off QA run.
- `includeHistorySnapshot` (boolean): Include a compact array of recent observations in each output row. Useful for QA, dashboards, audit trails, and downstream interfaces.
- `maxHistoryEntriesInOutput` (integer): Maximum number of recent observations to include in the historySnapshot array when snapshots are enabled. Lower values keep outputs lighter.
- `platformHint` (string): Force a platform if you already know the storefront type. Leave this on auto for mixed or unknown URLs so the actor can choose the cheapest working path.

The Actor has 8 more optional fields, described on its Store page.

Example:
```json
{
  "productUrls": [
    {
      "url": "https://www.brooklinen.com/products/pride-stripe-beach-towel-last-call"
    },
    {
      "url": "https://www.allbirds.com/products/mens-tree-runners"
    }
  ]
}
```

## Output
Each result can include: `inputLabel`, `productUrl`, `platform`, `extractionMethod`, `priceSourceQuality`, `title`, `currency`, `currentPrice`, `claimedReferencePrice`, `claimedSavingsAmount`, `observedSavingsAmount`, `discountVsClaimedPrice`, `discountVsTypicalPrice`, `historyMaturity`, `dealQualityScore`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/deal-quality-scorer"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~deal-quality-scorer/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "productUrls": [
    {
      "url": "https://www.brooklinen.com/products/pride-stripe-beach-towel-last-call"
    },
    {
      "url": "https://www.allbirds.com/products/mens-tree-runners"
    }
  ]
}'
```
