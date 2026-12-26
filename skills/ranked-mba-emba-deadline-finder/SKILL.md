---
name: ranked-mba-emba-deadline-finder
description: "Finds current MBA and EMBA application deadlines from official business school pages. Filter by region, country, and program type for applicant and admissions consulting workflows. Use when the user asks for this data or task, or mentions Ranked MBA & EMBA Deadline Finder."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/ranked-mba-emba-deadline-finder
---

# Ranked MBA & EMBA Deadline Finder

Runs the `trovevault/ranked-mba-emba-deadline-finder` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/ranked-mba-emba-deadline-finder?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ranked-mba-emba-deadline-finder).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `regions` (array, required): Regions to search for MBA and Executive MBA deadlines. Choose the geography you care about; the actor decides which ranked and accredited business schools to check inside that region.
- `programTypes` (array, required): Program types to include. Use MBA for full-time MBA programs, EMBA for Executive MBA programs, or both when building a regional admissions calendar.
- `countries` (array): Optional country filter using country names such as Portugal, Czech Republic, France, Spain, United Kingdom, or United States. Leave empty to search every supported country in the selected regions.

Example:
```json
{
  "regions": [
    "Europe"
  ],
  "programTypes": [
    "MBA",
    "EMBA"
  ]
}
```

## Output
Each result can include: `schoolName`, `programName`, `programType`, `rankingCohort`, `rankingBand`, `city`, `country`, `region`, `intakeYear`, `roundName`, `applicationDeadline`, `decisionDate`, `depositDeadline`, `daysUntilDeadline`, `deadlineStatus`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/ranked-mba-emba-deadline-finder"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~ranked-mba-emba-deadline-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "regions": [
    "Europe"
  ],
  "programTypes": [
    "MBA",
    "EMBA"
  ]
}'
```
