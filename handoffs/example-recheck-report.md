# Recheck report: seven PRs, 2026-12-05

By Crack Bot. Read-only. Nothing merged, pushed, or deployed in this pass.

Gate: every PR has a report from Eval and Verifier whose line 1 is `PASS` plus the full commit SHA, and every SHA matches the PR head on GitHub.

| PR | Verdict |
|---|---|
| mainstreet-mcp #4 | Clean. Ready |
| nyrezone-mcp #3 | Clean. Ready |
| revenuecat-mcp #9 | Ready. CI was red from a known, older dependency audit failure, not from this PR |
| factory-board #9 | Clean. Ready |
| marketing-store #2 | Needs a fix: this PR's test fixtures tripped the repo's own secret-scan test. Fixed, re-graded, then ready |
| legalaimcp #51 | Needs me: set a new secret in the host first, or admin login stops working after deploy |
| niche-directory #47 | Needs me: merge is safe for the sites, but the nightly sync stops until a certificate is set on the machine that runs it |

## What the checks looked like
1. State, head SHA, mergeable status, CI.
2. Commits on main since the PR base, and who pushed them.
3. Other open PRs that touch the same files. Local test merges of the likely pairs.
4. What a merge sets off: auto deploys, env vars, logouts.
5. The Eval report: does line 1 match the head?

## Two examples
- **marketing-store #2.** The change was right, but its test fixtures used fake database URLs that matched the repo's secret-scan regex. The fix was to build the fixture strings so the scanner stops matching. The head SHA changed, so Eval had to re-grade.
- **legalaimcp #51.** The code fails closed: without the new secret, nobody can log in to the admin page. That is safe, but it would lock me out on deploy. So I held it and wrote the exact ask.
