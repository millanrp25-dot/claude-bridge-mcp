# Market changes scan: 2026-11-29 to 2026-12-06

Niche: AI agent / developer tooling, B2B. Scan run on 2026-12-06.

## How to read this

- **Confirmed (page read)** = read in this session on github.com: the releases pages of anthropics/claude-code, openai/codex (list page plus `/releases/latest`), github/copilot-cli and MCPJam/inspector (list page plus v3.26.1, v3.27.0, v3.28.0), and the issue list and issues #1380 and #1396 of anthropics/claude-ai-mcp. Release pages show day and month only; the year 2026 is inferred. The Claude Code page was read for its first 100,000 of 126,347 characters, and release bodies are truncated on the page, so the bullets are a subset. Pages were read through a summarizing fetcher: Claude Code and Copilot CLI bullets are quoted as it returned them; MCPJam and Codex 0.174.0 bullets are mostly its paraphrases.
- **(unconfirmed, search summary)** = known only from a web-search summary; the page itself was not read. This covers every AWS, Cursor, funding and pricing item below.
- `gh api` was refused for all four third-party repositories in this session (403, repository not enabled), so GitHub was read through page fetches only.
- Tracked-idea labels: (a) Connector Doctor, (b) Ringcheck, (c) Headroom, same as last week.

---

## 1. Big-player launches inside the window

### Cursor (now Grok Build)
- **Cursor renamed "Grok Build", announced 2026-11-30** (unconfirmed, search summary). SpaceX Super Intelligence posted "Cursor is now Grok Build" on grok.com; the Cursor desktop app becomes the Grok Build desktop app, the existing Grok Build terminal tool becomes a companion running Cursor's agent harness; a rewritten Agents Window is claimed 3x (one outlet: 3 to 10x) faster; an `/import-claude` command is reported. From 2026-12-07, teams tagging `@Cursor` in Slack, GitHub, Linear or Jira must use `@Build`; CLI and API automations are reported to keep working. One outlet dates the rename 1 Dec. Sources disagree on whether cursor.com redirects or shows a banner. Sources: https://thenextweb.com/news/grok-build-cursor-rename-spacexsi-agents-window , https://mlq.ai/news/spacex-rebrands-cursor-as-grok-build-and-says-the-rewrite-is-3-10x-faster/ , https://www.technology.org/2026/12/01/cursor-renamed-grok-build-spacexsi-agents-window-build-december-7/ , https://dev.to/jamilxt/cursor-is-now-grok-build-what-actually-changes-before-december-7-235c
- Pricing: third-party pages list the same tiers as last week (Free, Plus $8, Premium $30, Super $100, Ultra $200; Teams $30 to $200 a seat) and one says prices were unchanged on 4 Dec. One page says a third-party model's rate doubled on 1 Dec to $4 / $20 per million input / output tokens, without my being able to establish which model (unconfirmed, search summary, single source): https://munderdiffl.in/blog/cursor-pricing/ , https://spiritt.ai/resources/guides/cursor-pricing . A gate.com item says the new Premium tier needs separate API fees and that OpenAI model access is unresolved (unconfirmed): https://www.gate.com/news/detail/cursor-renamed-grok-build-new-premium-requires-separate-api-fees-gpts-25983339

### AWS re:Invent (30 Nov to 4 Dec) — all unconfirmed, search summary; AWS's own pages were not read
- **IAM for agents (preview, 1 Dec)**: a verifiable identity for each agent and sub-agent; issuance supported on EKS, AgentCore Runtime and AgentCore Gateway; no extra charge for issuance in preview. https://finance.biggo.com/news/a5cfe6c5-0b90-492f-813b-e9a47668ee1c , https://jamesm.blog/news/aws-reinvent-2026-announcements/
- **AWS Greenlight (preview, 1 Dec)**: agent rules turned into policies, checked with automated reasoning, enforced outside the agent on an AgentCore gateway or in a Strands Box. https://jamesm.blog/news/aws-reinvent-2026-announcements/
- **AgentCore connections (public preview)**: an admin sets up a tool once from an AWS catalog (GitHub, Atlassian, Stripe, PagerDuty, Linear, Zapier named) or from a public MCP endpoint and approves which actions agents may take; AgentCore handles auth and enforces the approved set. This is a managed MCP gateway with an allowlist. https://www.ryzlabs.com/b/aws-reinvent-2026-ai-agents , https://ranthebuilder.cloud/blog/aws-re-invent-2026-top-announcements-and-takeaways/
- **AgentCore, other**: Gateway Step Functions connector exposing state machines as MCP tools; Runtime supports MCP protocol version 2026-07-28; per-agent cost visibility; built-in evaluations said to be about 10x cheaper; third-party guardrails; Agent Registry fleet view. Release notes page: https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html ; summaries: https://www.logeshwaran.org/2026/12/aws-reinvent-2026-announcements.html
- **AWS WAF AI Security managed rule group**: recognises MCP and A2A traffic, blocks malformed messages, can call Bedrock Guardrails for prompt-injection checks. https://signiance.com/aws-reinvent-2026-announcements-what-changed-for-builders-on-day-1/
- **AWS Context**: a context graph agents query over MCP; one table lists it as generally available in three Regions, status not otherwise established. https://www.ryzlabs.com/b/aws-reinvent-2026-ai-agents
- **Kiro**: shared "Kiro Crew" team workspace with common memory, skills and scheduled tasks (30 Nov); Kiro on web, iOS and Android with persistent bots for code review and issue triage. https://jamesm.blog/news/aws-reinvent-2026-announcements/ , https://itwire.com/business-it-news/data/aws-re-invent-2026-wrap-ai-agents-get-a-home-a-budget-a-rulebook-and-a-security-guard
- **Amazon Ergo**: an open-weight model for coding and agents, on Bedrock and in Kiro. https://www.logeshwaran.org/2026/12/aws-reinvent-2026-announcements.html
- AgentCore Payments appears in a 30 Nov Amazon developer digest title; details not established. https://dev.to/amazonappdev/amazon-dev-news-aws-reinvent-2026-agentcore-payments-nov-30-2026-37l1
- Official briefing (not read): https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates . No pricing for any of these was found.

### Anthropic
- **Claude Code v2.1.333 (30 Nov), v2.1.334 (1 Dec), v2.1.335 (3 Dec 00:17), v2.1.336 (3 Dec), v2.1.337 (4 Dec)** (confirmed, page read): https://github.com/anthropics/claude-code/releases
  - v2.1.335: "Added `claude mcp add --web` to add a remote MCP server as a claude.ai connector from your terminal, on paid plans"; "Added an `Interrupt` hook event ..."; cloud sessions load plugins and mods from a repository's `.claude/skills`.
  - v2.1.336: "Added hooks and a status line to the settings that Claude Code applies from an organization managed in Anthropic's Enterprise Admin Console, including hooks already saved in the console"; new `allowedAdminConsoleOrgUUIDs` managed setting; identity-provider sign-in for an Amazon Bedrock proxy.
  - v2.1.334: "Gateway: Added `claude gateway --config <file> --check config` to check a config file without starting, and a start now reports a bad managed policy before it connects to Postgres".
  - v2.1.333: mods can send records to an OpenTelemetry collector as `claude_code.plugin_event`; `claude plugin validate` gains a `Runs` list; new `ui.key` and `session.load` mod events.
  - v2.1.337: `/plugin install <git address>`; `built_in` added to the MCP server details hooks receive.
- Reported by third-party trackers (unconfirmed, search summary): auto-compact at about 400K tokens instead of about 1M on most 1M-context models since 2.1.334, rolling out in stages; Enterprise Admin Console organizations now stop local MCP servers when "Allow local MCP servers" is off unless allowlisted; Projects redesign in beta on Team and Enterprise since 30 Nov with default-on from 9 Dec for some Team organizations. https://www.vandeblaak.com/blog/friday-claude-code-nieuws-2026-12-04/?lang=en , https://releasebot.io/updates/anthropic/claude , https://www.gradually.ai/en/changelogs/claude-code/
- The plugins rollout to Team was due to start 30 Nov (last week's file); I found no source confirming it began.

### OpenAI
- **Codex CLI 0.174.0, 4 Dec** (confirmed, page read, marked Latest; bullets paraphrased by the fetcher): `/status` "opens a tabbed report with live usage, rate limits, and the active chat's confirmed permissions" and shows the quota plan; managed MCP requirements refresh in place; local managed requirements can include gateway enrollment; remote plugin installs and updates verify signatures and digests; per-server MCP startup timing; recovery from expired MCP HTTP sessions. https://github.com/openai/codex/releases/latest . Alphas 0.176.0-alpha.14 to .23 (5 to 6 Dec) have no notes: https://github.com/openai/codex/releases
- **Shared ChatGPT + Codex allowance**: see section 3. Not established as started.
- No other OpenAI launch dated inside the window was found. A third-party blog says Agent Builder and Evals (AgentKit) stop being available after 2026-11-30, per a notice dated June (unconfirmed, search summary, not checked against OpenAI): https://godofprompt.ai/blog/openai-devday-2026/

### GitHub / Microsoft
- **Copilot CLI 1.0.120 (3 Dec), 1.0.121 (4 Dec, Latest), prereleases to 1.0.122-1 (4 Dec)** (confirmed, page read): https://github.com/github/copilot-cli/releases
  - 1.0.121: "Enter or replace an OAuth client secret and retry sign-in directly from the MCP authentication failure screen."; "Show MCP servers that need sign-in under 'need sign-in' instead of 'still pending' in the CLI startup summary."; "Install marketplace plugins from HTTPS ZIP archives, with optional SHA-256 verification."; "Show rate-limit reset times 24 hours or more away in your local time zone instead of UTC."
  - 1.0.120: "`/limits predict` suggests a session AI-credit limit after Copilot Fusion High selects a model and replies"; "Plugin and MCP commands now identify which repository settings files could not be loaded and explain why."
  - 1.0.122-1 (prerelease): "Allow organizations to permit allow-all mode only with mandatory sandbox enforcement".
  - A 1.0.119 entry dated 2 Dec (ACP mode honors `--max-ai-credits`; top-up offered at 90%) is reported from the changelog file (unconfirmed, search summary): https://github.com/github/copilot-cli/blob/main/changelog.md
- **Copilot usage metrics API adds per-user pull request activity, 2026-12-04** (unconfirmed, search summary): https://blog.github.com/changelog/2026-12-04-copilot-usage-metrics-api-adds-pull-request-activity-to-user-reports/
- AI usage REST API shows per-model token counts behind AI credits, 2 Dec (unconfirmed, search summary, third-party tracker): https://www.devagentradar.com/assistants/github-copilot
- Eight more Copilot MCP connectors, still public preview as of 4 Dec (unconfirmed, search summary): https://shattered.io/github-copilot-mcp-connectors-eight-added-public-preview-acp-dec-4/
- Copilot Fusion discount: one news piece says it ended 30 Nov with standard rates from 1 Dec; GitHub's docs are summarized as saying the 30% discount runs through 31 Dec. Conflict not resolved (unconfirmed): https://theoptimist.news/github-microsoft-copilot-december-1-billing-changes/ , https://docs.github.com/en/copilot/concepts/billing-and-usage/individuals/billing
- Upcoming, announced 25 Nov (outside the window): Copilot code review billing defaults to the organization on 2026-12-30: https://blog.github.com/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization/

### Google, Vercel, Cloudflare
- Nothing dated inside the window was found for any of the three. Searches returned only older material. Their own changelogs were not read.

### MCP protocol
- The MCP roadmap is summarized as targeting the next specification release for 2027-03-30, replacing an earlier December 2026 target. When the roadmap page changed was not established, so this may predate the window (unconfirmed, search summary): https://modelcontextprotocol.io/development/roadmap

---

## 2. Funding, acquisitions, shutdowns (all unconfirmed, search summary)

Inside the window:
- **Cognition (Devin): more than $3B at a $78B post-money valuation, announced 2026-12-03.** Third round this year; run rate reported above $1.4B; Devin at 14,000 engineers at Citi. https://thenextweb.com/news/cognition-3b-round-78b-valuation-devin , https://dealroom.co/news/178675-cognition-raises-3b-at-a-78b-valuation-tripling-its-price-in-seven-month/
- **Kernel (cloud browsers for agents): $60M Series B at a $600M valuation, led by Lightspeed, announced 2026-12-01.** Total funding $82M; 4,000 customers claimed; money earmarked for agent identity, authentication, observability and payments. https://www.finsmes.com/2026/12/kernel-raises-60m-in-series-b-funding.html , https://www.pymnts.com/news/artificial-intelligence/2026/kernel-raises-60-million-to-help-ai-agents-make-payments/
- **F5 agrees to acquire Zenity (AI agent security/governance) for about $700M, 2026-12-03.** Closing targeted for F5's fiscal Q2 2027. https://newzino.com/story/f5-acquires-zenity
- **Ora: $75M across seed and Series A, announced 2026-12-02** (Sequoia and Index led the seed, Bessemer the Series A; $435M valuation reported). Makes websites usable by agents; adjacent to the niche. https://ora.ai/blog/we-raised-75m , https://www.unite.ai/ora-raises-75m-across-seed-and-series-a-to-build-an-agent-ready-web/
- Baseten (inference): $3B at $30B, reported the same day as Cognition (3 Dec); adjacent, single source. https://aibacon.net/posts/cognition-78b-baseten-30b-same-day-3b-rounds-dec-3.html
- Kindo, $30M for an agent management platform: in the 5 Dec brief, date not established, not found elsewhere. https://aiagentsdirectory.com/news/ai-agents-news-brief-december-5-2026

Shutdowns: the Cursor name is retired (section 1). No shutdown of an MCP gateway, registry, observability, memory, sandbox or agent-auth vendor was found inside the window. No in-window deal was found for Langfuse, Braintrust, Arize, Mem0, Browserbase, E2B or Daytona.

---

## 3. Pricing and plan changes

- **OpenAI shared ChatGPT + Codex allowance: NOT established as started; sizes still unpublished.** Every source found is forward-looking and gives only "December 2026"; none names a start date or reports the change as live, and none gives allowance sizes. What is reported: Plus, Pro and Business draw from one token-based pool covering Work, Codex and (on Plus and Pro) ChatGPT for Excel; Instant chat is outside it; Plus and Business Standard reset on a five-hour window with weekly limits; Business Premium is described as five times a Standard seat; a separate cap per card and device applies to paid accounts. The claim that Pro has no five-hour limit comes from two secondary sources only. All trace to OpenAI's help article "Understanding ChatGPT and Codex usage limits", updated 2026-10-31, which I did not read (unconfirmed, search summary): https://www.techrepublic.com/article/chatgpt-codex-shared-usage-limits/ , https://www.androidauthority.com/chatgpt-codex-shared-usage-limits-3739254/ , https://max.nardit.com/articles/chatgpt-codex-shared-usage-limits-tokens , https://mean.ceo/tpost/chatgpt-codex-shared-limits
  - Possibly related, confirmed: Codex 0.174.0 (4 Dec) makes `/status` show the quota plan and live usage. The notes do not mention a shared allowance.
- Cursor/Grok Build: rename with no confirmed price change; one unverified report of a model-rate doubling on 1 Dec (section 1).
- Copilot Fusion discount end date disputed (section 1).
- Claude Code auto-compact at about 400K tokens (section 1) changes how far a seat's allowance goes, though it is not a plan change.

---

## 4. Tracked ideas

### (a) Connector Doctor: why does Claude's custom connector fail for my remote MCP server

**Verdict: NOTHING from Anthropic (no connector debug log, test-connection or connector-health feature found). NOTHING new from MCPJam on diagnosing a claude.ai or ChatGPT connector failure or on scheduled production checks. No new "MCP connector debugger" or public sign-in status page found. FOUND: demand continued, and one adjacent Anthropic change (`claude mcp add --web`).**

Anthropic side:
- **`claude mcp add --web`, Claude Code v2.1.335, 3 Dec** (confirmed, page read): adds a remote MCP server as a claude.ai connector from the terminal, on paid plans. The bullet says nothing about what it reports on failure. It is a new, scriptable way to trigger the claude.ai add-connector flow, worth testing as a probe.
- Client-side fixes (confirmed, page read): v2.1.335 "Fixed MCP servers with five-minute OAuth access tokens getting a token refresh before every request; short-lived tokens are now used for half their lifetime"; v2.1.337 "Fixed signing in to an MCP server from VS Code, Claude Desktop or Remote Control deleting a still-working sign-in that another session had stored"; v2.1.336 "Fixed a delay of up to 25 seconds before tools appear from HTTP MCP servers whose change-notification stream is never acknowledged".
- anthropics/claude-ai-mcp issue list, sorted by update (confirmed, page read; 23 of the 25 shown are open): https://github.com/anthropics/claude-ai-mcp/issues?q=sort%3Aupdated-desc . Opened in the window:
  - #1396 (5 Dec) "Custom connector OAuth: valid code returned to auth_callback but Claude never calls the token endpoint"
  - #1380 (1 Dec) "OAuth completes (302 to auth_callback with code/state/iss) but Claude never calls /oauth/token"
  - #1383 (2 Dec) custom Entra-backed connector, resource resolves to generic Microsoft Graph
  - #1374 (30 Nov) "Google Docs custom connector: every read/update fails since Nov 27, 2026 (scope mismatch)"
  - #1390 (3 Dec) "Unable to connect to Snowflake"; #1378 (1 Dec) GitHub connector regression of #1348
  - #1385 "Custom connector fails after initialize (200 OK)", about 3 Dec (unconfirmed, search summary): https://github.com/anthropics/claude-ai-mcp/issues/1385
- #1396 read in full (confirmed): https://github.com/anthropics/claude-ai-mcp/issues/1396 . Open, "Backlog", no Anthropic reply. The operator has two `ofid_` reference IDs and nginx access logs, verified every endpoint by hand, and asks Anthropic which step failed. No self-serve diagnostic is mentioned.
- #1380 read in full (confirmed): https://github.com/anthropics/claude-ai-mcp/issues/1380 . Closed 4 Dec by its author, not by a fix: they routed around the problem through a third-party relay and say the direct connection still fails. No Anthropic reply; the only diagnosis came from another user guessing at a host-level WAF. Two reports of the same symptom in one week (#1380, #1396), both WordPress-hosted servers.
- Older issue #1210 "Add-connector check detects 'No sign-in' for a lazy-auth server" was updated in the window; it shows claude.ai runs a check at add time, but nothing found says the check's result is exposed to operators.

MCPJam (confirmed, page read; bullets paraphrased by the fetcher): https://github.com/MCPJam/inspector/releases
- v3.26.1 (30 Nov): "Fix MCP 2026 discovery for CLI OAuth auto-registration, server probe and server doctor"; mock servers; code evaluators. Signed "local harness packs" for claude-code, opencode, cursor, copilot-cli and codex were released the same day.
- v3.27.0 (2 Dec): trace spans record each MCP call's identity and failure cause; tool results marked as errors count as failed calls in eval traces; eval cases proposed from recorded sessions; "Directory Readiness" submission packs with copyable fix prompts; Python SDK port; "ChatGPT Work" added to the host catalog; many conformance-grading fixes. "Check Inspector health before routing traffic" and "Route production canary failures to infra" concern MCPJam's own deployment, not customers' servers.
- v3.27.1 (2 Dec), v3.27.2 (3 Dec): internal deployment and CI reporting items.
- v3.28.0 (4 Dec): "Web clients open the local sign-in window as a plain browser"; `traceparent` sent on MCP tool calls; cost UI rework; project share links.
- Nothing in these describes diagnosing why a claude.ai or ChatGPT connector failed, a scheduled check against a customer's production server, or a status page. The v3.26.1 and v3.27.0 lists are long and were summarized, so a relevant bullet could have been missed. MCPJam's direction this week is evals, recorded sessions, conformance and directory-submission readiness. "Server doctor" exists as a CLI command; what it checks was not established.

Other third parties: a search for an MCP connector debugger, MCP status page or connector-health product returned only the GitHub issues above. Nothing new found on Elva MCP Monitor, mcptrax, AliveMCP or QAmcp (not re-checked individually).

### (b) Ringcheck: test new coding-agent CLI releases against a team's hooks / managed settings / MCP servers before rollout

**Verdict: FOUND (vendor changes: Anthropic moved hooks into console-pushed settings and added a config pre-check for its gateway; more breakage-class fixes). NOTHING on vendor staged rollout or new org version pinning, and no competing product found.**

Claude Code (confirmed, page read): https://github.com/anthropics/claude-code/releases
- v2.1.336 (3 Dec): "Added hooks and a status line to the settings that Claude Code applies from an organization managed in Anthropic's Enterprise Admin Console, including hooks already saved in the console". Hooks an admin had already saved start applying when a seat upgrades to this version: behavior that depends on client version.
- v2.1.334 (1 Dec): `claude gateway --config <file> --check config` checks a config file without starting, and a start "now reports a bad managed policy before it connects to Postgres". This is a vendor validate command, for the Claude apps gateway only, not for hooks or managed settings on developer machines.
- v2.1.333 (30 Nov): `claude plugin validate` gains a `Runs` list of the commands and servers a plugin's files name; v2.1.336 adds a `bin/` warning and `--strict` failure. Validation for plugins, not for a fleet's settings.
- Managed-settings changes and fixes: v2.1.336 new `allowedAdminConsoleOrgUUIDs`; "Fixed `/status` listing a computer's managed settings as skipped when they partly apply beside an organization's settings from Anthropic's Enterprise Admin Console"; "Fixed managed settings' OpenTelemetry metric temporality being ignored when Anthropic's Enterprise Admin Console sets the telemetry collector". v2.1.335 new `disableWindowsBashCommandSplit` "(v2.1.319 or later)"; "Fixed `forceLoginOrgUUID` in managed settings refusing its own organization when the ID is written in capital letters".
- Hook behavior changes: v2.1.335 new `Interrupt` hook event; "a hook that reaches out of its plugin's folder with `../` fails there [cloud sessions] and can block shell commands". v2.1.334 "Fixed a plugin's SessionStart hook being skipped in terminal and background sessions when the plugin finished loading after the session started; a mod on that event can now hear it twice". v2.1.333 `asyncRewake` hook wakes now stop after 8 in a row; hooks on `*` or `session.*` now also hear the new `session.load` event. v2.1.337 `built_in` added to MCP server details passed to hooks.
- The managed `extraKnownMarketplaces` auto-update default was announced to flip "on or after November 30, 2026" (v2.1.331). I did not find a bullet in 2.1.333 to 2.1.337 saying it has flipped; not established.
- Reported (unconfirmed, search summary): auto-compact at about 400K "rolling out in stages" since 2.1.334, a server-side staged change admins cannot pin.

Codex 0.174.0, 4 Dec (confirmed, page read, paraphrased): managed MCP requirements refresh in place; managed requirements can include gateway enrollment; SessionEnd hooks skipped when child threads shut down; Windows PowerShell hooks keep native exit codes; `update --from-cli` repairs. No version pinning or doctor entries.

Copilot CLI (confirmed, page read): 1.0.122-0 "Copilot CLI keeps policy-restricted actions blocked when a required managed-settings refresh fails"; 1.0.122-1 org policy for allow-all only with sandbox; 1.0.120 "Plugin and MCP commands now identify which repository settings files could not be loaded and explain why"; 1.0.121 "Prevent unchanged marketplace plugins from reinstalling at every startup". No version pinning.

Products: none found. Searches returned the existing vendor controls (`requiredMinimumVersion` / `requiredMaximumVersion`, `minimumVersion`, update channel: https://code.claude.com/docs/en/setup) and how-to posts. One undated third-party post uses a 2.1.296 regression (an approved tool call could run twice, fixed in 2.1.299) to argue for pinning (unconfirmed, search summary): https://dev.to/gabrielanhaia/claude-code-21296-could-run-an-approved-tool-call-twice-pin-your-agents-version-3577

### (c) Headroom: per-seat usage-limit visibility and alerts for teams on Claude Code or Codex

**Verdict: NOTHING new on the admin side (no Anthropic or OpenAI admin-analytics change, no rate-limit OpenTelemetry metric, no published allowance sizes, no new third-party team tool found). FOUND: client-side limit display changes in Codex, Claude Code and Copilot CLI.**

- Codex 0.174.0, 4 Dec (confirmed, page read): "`/status` opens a tabbed report with live usage, rate limits, and the active chat's confirmed permissions"; `/status` shows the quota plan; rate limits scoped to the active thread's provider; model attribution recorded in persisted token usage. Per-user and in the terminal only.
- Claude Code (confirmed, page read): v2.1.336 "Fixed Team and Enterprise members not being warned in the terminal when they get close to their monthly spend limit"; "Fixed the usage limit message repeating each time a background agent or workflow finished while the session was at its limit"; new `CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS` for unattended retries at usage limits. v2.1.337 "Fixed missing spend limit warnings, and the missing limit in `/usage`, for people who sign in to the Claude apps gateway of an Enterprise Admin Console organization". v2.1.333 gateway 429 now carries `error.details.error_code: spend_limit_reached`. These concern spend limits and the member's own terminal; none gives an admin a per-seat view of remaining seat allowance.
- OpenTelemetry: only v2.1.333's `claude_code.plugin_event` for mods and exporter fixes. No rate-limit or headroom metric in the bullets read.
- Copilot CLI (confirmed, page read): `/limits predict` (1.0.120); local-time rate-limit resets (1.0.121). GitHub's usage metrics API added per-user PR activity on 4 Dec, not limits (unconfirmed, search summary).
- OpenAI shared allowance: not established as live; sizes unpublished (section 3). A new unit with no published size, on Business seats, keeps the visibility gap open.
- Anthropic admin: no in-window change found. Docs are summarized as saying per-user usage and spend come from the spend report, not the analytics dashboard, and that seats have a five-hour and a weekly window shared with chat and Cowork (unconfirmed, search summary): https://code.claude.com/docs/en/admin-setup , https://code.claude.com/docs/en/costs . The spend analytics and alerts changelog entry found is undated in the summary: https://claude.com/changelog/enterprise-spend-analytics-and-alerts
- Third-party team tools seen, none dated inside the window (unconfirmed, search summary): TokenNibbler (https://tokennibbler.com/blog/track-claude-code-usage-team/), UseJunction (https://usejunction.dev/blog/check-claude-team-usage), Fastero (https://fastero.com/blog/claude-code-usage). The UseJunction post claims the Team plan has no per-member view of how close each person is to their limit; this conflicts in part with Anthropic's docs and was not verified. These three were not in last week's file and should be added to the market map after a proper look.

---

## 5. Gaps

- Not read directly: any AWS, Anthropic, OpenAI, GitHub blog, Cursor/Grok, Vercel, Cloudflare or Google page. Every re:Invent item, funding item and pricing item is from search summaries.
- OpenAI's help article on shared usage limits was not read; whether the allowance went live between 1 and 6 Dec is unknown, not disproved.
- `gh api` was refused for anthropics/claude-code, openai/codex, github/copilot-cli and MCPJam/inspector.
- The last 26,347 characters of the Claude Code releases page and all truncated release bodies were not read. Codex 0.173.x and 0.175.x, if any exist, were not seen.
- MCPJam v3.26.1 and v3.27.0 have about 80 and 100 entries; they were summarized, not listed.
- Not checked or nothing surfaced: OpenCode, Devin product changes, Browserbase, E2B, Daytona, Mem0, Braintrust, Langfuse, WorkOS/Stytch/Auth0/Arcade, Vercel and Cloudflare changelogs, Elva, Zest, OpenUsage, Nirmata.
