---
name: sanctions-pep-kyb-screener
description: "Screen companies and individuals against official US Treasury OFAC SDN, OFAC Consolidated, and UN Security Council lists with fuzzy match scoring. Use when the user asks for this data or task, or mentions Sanctions, PEP & Adverse-Registry KYB Screener."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/sanctions-pep-kyb-screener
---

# Sanctions, PEP & Adverse-Registry KYB Screener

Runs the `trovevault/sanctions-pep-kyb-screener` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/sanctions-pep-kyb-screener?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=sanctions-pep-kyb-screener).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `names` (array): List of company or individual names to screen against the selected sanctions lists.
- `entityType` (string): Filter sanctions records by entity type. Select 'any' to screen against both organizations and individuals.
- `minMatchScore` (number): Normalized token and Dice bigram similarity threshold (0.5 to 1.0) required to report a match.
- `lists` (array): Official primary-source sanctions lists to screen against.
- `items` (array): Optional array of structured objects with 'name' and optional 'entityType', 'minMatchScore', and 'lists'. When provided, overrides 'names'.
- `maxItems` (integer): Safety cap on how many entities to screen in a single batch run (1 to 10000).

Example:
```json
{
  "names": [
    "Acme Robotics Inc",
    "Bank Melli Iran"
  ],
  "lists": [
    "ofac_sdn",
    "ofac_consolidated"
  ]
}
```

## Output
Each result can include: `queryName`, `entityType`, `matched`, `riskLevel`, `topMatchScore`, `matchCount`, `topMatchedName`, `topMatchedList`, `topProgram`, `listsChecked`, `matches`, `runId`, `retrievedAt`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/sanctions-pep-kyb-screener"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~sanctions-pep-kyb-screener/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "names": [
    "Acme Robotics Inc",
    "Bank Melli Iran"
  ],
  "lists": [
    "ofac_sdn",
    "ofac_consolidated"
  ]
}'
```
