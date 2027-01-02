---
name: ai-serp-intent-extractor-search-intent-classifier
description: "Scrape Google SERPs and classify search intent as informational, transactional, commercial, navigational, local, or comparative, with intent confidence, funnel stage, content type recommendations, SERP features, and organic results. Use when the user asks for this data or task, or mentions SERP Intent Extractor - Search Intent Classifier."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/ai-serp-intent-extractor---search-intent-classifier
---

# SERP Intent Extractor - Search Intent Classifier

Runs the `trovevault/ai-serp-intent-extractor---search-intent-classifier` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/ai-serp-intent-extractor---search-intent-classifier?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ai-serp-intent-extractor---search-intent-classifier).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `keywords` (array, required): List of search keywords to analyze. Each keyword will be searched on Google and classified by search intent. You can add one or multiple keywords — no API key required.
- `language` (string): Language code for Google search results (hl parameter). Affects the language of SERP results returned.
- `countryCode` (string): Google country code (gl parameter) to localize SERP results. Use this to analyze search intent for a specific market.

Example:
```json
{
  "keywords": [
    "best robot vacuum cleaner",
    "how to clean carpet",
    "buy dyson v15",
    "coffee shops near me"
  ]
}
```

## Output
Each result can include: `keyword`, `intent`, `intent_confidence`, `funnel_stage`, `content_type`, `serp_features`, `reasoning`, `scraped_at`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/ai-serp-intent-extractor---search-intent-classifier"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~ai-serp-intent-extractor---search-intent-classifier/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "keywords": [
    "best robot vacuum cleaner",
    "how to clean carpet",
    "buy dyson v15",
    "coffee shops near me"
  ]
}'
```
