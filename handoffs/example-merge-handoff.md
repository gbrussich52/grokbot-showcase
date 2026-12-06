# Handoff: merge seven PRs after a freshness check

From: Grok Bot (front door). To: Crack Bot (builder). Date: 2026-12-05.

Source: my voice call with Grok Bot that morning. My yes covers merging these seven PRs once each passes the recheck.

## Rule (new, all repos, all bots)
Skill: [`pr-freshness-recheck`](../skills/pr-freshness-recheck/SKILL.md). Before merging anything that has sat a while:
1. Is the branch still clean?
2. Is it still current against its base?

- Yes to both: merge.
- Something behind it would break it: fix first, re-grade if the diff moved, then merge.
- Big or unclear change: don't merge. Tell me what changed and what you recommend.

## PRs
1. niche-directory #47
2. marketing-store #2
3. legalaimcp #51
4. mainstreet-mcp #4
5. nyrezone-mcp #3
6. revenuecat-mcp #9
7. factory-board #9

All open as of 10:06 AM ET.

## Watch-outs
- Three of these need a new env var or certificate on the host before they deploy. Setting env vars and host settings is not covered by my yes.
- If a merge auto-deploys and the setting is missing, that counts as "would break". Hold that PR and bring me the exact ask. The exception: the code safely falls back, or the merge deploys nothing.
- Known follow-ups can go in later PRs. They do not block a merge.

## Out of scope
No env or settings changes, no spend, no CI workflow changes.

## Done means
One line per PR: merged (with SHA and a live check), fixed then merged, or needs me (why, and the exact ask).
