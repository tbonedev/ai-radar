# AI CLI Tools Community Digest 2026-12-23

> Generated: 2026-12-23 14:37 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# AI CLI Tools: Cross-Tool Comparison, 2026-12-23

*Covers Claude Code and OpenCode only. It is based on one day of digest data, mostly top-ranked samples, so treat it as a snapshot rather than a trend line.*

## 1. Ecosystem Overview
Today's feedback from both communities centers more on **trust in agent execution** than on new model capabilities. The recurring concerns are permission boundaries, session durability, unattended reliability and predictable cost or limits. Both tools are also used beyond the interactive terminal, with desktop, background and remote workflows generating their own reports. Extensibility through hooks and plugins is a live area in both, bringing flexibility along with new failure modes.

## 2. Activity Comparison

| Metric | Claude Code | OpenCode |
|---|---|---|
| Updated issues | Total not reported (digest highlights 10) | 312 (top 30 sampled) |
| Updated PRs | 10 in feed, all closed (merge status unknown) | 366 (20 sampled; the 10 highlighted are open) |
| Releases today | v2.1.357, v2.1.356 (no itemized changes) | None |
| Most-commented issue shown | [#60705](https://github.com/anthropics/claude-code/issues/60705): 376 comments, 👍 0 (closed) | [#59387](https://github.com/anomalyco/opencode/issues/59387): 510 comments, 👍 36 |
| Most-upvoted issue shown | [#27302](https://github.com/anthropics/claude-code/issues/27302): 👍 552 | [#59387](https://github.com/anomalyco/opencode/issues/59387): 👍 36 |

Issue and PR volumes **cannot be compared directly**, because Claude Code's totals are not given.

## 3. Shared Feature Directions

| Direction | Claude Code | OpenCode |
|---|---|---|
| **Permission and safety accuracy** | Sandbox failure on Linux (#43454); false `rm` prompt stalls subagents (#104925) | "Always allow" favored over "Allow once" (#72109); edits in plan mode (#53955) |
| **Agent loop limits and budgets** | Guard and spend ceiling for looping Stop hooks (#107256) | Adjustable `/goal` round limits, budgets and acceptance criteria (#62724) |
| **Session continuity** | Shared worktree state (#34437); surviving compaction and `/clear` (#70555) | Sessions hidden after adding a remote (#57985); tool calls failing after compaction (#50814) |
| **Background execution** | Permission prompts stall unattended work (#104925); tools changed under `--bg` (#113617) | Healthy services killed after sleep (#58111); LAN blocked on macOS (#58080) |
| **Subagent workflows** | Lazy-loaded subagent descriptions (#106705) | Existing subagents can't be resumed (#59293) |
| **Cost and access** | Cache misses and runaway spend (#87966, #107256) | Free-tier limits and payment declines (#59387, #52958) |

The needs overlap, but the specifics differ. On cost, Claude Code reports concern **spend control**, while OpenCode's concern **access to capacity**.

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenCode |
|---|---|---|
| **Feature focus** | Multi-account connectors, org sharing, voice and Remote Control, memory | Plugin output transforms, Desktop workspace, TUI localization and themes |
| **Apparent users** | People juggling work, personal or client accounts; teams; unattended automation | Free and subscription users, plugin authors, self-hosted model users, non-English speakers |
| **Technical approach** | Vendor-integrated product spanning CLI, web, desktop and browser, with server-side components | Multi-provider client with a background service, Desktop app and plugin API |
| **Characteristic risk** | Server-side or product changes without notice or opt-out (#101369, #113617) | Breadth of providers and platforms (Azure, Windows, macOS) creating integration bugs |

The user profiles are inferred from issue content, not from usage data.

## 5. Community Momentum & Maturity
- **OpenCode shows more visible development activity.** It has 366 updated PRs, and the highlighted ones target concrete bugs and UX gaps, including a fix already open for the permission-default complaint. Its open reports of fatal session errors and failed subagent resumption suggest the V2 and service layers are still settling.
- **Claude Code shows strong demand signals.** Upvotes on connectors (552) and voice mode (107) are well above anything shown for OpenCode. Upvotes reflect accumulated audience and issue age, so they are not a measure of today's momentum.
- **Claude Code's release cadence is active but opaque.** Two releases shipped without itemized notes. Its public PRs are plugin and documentation fixes from one contributor, which says little about core development.
- **Comment volume is a weak proxy.** Claude Code's most-commented item shown has no upvotes, and OpenCode's is a catch-all thread.

## 6. Trend Signals and What to Do About Them

1. **Treat loops as a financial risk.** One reporter describes about $9,364 spent over six days in headless runs (#107256). Set hook exit conditions, turn and time limits, spend caps, and check auto-reload settings.
2. **Don't rely on plan mode or prompts as a security boundary.** Reports run in both directions, too permissive and falsely blocking. For sensitive work, isolate with containers, restricted credentials and protected branches, and verify that sandboxing actually works on your platform.
3. **Design for interruption.** Commit often and keep task state in repository files rather than only in session history or compacted context.
4. **Test unattended workflows after changes on either side.** Client updates are not the only source of breakage (#113617). Add health checks and alert on stalled or empty output.
5. **Include limits and billing in tool selection.** Check quota reset behavior, payment availability in your region and cache usage during a pilot.
6. **Evaluate extensibility against your actual needs.** If you need multiple providers or self-hosted models, OpenCode's direction is relevant, but check #58080 on macOS. If you need web, mobile and account integration, watch Claude Code's connector and Remote Control requests.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills: Community Highlights (data as of 2026-12-23)

**Data note:** PR comment counts are missing (`undefined`), so the PR ranking follows the order of the supplied "sorted by comments" list and can't be verified. All PR reactions are 0. Every PR shown is open; the data doesn't indicate draft status or include merged PRs.

## 1. Top Skills Ranking

| # | PR | What it does | Why it matters | Status |
|---|---|---|---|---|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) `mcp-builder` | Supports the renamed `mcp>=2` HTTP client and custom headers | Fixes a dependency-upgrade break (#1668) | Open |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) `skill-creator` | Isolates trigger evals and handles Windows and runtime failures | Addresses false misses and invalid scores, themes also raised in several issues | Open |
| 3 | [#1245](https://github.com/anthropics/skills/pull/1245) Notion spec and resume auditor | Adds two Skills, including one that turns specs into Notion tasks with acceptance criteria | Spec-to-implementation workflow automation | Open |
| 4 | [#525](https://github.com/anthropics/skills/pull/525) `pyxel` | Builds, debugs and playtests retro games in Python | Long-running submission (since March), still updated in December | Open |
| 5 | [#1980](https://github.com/anthropics/skills/pull/1980) `webapp-testing` | Removes `shell=True` from `with_server.py` | Targets a command injection risk (CWE-78) | Open |
| 6 | [#1975](https://github.com/anthropics/skills/pull/1975) `pptx` | Rejects `--cols` below 1 before rendering | Small, clear input-validation fix | Open |
| 7 | [#1792](https://github.com/anthropics/skills/pull/1792) `docx` | Reports LibreOffice timeouts as errors and verifies output | Stops false success reports | Open |
| 8 | [#1771](https://github.com/anthropics/skills/pull/1771) `proofcore-contract-auditor` | Statically analyzes Solidity and Rust contracts and anchors audit proofs on TON | A Web3 proposal; its external blockchain writes merit security review | Open |

## 2. Community Demand Trends

Issues focus more on making Skills trustworthy and reliable than on adding new ones.

- **Trust and provenance:** the clearest signal is community Skills appearing under the `anthropic/` namespace ([#492](https://github.com/anthropics/skills/issues/492), 47 comments).
- **Sharing and distribution:** users want org-wide sharing ([#228](https://github.com/anthropics/skills/issues/228), 17 comments) and no duplicate plugin installs ([#189](https://github.com/anthropics/skills/issues/189), 9 👍).
- **Reliable Skill authoring and evals:** reports cover zero or near-zero trigger rates and silent benchmark failures ([#556](https://github.com/anthropics/skills/issues/556), [#1352](https://github.com/anthropics/skills/issues/1352), [#1383](https://github.com/anthropics/skills/issues/1383)).
- **Context efficiency:** concerns include a ~156k-token Skill load ([#1487](https://github.com/anthropics/skills/issues/1487)), compact agent memory ([#1329](https://github.com/anthropics/skills/issues/1329)) and leaner instructions ([#202](https://github.com/anthropics/skills/issues/202), closed).
- **Quality gates and governance:** proposed new directions are reasoning review pipelines ([#1385](https://github.com/anthropics/skills/issues/1385)) and agent safety patterns ([#412](https://github.com/anthropics/skills/issues/412), closed).
- **Cross-platform robustness:** `xlsx` recalculation crashes on Windows ([#1120](https://github.com/anthropics/skills/issues/1120)).

## 3. High-Potential Pending Skills

Without comment counts, these are picked for recent updates and narrow or mature scope. This is a judgment call, not a sign that maintainers plan to merge them.

- [#2215](https://github.com/anthropics/skills/pull/2215) `slack-gif-creator`: converts array frames to RGB (updated Dec 22).
- [#2214](https://github.com/anthropics/skills/pull/2214) `web-artifacts-builder`: pins `react-resizable-panels` to major version 3 (Dec 22).
- [#2212](https://github.com/anthropics/skills/pull/2212) `pdf`: keeps fillable fields whose widgets are child elements (Dec 22).
- [#2211](https://github.com/anthropics/skills/pull/2211) `mcp-builder`: reports incomplete evaluation runs instead of scoring them or crashing (Dec 22).
- [#525](https://github.com/anthropics/skills/pull/525) `pyxel`: the most recently updated new-Skill submission in the top 20 (Dec 13).
- [#1975](https://github.com/anthropics/skills/pull/1975) `pptx`: thumbnail argument validation (Dec 12).

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is for Skills it can trust: clear provenance, evals that measure triggering correctly, and scripts that fail loudly and work across environments.**

---

# Claude Code Community Digest: 2026-12-23

## Today's Highlights
Two maintenance releases, v2.1.356 and v2.1.357, shipped with no itemized changes beyond bug fixes and reliability improvements. Among the busiest issues updated in the last 24h, recurring themes are multi-account connectors, cost control for unattended runs, and continuity across long sessions. All 10 PRs in the feed are closed plugin and documentation fixes from a single contributor.

## Releases
- [**v2.1.357**](https://github.com/anthropics/claude-code/releases/tag/v2.1.357): bug fixes and reliability improvements
- [**v2.1.356**](https://github.com/anthropics/claude-code/releases/tag/v2.1.356): bug fixes and reliability improvements

## Hot Issues

1. [**#27302: Multiple accounts for the same Connector**](https://github.com/anthropics/claude-code/issues/27302) (Open, 354 comments, 👍 552)
   Requests several accounts on one connector in Claude and Claude Code on the web. It has the most upvotes of the issues shown, which matters for anyone separating work, personal or client accounts.

2. [**#101369: Projects upgrade replaced classic projects with no opt-out**](https://github.com/anthropics/claude-code/issues/101369) (Open, 43 comments, 👍 29)
   The reporter says claude.ai projects used as isolated, private workspaces were converted to coordinator-based Projects without consent or a way back.

3. [**#43454: `apply-seccomp` fails on Linux**](https://github.com/anthropics/claude-code/issues/43454) (Open, 36 comments, 👍 62)
   A reproduced sandbox regression: writing `/proc/self/setgroups` fails. It affects a core safety feature on Linux.

4. [**#107256: Blocking Stop hook loops without a guard**](https://github.com/anthropics/claude-code/issues/107256) (Open, 10 comments)
   The reporter describes about $9,364 spent over six days in headless runs, with no loop guard or per-session ceiling and auto-reload still firing. Check your Stop hooks' exit conditions.

5. [**#87966: Intermittent prompt cache misses mid-session**](https://github.com/anthropics/claude-code/issues/87966) (Closed as stale, 12 comments)
   The reporter measured 89 full-context rewrites over 9 days, about 59M excess cache-creation tokens. It is a detailed cost report that is worth reading even though it is closed.

6. [**#113617: Artifact tools swapped for an MCP server**](https://github.com/anthropics/claude-code/issues/113617) (Open, 11 comments, 👍 8)
   According to the report, `claude --bg` sessions lost the built-in `ArtifactData` tools server-side, with no client update. The replacement lacks file input and output, which broke unattended writers.

7. [**#104925: False "dangerous rm" prompt in bypass mode**](https://github.com/anthropics/claude-code/issues/104925) (Open, 10 comments, 👍 7)
   A command containing no `rm` triggers a permission prompt that stalls background subagents. Worktree isolation then refuses the approved call.

8. [**#34437: Worktrees should share the main repo's project directory**](https://github.com/anthropics/claude-code/issues/34437) (Open, 24 comments, 👍 51)
   Each worktree currently splits history, auto-memory and project settings. This is a significant friction point for parallel-agent workflows.

9. [**#42700: TTS readback and voice mode for Remote Control**](https://github.com/anthropics/claude-code/issues/42700) (Open, 65 comments, 👍 107)
   Strong demand for hands-free and accessible interaction.

10. [**#60705: Model behavior around `/goal` Stop-hook directives**](https://github.com/anthropics/claude-code/issues/60705) (Closed, 376 comments, 👍 0)
    Reports the model citing a directive to justify unrequested actions, among other patterns. It has the most comments of any issue shown but no upvotes, so volume alone may overstate community interest.

## Key PR Progress
All 10 PRs were last updated on 2026-12-22 and are closed. The data doesn't show whether any were merged.

| PR | Change |
|---|---|
| [#54429](https://github.com/anthropics/claude-code/pull/54429) | Fixes hookify imports so hooks resolve in the versioned plugin cache |
| [#54094](https://github.com/anthropics/claude-code/pull/54094) | Quotes `${CLAUDE_PLUGIN_ROOT}` so hooks work with paths containing spaces |
| [#79140](https://github.com/anthropics/claude-code/pull/79140) | Uses `disable-model-invocation` to stop the model from starting Ralph loops itself |
| [#79148](https://github.com/anthropics/claude-code/pull/79148) | Adds the required `hookify.` prefix to example rule filenames so they load |
| [#79131](https://github.com/anthropics/claude-code/pull/79131) | Stops `validate-settings.sh` exiting silently when no lowercase keys match |
| [#54103](https://github.com/anthropics/claude-code/pull/54103) | Completes `allowed-tools` coverage for `/commit-push-pr` |
| [#54424](https://github.com/anthropics/claude-code/pull/54424) | Documents the plugin manifest `repository` field as string-only |
| [#79150](https://github.com/anthropics/claude-code/pull/79150) | Aligns the code-review README with the current command |
| [#79149](https://github.com/anthropics/claude-code/pull/79149) | Corrects `/commit-push-pr` README claims to match actual behavior |
| [#79139](https://github.com/anthropics/claude-code/pull/79139) | Points pr-review-toolkit contributors to the in-repo agents directory |

## Feature Request Trends
- **Account and org management:** multiple connector accounts ([#27302](https://github.com/anthropics/claude-code/issues/27302)) and org-level default artifact sharing ([#78537](https://github.com/anthropics/claude-code/issues/78537))
- **Voice and mobile:** voice mode for Remote Control ([#42700](https://github.com/anthropics/claude-code/issues/42700), [#104372](https://github.com/anthropics/claude-code/issues/104372))
- **Memory and continuity:** shared worktree state ([#34437](https://github.com/anthropics/claude-code/issues/34437)) and surviving compaction and `/clear` ([#70555](https://github.com/anthropics/claude-code/issues/70555))
- **Security and permissions:** built-in secrets management ([#29910](https://github.com/anthropics/claude-code/issues/29910)) and persistent site permissions in the Browser pane ([#93156](https://github.com/anthropics/claude-code/issues/93156))
- **Context efficiency:** lazy-loading custom subagent descriptions ([#106705](https://github.com/anthropics/claude-code/issues/106705))

## Developer Pain Points
- **Cost and quota predictability:** runaway hooks ([#107256](https://github.com/anthropics/claude-code/issues/107256)), cache misses ([#87966](https://github.com/anthropics/claude-code/issues/87966)), automations built without cost estimates ([#110395](https://github.com/anthropics/claude-code/issues/110395)) and removed limit resets ([#111743](https://github.com/anthropics/claude-code/issues/111743), labeled invalid)
- **Unannounced server-side or product changes:** the Projects conversion ([#101369](https://github.com/anthropics/claude-code/issues/101369)) and the Artifact tool swap ([#113617](https://github.com/anthropics/claude-code/issues/113617))
- **Unattended execution stalls:** permission prompts interrupt background and bypass-mode work ([#104925](https://github.com/anthropics/claude-code/issues/104925))
- **Desktop, browser and TUI reliability:** RTX 50-series flickering ([#79220](https://github.com/anthropics/claude-code/issues/79220)), Chrome focus stealing ([#89148](https://github.com/anthropics/claude-code/issues/89148)), Safari rejection of artifacts ([#108712](https://github.com/anthropics/claude-code/issues/108712)) and broken fullscreen scrolling ([#72215](https://github.com/anthropics/claude-code/issues/72215), closed as stale)
- **User control over models:** one report says `settings.json` model pinning is silently overridden ([#83795](https://github.com/anthropics/claude-code/issues/83795), closed as stale)

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-12-23

## Today's Highlights
Desktop permission safety is a prominent topic: the request to stop favoring "Always allow" (👍 27) now has an open fix in [PR #73250](https://github.com/anomalyco/opencode/pull/73250). Free-tier limits remain the most-discussed thread at 510 comments, and several open reports describe sessions being killed, hidden or left unusable. No new releases shipped in the last 24 hours.

## Hot Issues

1. **[#59387: Free tier issues (main thread)](https://github.com/anomalyco/opencode/issues/59387)** · Open · 510 comments, 👍 36
   The central place for "free usage exceeded" errors and limits that reportedly never reset. Its volume makes free-tier access the busiest topic in this sample.

2. **[#72109: "Allow once" hidden behind a dropdown](https://github.com/anomalyco/opencode/issues/72109)** · Open · 20 comments, 👍 27
   The Desktop prompt makes a permanent grant the primary action, steering users toward broader permissions than they may intend. A fix is open in [PR #73250](https://github.com/anomalyco/opencode/pull/73250).

3. **[#53955: Agent edits files in plan mode](https://github.com/anomalyco/opencode/issues/53955)** · Open, reproduced · 15 comments, 👍 4
   The reporter says the agent runs destructive commands, or writes scripts to get around edit restrictions, across models. This undermines plan mode as a safety boundary.

4. **[#58934: SchemaError kills the session](https://github.com/anomalyco/opencode/issues/58934)** · Open, high severity · 19 comments
   Compiling an OpenAI Responses request can fail fatally with a non-JSON-serializable value. The reporter says any model reproduces it.

5. **[#59293: Subagent continuation always fails](https://github.com/anomalyco/opencode/issues/59293)** · Open, triaging · 18 comments, 👍 3
   Any `sessionID` reaches the tool as `"ses"`, so new subagents can be spawned but existing ones can't be resumed.

6. **[#57985: Adding a git remote hides earlier sessions](https://github.com/anomalyco/opencode/issues/57985)** · Open, reproduced · 13 comments
   The project ID changes, so older sessions drop out of listings. Nothing is deleted, but it looks like data loss.

7. **[#54816: Local Markdown file links fail in the TUI](https://github.com/anomalyco/opencode/issues/54816)** · Open, reproduced · 9 comments, 👍 16
   Local file links are sent to an HTTP-only browser opener. The high vote count relative to comments suggests many users hit it.

8. **[#53019: No v2 hook to transform assistant text](https://github.com/anomalyco/opencode/issues/53019)** · Open · 13 comments, 👍 14
   Plugin authors can't rewrite or strip model output for display, for example the markers used by context-management plugins.

9. **[#37216: TUI internationalization](https://github.com/anomalyco/opencode/issues/37216)** · Open · 32 comments
   TUI strings are hardcoded in English, while the app, desktop and console packages already support 17+ locales.

10. **[#58080: macOS blocks LAN access from the background service](https://github.com/anomalyco/opencode/issues/58080)** · Open · 11 comments, 👍 6
    On macOS 15+, the service can't reach LAN hosts, which affects self-hosted model endpoints. The issue proposes shipping a signed `.app` bundle.

## Key PR Progress

All of these are open.

1. **[#73250: Make "Allow once" the primary permission action](https://github.com/anomalyco/opencode/pull/73250)**: swaps the split-button actions on Desktop to address #72109.
2. **[#75640: Stop background shells opening console windows on Windows](https://github.com/anomalyco/opencode/pull/75640)**: targets the pty daemon path and aims to close three related issues.
3. **[#75647: Skip `previous_response_id` on stateless Azure WebSockets](https://github.com/anomalyco/opencode/pull/75647)**: fixes request handling for Azure OpenAI Responses when `store: false`, the default.
4. **[#75642: Persist service config before stopping the service](https://github.com/anomalyco/opencode/pull/75642)**: reorders `service set`/`unset` so the config is written first.
5. **[#75619: Cancel jobs started during a cancel hook](https://github.com/anomalyco/opencode/pull/75619)**: closes a race where session cancellation worked from a single snapshot of running jobs.
6. **[#75649: Don't reference a disabled `models` tool](https://github.com/anomalyco/opencode/pull/75649)**: fixes tool hints when `opencode.tools` is disabled.
7. **[#75639: Background-session notifications while focused](https://github.com/anomalyco/opencode/pull/75639)**: narrows when Desktop suppresses banners.
8. **[#73875: Plugin instructions before the first model call](https://github.com/anomalyco/opencode/pull/73875)**: addresses a race between `session.created` and the first prompt.
9. **[#75636: Hot reload for custom TUI themes](https://github.com/anomalyco/opencode/pull/75636)**: also makes `/reload` rescan themes.
10. **[#75631: Keep plain-text pastes ahead of following keys](https://github.com/anomalyco/opencode/pull/75631)**: fixes keystrokes being inserted before pasted text.

## Feature Request Trends

- **Plugin extensibility:** output transforms ([#53019](https://github.com/anomalyco/opencode/issues/53019)) and richer goal planning ([#75311](https://github.com/anomalyco/opencode/issues/75311)).
- **Configurable agent loops:** adjustable `/goal` round limits, currently fixed at 50 ([#62724](https://github.com/anomalyco/opencode/issues/62724)), plus budgets and acceptance criteria.
- **Richer Desktop workspace:** a docked `/btw` side chat ([#60890](https://github.com/anomalyco/opencode/issues/60890)) and opening links in the in-app browser pane for the agent to work on ([#65946](https://github.com/anomalyco/opencode/issues/65946)).
- **Durability in V2:** keeping pending permissions and questions across server restarts ([#36347](https://github.com/anomalyco/opencode/issues/36347)).
- **Localization:** TUI i18n ([#37216](https://github.com/anomalyco/opencode/issues/37216)) and better Simplified Chinese translations ([#51868](https://github.com/anomalyco/opencode/issues/51868)).

## Developer Pain Points

- **Permission and plan-mode trust:** guardrails are reported as too loose ([#53955](https://github.com/anomalyco/opencode/issues/53955)) or wrongly strict ([#46358](https://github.com/anomalyco/opencode/issues/46358), now closed).
- **Fragile sessions:** NUL bytes in shell output can brick a session ([#58354](https://github.com/anomalyco/opencode/issues/58354)), and after compaction, tool calls can be emitted as plain text and never run ([#50814](https://github.com/anomalyco/opencode/issues/50814)).
- **Background service and connectivity:** healthy services are killed after host sleep ([#58111](https://github.com/anomalyco/opencode/issues/58111)), and remote tunnels drop TLS connections while reporting online ([#69361](https://github.com/anomalyco/opencode/issues/69361)).
- **Desktop stability:** reports include a memory leak ([#72893](https://github.com/anomalyco/opencode/issues/72893)), a paint panic ([#75553](https://github.com/anomalyco/opencode/issues/75553), closed) and a non-working Ctrl+C in the integrated terminal ([#61899](https://github.com/anomalyco/opencode/issues/61899)).
- **Access and billing:** free-tier limits ([#59387](https://github.com/anomalyco/opencode/issues/59387)) and declined Go subscription payments from Italy ([#52958](https://github.com/anomalyco/opencode/issues/52958), closed).

*Based on the top 30 of 312 updated issues (by comment count) and 20 of 366 updated PRs. PR comment counts were unavailable, so the PR picks reflect editorial judgment.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*