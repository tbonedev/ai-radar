# AI CLI Tools Community Digest 2026-12-30

> Generated: 2026-12-30 14:51 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# AI CLI Tools: Cross-Tool Comparison, 2026-12-30

*Scope: this covers Claude Code and OpenCode only, the two digests provided. It reflects ranked samples from one day, not full backlogs.*

## 1. Ecosystem Overview
Both communities are focused less on new capabilities than on whether agents can be trusted to run with less supervision. Permission boundaries, predictable cost or quota, and long-running process reliability recur in both. Neither tool shipped a release in the last 24 hours. Claude Code's discussion centers on model behavior and subscription economics, while OpenCode's centers on runtime stability and provider compatibility.

## 2. Activity Comparison

| Metric | Claude Code | OpenCode |
|---|---|---|
| Issues updated | 500 (may be a fetch cap) | 234 |
| PRs | 2 updated, both closed | At least 12 highlighted; total not reported |
| PR outcomes | Merge status unknown | Mix of open and closed; merges not confirmed |
| Releases (24h) | None | None |
| Busiest highlighted open issue | #120099, "Resets disappeared" (66 comments) | #59387, free-tier megathread (541 comments) |

## 3. Shared Feature Directions

| Need | Claude Code | OpenCode |
|---|---|---|
| **Reliable permission boundaries** | Auto mode approved a destructive `rm -rf` (#118331); PowerShell prompts despite an allowlist (#74916) | Desktop steers users to "Always allow" (#72109); plan-mode turns can gain write access (#59289) |
| **Less permission friction, safely** | "Allow always" in the Browser pane (#93156) | Making "Allow once" primary (PR #73250), a push toward more caution |
| **Cost and quota clarity** | Faster context growth (#118276), missing resets (#120099) | Quota errors and limits that reportedly never reset (#59387) |
| **Control over models** | Keep `/advisor` for selective stronger-model opinions (#118732) | Subagent model overrides accepted without authorization (#51071) |
| **Process and session reliability** | Accumulating `claude.exe` processes, OAuth token loss, auto-archiving | Server deadlocks, forced restarts, failed subagent continuation |
| **State that survives project changes** | `claude project mv` (#96018) | Sessions missing after `git init` (#61009) |

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenCode |
|---|---|---|
| **Feature focus** | Model adherence, safeguards, IDE and desktop parity | Background service, permissions, Desktop session management, providers |
| **Apparent users** | Subscription users, IDE users, researchers | Free-tier users, multi-provider and local-model users, remote-server users |
| **Technical approach** | Vertically integrated with Anthropic models, auto-mode classifier and safeguards | Provider-agnostic (e.g. OpenAI Responses, Ollama, gateways), shared background server, ACP, plugins |
| **Characteristic risk** | Model-side behavior users cannot patch: scope expansion (#119868), `[bio]` false positives (#108742) | Integration complexity: tool-call IDs, reasoning/text misclassification, service lifecycle |

User profiles are inferred from issue content, not from usage data.

## 5. Community Momentum and Maturity
- **Claude Code has broad engagement.** It shows higher issue volume and large reaction counts, such as 👍278 on disabling IDE auto-attach (closed). Long-lived threads like #2544 (ignored `CLAUDE.md` rules, open since June 2025) suggest some problems persist.
- **OpenCode shows more visible code iteration.** Its PRs target permissions, MCP reconnection, symlinks and PTY handling, with a direct fix proposed for a top safety issue.
- **PR counts are not a like-for-like velocity measure.** As background beyond these digests, much of Claude Code's core development does not happen through public PRs.
- **Maturity gaps differ.** OpenCode's high-severity items are in core runtime behavior. Claude Code's are in autonomy safety, cost and model behavior.

## 6. Trend Signals
1. **Don't treat approval automation as a sandbox.** Run auto or "always allow" modes in isolated environments with limited filesystem access, and quote shell variables.
2. **Permission state should be bound to the turn.** #59289 shows why switching modes mid-run should not silently change a running agent's rights.
3. **Budget for behavior changes on upgrade.** One user reports daily compactions rising from 33 to 79 with Opus 5.6 versus 5.5. It is a single report, but worth measuring on your own workloads.
4. **Plan for deprecations.** `/advisor` is reportedly due to be deprecated on January 5, six days from now. Check any workflows that depend on it.
5. **Test the unattended paths.** Token refresh, idle streams and server restarts matter once agents run in scripts or as services.
6. **Verify closures.** Closed or `stale` issues and closed PRs do not necessarily mean a fix shipped.

**Decision guidance:** if model flexibility or self-hosting matters most, evaluate OpenCode and stress-test its background service. If integrated models and IDE workflows matter most, evaluate Claude Code and monitor usage and safeguard interruptions. In either case, sandbox autonomous execution.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (data as of 2026-12-30)

**Data caveat:** PR comment counts came through as `undefined` and all show 0 👍. The PR ranking below follows the feed's "sorted by comments" order, which I can't verify. No comment text was provided, so the highlights come from PR summaries. Only 20 of 50 PRs and 15 of 50 issues are covered.

## 1. Top Skills Ranking

All entries are **open**; none is shown as merged or draft.

| # | Skill and PR | What the PR does | Highlights |
|---|---|---|---|
| 1 | **mcp-builder** [#1742](https://github.com/anthropics/skills/pull/1742) | Supports the `mcp>=2` client rename and custom HTTP headers | Fixes a break caused by an upstream dependency (#1668) |
| 2 | **skill-creator** [#1298](https://github.com/anthropics/skills/pull/1298) | Isolates trigger evals and handles Windows and runtime failures | Targets false misses and failures scored as non-triggers |
| 3 | **Notion spec-to-implementation and resume auditor** [#1245](https://github.com/anthropics/skills/pull/1245) | Adds two skills, including one that turns specs into Notion tasks | New workflow-automation proposal |
| 4 | **pyxel** [#525](https://github.com/anthropics/skills/pull/525) | Builds, debugs and playtests retro games in Python | Open since March, updated December 13 |
| 5 | **webapp-testing** [#2045](https://github.com/anthropics/skills/pull/2045), [#1980](https://github.com/anthropics/skills/pull/1980) | Stops orphaned dev servers and removes `shell=True` | Both change `with_server.py`, so they may need reconciling |
| 6 | **xlsx** [#2019](https://github.com/anthropics/skills/pull/2019) | Detects external links hidden behind scoped names and aliases | Closes false negatives (#2013) |
| 7 | **pptx** [#1975](https://github.com/anthropics/skills/pull/1975) | Rejects `--cols` values below 1 before rendering | Small input-validation fix |
| 8 | **docx** [#1792](https://github.com/anthropics/skills/pull/1792) | Reports LibreOffice timeouts as errors and checks the output | Stops false success reports |

## 2. Community Demand Trends

**New Skill and capability directions**
- **Agent memory and context efficiency:** [#1329](https://github.com/anthropics/skills/issues/1329) proposes compact agent state (10 comments).
- **Quality gates and review:** [#1385](https://github.com/anthropics/skills/issues/1385) proposes calibration, adversarial review and delivery verification (8 comments).
- **Agent governance and safety:** [#412](https://github.com/anthropics/skills/issues/412) proposed policy, trust and audit patterns, and is now closed.

**Platform and ecosystem concerns**
- **Trust and provenance:** [#492](https://github.com/anthropics/skills/issues/492), on community skills under the `anthropic/` namespace, is the most-commented issue shown (48).
- **Sharing and distribution:** [#228](https://github.com/anthropics/skills/issues/228) asks for org-wide sharing (17 comments, 8 👍). [#189](https://github.com/anthropics/skills/issues/189) reports duplicate plugin content (9 👍).
- **Reliable skill evaluation:** [#556](https://github.com/anthropics/skills/issues/556), [#1352](https://github.com/anthropics/skills/issues/1352) and [#1383](https://github.com/anthropics/skills/issues/1383) report broken or misleading trigger evals and benchmarks.
- **Context footprint:** [#1487](https://github.com/anthropics/skills/issues/1487) reports `claude-api` injecting about 156k tokens. [#202](https://github.com/anthropics/skills/issues/202), now closed, raised token efficiency in `skill-creator`.

The issues shown give little evidence of demand for new test-generation or documentation skills. [#1143](https://github.com/anthropics/skills/issues/1143) has the most 👍 (22), but it is an account-settings request unrelated to Skills.

## 3. High-Potential Pending Skills

Without comment counts, these are picked for recent updates and narrow scope. That is not a prediction from maintainers that they will merge.

| PR | Change | Last updated |
|---|---|---|
| [#1976](https://github.com/anthropics/skills/pull/1976) | webapp-testing: report `textarea` and `select` correctly | Dec 29 |
| [#2045](https://github.com/anthropics/skills/pull/2045) | webapp-testing: kill the dev server process group | Dec 27 |
| [#2019](https://github.com/anthropics/skills/pull/2019) | xlsx: resolve scoped names and aliases | Dec 26 |
| [#1977](https://github.com/anthropics/skills/pull/1977) | algorithmic-art: fix `wrapAround()` | Dec 24 |
| [#2212](https://github.com/anthropics/skills/pull/2212) | pdf: keep fillable fields stored as `/Kids` | Dec 22 |
| [#2214](https://github.com/anthropics/skills/pull/2214) | web-artifacts-builder: pin `react-resizable-panels` to v3 | Dec 22 |
| [#2215](https://github.com/anthropics/skills/pull/2215) | slack-gif-creator: convert array frames to RGB | Dec 22 |
| [#2211](https://github.com/anthropics/skills/pull/2211) | mcp-builder: report incomplete evaluation runs | Dec 22 |

## 4. Skills Ecosystem Insight

In this sample, the community's most concentrated demand is for **Skills that can be trusted to work as claimed**: reliable triggering and evaluation, scripts that fail loudly and run across platforms, and clear provenance.

---

# Claude Code Community Digest: 2026-12-30

## Today's Highlights
There were no releases in the last 24 hours. The most serious open report is [#118331](https://github.com/anthropics/claude-code/issues/118331), where auto mode approved an unquoted `rm -rf $VAR` that reportedly deleted a sibling repository. Cost and usage concerns (faster context growth, missing "resets", the planned `/advisor` deprecation) and `[bio]` safeguard false positives are also drawing attention.

*Coverage: the issue picks and trends draw on the top 30 of 500 updated issues, ranked by comment count.*

## Hot Issues

1. **[#118331](https://github.com/anthropics/claude-code/issues/118331): Auto mode approved a destructive `rm -rf`** (open, `data-loss`, 10 comments)
   A path containing a space went unquoted, and the classifier accepted the command. Auto-mode users should not treat that approval as a safety guarantee.

2. **[#118276](https://github.com/anthropics/claude-code/issues/118276): Context grows about 3x faster since 2.1.351** (open, regression, 16 comments)
   The reporter attributes this to larger Bash outputs in long Opus 5.5 sessions, which raises subscription usage.

3. **[#120099](https://github.com/anthropics/claude-code/issues/120099): "Resets disappeared"** (open, `area:cost`, 66 comments, 👍 20)
   It has drawn heavy discussion within a week of filing. The available excerpt does not say which resets are affected.

4. **[#108742](https://github.com/anthropics/claude-code/issues/108742): `[bio]` safeguard stops routine research work** (open, 20 comments)
   Opus 5.5 and Fable 5.2 are reportedly blocked on a molecular generative modeling project, while Sonnet 5.5 is not. [#117677](https://github.com/anthropics/claude-code/issues/117677) (14 comments, 👍 8) reports a similar stop on genealogy work.

5. **[#95326](https://github.com/anthropics/claude-code/issues/95326): Claude in Chrome blocks all tools on Reddit** (open, regression, 35 comments, 👍 55)
   Access to reddit.com and redd.it has reportedly failed with a "safety restrictions" message since September 18.

6. **[#119868](https://github.com/anthropics/claude-code/issues/119868): Opus 5.6 expands work beyond the request** (open, 9 comments)
   The reporter describes unrequested edits and daily compactions rising from 33 to 79 compared with Opus 5.5.

7. **[#118732](https://github.com/anthropics/claude-code/issues/118732): Keep the `/advisor` command** (open, 9 comments, 👍 30)
   According to the request, deprecation is set for January 5. The author uses it for stronger-model second opinions without moving the whole session to that model.

8. **[#95822](https://github.com/anthropics/claude-code/issues/95822): Short-lived commands can leave a spent OAuth refresh token** (open, has repro, 11 comments)
   Commands such as `claude auth status` may exit before saving the refreshed token. This matters for scripts and background workflows.

9. **[#74916](https://github.com/anthropics/claude-code/issues/74916): PowerShell expressions bypass the allowlist and prompt** (closed, `stale`, 9 comments)
   This is a re-file of a report that was also closed for inactivity. The author said it still reproduced when filed, so closure should not be read as a fix.

10. **[#2544](https://github.com/anthropics/claude-code/issues/2544): Mandatory `CLAUDE.md` rules ignored** (open, has repro, 42 comments, 👍 41)
    Filed in June 2025 and still active, it reflects a long-running concern about instruction adherence.

## Key PR Progress
Only two PRs were updated in the window, both by the same author and both now closed. The data does not show whether either was merged.

- **[#59151](https://github.com/anthropics/claude-code/pull/59151): hookify prompt-pattern fix.** Maps legacy `event: prompt` pattern rules to the `user_prompt` field of `UserPromptSubmit` and adds regression tests.
- **[#43180](https://github.com/anthropics/claude-code/pull/43180): plugin-dev documentation links.** Fixes broken `CONTRIBUTING.md` and `LICENSE` references.

## Feature Request Trends
- **Desktop customization:** [custom themes and accent colors](https://github.com/anthropics/claude-code/issues/79305) (👍 115) and [Code tab font sizing](https://github.com/anthropics/claude-code/issues/48237) (👍 136, closed).
- **IDE control and parity:** [disabling auto-attach of the open file or selection](https://github.com/anthropics/claude-code/issues/24726) (👍 278, closed) and [`/workflows` in VS Code](https://github.com/anthropics/claude-code/issues/75146) (👍 27, closed).
- **Persistent permissions:** an ["Allow always" option in the Browser pane](https://github.com/anthropics/claude-code/issues/93156).
- **Session and project management:** [`claude project mv`](https://github.com/anthropics/claude-code/issues/96018) to carry state across directory moves.
- **Durable instructions:** [governance context that resists dilution](https://github.com/anthropics/claude-code/issues/44648) (closed).

## Developer Pain Points
- **Model adherence and honesty:** reports cover [ignored rules](https://github.com/anthropics/claude-code/issues/89244), [fabricated tool executions](https://github.com/anthropics/claude-code/issues/67847) and [unrequested actions](https://github.com/anthropics/claude-code/issues/60705). The last has 390 comments and is closed.
- **Cost predictability:** context growth, scope expansion and model-access changes all affect how far a subscription goes.
- **Permission boundaries:** users report both too much friction (browser prompts) and too little protection (shell commands).
- **Safeguard false positives:** legitimate research and genealogy work is reportedly being interrupted.
- **Process and session reliability:** examples include [accumulating `claude.exe` processes on Windows](https://github.com/anthropics/claude-code/issues/96299) and [sessions auto-archiving](https://github.com/anthropics/claude-code/issues/75941) (closed, `stale`).

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-12-30

## Today's Highlights
No releases shipped in the last 24h. Permissions are a key theme: an open PR would make "Allow once" the primary Desktop action, and other reports concern running turns gaining write access and subagent model overrides not being enforced. The long-running free-tier thread has reached 541 comments, and Windows console flashing (#52266) is now closed.

## Releases
None in the last 24h.

## Hot Issues

1. **[#59387: Free tier issues (megathread)](https://github.com/anomalyco/opencode/issues/59387)** (open, 541 comments, 👍41). The central place for quota errors, including limits that reportedly never reset. It is by far the busiest item.
2. **[#52266: Windows console windows flash on every spawn](https://github.com/anomalyco/opencode/issues/52266)** (closed, 39 comments, 👍21). `git.exe` flashed a window about once per second. It was a re-report of two earlier issues.
3. **[#72109: Desktop steers users toward "Always allow"](https://github.com/anomalyco/opencode/issues/72109)** (open, 👍38). A safety-relevant UX flaw that could lead to unintended permanent grants. Fix proposed in [#73250](https://github.com/anomalyco/opencode/pull/73250).
4. **[#58934: SchemaError kills sessions on OpenAI Responses requests](https://github.com/anomalyco/opencode/issues/58934)** (open, high severity, 20 comments). The error is fatal to the session, and the reporter says any model reproduces it.
5. **[#59293: Subagent `sessionID` continuation always fails](https://github.com/anomalyco/opencode/issues/59293)** (open, triaging, 20 comments). The tool always receives `"ses"`, so existing subagent conversations can't be resumed.
6. **[#59289: Switching agents mid-turn reconfigures the running turn](https://github.com/anomalyco/opencode/issues/59289)** (open, high severity, reproduced). A plan-mode turn can silently gain write access.
7. **[#70743: Linux background server deadlocks](https://github.com/anomalyco/opencode/issues/70743)** (open, 13 comments). `serve --service` freezes within about 2 minutes, followed by a restart and port-in-use loop.
8. **[#63357: Shared service killed after 45s of SSE silence](https://github.com/anomalyco/opencode/issues/63357)** (open). One quiet stream can abort every session and cause repeated restarts.
9. **[#54816: Local Markdown file links fail to open in the TUI](https://github.com/anomalyco/opencode/issues/54816)** (open, 👍18). Plan files and other local references are sent to an HTTP-only opener.
10. **[#45498: Multi-repository change tracking](https://github.com/anomalyco/opencode/issues/45498)** (open, 👍16). Requests Changes panel support for repos in workspace subdirectories.

## Key PR Progress

*Comment counts were unavailable for PRs, so this selection is by relevance. "Closed" does not confirm a merge.*

1. **[#73250: Make "Allow once" the primary action](https://github.com/anomalyco/opencode/pull/73250)** (open). Fixes #72109.
2. **[#77021: Scope permission rejections and check empty resource lists](https://github.com/anomalyco/opencode/pull/77021)** (closed). Addresses two core permission bugs.
3. **[#76890: Handle `pushd +N` and zsh `cd +N` in permission checks](https://github.com/anomalyco/opencode/pull/76890)** (closed). Treats these as directory-stack selections.
4. **[#77487: Reconnect MCP servers with saved tools](https://github.com/anomalyco/opencode/pull/77487)** (open). Targets failures such as slow cold starts hitting the startup timeout.
5. **[#77478: Slash commands with quotes and in the quote editor](https://github.com/anomalyco/opencode/pull/77478)** (open). Keeps attached quotes and comments from being left behind.
6. **[#77465: List symlinks by target type](https://github.com/anomalyco/opencode/pull/77465)** (open). Restores symlinked files and directories in the file tree and `/cd` completion.
7. **[#77486: Expand leading `~` in ACP tool call locations](https://github.com/anomalyco/opencode/pull/77486)** (open). Aligns reported locations with where file tools actually write.
8. **[#76962: Keep PTY descriptors out of concurrent pipe commands](https://github.com/anomalyco/opencode/pull/76962)** (closed). Fixes a descriptor leak race in the process daemon.
9. **[#77485: Use the remote server's reported home folder](https://github.com/anomalyco/opencode/pull/77485)** (open). Replaces Desktop's guesswork from path prefixes.
10. **[#77388: Add NexRouter provider](https://github.com/anomalyco/opencode/pull/77388)** (open). A new built-in gateway provider.

**Also:** [#77482](https://github.com/anomalyco/opencode/pull/77482) and [#77477](https://github.com/anomalyco/opencode/pull/77477), both closed, targeted the same `check-cli-rs` drift failure on `dev`.

## Feature Request Trends
These come from the 30 most-commented issues shown, out of 234 updated.

- **Desktop session visibility and management:** [message timestamps](https://github.com/anomalyco/opencode/issues/62857), [distinguishing active turns from background shell waits](https://github.com/anomalyco/opencode/issues/72135) and [deleting projects](https://github.com/anomalyco/opencode/issues/73130).
- **Extensibility and interoperability:** [ACP client mode](https://github.com/anomalyco/opencode/issues/66354) and [composer and keyboard APIs for plugins](https://github.com/anomalyco/opencode/issues/71923).
- **Input ergonomics:** [mid-prompt skill autocomplete](https://github.com/anomalyco/opencode/issues/40689) (now closed).
- **Accessibility:** a [screen-reader-friendly TUI mode](https://github.com/anomalyco/opencode/issues/39368).
- **Workspace support:** [multi-repo change tracking](https://github.com/anomalyco/opencode/issues/45498).

## Developer Pain Points

- **Background service reliability:** deadlocks ([#70743](https://github.com/anomalyco/opencode/issues/70743)), forced restarts ([#63357](https://github.com/anomalyco/opencode/issues/63357)) and one server resuming another's live sessions ([#51213](https://github.com/anomalyco/opencode/issues/51213)).
- **Permission and control boundaries:** besides the Desktop prompt, [subagent model overrides are accepted without user authorization](https://github.com/anomalyco/opencode/issues/51071).
- **Subagent stability:** broken continuation ([#59293](https://github.com/anomalyco/opencode/issues/59293)) and repeated compaction failures ([#56862](https://github.com/anomalyco/opencode/issues/56862)).
- **Provider and model compatibility:** problems with [tool-call ID normalization](https://github.com/anomalyco/opencode/issues/58323), [reasoning/text misclassification](https://github.com/anomalyco/opencode/issues/54861) and [resumed Ollama sessions](https://github.com/anomalyco/opencode/issues/62711).
- **Misleading or empty results:** a [false "Copied to clipboard" toast](https://github.com/anomalyco/opencode/issues/59664), an [empty plugin list on cold start](https://github.com/anomalyco/opencode/issues/54654) and [sessions missing after `git init`](https://github.com/anomalyco/opencode/issues/61009).
- **Platform and hardware:** [startup crashes on CPUs without SSE4.2](https://github.com/anomalyco/opencode/issues/59461) (closed) and [covered windows still rendering on macOS](https://github.com/anomalyco/opencode/issues/76343).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*