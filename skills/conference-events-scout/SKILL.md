---
name: conference-events-scout
description: "Discovers conferences and returns opportunityScore, icpMatch, recommendedEngagement, audienceFit, dates, locations, and websites. Export data, run via API, schedule runs, or integrate with tools. Use when the user asks for this data or task, or mentions Conference Events Scout."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/conference-events-scout
---

# Conference Events Scout

Runs the `trovevault/conference-events-scout` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/conference-events-scout?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=conference-events-scout).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `categories` (array, required): One or more conference markets to search. The actor uses maintained public directories for each category, deduplicates events, then ranks them against your company description.
- `region` (string, required): Geographic region to keep in the final results. The actor filters by detected country, city, and directory region text.
- `dateFrom` (string): Start of the event date range in YYYY-MM-DD format. Leave blank to use today's date. The actor keeps conferences that start on or after this date.
- `dateTo` (string): End of the event date range in YYYY-MM-DD format. Leave blank to use one year from today. A 6 to 12 month window usually gives enough lead time for speaking submissions, sponsorship planning, and travel decisions.
- `maxResults` (integer): Maximum number of ranked conference opportunities to save. Lower values keep runs cheaper and focus on the strongest matches. Use 5 to 20 for review runs, or 50 to 100 when building a larger event database.
- `companyDescription` (string): Short description of the company, product, audience, and commercial goal used for AI scoring. Example: A B2B SaaS company selling web data and automation workflows to developers, agencies, and e-commerce teams.
- `aiProvider` (string): AI service used for opportunity scoring. The default uses Apify's OpenRouter integration and does not require your own LLM token on Apify Cloud.
- `aiApiKey` (string): API key for your selected AI provider. Leave blank when using OpenRouter via Apify or No AI scoring.
- `aiModel` (string): Optional model name for AI scoring. Leave blank to use the actor default for the selected provider.
- `aiBaseUrl` (string): Base URL for an OpenAI-compatible provider, such as https://api.your-provider.com/v1. Use this only when AI Provider is OpenAI-compatible endpoint. Leave blank for OpenRouter, OpenAI, Anthropic, Google, or No AI scoring.

Example:
```json
{
  "categories": [
    "AI & Machine Learning"
  ],
  "region": "Worldwide",
  "maxResults": 5,
  "companyDescription": "A B2B SaaS company selling web data, scraping automation, and AI data workflows to developers, agencies, and e-commerce teams.",
  "aiProvider": "none"
}
```

## Output
Each result can include: `opportunityScore`, `icpMatch`, `name`, `recommendedEngagement`, `audienceFit`, `engagementRationale`, `suggestedTalkTopics`, `relevantUseCases`, `startDate`, `endDate`, `city`, `country`, `region`, `attendanceMode`, `category`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/conference-events-scout"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~conference-events-scout/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "categories": [
    "AI & Machine Learning"
  ],
  "region": "Worldwide",
  "maxResults": 5,
  "companyDescription": "A B2B SaaS company selling web data, scraping automation, and AI data workflows to developers, agencies, and e-commerce teams.",
  "aiProvider": "none"
}'
```
