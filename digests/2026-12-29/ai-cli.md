# AI CLI Tools Community Digest 2026-12-29

> Generated: 2026-12-29 15:35 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# AI CLI Tools: Cross-Tool Comparison, 2026-12-29

**Scope:** only Claude Code and OpenCode digests were provided, so this covers those two and isn't an ecosystem-wide ranking.

## 1. Ecosystem Overview
In both communities, much of today's discussion is about operating agents reliably more than about adding capabilities. Permission and safety controls are a shared sore point, failing in different ways: Claude Code users report legitimate work being blocked, while OpenCode users report risky actions getting through. Usage limits and quotas draw heavy discussion in both. Desktop apps, background processes and possible data loss also feature in each.

## 2. Activity Comparison

| Metric | Claude Code | OpenCode |
|---|---|---|
| Issues updated | 500 (possibly a fetch cap) | 205 |
| PRs updated | 3 | Total not stated (10 highlighted) |
| Release today | None | v2.7.0 |
| Busiest thread | [#114233](https://github.com/anthropics/claude-code/issues/114233), 295 comments, 401 👍 | [#59387](https://github.com/anomalyco/opencode/issues/59387), 535 comments, 38 👍 |

## 3. Shared Feature Directions

| Need | Claude Code | OpenCode |
|---|---|---|
| **Predictable permissions and safety** | Explainable, narrower blocking ([#114233](https://github.com/anthropics/claude-code/issues/114233), [#120525](https://github.com/anthropics/claude-code/issues/120525)) | Tighter enforcement ([#66771](https://github.com/anomalyco/opencode/issues/66771), [#54524](https://github.com/anomalyco/opencode/issues/54524), closed) |
| **Protection against data loss** | Project files wiped, cause uncertain ([#118294](https://github.com/anthropics/claude-code/issues/118294)) | Revert discards other sessions' changes ([#54026](https://github.com/anomalyco/opencode/issues/54026)) |
| **Clear usage limits** | Missing resets, inaccurate token logs ([#120099](https://github.com/anthropics/claude-code/issues/120099), [#100830](https://github.com/anthropics/claude-code/issues/100830), closed) | Quota errors and limits that reportedly never reset ([#59387](https://github.com/anomalyco/opencode/issues/59387)) |
| **Model and subagent control** | Automatic model and effort routing ([#43326](https://github.com/anthropics/claude-code/issues/43326)); custom subagent as main agent ([#78143](https://github.com/anthropics/claude-code/issues/78143)) | Per-prompt subagent model and reasoning selection ([#77182](https://github.com/anomalyco/opencode/pull/77182), open) |
| **Stable long-running sessions** | Forced re-logins, `fseventsd` runaway ([#89812](https://github.com/anthropics/claude-code/issues/89812), [#98769](https://github.com/anthropics/claude-code/issues/98769)) | MCP retry failures, restart loops ([#52237](https://github.com/anomalyco/opencode/issues/52237), [#63357](https://github.com/anomalyco/opencode/issues/63357)) |

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenCode |
|---|---|---|
| **Feature focus in today's data** | Workflow control, context loading, approval strength | Programmability (Code Mode API access), plugins, multi-server and Desktop behavior |
| **Model approach** | Anthropic models, with safeguards that users encounter directly | Multiple providers, including DeepSeek, Gemini/Vertex and local OpenAI-compatible servers |
| **Apparent users** (inferred from reports) | Developers, plus business and research uses such as Amazon publishing and genealogy | Developers who mix providers, use free or Go tiers, or run local models |
| **Characteristic risk** | Policy decisions that users can't inspect or override easily | Integration surface across providers, operating systems and a shared background service |

## 5. Community Momentum & Maturity
- **Claude Code** has the larger issue volume and the stronger endorsement signal in its top thread. Public PR activity is thin and centers on repo automation. That doesn't measure internal development speed.
- **OpenCode** shows faster visible iteration, with a release and a range of open and closed PRs covering caching, search, sync and provider fixes.
- **Maturity:** neither looks settled. Both have open reports touching data safety. Comment counts alone can mislead, since megathreads and long-running reports inflate them.

## 6. Trend Signals
These are early signals from one day and two tools.

- **Don't rely on permission scanners as a sandbox.** Run agents in containers or VMs with limited filesystem access, especially on Windows.
- **Protect work outside the tool.** Commit often, and isolate concurrent sessions in separate worktrees. Check what a revert will touch before using it.
- **Make refusals actionable.** If you build agents, return the rule that fired and a way to appeal or override, not only a category.
- **Verify cost data independently.** Claude Code's subagent transcripts have undercounted output tokens, so reconcile logs against provider billing.
- **Treat prompt-cache stability as a design constraint.** OpenCode's [#76312](https://github.com/anomalyco/opencode/issues/76312) and [#68391](https://github.com/anomalyco/opencode/pull/68391) show that injected messages can affect cost and latency.
- **Treat issue threads as untrusted input.** Claude Code's repo saw comments posing as fixes that carried malicious PowerShell ([#115627](https://github.com/anthropics/claude-code/pull/115627)). Don't let people or agents run them unread.

**For tool selection:** if provider flexibility and scriptability matter most, evaluate OpenCode, and test its permission and revert behavior first. If you are standardizing on Anthropic models, evaluate Claude Code, and test your real workflows against its blocklists and safeguards first.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (data as of 2026-12-29)

**Data caveat:** PR comment counts came through as `undefined`, so the PRs can't be ranked by discussion volume. The ranking below follows the feed's order, which is meant to be by comments. Highlights come from PR descriptions and related issues, not comment threads. All listed PRs are open; draft status isn't given.

## 1. Top Skills Ranking

| # | PR | What it does | Highlights | Status |
|---|---|---|---|---|
| 1 | [#1742 mcp-builder](https://github.com/anthropics/skills/pull/1742) | Supports `mcp>=2` streamable HTTP and custom headers | Fixes a breaking SDK rename (#1668) | Open |
| 2 | [#1298 skill-creator](https://github.com/anthropics/skills/pull/1298) | Isolates trigger evals and handles Windows and runtime failures | Addresses false misses and failures scored as non-triggers, themes also raised in [#1352](https://github.com/anthropics/skills/issues/1352) and [#1383](https://github.com/anthropics/skills/issues/1383) | Open |
| 3 | [#1245 Notion spec and résumé auditor](https://github.com/anthropics/skills/pull/1245) | Adds two skills; the first turns specs into Notion implementation tasks | Workflow automation from planning to code | Open |
| 4 | [#525 pyxel](https://github.com/anthropics/skills/pull/525) | Builds, debugs and playtests retro games in Python | Open since March, updated in December | Open |
| 5 | [#2045 webapp-testing](https://github.com/anthropics/skills/pull/2045) | Kills the whole process group to stop orphaned dev servers | Fixes leaks on repeated, interrupted or timed-out test runs | Open |
| 6 | [#2019 xlsx](https://github.com/anthropics/skills/pull/2019) | Detects external links hidden behind scoped names and aliases | Closes false negatives (#2013) | Open |
| 7 | [#1980 webapp-testing](https://github.com/anthropics/skills/pull/1980) | Removes `shell=True` from `with_server.py` | Targets command injection risk; edits the same script as #2045, so the two may need reconciling | Open |

## 2. Community Demand Trends

- **Trust and provenance:** [#492](https://github.com/anthropics/skills/issues/492) reports community skills posing as official under the `anthropic/` namespace. It is the most-commented issue shown (48).
- **Sharing and packaging:** users want [org-wide skill sharing](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍) and an end to [duplicate plugin content](https://github.com/anthropics/skills/issues/189) (9 👍).
- **Reliable skill evaluation:** trigger evals reportedly return [0% trigger rates](https://github.com/anthropics/skills/issues/556) or [false negatives under parallelism](https://github.com/anthropics/skills/issues/1352).
- **Context efficiency:** requests cover [compact agent memory](https://github.com/anthropics/skills/issues/1329) and curbing the [~156k-token `claude-api` injection](https://github.com/anthropics/skills/issues/1487).
- **Quality and governance:** proposals include a [reasoning quality gate pipeline](https://github.com/anthropics/skills/issues/1385). An earlier [agent governance proposal](https://github.com/anthropics/skills/issues/412) is closed.
- **Cross-platform support:** [`xlsx` recalculation crashes on Windows](https://github.com/anthropics/skills/issues/1120).

[#1143](https://github.com/anthropics/skills/issues/1143), about changing account email, has the most 👍 (22) but isn't a Skills request, so it is excluded above.

## 3. High-Potential Pending Skills

These are my picks based on narrow scope and recent updates, not on comment activity or maintainer signals. Most are fixes to existing skills rather than new ones.

- [#1976](https://github.com/anthropics/skills/pull/1976): correct `textarea` and `select` reporting in `webapp-testing` (updated 12-29)
- [#2045](https://github.com/anthropics/skills/pull/2045): dev server cleanup (12-27)
- [#2019](https://github.com/anthropics/skills/pull/2019): `xlsx` external link detection (12-26)
- [#1977](https://github.com/anthropics/skills/pull/1977): working `wrapAround()` in `algorithmic-art` (12-24)
- [#2215](https://github.com/anthropics/skills/pull/2215): RGB conversion in `slack-gif-creator` (12-22)
- [#2214](https://github.com/anthropics/skills/pull/2214): dependency pin in `web-artifacts-builder` (12-22)
- [#2212](https://github.com/anthropics/skills/pull/2212): keeps fillable PDF fields that were being skipped (12-22)
- [#2211](https://github.com/anthropics/skills/pull/2211): reports incomplete `mcp-builder` evaluation runs (12-22)

## 4. Skills Ecosystem Insight

The community's strongest demand appears to be for **Skills it can trust**: clear provenance, scripts that don't fail silently, and evaluations that accurately show whether a skill works.

---

# Claude Code Community Digest: 2026-12-29

## Today's Highlights
The most-upvoted issue in today's sample is Claude in Chrome blocking all of amazon.com since December 5 ([#114233](https://github.com/anthropics/claude-code/issues/114233): 295 comments, 401 👍). Usage limits, safeguard false positives and auto mode refusals also feature. There were no new releases, and only three PRs saw updates, mostly about hardening the repo's issue automation.

## Hot Issues

1. **[#114233](https://github.com/anthropics/claude-code/issues/114233): Claude in Chrome blocks amazon.com** (open)
   Amazon Ads, KDP reports and product pages are refused as "not allowed due to safety restrictions". The reporter says this worked through December 4. It blocks real business workflows.

2. **[#120099](https://github.com/anthropics/claude-code/issues/120099): "Resets disappeared"** (open, 61 comments, 20 👍)
   A usage and cost complaint filed on December 23 that has drawn discussion quickly. The available summary doesn't describe the behavior in detail.

3. **[#95539](https://github.com/anthropics/claude-code/issues/95539): All naver.com domains blocked** (open, 28 comments, 29 👍)
   Korea's primary web portal is reportedly caught by the default safety blocklist, while daum.net and tistory.com are not. Together with #114233, it points to concern about domain-level false positives.

4. **[#89812](https://github.com/anthropics/claude-code/issues/89812): Linux Desktop forces near-daily re-login** (open, 28 comments)
   `session_stale_relogin` interrupts work, and Cowork folder-access grants can ask for sign-in twice.

5. **[#117677](https://github.com/anthropics/claude-code/issues/117677): `[bio]` safeguard stops genealogy work** (open, 13 comments, 8 👍)
   The reporter says reviewing early-1900s county probate records was flagged on Opus 5.5 and Fable 5.2, repeatedly since December 15.

6. **[#120525](https://github.com/anthropics/claude-code/issues/120525): Auto mode refusals under shifting category names** (open)
   Routine `start_session` calls were refused under different categories, then later accepted. With only a category as explanation, users can't act on the refusal.

7. **[#118294](https://github.com/anthropics/claude-code/issues/118294): Project files wiped, possibly via junctions/symlinks** (open, 8 comments)
   The report is brief and the cause is uncertain (the title itself asks "junction?"). The potential data loss makes it worth watching.

8. **[#98769](https://github.com/anthropics/claude-code/issues/98769): macOS `fseventsd` runaway on agent-heavy machines** (open, 25 comments)
   The report describes 24 GB of memory use and a CPU core pinned for days, and says Claude Code can block on it at startup. Today's update says the macOS-side cause is known (not confirmed by Apple) and corrects part of the original report.

9. **[#100830](https://github.com/anthropics/claude-code/issues/100830): Subagent transcripts undercount output tokens** (closed)
   Final usage entries are usually missing since 2.1.280, which affects anyone doing cost accounting from JSONL logs. [#97763](https://github.com/anthropics/claude-code/issues/97763), also closed, reports a related symptom.

10. **[#43326](https://github.com/anthropics/claude-code/issues/43326): Auto-select model and effort by task complexity** (open, 89 👍)
    Users want to stop switching `/model` and `/effort` by hand.

## Key PR Progress
Only three PRs were updated in the last 24 hours, so there are fewer than ten to report.

- **[#121251](https://github.com/anthropics/claude-code/pull/121251): Restrict triage and dedupe bots to helper scripts** (open)
  A hook limits each job's Bash use to its own approved scripts.
- **[#115627](https://github.com/anthropics/claude-code/pull/115627): Workflow to hide malware comments** (closed)
  It targets comments that pose as bug fixes but carry PowerShell commands that download and run scripts. **Don't run commands pasted into issue replies without reading them.** The data doesn't show whether this PR was merged.
- **[#116004](https://github.com/anthropics/claude-code/pull/116004): Stricter flag validation in `gh.sh`** (closed)
  It rejects missing values and values starting with `-`, and requires a number for `--comments` in searches.

## Feature Request Trends
These come from the 30 most-commented issues shown, not all 500.

- **Automatic model and effort routing:** [#43326](https://github.com/anthropics/claude-code/issues/43326), [#27665](https://github.com/anthropics/claude-code/issues/27665)
- **Finer workflow control:** choosing a worktree base branch ([#23622](https://github.com/anthropics/claude-code/issues/23622), 90 👍) and running a custom subagent as the main agent in VS Code ([#78143](https://github.com/anthropics/claude-code/issues/78143))
- **Smarter context loading:** topic-triggered `.claude/rules/` ([#87804](https://github.com/anthropics/claude-code/issues/87804), closed)
- **Less startup friction:** skipping the development-channels confirmation ([#42486](https://github.com/anthropics/claude-code/issues/42486))
- **Stronger approval for privileged actions:** phone security key or passkey for `sudo` ([#113357](https://github.com/anthropics/claude-code/issues/113357))

## Developer Pain Points
- **Opaque or overbroad blocking:** site blocklists, model safeguards and auto mode refusals stop legitimate work. See also [#98169](https://github.com/anthropics/claude-code/issues/98169) (closed).
- **Cost and usage visibility:** reports cover missing resets, faster limit drain ([#108534](https://github.com/anthropics/claude-code/issues/108534), closed) and inaccurate token logs.
- **Model behavior consistency:** long-running reports describe recurring errors and user rules not preventing them ([#69044](https://github.com/anthropics/claude-code/issues/69044), [#60705](https://github.com/anthropics/claude-code/issues/60705), closed). Both have many comments but no 👍, so comment volume may overstate how widely they are shared.
- **Desktop and IDE friction:** examples include inline LaTeX not rendering ([#102139](https://github.com/anthropics/claude-code/issues/102139)), diffs opening in a new editor group ([#116023](https://github.com/anthropics/claude-code/issues/116023)) and browser tab groups vanishing in Vivaldi ([#107896](https://github.com/anthropics/claude-code/issues/107896)).

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-12-29

## Today's Highlights
**v2.7.0** lets Code Mode scripts call allowlisted OpenCode API routes. Free-tier problems remain the busiest thread (535 comments), and several open reports raise reliability and data-safety concerns: a revert that discards other sessions' work, a Windows shell command that can recursively delete a drive root, and a shared service that restarts in a loop.

## Releases
**[v2.7.0](https://github.com/anomalyco/opencode/releases/tag/v2.7.0)**
- **Call OpenCode from Code Mode:** scripts can use `fetch("opencode:///api/...")` against allowlisted routes, controlled by the new `opencode_api` permission ([#76688](https://github.com/anomalyco/opencode/pull/76688), [#76081](https://github.com/anomalyco/opencode/pull/76081)).

The release notes in the source data are truncated, so there may be other changes.

## Hot Issues
1. **[#59387](https://github.com/anomalyco/opencode/issues/59387): Free tier issues megathread** (open, 535 comments, 38 👍). The central place for quota errors, including limits that reportedly never reset.
2. **[#52266](https://github.com/anomalyco/opencode/issues/52266): Console windows flashing on Windows** (closed, 38 comments, 21 👍). Spawned processes such as `git.exe` opened a black window about once a second. It was a re-report of earlier issues.
3. **[#50155](https://github.com/anomalyco/opencode/issues/50155): DeepSeek V4 Flash needs a missing privacy setting** (closed, 29 comments, 17 👍). Paying Go subscribers were told to select "Global" regions but could not find the option.
4. **[#52237](https://github.com/anomalyco/opencode/issues/52237): Failed remote MCP servers are never retried** (open, 27 comments). A sleep/wake cycle can leave servers in `failed` until the background service restarts.
5. **[#52941](https://github.com/anomalyco/opencode/issues/52941): Desktop shows stale files after agent edits** (open, reproduced, 22 comments). The file tree and preview can mislead users reviewing changes.
6. **[#54026](https://github.com/anomalyco/opencode/issues/54026): Revert restores the whole worktree** (open, high severity). Reverting one message can silently discard other sessions' uncommitted changes.
7. **[#66771](https://github.com/anomalyco/opencode/issues/66771): Nested-shell quoting bypasses the permission scanner** (open). On Windows PowerShell 5.1, a `cmd /c "rmdir ..."` command can end up recursively deleting the drive root.
8. **[#63357](https://github.com/anomalyco/opencode/issues/63357): Shared service killed after 45s of SSE silence** (open, 10 comments). This aborts every session and can cause repeated restarts.
9. **[#54524](https://github.com/anomalyco/opencode/issues/54524): Default `external_directory` rule never prompts** (closed, 10 👍). Writes outside the worktree completed silently under default permissions.
10. **[#76312](https://github.com/anomalyco/opencode/issues/76312): Instruction updates break DeepSeek prompt caching** (closed, 9 comments). Mid-conversation system messages caused cache drops, which affects cost and latency.

## Key PR Progress
1. **[#68391](https://github.com/anomalyco/opencode/pull/68391)** (open): keeps messages appended by plugin hooks out of the cached prompt prefix.
2. **[#76432](https://github.com/anomalyco/opencode/pull/76432)** (open): shares pending questions across local servers, so a standalone TUI is not left with an unanswerable prompt.
3. **[#77194](https://github.com/anomalyco/opencode/pull/77194)** (open): makes `plugin list`, `check` and `update` wait for plugins to load in a cold location. This matches the symptom in [#54654](https://github.com/anomalyco/opencode/issues/54654).
4. **[#77173](https://github.com/anomalyco/opencode/pull/77173)** (open): fixes absolute glob patterns never matching in search tools.
5. **[#77196](https://github.com/anomalyco/opencode/pull/77196)** (open): adds per-device push delivery outcomes so plugins can judge whether a retry might duplicate an alert.
6. **[#77182](https://github.com/anomalyco/opencode/pull/77182)** (open): lets users tag specific subagent models and reasoning variants in prompts.
7. **[#68061](https://github.com/anomalyco/opencode/pull/68061)** (open): adds syntax highlighting for commands in permission prompts.
8. **[#70950](https://github.com/anomalyco/opencode/pull/70950)** (closed): stops retrying deterministic chat template errors from local OpenAI-compatible servers.
9. **[#70707](https://github.com/anomalyco/opencode/pull/70707)** (closed): fixes Gemini/Vertex rejecting requests that combine cached content with system instructions or tools.
10. **[#77169](https://github.com/anomalyco/opencode/pull/77169)** (closed): reopens IndexedDB after iOS Safari or WebKit drops the connection, so browser saves recover without a reload.

## Feature Request Trends
These are based on the 30 most-commented of 205 updated issues.
- **Organizing projects and sessions in Desktop:** grouping tabs by project ([#44589](https://github.com/anomalyco/opencode/issues/44589), 23 👍), named project groups ([#39284](https://github.com/anomalyco/opencode/issues/39284)), creating folders from the picker ([#54847](https://github.com/anomalyco/opencode/issues/54847)) and hiding projects ([#72162](https://github.com/anomalyco/opencode/issues/72162)).
- **Visibility into session state:** message timestamps ([#62857](https://github.com/anomalyco/opencode/issues/62857)) and separating active turns from background-shell waits ([#72135](https://github.com/anomalyco/opencode/issues/72135)).
- **Multi-repository workspaces:** change tracking across subdirectories ([#45498](https://github.com/anomalyco/opencode/issues/45498), 16 👍).
- **Multimodal input:** native video and audio context ([#10531](https://github.com/anomalyco/opencode/issues/10531), 17 👍, now closed).

## Developer Pain Points
- **Free and Go tier access:** confusing limits and errors ([#59387](https://github.com/anomalyco/opencode/issues/59387), [#59857](https://github.com/anomalyco/opencode/issues/59857)), plus free models failing when `shell` or `read` is denied ([#51241](https://github.com/anomalyco/opencode/issues/51241)).
- **Background service fragility:** dead MCP connections ([#52237](https://github.com/anomalyco/opencode/issues/52237)), restart loops ([#63357](https://github.com/anomalyco/opencode/issues/63357)) and orphaned background scripts ([#76989](https://github.com/anomalyco/opencode/issues/76989)).
- **Stuck sessions:** compaction livelocks on small context windows ([#69634](https://github.com/anomalyco/opencode/issues/69634)) and endless reasoning that blocks queued input ([#70356](https://github.com/anomalyco/opencode/issues/70356)).
- **Desktop and TUI stability, especially on Windows:** tray-restore crashes ([#76198](https://github.com/anomalyco/opencode/issues/76198)) and drag-selection freezes ([#51056](https://github.com/anomalyco/opencode/issues/51056)).
- **Trust in file and permission safety:** see [#54026](https://github.com/anomalyco/opencode/issues/54026), [#66771](https://github.com/anomalyco/opencode/issues/66771) and [#54524](https://github.com/anomalyco/opencode/issues/54524).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*