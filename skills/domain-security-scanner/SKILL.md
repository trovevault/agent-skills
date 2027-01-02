---
name: domain-security-scanner
description: "Scan domains and IP addresses for malware, phishing, botnet, attack, and blacklist signals across multiple threat-intelligence sources. Get a verdict, a security score, network owner, and country in one row per target. Use when the user asks for this data or task, or mentions Domain & IP Security Scanner."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/domain-security-scanner
---

# Domain & IP Security Scanner

Runs the `trovevault/domain-security-scanner` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/domain-security-scanner?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=domain-security-scanner).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `domains` (array): Domains to check for active malware, phishing, scam, botnet, community-report, and blacklist signals. URLs are accepted and normalized to their hostname. Each run supports up to 500 unique domains.
- `ipAddresses` (array): Public IPv4 or IPv6 addresses to check for attack, botnet, blacklist, and Tor signals, with network owner and country. Use one address per line, for example 8.8.8.8 or 2001:4860:4860::8888.
- `urlscanApiKey` (string): Adds verdict retrieval for recent archived urlscan.io scans. Without a key, the actor can report scan presence but cannot retrieve verdict details. Both free-account and commercial keys are supported.
- `abuseChAuthKey` (string): Activates URLHaus and ThreatFox lookups. Both services now require an abuse.ch Auth-Key; free community and commercial keys are supported subject to abuse.ch terms.
- `greyNoiseApiKey` (string): Adds GreyNoise classification for IPv4 addresses: whether an address scans the internet, and whether it is malicious or a common business service.
- `ipinfoToken` (string): Adds country, continent, and organization details from IPinfo Lite for IP addresses. The free IPinfo plan includes a token. Network owner and country code are returned without it.
- `otxApiKey` (string): Improves OTX request quotas for community pulse lookups. Omit it to use OTX's public lookup access.
- `phishStatsApiKey` (string): Raises the PhishStats daily quota from anonymous access to your registered or commercial plan allowance. Send the psk_ key created in PhishStats settings.
- `triageApiKey` (string): Activates read-only Triage search for domains and IP addresses extracted from malware sandbox analyses in the last year. The actor never submits URLs or files to the sandbox.
- `threatCatApiKey` (string): Activates ThreatCat domain-feed matching for the feeds allowed by your timed download key. The actor respects the documented one-request-per-second limit.

The Actor has 5 more optional fields, described on its Store page.

Example:
```json
{
  "domains": [
    "example.com"
  ]
}
```

## Output
Each result can include: `domain`, `ipAddress`, `verdict`, `isClean`, `totalFlagged`, `securityScore`, `flaggedSources`, `checksUnavailable`.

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
