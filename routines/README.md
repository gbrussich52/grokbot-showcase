# Routines

Recurring work goes on a clock. Every routine is quiet by default: it messages me only when something clears a bar. Times are US Eastern.

Every routine carries a short note: why it exists, and which job it replaces (or "none"). Grok Bot audits them monthly and kills duplicates, wasteful jobs, and anything that runs every 15 minutes.

| Routine | Owner | When | What it does |
|---|---|---|---|
| Sale watch | Crack Bot | Weekdays 10:30 and 17:30 | Checks for new paid orders on the store. Silent if there are none. On a paid order, it says what sold and for how much. It does not touch ad budgets. |
| Ads watch | Ads | Weekdays 9:00 and 16:00 | One status pull through the ad API. Pings only for a paid order, a wrong landing page, a payment or policy error, or cap risk. A paid-ad freeze keeps it quiet. |
| Daily Google loop | Crack Bot | About 7:00 daily | Rotates through my sites, one a day. Pulls Search Console data, opens one SEO page as a PR, and sends it to Eval and Verifier. After a PASS and a clean freshness check, it merges under a standing yes (one page a day per site), then checks the live page returns 200. |
| AI visibility report | Crack Bot | Mondays 6:15 | Pulls the weekly Search Console AI report and queues edits to the top five pages, one a day. |
| Niche directory nightly | Local machine | 2:00 daily | Picks the best buildable query, drafts a two-sentence intro with a local model, runs the quality gate, and opens a PR. At most one page a night. $0 a month. |
| Weekly rant rollup | Grok Bot | Mondays 9:32 | Rolls new voice-note rants into one draft of skills, topics, and content niches. Quiet if nothing is new. |
| Monday digest | Grok Bot | Mondays 9:00 | Sends one digest of low-urgency lines the other bots queued during the week. Decisions and breakage skip the queue and reach me at once. |
| Skills backup | Crack Bot | Weekly | Copies the skill folder to a private repo. A secret scan runs first, and any hit blocks the push. |
| Fleet audit | Grok Bot | Monthly | Reviews all routines and usage. Kills duplicates, flags cost. Quiet if nothing changed. |

## Cost hygiene
- Connector, API, or CLI first. Browser clicks only for a login or a visual check.
- Local models draft where their quality is enough.
- Bots stay quiet unless a result changes a decision.
- A routine that has nothing to say sends nothing.
