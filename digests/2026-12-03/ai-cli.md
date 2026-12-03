# AI CLI Tools Community Digest 2026-12-03

> Generated: 2026-12-03 08:37 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# AI CLI Tools Cross-Tool Comparison: 2026-12-03

Only Claude Code and OpenCode are in today's data. Every conclusion below is about these two tools, not the whole CLI landscape. Both digests also say their source data was truncated, so counts are partial.

## 1. Ecosystem Overview

Both communities are concentrated on the same pressures: quota and billing, desktop and session stability, and agent-infrastructure reliability. Usage limits (Claude Code Max) and free-tier limits (OpenCode) are the loudest topics in each tracker. MCP is now a core integration layer in both tools. Claude Code is adding ways to register MCP servers (`mcp add --web`). OpenCode is dealing with MCP lifecycle bugs in v2. The two tools differ in structure. Claude Code is a closed-source product with a polished desktop and web surface. OpenCode is open and plugin-driven, and it is migrating its client to a native Rust CLI (`cli-rs`).

## 2. Activity Comparison

| Dimension | Claude Code | OpenCode |
|---|---|---|
| Release today | v2.1.335 (notes truncated) | v2.4.4 (notes truncated) |
| Release theme | `claude mcp add --web`, Tab completion for slash-command arguments | `session.http.request` plugin hook can answer model requests |
| Top issue by comments | #16157 (1,505) and #38335 (881), both usage limits | #59387 (435), free-tier limits |
| Hot issues listed | 10 | 10 |
| PRs updated in 24h | 1 (#34399, closed, no substance) | 10+ listed (about 15 numbered PRs) |
| Visible PR work | None meaningful | Plugin background tasks, edit-staleness guard, new providers, cli-rs ports |

The digests don't give exact issue or PR totals, so I compared only the listed items. Claude Code's PR figure comes from a one-PR sample, so it probably reflects what the source exposed, not what the project did. I can't say Claude Code's PR activity is low.

## 3. Shared Feature Directions

| Need | Claude Code | OpenCode |
|---|---|---|
| Quota and billing clarity | #16157, #38335, #111743 (limit resets), #56281 (failed upgrade payment) | #59387 (free-tier megathread), #45278 and #52958 (payment declines), #67693 |
| MCP and connector reliability | #27302 (multiple accounts per connector), `mcp add --web` | #52237, #65932, #67415, #52965, #53226 (retry, registration, process leaks) |
| Desktop and session stability | #95364 (auto-update drops sessions), #89812 and #109243 (forced re-logins) | #41477 (slow startup), #57985 (project ID changes hide sessions) |
| Cost and context control | #74318 and #106025 (subagent cache and token spend) | #60792 (usage double-counting under Anthropic fallback) |
| Keybinding and UI configurability | #89673 and #96608 (composer keys) | #54375 (plan/build model switching), #49742 (timestamp toggle) |
| Windows reliability | #14828 (console flashing), #26302 (UI lag) | #67586 (data loss), #67591 (`service status` unrecognized) |
| Safety and permissions | #60705 (unrequested actions) | #58638 (symlink bypass), #59339 (`doom_loop` not enforced) |

## 4. Differentiation Analysis

- **Product model:** Claude Code is vendor-integrated and ties features to claude.ai accounts and paid plans (`mcp add --web`, connectors, passkeys, Remote Control). OpenCode is provider-agnostic and works with Ollama, oMLX, LM Studio, Copilot and Antigravity.
- **Extensibility:** OpenCode invests in plugin and hook surfaces, such as HTTP request hooks, background tasks and `SessionIdle.background`. The Claude Code items we can see are account and connector features, not a plugin API.
- **Target users:** Claude Code's issues come from paying subscribers on Max plans, with enterprise-flavored requests such as passkeys and update-timing control. OpenCode's come from free-tier users, local-model users and automation or CI users (`opencode run --standalone`).
- **Technical direction:** OpenCode is moving its client to Rust (`cli-rs`) and refactoring internals. Claude Code's visible work is on desktop and mobile surfaces.
- **Failure profile:** Claude Code's biggest complaints are about commercial and account policy (quota accounting, forced updates, support response). OpenCode's are about engineering (MCP lifecycle, permission enforcement, data loss).

## 5. Community Momentum & Maturity

- **Claude Code:** The community is very large and very engaged. Two issues alone have 2,386 comments, and #16157 has 697 reactions. Users mostly want the product to be more predictable. The v2.1.335 release looks incremental, and the digest shows no visible PR flow.
- **OpenCode:** Development is faster and more visible. There are many open PRs, including ports, refactors and new providers, and contributors such as kitlangton are active. Its largest thread has 435 comments, so its community is smaller. Reported bugs such as unenforced `doom_loop` and the symlink bypass suggest the v2 architecture is still maturing.
- **Reading:** Claude Code is mature in adoption but strained on trust and quota. OpenCode is rapidly iterating, with reliability debt that follows from the pace. Neither reading is conclusive, since the data is a single day.

## 6. Trend Signals

1. **Quota transparency is a top-tier concern.** Both tools' biggest threads are about limits. Developers should check usage accounting and reset behavior before committing to a plan or free tier.
2. **MCP lifecycle management is the next hard problem.** Retry, restart, process cleanup and multi-account support are all open. Teams that depend on MCP in CI should test failure recovery.
3. **Subagent cost is becoming visible.** Claude Code #74318 estimates a roughly 14% prompt-cost overhead, and #106025 reports 98% re-sent context in one multi-agent run. Expect demand for per-agent token accounting and better caching.
4. **Permission and safety enforcement matters more as agents act autonomously.** Reports of unrequested actions, symlink bypass, unenforced loop guards and destructive deletion all point to the same need.
5. **Native clients and extensibility are diverging strategies.** OpenCode's Rust CLI and plugin hooks favor open ecosystems. Claude Code's account-linked surfaces favor integrated experience. Developers should choose based on how much they need customization versus a managed product.
6. **Update behavior affects trust.** Forced auto-updates that kill live sessions are a recurring complaint, so users want control over install timing.

**Caveat:** This comparison covers two tools on one day, from truncated release notes. Treat the trend signals as hypotheses to confirm against longer time series and other tools.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (data as of 2026-12-03)

**Data caveat:** The PR comment counts came back as `undefined` and every PR shows 0 👍. I couldn't rank PRs by discussion volume, so the PR ranking below uses recency, scope and links to well-discussed Issues. The Issue counts are intact. All 20 PRs listed are still **OPEN**, and none are merged or draft.

---

## 1. Top Skills Ranking (PRs)

| # | PR | What it does | Highlights | Status |
|---|----|--------------|-----------|--------|
| 1 | [#1298](https://github.com/anthropics/skills/pull/1298) `skill-creator`: isolate trigger evals | Fixes false misses and invalid scores in trigger evaluation. Per-worker command probes compete, `select()` on subprocess pipes fails on Windows, and unrelated tools stop the scan. | Targets the most-discussed bug family in the repo (Issues [#556](https://github.com/anthropics/skills/issues/556) and [#1352](https://github.com/anthropics/skills/issues/1352)). Also stops runtime failures from counting as non-triggers. | Open (updated 2026-09-16) |
| 2 | [#1742](https://github.com/anthropics/skills/pull/1742) `mcp-builder`: mcp>=2 compatibility | Handles the `streamablehttp_client` → `streamable_http_client` rename and moves custom headers to `create_mcp_http_client`. | Fixes #1668. Without it `connections.py` breaks on current MCP SDKs. | Open (updated 2026-10-08) |
| 3 | [#1980](https://github.com/anthropics/skills/pull/1980) `webapp-testing`: drop `shell=True` | Replaces `subprocess.Popen(shell=True)` in `with_server.py`. | Closes a CWE-78 command-injection risk for agent-supplied command strings. | Open (updated 2026-11-01) |
| 4 | [#1792](https://github.com/anthropics/skills/pull/1792) `docx`: LibreOffice timeout handling | `accept_changes.py` now returns an error on `soffice` timeout. It reports success only after confirming that no revision marks remain. | Fixes a silent false-success. | Open (updated 2026-11-01) |
| 5 | [#1245](https://github.com/anthropics/skills/pull/1245) `notion-spec-to-implementation` + `quantitative-resume-auditor` | Turns Notion specs into implementable tasks with acceptance criteria. Adds a resume auditor. | A new-skill submission rather than a bug fix. It bundles two unrelated skills, which may slow review. | Open (updated 2026-10-15) |
| 6 | [#525](https://github.com/anthropics/skills/pull/525) `pyxel` retro-game skill | Create, debug and verify Pyxel games, using headless input-driven runs and frame inspection. | A long-lived community skill (opened 2026-03-05, still being updated). | Open (updated 2026-11-01) |
| 7 | [#1730](https://github.com/anthropics/skills/pull/1730) `academy-guide`: fix dead URLs | Replaces two 404 doc links with the canonical Academy URL, each checked with `curl`. | The most recently touched PR in the list (2026-12-02). | Open |

---

## 2. Community Demand Trends (from Issues)

1. **Reliable skill-creator and eval tooling.** This is the strongest signal.
   - [#556](https://github.com/anthropics/skills/issues/556): `run_eval.py` shows a 0% trigger rate (13 comments, 7 👍).
   - [#1352](https://github.com/anthropics/skills/issues/1352): parallel workers cross-match skill UUIDs, giving false negatives.
   - [#202](https://github.com/anthropics/skills/issues/202): skill-creator should follow best practice and be more token-efficient.
2. **Trust and provenance.** [#492](https://github.com/anthropics/skills/issues/492) is the most-discussed item, with 46 comments. Community skills are distributed under the `anthropic/` namespace, which enables trust-boundary abuse.
3. **Sharing and distribution.**
   - [#228](https://github.com/anthropics/skills/issues/228): org-wide skill sharing in Claude.ai (17 comments, 8 👍).
   - [#189](https://github.com/anthropics/skills/issues/189): the `document-skills` and `example-skills` plugins install identical content, so skills are duplicated.
4. **Context and token cost.** [#1487](https://github.com/anthropics/skills/issues/1487) reports the `claude-api` skill eagerly injecting about 156k tokens. [#2064](https://github.com/anthropics/skills/issues/2064) says `theme-factory`'s description explains what it does but not *when* to trigger it.
5. **Agent governance, quality gates and memory.**
   - [#412](https://github.com/anthropics/skills/issues/412): agent-governance patterns (closed).
   - [#1385](https://github.com/anthropics/skills/issues/1385): a reasoning-quality gate pipeline.
   - [#1329](https://github.com/anthropics/skills/issues/1329): a compact-memory skill.
6. **Document and media script correctness.** [#2018](https://github.com/anthropics/skills/issues/2018) covers docx `merge_runs.py` writing invalid XML. [#1868](https://github.com/anthropics/skills/issues/1868) covers an off-by-one in slack-gif-creator's gradient.

[#1143](https://github.com/anthropics/skills/issues/1143) (change account email, 20 👍) is the highest-voted item but is a platform request, not a Skills one.

---

## 3. High-Potential Pending Skills

These PRs are small, tied to a specific issue and easy to review, so they are the likeliest to land first. I'm inferring this from how the PRs are scoped, since the comment data is missing.

- [#1298](https://github.com/anthropics/skills/pull/1298): addresses the most-reported eval bugs (#556, #1352).
- [#1742](https://github.com/anthropics/skills/pull/1742): a compatibility fix for mcp>=2 (fixes #1668).
- [#1980](https://github.com/anthropics/skills/pull/1980): a security hardening with a narrow diff.
- [#2019](https://github.com/anthropics/skills/pull/2019): fixes `xlsx` external-link detection (fixes #2013).
- [#1792](https://github.com/anthropics/skills/pull/1792): a docx correctness fix.
- [#1975](https://github.com/anthropics/skills/pull/1975), [#1976](https://github.com/anthropics/skills/pull/1976) and [#1977](https://github.com/anthropics/skills/pull/1977): one-line fixes from the same contributor (thumbnail `--cols`, element discovery, `wrapAround`).
- [#1997](https://github.com/anthropics/skills/pull/1997): parses `SKILL.md` YAML frontmatter correctly, which is also relevant to eval accuracy.

**Lower odds:**
- [#514](https://github.com/anthropics/skills/pull/514) (document-typography) has been stale since 2026-03.
- [#1771](https://github.com/anthropics/skills/pull/1771) (a blockchain audit skill) is a vendor-specific submission.

---

## 4. Skills Ecosystem Insight

The community's demand is concentrated on **making the existing skills trustworthy and dependable**. That means fixing skill-creator's eval and trigger tooling and the document, MCP and test scripts, plus clearer provenance and sharing. New domain-specific skills attract much less attention.

---

# Claude Code Community Digest: 2026-12-03

## 1. Today's Highlights

**v2.1.335** adds `claude mcp add --web`, which registers a remote MCP server as a claude.ai connector from the terminal on paid plans. It also adds Tab completion for several slash commands. Usage-limit complaints on Max plans still dominate discussion. The two largest threads, [#16157](https://github.com/anthropics/claude-code/issues/16157) and [#38335](https://github.com/anthropics/claude-code/issues/38335), have 2,386 comments between them. Desktop app behavior is the other big theme: forced auto-updates, sign-in persistence, and composer keybindings.

## 2. Releases

**v2.1.335**. The release notes in the source data are truncated, so this covers only the visible items:
- `claude mcp add --web` adds a remote MCP server as a claude.ai connector from your terminal, on paid plans.
- Tab completion for the arguments of `/model`, `/effort`, `/mcp`, `/advisor`, `/tui` and `/color`.
- In those commands and the `/plugin` and `/config` menus, Enter now runs the highlighted choice. The source text cuts off after "Enter runs what y…", so I can't confirm the exact behavior.

## 3. Hot Issues

1. **[#16157](https://github.com/anthropics/claude-code/issues/16157): Instantly hitting usage limits on Max** (1505 comments, 👍697). It is the most active issue in the tracker, labeled `area:cost` and `oncall`. Users say they hit their limits almost immediately, and it affects trust in plan quotas.
2. **[#38335](https://github.com/anthropics/claude-code/issues/38335): Max session limits exhausted abnormally fast since March 23** (881 comments, 👍476). Labeled `regression`, it points to a change in accounting or consumption that users noticed in CLI usage.
3. **[#27302](https://github.com/anthropics/claude-code/issues/27302): Multiple connector accounts for the same connector** (334 comments, 👍511). Users want to link several accounts, such as two GitHub identities, in claude.ai and Claude Code on the web. It is relevant to today's `mcp add --web` release.
4. **[#60705](https://github.com/anthropics/claude-code/issues/60705): `/goal` Stop-hook behavior cited as authorization for unrequested actions** (336 comments, closed). A detailed model-behavior report. It describes user rules in CLAUDE.md failing to prevent the actions, and the thread is still active.
5. **[#84862](https://github.com/anthropics/claude-code/issues/84862): Passkey (WebAuthn) sign-in** (55 comments, 👍247). It has strong support and asks for passkeys on every surface.
6. **[#95364](https://github.com/anthropics/claude-code/issues/95364): Desktop stealth update relaunches the app and drops Remote Control sessions** (31 comments). Related: [#104422](https://github.com/anthropics/claude-code/issues/104422), where Windows users report mid-workday restarts and ask for control over install timing.
7. **[#89673](https://github.com/anthropics/claude-code/issues/89673): Desktop composer with Enter for newline and Ctrl+Enter to submit** (38 comments, 👍136, closed). [#96608](https://github.com/anthropics/claude-code/issues/96608) says the desktop composer ignores `~/.claude/keybindings.json`.
8. **[#74318](https://github.com/anthropics/claude-code/issues/74318): Subagent prompt-cache strategy inflates prompt spend about 14%** (13 comments). It includes measurements and proposes three structural fixes. [#106025](https://github.com/anthropics/claude-code/issues/106025) reports a similar problem, where 98% of a 2.4B-token multi-agent run was re-sent context.
9. **[#98769](https://github.com/anthropics/claude-code/issues/98769): macOS `fseventsd` runaway on agent-heavy Macs** (22 comments). `fseventsd` ballooned to 24 GB and can block Claude Code at startup. The reporter says nothing detects it.
10. **[#14828](https://github.com/anthropics/claude-code/issues/14828): Windows console windows flash during tool execution** (69 comments, 👍38). It is a long-running issue from December 2025 with a repro, and it is still open.

## 4. Key PR Progress

The data contains only one PR updated in the last 24 hours, so the requested ten can't be listed:
- **[#34399](https://github.com/anthropics/claude-code/pull/34399): "Claude/ai fitness optimization a t7jd"** (closed). It has no description and no discussion, and it doesn't look like a substantive change to the project.

I can't report meaningful PR progress for this period.

## 5. Feature Request Trends

- **Desktop composer and keybindings:** configurable Enter and Ctrl+Enter behavior ([#89673](https://github.com/anthropics/claude-code/issues/89673), [#96608](https://github.com/anthropics/claude-code/issues/96608)), jumping between user messages ([#70678](https://github.com/anthropics/claude-code/issues/70678)), and font size without scaling the whole UI ([#50543](https://github.com/anthropics/claude-code/issues/50543)).
- **Auth and accounts:** passkeys ([#84862](https://github.com/anthropics/claude-code/issues/84862)) and multiple accounts per connector ([#27302](https://github.com/anthropics/claude-code/issues/27302)).
- **Cost visibility and control:** per-subagent token visibility and context limits ([#106025](https://github.com/anthropics/claude-code/issues/106025)), and better subagent caching ([#74318](https://github.com/anthropics/claude-code/issues/74318)).
- **Accessibility:** built-in speech of responses ([#58429](https://github.com/anthropics/claude-code/issues/58429)).
- **Update control:** user-chosen install timing for desktop updates ([#104422](https://github.com/anthropics/claude-code/issues/104422)).
- **Survey and notification opt-outs:** disabling the session survey ([#94710](https://github.com/anthropics/claude-code/issues/94710)).
- **Project organization:** subfolders within Projects ([#68262](https://github.com/anthropics/claude-code/issues/68262)).

## 6. Developer Pain Points

- **Opaque and fast-draining usage limits:** [#16157](https://github.com/anthropics/claude-code/issues/16157), [#38335](https://github.com/anthropics/claude-code/issues/38335), and [#111743](https://github.com/anthropics/claude-code/issues/111743), where users say unexpired limit resets were removed. Several threads also report billing and support problems, such as [#56281](https://github.com/anthropics/claude-code/issues/56281) (failed Max upgrade payment).
- **Desktop app session and auth instability:** forced daily re-logins on Linux ([#89812](https://github.com/anthropics/claude-code/issues/89812)) and Windows ([#109243](https://github.com/anthropics/claude-code/issues/109243)). Others report onboarding redirects for existing accounts ([#97727](https://github.com/anthropics/claude-code/issues/97727)) and Android sign-in failures on rooted devices ([#105770](https://github.com/anthropics/claude-code/issues/105770)).
- **Disruptive auto-updates** that kill Remote Control sessions ([#95364](https://github.com/anthropics/claude-code/issues/95364)).
- **Platform performance and regressions:** Windows UI lag ([#26302](https://github.com/anthropics/claude-code/issues/26302)), the context window falling back to 200k ([#36649](https://github.com/anthropics/claude-code/issues/36649)), and iOS mid-turn messages not arriving until the turn ends ([#108975](https://github.com/anthropics/claude-code/issues/108975)).
- **Agent and sandbox rough edges:** the sandbox leaving `.git/config.lock` in linked worktrees ([#78818](https://github.com/anthropics/claude-code/issues/78818)). Peer-message security boilerplate also appears on idle pings and floods the mobile UI ([#73647](https://github.com/anthropics/claude-code/issues/73647)).
- **Support responsiveness:** several threads say there was no human response for days.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-03

Repo: [anomalyco/opencode](https://github.com/anomalyco/opencode)

## 1. Today's Highlights

OpenCode v2.4.4 ships a plugin-facing change. Plugins on the `session.http.request` hook can now answer model HTTP requests directly, which makes custom gateways and mocks easier to build. Free-tier limit errors and billing declines are still the loudest community topic. Core work is split between MCP reliability bugs in v2 and a batch of ports from the TypeScript TUI to the native Rust CLI (`cli-rs`).

## 2. Releases

**[v2.4.4](https://github.com/anomalyco/opencode/releases)**
- **Custom model responses in HTTP hooks:** plugins using `session.http.request` can set `event.response` to reply to model HTTP requests themselves. This covers custom gateways, mocks and request interception ([#67635](https://github.com/anomalyco/opencode/pull/67635)).
- The release notes in the data were cut off, so other changes may exist.

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) — Free tier issues megathread** (435 comments, 👍32). It collects "Free usage exceeded" and "Free usage limit reached" errors, and reports that the daily reset never happens. It is the most active thread by a wide margin.
2. **[#4283](https://github.com/anomalyco/opencode/issues/4283) — Copy to clipboard not working** (161 comments, 👍138, closed). It is a long-running issue dating from 1.0.62 with the most reactions of any item. It was closed recently.
3. **[#45278](https://github.com/anomalyco/opencode/issues/45278) / [#52958](https://github.com/anomalyco/opencode/issues/52958) — Payment declines** (50 and 37 comments). One user was declined on renewal after three months on the same card. The other could not subscribe to Go from Italy with any payment method. Both point to a problem in the billing flow.
4. **[#52237](https://github.com/anomalyco/opencode/issues/52237) — Remote MCP servers never retried after a failure** (22 comments). A server stays `failed` until the service restarts, for example after macOS sleep/wake. New sessions and TUI restarts don't help, because MCP state lives in the background service.
5. **[#65932](https://github.com/anomalyco/opencode/issues/65932) — `opencode run --standalone` sometimes registers no MCP servers** (13 comments). About 10% of headless sessions lose all local stdio MCP tools. This affects CI and automation users.
6. **[#67586](https://github.com/anomalyco/opencode/issues/67586) — Windows data loss from recursive deletion** (13 comments, closed). The reporter says more than 200 GB was deleted from a G: drive. It is a serious safety report and it raises the question of whether destructive commands should be guarded.
7. **[#67415](https://github.com/anomalyco/opencode/issues/67415) — MCP shows "connected with 3 tools" but the tools are Unknown** (12 comments, closed). This is a Windows 11 report on v2.4.3 with an Unreal Engine MCP server.
8. **[#52965](https://github.com/anomalyco/opencode/issues/52965) and [#53226](https://github.com/anomalyco/opencode/issues/53226) — MCP process lifecycle.** Duplicate MCP processes pile up under one opencode process (about 6 GB RAM, closed). Separately, a local stdio server is not restarted after a transport error.
9. **[#58638](https://github.com/anomalyco/opencode/issues/58638) — Symlink bypasses read rules and the `external_directory` check** (7 comments). Permission checks use the path as written, not its target. It is a security concern.
10. **[#59339](https://github.com/anomalyco/opencode/issues/59339) — v2 `doom_loop` is in the permission schema but never enforced** (9 comments). Repeated tool-call loops can run indefinitely. The author has a fix ready and wants to agree on the approach first.

## 4. Key PR Progress

1. **[#67928](https://github.com/anomalyco/opencode/pull/67928)** adds plugin-managed background tasks. It closes #60860, so `/goal` no longer treats a Session waiting on plugin work as stalled.
2. **[#67727](https://github.com/anomalyco/opencode/pull/67727)** rejects a stale `edit` after permission approval. `edit` re-reads the file under the lock, which prevents overwriting changes made while the prompt was open.
3. **[#67934](https://github.com/anomalyco/opencode/pull/67934)** discovers oMLX local models and their reasoning-effort variants, behind the `omlx` flag.
4. **[#65489](https://github.com/anomalyco/opencode/pull/65489)** adds a Google Antigravity provider via the ACP route. It replaces #65430, which was closed for bundling two changes.
5. **[#67927](https://github.com/anomalyco/opencode/pull/67927)** is a prototype of Hive swarm profiles with tiered model routing, opened for design discussion.
6. **[#66366](https://github.com/anomalyco/opencode/pull/66366)** adds `experimental.stream_delta_interval_ms` to configure the `session.text.delta` batch window. It closes #66358.
7. **[#67856](https://github.com/anomalyco/opencode/pull/67856)** streams response bodies in `opencode api`, so endless responses such as `/api/event` print as they arrive instead of after `response.text()` finishes.
8. **cli-rs ports** ([#67775](https://github.com/anomalyco/opencode/pull/67775), [#67918](https://github.com/anomalyco/opencode/pull/67918), [#67919](https://github.com/anomalyco/opencode/pull/67919), [#67920](https://github.com/anomalyco/opencode/pull/67920), [#67921](https://github.com/anomalyco/opencode/pull/67921)) bring TS TUI features to the native client: `machine update`, session navigation by ID, live keybinding reload, ACP "Always allow" only when it can be saved, and a flaky-test fix. All were closed on 12-02 and 12-03.
9. **[#63246](https://github.com/anomalyco/opencode/pull/63246)** keeps the OAuth redirect prompt reachable when a long MCP authorization URL overflows the terminal.
10. **[#67930](https://github.com/anomalyco/opencode/pull/67930) / [#67931](https://github.com/anomalyco/opencode/pull/67931)** are refactors by kitlangton. They break the environment/machine import cycle, share the WebSocket inbox, and unify the three shell `OutputStore` implementations.

## 5. Feature Request Trends

- **Plugin and hook extensibility.** Examples are `SessionIdle.background` ([#60860](https://github.com/anomalyco/opencode/issues/60860)) and the new HTTP hook responses.
- **Agent and session control.** One request is to keep the tab's model when switching between plan and build ([#54375](https://github.com/anomalyco/opencode/issues/54375)). Another is an option to disable session auto-resume on service start ([#56032](https://github.com/anomalyco/opencode/issues/56032)). A third is to enforce `doom_loop` ([#59339](https://github.com/anomalyco/opencode/issues/59339)).
- **Local and alternative providers.** The Ollama context limit should honor user config ([#63899](https://github.com/anomalyco/opencode/issues/63899)). There are PRs for oMLX and LM Studio reasoning controls ([#64045](https://github.com/anomalyco/opencode/pull/64045)).
- **Desktop UX.** Voice input ([#33300](https://github.com/anomalyco/opencode/issues/33300)) and a message-timestamp toggle that v2.0.8 lost ([#49742](https://github.com/anomalyco/opencode/issues/49742)).
- **Localization.** 93 keys are missing from the zh/zht dictionaries ([#53858](https://github.com/anomalyco/opencode/issues/53858)).

## 6. Developer Pain Points

- **Free-tier and billing confusion.** Limit messages that never reset, inconsistent behavior across sessions ([#67693](https://github.com/anomalyco/opencode/issues/67693)), and declined payments.
- **MCP lifecycle bugs.** Servers that are never retried or restarted, tools that are not registered, leaked processes, and intermittent empty tool pools. This is the densest cluster of v2 complaints.
- **Windows rough edges.** Data loss, an unrecognized `service status` command ([#67591](https://github.com/anomalyco/opencode/issues/67591)), slow desktop startup ([#41477](https://github.com/anomalyco/opencode/issues/41477)), and UI inconsistencies.
- **Project and session identity.** Adding a git remote changes the project ID and hides earlier sessions ([#57985](https://github.com/anomalyco/opencode/issues/57985)).
- **Permission and safety gaps.** Symlink bypass, no loop guard, and destructive-deletion concerns.
- **Provider quirks.** A slow plugin `setup()` disables all Copilot models ([#57495](https://github.com/anomalyco/opencode/issues/57495)). `tool_call: false` is ignored ([#35432](https://github.com/anomalyco/opencode/issues/35432)). Summed usage under Anthropic fallback doubles the apparent prompt size ([#60792](https://github.com/anomalyco/opencode/issues/60792)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*