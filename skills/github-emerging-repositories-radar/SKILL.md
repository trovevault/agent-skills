---
name: github-emerging-repositories-radar
description: "Find and prioritize public GitHub repositories using topic fit, adoption, activity, maintenance, license, and momentum signals. Use when the user asks for this data or task, or mentions GitHub Emerging Repositories Radar."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/github-emerging-repositories-radar
---

# GitHub Emerging Repositories Radar

Runs the `trovevault/github-emerging-repositories-radar` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/github-emerging-repositories-radar?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=github-emerging-repositories-radar).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `query` (string, required): Searches repository names, descriptions, and README-relevant metadata. Examples: browser automation, ecommerce scraping, LLM evaluation, privacy analytics.
- `language` (string): Limits results to one primary programming language. Examples: JavaScript, Python, Go, and Rust. If omitted, repositories in any language are eligible.
- `businessGoal` (string): Changes each repository's recommended action: integrate, partner, sponsor, or monitor. Default: integrate.
- `timeWindow` (string): Period used for the internal GitHub Trending signal. Use daily for fresh signals, weekly for a balanced scan, monthly for broader trends, or yearly for durable projects. Default: weekly.
- `createdAfter` (string): Keeps repositories created on or after an ISO 8601 date such as 2025-01-01. If omitted, no creation-date filter is applied.
- `maxResults` (integer): Maximum number of ranked repositories to return, from 1 to 100. Use 10 for a quick shortlist or 100 for wider mapping. Default: 25.

Example:
```json
{
  "query": "browser automation",
  "language": "JavaScript",
  "businessGoal": "integrate",
  "timeWindow": "weekly",
  "maxResults": 10
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/github-emerging-repositories-radar"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~github-emerging-repositories-radar/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "query": "browser automation",
  "language": "JavaScript",
  "businessGoal": "integrate",
  "timeWindow": "weekly",
  "maxResults": 10
}'
```
