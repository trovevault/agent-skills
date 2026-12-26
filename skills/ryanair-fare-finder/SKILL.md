---
name: ryanair-fare-finder
description: "Find Ryanair fares by city, flexible dates, total price, route airports, booking link, and monthly fare deal signal. Use when the user asks for this data or task, or mentions Ryanair Fare Finder."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/ryanair-fare-finder
---

# Ryanair Fare Finder

Runs the `trovevault/ryanair-fare-finder` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/ryanair-fare-finder?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ryanair-fare-finder).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `originCity` (string, required): Ryanair city to depart from. The dropdown is generated from currently active Ryanair airport cities (212 cities).
- `destinationCity` (string, required): Ryanair destination city. The dropdown is generated from currently active Ryanair airport cities (212 cities). The actor checks whether a direct Ryanair route exists from the selected origin.
- `departureDate` (string): Preferred outbound date in YYYY-MM-DD format. Leave blank to automatically search 90 days ahead.
- `returnDate` (string): Optional return date in YYYY-MM-DD format. Leave blank for one-way fare results.
- `passengers` (integer): Number of adult passengers used to calculate total fare from the per-passenger Ryanair fare shown in the calendar.
- `dateFlexibilityDays` (integer): Number of days before and after the selected dates to compare. Larger windows can reveal cheaper nearby dates but produce more combinations.
- `currency` (string): Currency code for returned Ryanair fares.
- `maxResults` (integer): Maximum fare options to return after sorting by total price and date proximity.

Example:
```json
{
  "originCity": "Lisbon, Portugal",
  "destinationCity": "London, United Kingdom"
}
```

## Output
Each result can include: `fareStatus`, `dealSignal`, `dealReason`, `benchmarkPrice`, `priceVsBenchmarkPercent`, `tripType`, `originCity`, `destinationCity`, `outboundDepartureAirport`, `outboundArrivalAirport`, `outboundDepartureAirportName`, `outboundArrivalAirportName`, `outboundDepartureDate`, `outboundDepartureTime`, `outboundArrivalDateTime`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/ryanair-fare-finder"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~ryanair-fare-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "originCity": "Lisbon, Portugal",
  "destinationCity": "London, United Kingdom"
}'
```
