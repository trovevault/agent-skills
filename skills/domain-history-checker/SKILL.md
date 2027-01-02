---
name: domain-history-checker
description: "Research the full history of any domain: how old it is, what content it used to host, whether it was ever used for malware or spam, and whether it has any blacklist flags. Essential for domain buyers, SEO professionals, and more who need to do due diligence before acquiring an expired domain. Use when the user asks for this data or task, or mentions Domain History Checker."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/domain-history-checker
---

# Domain History Checker

Runs the `trovevault/domain-history-checker` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/domain-history-checker?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=domain-history-checker).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `domains` (array): Root domains to check against RDAP, Wayback Machine, URLHaus, ThreatFox, and DNS blacklists. Examples: example.com, oldsite.org, https://www.example.net/page.

Example:
```json
{
  "domains": [
    "example.com",
    "oldsite.com"
  ]
}
```

## Output
Each result can include: `domain`, `isClean`, `riskLevel`, `registrar`, `registrationDate`, `expirationDate`, `domainAgeDays`, `hasWaybackHistory`, `waybackFirstSeen`, `waybackLastSeen`, `waybackYearsActive`, `urlhausFound`, `urlhausUrlsCount`, `urlhausActiveCount`, `urlhausUrls`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/domain-history-checker"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~domain-history-checker/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "domains": [
    "example.com",
    "oldsite.com"
  ]
}'
```
