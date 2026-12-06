---
name: pr-freshness-recheck
description: >-
  use this before merging or deploying any PR that has sat for a while (about an
  hour, or minutes in a fast-moving repo), or when a merge yes arrives after the
  work was built or graded; any repo, any agent
---
# PR freshness recheck

Agents keep pushing. A PR that was clean an hour ago (or five minutes ago in a busy repo) may not be clean now. A yes approves the PR as it was, so prove it still holds before you merge or deploy.

## When
- Any merge or deploy where time has passed since the PR was built, graded, or approved. Rough line: about an hour, less in fast-moving repos.
- Every repo, every agent (builder, spec writer, verifier).

## Steps
1. Read the PR: state, head SHA, base SHA, mergeable status, files changed (`gh pr view N --json state,headRefOid,baseRefOid,mergeable,mergeStateStatus,files`).
2. Is the branch still clean? Mergeable, no conflicts, CI and preview still green, head SHA matches the graded report.
3. Is it still current with the base? Compare base to main (`gh api repos/OWNER/REPO/compare/BASE...main`). List what landed since, who pushed it, and open PRs that touch the same files.
4. Check what merging sets off: auto deploys, env vars or settings the change needs, migrations, logouts.
5. Decide:
   - Clean and current: merge with `--match-head-commit <sha>`, wait for any production deploy, check the live URL.
   - Something behind it would break it, and the fix is small and obvious: fix it, re-run tests, get a fresh grade if the diff moved, then merge.
   - The change is big or unclear, or merging needs a setting, secret, spend, or a step the owner hasn't approved: do not merge. Tell the owner in two or three lines what changed and what you recommend, then wait.
6. Report one line per PR: merged, fixed then merged, or needs the owner, with the reason.
