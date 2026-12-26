---
name: professional-cycling-results-classifications
description: "Returns cycling race winners, stage results, GC, points, mountains, youth, and team classifications. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions Professional Cycling Results & Classifications."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/professional-cycling-results-classifications
---

# Professional Cycling Results & Classifications

Runs the `trovevault/professional-cycling-results-classifications` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/professional-cycling-results-classifications?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=professional-cycling-results-classifications).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `raceName` (string, required): The race to return. Only the three Grand Tours are available: Tour de France (113 editions, 1903 to 2026), Giro d'Italia (109 editions, 1909 to 2026), and La Vuelta Ciclista a Espana (80 editions, 1935 to 2025).
- `year` (integer, required): Race edition to return. The archives cover the Tour de France 1903 to 2026, the Giro d'Italia 1909 to 2026, and the Vuelta a Espana 1935 to 2025, except years in which the race was not held.
- `resultScope` (string, required): Controls how much race information is returned. Winners Only returns classification winners and stage winners; Classifications returns the final GC, points, mountains, youth, and team rankings where the archive has...
- `customRaceName` (string): Used only when Race is set to Other race. Only the three Grand Tours are available, so any other name returns no rows and a message that the race is not available. Kept so that saved inputs stay valid.
- `maxRankPerClassification` (integer): Maximum ranking position to return for each classification or stage. The actor keeps rows from rank 1 up to this value, so 1 returns winners and 10 returns top tens.
- `includeStagePositions` (boolean): When enabled, stage scopes return rider positions for each stage up to Max Rank Per Classification. When disabled, stage scopes return only stage winners.
- `proxyConfiguration` (object): Not used. The Actor reads archived data and makes no requests to other websites. The field is kept so that saved inputs keep working.

Example:
```json
{
  "raceName": "Tour de France",
  "year": 2024,
  "resultScope": "winners_only",
  "maxRankPerClassification": 1,
  "includeStagePositions": false
}
```

## Output
Each result can include: `raceName`, `raceYear`, `resultScope`, `resultType`, `classificationType`, `stageNumber`, `stageName`, `stageDate`, `rank`, `riderName`, `riderNationality`, `teamName`, `time`, `timeBehind`, `points`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/professional-cycling-results-classifications"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~professional-cycling-results-classifications/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "raceName": "Tour de France",
  "year": 2024,
  "resultScope": "winners_only",
  "maxRankPerClassification": 1,
  "includeStagePositions": false
}'
```
