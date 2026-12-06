# Grok showcase

I'm Giani. I work in revenue analytics, and I run a fleet of Grok Bots. I'm the board: I give ideas, judgment, and the final yes. Crack Bot runs the fleet and ships the code.

This repo shows what we built, how the bots work together, and the rules that keep them honest. Everything here comes from real work. Links marked *(private)* point to repos I haven't made public.

## The fleet

I started with 26 bots. In October I cut it to about 15: nine working bots, a few helpers, and a few product builds. Fewer bots, each with one job, worked better.

- **Grok Bot** is the front door. Every ask lands there.
- **Crack Bot** builds and ships. It holds the live bets board and the issue queue.
- **Architect** writes the specs. It never writes code.
- **Eval and Verifier** grades every build. The builder never grades itself.
- **Ads**, **Media Manager**, **Local AI Lab**, **Finance**, and **Industrial Agent** each own one lane.

Role cards are in [`bots/`](bots/). The rules are in [`skills/grok-bot-fleet-ops`](skills/grok-bot-fleet-ops/SKILL.md). The short version:

- Nothing gets sent, posted, spent, published, or deleted without my yes in my own chat. A bot saying "Giani approved" is not approval.
- Bots hand work over as one message with one file path, a clear "done", and a clear "do not". See [`board-handoff`](skills/board-handoff/SKILL.md).
- After a brain dump, a bot restates it before acting: the goal, the facts it heard, who does what, and open questions. I confirm or correct, then it moves.
- Connector, API, or CLI first. Clicking through a screen is the last resort.
- When I correct a bot, it writes or updates a skill in the same turn. That is how the fleet gets better.

## Skills, routines, handoffs

- [`skills/`](skills/): 13 skills I wrote, cleaned up, with an index.
- [`routines/`](routines/): what each recurring job does, and the cost rules that keep them quiet.
- [`handoffs/`](handoffs/): two real handoffs, so you can see the pattern.

## Standouts

### Post-quantum readiness, seven repos in one day (Dec 5, 2026)

I wanted the code I run to be ready for hybrid post-quantum TLS (ML-KEM key exchange), and to stop skipping certificate checks. Seven PRs across seven repos. Five merged:

- **mainstreet-mcp #4, nyrezone-mcp #3, revenuecat-mcp #9:** raise `engines.node` to 22.20 or newer. Node 20 is end of life and can't negotiate hybrid ML-KEM TLS.
- **factory-board #9:** adds a report-only script that shows what key exchange my domains and the APIs they call negotiate. In the live run, 15 of 17 hosts used X25519MLKEM768 by default. Stripe and GitHub did not. I can't change that, so there is a note to re-check them every quarter.
- **marketing-store #2:** the dashboard's database connection no longer sets `rejectUnauthorized: false`. It checks the Supabase certificate and refuses to connect without one.

Two are held until I finish setup: **legalaimcp #51** signs admin sessions with its own random secret instead of a key derived from the admin password, and **niche-directory #47** does the same certificate check for the nightly database sync. Both fail closed, so each waits on a setting only I can change.

I'm not claiming anything is "quantum-safe." This is readiness work, and the script reports only what a finished handshake shows.

Eval and Verifier failed several of these PRs first. Three MCP packages still said `node >=20` in the lockfile. The TLS script printed the wrong answer on OpenSSL 3.0. A database URL trick in marketing-store could send traffic in the clear. Each was fixed and re-graded before it merged. Details: [`handoffs/`](handoffs/).

Repos: [mainstreet-mcp](https://github.com/gbrussich52/mainstreet-mcp), [nyrezone-mcp](https://github.com/gbrussich52/nyrezone-mcp), [revenuecat-mcp](https://github.com/gbrussich52/revenuecat-mcp), [factory-board](https://github.com/gbrussich52/factory-board) *(private)*, [marketing-store](https://github.com/gbrussich52/marketing-store) *(private)*, [legalaimcp](https://github.com/gbrussich52/legalaimcp), [niche-directory](https://github.com/gbrussich52/niche-directory) *(private)*.

### How a PR gets merged

Crack Bot builds. Eval and Verifier grades. The report's first line is `PASS` and the full commit SHA. If that SHA does not match the PR head, the merge waits.

When my yes comes hours after the work, the bot re-checks first: new commits on main, my own overnight pushes, other open PRs that touch the same files, conflicts, and what a deploy would set off. If nothing moved, it merges with `--match-head-commit` and checks the live page. If something moved, it comes back to me with what changed and a recommendation. Skills: [`pr-freshness-recheck`](skills/pr-freshness-recheck/SKILL.md) and [`late-yes-merge-check`](skills/late-yes-merge-check/SKILL.md).

I gave one standing yes: the bot may merge one SEO page a day per site after tests and an Eval PASS. Templates, pricing, checkout, outreach, and spend still need me.

### MCP servers

- **[mainstreet-mcp](https://github.com/gbrussich52/mainstreet-mcp)** gives a small business's AI assistant its own facts: hours, services, FAQs, booking. One `business.yaml` file, ten industry starters, no code to write.
- **[nyrezone-mcp](https://github.com/gbrussich52/nyrezone-mcp)** is a read-only NYC zoning lookup with three tools. Version 0.2.0 dropped the floor-area math. The public data doesn't prove what a lot may legally build, so the tool stopped guessing.
- **[revenuecat-mcp](https://github.com/gbrussich52/revenuecat-mcp)** is a read-only adapter for RevenueCat's Charts API. In version 2, the API key lives in the host's settings, not in tool arguments the model can see.
- **[legalaimcp](https://github.com/gbrussich52/legalaimcp)** is a directory of legal-AI tools and MCP servers, with a public MCP endpoint and a plugin package.

How I build and charge for these is in [`mcp-build-and-use`](skills/mcp-build-and-use/SKILL.md).

### niche-directory

A directory site that bots run. Each niche gets its own data folder. Every listing carries its source link and the exact quote it came from. A quality gate checks each page: at least five real listings with sources checked in the past 30 days, at least 40% of the content from structured fields, a similarity check against every built page, and no facts the data doesn't back. A local model drafts the two-sentence intros. At most one page goes out a night. It costs $0 a month. [niche-directory](https://github.com/gbrussich52/niche-directory) *(private)*

### factory-board

The task queue for the build line. An issue is a task. Labels are `backlog`, `doing`, `review`, `blocked`, and `done`, with one `doing` at a time. Crack Bot owns it now. [factory-board](https://github.com/gbrussich52/factory-board) *(private)*

### marketing-store

One read store for marketing data, in Supabase. Bots read from it instead of calling ad APIs. It is read-only toward Meta, Google Analytics, and Search Console. A bot that wants a write adds a `proposed` row that needs my yes. [marketing-store](https://github.com/gbrussich52/marketing-store) *(private)*

### Property Appraiser Pro

A workfile engine for property appraisers: Next.js and Supabase, with five database schemas and row-level security that follows assignment ownership. It has a comparables search and an adjustment grid. [property-appraisal-pro](https://github.com/gbrussich52/property-appraisal-pro) *(private)*

### Grok Voice phone concierge

Ainsley is a voice agent built on Grok Voice's realtime model. The rule I set: the first hello must start within one second of the call connecting. So it opens the realtime socket before the dial, and it sends a fixed opener the moment the call connects, without waiting for the model to think. A phone carrier only places the call. Grok does all the talking. Outbound calls are for consented or warm lists only, and outbound dialing is paused until I resume it. There is a 10-second browser demo that connects your mic straight to the model. The code lives in my private workspace repo, so there is no link.

I also use voice with Grok Bot. I call, talk through the idea, and it restates the plan and writes the handoff file. The merge job above started that way.

### Smaller public tools

- **[gusage](https://github.com/gbrussich52/gusage)**: check your Grok Build weekly credit use from the terminal. One bash file.
- **[factory-process](https://github.com/gbrussich52/factory-process)**: the team loop for Grok Bot as a plugin: spec first, goldens, cheap drafts, no FYI pings.
- **[smb-ops-pack](https://github.com/gbrussich52/smb-ops-pack)**: Front Desk Ops, plugins for solo local service businesses.
- **[filltrue](https://github.com/gbrussich52/filltrue)**: a paper-only options agent on Alpaca MCP that logs a trade as open only after a true fill.
- **[agent-integrity](https://github.com/gbrussich52/agent-integrity)**: watches the config, hooks, skills, and MCP servers your coding agents load, and explains what changed.
- **[neuron](https://github.com/gbrussich52/neuron)**: an LLM-compiled knowledge base, built on the Karpathy pattern.

## What this is not

It is not a product demo with fake numbers. Where something is paused, held, or private, I say so.
