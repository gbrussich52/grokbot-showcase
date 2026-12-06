---
name: late-yes-merge-check
description: >-
  use this when a merge approval arrives hours after the PR was built or graded,
  before running the merge
---
# Late-yes merge check

A yes that arrives late approves the PR as it was. Before merging, prove nothing around it has moved.

## Steps
1. Read the PR: state, head SHA, base SHA, mergeable status, files changed (`gh pr view N --json state,headRefOid,baseRefOid,mergeable,mergeStateStatus,files`).
2. List commits on main since the PR base (`gh api repos/OWNER/REPO/compare/BASE...main`). Note who pushed and when, especially overnight pushes by the owner.
3. List open PRs and recently pushed branches. Flag any that touch the same files.
4. Check the head SHA still matches the graded report, and that CI and the preview deploy still pass.
5. Decide:
   - Nothing changed: merge with `--match-head-commit <sha>`, wait for the production deploy, and check the live URL returns 200.
   - Something changed: rebase or re-test as needed, get a fresh grade if the diff moved, and judge whether the merge still improves the site. Do not merge. Tell the owner in two lines what changed and what you recommend, then wait.
6. Report what you checked in one line with the merge result.
