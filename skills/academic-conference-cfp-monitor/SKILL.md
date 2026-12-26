---
name: academic-conference-cfp-monitor
description: "Monitors conference names, CFP deadlines, registration dates, fees, and attendance mode from academic conference pages. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions Academic Conference CFP & Registration Monitor."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/academic-conference-cfp-monitor
---

# Academic Conference CFP & Registration Monitor

Runs the `trovevault/academic-conference-cfp-monitor` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/academic-conference-cfp-monitor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=academic-conference-cfp-monitor).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `sourceBundles` (array): Recommended built-in conference source bundles maintained by the actor. Use these first if you want the actor itself to discover conferences. `curated-upcoming-deadlines` favors higher-signal upcoming deadline pages.
- `sourcePresets` (array): Advanced override for individual source presets. Most users should use `sourceBundles` instead. Use this only when you want to force a specific built-in source such as Researchr, OpenResearch, or WikiCFP.
- `startUrls` (array): Advanced custom URLs to inspect in addition to built-in bundles. Use this when you want to target a specific conference page, CFP page, or registration page that is not already covered by the actor's built-in sources.
- `followConferenceLinks` (boolean): When enabled, the actor follows links from listing pages to conference detail pages and tries to enrich each row with additional dates, links, and registration fields.
- `keywords` (array): Optional keyword list used to keep only conferences whose name, organizer, summary, location, or URL matches one of the terms. Use this to focus on a field such as machine learning, HCI, or software engineering.
- `countries` (array): Optional list of countries or regions used to keep only conferences that match the extracted country or location text. Use values such as Portugal, Germany, Europe, or Asia-Pacific.
- `dateFrom` (string): Optional lower bound in `YYYY-MM-DD` format. The actor keeps conferences that have at least one relevant date on or after this value, including submission deadlines, notification dates, registration dates, or conference...
- `dateTo` (string): Optional upper bound in `YYYY-MM-DD` format. The actor keeps conferences that have at least one relevant date on or before this value.
- `futureOnly` (boolean): When enabled, the actor prefers conferences with upcoming deadlines or upcoming event dates and filters out clearly past opportunities when enough date information is available. Date range filters override this setting.
- `maxConferences` (integer): Maximum number of conference records to save after parsing and filtering. Lower values keep runs cheaper and are recommended for daily checks.

The Actor has 4 more optional fields, described on its Store page.

Example:
```json
{
  "sourceBundles": [
    "curated-upcoming-deadlines"
  ]
}
```

## Output
Each result can include: `entityType`, `conferenceName`, `trackName`, `parentConferenceName`, `country`, `submissionDeadline`, `registrationDeadline`, `registrationPageAvailable`, `earlyBirdDeadline`, `earlyBirdFee`, `attendanceMode`, `regularFee`, `lateFee`, `feeScope`, `currency`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/academic-conference-cfp-monitor"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~academic-conference-cfp-monitor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "sourceBundles": [
    "curated-upcoming-deadlines"
  ]
}'
```
