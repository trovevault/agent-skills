---
name: crm-hygiene-deduplication-engine
description: "Normalize legal company names, domains, E.164 phones, job seniority/department, and deduplicate CRM records into golden records. Use when the user asks for this data or task, or mentions CRM Hygiene & Deduplication Engine."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/crm-hygiene-deduplication-engine
---

# CRM Hygiene & Deduplication Engine

Runs the `trovevault/crm-hygiene-deduplication-engine` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/crm-hygiene-deduplication-engine?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=crm-hygiene-deduplication-engine).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `csvUrl` (string): Optional public HTTP(S) URL to an RFC-4180 CSV file containing CRM contact records.
- `records` (array): Array of raw CRM contact objects to clean and deduplicate.
- `defaultCountryCode` (string): Default ISO 3166-1 alpha-2 country code used when formatting local phone numbers to E.164.
- `fuzzyThreshold` (number): Minimum Dice bigram similarity (0.0 to 1.0) required to merge contacts sharing the same canonical domain.
- `maxRecords` (integer): Safety cap on the number of input records processed in a single batch run (1 to 100000).

Example:
```json
{
  "records": [
    {
      "id": "crm-101",
      "firstName": "Sarah",
      "lastName": "Jenkins",
      "email": "SARAH.JENKINS@ACME.COM",
      "phone": "(415) 555-0192",
      "company": "Acme Corp., Inc.",
      "website": "https://www.acme.com/about",
      "title": "VP of Revenue Operations"
    },
    {
      "id": "crm-102",
      "fullName": "Sarah Jenkins",
      "email": "sarah.jenkins@acme.com",
      "phone": "+1 415 555 0192",
      "company": "Acme",
      "title": "Vice President, RevOps"
    },
    {
      "id": "crm-103",
      "fullName": "Sara Jenkins",
      "phone": "(415) 555-0192 ext 42",
      "company": "Acme Inc.",
      "website": "acme.com"
    },
    {
      "id": "crm-104",
      "firstName": "Marcus",
      "lastName": "Vance",
      "email": "sales@globex.io",
      "phone": "(212) 555-0144",
      "company": "Globex GmbH",
      "title": "Director of Engineering"
    }
  ],
  "defaultCountryCode": "US",
  "fuzzyThreshold": 0.85,
  "maxRecords": 1000
}
```

## Output
Each result can include: `id`, `firstName`, `lastName`, `fullName`, `email`, `emailValid`, `isRoleEmail`, `isFreeEmail`, `phoneE164`, `phoneValid`, `company`, `canonicalCompany`, `canonicalDomain`, `website`, `title`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/crm-hygiene-deduplication-engine"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~crm-hygiene-deduplication-engine/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "records": [
    {
      "id": "crm-101",
      "firstName": "Sarah",
      "lastName": "Jenkins",
      "email": "SARAH.JENKINS@ACME.COM",
      "phone": "(415) 555-0192",
      "company": "Acme Corp., Inc.",
      "website": "https://www.acme.com/about",
      "title": "VP of Revenue Operations"
    },
    {
      "id": "crm-102",
      "fullName": "Sarah Jenkins",
      "email": "sarah.jenkins@acme.com",
      "phone": "+1 415 555 0192",
      "company": "Acme",
      "title": "Vice President, RevOps"
    },
    {
      "id": "crm-103",
      "fullName": "Sara Jenkins",
      "phone": "(415) 555-0192 ext 42",
      "company": "Acme Inc.",
      "website": "acme.com"
    },
    {
      "id": "crm-104",
      "firstName": "Marcus",
      "lastName": "Vance",
      "email": "sales@globex.io",
      "phone": "(212) 555-0144",
      "company": "Globex GmbH",
      "title": "Director of Engineering"
    }
  ],
  "defaultCountryCode": "US",
  "fuzzyThreshold": 0.85,
  "maxRecords": 1000
}'
```
