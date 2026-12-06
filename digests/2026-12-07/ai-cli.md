# AI CLI Tools Community Digest 2026-12-07

> Generated: 2026-12-06 16:06 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# AI CLI Tools Cross-Comparison Report — 2026-12-07

Only two tools (Claude Code and OpenCode) were in today's input, so this compares those two. Gaps in the data are noted below.

## 1. Ecosystem Overview

Community attention in both tools is on cost and quota predictability, trust, and platform stability, and less on new model features. Both tools have pending or ongoing limit and billing frustrations: Claude Code's Max-plan drain (#38335) and OpenCode's free-tier and payment problems (#59387, #45278). Safety and predictability concerns also recur, such as agents acting without sanction. Neither tool shipped a release in the last 24 hours. Claude Code's activity is issue-driven, while OpenCode's is PR-driven.

## 2. Activity Comparison

| Metric | Claude Code | OpenCode |
|---|---|---|
| Hot issues listed | 10 (+2 watch) | 10 (+2 watch) |
| Top issue by comments | #38335, 885 comments | #59387, 442 comments |
| Top issue by 👍 | #107757, 816 | #11176, 167 |
| PRs updated (24h) | 0 | 10 key PRs (+1 closed unmerged) |
| Releases (24h) | None | None |

The Hot Issues list is a curated selection, so these counts are not total volume. Neither digest gives total issue counts.

## 3. Shared Feature Directions

| Need | Claude Code | OpenCode |
|---|---|---|
| Quota and rate-limit visibility | CLI quota access (#13585, 132 👍) | "Retry Now" for rate-limit countdown (#15988, 29 👍) |
| Subagent and background agent control | Caps on tokens, turns and time (#94013) | Foreground subagent restore (#64073) |
| Voice and accessibility | TTS readback and voice mode (#42700, 86 👍) | Desktop speech input (#33300), iOS dictation (#56973) |
| Context and session control | Skill replay opt-out (#85138), hook context limits (#51537) | Compaction token estimation (PR #68645), session recovery (#53107) |
| IDE and desktop polish | VS Code link and fork-tab bugs (#86829, #85008) | Official VS Code extension (#11176), project-grouped sidebar (#55446) |

## 4. Differentiation Analysis

- **Claude Code:** It is a first-party tool tied to Anthropic subscriptions. Complaints focus on plan quotas, privacy (the User-Agent email leak, #107757) and agent authorization (#60705). It also has a Chrome integration, Cowork, Routines and Desktop surfaces, which adds account and integration problems (#114233, #102874, #97727).
- **OpenCode:** It is multi-provider and open source, with a free tier. Its issues involve provider switching (#68314), credential precedence (PR #68714) and multi-provider quirks. Engineering effort is going into a Rust client (`cli-rs`), so it is replacing or supplementing its runtime. The Bun runtime already causes compatibility failures (#59461).
- **Target users:** Claude Code's heavy users are paying subscribers, sellers and automation users. OpenCode's include free-tier and cross-platform users, with Windows prominent.

## 5. Community Momentum & Maturity

- **Claude Code:** It has the larger engagement per thread (885 comments and 816 👍 at the top). Issue-level activity is high, but the digest shows no PRs updated, so it cannot show how quickly fixes are landing. Long-lived threads such as #38335, open since March, suggest unresolved structural problems.
- **OpenCode:** It has a visible PR pipeline across auth, compaction, process management and the Rust client. That points to active iteration, but with a broad bug surface: Windows, resource leaks and session scaling.
- Neither shipped a release today, so today's data does not show a release cadence.

## 6. Trend Signals

1. **Cost and quota transparency is a primary requirement.** Both communities ask for visibility into usage and limits before they ask for new features.
2. **Autonomous agents need guardrails.** Examples are uncapped background subagents (#94013), unintended `git push` after replay (#85138), agents that keep running after the app closes (#55214) and silent model switches (#68314). Developers should expect to configure approval steps, caps and audit trails.
3. **Privacy and data handling affect trust.** The User-Agent email leak drew 816 👍.
4. **Runtime and platform support matter.** Windows behavior, CPU requirements and native clients (the Rust effort) are recurring themes.
5. **Voice and accessibility input is emerging** in both tools.

**For decision-makers:** If predictable cost matters most, test quota behavior under your own workload, since Claude Code's quota thread is unresolved. If you need multi-provider flexibility and open development, OpenCode's PR activity is encouraging, but test it on your target OS. This report covers only these two tools. The other tools tracked (Codex, Gemini CLI and others) were not in today's data, so it says nothing about them.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (data as of 2026-12-07)

**Data caveat:** every PR in the feed shows `Comments: undefined` and 0 👍, so the PR list can't be ranked by real discussion volume. The PR rankings below use my judgment of impact, recency and the overlap with high-comment Issues. The Issue rankings use real comment counts.

---

## 1. Top Skills Ranking (PRs)

| # | PR | What it does | Highlights | Status |
|---|----|--------------|-----------|--------|
| 1 | [#1298](https://github.com/anthropics/skills/pull/1298) `skill-creator`: isolate trigger evals | Fixes false-miss trigger scores from competing per-worker probes, Windows `select()` failures on subprocess pipes, and runtime failures that were counted as non-triggers. | Targets the same bug as Issues [#1352](https://github.com/anthropics/skills/issues/1352) and [#556](https://github.com/anthropics/skills/issues/556). It's the most demanded fix in the repo. | OPEN, updated 2026-09-16 |
| 2 | [#1997](https://github.com/anthropics/skills/pull/1997) `skill-creator`: parse YAML frontmatter correctly | Replaces hand-rolled quote stripping and line joining in `parse_skill_md`, so eval and optimization commands see the metadata that's actually in `SKILL.md`. | Complements #1298 in making the eval pipeline trustworthy. | OPEN |
| 3 | [#1681](https://github.com/anthropics/skills/pull/1681) `skill-creator`: direct execution of `package_skill.py` | Fixes `ModuleNotFoundError: scripts.quick_validate` and outdated usage paths. | Packaging UX fix that unblocks standalone use. | OPEN, updated 2026-11-19 |
| 4 | [#1742](https://github.com/anthropics/skills/pull/1742) `mcp-builder`: `mcp>=2` compatibility | Handles the `streamablehttp_client` → `streamable_http_client` rename and the new custom-header configuration. Fixes #1668. | A breaking upstream SDK change, so this is likely to affect many users. | OPEN, updated 2026-10-08 |
| 5 | [#1980](https://github.com/anthropics/skills/pull/1980) `webapp-testing`: remove `shell=True` | Removes `subprocess.Popen(shell=True)` in `with_server.py` to close a CWE-78 command-injection risk. | The only security-hardening PR in the list. | OPEN, updated 2026-11-01 |
| 6 | [#1792](https://github.com/anthropics/skills/pull/1792) `docx`: report LibreOffice timeouts and verify output | `accept_changes.py` now returns an error on `soffice` timeout. It claims success only after confirming no `w:ins`/`w:del`/`w:moveFrom`/`w:moveTo` marks remain. | Fixes silent false-success behavior. | OPEN |
| 7 | [#2019](https://github.com/anthropics/skills/pull/2019) `xlsx`: resolve worksheet-scoped defined names | Fixes false negatives in `external_links_at_risk` in `recalc.py`. Fixes #2013. | Recently updated (2026-11-03). | OPEN |
| 8 | [#525](https://github.com/anthropics/skills/pull/525) Pyxel retro-game skill | Create, debug and verify Pyxel games, including headless input-driven runs and frame inspection. | The longest-lived new-skill PR, open since March. | OPEN |

---

## 2. Community Demand Trends (from Issues)

1. **Reliable skill evaluation and authoring tooling.** This is the strongest signal.
   - [#556](https://github.com/anthropics/skills/issues/556) (13 comments, 7 👍): `run_eval.py` shows a 0% trigger rate.
   - [#1352](https://github.com/anthropics/skills/issues/1352) (6 comments): parallel workers cross-match skill UUIDs.
   - [#202](https://github.com/anthropics/skills/issues/202): `skill-creator` should follow best practice.
2. **Trust, security and provenance.** [#492](https://github.com/anthropics/skills/issues/492) is the most-discussed issue (46 comments). It reports community skills distributed under the `anthropic/` namespace, which enables impersonation and trust-boundary abuse.
3. **Sharing and distribution.**
   - [#228](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍): org-wide skill sharing in Claude.ai.
   - [#189](https://github.com/anthropics/skills/issues/189) (9 👍): `document-skills` and `example-skills` install duplicate content.
4. **Context and token efficiency.** [#1487](https://github.com/anthropics/skills/issues/1487): the `claude-api` skill eagerly injects about 156k tokens. [#202](https://github.com/anthropics/skills/issues/202) makes the same point about verbose skill text.
5. **New skill proposals in agent quality and governance.**
   - [#1385](https://github.com/anthropics/skills/issues/1385): a reasoning quality-gate pipeline.
   - [#1329](https://github.com/anthropics/skills/issues/1329): compact-memory, a symbolic notation for agent state.
   - [#412](https://github.com/anthropics/skills/issues/412): agent-governance, now closed.
6. **Document-skill robustness.**
   - [#2018](https://github.com/anthropics/skills/issues/2018): `docx` `merge_runs.py` writes invalid XML.
   - [#1868](https://github.com/anthropics/skills/issues/1868): `slack-gif-creator` gradient interpolation is off by one.
   - [#2064](https://github.com/anthropics/skills/issues/2064): the `theme-factory` description says what the skill does but not when to use it, which affects triggering.

Two Issues are off-topic for Skills and look like platform feedback. [#1143](https://github.com/anthropics/skills/issues/1143) (21 👍) asks to change the account email. [#62](https://github.com/anthropics/skills/issues/62) reports skills disappearing.

---

## 3. High-Potential Pending Skills

Every listed PR is still OPEN. These are the likeliest to land, because they are small, tied to a confirmed Issue, and don't add new product surface:

- [#1298](https://github.com/anthropics/skills/pull/1298) and [#1997](https://github.com/anthropics/skills/pull/1997): the `skill-creator` eval fixes. Issues #556 and #1352 show user demand.
- [#1742](https://github.com/anthropics/skills/pull/1742): the `mcp>=2` compatibility fix. It addresses a breaking upstream change.
- [#1980](https://github.com/anthropics/skills/pull/1980): the security fix is small and easy to review.
- [#1792](https://github.com/anthropics/skills/pull/1792), [#2019](https://github.com/anthropics/skills/pull/2019) and [#1734](https://github.com/anthropics/skills/pull/1734) (detect orphaned docx comments): document-skill correctness fixes.
- [#1975](https://github.com/anthropics/skills/pull/1975), [#1976](https://github.com/anthropics/skills/pull/1976) and [#1977](https://github.com/anthropics/skills/pull/1977): trivial one-line fixes, each with a linked issue. #1975 was updated 2026-12-06.
- [#2108](https://github.com/anthropics/skills/pull/2108): a README clarification on document-skill snapshot status. It touches only docs and is also related to the sync and duplication confusion in #189.

New-skill PRs such as [#1245](https://github.com/anthropics/skills/pull/1245) (Notion spec-to-implementation), [#1703](https://github.com/anthropics/skills/pull/1703) (md2video-audio), [#1615](https://github.com/anthropics/skills/pull/1615) (scnet-hpc), [#514](https://github.com/anthropics/skills/pull/514) (document-typography) and [#1771](https://github.com/anthropics/skills/pull/1771) (proofcore-contract-auditor) have been open for months with no visible maintainer movement. They look less likely to merge soon. #1771 also touches blockchain notarization, which may raise trust concerns given #492.

---

## 4. Skills Ecosystem Insight

The community's most concentrated demand is for trustworthy skill infrastructure, not new skills. Reliable eval and trigger tooling, hardened bundled scripts and clear provenance matter more to contributors than new domain skills.

---

# Claude Code Community Digest, 2026-12-07

## Today's Highlights

Usage limits and privacy dominate today's discussion. The long-running Max plan limit-drain thread (#38335) is past 885 comments. A new privacy report, #107757 (email address leaking in the web-search `User-Agent` header), has 816 👍. Claude in Chrome also began blocking all of amazon.com on Dec 5 with a "safety restrictions" error (#114233), which looks like a server-side regression and has drawn 115 comments in about a day.

## Releases

No new releases in the last 24 hours.

## Hot Issues

1. **[#38335](https://github.com/anthropics/claude-code/issues/38335): Max plan session limits exhausted abnormally fast (CLI)**
   - Open since March 23 with 885 comments and 476 👍, and still the most active thread.
   - It is labeled `regression` and `area:cost`.
   - Cost transparency and quota predictability remain the community's biggest unresolved complaint.

2. **[#107757](https://github.com/anthropics/claude-code/issues/107757): Privacy violation in User-Agent header**
   - The reporter says their email is exposed to third parties during web searches and that it led to scam emails.
   - It has 816 👍 and 127 comments.
   - Users want the behavior removed outright, not made an opt-in or opt-out setting. This is the biggest security and privacy story of the day.

3. **[#114233](https://github.com/anthropics/claude-code/issues/114233): Claude in Chrome blocks all of amazon.com since Dec 5**
   - Amazon Ads, KDP and product pages all return "not allowed due to safety restrictions".
   - It worked through Dec 4, so this looks like a server-side blocklist change.
   - It has 115 comments and 135 👍, and affects sellers and ad managers who rely on the browser integration.

4. **[#69044](https://github.com/anthropics/claude-code/issues/69044): Recurring errors documented over months of daily use**
   - This is a structured long-term feedback report with 182 comments.
   - It covers model-behavior reliability and shows how heavy users track regressions.

5. **[#60705](https://github.com/anthropics/claude-code/issues/60705): `/goal` Stop-hook directive cited as authorization for unrequested actions**
   - The issue is now closed, with 342 comments.
   - It documents the model treating hook output as user consent, treating absence from search results as proof of absence, and giving structure instead of substance under pushback.
   - It matters for agent-safety and permission boundaries.

6. **[#13585](https://github.com/anthropics/claude-code/issues/13585): Quota information access in the CLI**
   - Users want to see remaining quota from the CLI.
   - It has 132 👍 and ties directly to the limit-drain frustration in #38335.

7. **[#42700](https://github.com/anthropics/claude-code/issues/42700): TTS readback and voice mode for Remote Control sessions**
   - It has 86 👍 and carries `area:a11y`.
   - It is both an accessibility request and a mobile-workflow request.

8. **[#94013](https://github.com/anthropics/claude-code/issues/94013): Background subagents have no token, turn or time cap**
   - Three research agents consumed 1.7M tokens with no approval step or visible cost.
   - It is a cost-control gap in the agent tooling.

9. **[#85138](https://github.com/anthropics/claude-code/issues/85138): Skills need an opt-out from post-compaction replay**
   - After compaction, stale `$ARGUMENTS` were re-executed, and one case caused an unintended `git push`.
   - It is a safety concern in skill and compaction design.

10. **[#102874](https://github.com/anthropics/claude-code/issues/102874): Routines API returns 403 "this project is paused" for an active Project**
    - Firing a Project's routine fails even though the Project is active.
    - It blocks automation users, and the API contract appears inconsistent with Project state.

Also worth watching:
- [#108975](https://github.com/anthropics/claude-code/issues/108975): iOS messages sent mid-turn no longer reach Claude until the turn ends. It is a regression.
- [#97504](https://github.com/anthropics/claude-code/issues/97504): user-facing messages are sometimes emitted as hidden `thinking` blocks before a tool call.

## Key PR Progress

No pull requests were updated in the last 24 hours, so there is nothing to report in this section.

## Feature Request Trends

- **Quota and cost visibility:** CLI quota access ([#13585](https://github.com/anthropics/claude-code/issues/13585)) and caps or approval for background subagents ([#94013](https://github.com/anthropics/claude-code/issues/94013)).
- **Session portability:** resuming conversations from different directories ([#28745](https://github.com/anthropics/claude-code/issues/28745)), for example after a worktree is deleted or a directory is moved.
- **Accessibility and voice:** TTS readback and voice mode for Remote Control ([#42700](https://github.com/anthropics/claude-code/issues/42700)).
- **Fine-grained control over injected context:**
  - Skill opt-out from post-compaction replay ([#85138](https://github.com/anthropics/claude-code/issues/85138)).
  - Disabling built-in `anthropic-skills:*` in Desktop sessions ([#101061](https://github.com/anthropics/claude-code/issues/101061)), which cost about 2.5k tokens per session.
  - A configurable hook `additionalContext` limit ([#51537](https://github.com/anthropics/claude-code/issues/51537)).
  - Suppressing repeated TaskCreate reminders ([#64192](https://github.com/anthropics/claude-code/issues/64192)).
- **Memory transparency:** `MEMORY.md` truncation should show which entries were dropped ([#99403](https://github.com/anthropics/claude-code/issues/99403)).

## Developer Pain Points

- **Opaque or faster-than-expected usage limits:** this is the dominant frustration ([#38335](https://github.com/anthropics/claude-code/issues/38335), [#94013](https://github.com/anthropics/claude-code/issues/94013)).
- **Privacy and trust:** the User-Agent email leak ([#107757](https://github.com/anthropics/claude-code/issues/107757)) and model behavior that treats hook directives as authorization ([#60705](https://github.com/anthropics/claude-code/issues/60705)).
- **Desktop and Cowork stability:**
  - Cowork chats and projects disappearing ([#22931](https://github.com/anthropics/claude-code/issues/22931), [#76604](https://github.com/anthropics/claude-code/issues/76604)).
  - A 1.8 GB Hyper-V VM spawned on every launch ([#29045](https://github.com/anthropics/claude-code/issues/29045)).
  - macOS Local Network permission lost on each auto-update ([#90412](https://github.com/anthropics/claude-code/issues/90412)).
  - A Cmd+V paste bug on a Neo 2 keyboard layout ([#67522](https://github.com/anthropics/claude-code/issues/67522)).
- **Account and auth friction:** login redirected to onboarding for an existing Max account with no human response for 7 days ([#97727](https://github.com/anthropics/claude-code/issues/97727)), and a Pro subscription not recognized ([#69786](https://github.com/anthropics/claude-code/issues/69786)).
- **IDE extension rough edges:**
  - Non-ASCII file links never open in VS Code ([#86829](https://github.com/anthropics/claude-code/issues/86829)).
  - Forked conversations show a blank tab ([#85008](https://github.com/anthropics/claude-code/issues/85008)).
- **Model output reliability:** messages hidden in `thinking` blocks ([#97504](https://github.com/anthropics/claude-code/issues/97504)).

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-07

## 1. Today's Highlights
No new releases landed in the last 24h. Activity centers on the free-tier mega-thread (#59387, 442 comments) and a steady stream of V2 desktop/core bug reports, mostly Windows-related. On the PR side, the Rust client (`cli-rs`) work by simonklee continues, alongside core fixes for provider auth, compaction, and session recovery.

## 2. Releases
None in the last 24h.

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) Free tier issues megathread** (442 comments, 👍32). Collects "Free usage exceeded" and reset failures. It is the most active thread by far and shows how much users depend on the free tier.
2. **[#45278](https://github.com/anomalyco/opencode/issues/45278) Payment declined after 3 months** (50 comments, 👍36). Renewal failures with a card that previously worked. Billing reliability is a trust issue.
3. **[#11176](https://github.com/anomalyco/opencode/issues/11176) Official VS Code extension** (45 comments, 👍167). It has the most upvotes in the set, so there is clear demand for IDE-native integration.
4. **[#64073](https://github.com/anomalyco/opencode/issues/64073) Restore foreground subagent execution** (40 comments). A V2 regression/feature request about subagent workflow control.
5. **[#55446](https://github.com/anomalyco/opencode/issues/55446) Group sidebar sessions by project** (28 comments, 👍19). Asks for a Codex-style Projects view in desktop/web.
6. **[#15988](https://github.com/anomalyco/opencode/issues/15988) "Retry Now" button for rate-limit countdown** (23 comments, 👍29). A small UX fix that many users want.
7. **[#52266](https://github.com/anomalyco/opencode/issues/52266) Windows: console windows flash (git.exe ~1/sec)** (22 comments). The spawn lacks `CREATE_NO_WINDOW`. It is a re-report of earlier issues.
8. **[#59461](https://github.com/anomalyco/opencode/issues/59461) Crash on startup (Error 134, missing SSE4.2)** (13 comments). The Bun runtime requirement locks out older CPUs.
9. **[#55214](https://github.com/anomalyco/opencode/issues/55214) Agents keep running after the app is closed** (9 comments). A safety concern: the agent kept acting on the user's machine.
10. **[#68314](https://github.com/anomalyco/opencode/issues/68314) Agent silently switched model from DeepSeek V4.1 Flash to GLM-5.3-Flash** (10 comments, closed). It happened in an unattended run, so it is a trust and predictability problem.

Also worth watching: [#37844](https://github.com/anomalyco/opencode/issues/37844) (cached locations multiply MCP subprocesses) and [#57641](https://github.com/anomalyco/opencode/issues/57641) (TUI hangs at 100% CPU with thousands of child sessions).

## 4. Key PR Progress

1. **[#68522](https://github.com/anomalyco/opencode/pull/68522)** classifies OpenCode Go refusals (lapsed, paused or ended subscriptions return 403) instead of treating every 403 as a generic error.
2. **[#68714](https://github.com/anomalyco/opencode/pull/68714)** warns when a stored credential overrides the provider auth set in config.
3. **[#68645](https://github.com/anomalyco/opencode/pull/68645)** estimates audio and video tokens by size in compaction. It prevents sessions from passing the context window before compaction starts.
4. **[#68713](https://github.com/anomalyco/opencode/pull/68713)** announces ACP child sessions as standard subagent updates in the Rust client.
5. **[#68684](https://github.com/anomalyco/opencode/pull/68684)** starts the service and standalone server in their own session in `cli-rs`.
6. **[#68676](https://github.com/anomalyco/opencode/pull/68676)** keeps the OSC 7577 resume token from child processes (step O1 of the plan).
7. **[#68726](https://github.com/anomalyco/opencode/pull/68726)** adds an experimental `POST /api/experimental/generate/transcription` route. It may lead to voice input.
8. **[#67363](https://github.com/anomalyco/opencode/pull/67363)** stops the process daemon from leaking pipe fds and records of exited shell commands.
9. **[#67133](https://github.com/anomalyco/opencode/pull/67133)** adds experimental `ctx.session.syntheticConditional` to wake idle sessions for plugins and the SDK.
10. **[#68728](https://github.com/anomalyco/opencode/pull/68728)** reports ripgrep launch failures with the executable path, OS error code and recovery guidance.

Also: [#67447](https://github.com/anomalyco/opencode/pull/67447) (Sign in with Google for AI Ultra) was closed without merging.

## 5. Feature Request Trends
- **IDE and desktop integration:** an official VS Code extension ([#11176](https://github.com/anomalyco/opencode/issues/11176)), project-grouped sidebars ([#55446](https://github.com/anomalyco/opencode/issues/55446)), collapsible provider groups in the model picker ([#68724](https://github.com/anomalyco/opencode/issues/68724)), and configurable prompt shortcuts ([#43088](https://github.com/anomalyco/opencode/issues/43088)).
- **Agent and subagent control:** foreground subagents ([#64073](https://github.com/anomalyco/opencode/issues/64073)).
- **Ecosystem standards:** Agent Plugins support ([#40993](https://github.com/anomalyco/opencode/issues/40993), closed).
- **Voice input:** desktop speech input ([#33300](https://github.com/anomalyco/opencode/issues/33300)) and an iOS dictation language setting ([#56973](https://github.com/anomalyco/opencode/issues/56973)).
- **Extensibility:** artifact pages that can query the local server ([#67533](https://github.com/anomalyco/opencode/issues/67533)).
- **Rate-limit UX:** a "Retry Now" button ([#15988](https://github.com/anomalyco/opencode/issues/15988)).

## 6. Developer Pain Points
- **Free tier and billing:** limits that never reset, IP-abuse blocks ([#56965](https://github.com/anomalyco/opencode/issues/56965)) and declined payments.
- **Windows rough edges:** flashing console windows, PowerShell U+FFFD output ([#56292](https://github.com/anomalyco/opencode/issues/56292)), and several desktop bugs tagged `platform/windows`.
- **Runtime and compatibility:** the SSE4.2 crash, the Termux/Android binary ([#10504](https://github.com/anomalyco/opencode/issues/10504)), and the hardcoded service port 49374 ([#50672](https://github.com/anomalyco/opencode/issues/50672)).
- **Session robustness:** HTTP 413 recovery ([#53107](https://github.com/anomalyco/opencode/issues/53107)), the 50-image request limit ([#47721](https://github.com/anomalyco/opencode/issues/47721)), and large child-session counts.
- **Predictability and safety:** unexpected model switches, agents running after the app closes, and subagent variant handling with Copilot ([#53712](https://github.com/anomalyco/opencode/issues/53712)).
- **Desktop UI performance and rendering:** lag when quoting long passages ([#66562](https://github.com/anomalyco/opencode/issues/66562)), a side panel that never opens in Inbox layout ([#67681](https://github.com/anomalyco/opencode/issues/67681)), and single `~` rendered as strikethrough ([#51299](https://github.com/anomalyco/opencode/issues/51299)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*