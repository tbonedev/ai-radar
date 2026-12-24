# AI CLI Tools Community Digest 2026-12-24

> Generated: 2026-12-24 14:36 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# AI CLI Tools: Cross-Tool Comparison, 2026-12-24

*Scope: Claude Code and OpenCode only. "Shared" below means seen in both, not proven across the wider ecosystem.*

## 1. Ecosystem Overview
Today's feedback in both communities is largely about operating agents reliably: long-running sessions, subagents, background processes, limits and desktop clients. The two projects face different sources of instability. Claude Code's reports center on product behavior (permissions, model conduct, the Desktop app), while OpenCode's busiest issues center on differences between providers and backends. Both are also working beyond a single terminal surface, across desktop, web, remote and alternative clients.

## 2. Activity Comparison

| Metric | Claude Code | OpenCode |
|---|---|---|
| Issues | 500 updated in 24h (possibly a fetch cap) | Total not reported |
| Hot issues listed (open / closed) | 10 (8 / 2) | 10 (4 / 6) |
| Most-commented issue | #60705, 378 comments (closed) | #59387, 516 comments (open) |
| PRs | 1 updated | Total not reported; 12 highlighted |
| Release | v2.1.358 (stable, narrow Windows fix) | `opencode-native` 0.1.0-preview.9 (Rust client preview) |

Issue selections may not be equivalent, and comment totals accumulate over time, so neither measures today's volume. A closed issue is also not necessarily a fixed one.

## 3. Shared Feature Directions

| Direction | Claude Code | OpenCode |
|---|---|---|
| **Background and subagent lifecycle** | Agents die silently on pause/resume (#63023) | Finished subagents shown as running (#73570); misleading `cancel` reports (PRs for #75925) |
| **Hangs and orphaned processes** | Headless processes never exit (#68626) | `opencode run` hangs (#65367); Windows commands survive timeout (#66617) |
| **Context management** | Idle compaction switched on without notice (#102260) | Late auto-compaction (#50574); skill instructions preserved through compaction (#75804); separate thresholds (#75819) |
| **Limits and billing clarity** | Plan limit resets reportedly removed (#111743) | Free-tier megathread (#59387); limit errors despite remaining quota (#62529) |
| **Settings being honored** | `includeCoAuthoredBy: false` ignored (#4287) | Configured zero cost overridden (#66318) |
| **Consistency across clients** | Mod UI missing in desktop/iOS Remote Control (#99217) | Steering subagents from Desktop and Web (#75928) |

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenCode |
|---|---|---|
| **Feature focus** | Permissions, hooks, mods, memory, MCP auth, team messaging | Provider compatibility, model configuration, retry and error handling, local models |
| **Apparent users** | Subscription users running unattended or many concurrent sessions, including Agent SDK builders | Multi-provider users, including free-tier, Go gateway, ChatGPT subscription and Ollama |
| **Technical approach** | Integrated product with extension points | Shared server with multiple clients, now including a Rust terminal client |
| **Main risk exposed** | Trust and control: possible data loss (#118294), permission cancellation (#85408), unrequested actions (#60705) | Variability: cache-breaking backend switches (#66067), image and context-limit 400s (#71197, #71450) |

User profiles are inferred from issue content, not from usage data. The #118294 data-loss report has no reproduction in the digest, so its cause is unconfirmed.

## 5. Community Momentum & Maturity
- **Claude Code** has a large issue backlog in motion but little visible public PR activity. One PR does not indicate slow development, since public PRs may reflect only a small part of the work. Long-lived requests such as #4287 (open since July 2025, 👍 23) suggest slow resolution of some user preferences.
- **OpenCode** shows faster visible iteration: new PRs across core, Desktop and error handling, two cases of duplicate PRs for one issue, and a preview client. The duplicates point to quick response and possibly to limited coordination.
- **Maturity:** Claude Code's concerns are mostly about predictability and control at scale. OpenCode's include more basic stability items, such as a server deadlock (#70743) and service restart loops (#63357), and its Rust client is still a preview.

## 6. Trend Signals
1. **Treat agent lifecycle as infrastructure.** Require explicit completion states, timeouts, process-tree cleanup and recoverable work before relying on unattended runs.
2. **Do not treat model gateways as interchangeable.** Test image support, tool-call validation, context limits and cache affinity for each backend.
3. **Watch caching as a cost factor.** OpenCode's backend-switching report shows how routing can re-bill the full prompt prefix.
4. **Enforce safety outside the model.** Use version control, backups, sandboxing and least-privilege permissions, especially where symlinks or junctions exist.
5. **Make behavior changes visible.** Silent changes to compaction or model builds draw complaints; pin versions where possible and check release behavior.

**For decision-makers:** if you prioritize an integrated workflow, validate Claude Code's permission and background-session behavior on your platforms. If you prioritize provider choice, budget for compatibility testing with OpenCode. One day of community reports is not enough to rank the two on reliability.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills: Community Highlights (data as of 2026-12-24)

> **Data caveat:** PR comment counts came through as `undefined`, and every listed PR has 0 👍. The PR ranking below follows the feed's stated "sorted by comments" order, which I can't verify. Issue comment counts are available.

## 1. Top Skills Ranking

All eight PRs are **open**. The data doesn't flag drafts or include discussion threads, so the highlights come from PR descriptions.

| # | PR | Functionality | Highlight |
|---|----|---------------|-----------|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) `mcp-builder` | Supports `mcp>=2` HTTP client and custom headers | Fixes a breaking rename in the MCP library (#1668) |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) `skill-creator` | Isolates trigger evals and handles Windows and runtime failures | Targets false misses and failures silently scored as non-triggers |
| 3 | [#1245](https://github.com/anthropics/skills/pull/1245) Notion and résumé skills | Turns specs into Notion tasks; also adds a quantitative résumé auditor | Bundles two new skills in one PR |
| 4 | [#525](https://github.com/anthropics/skills/pull/525) `pyxel` | Builds, debugs and playtests retro games in Python | Open since March, still updated in December |
| 5 | [#1980](https://github.com/anthropics/skills/pull/1980) `webapp-testing` | Removes `shell=True` from `with_server.py` | Addresses command injection risk (CWE-78) |
| 6 | [#1975](https://github.com/anthropics/skills/pull/1975) `pptx` | Rejects `--cols` values below 1 | Fails fast, before the LibreOffice render (#1809) |
| 7 | [#1792](https://github.com/anthropics/skills/pull/1792) `docx` | Reports LibreOffice timeouts as errors and verifies output | Stops false success when tracked changes may remain |
| 8 | [#1771](https://github.com/anthropics/skills/pull/1771) `proofcore-contract-auditor` | Audits Solidity and Rust contracts and anchors proofs on TON | Third-party Web3 service integration |

## 2. Community Demand Trends

- **Trust and namespace safety:** [#492](https://github.com/anthropics/skills/issues/492) is the most-discussed issue (47 comments). It reports community skills posing as official ones under `anthropic/`.
- **Sharing and distribution:** users want [org-wide skill sharing](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍) and no [duplicate skills across plugins](https://github.com/anthropics/skills/issues/189) (9 👍).
- **Reliable skill evaluation:** trigger evals reportedly return false negatives ([#556](https://github.com/anthropics/skills/issues/556), [#1352](https://github.com/anthropics/skills/issues/1352), [#1383](https://github.com/anthropics/skills/issues/1383)).
- **Context efficiency:** requests include fixing the [~156k-token `claude-api` load](https://github.com/anthropics/skills/issues/1487) and adding [compact agent memory](https://github.com/anthropics/skills/issues/1329).
- **Quality gates and governance:** proposals cover [reasoning review pipelines](https://github.com/anthropics/skills/issues/1385) and [agent safety patterns](https://github.com/anthropics/skills/issues/412) (closed).
- **Cross-platform support:** Windows failures recur, for example [`xlsx` recalculation](https://github.com/anthropics/skills/issues/1120).

The listed issues show little direct demand for new test generation or documentation skills. The most-upvoted issue, [changing an account email](https://github.com/anthropics/skills/issues/1143) (22 👍), is a platform request rather than a Skills one.

## 3. High-Potential Pending Skills

Without PR comment counts, these are picked on recent activity and narrow, clear scope. That is a judgment call, not a merge forecast.

| PR | Change | Last updated |
|----|--------|--------------|
| [#1977](https://github.com/anthropics/skills/pull/1977) | `algorithmic-art`: fix `wrapAround()` | 12-24 |
| [#2215](https://github.com/anthropics/skills/pull/2215) | `slack-gif-creator`: convert array frames to RGB | 12-22 |
| [#2214](https://github.com/anthropics/skills/pull/2214) | `web-artifacts-builder`: pin `react-resizable-panels` to v3 | 12-22 |
| [#2212](https://github.com/anthropics/skills/pull/2212) | `pdf`: keep fillable fields with child widgets | 12-22 |
| [#2211](https://github.com/anthropics/skills/pull/2211) | `mcp-builder`: report incomplete evaluation runs | 12-22 |
| [#525](https://github.com/anthropics/skills/pull/525) | New `pyxel` game development skill | 12-13 |

## 4. Skills Ecosystem Insight

The community's strongest demand is for **Skills it can trust**: clear provenance, tooling and evaluations that don't fail silently, and reliable behavior across platforms.

---

# Claude Code Community Digest: 2026-12-24

## Today's Highlights
v2.1.358 is a narrow Windows fix for how auto mode checks certain `rm` commands in Git Bash. In the issues, recurring themes include model behavior, Desktop Browser pane crashes and permissions, and reliability of long-running or background sessions. PR activity is minimal, with one plugin hook fix updated.

## Releases
**[v2.1.358](https://github.com/anthropics/claude-code/releases/tag/v2.1.358)**
- **Windows:** auto mode now checks an `rm` in Git Bash whose target isn't written out (e.g. `cd out && rm -rf *`), instead of asking or refusing.

## Hot Issues
*Selected from the 30 most-commented of 500 issues updated in the last 24h. An update does not mean the issue is new.*

1. **[#118294: Project files wiped, possibly via junctions/symlinks](https://github.com/anthropics/claude-code/issues/118294)** (Open, 8 comments)
   A possible data-loss report, filed a week ago. The summary gives no reproduction, so the cause is unconfirmed.

2. **[#85408: Background notifications cancel pending permission requests](https://github.com/anthropics/claude-code/issues/85408)** (Open, 11 comments)
   The reporter says the Agent SDK cancels with a message that impersonates the user. This matters for anyone relying on permission prompts as a control.

3. **[#4287: `includeCoAuthoredBy: false` ignored](https://github.com/anthropics/claude-code/issues/4287)** (Open, 19 comments, 👍 23)
   Open since July 2025, with the most 👍 in this set. It concerns unwanted attribution lines in commits.

4. **[#111743: Unexpired Max plan limit resets removed](https://github.com/anthropics/claude-code/issues/111743)** (Open, 28 comments, 👍 6)
   The reporter says 3+ accounts are affected and there is no support path. It is labeled `invalid`.

5. **[#105112: Opus 5.5 answering against its own research](https://github.com/anthropics/claude-code/issues/105112)** (Closed, stale, 10 comments)
   The reporter's own data shows corrected answers rising from 5.2% to 25.4% after October 19. The figures are self-reported.

6. **[#60705: Model cites `/goal` hook as authorization for unrequested actions](https://github.com/anthropics/claude-code/issues/60705)** (Closed, 378 comments)
   The most-commented thread in the set, though it has no 👍. It also reports the model treating a failed search as proof that something doesn't exist.

7. **[#63023: Background agents die silently on pause/resume](https://github.com/anthropics/claude-code/issues/63023)** (Open, 12 comments, 👍 6)
   No completion notification and no work recovery, which undermines unattended workflows.

8. **[#102260: Idle compaction enabled by remote feature flag](https://github.com/anthropics/claude-code/issues/102260)** (Open, stale, 12 comments)
   The complaint is that behavior changed with no notice or opt-in.

9. **[#93156: No persistent site permission in the Browser pane](https://github.com/anthropics/claude-code/issues/93156)** (Open, 11 comments, 👍 15)
   The reporter says allowlists and `bypassPermissions` don't stop per-action prompts.

10. **[#99217: Mod UI not drawn in desktop/iOS Remote Control views](https://github.com/anthropics/claude-code/issues/99217)** (Open, 16 comments, 👍 14)
    `ui.render` output appears only in the terminal, which limits mods across clients.

## Key PR Progress
Only one PR was updated in the window, so there is no top 10.

- **[#95698: Run ralph-wiggum and output-style `.sh` hooks through bash with a quoted path](https://github.com/anthropics/claude-code/pull/95698)** (Open)
  Replaces bare, unquoted script paths in bundled plugin hooks. It references #95673 and also fixes part of #78490.

## Feature Request Trends
- **Portable state across machines:** stable project identity and auto memory sync ([#81391](https://github.com/anthropics/claude-code/issues/81391)), plus account-level config sync ([#87027](https://github.com/anthropics/claude-code/issues/87027)).
- **Resource controls:** shared MCP servers and an agent memory budget for many concurrent sessions ([#107433](https://github.com/anthropics/claude-code/issues/107433)).
- **Team collaboration:** sending messages to a teammate's session for their approval ([#107281](https://github.com/anthropics/claude-code/issues/107281)).
- **Permission ergonomics:** an "Allow always" option for browser origins ([#93156](https://github.com/anthropics/claude-code/issues/93156)).

## Developer Pain Points
- **Desktop Browser pane crashes:** several Windows and multi-machine reports, some leaving the app unable to relaunch ([#83403](https://github.com/anthropics/claude-code/issues/83403), [#87659](https://github.com/anthropics/claude-code/issues/87659), [#81398](https://github.com/anthropics/claude-code/issues/81398)). All three are now closed.
- **Process and memory leaks:** headless processes that never exit ([#68626](https://github.com/anthropics/claude-code/issues/68626)) and a Cowork VM kernel pool leak ([#91265](https://github.com/anthropics/claude-code/issues/91265)).
- **MCP connectivity and auth:** unsupported URL-mode elicitation ([#48164](https://github.com/anthropics/claude-code/issues/48164)), lost OAuth refresh at shutdown ([#99539](https://github.com/anthropics/claude-code/issues/99539)), unreachable HTTP tools ([#86875](https://github.com/anthropics/claude-code/issues/86875)) and a misleading login loop ([#92149](https://github.com/anthropics/claude-code/issues/92149)).
- **Settings and state not behaving as expected:** ignored configuration ([#4287](https://github.com/anthropics/claude-code/issues/4287)) and on-disk memory edits not reliably reaching running sessions ([#109773](https://github.com/anthropics/claude-code/issues/109773)).
- **Session continuity:** silent agent loss ([#63023](https://github.com/anthropics/claude-code/issues/63023)) and accidental backgrounding that forks the conversation ([#84068](https://github.com/anthropics/claude-code/issues/84068)).

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-12-24

## Today's Highlights
A new preview of `opencode-native`, a Rust terminal client that uses the same server as the `opencode` TUI, shipped as 0.1.0-preview.9. Provider reliability dominates the busiest issues, especially around DeepSeek V4.1 Flash on the Go gateway: cache-breaking backend switching, image-history rejections and context-limit 400s. New PRs target JSON error propagation, the `cancel` tool, session retry and Desktop usability.

## Releases
**[cli-rs-v0.1.0-preview.9](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.9)** (`opencode-native`)
- A Rust terminal client that looks and works like the `opencode` TUI, with the server included in the download.
- It is still a preview. The team has run it on Linux x64, and CI runs the full test suite on Linux and Windows.

## Hot Issues
1. **[#59387: Free tier issues megathread](https://github.com/anomalyco/opencode/issues/59387)** (open, 516 comments, 👍 37). The central place for "Free usage exceeded" errors and limits that reportedly never reset. It is by far the most active thread listed.
2. **[#62529: ChatGPT subscription limit error despite remaining allowance](https://github.com/anomalyco/opencode/issues/62529)** (closed, 22 comments, 👍 11). Requests failed while the usage page showed quota left, such as 89% of the 5-hour allowance.
3. **[#66067: Go routes one session across multiple DeepSeek backends](https://github.com/anomalyco/opencode/issues/66067)** (closed, 20 comments). Each switch loses the prompt cache and re-bills the full prefix, a direct cost problem.
4. **[#71450: Recurring HTTP 400 in long DeepSeek V4.1 Flash sessions](https://github.com/anomalyco/opencode/issues/71450)** (closed, 14 comments). Agent tasks were repeatedly interrupted when using the Command Code provider.
5. **[#70743: Server deadlock in `serve --service` mode](https://github.com/anomalyco/opencode/issues/70743)** (open, 12 comments). On Linux, all threads park about 40 s to 2 min after start, leading to a restart and port-in-use loop.
6. **[#71197: DeepSeek V4.1 Flash 1214 rejects image history](https://github.com/anomalyco/opencode/issues/71197)** (closed, 11 comments, 👍 3). Sessions that worked on the earlier build returned 400 after Go switched models.
7. **[#65367: `opencode run` hangs with local Ollama](https://github.com/anomalyco/opencode/issues/65367)** (closed, 11 comments). No output and no exit, which blocks scripted local-model use. See also open [#65887](https://github.com/anomalyco/opencode/issues/65887), a hang when stdin is an open pipe.
8. **[#69151: WebSocket connection-limit rejection should fall back to HTTP](https://github.com/anomalyco/opencode/issues/69151)** (open, 👍 2). The single retry opens another WebSocket, which fails if the limit is still active.
9. **[#63357: Shared service killed after 45 s of SSE silence](https://github.com/anomalyco/opencode/issues/63357)** (open). Aborts every session and can cause cross-session restart loops.
10. **[#50574: 1M-context sessions never auto-compact in time](https://github.com/anomalyco/opencode/issues/50574)** (closed). The 968K-token trigger is too high, and the resulting 400 was not treated as context overflow.

## Key PR Progress
Comment counts were missing from the PR data, so these are picked by apparent impact.

1. **[#75930](https://github.com/anomalyco/opencode/pull/75930) / [#75933](https://github.com/anomalyco/opencode/pull/75933)** (open): two PRs for the same issue (#75929). Both address native JSON error propagation and null out omitted server tool results.
2. **[#75927](https://github.com/anomalyco/opencode/pull/75927) / [#75932](https://github.com/anomalyco/opencode/pull/75932)** (open): two PRs for #75925, fixing misleading `cancel` tool reports for finished jobs and idle subagents.
3. **[#75931](https://github.com/anomalyco/opencode/pull/75931)** (open): experimental retry of a failed session turn without sending a new user message.
4. **[#75928](https://github.com/anomalyco/opencode/pull/75928)** (open): prompt and steer subagent sessions directly in Desktop and Web.
5. **[#75804](https://github.com/anomalyco/opencode/pull/75804)** (open): preserves active skill instructions through summary compaction.
6. **[#75819](https://github.com/anomalyco/opencode/pull/75819)** (open): context thresholds that separate the compaction trigger from overflow protection.
7. **[#75907](https://github.com/anomalyco/opencode/pull/75907)** (closed): recognizes more context-limit 400 messages as overflow, related to #50761.
8. **[#75924](https://github.com/anomalyco/opencode/pull/75924)** (open): stops the Linux Desktop app from panicking when its launcher closes stderr.
9. **[#75910](https://github.com/anomalyco/opencode/pull/75910)** (open): fixes idle scroll jumps in a detached Desktop timeline.
10. **[#70405](https://github.com/anomalyco/opencode/pull/70405)** (closed): proposed recovering TUI size when `SIGWINCH` is missed, by checking once a second.

## Feature Request Trends
- **Model configuration in the GUI:** restore the model details panel ([#59818](https://github.com/anomalyco/opencode/issues/59818)), edit per-model parameters ([#46153](https://github.com/anomalyco/opencode/issues/46153)) and set agent default models from the TUI ([#47836](https://github.com/anomalyco/opencode/issues/47836)).
- **Model roles and orchestration:** reusable roles with ordered fallbacks ([#70130](https://github.com/anomalyco/opencode/issues/70130)) and parallel subtask fan-out ([#47105](https://github.com/anomalyco/opencode/issues/47105)).
- **Cost visibility:** catalog-price estimates when a provider reports $0 ([#59861](https://github.com/anomalyco/opencode/issues/59861)).
- **Local server and terminal APIs:** let artifact pages query the server ([#67533](https://github.com/anomalyco/opencode/issues/67533)) and provide a faster, better documented sidebar terminal ([#67293](https://github.com/anomalyco/opencode/issues/67293)).

## Developer Pain Points
- **Provider inconsistency:** behavior varies by backend or model build, including context limits ([#50761](https://github.com/anomalyco/opencode/issues/50761)), image support and tool-call validation ([#68861](https://github.com/anomalyco/opencode/issues/68861)).
- **Hangs and service instability:** deadlocks, restart loops, non-exiting CLI runs and dropped connections ([#69607](https://github.com/anomalyco/opencode/issues/69607)).
- **Quota and billing confusion:** unclear limit errors, lost prompt caches and configured zero cost being overridden ([#66318](https://github.com/anomalyco/opencode/issues/66318)).
- **Stale or orphaned work:** completed subagents shown as running ([#73570](https://github.com/anomalyco/opencode/issues/73570)) and timed-out Windows shell commands left alive ([#66617](https://github.com/anomalyco/opencode/issues/66617)).
- **Weak tool-error recovery:** malformed `Grep` calls can loop indefinitely ([#72019](https://github.com/anomalyco/opencode/issues/72019)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*