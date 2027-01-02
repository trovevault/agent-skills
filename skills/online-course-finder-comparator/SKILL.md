---
name: online-course-finder-comparator
description: "Find and compare online courses for a learner goal using public Coursera search pages and Skillshare class sitemap discovery. Produces ranked shortlist rows with buyingDecision, goalFitScore, valueForMoneyScore, confidenceTier, missingData and redFlags. Use when the user asks for this data or task, or mentions Online Course Finder & Comparator."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/online-course-finder-comparator
---

# Online Course Finder & Comparator

Runs the `trovevault/online-course-finder-comparator` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/online-course-finder-comparator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=online-course-finder-comparator).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `topic` (string, required): Skill, subject, or course topic to search for. Example: AI agents, Python automation, Excel for finance, UX research. Use a specific phrase for cleaner course discovery.
- `learnerGoal` (string, required): Outcome the learner or team wants after the course. Example: Build practical AI agent workflows for business automation in 4 weeks. This is used to rank fit and explain each recommendation.
- `platforms` (array, required): Course platforms to prospect. Coursera uses public search pages. Skillshare uses its public class sitemap because the search page blocks HTTP requests.
- `decisionContext` (string): Why you are choosing a course. The actor adapts recommendation language for an individual learner, career switcher, certification buyer, team training, or procurement shortlist.
- `experienceLevel` (string): Current learner level. Choose beginner for first exposure, intermediate for practical builders, advanced for experienced practitioners, or any when level does not matter.
- `mustHaveCriteria` (array): Selection requirements that matter most. The actor flags courses that appear to match or miss these criteria and explains missing evidence when public pages do not expose enough data.
- `budgetPreference` (string): How price should affect ranking. Best overall value balances price and quality, cheapest first favors low cost, quality over price rewards proof signals, and free options first favors free or audit-friendly courses.
- `maxCoursesPerPlatform` (integer): Maximum number of course candidates to keep from each platform. Use 3 to 10 for quick recommendations or 20 to 50 for broader L&D research.

Example:
```json
{
  "topic": "AI agents",
  "learnerGoal": "Learn to build practical AI agent workflows for business automation",
  "platforms": [
    "coursera",
    "skillshare"
  ],
  "mustHaveCriteria": [
    "hands-on projects"
  ],
  "maxCoursesPerPlatform": 5
}
```

## Output
Each result can include: `rank`, `buyingDecision`, `whyRankedHere`, `courseTitle`, `platform`, `courseUrl`, `goalFitScore`, `valueForMoneyScore`, `confidenceTier`, `fitReason`, `mainCaveat`, `redFlags`, `nextAction`, `provider`, `courseType`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/online-course-finder-comparator"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~online-course-finder-comparator/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "topic": "AI agents",
  "learnerGoal": "Learn to build practical AI agent workflows for business automation",
  "platforms": [
    "coursera",
    "skillshare"
  ],
  "mustHaveCriteria": [
    "hands-on projects"
  ],
  "maxCoursesPerPlatform": 5
}'
```
