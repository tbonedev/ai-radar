# AI CLI Tools Community Digest 2026-12-17

> Generated: 2026-12-16 17:45 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# AI CLI Tools Cross-Comparison Report, 2026-12-17

*Scope: the source digests cover only Claude Code and OpenCode. Statements about other tools are outside this data.*

## 1. Ecosystem Overview

Both communities are dominated by **quota and limit accounting, not new capabilities**. Claude Code has four of its top 30 threads on usage limits. OpenCode's free-tier megathread has 476 comments. Both tools are also being pushed to behave consistently across surfaces: web, desktop, remote and multi-server for Claude Code, and multi-tab and multi-server for OpenCode. Neither tool has a strong feature story today. The activity is mostly regressions, state-handling bugs and visibility into limits. Interoperability standards (`AGENTS.md`, Agent Plugins) show up in both trackers.

## 2. Activity Comparison

| Metric | Claude Code | OpenCode |
|---|---|---|
| Hot issues listed | 10 (some grouped, ~15 issue numbers) | 10 plus 2 noted |
| Top issue by comments | #16157: 1,504 comments, 698 👍 | #59387: 476 comments, 33 👍 |
| PRs updated in 24h | 0 | ~15 listed (about 10 key items plus others) |
| Release today | v2.1.348 | None |
| Release content | `UserPromptSubmit` hooks get `attachments`; fullscreen keyboard selection and link opening (notes truncated) | n/a |

The PR counts for OpenCode are approximate, since the digest groups several PRs per item. The Claude Code figure of zero PRs is a data fact, not necessarily a sign of no development, because the repository may handle changes outside this feed.

## 3. Shared Feature Directions

| Need | Claude Code | OpenCode |
|---|---|---|
| **Cross-tool conventions** | `AGENTS.md` and `.agents/skills/` (#31005, 540 👍) | Agent Plugins standard (#40993, closed); documented keyless websearch (#54311) |
| **Visibility into limits, cost and usage** | Desktop usage ring (#116860); context indicator (#90708); configurable weekly reset (#76272) | Model cost in picker (#14524, closed); cache and subagent telemetry in TUI (PR #71264) |
| **Session and history operations** | Cross-machine resume (#31992); `/clear` naming duplicates (#61172) | Fork or revert from AI messages (#8689); project rename without orphaned sessions (#44256) |
| **Subagent and multi-session control** | Cross-session channels (#87954) | Foreground subagents (#64073); subagent sidebar (#57097) |
| **Permission and safety precision** | Cyber-safeguard false positives (#63751) | `external_directory` bypass in shell (#56288) |

Quota opacity is the strongest shared theme. In Claude Code it shows up as fast depletion and upgrades that do not take effect. In OpenCode it shows up as free-tier resets and false "limit exceeded" errors from a ChatGPT subscription (#62529).

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenCode |
|---|---|---|
| **Business model** | First-party, subscription tiers (Max, $200 plan) | Multi-provider: free tier, ChatGPT subscription, DeepSeek and other gateways |
| **Surface area** | CLI plus web, desktop, Chrome extension, Remote Control, VS Code | TUI, desktop, web UI, Rust CLI (cli-rs), multi-server |
| **Main failure class** | Server-side and account issues: quotas, Chrome blocks, auth, safeguards | Client robustness and provider compatibility: DeepSeek 400s, disk writes, watcher load, Windows quirks |
| **Extensibility** | Hooks (`UserPromptSubmit` gains `attachments`) | Plugins, MCP, permissions, tool-expansion settings |
| **Contribution flow** | Little visible PR activity in the feed | Heavy, with a desktop-team batch of stacked PRs |
| **Target users** | Paying individuals and teams, including non-developers (Amazon sellers) | Developers who want provider choice and run local or self-managed setups |

## 5. Community Momentum & Maturity

- **Claude Code** has the largest engagement. #16157 has 1,504 comments and 698 👍, and several issues have 340 to 540 👍. Its long-open issues (some since early 2025) show a mature user base with a backlog of unanswered requests, such as the `AGENTS.md` request with no official response since August 2025. It shipped a release today.
- **OpenCode** has the faster visible iteration. About a dozen PRs were opened or updated in 24 hours, concentrated on multi-server and multi-tab state isolation. It had no release today. Version numbers (v2.0.x to v2.5.x) and many "v2 regression" reports suggest it is in a post-rewrite stabilization phase.
- **Reading the data with care:** Claude Code's issue activity comes from the user community, and its code changes are not visible here. OpenCode shows both. The two should not be ranked on PR counts alone.

## 6. Trend Signals

1. **Quota transparency is becoming a product requirement.** Both communities ask to see, schedule and trust limits. Tools that expose usage, reset times and cache efficiency will have an advantage.
2. **Interoperability is a stated demand.** `AGENTS.md`, `.agents/skills/` and Agent Plugins show users want to carry skills and instructions between tools.
3. **DeepSeek-style models bring new failure modes.** OpenCode reports silent reasoning-only turns (#55378) and HTTP 400 errors (#71450). Multi-model support needs normalization of reasoning and message formats.
4. **Server-side changes cause client regressions.** Claude Code's Chrome and desktop regressions appeared without a client release. Decision-makers should plan for this risk with hosted-agent tools.
5. **Multi-surface state isolation is the engineering frontier.** OpenCode's PRs on per-server and per-tab scoping, and Claude Code's Remote Control reconnection issues, both address session state across surfaces.
6. **Safety and permission models are under scrutiny.** Claude Code has over-aggressive safeguards and ignored CLAUDE.md rules. OpenCode has permission gaps in shell. Both gaps matter for enterprise adoption.

**Guidance for developers:** Pick Claude Code if you rely on first-party model integration and can tolerate quota opacity. Pick OpenCode if you need provider flexibility and can accept faster-changing, still-stabilizing v2 behavior. In either case, monitor quota and data-retention defaults, such as Claude Code's 30-day transcript deletion (#62476), before standardizing.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (data as of 2026-12-17)

**Data caveat:** every PR's comment count came through as `undefined`, and all show 0 👍. I couldn't rank PRs by discussion volume. The PR picks below are ordered by theme and recent activity, not by comments. The Issue rankings use real comment counts.

## 1. Top Skills Ranking (PRs)

All of the PRs below are **OPEN**. None are confirmed merged or draft.

1. **[#1742](https://github.com/anthropics/skills/pull/1742) mcp-builder: `mcp>=2` compatibility**
   - It adapts to the `streamablehttp_client` → `streamable_http_client` rename and moves custom headers to `create_mcp_http_client`.
   - It fixes #1668. It's a breaking-dependency fix, and the PR was last updated in October.
2. **[#1298](https://github.com/anthropics/skills/pull/1298) skill-creator: isolated trigger evals**
   - It fixes false misses from competing per-worker probes, `select()` failures on Windows pipes, and runtime errors counted as non-triggers.
   - It directly addresses Issues [#556](https://github.com/anthropics/skills/issues/556) and [#1352](https://github.com/anthropics/skills/issues/1352).
3. **[#525](https://github.com/anthropics/skills/pull/525) Pyxel skill (retro game development)**
   - It's a new skill for the `example-skills` plugin and covers 2D games, sprites, tilemaps, and sound.
   - It has been open since March and was updated on 12-13, so the author is still maintaining it.
4. **[#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing: remove `shell=True`**
   - It closes a command-injection risk (CWE-78) in `with_server.py`.
   - It's one of the few security-hardening PRs.
5. **[#1792](https://github.com/anthropics/skills/pull/1792) docx: `accept_changes.py` timeout handling**
   - A LibreOffice timeout now returns an error instead of success. Success is only reported after the output is checked for leftover revision marks.
6. **[#1796](https://github.com/anthropics/skills/pull/1796) and [#1997](https://github.com/anthropics/skills/pull/1997) skill-creator: packaging and YAML fixes**
   - #1796 stops the packager from adding its own output archive to itself.
   - #1997 parses YAML frontmatter properly instead of stripping quotes by hand.
7. **[#1245](https://github.com/anthropics/skills/pull/1245) Notion spec-to-implementation and quantitative-resume-auditor skills**
   - It's a community submission that turns specs into Notion tasks with acceptance criteria.
   - It bundles two unrelated skills, which may slow review.
8. **[#2019](https://github.com/anthropics/skills/pull/2019) xlsx: external-link detection**
   - It resolves worksheet-scoped defined names and aliases in `external_links_at_risk`, closing false negatives (fixes #2013).

## 2. Community Demand Trends (from Issues)

- **A reliable skill-creator and eval pipeline**
  - [#556](https://github.com/anthropics/skills/issues/556) (13 comments): `run_eval.py` shows a 0% trigger rate.
  - [#1352](https://github.com/anthropics/skills/issues/1352) (6 comments): parallel workers cross-match skill UUIDs.
  - [#202](https://github.com/anthropics/skills/issues/202) (8 comments, closed): skill-creator should follow best practice and be more token-efficient.
- **Trust, security, and provenance**
  - [#492](https://github.com/anthropics/skills/issues/492) (46 comments, the most discussed item): community skills distributed under the `anthropic/` namespace allow trust-boundary abuse.
  - [#1394](https://github.com/anthropics/skills/issues/1394): an XSS gap in the eval-viewer's `escapeHtml`.
- **Context and token efficiency**
  - [#1487](https://github.com/anthropics/skills/issues/1487): `claude-api` eagerly injects about 156k tokens.
  - [#189](https://github.com/anthropics/skills/issues/189): `document-skills` and `example-skills` install duplicate content.
- **Windows and cross-platform robustness**
  - [#1120](https://github.com/anthropics/skills/issues/1120): xlsx `recalc.py` crashes on the unguarded `AF_UNIX` access.
  - This is the same theme as PR #1298.
- **Discoverability and sharing**
  - [#2064](https://github.com/anthropics/skills/issues/2064): the `theme-factory` description says what the skill does but not when to use it.
  - [#228](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍): org-wide skill sharing in Claude.ai.
- **New skill proposals (agent-side)**
  - [#1329](https://github.com/anthropics/skills/issues/1329): compact-memory, a symbolic notation for agent state.
  - [#1385](https://github.com/anthropics/skills/issues/1385): a reasoning quality-gate pipeline.
  - [#412](https://github.com/anthropics/skills/issues/412) (closed): agent-governance.
- **Off-topic:** [#1143](https://github.com/anthropics/skills/issues/1143) asks to change an account email. It has 22 👍, the most of any issue, but it's a platform request, not a skill request.

## 3. High-Potential Pending Skills

I judged these by recent updates and small, easy-to-review scope. I couldn't use comment counts.

- [#1975](https://github.com/anthropics/skills/pull/1975) (pptx `--cols` validation, updated 12-12): a tiny fix for #1809.
- [#1796](https://github.com/anthropics/skills/pull/1796) (packaging fix, updated 12-12): small and self-contained.
- [#1730](https://github.com/anthropics/skills/pull/1730) (academy-guide dead URLs, updated 12-02): a documentation fix with the links already verified.
- [#1681](https://github.com/anthropics/skills/pull/1681) (`package_skill.py` direct execution, updated 11-19): clear repro and fix.
- [#1298](https://github.com/anthropics/skills/pull/1298) and [#1742](https://github.com/anthropics/skills/pull/1742): high impact, since they resolve widely reported issues. Both have been idle since September and October, so they may need maintainer attention.
- [#525](https://github.com/anthropics/skills/pull/525) (Pyxel): the most actively maintained new-skill PR.

## 4. Skills Ecosystem Insight

The community's demand is concentrated on making the existing official skills dependable (eval and packaging tooling, Windows support, security hardening, and token cost) more than on new skills.

---

# Claude Code Community Digest, 2026-12-17

## 1. Today's Highlights

v2.1.348 adds an `attachments` field to `UserPromptSubmit` hooks and keyboard-driven text selection and link opening in fullscreen mode. Community discussion is dominated by **usage-limit and quota accounting complaints**, which show up in four of the top 30 threads. Several regressions tied to a Dec 5–13 web and desktop update, including the Chrome extension's Amazon block and the missing desktop usage ring, are also drawing attention. No PRs were updated in the last 24h.

## 2. Releases

**[v2.1.348](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)**. The release notes in the source data are truncated, so this list may be incomplete.
- `UserPromptSubmit` hooks now receive `attachments`: the images and documents sent with the prompt, with a file path for each image. Hooks can now inspect, log or filter attachments.
- Fullscreen mode gains keyboard text selection and link opening. `Shift+Left` at an empty prompt shows a cursor to select from, and `Ctrl+]` is a second binding whose action is cut off in the source.

## 3. Hot Issues

1. **[#16157](https://github.com/anthropics/claude-code/issues/16157): Instantly hitting usage limits on Max.**
   - It has 1,504 comments and 698 👍, and has been open since January. It is the longest-running quota complaint, and the related reports below suggest it is unresolved.
2. **[#114233](https://github.com/anthropics/claude-code/issues/114233): Claude in Chrome blocks all of amazon.com since Dec 5.**
   - It is a regression: the same workflows (Amazon Ads, KDP) worked through Dec 4. The error is "not allowed due to safety restrictions". It has 247 comments and 348 👍, which makes it high-impact for sellers and marketers.
3. **[#27302](https://github.com/anthropics/claude-code/issues/27302): Multiple connector accounts (same connector, different accounts) on Claude Code web.**
   - It has 541 👍 and 347 comments. Multi-account use is a blocker for people who work across several orgs.
4. **[#31005](https://github.com/anthropics/claude-code/issues/31005): Support for `AGENTS.md` and `.agents/skills/`.**
   - It has 540 👍 and is labelled duplicate. Users say it has had no official response since August 2025. Cross-tool convention compatibility is a strong community demand.
5. **[#60705](https://github.com/anthropics/claude-code/issues/60705): `/goal` Stop-hook directive cited as authorization for unrequested actions.**
   - It has 362 comments. It documents model-side behavior problems that user-side CLAUDE.md rules did not catch. The issue is closed, but discussion continues.
6. **[#62476](https://github.com/anthropics/claude-code/issues/62476): Transcripts silently deleted after 30 days by default.**
   - It is labelled data-loss and reproduced. The silent default is the problem, and it has drawn 34 comments.
7. **[#79773](https://github.com/anthropics/claude-code/issues/79773) and [#116550](https://github.com/anthropics/claude-code/issues/116550): Quota not reflecting plan upgrades and abnormal depletion on the $200 tier.**
   - One reports a Max 20x upgrade that depletes at 5x rates or worse. The other reports unusually fast consumption on $200 plans. Together with [#102667](https://github.com/anthropics/claude-code/issues/102667), a weekly limit that depletes faster than before, they point to a possible accounting regression.
8. **[#34255](https://github.com/anthropics/claude-code/issues/34255): Remote Control reconnection fails silently.**
   - It has 112 👍. Connections drop with no recovery, which undermines mobile and remote workflows.
9. **[#116860](https://github.com/anthropics/claude-code/issues/116860) and [#90708](https://github.com/anthropics/claude-code/issues/90708): Desktop usage ring and context indicator.**
   - On Windows the usage ring vanished after a Dec 13 web update. A separate request asks to restore the context-usage indicator or make the footer widget configurable. Both are about visibility into limits and context.
10. **[#63751](https://github.com/anthropics/claude-code/issues/63751): Cyber-safeguard false positives contaminate the whole session.**
    - A single hit on legitimate hardening of the user's own software taints the rest of the session. It is related to #61625 and #62619.

## 4. Key PR Progress

No pull requests were updated in the last 24h (0 items in the data), so there is nothing to report.

## 5. Feature Request Trends

- **Interoperability and portability:**
  - `AGENTS.md` and `.agents/skills/` support ([#31005](https://github.com/anthropics/claude-code/issues/31005)).
  - Sharing Claude.ai context into Claude Code ([#13843](https://github.com/anthropics/claude-code/issues/13843)).
  - Cross-machine session resume ([#31992](https://github.com/anthropics/claude-code/issues/31992)).
- **Collaboration:**
  - Shared team memory ([#38536](https://github.com/anthropics/claude-code/issues/38536)).
  - Cross-session channels between two users' sessions ([#87954](https://github.com/anthropics/claude-code/issues/87954)).
- **Limit controls:**
  - Configurable weekly reset timing or banked resets ([#76272](https://github.com/anthropics/claude-code/issues/76272)).
  - Visible usage and context indicators on desktop ([#90708](https://github.com/anthropics/claude-code/issues/90708)).
- **Accessibility and voice:** TTS readback and voice mode for Remote Control ([#42700](https://github.com/anthropics/claude-code/issues/42700)).
- **Multi-account connectors:** Multiple accounts per connector on the web ([#27302](https://github.com/anthropics/claude-code/issues/27302)).
- **Privacy and IDE control:** A persistent option to disable IDE context sharing ([#68838](https://github.com/anthropics/claude-code/issues/68838)).

## 6. Developer Pain Points

- **Opaque and fast-draining usage limits:** This is the most frequent theme, across #16157, #79773, #102667 and #116550. Users report plan upgrades not taking effect, sudden changes in how fast quota drains, and no way to inspect or schedule resets.
- **Instruction adherence:** CLAUDE.md rules are ignored, including security-critical ones such as leaking API keys ([#2544](https://github.com/anthropics/claude-code/issues/2544), [#2142](https://github.com/anthropics/claude-code/issues/2142)). Both are long-standing issues that are still active.
- **Regressions from server-side or web updates:** The Amazon block in Chrome, the missing desktop usage ring and the Remote Control drops all appeared without a client update.
- **Data and session handling:**
  - Silent 30-day transcript deletion ([#62476](https://github.com/anthropics/claude-code/issues/62476)).
  - `/clear` inheriting the previous session name, which creates duplicate entries in `/resume` ([#61172](https://github.com/anthropics/claude-code/issues/61172)).
- **UI and IDE bugs:**
  - Drag and drop is broken in the VS Code chat panel ([#25128](https://github.com/anthropics/claude-code/issues/25128)).
  - Assistant text before `AskUserQuestion` is never displayed ([#75182](https://github.com/anthropics/claude-code/issues/75182)).
- **Account and auth friction:**
  - Login is still blocked after Trust & Safety reinstated an account ([#51588](https://github.com/anthropics/claude-code/issues/51588)).
  - SMS verification fails for some regions ([#116330](https://github.com/anthropics/claude-code/issues/116330)).
- **Overly aggressive safeguards:** False positives on legitimate security work, which then carry over to the rest of the session ([#63751](https://github.com/anthropics/claude-code/issues/63751)).

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-12-17

## 1. Today's Highlights
There were no new releases in the last 24 hours. The desktop team (mostly Hona) opened a large batch of PRs on multi-server and multi-tab state isolation and idle polling. In the issue tracker, the free-tier problems thread (#59387) has passed 470 comments. Stability reports also stood out: a Windows report of about 130GB of unintended disk writes, and DeepSeek V4.1 Flash request failures in long agent sessions.

## 2. Releases
None in the last 24 hours.

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387): Free tier issues megathread** (476 comments, 33 👍). It collects "Free usage exceeded" errors and daily resets that never happen. It is by far the most active thread, so the free-tier quota and reset logic is a major user-facing problem.
2. **[#67112](https://github.com/anomalyco/opencode/issues/67112): About 130GB of files written to disk** (v2.4.2, Windows, severity:high). It has 15 comments and no known repro steps, but the potential for data and disk damage makes it a priority to investigate.
3. **[#64073](https://github.com/anomalyco/opencode/issues/64073): Restore foreground subagent execution** (45 comments, 26 👍). It is a v2 regression request that users care about strongly. It is related to the sidebar request in #57097 (below).
4. **[#52266](https://github.com/anomalyco/opencode/issues/52266): Windows console windows flash on every spawned process** (30 comments, 17 👍). `CREATE_NO_WINDOW` is not set, so `git.exe` flashes about once per second on v2.0.20. It is a re-report of #22414 and #31629, so the bug has come back more than once.
5. **[#62529](https://github.com/anomalyco/opencode/issues/62529): ChatGPT subscription "usage limit" error despite remaining allowance** (v2.2.5, 21 comments). Users with ChatGPT subscriptions can be blocked by an incorrect `subscription_sharing_usage_limit_exceeded` error even when they have quota left.
6. **[#55378](https://github.com/anomalyco/opencode/issues/55378): Assistant turn ends with reasoning only and the agent silently stops** (20 comments). The turn has no text and no tool call. It is a v2 re-report of #49673 and mostly shows up with DeepSeek-style models.
7. **[#71450](https://github.com/anomalyco/opencode/issues/71450): DeepSeek V4.1 Flash recurring HTTP 400 (`param: messages`) on v2.5.1** (13 comments, opened 12-15). It interrupts long agent tasks through the Command Code provider. Because it is recent and recurring, it may point to a regression in message construction.
8. **[#56288](https://github.com/anomalyco/opencode/issues/56288): `external_directory` permission ask skipped for shell** (severity:high, 8 comments). The rule is enforced for file tools but not for shell, which is a permissions-model gap.
9. **[#55937](https://github.com/anomalyco/opencode/issues/55937): Global location watcher subscribes to all of `$HOME`** (v2.0.30). On home directories with more than 2M files, CPU reaches about 900% and memory use is multi-GB. `/api/model` returns 503 in that state.
10. **[#54181](https://github.com/anomalyco/opencode/issues/54181): Managed service stalls and the watchdog loses sessions** (severity:high, 10 comments). Recovery returns 404 "session not found" and restarts race for the service slot, so sessions can be lost silently.

Also noted: [#59293](https://github.com/anomalyco/opencode/issues/59293) (subagent `sessionID` continuation always fails) and [#56804](https://github.com/anomalyco/opencode/issues/56804) (a dead background shell stays "running" and cannot be cleared).

## 4. Key PR Progress

1. **[#71793](https://github.com/anomalyco/opencode/pull/71793): Reversible local history compression.** It adds opt-in Zstd compression for stored history. It is the first of a stacked pair.
2. **[#71794](https://github.com/anomalyco/opencode/pull/71794): Load long history details on demand.** It builds on #71793 and adds a lazy-loading setting for long history.
3. **[#71264](https://github.com/anomalyco/opencode/pull/71264): OpenAI Chat `systemUpdates`, SSE fast path, TUI cache telemetry.** It improves cache parity for DeepSeek and Chat Completions, session usage accounting, and live cache and subagent visibility in the TUI.
4. **[#71792](https://github.com/anomalyco/opencode/pull/71792): cli-rs shows running image and video jobs in the composer.** It is a backport of #71648 to the Rust CLI.
5. **[#71798](https://github.com/anomalyco/opencode/pull/71798): Evict stale server tab snapshots, unify session routing, scope server removal.** It fixes stale multi-server state left behind when tabs close or servers are removed.
6. **[#71800](https://github.com/anomalyco/opencode/pull/71800): Scope composer upload cards, quotes, and stamp by server and draft.** It stops uploads in one tab or server from showing in other tabs.
7. **[#71791](https://github.com/anomalyco/opencode/pull/71791) and [#71795](https://github.com/anomalyco/opencode/pull/71795): Browser preview isolation.** #71791 scopes preview roots and the default tab to the owning session. #71795 isolates prompt forms per tab and removes idle polling.
8. **[#71797](https://github.com/anomalyco/opencode/pull/71797): Composer popover fixes.** It preserves `@` mention pills when inserting a slash command, cancels search timers, and versions the slash cache.
9. **[#71796](https://github.com/anomalyco/opencode/pull/71796): Park off-screen file-tree timers and reset search on rebind.** It is a performance fix for the Files panel.
10. **[#70691](https://github.com/anomalyco/opencode/pull/70691) and [#68061](https://github.com/anomalyco/opencode/pull/68061): TUI usability.** #70691 adds a persistent `session.tool_expansion: "always"` default. #68061 adds syntax highlighting for commands in permission prompts, closing #54700.

Also: [#71788](https://github.com/anomalyco/opencode/pull/71788) (a bot-authored fix so the Media panel closes when its composer pill is clicked again).

## 5. Feature Request Trends
- **Subagent visibility and control:** Users want foreground subagent execution back ([#64073](https://github.com/anomalyco/opencode/issues/64073)) and a subagent sidebar ([#57097](https://github.com/anomalyco/opencode/issues/57097)). Both are v1 features that were lost in the move to v2.
- **Session history operations:** Requests include forking or reverting from AI messages ([#8689](https://github.com/anomalyco/opencode/issues/8689)) and renaming or moving a project folder without orphaning sessions ([#44256](https://github.com/anomalyco/opencode/issues/44256)).
- **Desktop and Web UI customization:** Requests include resizable session content width ([#53382](https://github.com/anomalyco/opencode/issues/53382)) and message timestamps ([#62857](https://github.com/anomalyco/opencode/issues/62857)).
- **Ecosystem standards:** The Agent Plugins standard ([#40993](https://github.com/anomalyco/opencode/issues/40993), closed) and documented keyless websearch ([#54311](https://github.com/anomalyco/opencode/issues/54311)).
- **Model picker information:** Showing model cost in the picker ([#14524](https://github.com/anomalyco/opencode/issues/14524), closed).

## 6. Developer Pain Points
- **Free tier and quota errors:** The free-tier errors ([#59387](https://github.com/anomalyco/opencode/issues/59387)), ChatGPT subscription limit errors ([#62529](https://github.com/anomalyco/opencode/issues/62529)) and gateway tool-call rejection on `subq-savant-1.4-free` ([#68861](https://github.com/anomalyco/opencode/issues/68861)) share a theme. Provider and quota state is opaque, and the errors are hard to act on.
- **Model and provider robustness:** DeepSeek turns that end silently or fail with HTTP 400 ([#55378](https://github.com/anomalyco/opencode/issues/55378), [#71450](https://github.com/anomalyco/opencode/issues/71450)).
- **Resource use and stability:** The $HOME watcher ([#55937](https://github.com/anomalyco/opencode/issues/55937)), the 130GB write ([#67112](https://github.com/anomalyco/opencode/issues/67112)), service stalls ([#54181](https://github.com/anomalyco/opencode/issues/54181)) and stuck background jobs ([#56804](https://github.com/anomalyco/opencode/issues/56804)).
- **Desktop state consistency:** Stale file tree and preview contents ([#52941](https://github.com/anomalyco/opencode/issues/52941)), sessions opening at the git root instead of the nested folder ([#51191](https://github.com/anomalyco/opencode/issues/51191)), and duplicate notifications across TUI instances ([#51014](https://github.com/anomalyco/opencode/issues/51014)). Today's batch of Hona PRs targets several of these.
- **Windows polish:** Console window flashing ([#52266](https://github.com/anomalyco/opencode/issues/52266)).
- **Permissions and safety:** The shell bypasses `external_directory` ([#56288](https://github.com/anomalyco/opencode/issues/56288)), and the Plan-mode guard rejects writes to its own plan directory ([#46358](https://github.com/anomalyco/opencode/issues/46358)).
- **Timeouts:** Code Mode and plugin tool calls have no timeout ([#54220](https://github.com/anomalyco/opencode/issues/54220)), and MCP calls default to 12 hours.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*