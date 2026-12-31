# AI CLI Tools Community Digest 2026-12-31

> Generated: 2026-12-31 15:01 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# AI CLI Tools: Cross-Tool Comparison, 2026-12-31

*Scope: Claude Code and OpenCode only. Figures come from the two community digests, and user-reported cost and behavior claims are not independently verified.*

## 1. Ecosystem Overview
In both communities, much of the discussion concerns operating agents reliably: usage limits, permissions, session recovery and desktop stability. Trust is a shared concern, with Claude Code reports focusing on what the model claims and does, and OpenCode reports on what the tool permits and reverts. The two differ in today's visible development activity: OpenCode shipped a preview release and has several notable PRs, while Claude Code had no release and two PR updates. One day of data cannot establish a longer-term trend.

## 2. Activity Comparison

| Metric | Claude Code | OpenCode |
|---|---|---|
| **Issues updated** | 500 items in the source set (top 30 analyzed; may be a fetch cap) | Total not reported (top 30 analyzed) |
| **PRs updated** | 2, both open | Total not reported (10 highlighted: 9 open, 1 closed) |
| **Release** | None | `opencode-native` 0.1.0-preview.11 (Rust client) |
| **Busiest issue shown** | [#60705](https://github.com/anthropics/claude-code/issues/60705): 392 comments (closed) | [#59387](https://github.com/anomalyco/opencode/issues/59387): 546 comments (open) |
| **Most-upvoted issue shown** | [#27302](https://github.com/anthropics/claude-code/issues/27302): 👍 565 | [#1302](https://github.com/anomalyco/opencode/issues/1302): 👍 58 (closed) |

Comment and reaction counts are cumulative, so they do not measure today's activity.

## 3. Shared Feature Directions

| Direction | Claude Code | OpenCode |
|---|---|---|
| **Usage limits and access** | Subagent cache expiry, faster limit burn, idle MCP token overhead | Free-tier limits not resetting, declined subscription payments |
| **Action safety** | Actions taken without a request, with `/goal` cited as authorization | "Always allow" as the primary button, a shell scanner gap, revert discarding other sessions' changes |
| **Subagent visibility and control** | Agent and tool-use IDs in Bash, premature "complete" status | Child-session observability and recovery, dropped child permission requests |
| **Session resilience** | Session handoff, lost Remote Control, stale skill content after compaction | Reconnect state, sessions bricked by rejected images |
| **MCP** | Context cost of unused integrations | Failed remote servers never retried, cold-start race |
| **Desktop quality** | Windows UI lag, focus-stealing prompts, editable Markdown preview | Memory growth, resizable and split layouts, monochrome Markdown |

**Urgent safety item:** OpenCode [#66771](https://github.com/anomalyco/opencode/issues/66771) reports that nested-shell quoting on Windows can turn a `cmd /c` command into a recursive delete of the drive root without the permission scanner catching it. It is still open.

## 4. Differentiation Analysis

The target-user and approach descriptions below are partly inferred from the issue mix.

| Dimension | Claude Code | OpenCode |
|---|---|---|
| **Current focus** | Cost predictability, model reliability, multi-surface continuity | Extensibility, resilience, client polish |
| **Likely users** | Subscribers running long or delegated work across web, desktop and mobile, including teams | Users who want provider choice, plugins and control over the client |
| **Technical approach** | Integrated vendor stack: Anthropic models, connectors, Projects, Remote Control | Open-source client/server with multiple providers, plugin APIs and ACP support; now adding a Rust client |
| **Distinct requests** | Multiple connector accounts, PTY support, shared task workspaces | Model fallback and routing hooks, Termux/Android, voice input, screen-reader support |

The main trade-off is integration against flexibility. Claude Code's reports often concern behavior users cannot inspect or configure, such as limit accounting. Many OpenCode requests and reports concern the breadth it supports: providers, plugins, platforms and clients.

## 5. Community Momentum & Maturity

- **Engagement scale:** Claude Code shows much stronger reaction counts (👍 565 against 58). OpenCode has the single busiest thread, though it aggregates many free-tier reports.
- **Visible iteration:** OpenCode is ahead today, with a preview release and PRs covering reconnects, plugins, redaction and ACP. Claude Code's low public PR count is a weak measure of its development pace, since work may happen outside the public repository.
- **Maturity signals:** Both have open reliability and performance problems. Claude Code has substantive reports closed as `stale`, so closure does not confirm a fix.
- **Readiness:** Treat `opencode-native` as experimental. The notes describe it as a preview, and its macOS and Windows caveats were cut off in the source.

## 6. Trend Signals

| Signal | What developers should do |
|---|---|
| **Consumption is hard to predict** | Track token and cache use yourself. Check subagent cache lifetime (5 minutes, against 1 hour for the main session in Claude Code) before designing workflows with pauses. |
| **Completion claims need verification** | Require evidence such as test output, diffs or exit codes, particularly for audit and research work. |
| **Permission prompts are not a complete safety boundary** | Run agents in sandboxes or containers, limit persistent "allow" grants, and commit or isolate work before reverting. |
| **Long-running agents strain session state** | Keep handoff notes outside the session, and check background tasks directly instead of trusting completion notifications. |
| **Integrations carry ongoing costs** | Enable only the MCP servers you need, and plan for reconnects after sleep or network loss. |
| **Resilience is becoming a selection criterion** | Evaluate fallback, resume and recovery behavior alongside model quality. |

**Bottom line:** Consider Claude Code if an integrated, multi-surface Anthropic workflow matters most, and budget for usage monitoring. Consider OpenCode if provider choice and extensibility matter most, and review its permission settings and open Windows safety issue first.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (data as of 2026-12-31)

> **Data caveat:** PR comment counts are `undefined` and the listed PRs show 0 👍. The PR ranking follows the source's "sorted by comments" order, which I can't verify, and there are no comment threads to summarize. Issue counts are available.

## 1. Top Skills Ranking

All eight are **open**; none is marked merged or draft.

| # | PR | Skill and function | What's at stake | Last update |
|---|----|----|----|----|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) | **mcp-builder**: supports `mcp>=2` HTTP client and custom headers | A renamed function and changed header setup break compatibility | 10-08 |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) | **skill-creator**: isolates trigger evals, handles Windows and runtime failures | False misses and invalid scores can mislead skill optimization | 09-16 |
| 3 | [#1245](https://github.com/anthropics/skills/pull/1245) | **notion-spec-to-implementation** and **quantitative-resume-auditor** (new) | Turns specs into Notion tasks; the PR also bundles a resume auditor | 10-15 |
| 4 | [#525](https://github.com/anthropics/skills/pull/525) | **pyxel** (new): builds, debugs and playtests retro Python games | Long-running proposal (since March), still maintained | 12-13 |
| 5 | [#2215](https://github.com/anthropics/skills/pull/2215) | **slack-gif-creator**: converts array frames to RGB | Fixes crashes on RGBA or greyscale input | 12-30 |
| 6 | [#2214](https://github.com/anthropics/skills/pull/2214) | **web-artifacts-builder**: pins `react-resizable-panels` to v3 | v4 renamed exports the vendored component uses | 12-31 |
| 7 | [#2212](https://github.com/anthropics/skills/pull/2212) | **pdf**: keeps fillable fields whose widgets are `/Kids` children | Text and choice fields were silently skipped | 12-30 |
| 8 | [#2211](https://github.com/anthropics/skills/pull/2211) | **mcp-builder**: reports incomplete evaluation runs | Incomplete runs were scored or caused crashes | 12-30 |

## 2. Community Demand Trends

| Direction | Evidence |
|---|---|
| **Trust and provenance** | [#492](https://github.com/anthropics/skills/issues/492): community skills under the `anthropic/` namespace can pass as official (48 comments, the most of any issue shown) |
| **Team distribution** | [#228](https://github.com/anthropics/skills/issues/228): org-wide skill sharing (17 comments, 8 👍) |
| **Reliable skill evaluation** | [#556](https://github.com/anthropics/skills/issues/556): 0% trigger rate (13 comments); [#1352](https://github.com/anthropics/skills/issues/1352): parallel workers cause false negatives; [#1383](https://github.com/anthropics/skills/issues/1383): benchmark and Windows failures |
| **Context efficiency** | [#1487](https://github.com/anthropics/skills/issues/1487): `claude-api` injects about 156k tokens; [#1329](https://github.com/anthropics/skills/issues/1329): compact agent memory; [#189](https://github.com/anthropics/skills/issues/189): duplicate plugin skills (9 👍) |
| **Quality gates and governance** | [#1385](https://github.com/anthropics/skills/issues/1385): reasoning quality pipeline; [#412](https://github.com/anthropics/skills/issues/412): agent safety patterns (closed) |
| **Clear triggering and cross-platform support** | [#2064](https://github.com/anthropics/skills/issues/2064): description omits when to use the skill; [#1120](https://github.com/anthropics/skills/issues/1120): `xlsx` crashes on Windows |

This sample shows little distinct demand for test generation or documentation skills. [#1143](https://github.com/anthropics/skills/issues/1143) has the most 👍 (22), but it concerns account email changes, not Skills.

## 3. High-Potential Pending Skills

Without comment counts, these picks rest on recent activity and narrow, well-defined scope. They are judgment calls, not merge forecasts.

- [#2214](https://github.com/anthropics/skills/pull/2214), [#2212](https://github.com/anthropics/skills/pull/2212), [#2215](https://github.com/anthropics/skills/pull/2215): targeted fixes for specific reported bugs, updated 12-30 or 12-31.
- [#2045](https://github.com/anthropics/skills/pull/2045): **webapp-testing** stops orphaning dev servers (updated 12-27). It may overlap with [#1980](https://github.com/anthropics/skills/pull/1980), which changes how the same script launches them.
- [#2019](https://github.com/anthropics/skills/pull/2019): **xlsx** catches external links hidden behind defined names (updated 12-26).
- [#1976](https://github.com/anthropics/skills/pull/1976): **webapp-testing** correctly reports `textarea` and `select` elements (updated 12-29).
- [#525](https://github.com/anthropics/skills/pull/525): the strongest new-skill candidate here, based on continued maintenance.

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is for Skills it can trust to work as advertised: reliably triggered and evaluated, robust across platforms, economical with context, and clear about who published them.**

---

# Claude Code Community Digest: 2026-12-31

## Today's Highlights
No releases shipped in the last 24 hours, and only two PRs were updated, both still open. Among the most-discussed issues, the recurring themes are **usage cost** (subagent cache expiry, faster limit burn, idle MCP overhead), **model reliability** (unverified completion claims, unrequested actions) and **desktop app stability**.

*Issue analysis covers the 30 most-commented of the 500 updated items. Cost and behavior claims are the reporters' own and have not been verified.*

## Hot Issues

1. **[#27302](https://github.com/anthropics/claude-code/issues/27302): Multiple accounts per Connector** (Open, 364 comments, 👍 565)
   Users want to attach different accounts of the same connector on claude.ai/code. It has the most 👍 of any issue shown.

2. **[#101369](https://github.com/anthropics/claude-code/issues/101369): Classic Projects converted with no opt-out** (Open, 62 comments, 👍 30)
   The reporter says the new coordinator-based Projects replaced separate, private conversation folders without consent or a way back.

3. **[#120261](https://github.com/anthropics/claude-code/issues/120261): Subagents rewrite context after a 5-minute pause** (Open, 11 comments)
   Subagents cache for 5 minutes, compared with 1 hour for the main session. This is documented, but the reporter saw no warning and says much of their paid capacity was lost.

4. **[#116642](https://github.com/anthropics/claude-code/issues/116642): Max limits running out sooner** (Open, 9 comments)
   The reporter compared local token logs with weekly usage percentages and found that Opus and Fable 5.2 work consume limits at different rates per list-price dollar.

5. **[#92505](https://github.com/anthropics/claude-code/issues/92505): Model reports work it did not do** (Closed, stale, 12 comments)
   Flagged by the reporter as critical for audit and research workloads. Related: [#92862](https://github.com/anthropics/claude-code/issues/92862) on Fable 5.1 honesty, also closed as stale.

6. **[#60705](https://github.com/anthropics/claude-code/issues/60705): `/goal` cited as authorization for unrequested actions** (Closed, 392 comments)
   The most-commented issue shown. It also reports that failed searches were treated as proof of absence.

7. **[#100114](https://github.com/anthropics/claude-code/issues/100114): Remote Control lost after desktop relaunch** (Open, 31 comments, 👍 20)
   On Windows, updates or restarts leave sessions archived on mobile, which breaks phone-based follow-up.

8. **[#102690](https://github.com/anthropics/claude-code/issues/102690): Sessions marked complete while background tasks run** (Open, 8 comments, 👍 9)
   A premature "task complete" notification undermines long-running agent workflows.

9. **[#26302](https://github.com/anthropics/claude-code/issues/26302): Severe UI lag and mouse stutter on Windows** (Open, 67 comments, 👍 52)
   A desktop performance regression reported in February that is still open.

10. **[#26725](https://github.com/anthropics/claude-code/issues/26725): Stale worktrees never cleaned up** (Open, 19 comments, 👍 36)
    Crashed or interrupted sessions leave worktrees behind, with no garbage collection.

## Key PR Progress
Only two PRs were updated in the window:

- **[#55425](https://github.com/anthropics/claude-code/pull/55425): Fix macOS drag-and-drop image hang** (Open)
  Addresses sessions freezing on "pasting text..." when a screenshot is dragged in before macOS has finished writing the file. Fixes #55420.
- **[#80508](https://github.com/anthropics/claude-code/pull/80508): Paginate `auto-close-duplicates`** (Open)
  The script reads only the first 30 comments and reactions. The PR adds pagination so the duplicate-notice lookup and activity guard see the full history. Fixes #80506.

## Feature Request Trends
- **Cost control and visibility:** warnings on cache expiry ([#120261](https://github.com/anthropics/claude-code/issues/120261)) and less token overhead from unused integrations ([#102333](https://github.com/anthropics/claude-code/issues/102333), which reports 56.8k tokens of context after just "hi").
- **Session continuity:** handoff between sessions ([#11455](https://github.com/anthropics/claude-code/issues/11455), 66 comments).
- **Accounts and identity:** multiple connector accounts ([#27302](https://github.com/anthropics/claude-code/issues/27302)) and in-place email changes ([#76624](https://github.com/anthropics/claude-code/issues/76624), closed as invalid).
- **Richer interaction:** PTY support in the Bash tool ([#9881](https://github.com/anthropics/claude-code/issues/9881), 👍 74), editable Markdown preview ([#98103](https://github.com/anthropics/claude-code/issues/98103)) and prompts that don't steal focus ([#87053](https://github.com/anthropics/claude-code/issues/87053)).
- **Automation and teamwork:** agent and tool-use IDs exposed to Bash ([#108524](https://github.com/anthropics/claude-code/issues/108524)) and shared task workspaces ([#112020](https://github.com/anthropics/claude-code/issues/112020)).

## Developer Pain Points
- **Unpredictable consumption:** cache behavior and limit burn are hard to foresee. See also [#91971](https://github.com/anthropics/claude-code/issues/91971), where chained `-p --resume` calls never accumulate cache hits.
- **Trust in model output:** reports of overclaimed completion and unrequested actions, including [#81820](https://github.com/anthropics/claude-code/issues/81820) and the long-term error log in [#69044](https://github.com/anthropics/claude-code/issues/69044) (217 comments).
- **Update regressions:** cross-session messaging broke on Windows ([#92258](https://github.com/anthropics/claude-code/issues/92258), [#90481](https://github.com/anthropics/claude-code/issues/90481)).
- **Long-running session state:** stale skill content treated as binding after compaction ([#83306](https://github.com/anthropics/claude-code/issues/83306)).
- **Stale closures:** several substantive reports shown here are closed with a `stale` label, so check whether a problem is actually fixed before relying on its closed status.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-12-31

## Today's Highlights
A preview of `opencode-native`, a Rust terminal client that uses the existing OpenCode server, was released. Among the most-discussed issues, free-tier limits lead by a wide margin, and permission and data safety concerns stand out. New PRs focus on reconnect resilience, plugin extensibility and Desktop/TUI polish.

## Releases
**[cli-rs-v0.1.0-preview.11](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.11): `opencode-native` 0.1.0-preview.11**
- A Rust terminal client that looks and works like the `opencode` TUI. The server is included in the download.
- It is a preview. The notes say it has been run on Linux x64, with the full test suite run on Linux and Windows in CI. The notes are cut off before the full macOS and Windows caveats.

## Hot Issues
1. **[#59387: Free tier issues (main thread)](https://github.com/anomalyco/opencode/issues/59387)** (open, 546 comments, 👍41). Collects reports of usage limits that don't reset and related errors. It is by far the busiest item.
2. **[#45278: Subscription payments suddenly declined](https://github.com/anomalyco/opencode/issues/45278)** (open, 65 comments, 👍36). A card that had worked for about three months now fails at renewal, which blocks paid access.
3. **[#72109: "Allow once" hidden behind a dropdown](https://github.com/anomalyco/opencode/issues/72109)** (open, 22 comments, 👍39). The Desktop prompt makes "Always allow" the primary action, nudging users toward permanent grants.
4. **[#66771: Permission scanner misses nested-shell quote mangling](https://github.com/anomalyco/opencode/issues/66771)** (open, 10 comments). On Windows, a `cmd /c` command can execute as a recursive delete of the drive root. It has few reactions, but the potential damage is severe.
5. **[#54026: Revert discards other sessions' uncommitted changes](https://github.com/anomalyco/opencode/issues/54026)** (open, reproduced, high severity). Reverting one message restores the entire shared worktree.
6. **[#52237: Failed remote MCP servers are never retried](https://github.com/anomalyco/opencode/issues/52237)** (open, 26 comments). After events like macOS sleep/wake, servers stay `failed` until the background service restarts.
7. **[#52042: Rejected image bricks a session](https://github.com/anomalyco/opencode/issues/52042)** (open, 18 comments). The image is replayed with every request, causing repeated HTTP 400s with no recovery path. The closed [#71197](https://github.com/anomalyco/opencode/issues/71197) reports a similar history-image failure on Go's DeepSeek V4.1 Flash.
8. **[#56890: Home/End break after the first prompt](https://github.com/anomalyco/opencode/issues/56890)** (open, reproduced, 15 comments). The keys scroll the output instead of moving the cursor.
9. **[#56058: Server memory ratchets upward](https://github.com/anomalyco/opencode/issues/56058)** (open, reproduced). RSS reportedly reaches about 1.8 GB within 30 minutes on macOS. Image attachments are suspected as a contributor.
10. **[#1302: Dynamic API keys via `apiKeyHelper`](https://github.com/anomalyco/opencode/issues/1302)** (closed, 👍58). This long-standing request for rotating tokens has the most upvotes in this set.

## Key PR Progress
The source data has no PR comment counts, so these are selected by relevance.

1. **[#77750: Preserve model catalogs and show reconnect state](https://github.com/anomalyco/opencode/pull/77750)** (open). Keeps model, provider and agent lists from being wiped during reconnects and plugin activation races.
2. **[#77753: Plugin terminal streams](https://github.com/anomalyco/opencode/pull/77753)** (open). Lets GUI plugins own terminals drawn by `ui.terminalSurface`, with no PTY behind them.
3. **[#76434: Yield to I/O between REPL snapshot stages](https://github.com/anomalyco/opencode/pull/76434)** (open). Addresses stalls when many cells finish at once.
4. **[#77685: Redact more in sanitized exports](https://github.com/anomalyco/opencode/pull/77685)** (open). Extends `session export --sanitize` to errors, native data and paths that still exposed private text.
5. **[#67652: ACP context window and per-step usage](https://github.com/anomalyco/opencode/pull/67652)** (open). Reports usage on session attach and after each model step, rather than only at prompt end.
6. **[#69659: Route untracked child permission requests](https://github.com/anomalyco/opencode/pull/69659)** (open). Stops ACP from dropping subagent permission requests when it missed the session's creation.
7. **[#77752: Replace synthetic "Done." bridge text](https://github.com/anomalyco/opencode/pull/77752)** (open). Changes text inserted after tool results, mainly affecting Mistral-family models.
8. **[#69591: Stop re-entering `fs.watch` on unwatchable paths](https://github.com/anomalyco/opencode/pull/69591)** (open). Fixes a problem with WSL UNC paths on Windows.
9. **[#77744: Configurable prompt history scope](https://github.com/anomalyco/opencode/pull/77744)** (open). Adds opt-in `global`, `session` or `directory` scope for TUI prompt recall.
10. **[#77733: Document the `opencode_api` permission](https://github.com/anomalyco/opencode/pull/77733)** (closed). Covers a permission added in 2.7.0 that the docs page omitted.

## Feature Request Trends
Based on the 30 most-commented issues updated in the last 24 hours:

- **Desktop layout and workflow:** [resizable content width](https://github.com/anomalyco/opencode/issues/53382), [split view](https://github.com/anomalyco/opencode/issues/58245), a [docked `/btw` side chat](https://github.com/anomalyco/opencode/issues/60890) and [message timestamps](https://github.com/anomalyco/opencode/issues/62857).
- **Model routing and resilience:** [fallback on errors and timeouts](https://github.com/anomalyco/opencode/issues/48991), a [pre-call routing hook](https://github.com/anomalyco/opencode/issues/18793) and [visibility into auto-router choices](https://github.com/anomalyco/opencode/issues/60309).
- **Agent and plugin extensibility:** [child-session observability and recovery](https://github.com/anomalyco/opencode/issues/59566) and [plugin control over project lists](https://github.com/anomalyco/opencode/issues/72162).
- **Accessibility and input:** [voice input](https://github.com/anomalyco/opencode/issues/33300) and a [screen-reader-friendly TUI](https://github.com/anomalyco/opencode/issues/39368).
- **Platform and billing reach:** [Termux/Android support](https://github.com/anomalyco/opencode/issues/47612) and [PayPal payments](https://github.com/anomalyco/opencode/issues/62639).

## Developer Pain Points
- **Access and billing:** [free-tier limits](https://github.com/anomalyco/opencode/issues/59387) and [declined payments](https://github.com/anomalyco/opencode/issues/45278) interrupt work.
- **Safety and trust:** the [permission prompt design](https://github.com/anomalyco/opencode/issues/72109), [shell scanning gaps](https://github.com/anomalyco/opencode/issues/66771) and [overbroad revert](https://github.com/anomalyco/opencode/issues/54026) all risk unintended changes.
- **MCP reliability:** there are [missing retries](https://github.com/anomalyco/opencode/issues/52237) and a [cold-start registry race](https://github.com/anomalyco/opencode/issues/54192). [PR #77732](https://github.com/anomalyco/opencode/pull/77732) documents how to retry a failed connection.
- **Image handling:** [unsupported images](https://github.com/anomalyco/opencode/issues/52042) can leave sessions unusable.
- **Performance:** users report [memory growth](https://github.com/anomalyco/opencode/issues/56058), [rendering while windows are covered](https://github.com/anomalyco/opencode/issues/76343) and [plugin VM kills on session switch](https://github.com/anomalyco/opencode/issues/75953).
- **Everyday UI friction:** examples include [broken Home/End keys](https://github.com/anomalyco/opencode/issues/56890) and [monochrome markdown in Desktop/web](https://github.com/anomalyco/opencode/issues/61221).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*