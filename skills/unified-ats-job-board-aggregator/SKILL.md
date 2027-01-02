---
name: unified-ats-job-board-aggregator
description: "Query public JSON job boards across Greenhouse, Lever, Ashby, SmartRecruiters, and Workable and return normalized job listings. Use when the user asks for this data or task, or mentions Unified ATS Job Board Aggregator."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/unified-ats-job-board-aggregator
---

# Unified ATS Job Board Aggregator

Runs the `trovevault/unified-ats-job-board-aggregator` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/unified-ats-job-board-aggregator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=unified-ats-job-board-aggregator).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `companySlugs` (array): List of company board slugs to query (for example: stripe, openai, figma).
- `atsPlatforms` (array): ATS platforms to query. Use 'auto' to probe Greenhouse, Lever, and Ashby in parallel first, then SmartRecruiters and Workable if none match.
- `keywordFilter` (string): Optional case-insensitive keyword to match against job title, department, location, or employment type.
- `remoteOnly` (boolean): When enabled, only jobs with workMode equal to 'remote' are returned.
- `maxJobsPerCompany` (integer): Maximum number of filtered jobs to return per company slug (1 to 500).
- `items` (array): Optional array of per-company query objects, e.g. [{"companySlug": "stripe", "atsPlatforms": ["greenhouse"], "keywordFilter": "engineer", "remoteOnly": false, "maxJobsPerCompany": 25}].
- `maxItems` (integer): Safety cap on total normalized jobs pushed to the dataset in a single batch run (1 to 5000).

Example:
```json
{
  "companySlugs": [
    "stripe",
    "openai"
  ],
  "atsPlatforms": [
    "auto"
  ]
}
```

## Output
Each result can include: `jobId`, `companySlug`, `atsPlatform`, `title`, `department`, `location`, `workMode`, `employmentType`, `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `applyUrl`, `publishedAt`, `retrievedAt`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/unified-ats-job-board-aggregator"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~unified-ats-job-board-aggregator/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "companySlugs": [
    "stripe",
    "openai"
  ],
  "atsPlatforms": [
    "auto"
  ]
}'
```
