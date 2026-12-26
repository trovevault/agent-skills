---
name: email-list-hygiene
description: "Validate and clean email lists before sending campaigns. Checks format validity, MX records, disposable domains, role-based addresses, and domain blacklists — with one record per email and full breakdown of every check performed. Use when the user asks for this data or task, or mentions Email List Hygiene."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/email-list-hygiene
---

# Email List Hygiene

Runs the `trovevault/email-list-hygiene` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/email-list-hygiene?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=email-list-hygiene).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `emails` (array, required): List of email addresses to validate. One per line. Example: john@example.com
- `outputFilter` (string): Which results to include in the output dataset. Use 'risky_and_invalid' to export only emails that need action.
- `checkDomainBlacklist` (boolean): Check each domain against the Spamhaus Domain Block List via DNS. Adds latency (~200ms per unique domain). Enable for higher-confidence results.
- `concurrency` (integer): Number of emails to validate in parallel. Higher values are faster but increase DNS load. Recommended: 10–50.

Example:
```json
{
  "emails": [
    "valid@gmail.com",
    "admin@example.com",
    "user@mailinator.com",
    "test@nonexistentdomain12345.com"
  ]
}
```

## Output
Each result can include: `email`, `domain`, `status`, `checks.formatValid`, `checks.mxValid`, `checks.isDisposable`, `checks.isRoleBased`, `checks.isDomainBlacklisted`, `reason`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/email-list-hygiene"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~email-list-hygiene/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "emails": [
    "valid@gmail.com",
    "admin@example.com",
    "user@mailinator.com",
    "test@nonexistentdomain12345.com"
  ]
}'
```
