---
name: us-ev-charger-area-monitor
description: "Monitors US EV charging stations by state, city, ZIP, network, pricing, connectors, and status. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions US EV Charger Area Monitor."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/us-ev-charger-area-monitor
---

# US EV Charger Area Monitor

Runs the `trovevault/us-ev-charger-area-monitor` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/us-ev-charger-area-monitor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=us-ev-charger-area-monitor).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `states` (array, required): One or more US state abbreviations. The actor returns public EV charging stations in those states and can be narrowed by city or ZIP code.
- `city` (string): Optional city filter. Use this when a fleet, depot, or site team only needs stations inside one city within the selected state.
- `zipCodes` (array): Optional ZIP codes to monitor. Leave blank for state or city coverage. Use ZIP codes for depot territories, route planning, and localized reliability checks.
- `maxStations` (integer): Maximum stations to return across the full run. Set 100 for a quick city check, 1000 for a larger state sample, or higher for full state coverage.
- `includePlannedStations` (boolean): Include planned or not-yet-open stations when available. Leave disabled for operational monitoring focused on chargers drivers can use now.
- `accessTypes` (array): Choose whether to include public stations, private stations, or both. Public stations are useful for driver-facing route planning.
- `connectorTypes` (array): Optional connector filters such as J1772, TESLA, J1772COMBO, or CHADEMO. Leave blank to include all connector types.

Example:
```json
{
  "states": [
    "CA"
  ],
  "zipCodes": [],
  "accessTypes": [
    "public"
  ],
  "connectorTypes": []
}
```

## Output
Each result can include: `areaLabel`, `stationId`, `stationName`, `network`, `networkWebsite`, `status`, `statusCode`, `availabilitySignal`, `pricingText`, `priceAmount`, `priceCurrency`, `priceUnit`, `pricingConfidence`, `address`, `city`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/us-ev-charger-area-monitor"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~us-ev-charger-area-monitor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "states": [
    "CA"
  ],
  "zipCodes": [],
  "accessTypes": [
    "public"
  ],
  "connectorTypes": []
}'
```
