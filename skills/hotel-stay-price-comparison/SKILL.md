---
name: hotel-stay-price-comparison
description: "Compares bookable hotels and stays with totalStayPrice, pricePerNight, amenities, rating, reviewCount, and bookingUrl. Use when the user asks for this data or task, or mentions Hotel & Stay Price Comparison."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/hotel-stay-price-comparison
---

# Hotel & Stay Price Comparison

Runs the `trovevault/hotel-stay-price-comparison` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/hotel-stay-price-comparison?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=hotel-stay-price-comparison).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `destination` (string, required): City, neighborhood, region, or destination to search. Use a specific place for cleaner results, such as Lisbon, Portugal or Baixa, Lisbon.
- `checkIn` (string, required): Arrival date in YYYY-MM-DD format. Prices and room availability are date-dependent.
- `checkOut` (string, required): Departure date in YYYY-MM-DD format. Must be after check-in.
- `guests` (integer, required): Number of guests staying. This affects pricing, room fit, and short-term rental availability.
- `rooms` (integer, required): Number of rooms needed for hotel-style stays. Use 1 for most leisure or solo business searches.
- `accommodationTypes` (array, required): Types of stays to compare. Short-term rental covers apartment, studio, villa, home, and similar stay listings exposed in the accommodation search.
- `maxTotalPrice` (integer): Preferred maximum price for the whole stay, not just nightly rate. The default is intentionally broad so the built-in smoke run stays resilient.
- `currency` (string): Preferred display currency for source searches where supported.
- `requiredAmenities` (array): Amenities that should be present. Leave empty for broad searches or smoke tests.
- `preferredAmenities` (array): Nice-to-have amenities. Matching preferred amenities improve value and fit, but missing them is not treated as a hard warning.

The Actor has 1 more optional fields, described on its Store page.

Example:
```json
{
  "destination": "Lisbon, Portugal",
  "checkIn": "2026-09-12",
  "checkOut": "2026-09-15",
  "guests": 2,
  "rooms": 1,
  "accommodationTypes": [
    "hotel",
    "aparthotel",
    "guesthouse",
    "short_term_rental"
  ],
  "maxTotalPrice": 1000,
  "requiredAmenities": [],
  "preferredAmenities": [],
  "maxResults": 1
}
```

## Output
Each result can include: `propertyName`, `accommodationType`, `totalStayPrice`, `pricePerNight`, `currency`, `bookingUrl`, `rating`, `reviewCount`, `amenities`, `missingRequestedAmenities`, `cancellationSignal`, `breakfastSignal`, `roomFit`, `destination`, `checkIn`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/hotel-stay-price-comparison"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~hotel-stay-price-comparison/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "destination": "Lisbon, Portugal",
  "checkIn": "2026-09-12",
  "checkOut": "2026-09-15",
  "guests": 2,
  "rooms": 1,
  "accommodationTypes": [
    "hotel",
    "aparthotel",
    "guesthouse",
    "short_term_rental"
  ],
  "maxTotalPrice": 1000,
  "requiredAmenities": [],
  "preferredAmenities": [],
  "maxResults": 1
}'
```
