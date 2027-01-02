---
name: luma-attendee-profile-exporter
description: "Exports enriched Luma event attendee rows with registration answers, social profile links, company, job title, and follow-up segments. Use when the user asks for this data or task, or mentions Luma Attendee Profile Exporter."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/luma-attendee-profile-exporter
---

# Luma Attendee Profile Exporter

Runs the `trovevault/luma-attendee-profile-exporter` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/luma-attendee-profile-exporter?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=luma-attendee-profile-exporter).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `lumaApiKey` (string): Your Luma API key for a calendar or organization that can manage the target event. Luma API access may require a paid Luma plan. If this is empty, the actor returns a setup-required row explaining what to add.
- `eventId` (string): The Luma event ID to export. It usually starts with evt-. If this is empty, the actor returns a setup-required row explaining what to add.
- `guestStatuses` (array): Select one or more guest statuses to export. Use Approved for the usual attendee follow-up list, or add Pending approval, Waitlist, Invited, or Session when you want a wider event pipeline.
- `maxGuests` (integer): Maximum guests to export. Lower this for quick tests; raise it for full event exports.

Example:
```json
{
  "guestStatuses": [
    "approved"
  ],
  "maxGuests": 500
}
```

## Output
Each result can include: `eventId`, `rowType`, `setupMessage`, `guestId`, `userId`, `guestName`, `firstName`, `lastName`, `email`, `approvalStatus`, `registeredAt`, `invitedAt`, `checkedInAt`, `phoneNumber`, `ethAddress`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/luma-attendee-profile-exporter"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~luma-attendee-profile-exporter/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "guestStatuses": [
    "approved"
  ],
  "maxGuests": 500
}'
```
