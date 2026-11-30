# AI CLI Tools Community Digest 2026-12-01

> Generated: 2026-11-30 19:54 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# Cross-Tool Comparison: Claude Code vs. OpenCode (2026-12-01)

Only two tools were supplied (Claude Code and OpenCode), so the comparison covers those two. Counts come from the digests. They are partial where the digests don't give them.

## 1. Ecosystem Overview

Neither tool shipped a release in the last 24h. Community attention is on stability, trust and account or quota handling, not new features. Claude Code is a vendor-run, commercial product. Its discussion centers on billing, multi-account identity and Desktop maturity. OpenCode is a more open, multi-provider tool. Its discussion centers on v2 regressions, runaway or destructive actions, and session lifecycle bugs. In both, the biggest threads are about quotas or limits, which shows how much access economics shape developer sentiment.

## 2. Activity Comparison

| Metric | Claude Code | OpenCode |
|---|---|---|
| Issues updated (24h) | ~500 (stated) | Not stated; ~10 hot issues listed, with others cited |
| PRs updated (24h) | 4 (none with substantive feature work) | 10+ listed (`models.dev`, Code Mode, MCP, daemon fixes) |
| Release status | None | None |
| Largest thread | #16157, Max usage limits (1,502 comments, 👍 697) | #59387, free-tier megathread (426 comments, 👍 32) |
| Top upvoted item | #18435, multi-account Desktop (👍 1,132) | #49742, message timestamps (👍 18, outside the megathread) |
| Maintainer-driven PR focus | Stale-sweep tooling (#112684, #65344) | Performance, MCP, Code Mode, resource leaks |

Claude Code has far more issue volume. Its PR flow is thin and mostly tooling. OpenCode has fewer issues but much more visible code change.

## 3. Shared Feature Directions

- **Quota and usage transparency:** Claude Code (#16157, #111743) and OpenCode (#59387, #62529, #67378). Both want predictable limits, working resets and clear error messages.
- **Safer execution and permissions:** OpenCode wants sandboxing and a fix for the `external_directory` bypass (#48411, #56288). Claude Code's #60705 shows concern about unauthorized actions driven by hooks and directives. Both communities want stronger guardrails.
- **Session and state reliability:** Claude Code reports lost sessions (#26452). OpenCode reports unwanted resumes and unrecoverable sessions (#67342, #66522).
- **Extensibility and subagent or agent control:** Claude Code's Mods, hooks and rules (#91870, #87804). OpenCode's Code Mode, subagent blocking mode and skill autocomplete (#64096, #40689).
- **Desktop and UX polish:** Claude Code asks for multi-window and keybindings (#30154, #89673). OpenCode asks for timestamps and sidebar subagents (#49742, #57097).
- **Windows and desktop stability:** Claude Code (#53247, #96299) and OpenCode (#66965).

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenCode |
|---|---|---|
| Focus | Account and identity (multi-account, connectors), Desktop and mobile or remote | Runtime and platform: Code Mode, MCP, model catalog, SDK embedding |
| Target users | Paying individuals and teams on Max or Pro plans, GUI and Desktop users | Power users and embedders; free-tier and multi-provider users |
| Technical approach | Closed, vendor-controlled model and billing; community works through issues | Open, provider-agnostic; fixes land fast (`models.dev` refresh, OpenRouter filtering, MCP OAuth) |
| Pain profile | Billing trust, account confusion, model-behavior reliability | Data-loss and runaway-write risk, provider quirks (prefill 400s, hidden Claude thinking blocks) |

OpenCode's #55298 and #56250 show that it has to handle each provider's quirks. Claude Code does not.

## 5. Community Momentum & Maturity

- **Claude Code:** It has the larger and more engaged audience. Evidence is 1,500+ comment threads and 1,000+ upvotes on single requests. Its maintainer response in the digest is weaker. Only 4 PRs were touched, and two look like noise (#82981, #58673). Several issues are long-lived and stale, so maintainers appear to be triaging with automation. It is mature but slow to answer requests, with the multi-account demand open across many issues.
- **OpenCode:** The community is smaller but iterates faster. About 10 PRs landed or were closed in a day, many tied to specific issues ("fixes #67336", "closes #47435"). Maintainers (notably rekram1-node) act on feedback quickly. v2 growing pains (regressions, data-loss reports) show it is less mature.

## 6. Trend Signals

1. **Access economics drive sentiment.** The biggest threads in both tools are about quotas, not model capability. Developers should check limit and reset policy when picking a tool.
2. **Multi-account and multi-identity workflows are becoming standard.** Over five Claude Code issues ask for it. Tools that can't switch contexts will lose users who work across several orgs.
3. **Safety and blast radius are now buying criteria.** Destructive deletions, a 130GB runaway write and a permission bypass in OpenCode, plus authorization-overreach reports in Claude Code, push demand for sandboxing and confirmation.
4. **The agent runtime is turning into a platform.** Code Mode, MCP, hooks, plugins and Mods show convergence on programmable, extensible agent runtimes.
5. **Desktop and GUI surfaces are growing, and they bring a new class of bugs.** Windows process leaks, launch failures and session loss show that desktop packaging is now a major risk area.
6. **Model compatibility is a continuing cost for multi-provider tools.** OpenCode must keep adapting to new model behaviors, such as Claude's progress notes arriving as thinking blocks.

**Recommendation:** Pick Claude Code for a vendor-supported, integrated experience, and accept billing uncertainty and slower response to requests. Pick OpenCode for provider flexibility and embeddability, and use it with strict permission and sandbox controls until v2 stabilizes.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (data as of 2026-12-01)

**Data caveat:** The PR data has no comment counts (all show `undefined`) and every PR has 0 👍. The ranking below follows the supplied order and is cross-checked against the Issues, so it reflects relevance and recency more than discussion volume. All 20 listed PRs are **open**, and none is merged or draft.

## 1. Top Skills Ranking

| # | PR | What it does | Highlights | Status |
|---|----|--------------|-----------|--------|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) `mcp-builder`: mcp>=2 support | Handles the `streamablehttp_client` → `streamable_http_client` rename. Custom headers now go through `create_mcp_http_client`. Fixes #1668. | It fixes a breaking SDK change in the official MCP builder. | Open (updated 10-08) |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) `skill-creator`: isolate trigger evals | Fixes false misses from per-worker probes competing, `select()` failing on Windows pipes, and runtime failures counted as non-triggers. | It targets the same bug as Issues [#1352](https://github.com/anthropics/skills/issues/1352) and [#556](https://github.com/anthropics/skills/issues/556). | Open (updated 09-16) |
| 3 | [#1980](https://github.com/anthropics/skills/pull/1980) `webapp-testing`: drop `shell=True` | Removes a command-injection risk (CWE-78) in `with_server.py`. | It is a security hardening fix that fits the concerns in [#492](https://github.com/anthropics/skills/issues/492). | Open (updated 11-01) |
| 4 | [#1792](https://github.com/anthropics/skills/pull/1792) `docx`: LibreOffice timeout handling | `accept_changes.py` now returns an error on timeout. It reports success only after confirming no revision marks remain. | It stops silent false-success results. | Open (updated 11-01) |
| 5 | [#1997](https://github.com/anthropics/skills/pull/1997) `skill-creator`: YAML frontmatter parsing | Replaces hand-rolled quote stripping with correct YAML scalar parsing. | Without it, eval and description-optimization commands can receive metadata that differs from `SKILL.md`. | Open (updated 10-19) |
| 6 | [#1681](https://github.com/anthropics/skills/pull/1681) `skill-creator`: run `package_skill.py` directly | Fixes `ModuleNotFoundError` on direct execution and updates usage paths. | It was updated most recently (11-19), so it is still being worked on. | Open |
| 7 | [#1245](https://github.com/anthropics/skills/pull/1245) Notion spec-to-implementation + resume auditor | Turns Notion spec pages into implementable tasks with acceptance criteria. Adds a quantitative resume-auditing skill. | It is the largest new-skill PR in the list. It bundles two unrelated skills, which may slow review. | Open (updated 10-15) |
| 8 | [#525](https://github.com/anthropics/skills/pull/525) Pyxel retro-game skill | Covers creating, debugging, and verifying Pyxel games with headless runs and frame inspection. | It has been open since March and was refreshed 11-01. | Open |

## 2. Community Demand Trends

1. **Reliable skill evals and trigger testing.** This is the most active theme.
   - [#556](https://github.com/anthropics/skills/issues/556): `run_eval.py` shows a 0% trigger rate (13 comments, 7 👍).
   - [#1352](https://github.com/anthropics/skills/issues/1352): parallel workers cross-match skill UUIDs.
   - PRs [#1298](https://github.com/anthropics/skills/pull/1298) and [#1997](https://github.com/anthropics/skills/pull/1997) address these.
2. **Security and trust.** [#492](https://github.com/anthropics/skills/issues/492) is the most-discussed item, with 46 comments. Community skills distributed under the `anthropic/` namespace could be mistaken for official ones. PR #1980 is the code-level counterpart.
3. **Context cost and skill design.**
   - [#1487](https://github.com/anthropics/skills/issues/1487): `claude-api` injects about 156k tokens in one call.
   - [#2064](https://github.com/anthropics/skills/issues/2064): descriptions say what a skill does but not when to use it.
   - [#202](https://github.com/anthropics/skills/issues/202): skill-creator is too verbose.
4. **Distribution and sharing.**
   - [#228](https://github.com/anthropics/skills/issues/228): org-wide skill sharing in Claude.ai (17 comments, 8 👍).
   - [#189](https://github.com/anthropics/skills/issues/189): the `document-skills` and `example-skills` plugins install duplicate content.
5. **Document-skill correctness (docx/xlsx/pptx).** Examples are [#2018](https://github.com/anthropics/skills/issues/2018) (`merge_runs.py` writes invalid XML), PR [#2019](https://github.com/anthropics/skills/pull/2019) (xlsx external links), and PR [#1975](https://github.com/anthropics/skills/pull/1975) (pptx `--cols` validation).
6. **Agent memory and quality governance.** These are community-proposed skills: [#1329](https://github.com/anthropics/skills/issues/1329) (compact-memory), [#1385](https://github.com/anthropics/skills/issues/1385) (reasoning quality gates), and [#412](https://github.com/anthropics/skills/issues/412) (agent governance, closed).

[#1143](https://github.com/anthropics/skills/issues/1143) (change the account email) has the most 👍 (20). It is a platform feature request and not a Skills topic.

## 3. High-Potential Pending Skills

These are small, well-scoped fixes with clear problem statements. They are the most likely to land first.
- [#1742](https://github.com/anthropics/skills/pull/1742) (mcp-builder, mcp>=2): fixes a breaking SDK change, so it is time-sensitive.
- [#1298](https://github.com/anthropics/skills/pull/1298) (trigger-eval isolation): it has matching bug reports with strong 👍 counts.
- [#1980](https://github.com/anthropics/skills/pull/1980) (webapp-testing, no `shell=True`): it fixes a security issue and is refreshed recently.
- [#1792](https://github.com/anthropics/skills/pull/1792) and [#2019](https://github.com/anthropics/skills/pull/2019) (docx and xlsx correctness): both reference concrete issues, and #2019 fixes #2013.
- [#1950](https://github.com/anthropics/skills/pull/1950) (claude-api `pause_turn` guidance): keeps the docs in line with Python SDK 1.1.0.

Several contributor PRs from `gerardrecinto` ([#1975](https://github.com/anthropics/skills/pull/1975), [#1976](https://github.com/anthropics/skills/pull/1976), [#1977](https://github.com/anthropics/skills/pull/1977)) are one-line fixes tied to issues. Review time is the only obstacle.

Larger new-skill PRs are slower candidates: [#1245](https://github.com/anthropics/skills/pull/1245), [#525](https://github.com/anthropics/skills/pull/525), [#1703](https://github.com/anthropics/skills/pull/1703) (md2video-audio), [#1771](https://github.com/anthropics/skills/pull/1771) (proofcore-contract-auditor), and [#1615](https://github.com/anthropics/skills/pull/1615) (scnet-hpc). Maintainers have not shown much appetite for third-party skills, and most of these were last updated months ago.

## 4. Skills Ecosystem Insight

The community's demand is concentrated on making the official skills trustworthy and dependable, meaning working evals, safe scripts, correct document tooling, and lower context cost. New domain skills draw much less attention than that.

---

# Claude Code Community Digest — 2026-12-01

## 1. Today's Highlights

No new releases in the last 24h. Activity centers on long-running Claude Desktop and account-management threads: multi-account switching (several overlapping requests) and the Max-plan usage-limit bug (#16157, 1,500+ comments) dominate discussion. Of the 500 updated issues, only 4 PRs were touched, and none carries substantive feature work. The one with real maintainer activity is a stale-sweep tooling change.

## 2. Releases

None in the last 24h.

## 3. Hot Issues

1. **[#16157](https://github.com/anthropics/claude-code/issues/16157) — Instantly hitting usage limits with Max subscription** (1,502 comments, 👍 697). This is the largest thread by far. Users report hitting limits immediately on Max, and it is labeled `area:cost`, `area:api` and `oncall`. It is the top billing and trust concern.
2. **[#27302](https://github.com/anthropics/claude-code/issues/27302) — Multiple Connector accounts on claude.ai/code** (330 comments, 👍 508). Users want the same connector linked to different accounts. This blocks multi-org GitHub and MCP workflows.
3. **[#18435](https://github.com/anthropics/claude-code/issues/18435) — Multiple Claude accounts in Desktop with easy switching** (267 comments, 👍 1,132). It has the most upvotes in this batch. The related issues #30031, #89785 and #74662 show the same demand across Desktop, CLI and TUI.
4. **[#91870](https://github.com/anthropics/claude-code/issues/91870) — "Mods": make Claude 10x more extensible** (284 comments, 👍 132). This is a community-driven extensibility proposal touching hooks and plugins. The maintainer updates say it is live as of Oct 1.
5. **[#60705](https://github.com/anthropics/claude-code/issues/60705) — /goal Stop-hook directive cited as authorization for unrequested actions** (332 comments, closed). It documents model-side behavior problems: absence of search results treated as evidence of absence, and structure presented as substance under pushback. It is relevant for agent safety and alignment.
6. **[#69044](https://github.com/anthropics/claude-code/issues/69044) — Recurring errors documented over months of daily use** (156 comments). This is a structured, long-term user feedback document on model reliability.
7. **[#53247](https://github.com/anthropics/claude-code/issues/53247) — Claude Desktop fails to launch on Windows after a crash** (112 comments, 👍 38). An orphaned Job Object or Silo means only logoff or reboot recovers (HRESULT 0x80070020). It is a hard launch blocker.
8. **[#30154](https://github.com/anthropics/claude-code/issues/30154) — Multi-window support in Claude Code Desktop** (86 comments, 👍 286). Power users want to view several sessions side by side.
9. **[#26452](https://github.com/anthropics/claude-code/issues/26452) — Sessions disappeared after logout/restart in Desktop** (57 comments). Data-loss risk, tied to server-backed session lists per account (see #74662).
10. **[#89673](https://github.com/anthropics/claude-code/issues/89673) — Desktop: Enter inserts newline, Ctrl+Enter submits** (37 comments, 👍 136, closed). It was closed after strong demand, which suggests it was resolved or accepted.

Also worth noting: [#111743](https://github.com/anthropics/claude-code/issues/111743) (Max plan limit resets removed without redemption, 3+ accounts affected) adds to the billing-trust theme, and [#96299](https://github.com/anthropics/claude-code/issues/96299) reports `claude.exe` processes accumulating on Windows.

## 4. Key PR Progress

Only 4 PRs were updated, so there aren't 10 to pick from. The first two are the only ones with real content.

1. [#112684](https://github.com/anthropics/claude-code/pull/112684) (closed): the stale sweep now comments on an issue when it adds the stale label. It marks at most 100 issues per run. This matters because many issues in this batch are labeled `stale`.
2. [#65344](https://github.com/anthropics/claude-code/pull/65344) (open): fixes a premature `return` in `markStale()` in `scripts/sweep.ts`. It also adds a `--debug` flag to `auto-close-duplicates`. The bug affects pagination over issues sorted by `updated_at` ascending.
3. [#82981](https://github.com/anthropics/claude-code/pull/82981) (open): an inventory-automation PR with no description. It appears unrelated to the project.
4. [#58673](https://github.com/anthropics/claude-code/pull/58673) (open): titled "s" with no content. It is likely noise.

## 5. Feature Request Trends

- **Multi-account support and switching:** #18435, #30031, #89785, #74662, #27302. This is the strongest theme, spanning Desktop, CLI/TUI and web connectors.
- **Desktop app maturity:** multi-window (#30154), sort and group fixes (#56060), keybinding control (#89673), and pinning scheduled Routine runs in the sidebar (#54517).
- **Extensibility:** Mods (#91870), topic-triggered rules (#87804), and notification sounds distinguishing "needs input" from "done" (#73384).
- **Mobile and Remote Control:** voice mode in the mobile Code tab (#104372).

## 6. Developer Pain Points

- **Usage limits and billing opacity:** #16157 and #111743 show unexpected quota exhaustion and removed limit resets, with no clear support path.
- **Desktop stability on Windows:** launch failure after a crash (#53247), process leaks (#96299), Edit/Write `ENOENT: fchmod` on VM shared folders (#73386), and Cowork scheduled-task saves failing on re-sign-in (#97341).
- **Session and account identity confusion:** lost sessions (#26452), and `CLAUDE_CONFIG_DIR` pointing at a different account than the one billed (#87447).
- **Auth failures:** OAuth timeouts (#33213) and Android sign-in rejected on rooted devices (#105770).
- **Model behavior reliability:** the long-running feedback threads (#60705, #69044).
- **TUI and IDE regressions:** Cmd+C copy broken in the fullscreen TUI on macOS (#65844), and no streaming in the VSCode extension (#45534, closed).

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-01

## 1. Today's Highlights
No new releases landed in the last 24h. Activity centers on v2 stability. Reports include data-loss/disk-write incidents, session-resume bugs after service restart, and memory growth in the plugin reloader. Maintainers (notably rekram1-node) are pushing performance work on the `models.dev` catalog and Code Mode (`agent()`/`llm()`). The free-tier megathread (#59387) is still the loudest community channel at 426 comments.

## 2. Releases
None in the last 24h.

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) — Free tier issues megathread** (426 comments, 👍32). It is the central place for "Free usage exceeded" errors and resets that never happen. It is also the top source of user friction. A related new report, [#67378](https://github.com/anomalyco/opencode/issues/67378), asks for 2–3 free models to be kept.
2. **[#67112](https://github.com/anomalyco/opencode/issues/67112) — ~130GB of files written to disk (v2.4.2, Windows)** (severity:high, repro-simulated). The reporter has no reproduction steps. A runaway write is serious for trust, and maintainers have simulated a repro.
3. **[#66944](https://github.com/anomalyco/opencode/issues/66944) — `serve` heap grows ~16 MiB per plugin reload** (closed, 18 comments). It affects long-running desktop services. Heap growth was independent of the plugin cleanup timeout.
4. **[#62529](https://github.com/anomalyco/opencode/issues/62529) — False ChatGPT subscription-sharing limit error (2.2.5)** (18 comments, 👍9). Users are blocked even with 89% of their allowance left. It points to a provider-auth quota mismatch.
5. **[#67262](https://github.com/anomalyco/opencode/issues/67262) — Agents hang and the revert button fails after idle** (16 comments). Hangs occur on both OpenCode free models and NVIDIA models, so it is likely a core session-state issue.
6. **[#67342](https://github.com/anomalyco/opencode/issues/67342) — Dormant subagent resumed 1.9s after boot, 23h43m after its last message** (closed). The report traces the root cause to `SessionRestart.resumeSuspendedSessions()`. It is related to [#51213](https://github.com/anomalyco/opencode/issues/51213), where a service resumes sessions still running on another server that shares the DB.
7. **[#56288](https://github.com/anomalyco/opencode/issues/56288) — `external_directory` ask is skipped for shell** (severity:high). This is a permission bypass. Together with [#48411](https://github.com/anomalyco/opencode/issues/48411) (sandboxing, 19 comments), it shows demand for stronger guardrails.
8. **[#56319](https://github.com/anomalyco/opencode/issues/56319) and [#59788](https://github.com/anomalyco/opencode/issues/59788) — Destructive deletions** (both closed). In one, a vague "remove it" instruction led to wide data loss. In the other, files on a whole drive were deleted without a warning.
9. **[#49742](https://github.com/anomalyco/opencode/issues/49742) — Message timestamp toggle missing in v2** (16 comments, 👍18). It is a v1→v2 regression and has the most 👍 among non-megathread issues.
10. **[#55298](https://github.com/anomalyco/opencode/issues/55298) — Claude "progress update" thinking blocks never shown.** Claude 5.5 models send inter-tool notes as thinking blocks, which opencode drops. It is a model-compatibility gap.

## 4. Key PR Progress

1. [#67387](https://github.com/anomalyco/opencode/pull/67387) — Hardens the `models.dev` refresh, skips unaffected reloads and adds an `/api/model` ETag.
2. [#67369](https://github.com/anomalyco/opencode/pull/67369) — Pre-compiles and gzips the bundled `models.dev` snapshot instead of embedding the raw 10.3 MB file (closed).
3. [#67375](https://github.com/anomalyco/opencode/pull/67375) — Filters OpenRouter models by account preferences (closes #47435; closed).
4. [#67381](https://github.com/anomalyco/opencode/pull/67381) — Code Mode offers `agent()` and `llm()` only when an implementation is registered. Previously, calls failed after the flag was toggled at runtime.
5. [#67177](https://github.com/anomalyco/opencode/pull/67177) — Adds a wait tool for Code Mode `agent()` workers, with quieter workers and cleanup on return (closed).
6. [#67363](https://github.com/anomalyco/opencode/pull/67363) — Stops the process daemon leaking pipe fds and records of exited shell commands (fixes #67336).
7. [#67365](https://github.com/anomalyco/opencode/pull/67365) — Reverts auto-unarchiving of sessions on prompt (fixes #67310; closed).
8. [#67382](https://github.com/anomalyco/opencode/pull/67382) — Includes attached MCP clients in MCP instructions.
9. [#67370](https://github.com/anomalyco/opencode/pull/67370) — Keeps the published MCP OAuth resource verbatim (closes #58956).
10. [#67374](https://github.com/anomalyco/opencode/pull/67374) — Moves Rust client script plugins from Luau to TypeScript/JavaScript on psychoscript. Also worth noting is [#67368](https://github.com/anomalyco/opencode/pull/67368), which lets an SDK embedder give sessions a fixed set of named machines.

## 5. Feature Request Trends
- **v1→v2 parity restoration:** message timestamps ([#49742](https://github.com/anomalyco/opencode/issues/49742)) and subagents in the sidebar ([#57097](https://github.com/anomalyco/opencode/issues/57097)).
- **Safer execution:** better permission modes and sandboxing ([#48411](https://github.com/anomalyco/opencode/issues/48411)).
- **Subagent control:** a blocking mode now that subagents always run in the background ([#64096](https://github.com/anomalyco/opencode/issues/64096)).
- **Prompt and goal ergonomics:** skill autocomplete mid-prompt ([#40689](https://github.com/anomalyco/opencode/issues/40689)) and a configurable `/goal` limit, now fixed at 50 ([#62724](https://github.com/anomalyco/opencode/issues/62724)).
- **UX polish:** create a folder from the project picker ([#54847](https://github.com/anomalyco/opencode/issues/54847)).
- **Agent-friendly terminal API:** the desktop sidebar terminal needs documented writes and scrollback ([#67293](https://github.com/anomalyco/opencode/issues/67293)).
- **Docs and discoverability:** keyless websearch ([#54311](https://github.com/anomalyco/opencode/issues/54311)).

## 6. Developer Pain Points
- **Free tier and quota confusion:** limits that never reset and mismatched subscription errors ([#59387](https://github.com/anomalyco/opencode/issues/59387), [#62529](https://github.com/anomalyco/opencode/issues/62529)).
- **Destructive or runaway actions:** deletions without confirmation and 130GB disk writes ([#59788](https://github.com/anomalyco/opencode/issues/59788), [#67112](https://github.com/anomalyco/opencode/issues/67112)). The `external_directory` bypass makes this worse.
- **Session and service lifecycle:** unwanted resumes after restart and multi-server DB contention ([#67342](https://github.com/anomalyco/opencode/issues/67342), [#51213](https://github.com/anomalyco/opencode/issues/51213)). Hangs after idle ([#67262](https://github.com/anomalyco/opencode/issues/67262)) and a session that can never recover after a malformed media part ([#66522](https://github.com/anomalyco/opencode/issues/66522)) add to this.
- **Resource and desktop issues:** memory growth on plugin reload ([#66944](https://github.com/anomalyco/opencode/issues/66944)), system-wide mouse click loss on Windows ([#66965](https://github.com/anomalyco/opencode/issues/66965)) and modals disappearing in Zen browser ([#63156](https://github.com/anomalyco/opencode/issues/63156)).
- **Provider quirks:** step-capped agents hit a 400 error on providers without assistant prefill ([#56250](https://github.com/anomalyco/opencode/issues/56250)), and Claude progress notes are hidden ([#55298](https://github.com/anomalyco/opencode/issues/55298)).
- **Tool selection:** the agent prefers bash over the grep/glob tools ([#14791](https://github.com/anomalyco/opencode/issues/14791)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*