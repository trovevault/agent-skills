---
name: keyword-opportunity-finder
description: "Find high-potential product and content opportunities from real Google search questions. The Keyword Opportunity Finder scrapes People Also Ask questions for any keyword, measures keyword difficulty via search counts, checks the Apify Store for existing actor coverage, and scores each question. Use when the user asks for this data or task, or mentions Keyword Opportunity Finder."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/keyword-opportunity-finder
---

# Keyword Opportunity Finder

Runs the `trovevault/keyword-opportunity-finder` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/keyword-opportunity-finder?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=keyword-opportunity-finder).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `keyword` (string, required): The topic to research. The actor will find People Also Ask questions from Google for this keyword and score each one as a product opportunity.
- `maxQuestions` (integer): Maximum number of People Also Ask questions to collect and score. Each question requires 2 additional requests (allintitle + Apify Store), so higher values increase run time and cost.

Example:
```json
{
  "keyword": "robot vacuum",
  "maxQuestions": 3
}
```

## Output
Each result can include: `opportunityScore`, `question`, `allintitleCount`, `apifyActorCount`, `apifyStoreGap`, `topApifyActors`, `googleSearchUrl`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/keyword-opportunity-finder"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~keyword-opportunity-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "keyword": "robot vacuum",
  "maxQuestions": 3
}'
```
