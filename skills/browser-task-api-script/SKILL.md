---
name: Browser task → API script
description: >-
  Use this when a repeated Grok Bot / computer-use / browser click path is
  burning tokens — reverse it into a direct API or CLI script with existing
  auth.
---
# Browser task → API script

## When
A teammate or you keep driving a web UI (Ads Manager, dashboards, consoles) for the same read/write. Clicks burn tokens and break when the GUI changes.

## Steps
1. Name the exact outcome (e.g. “ad spend + campaign status for one store”).
2. Prefer an official API/CLI over cookie scraping. Look for tokens already in the project `.env.local` / connectors.
3. If you must learn the wire format once: one instrumented browser/computer-use run, capture request URL + headers + body; then stop using the UI.
4. Write a small script next to the project (`scripts/…`) that:
   - loads secrets from env files without printing them
   - calls the API
   - prints a short human summary
   - exits non-zero on auth/Graph errors with a clear `NEEDS_BOARD` line when a human must refresh a token
5. Point the owning agent’s description at the script as the DEFAULT path; UI is fallback only.
6. Run the script once and paste the result to the user.

## Example (done)
- Outcome: ad spend and campaign status for one store.
- Script: a short status script in the project's `scripts/` folder, run by the Ads bot.
- Auth: a system-user token in a local env file. Never printed.
- Owner: Ads bot.

## Do not
- Re-click the GUI for status when the script works
- Log access tokens
- Use stolen session cookies when a system-user / API token exists
