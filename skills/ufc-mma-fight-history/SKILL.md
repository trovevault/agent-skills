---
name: ufc-mma-fight-history
description: "Get the fight history of any UFC or MMA fighter: date, event, opponent, weight class, result, method, round and time. Built for AI agents, bettors and analysts. Use when the user asks for this data or task, or mentions UFC & MMA Fight History: Fighter Records & Results."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/ufc-mma-fight-history
---

# UFC & MMA Fight History: Fighter Records & Results

Runs the `trovevault/ufc-mma-fight-history` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/ufc-mma-fight-history?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ufc-mma-fight-history).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `fighters` (array): UFC or MMA fighters by name, ESPN fighter URL or ESPN id. Format: one name per line. Examples: Jon Jones, Islam Makhachev, Alex Pereira, Valentina Shevchenko.
- `maxItems` (integer): How many of the most recent fights to return for each name, newest first. Example: 10 for recent form, 82 for a full NBA regular season. Each fight is one dataset row.

Example:
```json
{
  "fighters": [
    "Jon Jones"
  ],
  "maxItems": 10
}
```

## Output
Each result can include: `query`, `sport`, `entityType`, `entityId`, `entityName`, `date`, `organization`, `event`, `eventId`, `weightClass`, `opponent`, `opponentId`, `result`, `method`, `methodDetail`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/ufc-mma-fight-history"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~ufc-mma-fight-history/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "fighters": [
    "Jon Jones"
  ],
  "maxItems": 10
}'
```
