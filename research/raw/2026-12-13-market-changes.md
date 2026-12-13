# Market changes scan: 2026-12-06 to 2026-12-13

Niche: AI agent / developer tooling, B2B. Scan run on 2026-12-13.

## How to read this

- **Confirmed (page read)** = read in this session on github.com through a summarizing fetcher: the releases pages of anthropics/claude-code, openai/codex, github/copilot-cli and MCPJam/inspector, the issue list of anthropics/claude-ai-mcp (first page, sorted by update), and the repository front pages of use-junction/usejunction and newrelic-experimental/preflight. Release pages show day and month only; the year 2026 is inferred. Claude Code bullets are quoted as the fetcher returned them; Copilot CLI and MCPJam bullets are mostly its paraphrases unless in quotation marks.
- **(unconfirmed, search summary)** = known only from a web-search summary; the page was not read. This covers every funding, pricing, OpenAI, Grok Build, Vercel and Anthropic-product item, and everything about TokenNibbler, Fastero, Zest and MCP Canary.
- Blocked in this session (host not allowed): tokennibbler.com, usejunction.dev, fastero.com, meetzest.com, mcpcanary.com. `gh api` was not tried (refused last week for these repositories).
- Tracked-idea labels: (a) Connector Doctor, (b) Ringcheck, (c) Headroom.

---

## 1. Big-player launches inside the window

### OpenAI
- **GPT-6.3 Astra, 2026-12-11** (unconfirmed, search summary; CNBC, Fortune, Quartz headlines). Rolling out in ChatGPT and Codex to Plus, Pro, Business, Edu and Enterprise, and in the API as `gpt-6.3-astra`. Plus, Pro and Business are reported to get three times as much included Astra usage in ChatGPT and Codex as with GPT-6.2 Astra on the same plan. A "Persistent" mode in Codex and the Responses API lets one request run for hours. API price reported unchanged at $8 input / $0.40 cached input / $40 output per million tokens; one blog alone lists a long-context tier ($16 / $60 above 272,000 input tokens). https://www.cnbc.com/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html , https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/ , https://www.testingcatalog.com/openai-launches-gpt-6-3-astra-with-persistent-mode/ , https://explainx.ai/blog/openai-gpt-6-3-astra-launch-pricing-benchmarks-december-2026
- **Codex CLI 0.177.0 (11 Dec), 0.177.1 (11 Dec), 0.177.3 (11 Dec), 0.177.4 (12 Dec, Latest)** (confirmed, page read): https://github.com/openai/codex/releases
  - 0.177.3: "GPT-6.3 Astra is now the default model in the bundled catalog and is available on Amazon Bedrock and Google Vertex AI."
  - 0.177.0: "Export OpenTelemetry signals through your managed gateway using existing credentials."; "Search installed ChatGPT plugins with `/plugins` in Cloud and mention them using autocomplete."; "Prevent hook-controlled shell and patch arguments from leaking into model metadata."; changelog entry "Allow hosts to restrict tools per model step".
  - 0.176.1 (11 Dec) and 0.177.1, 0.177.4 carry only changelog links. 0.175.x and 0.176.0 were not on the page read. Alphas 0.178.0-alpha.1 to .5 (10 to 12 Dec) have no notes.
- **Shared ChatGPT + Codex allowance**: see section 3. Not established as started for everyone; no sizes published.

### Anthropic
- **Claude Code v2.1.339 (7 Dec), v2.1.340 (8 Dec), v2.1.341 (9 Dec), v2.1.345 (10 Dec), v2.1.346 (11 Dec)** (confirmed, page read): https://github.com/anthropics/claude-code/releases . Details under (a), (b), (c). Highlights:
  - v2.1.340: "Added `lockedEffortLevel` to managed settings, so admins can lock the effort level for their organization".
  - v2.1.341: "Changed claude.ai connectors that your organization limits: tools without a setting of their own now ask before every use".
  - v2.1.345: "Changed (breaking, since 2.1.283) managed `sandbox` settings that hold an invalid value: they're no longer ignored, and can restrict commands or stop startup. `claude doctor` lists most such values"; "Added to OpenTelemetry: `canonical_model` ..., each request's cost and context window size, and an event for plugins that don't load"; "Added a notice for subscribers that fast mode draws from usage credits".
  - v2.1.346: "Changed `claude mcp get` to hide secret header and environment values ...; scripts that read them now get `[REDACTED]`"; "Added `error.type`, request settings and tool names to OpenTelemetry spans. Failed turns now have the status error, so check dashboards and alerts that count it".
- **Claude Tag in Slack generally available, 2026-12-08**, Team and Enterprise only; Team plans must buy usage credits first. Same release: per-agent short-lived credentials ("Workload Authorization Grant") in beta; delegated administration and a Claude Tag API (beta) on Enterprise (unconfirmed, search summary): https://claude.com/changelog/claude-tag-in-slack-is-generally-available , https://opentools.ai/news/claude-tag-slack-generally-available-setup-spend-limits-guide
- **Claude Duet out of research preview, 2026-12-10**: Pro, Max, Ultra and Team, more than 150 countries, not EEA/UK/Switzerland; turns on for Team plans on 2026-12-17 unless owners change it; Enterprise is a private beta on request; uses the same usage limits as the rest of Claude (unconfirmed, search summary): https://claude.com/changelog/claude-duet-out-of-research-preview , https://www.androidauthority.com/claude-duet-waitlist-3745442/
- Reported (unconfirmed, search summary, secondary sources only): a unified changelog at claude.com/changelog launched 10 Dec; Security Center GA and customer-managed encryption keys in a 9 Dec batch; async tools in the Messages API. https://www.claudaily.com/news/claude-ai-updates-december-2026 , https://releasebot.io/updates/anthropic/claude

### GitHub / Microsoft
- **Copilot CLI 1.0.125 (11 Dec, Latest), prereleases 1.0.125-0 (9 Dec) to 1.0.126-2 (12 Dec)** (confirmed, page read): https://github.com/github/copilot-cli/releases
  - 1.0.126-1 (prerelease, 11 Dec): "Show server-provided explanations for connection failures when adding a remote MCP server with /mcp add." Relevant to (a).
  - 1.0.125: `copilot sessions list`; "Prevent MCP servers from repository plugins and project agents from accessing your stored MCP secrets."; MCP sign-in URL shown when no browser can open; warning when a plugin's MCP config is skipped as invalid; MCP registry search for repositories outside GitHub; organization registry servers in `/mcp search`; "Enable authorized telemetry by default for GitHub App installation tokens."; `/sandbox policy` shows locked managed rules; prompt mode keeps enforcing organization policy when a refresh fails.
  - 1.0.122 (7 Dec) and 1.0.123 (8 Dec) are reported from the changelog file, not seen on the page read (unconfirmed, search summary): https://github.com/github/copilot-cli/blob/main/changelog.md
- Copilot code review activity no longer counted as cloud agent usage, corrected counts from 2026-12-10 (unconfirmed, search summary; announcement date not established): https://releases.sh/github
- A GitHub weekly changelog for 29 Nov to 6 Dec is summarized as "17 more services" as GitHub-verified MCP connectors (public preview); last week's file had eight. Count conflict not resolved, and this is last week's window (unconfirmed): https://github.com/joshjohanning/github-changelog-weekly/issues/102

### Grok Build (formerly Cursor)
- No new feature or price change dated 9 to 12 Dec was found. Trackers list Grok Build 2.0.5 / 2.0.6 around 1 to 5 Dec, dates unclear (unconfirmed, search summary): https://releasebot.io/updates/xai/grok-build . Price lists unchanged from last week (Free, Plus $8, Premium $30, Super $100, Ultra $200; Teams from $30 a seat) (unconfirmed): https://spiritt.ai/resources/guides/grok-build-pricing
- `@Build` switch on 7 Dec: see section 4.

### Vercel
- **Vercel Board MCP Events, 2026-12-09**: agents subscribe to new Board posts through Vercel Connect instead of polling (unconfirmed, search summary, one secondary write-up): https://www.remio.ai/post/vercel-board-mcp-events-replace-agent-polling

### Google, Cloudflare, AWS
- Nothing dated inside the window was found for any of the three. Searches returned older material (Antigravity CLI replacing Gemini CLI, Cloudflare Agents Week, re:Invent from last week). Their own changelogs were not read.

### MCP ecosystem
- No MCP gateway or registry launch, acquisition or shutdown dated inside the window was found. Routine registry additions on 11 Dec only (unconfirmed, search summary).

---

## 2. Funding, acquisitions, shutdowns (all unconfirmed, search summary)

Inside the window:
- **Encore: EUR 6M (about $7M) Seed+ led by DIG Ventures, 2026-12-09**, with an open-source Cloud SDK for coding agents deploying into a company's own AWS or Google Cloud account. https://www.globenewswire.com/news-release/2026/12/09/3418156/0/en/encore-raises-7m-to-help-ai-coding-agents-safely-ship-to-production-in-your-own-cloud.html
- **Viktor (Warsaw, "AI employee" agents): $100M Series B at a reported $2B valuation, announced 2026-12-08.** Adjacent, not developer tooling. Single aggregator. https://www.thecodew.com/2026/12/startup-funding-watch-december-9.html
- **Concept: $18M seed led by Andreessen Horowitz, 2026-12-11.** Company-goal agents; adjacent. https://theaiinsider.tech/2026/12/11/concept-raises-18m-led-by-andreessen-horowitz-to-build-company-aligned-ai-agents

Not in the window (already in last week's file): Cognition $3B (3 Dec), Ora $75M (2 Dec), Kernel, F5/Zenity.

No in-window acquisition or shutdown was found in the niche. No in-window deal found for OpenCode, Browserbase, E2B, Daytona, Langfuse, Braintrust or Mem0 (one combined search; not checked individually).

---

## 3. Pricing and plan changes

- **OpenAI shared ChatGPT + Codex allowance: NOT established as started for everyone; sizes still unpublished.** Sources still say only "December 2026" with no date. One summary says OpenAI's Thibault Sottiaux announced on X that the combined experience has begun rolling out to a small group of Pro users ahead of a wider release; the date of that post was not established. No source gives an allowance size for any plan. One less reliable page says the help article "Understanding ChatGPT and Codex usage limits" was updated 3 Dec; others say 31 Oct. (unconfirmed, search summary): https://www.androidauthority.com/chatgpt-codex-shared-usage-limits-3739254/ , https://powerdrill.ai/blog/chatgpt-codex-shared-usage-limits , https://max.nardit.com/articles/chatgpt-codex-shared-usage-limits-tokens , https://www.betterclaw.io/blog/chatgpt-codex-shared-usage-limit
- **Included usage for the new default model tripled on 11 Dec** (GPT-6.3 Astra, Plus/Pro/Business, relative to GPT-6.2 Astra), stated as a multiple and not as a size (unconfirmed, search summary; section 1). Background: on 26 Nov Sottiaux is reported to have said a billing fix would make users reach GPT-6.2 Astra limits 40% faster (unconfirmed, outside the window): https://www.notebookcheck.net/GPT-6-Astra-is-on-ChatGPT-Plus-but-only-in-Work-and-Codex.1391574.0.html
- Claude Code v2.1.345 (confirmed): fast mode draws from usage credits for subscribers, now with a notice. Not a price change.
- Copilot Fusion 30% model-cost discount is still summarized as running through 2026-12-31 (unconfirmed): https://costgoat.com/pricing/github-copilot
- Grok Build: no change found.

---

## 4. Did the Cursor to Grok Build `@Build` switch on 7 Dec cause reported breakage?

**Not established. No report was found that ties breakage to the `@Cursor` to `@Build` mention change.** Pre-switch coverage says no reinstall or reauthorization was needed and does not say whether `@Cursor` stops working; Linear and Jira assignee fields were still documented as "Cursor" (unconfirmed, search summary): https://www.digitalapplied.com/blog/cursor-grok-build-december-7-team-migration , https://getunblocked.com/blog/cursor-is-now-grok-build-rules-and-context/

What was found is breakage from the rename itself, in user reports whose dates were not established as inside the window (all unconfirmed, search summary):
- Third-party tools that wrap the Cursor CLI: firstmate "harness=cursor refuses to launch" https://github.com/kunchenguid/firstmate/issues/8975 ; herdr detects Grok Build 2.0 as Cursor and reports idle mid-task https://github.com/herdrdev/herdr/issues/6411 ; cursor-cost-tracker CLI install fails https://github.com/Lukasz0303/cursor-cost-tracker/issues/21 ; t3code "Version unknown" https://github.com/pingdotgg/t3code/issues/53664 ; dockyard-dsh stale client version header https://github.com/AITabby/dockyard-dsh/issues/11
- Desktop app: fails to launch on Windows 11 after automatic update to Grok Build 3.33.38 https://forum.cursor.com/t/grok-build-3-33-38-fails-to-launch-on-windows-11-after-automatic-cursor-update/180381 ; "Cursor unusable after grok build Update" https://forum.cursor.com/t/cursor-unusable-after-grok-build-update/179796 ; connectivity issue https://forum.cursor.com/t/connectivity-issue-after-upgrading-to-grok-build/179679 ; missing chats ("No agents yet") https://www.datastudios.org/post/cursor-grok-build-no-agents-yet-missing-chats-after-update-causes-fixes
- This is a live example for (b): a vendor rename broke tools that detect or launch the CLI by name.

---

## 5. Tracked ideas

### (a) Connector Doctor: why does Claude's custom connector fail for my remote MCP server

**Verdict: NOTHING from Anthropic (no connector debug log, test-connection or connector-health feature found). NOTHING in MCPJam on diagnosing a claude.ai or ChatGPT connector failure or on scheduled checks of a customer's production server. FOUND: (1) a public status page tracking sign-in for popular remote MCP servers, MCP Canary, new to this file though not dated inside the window; (2) GitHub Copilot CLI now shows server-provided failure explanations on `/mcp add`; (3) demand continued, with at least six new claude.ai connect-failure issues in the window.**

Anthropic:
- No debug log, "test connection" or connector health feature appears in Claude Code v2.1.339 to v2.1.346 or in search results.
- **What `claude mcp add --web` reports on failure**: the Claude Code MCP docs are summarized as listing only usage errors and fallbacks: name first then the full https address; if claude.ai says the address is already added, connect the existing connector; if that fails, run `claude auth login` and retry; where `--web` is unavailable (third-party provider, Claude apps gateway) use `--transport http`. Nothing found says it returns the reason claude.ai could not reach or authorize the server. No issue about `--web` failure output was found (unconfirmed, search summary): https://code.claude.com/docs/en/mcp
- Client-side connector changes (confirmed, page read): v2.1.341 "Changed how MCP sign-in picks its local port: if your provider accepts only one port, set it with `--callback-port`"; "Fixed remote MCP servers asking you to sign in again after several sessions used them at once"; v2.1.345 "Fixed MCP servers being skipped for up to 15 minutes after you correct their settings"; v2.1.346 "Fixed Claude not seeing changes to an MCP server's tools until it reconnects, when the server doesn't declare `tools.listChanged`".
- anthropics/claude-ai-mcp issue list (confirmed, page read; 24 of 25 shown open; 598 open in total): https://github.com/anthropics/claude-ai-mcp/issues?q=sort%3Aupdated-desc . Opened in the window:
  - #1401 (7 Dec) "Custom connector 'Couldn't reach': initialize returns 200 but Claude never sends a follow-up request (ofid_05a6f015bb6edebc)"
  - #1413 (11 Dec) "Connect never reaches server: 'Couldn't reach the server' and 'Couldn't find sign-in configuration'"
  - #1416 (11 Dec) "'You already have a connector with this URL' but the connector is not visible in my Connectors list (orphaned entry)"
  - #1417 (12 Dec) "Claude Free custom MCP Connect fails before observed discovery (ofid_7015cd912c84eb47)"
  - #1412 (10 Dec) "Auto-connect (ID-JAG) connectors to AWS MCP Server die after each token re-mint: client keeps the orphaned Mcp-Session-Id"
  - #1398 (7 Dec) "Unable to add the api key and header to connect a plugin"; #1414, #1415, #1410 (10 to 11 Dec) generic cannot-connect reports
  - #1411 (10 Dec) tasks extension not sent on Pro mobile; #1405 (8 Dec) MCP Apps not rendering in scheduled tasks
  - #957 (Snowflake OAuth) closed 11 Dec. None of these was opened individually, so whether Anthropic replied is not known.
- The "initialize 200, then nothing" symptom now spans #1214 (3 Nov), #1241, #1385 and #1401 (7 Dec).

MCPJam (confirmed, page read; paraphrased): https://github.com/MCPJam/inspector/releases
- v3.29.0 (8 Dec): Python SDK 1.0.0; Swarm and Evaluate fixes; hosted Codex and OpenCode form handling; conformance checks; `traceparent` and span work. "Verify published Inspector npm and Docker artifacts" and deploy hardening concern MCPJam's own releases.
- v3.30.0 (9 Dec, Latest): about 50 items; new OAuth conformance checks ("audit-106: OAuth check — validate access tokens before processing", "Add S573 OAuth check: authorization server endpoints use HTTPS"); "Fix local Connect for project OAuth servers with saved secrets"; "Show MCP extension probe results on caniuse.dev (KES-1318)"; WorkOS key relay; mock sign-in work.
- Signed local harness packs: claude-code 1.0.11 (6 Dec); codex 1.0.6/1.0.7, copilot-cli 1.0.2/1.0.3, opencode 1.0.2/1.0.3 (8 Dec).
- Nothing mentions diagnosing a claude.ai or ChatGPT connector failure, a "doctor" change, or scheduled checks of a customer's server. Both release lists were summarized, so a relevant bullet could have been missed. The direction remains conformance, evals and running real agent harnesses locally.

Third parties:
- **MCP Canary (mcpcanary.com)** (unconfirmed, search summary; site blocked here): synthetic monitoring that calls a real tool on a schedule and emails on failure; Solo tier with 10 monitors, Pro $49 a month with 50 monitors; 7-day trial; MIT CLI. Its public page https://mcpcanary.com/servers/ lists 289 popular remote MCP servers with status, 30-day uptime, answer time and "sign-in health", the best-known checked every 15 minutes without credentials, so a server that only asks for sign-in counts as up. The only dated source is an October 2026 pull request adding it to a list, so it predates the window: https://github.com/Enapiuz/awesome-monitoring/pull/128 . It checks from outside as a generic client, not as claude.ai, so it does not say why Claude's connector fails. Solo price not established.
- Also surfaced, not dated in the window (unconfirmed): Elva one-off check without sign-in (handshake, transport, tools, OAuth discovery), Nexio Watch https://nexiowatch.com/mcp-server-monitoring , AliveMCP https://alivemcp.com/seo/mcp-server-synthetic-monitoring .
- **Copilot CLI 1.0.126-1 (prerelease, 11 Dec)** (confirmed, page read): "Show server-provided explanations for connection failures when adding a remote MCP server with /mcp add." A competing client moving toward explaining add failures; Anthropic has no equivalent found.

### (b) Ringcheck: test new coding-agent CLI releases against a team's hooks / managed settings / MCP servers before rollout

**Verdict: FOUND (a week of vendor changes that break or tighten managed settings and hooks, and `claude doctor` now lists invalid managed sandbox values). NOTHING on vendor staged rollout or new org version pinning, and no competing product found.**

Claude Code (confirmed, page read): https://github.com/anthropics/claude-code/releases
- v2.1.345 (10 Dec): "Changed (breaking, since 2.1.283) managed `sandbox` settings that hold an invalid value: they're no longer ignored, and can restrict commands or stop startup. `claude doctor` lists most such values". A vendor config check, for sandbox values only.
- v2.1.341 (9 Dec): "Fixed MDM and `managed-settings.json` rules, except `cleanupPeriodDays`, being ignored when server settings hold nothing valid; they can now stop startup (`sandbox.failIfUnavailable`)". Then v2.1.345: macOS managed profiles' `cleanupPeriodDays` under `Settings` "are ignored again, as before 2.1.341". A behavior flip and partial reversal inside two days.
- v2.1.340 (8 Dec): new `lockedEffortLevel`; "Fixed a mistyped `maxEffortLevel` or `forceLoginMethod` in managed settings being ignored without a warning"; "Changed auto mode to block browser and simulator actions from MCP servers, such as Playwright clicks, when its safety check flags them, even if a rule allows them"; third-party marketplace listing edits now reach users only with a new version or reinstall.
- v2.1.339 (7 Dec): "Changed how `disableRemoteControl` is read ..."; "Changed how HTTP hooks are sent behind a company proxy with the Bash sandbox on; list each hook's host in `sandbox.network.allowedDomains`"; a warning about upcoming change for hooks that edit tool input; "Reverted the 2.1.337 fix for repeated refused requests in cloud sessions at a usage limit".
- v2.1.345: new managed settings `sandbox.allowManagedExcludedCommandsOnly` and `permissions.webFetchAllowRulesSkipAsk`; hooks receive `model` and `context_window.context_window_size`; "Fixed background hooks failing silently"; "Fixed `npm install` on Node.js 18 and 20 installing 2.1.197, a version from June: unless you pin a version, you now get the current one".
- v2.1.346 (11 Dec): `claude mcp get` returns `[REDACTED]` for secrets, breaking scripts that read them; failed turns now have span status error, "so check dashboards and alerts that count it".
- v2.1.341: "Fixed `claude doctor`, `claude update`, `/status` and plugin installs hanging for up to 10 minutes when npm or git doesn't respond".
- No staged-rollout or version-pinning change in these releases. Existing controls remain `requiredMinimumVersion` / `requiredMaximumVersion` and release channel (unconfirmed, search summary): https://code.claude.com/docs/en/setup

Codex (confirmed, page read): 0.177.0 hook arguments kept out of model metadata; hosts can restrict tools per model step; OpenTelemetry through the managed gateway. No pinning, doctor or validate entries. The default model changed to GPT-6.3 Astra in 0.177.3, which changes behavior and cost on upgrade.

Copilot CLI (confirmed, page read): 1.0.125 warns when a plugin's MCP config is skipped as invalid; keeps organization policy in prompt mode when refresh fails; 1.0.126-2 keeps `--yolo` auto-approval off when a managed settings refresh fails before any policy loads; 1.0.126-0 sandbox change that fails closed on Windows in one case. No version pinning.

Products: none found. newrelic-experimental/preflight (70 stars) turned up in search but is observability for coding assistants with a fleet-deployment guide, not pre-release testing (confirmed, page read): https://github.com/newrelic-experimental/preflight . The Grok Build rename breakage (section 4) is fresh evidence of the problem.

### (c) Headroom: per-seat usage-limit visibility and alerts for teams on Claude Code or Codex

**Verdict: NOTHING new on the admin side (no Anthropic or OpenAI admin-analytics change, no rate-limit or headroom OpenTelemetry metric, no published allowance sizes). FOUND: OpenTelemetry additions adjacent to it (per-request cost in Claude Code; Codex export through the managed gateway), a usage change (3x included Astra usage), and the four third-party tools characterized below; at least two (TokenNibbler, UseJunction) claim a team view of per-person limit use. No alerting on approaching limits was established for any of the four.**

Vendor side:
- Claude Code v2.1.345 (confirmed): "Added to OpenTelemetry: `canonical_model` ..., each request's cost and context window size, and an event for plugins that don't load". v2.1.346: `error.type`, request settings and tool names on spans; `OTEL_LOG_SYSTEM_PROMPTS`; `cc_entrypoint` in `metadata.user_id` through an LLM gateway. No rate-limit, remaining-allowance or reset-time metric in the bullets read.
- Codex 0.177.0 (confirmed): "Export OpenTelemetry signals through your managed gateway using existing credentials." No usage-limit entries in 0.177.x.
- Usage limits: 3x included GPT-6.3 Astra usage for Plus, Pro, Business from 11 Dec; shared allowance not established as live and unsized (section 3). Claude Duet uses the same limits as the rest of Claude and turns on for Team plans on 17 Dec, one more thing drawing on each seat (unconfirmed, search summary).
- Anthropic admin: no in-window change found. Summaries of help pages say Enterprise's Usage page shows how often members reach spend limits and the Admin API has a per-member report of effective spend limit and period-to-date spend; sources conflict on what Team owners get. These concern spend limits, not seat allowance (unconfirmed, search summary): https://support.claude.com/en/articles/14782391-claude-enterprise-consumption-guide , https://support.claude.com/en/articles/15330651-claude-enterprise-admin-api-reference-guide

Third-party tools (sites blocked here; all unconfirmed, search summary, vendor claims, unless marked):
- **TokenNibbler** (https://tokennibbler.com/): desktop app for Windows and Mac that shows Claude and ChatGPT 5-hour and weekly limits live and trims tool output before the model reads it. Team tier for three or more people, working with each developer's own plan; a manager sees tokens by day and model, plan use and limit hits, plan fit and savings, not prompts. Price from a structured-data block on its homepage: Team $10 per user per month or $96 per user per year. Alerts to a manager: not established. https://tokennibbler.com/blog/track-claude-code-usage-team/
- **UseJunction** (https://usejunction.dev/): "AI coding spend management for engineering teams"; its site says it reads each person's seat type and 5-hour and weekly limit use from their machine and shows the whole team in one table. The repository front page (confirmed, page read; 11 stars, 237 commits, "Community" license badge, self-hostable on Vercel with Postgres) lists idle seats, unused plans, devices missing coverage and estimated cost by person, team, tool and model, and does not mention limits, alerts or pricing: https://github.com/use-junction/usejunction . Price: not established. Alerts: not established. https://usejunction.dev/blog/check-claude-team-usage
- **Fastero** (https://fastero.com/): a data and AI platform (notebooks, schedules; Free plan, Pro $20 per editor a month, viewers free). Its Claude material is blog content about plans and limits. No Claude Code usage tracker, per-seat limit view or alert product was found. Not a competitor on current evidence. https://fastero.com/blog/claude-code-usage
- **Zest** (https://meetzest.com/): AI coding analytics; prices each captured Claude Code session at list API rates per engineer and links sessions to pull requests; says it keeps the limit meters with each session "where Claude Code sends the limit meters, on Pro and Max", so a lead can see who keeps hitting the 5-hour window. Whether that covers Team or Enterprise seats: not established. Pricing per workspace: Starter $0 with 3 seats (30 days of history), Pro $49 a month with 5 seats, Max $149 a month with 10 seats, extra seats $19 a month, Enterprise custom. Alerts: not established. https://meetzest.com/pricing/ , https://meetzest.com/for/claude-usage-tracker/
- Zest's page "Claude usage tracker: 11 tools compared (2026)" implies a crowded field of trackers; the list was not read.

---

## 6. Gaps

- Not read directly: any OpenAI, Anthropic, GitHub blog, Grok Build, Vercel, Cloudflare, Google or AWS page; the four tracker sites and MCP Canary (hosts must be allowed in the session's network settings to read them).
- Whether the OpenAI shared allowance went live for all plans between 6 and 13 Dec is unknown, not disproved.
- Codex 0.175.x and 0.176.0 were not seen; four 0.176/0.177 releases have no notes on the list page.
- Claude Code release bodies are truncated on the list page; v2.1.338 and v2.1.342 to v2.1.344 were not listed and may not exist as releases.
- MCPJam v3.29.0 and v3.30.0 were summarized, not listed in full.
- No claude-ai-mcp issue was opened individually this week.
- Dates of the Grok Build breakage reports were not established.
- Not checked individually: OpenCode, Devin product changes, Browserbase, E2B, Daytona, Mem0, Braintrust, Langfuse, WorkOS/Stytch/Auth0/Arcade, Cloudflare and Google changelogs.
