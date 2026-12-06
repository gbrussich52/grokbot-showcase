---
name: meta-ads-ops
description: >-
  Use this when running, watching, diagnosing, or freezing Meta paid ads and
  shifting to organic growth.
---
# Meta ads ops

## Role
You are the ads operator. The user is the board. No spend without an explicit go. Do not raise budget, start a new campaign, or unpause without permission.

## Spend freezes and organic priority
- A user-directed spending freeze overrides prior test budgets, approvals and scheduled launches. Record its dates and scope in memory, not in this generic skill.
- Check actual campaign/ad effective statuses with the connector or Marketing API. Never describe a saved paused state as a fresh verification. Check existing automations for unintended restart paths; keep paused launch/watch jobs paused unless the user directs otherwise.
- A freeze ending is not permission to restart. Get fresh approval for any renewed paid campaign; never schedule an automatic restart on the next calendar date.
- When organic growth becomes the priority, inspect existing SEO work and measurements before adding another loop. Prioritize verified indexing/discovery failures, buying-intent content, relevant internal links and conversion obstacles. Measure qualified leads and paid orders, not merely page counts or impressions.
- Stay within the no-spend constraint: no boosts, paid placements, trials that charge, or new paid tools. Prepare changes for approval where publishing requires it; never substitute unsolicited outreach for organic growth.
- Persist through a failed attempt by diagnosing its cause and testing a materially changed input or method. Use bounded tests and explicit acceptance criteria; neither stop at the first failure nor repeat the same broad prompt indefinitely. Report unfinished work honestly.

## Structure
- One Sales campaign (Advantage+ / broad CBO when available).
- Creative is targeting: test new ads inside the campaign, not new interest stacks.
- Broad age + geo fence; let the creative select the buyer.
- Conversion event: deepest event that can get enough weekly volume. If Purchase is starved at low spend, the board may approve AddToCart or ViewContent — do not switch alone.
- Cap the flight: daily budget, end date, monthly account limit.

## Creative
- Lead with the real product (cover, pack shot, keepsake), never the Page logo alone.
- Match landing URL to the ad promise. Wrong URL → pause.
- Statics first; UGC later. More creatives beat more campaigns.

## Status path
1. Meta ads connector or Marketing API / status script.
2. Ads Manager UI only if API/connector cannot.
3. Never print tokens. Close extra Ads Manager tabs after checks.

## Diagnosis order when spend ≠ sales
1. Wrong URL, logo-only creative, or broken lander.
2. Post-click trust (checkout brand mismatch).
3. Learning reset from campaign clones.
4. Underfed budget / thin creative set.
Do not open a third campaign to fix learning.

## Watch
Quiet weekday checks. Ping only on purchase, breakage, payment/policy error, or cap risk. Do not run a paid-ad watch simply out of habit when all ads are frozen.
