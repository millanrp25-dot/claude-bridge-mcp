# Market changes scan: 2026-11-22 to 2026-11-29

Niche: AI agent / developer tooling, B2B. Scan run on 2026-11-29.

## How to read this

- **Confirmed (page read)** = read in this session on github.com: the releases pages of anthropics/claude-code, openai/codex, github/copilot-cli and MCPJam/inspector, plus the issue list and issues #1324 and #1371 of anthropics/claude-ai-mcp. Release pages show day and month only; the year 2026 is inferred. The Claude Code page was read for its first 100,000 of 116,551 characters and release bodies are truncated on the page, so the bullets are a subset.
- **(unconfirmed, search summary)** = known only from a web-search summary; the page itself was not read.
- Not reachable from this environment (DNS blocked): `nirmata.com`, `getelva.ai`. `meetzest.com` and `github.blog` were not retried (blocked last week).
- Tracked-idea labels this week are (a) Connector Doctor, (b) Ringcheck, (c) Headroom. Last week's file used different letters.

---

## 1. Big-player launches inside the window

### Anthropic
- **Claude Ship, 2026-11-23** (unconfirmed, search summary). GitHub agents that review, fix and approve pull requests: Code Review generally available; PR Steward and Claude Approvals in beta; Team and Enterprise plans; a `/ship` command in Claude Code. Reported default policy: two human approvals for paths under `.claude/`, which Claude may not approve. Sources: https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/ , https://www.techrepublic.com/article/news-anthropic-claude-ship-github-pull-requests/
- **Connectors and skills merged into "plugins", 2026-11-23** (unconfirmed, search summary). More than 10,000 plugins; live on Free, Pro, Max and Ultra; Team rollout reported to start 2026-11-30, Enterprise in the following weeks. Reported admin impact: organizations with Skills turned off lose plugins in Claude Desktop unless Skills is turned on before 30 Nov. Sources: https://support.claude.com/en/articles/17740565-manage-plugins-skills-and-connectors-from-one-plugins-page , https://alphasignal.ai/news/anthropic-merges-claude-s-skills-and-connectors-into-10-000-plugin-store
- **Skills over MCP (public beta), with Tasks and Elicitation generally available for connectors, announced 2026-11-24** (unconfirmed, search summary). Shopify, HubSpot and Atlassian named as live. Sources: https://dataconomy.com/2026/11/26/anthropic-adds-skills-over-mcp-to-claude-and-claude-code/ , https://www.thedevdrift.com/blog/claude-mcp-skills-tasks-elicitation-connectors . The client side is confirmed below (Claude Code v2.1.332).
- **File transfers with connectors (beta), 2026-11-24** (unconfirmed, search summary): https://releasebot.io/updates/anthropic/claude
- **Claude Code v2.1.331 (23 Nov) and v2.1.332 (25 Nov)** (confirmed, page read): https://github.com/anthropics/claude-code/releases
  - v2.1.332: "Added skills from MCP servers (beta). They show as `server:skill` in the `/` menu; other skills keep their names"; "Added a `PreSkillShellCommand` hook event that can refuse a skill or command's inline shell commands as it loads; on 2.1.331 and older, a settings file naming it opens a dialog at start".
  - v2.1.331: "Added an API connectivity section to `claude doctor` ..."; "Added `optionalDependencies` to plugin manifests"; Code Mode in terminal sessions on Bedrock, Google Cloud's Agent Platform, Microsoft Foundry and Claude Platform on AWS. More bullets in section 4.
- Not in the window: coverage dated 26 Nov of "Anthropic acquires Stainless" refers to a deal Anthropic announced on 2026-05-18 (unconfirmed, search summary): https://www.anthropic.com/news/anthropic-acquires-stainless

### OpenAI
- **Codex CLI 0.172.0, 24 Nov** (confirmed, page read; marked Latest): "Enable lazy startup for stdio MCP servers by default"; "Add opt-in OAuth discovery to config server loaders"; "Report API spend limit errors by scope"; "Refresh managed Guardian policy across Codex threads"; "Set an approval reviewer for individual connected app tools in `config.toml`." Alphas 0.174.0-alpha.1 to .9 (24 to 27 Nov) have no notes. Source: https://github.com/openai/codex/releases
- The shared ChatGPT + Codex token allowance for Plus, Pro and Business is due in December; see section 3. No other OpenAI launch was dated inside the window in what I found. "Athena", a data platform for business agents, was mentioned in a 27 Nov brief as being built, not launched (unconfirmed, search summary): https://riorundown.substack.com/p/ai-news-nov-27-2026-ai-infrastructure

### Google
- **Workspace MCP servers, Workspace CLI and Google Cloud Agent Gateway generally available, post dated 2026-11-25** (unconfirmed, search summary). Google will require AI agents that reach Workspace to go through its MCP servers or CLI, with enforcement from 2027-02-01; agents get individual identities through Agent Registry; Gmail send/reply/forward reported as limited to "partner access". Sources: https://dailyaibrief.com/news/google-mandates-mcp-cli-access-workspace-ai-agents-wl1snn9s , https://wpnews.pro/news/ai-news-november-27-2026-google-s-mcp-rails-lock-out-gmail-send-deepmind-agents
- **Antigravity, 2026-11-23** (unconfirmed, search summary): Gemini 4 Carbon opened to AI Pro ($19.99/month) from AI Ultra only; quotas reset for all users; Gemini 4 Argon and 3.8 Flash leave Antigravity on 30 Nov. Source: https://9to5google.com/2026/11/23/antigravity-gemini-4-carbon/ . Model names differ between sources.

### GitHub / Microsoft
- **Copilot CLI 1.0.117, 27 Nov** (confirmed, page read; marked Latest): "Add sandbox.userPolicy.network.extraCaCertificates, in user or managed settings"; "Add explicit tool exposure so custom agents can opt in to tools"; "--trust-folder from a subdirectory no longer runs the repository root's hooks"; "Approving an MCP server's tools for the session or for a location no longer also approves Copilot's built-in requests". Prereleases 1.0.118-0 to -2 on 27 to 28 Nov. Source: https://github.com/github/copilot-cli/releases
- GitHub Changelog, 2026-11-23 (unconfirmed, search summary): Copilot assisted commits can split changes into commits; more Copilot connectors (Box, Buildkite, Calendly, ClickUp, Mixpanel, Supabase, Webflow, Wix). No changelog posts found for 24 to 26 Nov. Index: https://github.blog/changelog/label/copilot/

### Vercel
- **Agents can manage AI Gateway through Vercel MCP, 2026-11-24** (unconfirmed, search summary): virtual model IDs, routing rules, spending budgets. https://vercel.com/changelog/agents-can-now-manage-ai-gateway-through-vercel-mcp
- **Vercel Sandbox v5.0.0, 2026-11-25** (unconfirmed, search summary): image-based environments; tighter proxy access. https://releasebot.io/updates/vercel
- agent-browser: one MCP server per Vercel Sandbox, 2026-11-23 (unconfirmed, search summary): https://releasebot.io/updates/vercel-labs/agent-browser

### AWS
- **re:Invent 2026 runs 30 Nov to 4 Dec; keynote 1 Dec.** It starts the day after this scan, so there are no announcements yet. Pre-show: a Bedrock AgentCore runtime upgrade dated 2026-11-24 raising sessions to up to 8 vCPU and 32 GB (unconfirmed, search summary). Sources: https://techstrong.ai/features/reinvent-2026-welcome-to-the-agent-trust-show/ , https://fireup.pro/news/aws-reinvent-2026-preview-agents-trainium-kiro-and-nova-predictions . Next week's scan should cover it.

### Cursor, Cloudflare
- Nothing dated inside the window was found for either. Cursor's own changelog was not reached; third-party pricing pages (Plus $8, Premium $30, Super $100, Ultra $200; Teams seats $30/$100/$200) carry no in-window change date (unconfirmed, search summary): https://licenseware.io/cursor-pricing/ . Cloudflare's newest Agents changelog entry found was 2026-11-03.

---

## 2. Funding, acquisitions, shutdowns

Inside the window:
- **Workday completed its acquisition of C1.ai** (identity governance for employees and AI agents), reported in the 2026-11-23 brief; exact closing date not established (unconfirmed, search summary): https://aiagentsdirectory.com/news/ai-agents-news-brief-november-23-2026
- **Zipher, about $53M across seed and Series A, announced 2026-11-24** (agents that run data workloads; adjacent to the niche, not core) (unconfirmed, search summary): https://www.finsmes.com/2026/11/zipher-raises-53m-across-seed-and-series-a-funding.html

Just outside or not placeable:
- Elastic agreement to acquire HoneyHive (agent tracing and evals): announced 2026-11-19, three days before the window; one aggregator dated it 23 Nov. Pending, not closed (unconfirmed, search summary): https://www.elastic.co/blog/elastic-and-honeyhive
- Sierra $1.75B at $30B valuation appeared in the same brief; customer-service agents, not developer tooling; date not established (unconfirmed, search summary).

No funding round, acquisition or shutdown of an MCP gateway, registry, agent-auth, memory, browser, sandbox or coding-agent vendor was found with a date inside the window.

---

## 3. Pricing and plan changes

- **OpenAI shared ChatGPT + Codex allowance (December)**: Plus, Pro and Business draw from one allowance measured in tokens; chat with Instant models stays outside it; Enterprise not affected. OpenAI has still not published allowance sizes, reset periods or a conversion. Fresh coverage on 27 to 28 Nov, but no new facts and no exact start date found (unconfirmed, search summary): https://www.techrepublic.com/article/chatgpt-codex-shared-usage-limits/ , https://datanorth.ai/news/chatgpt-and-codex-will-share-one-usage-limit-in-december
- Google Antigravity plan change, 2026-11-23 (section 1).
- Claude plugins on the Free plan, 2026-11-23 (section 1).
- A Cursor "GPT-5.6 Sol" promotional price labeled as ending 21 Nov was reportedly still shown on 23 Nov (unconfirmed, search summary, single third-party source): https://vdf.ai/blog/cursor-pricing/

---

## 4. Tracked ideas

### (a) Connector Doctor: why does Claude's custom connector fail for my remote MCP server

**Verdict: NOTHING from Anthropic (no connector debug log, no "test connection" feature found). FOUND: continued demand, and MCPJam moving closer to the space.**

Anthropic side:
- No in-product connector debug log or test-connection feature found. Anthropic's testing doc still points operators to their own server logs and MCP Inspector (unconfirmed, search summary): https://claude.com/docs/connectors/building/testing
- anthropics/claude-ai-mcp issue list, sorted by update (confirmed, page read): https://github.com/anthropics/claude-ai-mcp/issues?q=sort%3Aupdated-desc . Ten issues opened 22 to 28 Nov. Custom-connector failures among them:
  - #1361 (25 Nov) "Claude custom connector fails after successful OAuth token exchange"
  - #1367 (26 Nov) "Custom OAuth connector: flow ends step=success, then stays connect_incomplete"
  - #1371 (27 Nov) "Custom connector: token exchange succeeds (200), then 'request was refused right after'"
  - #1372 (28 Nov) "Claude falls back to DCR despite 'Use Claude's published identity' (Amazon Cognito)"
  - #1369 (27 Nov) "Artifact mcp capability: ~40% of connector calls fail with server_not_found / server_unavailable"
  - Several carry the labels `auth`, `bug`, `server-developer-report`. The page did not show open/closed state, so I could not establish any fix closed in the window.
- #1371 read in full (confirmed): https://github.com/anthropics/claude-ai-mcp/issues/1371 . Open, in "Backlog", no Anthropic reply. The operator had only two `ofid_` reference IDs and their own `cloudflared` debug log; no request reached the server after the 200 token response; they list four guesses and ask Anthropic which check failed. This is the exact gap the idea targets.
- #1324 read in full (confirmed): https://github.com/anthropics/claude-ai-mcp/issues/1324 . The "connector's debug log" in it is the reporter's Cloudflare tunnel log, not an Anthropic feature. Opened 17 Nov, open, no staff reply; the reporter asks "Could someone from Anthropic check the proxy logs for this window?"
- Claude Code client fixes touching claude.ai connectors (confirmed, page read; v2.1.330 is 20 Nov, two days before the window): "Fixed claude.ai connectors with different names being dropped when they share a server URL"; "Fixed the /mcp 'Connect on claude.ai' check saying 'not connected' when claude.ai has a connector at the server's URL without its query". In window, v2.1.332: "Fixed SSE MCP servers hanging or refusing every tool call after their event stream was cut and came back on a new endpoint or not at all".

Third-party tools:
- **MCPJam** (confirmed, page read): https://github.com/MCPJam/inspector/releases . v3.25.0 (24 Nov): "Web clients: register Claude web and ChatGPT web as harness runtimes", "Web clients: drive claude.ai and chatgpt.com through their page modules". v3.26.0 (28 Nov): "Recover and verify reviewer sign-in for Claude and ChatGPT"; "fix(oauth): summarize an HTML page answering the debug proxy". v3.25.2 (25 Nov): "fix(oauth): finish popup sign-in when the authorization server sets COOP"; "feat(conformance): check RFC 9207 iss on 2026-07-28 and later and reject a missing state". v3.24.1 (23 Nov): "Receive production MCP traffic over OTLP/HTTP with a project's producer credential", "Add a ClickHouse store for production traffic". So MCPJam now drives the real claude.ai web client against a server and ingests production traffic. It is the closest competitor; none of these bullets describes a diagnosis of why claude.ai's connector failed.
- **Elva MCP Monitor** (unconfirmed, search summary; getelva.ai not reachable). Elva is an API platform (discovers APIs in code, hosts MCP servers; described as from the team behind Theneo). MCP Monitor is described as scheduled synthetic checks against any remote MCP server, including ones not hosted on Elva: the `initialize` handshake with latency, transport and protocol version, plus one optional read-only tool call. That is uptime monitoring, not claude.ai-connector diagnosis. Pricing from the search summary of the pricing page: Free tier (1 repo), Startup $100/month flat (3 hosted MCP servers, 25,000 tool calls/month), Business $600/month billed annually. Whether MCP Monitor is included or billed separately was not established. No in-window change found. Sources: https://dev.to/mariannec/mcp-monitoring-why-your-agents-fail-silently-and-how-to-catch-it-3nb , https://getelva.ai/pricing , https://www.everydev.ai/tools/elva
- Other monitors seen, undated (unconfirmed, search summary): mcptrax, $20/month for unlimited servers, one-minute checks (https://mcptrax.com/); AliveMCP (https://alivemcp.com/seo/mcp-server-synthetic-monitoring); QAmcp Monitor, free for 1 server, emails on downtime or tool change (https://www.producthunt.com/products/qamcp-monitor).
- MCPWatch, "MCP connector debugger", "request recorder": nothing found under those names this week.

### (b) Ringcheck: test new coding-agent CLI releases against a team's hooks / managed settings / MCP servers before rollout

**Verdict: FOUND (vendor changes that show the breakage class, and one behavior change with a date). NOTHING on a vendor staged-rollout or new org version-pinning feature, and no competing product found.**

Claude Code (confirmed, page read): https://github.com/anthropics/claude-code/releases
- v2.1.331 (23 Nov): "Changed in a future release, on or after November 30, 2026: plugin marketplaces in managed `extraKnownMarketplaces` will auto-update by default. To opt one out, set `\"autoUpdate\": false` on its entry". A default flips for managed fleets right after this window.
- v2.1.331: "Windows: Fixed Claude Code refusing to start when managed settings in the registry contain non-ASCII characters such as Japanese"; "Windows: Changed start-up with managed settings in the registry: check them before upgrading, as an `HKLM` policy outranks `managed-settings.json` and a broken value can stop the start". The vendor now tells admins to check managed settings before upgrading.
- v2.1.331: "Fixed `claude plugin install`, `marketplace add` and similar commands hanging with no output when managed settings needed an approval that could not be asked for"; "Changed what a `PermissionDenied` hook's `retry: true` tells Claude"; "Fixed Stop hooks that read the transcript missing the last reply in Claude Desktop; SubagentStop hooks now wait for it too".
- v2.1.331: "Added an API connectivity section to `claude doctor`" (the only doctor change; nothing about config or hooks).
- v2.1.332 (25 Nov): new `PreSkillShellCommand` hook event, and "on 2.1.331 and older, a settings file naming it opens a dialog at start". A shared settings file written for the new version changes start-up on older ones: a mixed-version fleet hazard.
- v2.1.332: "Fixed a PreToolUse hook's reason for asking not showing on terminal Read, Grep, Glob, Edit and Write prompts".

Copilot CLI (confirmed, page read): 1.0.117 "--trust-folder from a subdirectory no longer runs the repository root's hooks"; "PowerShell hooks on Windows preserve native program exit codes"; "Copilot CLI starts without plugins when it cannot read or parse config.json". No version pinning or update control entries.

Codex 0.172.0 (confirmed, page read): managed Guardian policy refresh items only; no hooks, pinning or doctor entries.

Nirmata post, "How to control Claude Code auto-updates across a team", 2026-11-20 (unconfirmed, search summary; nirmata.com not reachable): https://nirmata.com/2026/11/20/how-to-control-claude-code-auto-updates-across-a-team/ . What the summary says: use `DISABLE_AUTOUPDATER` to stop background update checks, or `DISABLE_UPDATES` to also block manual updates; these are Claude Code's own settings and work without any Nirmata product. Related Nirmata posts in the summary add that env values in a shared repo file apply only after each teammate trusts the folder (so a repo file is not a reliable team control), and that `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` also turns off auto-updates. The article's rollout steps and FAQ were not retrievable; I found no sign it covers testing a release before rollout. Nirmata is publishing a series of Claude Code admin how-tos (23 Nov: telemetry, https://nirmata.com/2026/11/23/how-to-turn-off-claude-code-telemetry-and-nonessential-traffic/), which reads as content marketing toward the same buyer.

Existing vendor controls, unchanged as far as found (unconfirmed, search summary): `autoUpdatesChannel` (stable is about one week old), `minimumVersion`, `requiredMinimumVersion` / `requiredMaximumVersion` in managed settings: https://code.claude.com/docs/en/setup . A third-party piece argues a version pin should be tied to validation of hooks, MCP servers and managed settings against a version range (undated): https://therouter.ai/news/claude-code-version-pinning-managed-settings-operator/

### (c) Headroom: per-seat usage-limit visibility for teams on Claude Code or Codex

**Verdict: NOTHING new on the admin side inside the window (no Anthropic or OpenAI admin-analytics change, no published allowance sizes). FOUND: small client-side fixes, and OpenUsage does send limit alerts; Zest was not found to.**

- Claude Code (confirmed, page read): v2.1.331 (23 Nov) "Fixed 'Ask your admin' asking to raise your own limit when your team's pooled group budget blocked you, and saying 'Request sent' when an admin had approved your request in the last few minutes". v2.1.332 (25 Nov) "Fixed a usage limit being reported as reached to Remote Control, IDE and SDK clients after it had already reset"; "Fixed replies that start with phrases like 'You've used' or 'You've hit your' showing as a red usage limit error". No headroom metric or admin view added in the bullets read.
- Codex 0.172.0 (24 Nov) (confirmed, page read): "Report API spend limit errors by scope". No rate-limit visibility change.
- December shared ChatGPT/Codex allowance: still due in December, sizes still unpublished (section 3). Per-seat headroom on Codex Business will be in a new unit with no published size, which strengthens the visibility problem.
- Anthropic admin: pooled group budgets, smart reports and surveys for Enterprise were reported generally available on 2026-10-28 (outside the window; unconfirmed, search summary): https://www.unite.ai/anthropic-adds-smart-reports-surveys-pooled-budgets-to-claude-enterprise/ . OpenAI Codex analytics in the admin console is dated 4 Nov in the release notes (outside the window; unconfirmed, search summary): https://help.openai.com/en/articles/10128477-chatgpt-enterprise-and-edu-release-notes
- **Zest (meetzest.com)**: no evidence of limit alerts. Its pages describe a team dashboard that puts each engineer's sessions, models and tokens next to merged pull requests, and describe spend limits as Claude's own settings (unconfirmed, search summary; site not reachable): https://meetzest.com/for/claude-code-analytics/ , https://meetzest.com/for/claude-team-analytics/
- **OpenUsage**: yes, alerts, but for one person. A free, open-source macOS menu-bar app tracking Claude, Codex, Cursor, Copilot quotas, with alerts at 30% and 10% left or custom levels. No team-wide alert routing found (unconfirmed, search summary): https://www.openusage.ai/
- Other alerting tools seen, undated (unconfirmed, search summary): Clauder, Slack/Discord/webhook alerts on a paid tier listed at $1.99/month on a page about 262 days old (https://clauder.fyi/); "Usage for Claude + ChatGPT" threshold and pace alerts (https://hayek.github.io/ClaudeUsagePage/).

---

## 5. Gaps

- Hosts that must be allowed in the session's network settings to confirm items: `nirmata.com`, `getelva.ai`, `meetzest.com`, `github.blog`.
- AWS re:Invent begins 30 Nov; nothing to report yet.
- Not checked or no in-window news surfaced: Cursor's and Cloudflare's own changelogs, Devin/Cognition, OpenCode, Browserbase, E2B, Daytona, Mem0, Braintrust, Langfuse, WorkOS/Stytch/Auth0/Arcade.
- The final 16,551 characters of the Claude Code releases page and all truncated release bodies were not read.
- Open/closed state of the claude-ai-mcp issues was not visible on the list page.
