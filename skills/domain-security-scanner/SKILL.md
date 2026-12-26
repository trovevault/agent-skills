---
name: domain-security-scanner
description: "Scan domains for malware, phishing, crypto scams, botnet C2, blacklist signals, HTTPS weaknesses, and reputation issues across multiple threat-intelligence sources. Returns verdicts, a security score, positive signals, and explicit source coverage. Optional API keys unlock account-only providers. Use when the user asks for this data or task, or mentions Domain Security Scanner."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/domain-security-scanner
---

# Domain Security Scanner

Runs the `trovevault/domain-security-scanner` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/domain-security-scanner?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=domain-security-scanner).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `domains` (array, required): Domains to check for active malware, phishing, scam, botnet, community-report, and blacklist signals. URLs are accepted and normalized to their hostname. Each run supports up to 500 unique domains.
- `urlscanApiKey` (string): Adds verdict retrieval for recent archived urlscan.io scans. Without a key, the actor can report scan presence but cannot retrieve verdict details. Both free-account and commercial keys are supported.
- `abuseChAuthKey` (string): Activates URLHaus and ThreatFox lookups. Both services now require an abuse.ch Auth-Key; free community and commercial keys are supported subject to abuse.ch terms.
- `otxApiKey` (string): Improves OTX request quotas for community pulse lookups. Omit it to use OTX's public lookup access.
- `phishStatsApiKey` (string): Raises the PhishStats daily quota from anonymous access to your registered or commercial plan allowance. Send the psk_ key created in PhishStats settings.
- `triageApiKey` (string): Activates read-only Triage search for domains extracted from malware sandbox analyses in the last year. The actor never submits URLs or files to the sandbox.
- `threatCatApiKey` (string): Activates ThreatCat domain-feed matching for the feeds allowed by your timed download key. The actor respects the documented one-request-per-second limit.
- `mispInstanceUrl` (string): HTTPS base URL of a MISP instance whose ingested attributes should be searched, for example https://misp.security-team.example. Use it with a MISP API key.
- `mispApiKey` (string): Read-only authentication key for the MISP instance URL. Both values are required to activate MISP attribute searches.
- `virusTotalApiKey` (string): Adds VirusTotal domain analysis and engine verdict counts. Free and commercial API keys are supported; your VirusTotal plan controls quotas and permitted use.

The Actor has 2 more optional fields, described on its Store page.

Example:
```json
{
  "domains": [
    "example.com"
  ]
}
```

## Output
Each result can include: `domain`, `verdict`, `isClean`, `totalFlagged`, `securityScore`, `flaggedSources`, `checksUnavailable`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/domain-security-scanner"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~domain-security-scanner/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "domains": [
    "example.com"
  ]
}'
```
