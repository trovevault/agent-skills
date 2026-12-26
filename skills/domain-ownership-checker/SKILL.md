---
name: domain-ownership-checker
description: "Check registration dates, expiry, registrar, and availability status for any number of domains at once, without the one-at-a-time limitation of manual lookups. Uses RDAP (the modern replacement for WHOIS) to pull live data directly from domain registries. No API keys. No proxies. Results in seconds. Use when the user asks for this data or task, or mentions Domain Ownership Checker."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/domain-ownership-checker
---

# Domain Ownership Checker

Runs the `trovevault/domain-ownership-checker` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/domain-ownership-checker?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=domain-ownership-checker).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `domains` (array, required): List of domains to check. Any format works: example.com, https://example.com, www.example.com.
- `includeWayback` (boolean): Query the Internet Archive for the domain's first and last snapshot dates. Useful for researching domains you want to acquire — see when it was last actively used and how long it was live.
- `expiryWarningDays` (integer): Flag a domain as expiring soon if it expires within this many days. Defaults to 30.

Example:
```json
{
  "domains": [
    "apify.com",
    "cloudflare.com",
    "example.com"
  ]
}
```

## Output
Each result can include: `domain`, `isRegistered`, `registrar`, `registrationDate`, `expirationDate`, `domainAgeDays`, `daysUntilExpiry`, `isExpiringSoon`, `isPendingDelete`, `isInRedemption`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/domain-ownership-checker"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~domain-ownership-checker/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "domains": [
    "apify.com",
    "cloudflare.com",
    "example.com"
  ]
}'
```
