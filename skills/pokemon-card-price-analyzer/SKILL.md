---
name: pokemon-card-price-analyzer
description: "Search current ungraded Pokémon card prices by name or set, with optional collector-number, variant, and asking-price filters. Use when the user asks for this data or task, or mentions Pokémon Card Price Analyzer."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/pokemon-card-price-analyzer
---

# Pokémon Card Price Analyzer

Runs the `trovevault/pokemon-card-price-analyzer` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/pokemon-card-price-analyzer?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=pokemon-card-price-analyzer).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `cards` (array, required): One card per object. Variant is optional; leave it blank to return every priced ungraded printing found for that card. Candidate price is optional and enables the price comparison fields.
- `currency` (string): USD uses US market observations. EUR uses European market observations.

Example:
```json
{
  "cards": [
    {
      "name": "Pikachu",
      "set": "Base Set",
      "number": "58/102",
      "variant": "Unlimited Normal",
      "candidatePrice": 25
    }
  ]
}
```

## Output
Each result can include: `cardName`, `setName`, `cardNumber`, `variant`, `currency`, `marketPrice`, `lowPrice`, `midPrice`, `highPrice`, `candidatePrice`, `differenceAmount`, `differencePercent`, `dealStatus`, `priceUpdatedAt`, `imageUrl`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/pokemon-card-price-analyzer"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~pokemon-card-price-analyzer/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "cards": [
    {
      "name": "Pikachu",
      "set": "Base Set",
      "number": "58/102",
      "variant": "Unlimited Normal",
      "candidatePrice": 25
    }
  ]
}'
```
