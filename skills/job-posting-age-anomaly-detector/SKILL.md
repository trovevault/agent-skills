---
name: job-posting-age-anomaly-detector
description: "Find job postings that have stayed open unusually long in a city and function area. Returns posting age, anomaly flag, hard-to-fill signal, salary when available, and job URL. Use when the user asks for this data or task, or mentions Job Posting Age Anomaly Detector."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/job-posting-age-anomaly-detector
---

# Job Posting Age Anomaly Detector

Runs the `trovevault/job-posting-age-anomaly-detector` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/job-posting-age-anomaly-detector?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=job-posting-age-anomaly-detector).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `city` (string, required): City to scan for job postings. The actor returns postings that match this local market. Example: Munich, Berlin, London, Lisbon. Use the city name a job seeker would type into a job board.
- `functionArea` (string, required): Job family to scan. The actor expands this into practical search terms and labels every output row with the selected area. Example: Customer Success, Software Engineering, Sales, Marketing.
- `keywords` (array): Optional job titles, skills, or phrases to make the scan more precise. Keywords are matched against job titles and descriptions, then combined with the selected function area.
- `ageThresholdDays` (integer): Number of days after which a job posting is flagged as unusually old. Example: 60 means postings open for 60 days or more are marked as age anomalies. Lower values catch more roles but add noise.
- `maxResults` (integer): Maximum rows to return after filtering and deduplication. Example: 50 for a quick scan, 200 for a broader market check. Higher values take longer.

Example:
```json
{
  "city": "Munich",
  "functionArea": "Software Engineering",
  "ageThresholdDays": 60,
  "maxResults": 5
}
```

## Output
Each result can include: `title`, `company`, `location`, `postedAt`, `postingAgeDays`, `exceedsAgeThreshold`, `hardToFillSignal`, `signalReason`, `salaryRange`, `jobUrl`, `descriptionSnippet`, `city`, `functionArea`, `scrapedAt`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/job-posting-age-anomaly-detector"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~job-posting-age-anomaly-detector/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "city": "Munich",
  "functionArea": "Software Engineering",
  "ageThresholdDays": 60,
  "maxResults": 5
}'
```
