---
name: influencer-pricing-calculator
description: "Estimate influencer rates per post, story, reel, video, and more across Instagram, YouTube, TikTok, Twitter/X, LinkedIn, Facebook, Pinterest, and Twitch. Based on 2026 industry-standard formulas. No scraping, no API keys, instant results. Use when the user asks for this data or task, or mentions Influencer Pricing Calculator - Rates by Platform."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/influencer-pricing-calculator
---

# Influencer Pricing Calculator - Rates by Platform

Runs the `trovevault/influencer-pricing-calculator` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/influencer-pricing-calculator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=influencer-pricing-calculator).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `platforms` (array): Select which platforms to include. One result row is returned per platform. Defaults to all 8 platforms.
- `followers` (integer): Total followers or subscribers on the creator's profile. Applied to all selected platforms. Used to determine the tier (Nano / Micro / Mid-tier / Macro / Mega) and base rate.
- `engagementRate` (number): Average engagement rate as a percentage (likes + comments + shares ÷ followers × 100). Enter 3.5 for 3.5%.
- `niche` (string): The creator's primary content niche. Affects rate multiplier: Finance pays premium (2.0×), Entertainment pays below average (0.9×).
- `country` (string): Country where the influencer is based. Rates vary significantly by market — US creators command the highest rates (2.0×), emerging markets lower (0.5×). Leave empty for global average baseline.
- `averageViews` (integer): For YouTube only: average views per video. Used for CPM-based calculation. Leave empty to auto-estimate as 10% of subscribers.
- `currency` (string): Currency for all rate estimates. Calculations are in USD first, then converted (EUR: 0.92, GBP: 0.79).

Example:
```json
{
  "platforms": [
    "instagram",
    "youtube",
    "tiktok",
    "twitter",
    "linkedin",
    "facebook",
    "pinterest",
    "twitch"
  ],
  "followers": 100000,
  "engagementRate": 3,
  "niche": "lifestyle",
  "currency": "USD"
}
```

## Output
Each result can include: `platform`, `followers`, `followerTier`, `engagementRate`, `niche`, `nicheMultiplier`, `engagementMultiplier`, `engagementPricingApplied`, `engagementAlertLevel`, `engagementAlert`, `pricingConfidence`, `estimatedRatePerPost`, `estimatedRatePerStory`, `estimatedRatePerReel`, `estimatedRatePerVideo`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/influencer-pricing-calculator"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~influencer-pricing-calculator/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "platforms": [
    "instagram",
    "youtube",
    "tiktok",
    "twitter",
    "linkedin",
    "facebook",
    "pinterest",
    "twitch"
  ],
  "followers": 100000,
  "engagementRate": 3,
  "niche": "lifestyle",
  "currency": "USD"
}'
```
