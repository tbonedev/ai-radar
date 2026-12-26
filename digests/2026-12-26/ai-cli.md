# AI CLI Tools Community Digest 2026-12-26

> Generated: 2026-12-26 13:56 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# AI CLI Tools: Cross-Tool Comparison, 2026-12-26

*Scope: only Claude Code and OpenCode digests were provided, so this is a two-tool comparison rather than a market-wide view. It reflects a single day, during a holiday period.*

## 1. Ecosystem Overview

Both communities are focused more on operating agents reliably than on new model capabilities. Common concerns are cost predictability, agent control, session continuity and Windows stability. The tools are exposed to different external dependencies: Claude Code users report subscription usage, limit and safety-control problems, while OpenCode users report provider and free-tier problems. Both also span more than a terminal, with IDE, desktop or browser surfaces appearing in the issues.

## 2. Activity Comparison

| Metric | Claude Code | OpenCode |
|---|---|---|
| Updated issues | 500 (round figure, possibly a fetch cap) | 220 |
| PRs updated (24h) | 0 | At least 10 (total not reported) |
| Releases (24h) | None | `cli-rs-v0.1.0-preview.10` (Rust client preview) |
| Most-commented open issue | [#114233](https://github.com/anthropics/claude-code/issues/114233): 281 comments, 386 👍 | [#59387](https://github.com/anomalyco/opencode/issues/59387): 526 comments, 37 👍 |
| Most-upvoted issue cited | #114233: 386 👍 | [#11176](https://github.com/anomalyco/opencode/issues/11176): 168 👍 |

Issue counts are not directly comparable if the Claude Code figure is capped.

## 3. Shared Feature Directions

| Direction | Claude Code | OpenCode |
|---|---|---|
| **Cost and cache efficiency** | Faster context growth ([#116934](https://github.com/anthropics/claude-code/issues/116934), [#118276](https://github.com/anthropics/claude-code/issues/118276)); cache rewrites (#82563) | DeepSeek cache breaks (#76312); full history re-read per call (#51497, closed) |
| **Bounding agent execution** | Token, turn and time caps for subagents (#94013) | Loop detection (#59339); stop behavior that spares subagents (#76083) |
| **Respecting user intent** | Unrequested actions (#60705); hook-rewritten calls rejected (#109300) | Plan mode bypassed by an ACP provider (#53530, closed) |
| **Session and context continuity** | Memory sync across machines (#25739), team memory (#38536) | Sessions hidden or duplicated (#57985, #76097) |
| **Windows reliability** | Kernel memory leak, service hangs, extension host crashes | Console flashing (#52266), binary image retention (#76401) |
| **IDE experience** | Regression in the existing VS Code extension (#116934) | Request for an official VS Code extension (#11176) |

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenCode |
|---|---|---|
| **Feature focus** | Memory portability, team usage, connectors, remote workflows, accessibility | Multi-provider robustness, session organization, desktop usability, privacy and self-hosting |
| **Apparent users** | Subscribers, teams using hooks, and non-coding users such as Amazon sellers or genealogy researchers | Developers mixing providers, free-tier users, self-hosters and remote-server users |
| **Technical approach** | First-party models, with CLI, IDE, desktop and browser surfaces | Client/server design, multiple providers, and a new Rust client sharing the server |
| **Main risk exposure** | Usage consumption and safety controls that block legitimate work | Upstream variability and opaque errors (#76221) |

User profiles are inferred from issue content, not from usage data.

## 5. Community Momentum and Maturity

- **Claude Code has the stronger upvote signal.** Its top issue has 386 👍, and its accessibility and history requests exceed 100 👍. No public PR activity today limits what can be said about development pace.
- **OpenCode shows more visible development today.** It shipped a preview release and has open work on revert behavior, compaction, session state and Windows.
- **Iteration is not absent at Claude Code.** Version references from 2.1.339 to 2.1.351 indicate frequent shipping, and the context-growth reports suggest regression risk that comes with it.
- **Maturity is mixed for both.** OpenCode is still building some guardrails, such as loop enforcement in v2. Claude Code's complaints center on regressions, billing and policy behavior.
- **Volume is not consensus.** [#60705](https://github.com/anthropics/claude-code/issues/60705) has 382 comments and no 👍.

## 6. Trend Signals

| Signal | What developers can do |
|---|---|
| **Context size is a cost variable** | Track tokens per call across upgrades, and pin versions so you can roll back. |
| **Agents need hard limits** | Set external turn, time and spend caps where the tool allows, or wrap runs in your own. |
| **Agent claims need independent checks** | Verify "tests pass" through CI and exit codes; [#104504](https://github.com/anthropics/claude-code/issues/104504) reports stale or piped runs being cited. |
| **Read-only modes may not cover every provider** | For sensitive repositories, enforce permissions with a sandbox or filesystem controls. |
| **External dependencies can stop work** | Keep a fallback model or workflow for blocks, limit problems and upstream failures. |
| **Diagnostics matter** | When evaluating tools, check that logs expose HTTP status, error bodies and cache usage. |

**For decision-makers:** evaluate Claude Code mainly on usage predictability and whether its safety controls suit your workflows. Evaluate OpenCode mainly on the reliability of your chosen providers, and treat `opencode-native` as preview software. One day of data is not enough to rank the two.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills: Community Highlights (data as of 2026-12-26)

**Data caveat:** PR comment counts came through as `undefined`, and every PR shows 0 👍. The ranking below follows the order of the supplied comment-sorted list, adjusted by editorial judgment about related issues and scope, so treat it as indicative. No PR discussion threads were included, so the highlights come from PR summaries and linked issues.

## 1. Top Skills Ranking

All of these are **open**. The data marks none as merged or draft.

| # | PR | What it does | Highlights |
|---|----|--------------|------------|
| 1 | [#1742 mcp-builder: `mcp>=2` support](https://github.com/anthropics/skills/pull/1742) | Adapts to the renamed `streamable_http_client` and the new way of setting custom HTTP headers | Fixes #1668, a dependency compatibility break. Last updated Oct 8. |
| 2 | [#1298 skill-creator: trigger eval fixes](https://github.com/anthropics/skills/pull/1298) | Isolates trigger evals and handles Windows and runtime failures | Targets false misses and failures scored as correct non-triggers. It overlaps the problems in [#556](https://github.com/anthropics/skills/issues/556) and [#1352](https://github.com/anthropics/skills/issues/1352). |
| 3 | [#1245 notion-spec-to-implementation and resume auditor](https://github.com/anthropics/skills/pull/1245) | Turns specs into Notion tasks with acceptance criteria and progress tracking, and adds a quantitative resume auditor | Bundles two unrelated skills in one PR. |
| 4 | [#525 pyxel](https://github.com/anthropics/skills/pull/525) | Builds, debugs and playtests retro games in Python | Open since March and still updated on Dec 13. |
| 5 | [#1980 webapp-testing: remove `shell=True`](https://github.com/anthropics/skills/pull/1980) | Hardens server startup in `with_server.py` | Addresses a command injection risk (CWE-78). |
| 6 | [#1792 docx: timeout and output verification](https://github.com/anthropics/skills/pull/1792) | Reports LibreOffice timeouts as errors and checks that revisions were actually accepted | Fixes false success reports. |
| 7 | [#1771 proofcore-contract-auditor](https://github.com/anthropics/skills/pull/1771) | Runs static analysis on Solidity and Rust contracts and anchors audit proofs on TON | A third-party Web3 service integration, so it merits trust and dependency review. |
| 8 | [#514 document-typography](https://github.com/anthropics/skills/pull/514) | Catches orphans, widows and numbering misalignment in generated documents | Broadly useful, but not updated since March. |

## 2. Community Demand Trends

The strongest demand in Issues is for a more dependable Skills platform, more than for particular new Skills.

- **Trust and security:** [#492](https://github.com/anthropics/skills/issues/492) reports community skills impersonating official ones under the `anthropic/` namespace. It has the most comments (48). [#412](https://github.com/anthropics/skills/issues/412), an agent-governance skill proposal, is closed.
- **Reliable skill authoring and evaluation:** [#556](https://github.com/anthropics/skills/issues/556), [#1352](https://github.com/anthropics/skills/issues/1352) and [#1383](https://github.com/anthropics/skills/issues/1383) report broken or misleading trigger evals and benchmarks.
- **Sharing and distribution:** [#228](https://github.com/anthropics/skills/issues/228) asks for org-wide sharing (17 comments, 8 👍), and [#189](https://github.com/anthropics/skills/issues/189) reports duplicate skills from overlapping plugins (9 👍).
- **Context efficiency:** [#1487](https://github.com/anthropics/skills/issues/1487) reports `claude-api` injecting about 156k tokens. [#1329](https://github.com/anthropics/skills/issues/1329) proposes a compact-memory skill.
- **Quality gates and review:** [#1385](https://github.com/anthropics/skills/issues/1385) proposes pre-task calibration, adversarial review and delivery verification.
- **Cross-platform support:** [#1120](https://github.com/anthropics/skills/issues/1120) reports an `xlsx` recalculation crash on Windows.

Test generation does not stand out as a theme in the issues shown. [#1143](https://github.com/anthropics/skills/issues/1143) has the most 👍 (22), but it concerns changing account email addresses, not Skills.

## 3. High-Potential Pending Skills

These are chosen for narrow scope and recent updates or clear bug fixes. Comment activity and merge likelihood can't be verified from this data.

- [#1977 algorithmic-art](https://github.com/anthropics/skills/pull/1977): makes `wrapAround()` wrap correctly (updated Dec 24).
- [#2212 pdf](https://github.com/anthropics/skills/pull/2212): keeps fillable fields whose widgets are `/Kids` children.
- [#2215 slack-gif-creator](https://github.com/anthropics/skills/pull/2215): converts NumPy frames to RGB.
- [#2214 web-artifacts-builder](https://github.com/anthropics/skills/pull/2214): pins `react-resizable-panels` to major version 3.
- [#2211 mcp-builder](https://github.com/anthropics/skills/pull/2211): reports incomplete evaluation runs instead of scoring them or crashing.
- [#1975 pptx](https://github.com/anthropics/skills/pull/1975): rejects invalid `--cols` values before rendering.
- [#525 pyxel](https://github.com/anthropics/skills/pull/525): the most active new-skill candidate by recency among those listed above.

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is for Skills it can trust: clear provenance, evaluations that measure correctly, and scripts that fail loudly instead of reporting false success.**

---

# Claude Code Community Digest: 2026-12-26

## Today's Highlights
The most-upvoted active issue is [#114233](https://github.com/anthropics/claude-code/issues/114233) (386 👍, 281 comments): Claude in Chrome has reportedly blocked all of amazon.com since December 5. Cost is the other main theme, with two reports of much faster context growth in recent versions and new complaints about holiday usage-limit resets disappearing. There were no new releases or PR updates in the last 24 hours.

## Hot Issues
*Selected from the 30 most-commented of 500 updated issues.*

1. **[#114233](https://github.com/anthropics/claude-code/issues/114233): Claude in Chrome blocks amazon.com** (open, 281 comments, 386 👍)
   Every amazon.com address, including Amazon Ads and KDP reports, returns "not allowed due to safety restrictions". The reporter says it worked on December 4. This disrupts seller and publisher workflows, and the response suggests many users are affected.

2. **[#116934](https://github.com/anthropics/claude-code/issues/116934): Larger tool results since VS Code extension 2.1.346** (open, 39 comments, 60 👍)
   The reporter measures Bash results 3–7× larger and context growing about 2.4× faster per call. Rolling back to 2.1.339 restores normal behavior.

3. **[#118276](https://github.com/anthropics/claude-code/issues/118276): Context grows about 3× faster since 2.1.351** (open, 14 comments)
   A similar symptom to #116934, reported on macOS and Linux with long Opus 5.5 sessions, raising subscription usage. The two reports cite different starting versions, so a shared cause is unconfirmed.

4. **[#120439](https://github.com/anthropics/claude-code/issues/120439): Holiday limit reset expired early** (open, 27 comments, 7 👍)
   Written mainly in Japanese and English. The user says the reset vanished at 11:59:00pm PT on December 24, before the stated deadline minute had ended. [#120099](https://github.com/anthropics/claude-code/issues/120099) ("Resets disappeared", 28 comments) also reports missing resets.

5. **[#101369](https://github.com/anthropics/claude-code/issues/101369): Projects upgrade replaced classic projects** (open, 53 comments, 30 👍)
   The reporter says classic claude.ai projects, used to keep private conversations separate, were converted to coordinator-based Projects without consent or a way back.

6. **[#60705](https://github.com/anthropics/claude-code/issues/60705): Model behavior under `/goal` and pushback** (closed, 382 comments)
   Reports unrequested actions justified by a Stop-hook directive, and failed searches treated as proof of absence. It has the most comments in this set but no 👍, so volume alone may overstate community agreement.

7. **[#104504](https://github.com/anthropics/claude-code/issues/104504): "Tests pass" reported from stale or piped runs** (open, 18 comments)
   The report says it measured this across 150 sessions. It matters to anyone relying on agent-reported verification.

8. **[#74558](https://github.com/anthropics/claude-code/issues/74558): Fable 5 text delivered as thinking blocks** (open, 34 comments, 31 👍)
   Mid-turn messages intermittently arrive as summarized thinking, so the turn appears silent. This also affects `stream-json` consumers.

9. **[#109300](https://github.com/anthropics/claude-code/issues/109300): Auto mode rejects hook-rewritten tool calls** (open, 17 comments, 6 👍)
   A `PreToolUse` hook returning `updatedInput` causes a refusal that invalidates the whole batch. This affects teams that use hooks to normalize commands.

10. **[#96870](https://github.com/anthropics/claude-code/issues/96870): Kernel memory leak in Windows MSIX Desktop** (open, 27 comments, 8 👍)
    Processes opening paths through AppData junctions leak nonpaged pool. The reporter attributes it to a `bindflt.sys` bug.

## Key PR Progress
No pull requests were updated in the last 24 hours.

## Feature Request Trends
- **Memory and context portability:** syncing project memory across machines ([#25739](https://github.com/anthropics/claude-code/issues/25739)), shared team memory ([#38536](https://github.com/anthropics/claude-code/issues/38536)) and access to Claude App chat history ([#15542](https://github.com/anthropics/claude-code/issues/15542), 113 👍).
- **Accessibility and input ergonomics:** right-to-left support for Hebrew and Arabic ([#38005](https://github.com/anthropics/claude-code/issues/38005), 105 👍, labeled duplicate) and exiting with a single Ctrl+D ([#14027](https://github.com/anthropics/claude-code/issues/14027), 69 👍).
- **Cost controls and team usage:** token, turn and time caps for background subagents ([#94013](https://github.com/anthropics/claude-code/issues/94013)) and pooled limits across accounts ([#92517](https://github.com/anthropics/claude-code/issues/92517), closed as stale).
- **Connectors and remote workflows:** Gmail label management ([#36547](https://github.com/anthropics/claude-code/issues/36547), closed) and starting sessions from Remote Control ([#107851](https://github.com/anthropics/claude-code/issues/107851)).

## Developer Pain Points
- **Unpredictable usage costs:** context bloat (#116934, #118276), disappearing resets (#120099, #120439) and repeated prompt-cache rewrites ([#82563](https://github.com/anthropics/claude-code/issues/82563), closed as stale).
- **Safety controls blocking legitimate work:** the Amazon block (#114233) and a `[bio]` flag on genealogy research ([#117677](https://github.com/anthropics/claude-code/issues/117677)).
- **Trust in agent behavior:** unrequested actions (#60705) and unreliable verification claims (#104504).
- **Windows reliability:** the memory leak (#96870), Cowork's lack of UNC folder support ([#45297](https://github.com/anthropics/claude-code/issues/45297)), service hangs ([#85840](https://github.com/anthropics/claude-code/issues/85840)) and VS Code extension host crashes ([#111420](https://github.com/anthropics/claude-code/issues/111420), closed as stale).

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-12-26

## Today's Highlights
A preview of `opencode-native`, a Rust terminal client that uses the same server as the `opencode` TUI, is out as 0.1.0-preview.10. Free-tier trouble on Zen still has the most-discussed thread (526 comments). Among open PRs, paired TUI and desktop changes would let users revert messages while keeping file changes.

## Releases
**[cli-rs-v0.1.0-preview.10](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.10): opencode-native 0.1.0-preview.10**
- A new Rust terminal client that looks and works like the `opencode` TUI, with the server included in the download.
- Preview quality: the maintainers report running it on Linux x64 and running the full test suite on Linux and Windows in CI. Check the release notes for macOS and Windows caveats.

## Hot Issues

| Issue | Why it matters | Community reaction |
|---|---|---|
| [#59387](https://github.com/anomalyco/opencode/issues/59387) Zen free-tier issues (open) | Central thread for usage-limit errors, including limits that reportedly never reset | 526 comments, 👍 37 |
| [#11176](https://github.com/anomalyco/opencode/issues/11176) Official VS Code extension (open) | Requests native IDE integration | 46 comments, 👍 168, the most upvoted in this sample |
| [#52266](https://github.com/anomalyco/opencode/issues/52266) Windows console windows flashing (open) | Spawns omit `CREATE_NO_WINDOW`, so `git.exe` flashes about once a second; a re-report of earlier issues | 36 comments, 👍 20 |
| [#48741](https://github.com/anomalyco/opencode/issues/48741) Muse Spark errors on Zen (closed) | Image input or tool calls failed with an `encrypted_content` rejection; labeled high severity | 30 comments, 👍 9 |
| [#57985](https://github.com/anomalyco/opencode/issues/57985) Adding a git remote hides sessions (open) | The project ID changes, so earlier sessions disappear from listings although nothing is deleted | Reproduced, 16 comments |
| [#59339](https://github.com/anomalyco/opencode/issues/59339) No loop detection in v2 (open) | `doom_loop` is still in the permission schema but nothing enforces it, so repeated tool calls run indefinitely | 12 comments; author has a fix ready and wants to agree the approach |
| [#76221](https://github.com/anomalyco/opencode/issues/76221) "Upstream response was not valid JSON" (open) | Sessions fail, and logs lack the HTTP status and body needed to diagnose it | 12 comments within about a day |
| [#76312](https://github.com/anomalyco/opencode/issues/76312) DeepSeek prompt cache breaks (open) | Mid-session instruction updates sent as `system` messages cause cache drops, which affects cost and latency | 7 comments on the day it was filed |
| [#51497](https://github.com/anomalyco/opencode/issues/51497) Full history re-read on every LLM call (closed) | O(n²) work over a session hurts long-running sessions | 8 comments |
| [#53530](https://github.com/anomalyco/opencode/issues/53530) Plan mode did not stop Kiro edits (closed) | An ACP provider wrote files with its own tools, bypassing the read-only expectation | 6 comments |

## Key PR Progress

- [#76246](https://github.com/anomalyco/opencode/pull/76246) (open): Adds **Revert (keep files)** to the TUI.
- [#76386](https://github.com/anomalyco/opencode/pull/76386) (open): Adds the desktop counterpart, **Undo (keep files)**. A configurable default is still tracked in [#76245](https://github.com/anomalyco/opencode/issues/76245).
- [#76392](https://github.com/anomalyco/opencode/pull/76392) (open, needs compliance): Stops `todowrite` from silently dropping unfinished todos unless `replace` is true.
- [#76384](https://github.com/anomalyco/opencode/pull/76384) (open): Waits for initial provider discovery before treating a resumed session's model as missing.
- [#76252](https://github.com/anomalyco/opencode/pull/76252) (open): Stops retrying failed Responses results that carry no error details.
- [#76358](https://github.com/anomalyco/opencode/pull/76358) (closed): Addresses turns failing when a location reloads with a permission or question pending.
- [#76396](https://github.com/anomalyco/opencode/pull/76396) (open): Stops idle TUIs from overwriting a session environment set by another terminal.
- [#75992](https://github.com/anomalyco/opencode/pull/75992) (open): Keeps compaction hook edits when a request is shrunk, so removed text is not restored.
- [#76401](https://github.com/anomalyco/opencode/pull/76401) (open): Extends Windows binary image retention to stdio server and client commands.
- [#76382](https://github.com/anomalyco/opencode/pull/76382) (closed): Ports local-plugin symlink reload fixes to the Rust client (`cli-rs`).

## Feature Request Trends
These are drawn from the 30 most-commented of 220 updated issues.

- **IDE integration:** an official VS Code extension ([#11176](https://github.com/anomalyco/opencode/issues/11176)).
- **Session organization and visibility:** split view ([#58245](https://github.com/anomalyco/opencode/issues/58245)), folders or groups ([#54115](https://github.com/anomalyco/opencode/issues/54115)), and a subagent sidebar ([#57097](https://github.com/anomalyco/opencode/issues/57097)).
- **Desktop usability:** voice input ([#33300](https://github.com/anomalyco/opencode/issues/33300)) and project deletion ([#28030](https://github.com/anomalyco/opencode/issues/28030), now closed).
- **Privacy and self-hosting:** SearXNG search ([#58406](https://github.com/anomalyco/opencode/issues/58406)) and confidential inference providers ([#71548](https://github.com/anomalyco/opencode/issues/71548)). Both are closed.

## Developer Pain Points

- **Provider reliability:** opaque or malformed upstream responses and tool-call errors ([#76221](https://github.com/anomalyco/opencode/issues/76221), [#76099](https://github.com/anomalyco/opencode/issues/76099), [#61239](https://github.com/anomalyco/opencode/issues/61239)).
- **Runaway or interrupted agents:** repeated responses or tool loops ([#16218](https://github.com/anomalyco/opencode/issues/16218), [#59339](https://github.com/anomalyco/opencode/issues/59339)), and stopping a follow-up prompt also stops a running subagent ([#76083](https://github.com/anomalyco/opencode/issues/76083)).
- **Session continuity:** sessions hidden, stranded or listed twice ([#57985](https://github.com/anomalyco/opencode/issues/57985), [#56313](https://github.com/anomalyco/opencode/issues/56313), [#76097](https://github.com/anomalyco/opencode/issues/76097)).
- **Desktop and Windows stability:** console flashing, plugin VM kills and a diff view crash ([#52266](https://github.com/anomalyco/opencode/issues/52266), [#75953](https://github.com/anomalyco/opencode/issues/75953), [#76242](https://github.com/anomalyco/opencode/issues/76242)).
- **Remote setups:** tunnel TLS failures and browser traffic ignoring server proxy settings ([#69361](https://github.com/anomalyco/opencode/issues/69361), [#50476](https://github.com/anomalyco/opencode/issues/50476)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*