---
name: executive-pdf-report-generator
description: "Generate print-ready branded PDF reports, audit scorecards, sales proposals, and invoices from JSON or Markdown with inline SVG charts. Use when the user asks for this data or task, or mentions Executive PDF & Branded Report Generator."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/executive-pdf-report-generator
---

# Executive PDF & Branded Report Generator

Runs the `trovevault/executive-pdf-report-generator` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/executive-pdf-report-generator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=executive-pdf-report-generator).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `template` (string): Built-in print-ready HTML/CSS template to use when generating a quick single report.
- `title` (string): Main document title displayed in the report header.
- `subtitle` (string): Optional subtitle displayed under the main report title.
- `companyName` (string): Organization or brand name displayed in the report header and footer.
- `primaryColor` (string): Primary brand hex color for headers and typography (e.g. #0f172a).
- `accentColor` (string): Accent brand hex color for highlights, badges, and chart bars (e.g. #09b1ba).
- `markdownBody` (string): Report body written in Markdown (headings, bold, italic, and bullet lists). Rendered inside an Overview section.
- `pageSize` (string): PDF page dimensions for rendering.
- `items` (array): Optional array of rich report definitions for multi-report batches, KPI grids, inline SVG charts (bar, horizontal_bar, donut), tables, audit scorecards, sales proposals, or invoices.
- `includeMetadata` (boolean): When enabled, includes generatedAt ISO timestamp in dataset output records.

The Actor has 1 more optional fields, described on its Store page.

Example:
```json
{
  "template": "executive_report",
  "title": "Q4 E-Commerce Margin & Performance Summary",
  "subtitle": "Executive Briefing",
  "companyName": "Trove Vault",
  "primaryColor": "#0f172a",
  "accentColor": "#09b1ba",
  "markdownBody": "## Executive Summary\nCross-border landed cost optimization improved net margin by +2.1% across EU and UK channels.",
  "pageSize": "A4"
}
```

## Output
Each result can include: `id`, `template`, `title`, `fileName`, `byteLength`, `pdfUrl`, `kvsKey`, `pageSize`, `landscape`, `generatedAt`, `runId`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/executive-pdf-report-generator"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~executive-pdf-report-generator/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "template": "executive_report",
  "title": "Q4 E-Commerce Margin & Performance Summary",
  "subtitle": "Executive Briefing",
  "companyName": "Trove Vault",
  "primaryColor": "#0f172a",
  "accentColor": "#09b1ba",
  "markdownBody": "## Executive Summary\nCross-border landed cost optimization improved net margin by +2.1% across EU and UK channels.",
  "pageSize": "A4"
}'
```
