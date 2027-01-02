---
name: sustainable-travel-certification-tracker
description: "Extracts sustainable travel certifications, properties, locations, business types, statuses, and official listing URLs. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions Sustainable Travel Certification Tracker."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/sustainable-travel-certification-tracker
---

# Sustainable Travel Certification Tracker

Runs the `trovevault/sustainable-travel-certification-tracker` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/sustainable-travel-certification-tracker?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=sustainable-travel-certification-tracker).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `locations` (array, required): Countries or destinations to search for certified sustainable travel businesses. The actor matches these values against official certification directories and returns certified properties in matching places.
- `certifications` (array): Sustainability certification programs to include. The actor searches official or program-owned directories for selected certifications and normalizes matching listings into one dataset.
- `maxResults` (integer): Maximum number of certified business rows to return across all selected locations and certifications. The actor stops adding rows once this limit is reached, while still writing a run summary with source diagnostics.
- `proxyConfiguration` (object): Proxy settings for public certification directory requests. The actor uses normal HTTP requests first and soft-fails blocked sources into the run summary.

Example:
```json
{
  "locations": [
    "Portugal"
  ],
  "certifications": [
    "green_key",
    "travelife"
  ],
  "maxResults": 5
}
```

## Output
Each result can include: `propertyName`, `businessType`, `certification`, `certificationStatus`, `country`, `region`, `city`, `address`, `website`, `certificationPageUrl`, `lastCheckedAt`, `runId`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/sustainable-travel-certification-tracker"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~sustainable-travel-certification-tracker/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "locations": [
    "Portugal"
  ],
  "certifications": [
    "green_key",
    "travelife"
  ],
  "maxResults": 5
}'
```
