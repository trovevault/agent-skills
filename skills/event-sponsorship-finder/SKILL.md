---
name: event-sponsorship-finder
description: "Find local tech and startup events and rank sponsorship opportunities by audience fit, sponsorability, timing, evidence, and recommended next action. Use when the user asks for this data or task, or mentions Event Sponsorship Opportunity Finder."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/event-sponsorship-finder
---

# Event Sponsorship Opportunity Finder

Runs the `trovevault/event-sponsorship-finder` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/event-sponsorship-finder?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=event-sponsorship-finder).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `cities` (array, required): Cities to search for local events. Use common English city names such as Lisbon, Berlin, London, New York, or San Francisco. One to three cities keeps runs focused and economical.
- `sponsorProfile` (string, required): Describe your company, offer, ideal audience, and sponsorship goal. This context determines audience-fit scoring.
- `themes` (array, required): Topics that should be present in the event or its expected audience. These themes sharpen discovery and fit scoring. Examples: AI agents, developer tools, startup founders, B2B SaaS.
- `dateFrom` (string): Earliest event date to include. Leave blank to start today. Use a future date when planning a specific trip or campaign.
- `dateTo` (string): Latest event date to include. Leave blank for a 60-day window. Two to eight weeks usually provides enough time for sponsorship outreach.
- `maxResults` (integer): Maximum number of ranked opportunities to save. Use 5 to 20 for a weekly review, or a larger value when creating a broader event pipeline.

Example:
```json
{
  "cities": [
    "Lisbon"
  ],
  "sponsorProfile": "A B2B developer-tools company seeking AI founders, technical leaders, and senior engineers for product demos and partnerships.",
  "themes": [
    "AI",
    "startup founders",
    "developer tools"
  ],
  "maxResults": 5
}
```

## Output
Each result can include: `opportunityScore`, `opportunityStatus`, `eventName`, `recommendedAction`, `audienceFitScore`, `sponsorshipPotentialScore`, `timingScore`, `fitReasons`, `sponsorshipSignals`, `evidenceGaps`, `startsAt`, `endsAt`, `city`, `venue`, `attendanceMode`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/event-sponsorship-finder"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~event-sponsorship-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "cities": [
    "Lisbon"
  ],
  "sponsorProfile": "A B2B developer-tools company seeking AI founders, technical leaders, and senior engineers for product demos and partnerships.",
  "themes": [
    "AI",
    "startup founders",
    "developer tools"
  ],
  "maxResults": 5
}'
```
