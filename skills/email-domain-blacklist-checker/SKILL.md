---
name: email-domain-blacklist-checker
description: "Check any domain against 15 email blacklists (Spamhaus, SURBL, SpamCop, Barracuda and more) and validate SPF, DMARC and MX records. No API keys required. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions Email Domain Blacklist Checker."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/email-domain-blacklist-checker
---

# Email Domain Blacklist Checker

Runs the `trovevault/email-domain-blacklist-checker` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/email-domain-blacklist-checker?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=email-domain-blacklist-checker).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `domains` (array): One or more sending domains to check against email spam and reputation blacklists. Enter the domain part of an email address — e.g. if you want to check 'contact@mybrand.com', enter 'mybrand.com'.
- `inputDatasetId` (string): Read domains, URLs, or emails from an existing Apify dataset (up to 1000 items) in addition to or instead of Domains to Check.

Example:
```json
{
  "domains": [
    "mybrand.com",
    "newsletter.example.com"
  ]
}
```

## Output
Each result can include: `domain`, `isClean`, `deliverabilityScore`, `totalFlagged`, `flaggedLists`, `hasMx`, `hasSpf`, `spfLookupCount`, `spfExceedsLimit`, `hasDkim`, `dkimSelectorsFound`, `hasDmarc`, `dmarcPolicy`, `hasBimi`, `hasMtaSts`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/email-domain-blacklist-checker"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~email-domain-blacklist-checker/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "domains": [
    "mybrand.com",
    "newsletter.example.com"
  ]
}'
```
