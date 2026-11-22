# Market changes scan: 2026-11-15 to 2026-11-22

Niche: AI agent / developer tooling, B2B. Scan run on 2026-11-22.

## How to read this

- **Confirmed (page read)** = I read the vendor's own GitHub releases page in this session (github.com/anthropics/claude-code/releases, github.com/openai/codex/releases, github.com/github/copilot-cli/releases, github.com/MCPJam/inspector/releases). Release pages show day and month only; the year 2026 is inferred from context. The Claude Code page was truncated ("Read more") for most releases and I read only the first 100,000 of 116,194 characters, so the bullets below are a subset.
- **(unconfirmed, search summary)** = known only from a web-search summary; the page itself was not read.
- Not reachable from this environment: `github.blog`, `meetzest.com` (DNS blocked), and the `gh api` route to anthropics/claude-code (repo not attached to the session). Nothing from those hosts was read directly.

---

## 1. Big-player launches inside the window

### OpenAI
- **GPT-6.2 Astra and Sol released, 2026-11-17** (unconfirmed, search summary). Available in ChatGPT Work, Codex and the API. API list prices reported: Astra $8 / $40 per million input / output tokens, Sol $2 / $10. VentureBeat reported a negative reception from power users. Sources: https://community.openai.com/t/gpt-6-2-astra-and-sol-are-now-available/1417531 , https://venturebeat.com/technology/essentially-unusable-openai-launches-gpt-6-2-astra-and-sol-to-negative-reception-from-ai-power-users
- **Codex CLI 0.170.0, 18 Nov** (confirmed, page read). WebRTC realtime voice negotiation; "Added automatically refreshed authentication headers for OpenTelemetry HTTP exporters."; "Added experimental support for using identically named MCP servers across environments."; "Fixed MCP OAuth credential races during cancellation, login, and logout." Source: https://github.com/openai/codex/releases
- **Codex CLI 0.171.0, 20 Nov** (confirmed, page read; marked Latest). GPT-6.2 Sol and Astra model catalogs, `codex exec --remote`, `/rc` and `/remote`, custom `/statusline`. "Fixed enterprise MCP sign-in for identity providers that issue ID tokens without refresh tokens." Changelog lines include "Expose Codex rate limits in statusline state", "Expose token usage totals in statusline state", "Normalize managed network requirements before merging". Source: https://github.com/openai/codex/releases
- Alphas 0.172.0-alpha.1/2 and 0.173.0-alpha.1 to .4 were published 18 to 21 Nov with no notes on the page.

### Anthropic
- **Claude Code v2.1.326 (16 Nov), v2.1.327 (17 Nov), v2.1.328 (19 Nov), v2.1.329 (19 Nov), v2.1.330 (20 Nov)** (confirmed, page read). Source for all: https://github.com/anthropics/claude-code/releases . Verbatim bullets that matter for the tracked ideas are in section 4. Headline: v2.1.330 "Added sign-in to organizations managed in Anthropic's Enterprise Admin Console: after `claude auth login`, Claude Code applies the organization's settings and uses its cloud provider or gateway".
- v2.1.330 is also reported to add "Easel" built-in charts and `/loop` tasks up to 30 days (unconfirmed, search summary): https://aicoder.com/news/news-20261120-claude-code-2-1-330-enterprise-admin-console-sign-in-easel-charts-loop-30-days-rm-approval-self-hosted-runner
- Fast mode on Opus 4.8 is reported as deprecated since 2026-10-30 with removal on 2026-11-30 (unconfirmed, search summary; announced before the window, takes effect after it): https://code.claude.com/docs/en/changelog

### GitHub / Microsoft
- **Microsoft Ignite, opened 2026-11-17** (unconfirmed, search summary). Agent 365: MCP server governance across Azure AI Gateway and third-party gateways (preview), local/shadow agent governance (preview), MCP Firewall (preview), plugin and skill access controls (GA). Foundry: multi-turn evaluation, production insights, agent optimizer (GA). Sources: https://news.microsoft.com/events/ignite/2026/book-of-news/ , https://devblogs.microsoft.com/foundry/whats-new-in-foundry-agent-service-at-ignite-2026/
- **GitHub changelog, 2026-11-17** (unconfirmed, search summary): "Monitor GitHub Copilot activity through Microsoft Agent 365" (GitHub Enterprise Cloud with Enterprise Managed Users) https://github.blog/changelog/2026-11-17-monitor-github-copilot-activity-through-microsoft-agent-365/ ; Copilot CLI Microsoft Entra authentication (public preview); GitHub Copilot Evals (public preview); MAI Code 2 and MAI Code 2 Flash in Copilot; GPT-6.2 Astra and Sol in Copilot; Copilot in JetBrains Ignite releases https://github.blog/changelog/2026-11-17-github-copilot-in-jetbrains-ignite-releases/ . Index: https://github.blog/changelog/month/11-2026/
- **GitHub changelog, 2026-11-18** (unconfirmed, search summary): Gemini 4 Neon generally available in Copilot; "Connect Supabase, Box, Calendly, and more to Copilot". Index: https://github.blog/changelog/label/copilot/
- **Copilot CLI 1.0.113 (17 Nov)** (confirmed, page read): "Administrators can disable built-in Browser Use with the managed setting features.browserUse". 1.0.114 (18 Nov): "Fixes and changes" only. Prereleases 1.0.115-0 to -6 (19 to 21 Nov), details in section 4. Source: https://github.com/github/copilot-cli/releases
- Copilot team customizations GA and regex in enterprise shell permission rules (CLI 1.0.111) appeared in search summaries, but I could not establish that either falls inside the 7-day window.

### Vercel
- **Vercel Board, announced 2026-11-18** (unconfirmed, search summary). A message board for agents (task splitting, shared findings, Slack and GitHub sync); lists Claude Code, Codex, Pi, OpenCode, Mastra, LangChain; experimental, all plans. Sources: https://thenewstack.io/vercel-board-agent-swarms , https://explainx.ai/blog/vercel-board-agent-message-board-november-2026

### Cloudflare
- **Private Origins for Application Services** (unconfirmed, search summary), covered by InfoQ about six days before the scan; protects private services including agent backends and MCP servers. Exact announcement date not established. Source: https://infoq.com/news/2026/11/cloudflare-private-origins
- Agents Week was in early November (outside the window).

### Google
- Nothing found inside the window. Context only (outside window): Jules went read-only on 2026-11-11 and goes offline 2026-12-31; Gemini CLI is being moved to Antigravity CLI. Source: https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/ (unconfirmed, search summary)
- AgentDeals week-47 digest says Google removed Claude Sonnet 4.6, Claude Opus 4.6 and GPT-OSS-120b from a $0 plan on 2026-11-18, leaving Gemini 3.8 Flash (unconfirmed, search summary; the product is not named in the summary). Source: https://agentdeals.dev/digest/2026-w47

### Cursor
- Nothing dated inside the window was confirmed. An aggregator says OpenAI models in Cursor are available through 2026-11-25; a follow-up search did not support that date (other sources say OpenAI extended access past 2026-11-12 with no new date). Treat as unresolved. Sources: https://agentdeals.dev/digest/2026-w47 , https://enjoy.dev/blog/cursor-openai-november-12/ (both unconfirmed, search summary)

### Cognition (Devin)
- **Devin Bots**, a tool to supervise teams of Devin agents, reported launched 2026-11-17 (unconfirmed, search summary, thin source): https://kucoin.com/news/flash/cognition-launches-devin-bots-to-manage-ai-coders-valued-at-48-billion
- **Funding talks at a $75bn valuation**, reported 2026-11-21; raise of $2bn or more under discussion, not closed (unconfirmed, search summary): https://thenextweb.com/news/cognition-funding-75bn-valuation-bloomberg-devin

---

## 2. Funding, acquisitions, shutdowns

Inside the window:
- Cognition funding talks, 2026-11-21 (see above). Talks only.
- Langfuse trace-level evaluators reported to have stopped producing results on Langfuse Cloud after 2026-11-16 (unconfirmed, search summary; a deprecation, not a shutdown): https://www.datallmlab.com/blog/llm-observability.html

Could not be placed inside the window (dates missing or just outside):
- LangChain $300M Series C at $3B valuation, reported around 2026-11-13/14 (unconfirmed, search summary): https://aiagentsdirectory.com/news/ai-agents-news-brief-2026-11-14
- A funding tracker lists November 2026 rounds with no exact dates: Bay ($37M Series A plus $13M seed, agent runtime control plane), Graphon Labs ($35M Series A, agent memory), WhiteMatter ($20M Series A, agent identity/policy/observability), Phaze ($8.8M seed, MCP-based computer use). All (unconfirmed, search summary): https://newmarketpitch.com/blogs/news/ai-agent-infrastructure-list-deals
- Meta acquiring Conductor and OpenAI acquiring Pierre Computer were reported 2026-11-04 (outside window): https://aiweekly.co/alerts/meta-buys-conductor-to-run-teams-of-ai-coding-agents-in-parallel
- CrowdStrike agreement to acquire Fiddler, 2026-11-03 (outside window, unconfirmed, search summary).
- A SiliconANGLE piece dated 2026-11-16 mentions Arize as recently acquired; the acquirer and date were not in the summary (unconfirmed): https://siliconangle.com/2026/11/16/at-kubecon-2026-the-illusion-of-ai-control-meets-the-reality-of-implementation/

No acquisition or shutdown of an MCP gateway, registry, agent-auth, memory, browser or sandbox vendor was found with a date inside the window.

---

## 3. Pricing and plan changes

- GPT-6.2 API prices (2026-11-17), see section 1.
- AgentDeals week-47 digest (2026-11-16 to 22) counts 4 pricing changes and 3 stated deadlines, including an OpenAI rate moving from $2.00 to $4.00 input and $10.00 to $20.00 output per million tokens on 2026-12-01 (model not clearly named in the summary) and Cloudflare AI Search usage billing starting 2026-12-01 (unconfirmed, search summary): https://agentdeals.dev/digest/2026-w47
- Upcoming, announced before the window: from December, ChatGPT and Codex usage on Plus, Pro and Business is shared and measured in tokens (OpenAI Help Center page updated 2026-10-31; allowance sizes not published) (unconfirmed, search summary): https://www.unite.ai/openai-sets-shared-chatgpt-and-codex-usage-allowance-for-december/

---

## 4. Tracked ideas

### (a) Pre-rollout testing of coding-agent CLI releases against a team's hooks / managed settings / MCP servers

**Verdict: FOUND (vendor features and one adjacent product move). No dedicated competing product found. No change to release channels or org-level version pinning found in the window.**

Claude Code (confirmed, page read, https://github.com/anthropics/claude-code/releases):
- v2.1.326 (16 Nov): "Fixed managed settings with certain key names stopping Claude Code from starting or affecting other managed files". This is the exact failure class the idea targets.
- v2.1.326: "Added a message explaining why MCP servers stop loading when an administrator adds `managed-mcp.json` during a session"
- v2.1.326: "Fixed PreToolUse hooks in managed settings leaving no OpenTelemetry `tool_decision` event or `permission_denials` entry when they refused a direct tool call"
- v2.1.327 (17 Nov): "Added `x-claude-code-managed-settings-checksum` to the gateway hint headers; sent where managed settings set `CLAUDE_CODE_GATEWAY_HINT_HEADERS=1`, including where they already do". A gateway can now see which managed-settings version a client runs.
- v2.1.327: "Fixed failing hooks showing nothing: SubagentStop in background agents, SessionEnd at `/clear` and `/resume`, and CwdChanged and FileChanged in fullscreen"
- v2.1.328 (19 Nov): "Added `\"onFailure\": \"block\"` for `mcp_tool` hooks, as for command and HTTP hooks: a hook whose call fails blocks the action"
- v2.1.328: "Added a notice in `/status` and `claude doctor` when an OpenTelemetry exporter has no endpoint and its data would likely be lost" (the only `doctor` change seen)
- v2.1.329 (19 Nov): "Added a warning in the conversation, in Claude Desktop and other non-interactive hosts, when hooks in managed settings fail to load"
- v2.1.329: "Added a \"Marketplace auto-update\" row to `/status` that names managed marketplaces that get no automatic updates, and why"
- v2.1.330 (20 Nov): Enterprise Admin Console sign-in applies org settings after `claude auth login` (quoted in section 1).
- Just outside the window, v2.1.323 (12 Nov): "Added `engines[\"claude-code\"]` to `plugin.json`: plugins outside their stated Claude Code version range are not installed, updated or loaded, and install and update pick the newest version that fits".

Copilot CLI (confirmed, page read, https://github.com/github/copilot-cli/releases):
- 1.0.115-2 prerelease (20 Nov): the `/settings` Problems tab reports misspelled nested settings and can open the file to fix them (a config-validation feature); `disableAllHooks` docs now state managed policy hooks keep running; `/permissions` disables Allow All with a reason when policy prohibits it.
- 1.0.115-6 prerelease (21 Nov): "Organization-required plugins can install on the next attempt when a temporary policy change interrupts setup."
- No version pinning, auto-update or doctor entries in the window.

Codex (confirmed, page read): no hooks, `requirements.toml`, doctor or version-pinning entries in 0.170.0 / 0.171.0.

Adjacent product move, MCPJam (confirmed, page read, https://github.com/MCPJam/inspector/releases): "Local harness pack" releases for claude-code 1.0.9 and cursor 1.0.0 (16 Nov) and opencode 1.0.0 (17 Nov), described as signed local runtimes; v3.22.0 (16 Nov) adds "Harness runtime definitions and Copilot CLI support" and "Local-harness evidence precomputed for release gates". MCPJam is moving toward running MCP servers against real coding-agent runtimes, from the MCP-server side rather than the CLI-release side.

Content signal (unconfirmed, search summary): a Nirmata post "How to control Claude Code auto-updates across a team" dated 2026-11-20 appeared in results (https://nirmata.com/2026/11/20/how-to-control-claude-code-auto-updates-across-a-team/); a follow-up search did not return the article, so its contents are unknown. Existing controls named by search summaries of the docs: `autoUpdatesChannel`, `minimumVersion`, `requiredMinimumVersion` / `requiredMaximumVersion` in managed settings (https://code.claude.com/docs/en/setup). I found no evidence these changed this week.

### (b) Scheduled / production OAuth sign-in checks for remote MCP servers

**Verdict: FOUND (small moves). No new product launch and no MCP spec release in the window; nothing new from WorkOS, Stytch, Auth0 or Arcade in the window.**

- MCPJam v3.24.0 (20 Nov) (confirmed, page read): OAuth metadata discovery is now shared across probe, readiness and suites. v3.23.3 (18 Nov): "monitoring-style doorbell notifications"; OAuth code that wrote tokens to browser storage removed. v3.23.2 (18 Nov): a fix keeps a saved sign-in out of the tokenless probe. No bullet about scheduled runs, synthetic checks or alerts in these releases. Source: https://github.com/MCPJam/inspector/releases . Separately, MCPJam's CLI docs are reported to list a suite-level setting for scheduled runs (unconfirmed, search summary; undated, and not shown to cover OAuth sign-in): https://docs.mcpjam.com/cli/reference
- MCPWatch: the only match found is a proof-of-concept security proxy (github.com/vedhaai/MCP-Watch); no OAuth monitoring feature and no dated change (unconfirmed, search summary).
- A competitor to note, date unknown: Elva "MCP Monitor" is described as running scheduled synthetic checks against any remote MCP server (unconfirmed, search summary; not established as inside the window): https://dev.to/mariannec/mcp-monitoring-why-your-agents-fail-silently-and-how-to-catch-it-3nb
- MCP spec: current revision reported as 2026-07-28 (DCR deprecated in favor of Client ID Metadata Documents). A tracker says the draft, as of 2026-11-15, moves its CIMD reference to draft-ietf-oauth-client-id-metadata-document-03 (unconfirmed, search summary): https://nhimg.org/mcp-spec-version-tracker . The MCP blog's latest post is reported as 2026-11-11 (release cycle: six-monthly, next target 2027-03-30), outside the window: https://blog.modelcontextprotocol.io/
- Auth vendors: the newest item found is WorkOS MCP Auth "Claude auto-connect" early access, 2026-11-03 (outside window): https://workos.com/changelog/workos-mcp-auth-supports-claude-auto-connect
- Demand evidence from client release notes this week (confirmed, page read): three clients each fixed a different MCP sign-in break.
  - Claude Code v2.1.329 (19 Nov): "Fixed `claude mcp login` and `/mcp` saying a service doesn't accept sign-ins from Claude Code when the service's client registration had been retired (HTTP 410 Gone)"; also "Fixed an MCP server being signed in again after you cleared its authentication while a token refresh was running". v2.1.328: "Added a \"Server message\" row to a server's page in `/mcp` that shows the JSON-RPC error message of a remote HTTP MCP server that refuses the connection". v2.1.327: remote MCP servers are now retried in the background for about a day after an outage.
  - Codex 0.171.0 (20 Nov): "Fixed enterprise MCP sign-in for identity providers that issue ID tokens without refresh tokens."; 0.170.0: "Fixed MCP OAuth credential races during cancellation, login, and logout."
  - Copilot CLI 1.0.115-1 (19 Nov): "MCP sign-in can continue when a server grants the required scopes but omits an automatically requested refresh-token scope."

### (c) Per-seat usage-limit headroom visibility for teams on Claude Code or Codex plans

**Verdict: FOUND (client-side only). NOTHING found on the admin side: no Anthropic or OpenAI admin-analytics change, no usage-limit change and no new OpenTelemetry rate-limit metric dated inside the window.**

- Codex 0.171.0 (20 Nov) (confirmed, page read): "Expose Codex rate limits in statusline state", plus token usage totals and context usage in statusline state. Rate-limit data is now readable per session on the client, which a wrapper could collect. Source: https://github.com/openai/codex/releases
- Claude Code (confirmed, page read): v2.1.326 (16 Nov) "Added `OTEL_RESOURCE_INCLUDE_HOST` to include `host.name` and `host.id` in OpenTelemetry resource attributes (off by default)"; v2.1.328 "Fixed the error shown when usage credits run out mid-response, which named a rate limit"; v2.1.329 "Fixed `/usage` saying usage credits are off when they had run out or reached the monthly limit...". No rate-limit or headroom metric was added in the bullets I could read. Source: https://github.com/anthropics/claude-code/releases
- Copilot CLI 1.0.115-2 (20 Nov) (confirmed, page read): `--max-ai-credits` applies to resumed sessions; `/rewind` keeps spent AI credits counted.
- Anthropic admin analytics: search summaries describe the existing Team/Enterprise dashboard, spend-report CSV and Enterprise Analytics API; none of the results was specific to this week (unconfirmed, search summary): https://support.claude.com/en/articles/12157520-claude-code-usage-analytics
- OpenAI: the shared ChatGPT + Codex token allowance starts in December (announced 2026-10-31, outside the window). Relevant because per-seat headroom will be measured in a new unit within weeks.
- Zest (meetzest.com): the site was not reachable, so this is (unconfirmed, search summary). Zest's status-line wrapper is described as keeping a snapshot of each session's model, effort, context use and limit meters, with a team view linking engineers' sessions and limit use to pull requests. The search found no evidence that Zest sends limit alerts. Sources: https://meetzest.com/for/claude-usage-tracker/ , https://meetzest.com/for/claude-code-statusline/ . No dated Zest change was found for the window.
- Other tools named in results as doing limit alerts or team limit tables, undated (unconfirmed, search summary): AgentsRoom threshold alerts at 50/75/90% (https://agentsroom.dev/features/usage-limit-alerts), Claude Tuner per-member five-hour and weekly limit table (https://claudetuner.com/claude-team-usage/).

---

## 5. Gaps

- Not checked for lack of results or reach: Browserbase, E2B, Daytona, Mem0, Braintrust, OpenCode (no in-window news surfaced), Cursor's own changelog, Vercel's and Cloudflare's own changelogs, GitHub Changelog entries for 19 to 22 Nov.
- `github.blog` and `meetzest.com` need to be allowed in the session's network settings to confirm the items marked unconfirmed from those hosts.
- The final 16,194 characters of the Claude Code releases page and all truncated release bodies were not read; per-tag pages (github.com/anthropics/claude-code/releases/tag/vX.Y.Z) would complete them.
