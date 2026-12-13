# Ideas log

Every idea ever pitched or killed, so nothing is pitched twice. Newest run first.

## Run 2026-12-13 (week 5)

Evidence: 1,026 issues opened 2026-12-06 to 2026-12-13 across 37 repos, read through GitHub search (bot-filed issues excluded); 18 verified records appended to `pains.csv` (ids `W5-…`). Market changes: [raw/2026-12-13-market-changes.md](raw/2026-12-13-market-changes.md).

**No new idea cleared 18/25 this week (third week running).** One earlier idea was killed (Headroom), one lost part of its plan to a competitor found late (Connector Doctor), and one had its strongest week of evidence (Ringcheck).

### New candidate, killed at 9/25: account failover for capacity errors and limits

- Pitch: keep a fleet of agent sessions running by switching accounts or models when one hits "at capacity" or a weekly limit.
- Trigger: "five working agents sat on that dialog for about an hour and three quarters before I noticed." — @michael-hewitt, 2026-12-09 (👍2). https://github.com/anthropics/claude-code/issues/115914 ; "I tested five ChatGPT accounts. Four accounts are affected, while one account works normally." — @hackettk, 2026-12-09 (👍3, 22 comments). https://github.com/openai/codex/issues/66603
- Score: frequency 3, intensity 4, willingness to pay 0-1, reachability 2, buildability 1 (about 9 to 10).
- Why killed: rotating accounts to get round a vendor's limits is against the spirit, and probably the letter, of the subscription terms; the vendor can break it at any time; the capacity errors are a vendor outage that will be fixed or explained.

### Not a new idea: managed settings that don't reach seats (folded into Ringcheck)

- "The change applies only after a full restart of Claude Desktop." — @yoavshaked-byte, 2026-12-09 (👍12). https://github.com/anthropics/claude-code/issues/115748
- "Some sessions emit only the app's own resource attributes." — same author, 2026-12-09 (👍12, 2 comments). https://github.com/anthropics/claude-code/issues/115747
- "cannot get different settings from the same gateway." — @paaxel, 2026-12-09 (3 comments). https://github.com/BerriAI/litellm/issues/57503
- This is the same buyer and the same job as Ringcheck (an admin proving that policy is in force on every seat), so it is recorded as a possible second check for Ringcheck, not pitched separately. Two of the three quotes are from one person.

### Status changes to earlier ideas

**Ringcheck — 18/25, recurring for a fifth week; strongest evidence so far. This week's suggested test.**
- Claude Code 2.1.339–2.1.346 (7–11 Dec, release notes read) changed admin-facing behaviour at least six times in five days:
  - 2.1.345, marked breaking: invalid managed `sandbox` values "can restrict commands or stop startup".
  - 2.1.341 made MDM rules able to stop startup; 2.1.345 partly reversed one of them.
  - 2.1.346: `claude mcp get` now redacts secrets, which breaks scripts that read them.
  - 2.1.339: HTTP hooks behind a company proxy now need each host listed in the sandbox allowlist.
- User reports: "Prompts written around previews now fail on their first attempt, with no deprecation period, warning or fallback." (👍9, 12 comments, https://github.com/anthropics/claude-code/issues/115029); Codex CLI 0.176.0 "consistently crashes with an illegal instruction" on older CPUs (👍11, 18 comments, at least 7 reports, https://github.com/openai/codex/issues/66930).
- Vendor movement: `claude doctor` now lists invalid managed sandbox values. Still no staged rollout, no new version pinning, no competing product found.
- Weaknesses unchanged: 18/25 is the bare minimum; the vendor adds a check most weeks; desktop-app regressions are out of reach of a CLI test.

**Connector Doctor — lowered from 21 to 20/25 (my estimate: reachability 4 to 3). Recurring for a fifth week, but a competitor I had missed holds part of the plan.**
- Missed for four weeks: **MCP Canary** (mcpcanary.com; unconfirmed, site unreachable from here). Reported as scheduled checks that call a real tool and email on failure, Pro $49 a month, and a public status page for 289 remote MCP servers with "sign-in health". It appears in a list added in October, so it existed before this job's first run; my name searches did not find it. Others surfaced alongside: Nexio Watch, AliveMCP (both unconfirmed).
- Effect: the public sign-in status page I suggested in week 3 already exists. Drop it. The $49 price point is also occupied.
- What is still open, as far as the evidence shows: MCP Canary checks as a generic client from outside, so it does not say why claude.ai in particular failed. This week's reports are of exactly that kind: "No notifications/initialized, tools/list, GET or DELETE ever follows." (10 comments, https://github.com/anthropics/claude-ai-mcp/issues/1401). 21 new issues in Anthropic's connector repo.
- `claude mcp add --web`: the docs are summarised as covering usage errors only, not why claude.ai failed (unconfirmed). Last week's hope that it is a ready-made probe looks weaker; still untested.
- Other clients are closing their own version of the gap: Copilot CLI's prerelease shows server-provided explanations when adding a remote MCP server fails. Anthropic has no equivalent.
- Same class in other clients this week: "Sign in again from the app does not fix it." (https://github.com/github/app/issues/6581); "every `tools/call` 401s, and the user loops forever" (https://github.com/cline/cline/issues/16009).
- Before any build: get mcpcanary.com read (it needs network access this environment lacks) and confirm what its sign-in check covers.

**Headroom — killed.**
- The team view exists. TokenNibbler: a manager sees plan use and limit hits per account, Team $10 per user a month. UseJunction's site claims a team table of each person's 5-hour and weekly limit use. Zest keeps limit meters per session. (All unconfirmed vendor claims; none is shown to send alerts.)
- Pain still recurs ("In some cases, just 2–3 prompts exhaust the 5-hour limit.", https://github.com/openai/codex/issues/66813), but "alerts on top of a view others already sell at $10 a seat" is a feature, not a product.
- OpenAI raised included usage threefold on the new model this week (unconfirmed), which also changes the pain.

### Recurring pains (count of weekly runs in which the theme appeared)

| Theme | Weeks seen | This week |
|---|---|---|
| MCP sign-in and connector breakage | 5 | 21 new issues in Anthropic's connector repo; 52 auth-titled issues across 20 repos |
| Client-update regressions | 5 | six admin-facing changes in Claude Code in five days; Codex 0.176.0 crash; Codex desktop (56 comments) |
| Opaque usage limits on paid seats | 5 | six reports, low engagement each |
| Approval gates that fail open | 4 | one weak report (VS Code, 👍1); no record added |
| Model upgrade breaks agent workflows | 3 | not seen; GPT-6.3 launched 11 Dec, watch next week |
| Paid seat unusable: "model at capacity" | 2 | at least 11 Codex reports, up from 8 |
| Managed settings not reliably applied to seats | 1 | new; 👍12 twice, one author, plus one gateway request |
| Browser agent blocked from own business sites | 1 | not seen this week |
| Agent actions misattributed in audit history | 1 | not seen this week |
| Self-hosted observability upgrade pain | 2 | not seen for three weeks; dropped |
| Runaway spend with no cap | 2 | not seen for three weeks; dropped |

---

## Run 2026-12-06 (week 4)

Evidence: 1,085 issues opened 2026-11-29 to 2026-12-06 across 38 repos, read through GitHub search (bot-filed issues excluded); 17 verified records appended to `pains.csv` (ids `W4-…`). Market changes: [raw/2026-12-06-market-changes.md](raw/2026-12-06-market-changes.md).

**No new idea cleared 18/25 this week.** Two new candidates were scored and killed. The weekend recommendation is a test of an idea already on file (Connector Doctor), not a new pitch.

### New candidates, killed

**Agent attribution switch for audit trails — 12/25.**
- Pitch: let a supervised agent's changes in Jira (and similar tools) be recorded under the approving person, or clearly under the agent, by choice.
- Trigger: "The audit trail names the wrong author." — @qfag-mara, 2026-12-02 (👍7, 1 comment). https://github.com/atlassian/atlassian-mcp-server/issues/327
- Score: frequency 2, intensity 3, willingness to pay 2, reachability 3, buildability 2.
- Why killed: one report in four weeks; attribution is decided inside the vendor's own server, so an outsider cannot change it; AWS announced per-agent identities this week (unconfirmed), which is the big-player version.

**Allowlist manager for browser agents — 11/25.**
- Pitch: tell teams which business sites their browser agent is blocked from, and route around the block.
- Trigger: Claude in Chrome began refusing all of amazon.com on 5 Dec. "so there is nothing the user can change." — @jesseeby, 2026-12-05 (👍67, 76 comments). https://github.com/anthropics/claude-code/issues/114233
- Score: frequency 2, intensity 5, willingness to pay 2, reachability 1, buildability 1.
- Why killed: the loudest complaint of the week, but the block is server-side at the vendor; the only fix is theirs, and "routing around" a safety block is not a product to build. Likely fixed or explained within days.

### Status changes to earlier ideas

**Connector Doctor — 21/25, evidence recurring for a fourth week. Still the idea to test; a cheaper test now exists.**
- This week: 22 new issues in anthropics/claude-ai-mcp alone, and 92 issues across 28 repos with OAuth, connector, sign-in, login or auth in the title (a wider match than last week's 41, so the two counts are not comparable).
- A repeatable failure pattern appeared twice in five days, both on WordPress-hosted servers: sign-in succeeds, then Claude never asks for the token.
  - "After the redirect, no request from Anthropic IPs ever reaches the token endpoint" — @valentina4265, 2026-12-05. https://github.com/anthropics/claude-ai-mcp/issues/1396
  - "The same plugin/config connects fine on another of our sites (komuniki.io); this one (hosted at cdmon, Spain) never completes." — @Alocin82, 2026-12-01 (4 comments). https://github.com/anthropics/claude-ai-mcp/issues/1380
  - Neither got a vendor reply. The second was closed by its author after routing through a third-party relay; the only diagnosis came from another user guessing at a host firewall. That guess is exactly what a checker would test.
- Upstream changes broke working connectors with nothing for the user to adjust: "Reconnecting or revoking the Google grant does not help, and there is no scopes field on custom connectors to add it." (👍2, https://github.com/anthropics/claude-ai-mcp/issues/1374); "The same connectors, same account, worked on 2026-11-30." (👍2, https://github.com/anthropics/claude-ai-mcp/issues/1378).
- Competitors: Anthropic shipped no connector debug log or test-connection feature. MCPJam v3.26.1–v3.28.0 went toward evals, recorded sessions and directory-submission packs; nothing on diagnosing a claude.ai connector failure or on scheduled checks (two long release lists were summarised, so a bullet may have been missed). No public sign-in status page found.
- New this week: Claude Code 2.1.335 adds `claude mcp add --web`, which adds a remote server as a claude.ai connector from the terminal (paid plans). Untested, but it may be a scriptable way to trigger the real claude.ai flow, which was the hardest part of the MVP.
- Caveat unchanged: several of the week's failures (Google Docs scope, GitHub header) were client- or vendor-side. For those the checker can only say "it's them, not you".

**Ringcheck — 18/25, unchanged, recurring for a fourth week. Vendor is edging closer.**
- This week's breakages on update: "Rolling back to 1.4.3 restores gateway sign-in on the same Mac." (👍6, https://github.com/github/app/issues/6291); Codex desktop refused to start conversations after a bundled-CLI update, "The Codex interface in the ChatGPT macOS desktop app is completely unusable." (👍26, 51 comments, at least 11 reports, https://github.com/openai/codex/issues/64838); "There was no notice, and I found no release note or setting for the change." (👍4, 6 comments, https://github.com/anthropics/claude-code/issues/113588).
- Silent default change: auto-compact cut from about 1M to about 400K tokens, "The only notice was a one-line startup banner." (👍5, https://github.com/anthropics/claude-code/issues/113413).
- New hazard for fleets: from 2.1.336, hooks already saved in the Enterprise Admin Console start applying when a seat upgrades.
- Vendor movement: Anthropic added a config pre-check, but only for its gateway (`claude gateway --check config`), and extended `claude plugin validate`. No staged rollout, no new version pinning, no competing product found.
- Weakness unchanged: most of this week's loud regressions were in desktop apps, which a GitHub Action running the CLI would not have caught.

**Headroom — near-miss, unchanged.**
- Pain recurred: "Local ccusage logs confirm daily token volume and model usage did not increase." (👍3, https://github.com/anthropics/claude-code/issues/113511); on OpenAI's shared limits, "You are effectively penalizing users for thinking before writing code." (👍2, https://github.com/openai/codex/issues/65809).
- Nothing changed on the admin side at Anthropic or OpenAI. Codex, Claude Code and Copilot CLI all improved the limit display in the individual's terminal.
- Three third-party team usage tools surfaced that were not on file: TokenNibbler, UseJunction, Fastero (all unconfirmed, sites not read). With Zest that makes four possible competitors; the gap looks less open than last week. To check next run before any further work.

### Recurring pains (count of weekly runs in which the theme appeared)

| Theme | Weeks seen | This week |
|---|---|---|
| MCP sign-in and connector breakage | 4 | 22 new issues in Anthropic's connector repo; top signal again |
| Client-update regressions | 4 | Codex desktop (51 comments), Copilot Desktop, Claude desktop, silent default change |
| Opaque usage limits on paid seats | 4 | two reports, low engagement |
| Approval gates that fail open | 4 | crewAI async hooks, OpenCode `.env` policy |
| Model upgrade breaks agent workflows | 3 | one request to keep the older model series |
| Self-hosted observability upgrade pain | 2 | not seen for two weeks; dropping |
| Runaway spend with no cap | 2 | not seen for two weeks; dropping |
| Paid seat unusable: "model at capacity" | 1 | new; at least 8 Codex reports, one on a $500/month plan |
| Browser agent blocked from own business sites | 1 | new; 👍67, one vendor-side incident |
| Agent actions misattributed in audit history | 1 | new; one report |
| Publisher verification queue | 1 | not seen since week 1; dropped |
| Gateway budgets that don't enforce | 1 | not seen since week 1; dropped |

---

## Run 2026-11-29 (week 3)

Evidence: about 1,100 issues opened 2026-11-22 to 2026-11-29 across 40 repos, read through GitHub search (bot-filed issues excluded); 12 verified records appended to `pains.csv` (ids `W3-…`). Market changes: [raw/2026-11-29-market-changes.md](raw/2026-11-29-market-changes.md).

**No new idea cleared 18/25 this week, and no weekend build is recommended beyond what is already pitched.** The one new candidate scored 16.

### New candidate, killed at 16/25: private benchmark from your own pull requests

- Pitch: turn a team's merged pull requests into a private test set and re-run it whenever the model or agent version changes, to see whether the agent got worse on their own code.
- Trigger: a wave of reports after GPT-6.2 that previously working agent workflows broke.
  - "Explicit instructions repeatedly ignored." — @lycaos, 2026-11-23 (👍9, 14 comments). https://github.com/openai/codex/issues/63466
  - "This effectively breaks previously functional agentic workflows and requires constant human intervention." — @shadowgrapher, 2026-11-24 (👍4, 7 comments). https://github.com/openai/codex/issues/63723
  - "Executes only a small portion of the approved plan." — @adrianomedina-amssoft, 2026-11-23 (👍7, 7 comments). https://github.com/openai/codex/issues/63434
- Score: frequency 4, intensity 4, willingness to pay 3, reachability 2, buildability 3.
- Why killed:
  - The people complaining want the vendor to fix the model; none asked for a way to measure it.
  - Large companies build this in-house (Snowflake, ServiceNow) and an open-source template already exists (Everpure's Zulip-based benchmark; AWS published a how-to). No paid product for small teams was found, but the free route covers the need.
  - Each run costs the customer real tokens, and a sealed, repeatable run environment is more than 20 hours of work.
- What would revive it: three or more teams saying they chose or pinned a model based on their own measurements, or asking for such a tool.

### Status changes to earlier ideas

**Connector Doctor — 21/25, evidence recurring for a third week. Still the idea to test.**
- This week: 41 issues with OAuth, connector or sign-in in the title across 12 repos. The loudest: a Google Drive connector regression, "This worked until the evening of November 23, 2026. I did not change anything on my side." (👍26, 21 comments, https://github.com/anthropics/claude-ai-mcp/issues/1357).
- Operators are still asking the vendor to read its own logs for them: "Could you check where the flow stopped after the token exchange?" (https://github.com/anthropics/claude-ai-mcp/issues/1361).
- Sign-in outage the vendor's status page missed: "status.atlassian.com shows "All Systems Operational" with no incidents." (👍5, https://github.com/atlassian/atlassian-mcp-server/issues/316).
- Same class in another client: Azure DevOps MCP sign-in times out in Copilot Desktop while "The same server works in VS Code on the same Mac" (👍5, https://github.com/github/app/issues/6163).
- Competitors: Anthropic shipped no connector debug feature. MCPJam now drives the real claude.ai web client as a test runtime and ingests production MCP traffic; it is one release away from this idea and is the main threat. Elva's MCP Monitor turned out to be uptime monitoring (handshake plus one optional tool call), reported at $100/month for the hosting plan it belongs to (unconfirmed).
- Caveat that grew this week: the two loudest reports (Drive, Atlassian) were vendor-side failures. A checker can only tell those operators "it's them, not you".
- Cheap addition suggested by the Atlassian report: a public page that probes the sign-in endpoints of the ten most-used remote MCP servers every few minutes. It would catch outages the vendors' status pages miss and bring the checker its audience.

**Ringcheck — 18/25, unchanged, recurring for a third week.**
- New hazards: Claude Code 2.1.331 says managed marketplaces will auto-update by default from 30 Nov, and 2.1.332 adds a hook event that makes older versions open a dialog at start if a shared settings file names it. Both break mixed-version fleets.
- Desktop regressions continued: "Downgrading to an earlier release resolves the issue" (👍8, 12 comments, https://github.com/openai/codex/issues/63783).
- No competing product and no staged-rollout feature found. A Nirmata post covers switching auto-updates off, not testing a release (unconfirmed).

**Headroom — near-miss, slightly better.**
- Pain recurred: "my 5-hour usage limit now fills up roughly twice as fast as before" (👍3, https://github.com/anthropics/claude-code/issues/111759).
- Competitor check: OpenUsage alerts at set thresholds but is a single-user menu-bar app; no evidence that Zest sends limit alerts (both unconfirmed, sites unreachable). The team-alert gap looks open.
- Still exposed to one admin-side change by Anthropic or OpenAI. None shipped this week.

### Recurring pains (count of weekly runs in which the theme appeared)

| Theme | Weeks seen | This week |
|---|---|---|
| MCP sign-in and connector breakage | 3 | 41 issues across 12 repos; top signal again |
| Client-update regressions | 3 | Codex desktop start-up failures; mixed-version hazards |
| Opaque usage limits on paid seats | 3 | three reports, low engagement |
| Approval gates that fail open | 3 | crewAI, github-mcp-server |
| Model upgrade breaks agent workflows | 2 | new as a named theme; GPT-6.2 wave |
| Self-hosted observability upgrade pain | 2 | not seen this week |
| Runaway spend with no cap | 2 | not seen this week |
| Publisher verification queue | 1 | not seen since week 1; dropping |
| Gateway budgets that don't enforce | 1 | not seen since week 1; dropping |

---

## Run 2026-11-22 (week 2)

Evidence: about 950 issues opened 2026-11-15 to 2026-11-22 across 30 repos, read through GitHub search; 16 verified records appended to `pains.csv` (ids `W2-…`). Market changes: [raw/2026-11-22-market-changes.md](raw/2026-11-22-market-changes.md).

**No brand-new idea cleared 18/25 this week.** Fresh issues carry few reactions after only a few days, and the new themes (approval gates failing open, endpoint-detection tools killing agent CLIs, org plugin marketplaces) are either vendor fixes or single reports. The strongest move is a revision of AuthProbe, below.

### Status changes to earlier ideas

**AuthProbe → revised as "Connector Doctor". Score up from 18 to 21/25.**

- What changed: ten different server operators reported in one week that their remote MCP server fails as a Claude connector while their own logs look healthy. A search shows the same symptom reported all year in one repo (anthropics/claude-ai-mcp issues #35, #64, #228, #406, #680, #905, #967, #1038), with known causes scattered across threads (bot-protection rules blocking Claude's user agent, token audience, refresh never attempted).
- Revision: drop continuous monitoring and multi-client emulation. Build a one-shot diagnostic for one client (Claude connectors) that runs the known-cause checklist from outside and produces either the fix or an evidence report to attach to a bug report.
- Why the score moved: frequency 4→5 (10 new operators in 7 days, long history), reachability 4→5 (all in one repo, each names their server), buildability 3→4 (a checklist of requests, no login automation, no upkeep of several client profiles). Intensity 4 and willingness to pay 3 unchanged.
- New proof (all checked against issue bodies):
  1. "ZERO requests to /mcp-server/http after either token exchange" — @b0red, 2026-11-19. https://github.com/anthropics/claude-ai-mcp/issues/1334
  2. "Claude never sends any request to the MCP endpoint with the issued token" — @YuriSantosMamba, 2026-11-16 (12 comments). https://github.com/anthropics/claude-ai-mcp/issues/1320
  3. "Our Cloudflare Worker logs show ZERO inbound requests from Anthropic's infrastructure during the Connect attempt" — @emcjp, 2026-11-17, Team plan. https://github.com/anthropics/claude-ai-mcp/issues/1323
- Also this week: connector expires within hours, "It happens at least once a day" (https://github.com/anthropics/claude-ai-mcp/issues/1330); 5 of 41 calls never reached the server (https://github.com/anthropics/claude-ai-mcp/issues/1324); a 401 swallowed into a silent hang, "unacceptable for production tooling" (https://github.com/anthropics/claude-code/issues/111192).
- Competitors re-checked: no request recorder or connector diagnostic found. MCPJam shipped OAuth discovery changes and harness packs this week, still development-time. Elva "MCP Monitor" is described as scheduled synthetic checks on remote MCP servers (date and depth unknown; check before building).
- Vendor moves that shrink it: Claude Code, Codex and Copilot CLI each fixed a different MCP sign-in break this week, so some causes will disappear on their own.
- MVP (weekend, about 10 hours): a command-line tool and a one-page web form. Input: the server URL. It sends the same sequence a Claude connector sends (unauthenticated probe, discovery documents, registration, token request shape) using the user agents reporters observed, checks each known cause, and prints a pass/fail list with the fix for each failure. Skip: accounts, monitoring, other clients.
- Pricing guess (estimate): free checker to build an audience; $49 one-off for a full written report, or $29/month if monitoring is added later.
- First 10 customers: the authors of this week's issues (@b0red, @YuriSantosMamba, @emcjp, @abzohur, @EitanJoseph, @Th0masLucke, @natkamcampaments, @jasonbain, @MehdiZare) plus each new report in that repo.
- Message: "I ran a checklist against [server URL] that replays what a Claude connector sends. Result: [finding]. It's a small tool I'm building for exactly this 'token issued, no MCP request' problem. Want the full output?"
- Cheapest test this week: do the checklist by hand with curl for five of the open issues and post the finding in each thread. If none of the five authors reply or confirm it helped, drop it.

**WHAT WOULD KILL THIS IDEA?**
- Most failures turn out to be inside Anthropic's connector service, where an outside checker can only say "not your fault". Two of this week's reports look like that.
- Anthropic adds a connector debug log or a "test connection" report to the connector settings page.
- Elva's MCP Monitor or MCPJam already does this check; confirm before writing code.
- Operators take the free answer and never pay; there is still no statement of willingness to pay.

**Ringcheck — unchanged at 18/25, evidence recurring (week 2).**
- New regressions this week: a Codex desktop update removed the execution-location selector for Work users (👍11 plus six duplicate reports, https://github.com/openai/codex/issues/62907), local skills vanished from the slash menu (👍9, https://github.com/openai/codex/issues/62700), Copilot CLI above 1.0.107 broke bring-your-own-key use (https://github.com/github/copilot-cli/issues/5519).
- Against it: vendors are adding self-checks. Claude Code now warns when managed-settings hooks fail to load and fixed a managed-settings startup failure; Copilot CLI is adding a settings "Problems" tab. These narrow the gap but still don't test a release before rollout.
- Note: most of this week's regressions are in desktop apps, which a headless check can't cover.

**Headroom — still a near-miss, pain recurring (week 2).**
- New: an organisation reports "everyone in our organization on premium seats is seeing the same drop at the same time" (https://github.com/anthropics/claude-code/issues/110480).
- Codex 0.171.0 now exposes rate limits in its status line, so Codex coverage is buildable.
- No admin-side change from Anthropic or OpenAI. Whether Zest sends limit alerts is still unverified (site unreachable from here). OpenUsage, a single-user menu-bar meter, is another adjacent tool.

### Recurring pains (count of weekly runs in which the theme appeared)

| Theme | Weeks seen | This week |
|---|---|---|
| MCP sign-in and connector breakage | 2 | 10 operators; strongest signal of the week |
| Client-update regressions | 2 | Codex desktop wave, Copilot CLI |
| Opaque usage limits on paid seats | 2 | fewer reports than week 1, one org-wide |
| Approval gates that fail open | 2 | openai-agents, gemini-cli, cline |
| Self-hosted observability upgrade pain | 2 | one Langfuse report, 8 comments |
| Runaway spend with no cap | 2 | one report |
| Publisher verification queue | 1 | not seen this week |
| Gateway budgets that don't enforce | 1 | not seen this week |

### Killed this run

| Idea | Why killed |
|---|---|
| Approval-policy tester for agent SDKs | Reports come mostly from one security reviewer filing across repos; maintainers fix in place. |
| Endpoint-detection allowlist kit for agent CLIs | Single report. |
| Registry health crawler | Three people already publish measurements; killed last week too. |

---

## Run 2026-11-15

Constraints: B2B only, solo developer, 5–10 h/week, under $500, no crypto/web3, no gambling/adult.

Evidence base: 239 complaint records in `pains.csv`, nearly all from GitHub issues dated 2026-10-16 to 2026-11-15. Every quote below was string-checked against the issue body fetched from GitHub on 2026-11-15. Reaction and comment counts are as of that day.

Honest result: two ideas clear the 18/25 bar and the novelty test. The third scores highest on pain but fails the novelty test because a competitor already does part of it; it is listed as a near-miss.

---

### 1. Ringcheck — test each new coding-agent release against your team's setup before it reaches everyone

**Status:** pitched 2026-11-15. **Score: 18/25.**

**Gap.** Claude Code, Codex and Copilot ship several releases a week and auto-update. Teams that depend on hooks, managed settings and org-distributed MCP servers find out about a breaking release when something has silently stopped working. Vendors offer a "stable" channel and version pinning, but nothing tests a release against *your* configuration. Two searches for a release-gating or canary product for agent CLIs found none; the closest are a QA harness for sessions ([0xnyn/canary](https://github.com/0xnyn/canary)) and changelog blogs.

**Who has the pain.** The person who owns the coding-agent setup at a company with roughly 10–200 seats on a Team or Enterprise plan: platform or developer-experience engineer, or the technical founder. The moment: the day after an auto-update, when hooks or org MCP servers have quietly stopped working.

**Proof.**
1. "ours did for about 9 hours across 6 open sessions before we noticed" — @eurrag, 2026-10-22, on a hook that went silent on Team orgs. https://github.com/anthropics/claude-code/issues/104236
2. "This is a production-blocking regression for our organization: none of our custom MCP servers can be authenticated in the GitHub Copilot app." — @brunodomenici, 2026-10-27 (👍7; sibling report 👍4 at https://github.com/github/app/issues/5089). https://github.com/github/app/issues/5115
3. "Users who turn off VS Code telemetry for privacy or policy reasons then lose that tooling without any explanation. In our case it looked like a broken MCP configuration." — @darander, 2026-11-10, worked on extension 2.1.310 and broke on 2.1.322. https://github.com/anthropics/claude-code/issues/108745

Also: user hook bypassed on first prompt on Team accounts (👍9, https://github.com/anthropics/claude-code/issues/103626); managed MCP servers never reach sessions "since 10-15 update … silent failure" (https://github.com/anthropics/claude-code/issues/102910); MCP server can't reconnect, "only a new session brings it back" (16 comments, https://github.com/anthropics/claude-code/issues/103001).

**Pain score.** Frequency 4 (about 11 distinct people across three vendors' clients in 30 days). Intensity 4 (production-blocking, security hooks silently off for hours). Willingness to pay 3 (they pay for Team/Enterprise seats; no one said "I'd pay" for this). Reachability 3 (named issue authors, but no single community). Buildability 4 (Claude Code only, as a GitHub Action).

**Closest competitors and why they miss.**
- Vendor release channels and minimum-version pinning: delay the update, don't test it against your config.
- [MCPJam](https://www.mcpjam.com/blog/mcp-client-changelog-august-2026): cross-client regression tests for people building MCP servers, not for teams running an agent fleet.
- [0xnyn/canary](https://github.com/0xnyn/canary): records and verifies agent sessions; not release gating.

**Pricing guess (estimate).** $49/month per organisation, flat. Anchors: Zest charges $49–$149 per workspace for team analytics, MCPWatch $19–$49 for monitoring. The buyer already spends $20–$125 per seat per month, so $49 is under one seat.

**MVP.**
- Core feature: a GitHub Action that runs on every new Claude Code release, installs that version, runs headless smoke prompts against the team's own settings, and asserts from the debug log that each expected hook fired, each expected MCP server connected, managed settings applied and deny rules still refuse. Posts a pass/fail to Slack with "safe to move to" or "pin at".
- Skip: Codex and Copilot, a dashboard, accounts and billing (take payment by Stripe link), automatic pinning.
- Stack: TypeScript, Node, GitHub Actions, one small hosted webhook for the release watcher.
- 14-day plan (about 20 hours):
  - Days 1–2: reproduce two of the issues above by hand with two pinned versions; write down the exact log lines that distinguish working from broken.
  - Days 3–6: the check runner (config file listing expected hooks, MCP servers, deny rules; parse the debug log; exit code and report).
  - Days 7–9: GitHub Action wrapper and release watcher that triggers it.
  - Days 10–11: Slack report and a README with a five-minute setup.
  - Days 12–14: install it for two outside teams for free and fix what breaks.

**First 10 customers.** The authors of the issues above and their siblings: @eurrag, @zaphod72, @darander, @liaomupei-wq, @melbis, @brunodomenici, @yirmio, plus authors of new regression reports each week (search claude-code issues for "since" + a version number). Reply in their issue thread or contact them through their GitHub profile.

Message: "I saw your report about [hook X going silent after 2.1.3xx]. I'm building a small GitHub Action that runs each new Claude Code release against a team's own hooks, managed settings and MCP servers and says pass or fail before the fleet updates. Would it have caught this for you? Happy to set it up on your repo for free in exchange for 15 minutes of feedback."

**Biggest risk and cheapest test.** Risk: teams feel the pain for a day, pin a version and move on, so nobody pays monthly. Test this week: send the message above to 10 issue authors. If fewer than 3 want it installed, drop it.

**WHAT WOULD KILL THIS IDEA?**
- Anthropic ships a "test this release against my org config" command or staged rollout rings for Team plans.
- The checks can't run in CI because the failures only appear when signed in to a Team org (several of the reports depend on that); verify on days 1–2 before building anything else.
- Fewer than 3 of 10 contacted authors want a free install.
- Release quality improves and the reports dry up (the weekly run tracks this).

---

### 2. AuthProbe — a continuous sign-in check for remote MCP servers, per client

**Status:** pitched 2026-11-15. **Score: 18/25.**

**Gap.** Companies that run a remote MCP server learn that sign-in is broken from angry users, and the cause is often a specific client's OAuth behaviour (a new `prompt` parameter, a scope sent on refresh, a tenant setting). Existing monitors check the handshake and tool list without signing in. Existing OAuth debuggers are interactive tools for development. Nothing found runs the OAuth flow on a schedule, per client profile, and alerts on a break.

**Who has the pain.** The engineer who owns a remote MCP server at a SaaS company, or an internal platform team hosting MCP servers behind an enterprise identity provider. The moment: a client update or an identity-provider change breaks sign-in for everyone at once.

**Proof.**
1. "I can't authenticate to the Atlassian MCP server from any client I tried. The OAuth flow never finishes, so the server stays at "Needs authentication" and I can't use any tool." — @diogosgrott, 2026-10-21 (👍131, 119 comments). https://github.com/atlassian/atlassian-mcp-server/issues/281
2. "the user has to go through the full authorization flow again each time the access token expires" — @johncaruso, 2026-10-29, on refresh failing against a Salesforce-hosted server. https://github.com/modelcontextprotocol/rust-sdk/issues/1408
3. "When OAuth fails in the CLI or mcpdo, the user sees only the final error." — @CloneOfAlex, 2026-10-29; the stated workaround is an intercepting proxy. https://github.com/modelcontextprotocol/inspector/issues/2844

Also: Entra single-tenant apps force re-auth every session, "there is no client-side workaround" (https://github.com/github/copilot-cli/issues/5402); a team fronting GitHub Enterprise Server with a home-built OAuth proxy (https://github.com/github/github-mcp-server/issues/3677); the PingFederate regression in idea 1 (https://github.com/github/app/issues/5115).

**Pain score.** Frequency 4 (about 32 distinct people in the OAuth theme, half of them on one thread). Intensity 4 (server unusable until fixed). Willingness to pay 3 (operators are companies; no explicit "I'd pay"). Reachability 4 (operators are identifiable from issue threads and public server lists). Buildability 3 (OAuth flows need a test account and per-client quirks need upkeep).

**Closest competitors and why they miss.**
- [MCPJam](https://www.mcpjam.com/blog/mcp-client-changelog-august-2026): OAuth debugging and cross-client comparison with CI integration, aimed at development time. Closest threat; could add scheduled production checks.
- [MCPWatch](https://mcpwatch.app/) ($0 / $19 / $49 per month, waitlist): handshake and tool-schema monitoring, no sign-in.
- MCP Inspector: step-by-step OAuth view, manual only.
- MCP Server Check and similar passive checkers: one unauthenticated request, never send a token.

**Pricing guess (estimate).** $29/month for one server, $99/month for five, priced just above MCPWatch because it tests the part that actually breaks.

**MVP.**
- Core feature: a command-line check you point at a server URL. It walks discovery, client registration, the authorize request and (with a test account's refresh token) token exchange and refresh, under three named client profiles that reproduce documented quirks. It prints which step failed and why. A scheduled wrapper runs it every 15 minutes and alerts by email or Slack.
- Skip: browser automation of login pages, a dashboard, more than three client profiles.
- Stack: TypeScript, Node, a cron on a small VPS or GitHub Actions schedule.
- 14-day plan (about 20 hours):
  - Days 1–3: reproduce the Salesforce refresh-scope failure and the `prompt=select_account` failure from the issues against a test server.
  - Days 4–8: the checker with three profiles and step-by-step output.
  - Days 9–11: scheduled runs and alerts.
  - Days 12–14: run it free against three public servers with the owners' consent and send them the report.

**First 10 customers.** Server operators from the threads above (@brunodomenici, @johncaruso, @jloeffelholz, @Anika-Sol), and the vendors who posted onboarding requests in github/github-mcp-server discussions (at least 18 in the window), since each runs a production remote server.

Message: "I ran a sign-in check against [server] emulating three MCP clients. [Client] fails at [step] because [reason]. I'm building a monitor that runs this every 15 minutes and alerts you before users do. Want the full report?"

**Biggest risk and cheapest test.** Risk: the largest incident in the evidence (Atlassian) was a server-side outage that ordinary uptime monitoring would also catch, so the client-specific part may be too rare to pay for monthly. Test this week: hand-run the check against five public servers and send the owners the result. If none reply, drop it.

**WHAT WOULD KILL THIS IDEA?**
- MCPJam (or an auth vendor such as WorkOS or Stytch) ships scheduled production OAuth checks.
- Client quirks change faster than one person can keep the profiles current at 5–10 h/week.
- Zero replies from five operators who were sent a free, specific failure report.
- The spec's move away from dynamic client registration removes most of the breakage.

---

### 3. Headroom — warn a team before a developer's coding-agent seat runs out (NEAR-MISS)

**Status:** near-miss 2026-11-15. **Pain score: 20/25, but fails the novelty test.**

**Why it is a near-miss.** This is the loudest pain of the night, and a product already covers part of it: [Zest](https://meetzest.com/) (free for 3 seats, $49 and $149 per month tiers) says it records the five-hour and weekly limit use reported by each Claude Code session. The remaining gap is narrow: alerts and forecasts ("this person will be locked out by Thursday"), surfaces the status line does not cover, and Codex. Anthropic could also close it by exposing the number to admins.

**Gap.** Team and Enterprise admins cannot see how much of each seat's five-hour and weekly limit is used, so a developer hits 100% with days left and work stops. Anthropic's analytics show spend and adoption, not limit headroom.

**Who has the pain.** The admin of a 5–100 seat Claude Team or Enterprise plan (engineering manager, founder, platform engineer). The moment: a developer is locked out for most of a week, or the team is deciding who needs a premium seat.

**Proof.**
1. "no way for admins to see **how much of each user's plan usage limit (5-hour session / weekly) is consumed**." and "We built a workaround: a managed `statusLine` command that POSTs those values to our collector." — @albion1127, 2026-10-22. https://github.com/anthropics/claude-code/issues/104262
2. "The next weekly reset is November 11, 2026, at 3:30 AM, leaving almost six days without further included weekly usage." — @Tinusha97, 2026-11-05, Team plan (👍5, 12 comments). https://github.com/anthropics/claude-code/issues/107390
3. "On Claude Max (20x), the weekly "all models" meter went from 0% to 54% in the first 22 hours after the weekly reset." — @EthanRCT, 2026-10-19 (👍16, 18 comments, eight sibling issues). https://github.com/anthropics/claude-code/issues/103376

Also on Codex: "67 percentage points in 38 seconds" (👍43, 47 comments, https://github.com/openai/codex/issues/54677).

**Pain score.** Frequency 5 (22+ people on Claude Code, 22 on Codex). Intensity 4 (paid seat unusable for days). Willingness to pay 3. Reachability 4. Buildability 4 (the status line payload already carries the percentages).

**Closest competitors.** Zest (above). Single-user meters: ccusage, Claude Code Usage Monitor. Anthropic's own analytics: spend per user, no limit headroom.

**Pricing guess (estimate).** $29/month per team; it would have to undercut Zest's $49 tier as a single-purpose tool.

**MVP if pursued.** A managed status-line script that posts each seat's percentages to a small collector, plus a daily Slack message listing seats above 80% and a forecast of who runs out before reset. Skip dashboards. About 15 hours.

**Cheapest test.** Sign up for Zest's free tier and check whether it already alerts on headroom. If it does, kill this permanently.

**WHAT WOULD KILL THIS IDEA?**
- Zest already alerts on headroom (check first).
- Anthropic ships the metric in @albion1127's request, which is a small change on their side.
- The status-line route misses the Desktop app and VS Code panel, which @albion1127 says is about half of their active users.

---

## Killed this run

| Idea | Why killed |
|---|---|
| Hard spend cap for headless agent runs | Claude Code already has `--max-budget-usd`; gateways such as AIControls and Nirmata sell per-user caps. |
| "List my MCP server everywhere" service | [submitmcp.com](https://submitmcp.com/) and several guides exist; the real bottleneck (vendor verification queues) can't be fixed by a third party. |
| MCP uptime and schema monitoring | MCPWatch, mymcptools, DevHelm, mcpbeat already do it. |
| Approval inbox for headless agents | Crowded, and vendors ship native mobile approvals. |
| Secret and egress scanning of agent transcripts | Security sale a solo part-timer can't make; GitGuardian and gateway vendors are funded for it. |
| Spend reconciliation for LLM gateways | Funded FinOps vendors cover provider billing. |
| Policy packs for Team plans without Enterprise | 16/25; one release from the vendor closes it. |
| One-click MCP install page | The blocking step is inside each client and can't be fixed from outside. |
| Per-subagent cost visibility | Feature the vendor will ship. |

## Recurring pains to track

First run, so nothing recurs yet. Themes to compare next week: opaque usage meters, client-update regressions, MCP OAuth breakage, publisher verification queue, gateway budgets that don't enforce.
