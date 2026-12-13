# Market file: AI agent / dev tooling (B2B)

Running file. Updated each run; newest entry first. Full sourced detail for each run is in `raw/`.

## Run 2026-12-13 (week 5)

Detail and sources: [raw/2026-12-13-market-changes.md](raw/2026-12-13-market-changes.md). Confirmed items were read on GitHub release pages; funding, pricing, OpenAI, Anthropic-product and third-party-tool items come from search summaries.

- **OpenAI** (unconfirmed): GPT-6.3 Astra released 11 Dec in ChatGPT, Codex and the API, with three times the included Astra usage on Plus, Pro and Business. Codex CLI 0.177.0–0.177.4 (confirmed) makes it the default and exports OpenTelemetry through the managed gateway. The shared ChatGPT and Codex allowance is still not established as live for everyone; no sizes published.
- **Anthropic**: Claude Code 2.1.339–2.1.346 (confirmed): `lockedEffortLevel`, invalid managed `sandbox` values now enforced (breaking), per-request cost in OpenTelemetry, `claude mcp get` redacts secrets. Claude Tag in Slack generally available (8 Dec) and Claude Duet out of preview (10 Dec) (both unconfirmed).
- **GitHub** (confirmed): Copilot CLI 1.0.125; a prerelease shows server-provided explanations when adding a remote MCP server fails.
- **MCPJam** (confirmed): v3.29.0–v3.30.0, Python SDK 1.0.0 and more OAuth conformance checks.
- **Found late, not new**: MCP Canary, scheduled MCP server checks at $49 a month with a public status page for 289 servers (unconfirmed). TokenNibbler ($10 per user a month) and UseJunction, team views of coding-agent seat usage and limits (unconfirmed).
- **Funding** (all unconfirmed): Encore, about $7M for coding agents deploying to a company's own cloud (9 Dec); Viktor $100M Series B and Concept $18M seed, both adjacent.
- Nothing dated inside the week found for Google, Cloudflare, AWS or Grok Build, and no acquisition or shutdown in the niche. No report tied breakage to the `@Cursor` to `@Build` switch on 7 Dec.

Reading: the week's news was a model release and a burst of admin-facing changes in Claude Code. Two small tools found late show that both "monitor my MCP server" and "show my team's limits" already have sellers at $10 to $49 a month.

Market to stop watching: **usage and limit trackers for coding-agent seats**. At least three sellers (TokenNibbler, UseJunction, Zest) plus single-user apps, prices as low as $10 a seat, and vendors improve their own meters in most releases.

## Run 2026-12-06 (week 4)

Detail and sources: [raw/2026-12-06-market-changes.md](raw/2026-12-06-market-changes.md). Confirmed items were read on the vendor's GitHub releases page; everything else (all AWS, Cursor, funding and pricing items) comes from search summaries.

- **Cursor renamed Grok Build** (30 Nov, unconfirmed): `@Cursor` integrations in Slack, GitHub, Linear and Jira must switch to `@Build` from 7 Dec. No confirmed price change.
- **AWS re:Invent** (30 Nov–4 Dec, unconfirmed): IAM identities for agents (preview); Greenlight, policy enforcement outside the agent (preview); AgentCore connections, an admin-approved tool catalog over MCP (public preview); a WAF rule group for MCP traffic; per-agent cost visibility. No prices found.
- **Anthropic** (confirmed): Claude Code 2.1.333–2.1.337. `claude mcp add --web` adds a remote MCP server as a claude.ai connector from the terminal; hooks saved in the Enterprise Admin Console now apply to seats; a config pre-check for the gateway; auto-compact default cut to about 400K tokens (reported by users).
- **OpenAI** (confirmed): Codex CLI 0.174.0 shows live usage, rate limits and quota plan in `/status`. The shared ChatGPT and Codex allowance is not established as started; sizes still unpublished.
- **GitHub** (confirmed): Copilot CLI 1.0.120–1.0.121 adds `/limits predict` and a retry for MCP sign-in from the failure screen.
- **MCPJam** (confirmed): v3.26.1–v3.28.0 focus on evals, recorded sessions and directory-submission packs.
- **Funding and deals** (all unconfirmed): Cognition more than $3bn at $78bn (3 Dec); Kernel, cloud browsers for agents, $60M Series B (1 Dec); Ora, agent-usable websites, $75M (2 Dec); F5 agrees to buy Zenity, agent security, for about $700M (3 Dec).
- Nothing dated inside the week found for Google, Vercel or Cloudflare.

Reading: AWS now sells agent identity, policy enforcement and a managed tool catalog, joining Microsoft and Google. Governance is a platform feature at all three clouds. Vendors keep improving limit and sign-in messages inside their own clients, but none exposes why a connector failed to the server's operator.

Market to stop watching: **browser infrastructure for agents** (cloud browsers, agent-ready web). Two rounds totalling $135M in one week (unconfirmed), capital-heavy, and no recurring complaint in four weeks that a solo builder could address.

## Run 2026-11-29 (week 3)

Detail and sources: [raw/2026-11-29-market-changes.md](raw/2026-11-29-market-changes.md). Confirmed items were read on the vendor's GitHub releases page; the rest come from search summaries.

- **Anthropic** (unconfirmed unless noted): launched Claude Ship, agents that review, fix and approve pull requests (23 Nov); merged connectors and skills into one "plugins" page (23 Nov); announced Skills over MCP in beta (24 Nov; the Claude Code 2.1.332 release note is confirmed).
- **Claude Code 2.1.331** (confirmed): managed marketplaces auto-update by default from 30 Nov.
- **OpenAI**: Codex CLI 0.172.0 (confirmed) starts stdio MCP servers lazily and reports spend-limit errors by scope. The shared ChatGPT and Codex allowance is still due in December with no published sizes.
- **Google** (unconfirmed): Workspace MCP servers and a Cloud Agent Gateway reached general availability; agents must use them for Workspace access from February 2027.
- **Vercel** (unconfirmed): agents can manage AI Gateway routing and budgets through Vercel's MCP server.
- **MCPJam** (confirmed): drives Claude web and ChatGPT web as test runtimes; ingests production MCP traffic.
- **GitHub**: Copilot CLI 1.0.117 (confirmed) adds a managed certificate setting and fixes hook and MCP approval scoping.
- **Funding and deals**: nothing in the niche inside the window. Elastic's agreement to acquire HoneyHive (19 Nov) fell just before it. AWS re:Invent starts 30 Nov.

Reading: platform owners keep absorbing governance (Google's gateway joins Microsoft's from last week), and MCPJam is moving from development tool toward production testing.

Market to stop watching: **LLM observability and evals**. Six independents have been acquired this year, the self-hosting complaints stopped recurring, and the one eval idea examined this week is covered by free templates.

## Run 2026-11-22 (week 2)

Detail and sources: [raw/2026-11-22-market-changes.md](raw/2026-11-22-market-changes.md). Items marked confirmed were read on the vendor's GitHub releases page; the rest come from search summaries.

- **OpenAI** released GPT-6.2 Astra and Sol in Codex on 17 Nov (unconfirmed). Codex CLI 0.171.0 (20 Nov, confirmed) exposes rate limits in the status line and fixes enterprise MCP sign-in without refresh tokens.
- **Anthropic**: Claude Code 2.1.326–2.1.330 (16–20 Nov, confirmed) shipped managed-settings, hook and MCP sign-in fixes, a warning when managed hooks fail to load, and sign-in to organisations managed in an Enterprise Admin Console.
- **Microsoft / GitHub** (17 Nov, unconfirmed): Agent 365 MCP server governance and an MCP firewall in preview; Copilot CLI Entra sign-in in preview; Copilot CLI adds a settings "Problems" tab (confirmed, prerelease).
- **MCPJam** Inspector v3.22–v3.24 (confirmed): harness packs for Claude Code, Cursor and OpenCode; shared OAuth discovery.
- **Vercel Board** (18 Nov, unconfirmed): a message board for agent sessions.
- **Cognition** reported in talks to raise at a $75bn valuation (unconfirmed, not closed).
- **Coming in December**: ChatGPT and Codex usage on Plus, Pro and Business becomes one shared allowance.
- No acquisition or shutdown dated inside the week was found.

Reading: big players are moving into MCP governance (Microsoft) and config self-checks (Anthropic, GitHub). That strengthens the "stop watching governance" call and puts pressure on Ringcheck.

Market to stop watching: **approval and permission tooling for agents** (week 1: crowded; week 2: every SDK is patching fail-open gates in place and Microsoft shipped a firewall).

## Run 2026-11-15 (first run)

Detail and source links: [raw/market-map.md](raw/market-map.md). Almost every price, funding and revenue figure there comes from web-search summaries of third-party pages, because vendor sites could not be opened from this environment. Only GitHub facts were read directly. Treat figures as unconfirmed unless the raw file marks them `[GH]`.

### How the money flows

1. Developers and companies pay coding-agent subscriptions: $20 / $100 / $200 per seat per month is the standard ladder, or metered credits (Copilot since June 2026).
2. Coding-agent vendors pay model providers for tokens.
3. Agent builders pay infrastructure by usage: sandboxes per vCPU-second, browsers per hour, observability per trace.
4. Enterprises pay governance vendors (MCP gateways, agent identity), mostly on quote. 2026 venture rounds and acquisitions cluster here.
5. Frameworks, protocols and registries are free; they are distribution for the layers above.

### Five biggest products

| # | Product | Scale | Price |
|---|---|---|---|
| 1 | Cursor | $3B ARR (May 2026) | $20 / $60 / $200; Teams $40/user |
| 2 | Claude Code | >$2.5B run-rate (Feb 2026) | $20 / $100 / $200 |
| 3 | GitHub Copilot | 4.7M paid (Jan 2026); revenue undisclosed | $10 / $39; metered credits |
| 4 | Cognition (Devin) | ~$0.9–1B run-rate (unconfirmed) | $20 / $200; Teams $80 + $40/seat |
| 5 | OpenAI Codex | no revenue figure found | via ChatGPT plans, $8 to $500 |

Positions 3–5 are an ordering on incomplete data, not a sourced ranking.

### Growing

- Coding agents: every major player raised or was acquired at a step-up in 2026.
- MCP security and governance gateways: Runlayer $30M (June), WhiteMatter $20M (2026-11-10).
- Agent identity: WorkOS $100M at $2B, Arcade $60M Series A, Oasis $120M.

### Dying, shrinking or absorbed

- Independent LLM observability: Langfuse → ClickHouse, Helicone → Mintlify, Promptfoo → OpenAI, Galileo → Cisco, Arize → Dynatrace ($915M).
- Roo Code (shut down 2026-05-15), Kilo Code → Anaconda, AutoGen in maintenance, OpenAI Agent Builder shutting down 2026-11-30.
- Agent memory: thinnest funding, and Anthropic and Cloudflare shipped native memory.
- Sandbox compute is near-commodity (E2B and Daytona list the same per-vCPU price); Daytona went closed-source.

### Pay a lot and still complain

- **Coding-agent subscriptions** are the clearest case: $100–$200 seats with opaque, jumping usage meters (Claude Code, Codex) and metered billing surprises (Copilot).
- LangSmith trace billing is a weaker fourth.

### Markets to watch / stop watching

- Stop watching (too funded or too close to vendor roadmaps for a solo builder): MCP gateways and governance, agent identity, sandboxes, agent memory, human-in-the-loop approval tools.
- Watch: the operational gaps around coding-agent fleets in small and mid-size teams (see `ideas.md`).

### Sources unavailable this run

Reddit, Hacker News, X, G2 and vendor sites could not be read directly. Evidence is GitHub issues and discussions plus web-search summaries.
