---
name: global-corporate-ownership-resolver
description: "Resolve LEI records, legal status, direct/ultimate parents, and subsidiaries from the official GLEIF registry with zero-charge on miss. Use when the user asks for this data or task, or mentions Global Corporate Ownership & UBO Graph Resolver."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/global-corporate-ownership-resolver
---

# Global Corporate Ownership & UBO Graph Resolver

Runs the `trovevault/global-corporate-ownership-resolver` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/global-corporate-ownership-resolver?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=global-corporate-ownership-resolver).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `queries` (array): List of company names (e.g. Apple Inc) or 20-character LEI codes (e.g. HWUPKR0MPOU8FGXBT394).
- `jurisdiction` (string): Optional 2-letter ISO country code filter for name searches (e.g. US, SE, GB, DE).
- `includeSubsidiaries` (boolean): When enabled, fetches up to 25 direct child entities for each resolved company.
- `items` (array): Optional array of objects: [{"query": "Apple Inc", "jurisdiction": "US", "includeSubsidiaries": true}]. Overrides the simple queries list when provided.
- `maxItems` (integer): Safety cap on how many entities to resolve in a single batch run (1 to 10000).

Example:
```json
{
  "queries": [
    "Apple Inc",
    "Spotify Technology"
  ]
}
```

## Output
Each result can include: `query`, `found`, `lei`, `legalName`, `status`, `jurisdiction`, `category`, `legalAddress`, `headquartersAddress`, `directParentName`, `directParentLei`, `ultimateParentName`, `ultimateParentLei`, `subsidiariesCount`, `nodes`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/global-corporate-ownership-resolver"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~global-corporate-ownership-resolver/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "queries": [
    "Apple Inc",
    "Spotify Technology"
  ]
}'
```
