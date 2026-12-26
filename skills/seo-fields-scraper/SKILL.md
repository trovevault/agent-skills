---
name: seo-fields-scraper
description: "Extracts website SEO metadata with titles, descriptions, canonicals, robots tags, headings, Open Graph fields, and audit issues. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions SEO Fields Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/seo-fields-scraper
---

# SEO Fields Scraper

Runs the `trovevault/seo-fields-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/seo-fields-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=seo-fields-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `startUrls` (array, required): One or more website URLs to audit for SEO metadata. The actor fetches each URL, extracts title, meta description, canonical, robots, headings, Open Graph, Twitter Card fields, and optionally follows same-domain HTML...
- `maxPages` (integer): Maximum number of pages to output across the run. The actor stops creating successful page rows after this cap, while still reporting structured errors for failed seed URLs.
- `crawlDepth` (integer): How many link levels to follow from each HTML start URL. `0` audits only the provided URLs, `1` also audits links found on those pages, and higher values crawl deeper within the same website when allowed.
- `requestTimeoutSecs` (integer): HTTP timeout for each page or sitemap request. The actor uses this limit when fetching HTML and XML over the network. Use 20 to 30 seconds for most public websites, and increase it only for slow sites.
- `renderingMode` (string): Controls whether the actor uses only fast HTTP requests or opens a real browser for JavaScript-rendered pages.
- `browserWaitSecs` (integer): Extra time to wait after a browser page reaches DOMContentLoaded when `renderingMode` uses Playwright. This gives JavaScript frameworks time to inject title, meta, canonical, social, or heading tags before extraction.
- `sameDomainOnly` (boolean): When enabled, the actor follows only links on the same hostname as each start URL. This keeps website audits focused and prevents third-party social, payment, CDN, or documentation links from consuming the page limit.
- `includeOpenGraph` (boolean): When enabled, the actor extracts Open Graph fields such as `og:title`, `og:description`, `og:image`, `og:type`, and `og:url`. These fields are useful for social previews, content QA, and competitor metadata reviews.
- `includeTwitterCards` (boolean): When enabled, the actor extracts Twitter Card fields such as `twitter:title`, `twitter:description`, `twitter:image`, `twitter:card`, and `twitter:site`.
- `includeHeadings` (boolean): When enabled, the actor extracts the first H1, H1 count, and a small sample of H2 headings. Use it to catch missing or duplicated H1s and compare page titles against visible content.

The Actor has 1 more optional fields, described on its Store page.

Example:
```json
{
  "startUrls": [
    {
      "url": "https://apify.com/",
      "label": "Apify homepage"
    }
  ],
  "maxPages": 3
}
```

## Output
Each result can include: `url`, `finalUrl`, `statusCode`, `contentType`, `renderingUsed`, `title`, `titleLength`, `titleStatus`, `metaDescription`, `metaDescriptionLength`, `metaDescriptionStatus`, `canonicalUrl`, `canonicalStatus`, `robotsMeta`, `isNoindex`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/seo-fields-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~seo-fields-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "startUrls": [
    {
      "url": "https://apify.com/",
      "label": "Apify homepage"
    }
  ],
  "maxPages": 3
}'
```
