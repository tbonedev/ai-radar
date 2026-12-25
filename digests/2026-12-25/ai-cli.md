# AI CLI Tools Community Digest 2026-12-25

> Generated: 2026-12-25 14:29 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# AI CLI Tools Comparison: 2026-12-25

*Covers Claude Code and OpenCode only, the two digests provided. Comment and 👍 counts are cumulative totals.*

## 1. Ecosystem Overview

Both communities are focused more on reliability, cost and access than on new capabilities today. Neither shipped a release in the last 24 hours, which may partly reflect the holiday, though one day of data can't show that. The problems that recur in both are limits and billing, MCP behavior, subagent control, lost sessions or work, and desktop stability. Their PR activity differs sharply: OpenCode shows many small fixes, while Claude Code's public repo had one updated PR.

## 2. Activity Comparison

| Metric | Claude Code | OpenCode |
|---|---|---|
| Issues updated | 500 (possibly a fetch cap) | Total not reported |
| PRs updated | 1 (closed, merge status unknown) | Total not reported; 13 highlighted |
| Release today | None | None |
| Most-commented issue | [#60705](https://github.com/anthropics/claude-code/issues/60705): 380 comments, 👍 0 (closed) | [#59387](https://github.com/anomalyco/opencode/issues/59387): 522 comments, 👍 37 (open) |
| Most-upvoted item cited | [#42700](https://github.com/anthropics/claude-code/issues/42700): 👍 110 | [#6231](https://github.com/anomalyco/opencode/issues/6231): 👍 250 (closed) |

## 3. Shared Feature Directions

| Theme | Claude Code | OpenCode |
|---|---|---|
| **MCP lifecycle and context** | Session ID for MCP servers ([#41836](https://github.com/anthropics/claude-code/issues/41836)); local server timeouts ([#92758](https://github.com/anthropics/claude-code/issues/92758)) | OAuth re-registration ([#76199](https://github.com/anomalyco/opencode/pull/76199)); process multiplication ([#37844](https://github.com/anomalyco/opencode/issues/37844)) |
| **Subagent control and visibility** | 8,000-token output cap ([#78460](https://github.com/anthropics/claude-code/issues/78460), closed as stale); stuck background agents ([#75314](https://github.com/anthropics/claude-code/issues/75314)) | Session resume fails ([#59293](https://github.com/anomalyco/opencode/issues/59293)); usage reporting for ACP clients ([#76175](https://github.com/anomalyco/opencode/pull/76175)) |
| **Limits and billing** | Vanished holiday reset ([#120439](https://github.com/anthropics/claude-code/issues/120439)); token waste | Free-tier megathread; declined payments ([#45278](https://github.com/anomalyco/opencode/issues/45278)) |
| **Protecting user work** | Broad `pkill` closed GUI apps ([#100684](https://github.com/anthropics/claude-code/issues/100684)); missing sessions ([#110449](https://github.com/anthropics/claude-code/issues/110449)) | Revert discards parallel work ([#54026](https://github.com/anomalyco/opencode/issues/54026)); history hidden ([#57985](https://github.com/anomalyco/opencode/issues/57985)) |
| **Extensibility correctness** | Hook-rewritten calls refused ([#109300](https://github.com/anthropics/claude-code/issues/109300)) | v2 text transforms ([#53019](https://github.com/anomalyco/opencode/issues/53019)); stale plugins ([#52240](https://github.com/anomalyco/opencode/issues/52240)) |
| **Model output handling** | Text arrives as thinking blocks ([#74558](https://github.com/anthropics/claude-code/issues/74558)) | Tool calls arrive as chat text ([#50206](https://github.com/anomalyco/opencode/issues/50206)) |

The shared themes don't imply shared root causes.

## 4. Differentiation Analysis

The audience and strategy points below are inferences from issue content.

| Dimension | Claude Code | OpenCode |
|---|---|---|
| **Feature focus** | Autonomy (auto mode, `/goal`), Remote Control, Cowork, voice and accessibility | Provider breadth, local models, plugin API, ACP, desktop model picking |
| **Likely users** | Subscribers and organizations working across terminal, desktop, mobile and browser | Developers who want model choice, including self-hosted and free-tier users |
| **Technical approach** | First-party product tied to Anthropic models, with hooks and MCP for extension | Multi-provider client with a v2 plugin architecture |
| **Characteristic risk** | Classifier and permission behavior that is hard to predict | Compatibility failures across providers |

## 5. Community Momentum & Maturity

- **OpenCode shows stronger visible iteration.** Its PRs cover OAuth, undo, shell processes, frame limits and Code Mode. Several bugs have two competing PRs, which suggests willing contributors but also duplicated effort and triage load.
- **Claude Code shows high issue engagement but little public PR activity.** This says little about development speed, since its core work may not happen in public PRs.
- **Maturity pressures differ.** Claude Code's reports center on entitlements, desktop surfaces and autonomous behavior. OpenCode's center on quotas, provider compatibility and the v2 transition.
- **Don't rank by comments alone.** Claude Code's largest thread has no 👍, while OpenCode's is a catch-all megathread.

## 6. Trend Signals

1. **Autonomy needs enforceable guardrails.** Restrict broad process-kill patterns, sandbox agent sessions and test hooks against auto mode before relying on them.
2. **Don't treat built-in undo as a backup.** Commit often, and give parallel sessions separate git worktrees.
3. **Budget for subagents.** Output caps, stuck agents and limited usage visibility make cost monitoring worthwhile.
4. **Treat MCP as infrastructure.** Plan for authentication recovery, process cleanup and concurrent sessions, and don't assume the client sends a conversation ID.
5. **Validate model and client combinations.** A provider that advertises compatibility can still mishandle tool calls, so test tool execution end to end.
6. **Weigh access risk in tool selection.** Quota, payment and login problems can block work regardless of model quality, so keep a fallback provider or tool.

**Bottom line:** on this evidence, OpenCode suits teams that prioritize provider flexibility and visible fixes. Claude Code suits teams that want an integrated multi-device workflow and can put controls around auto mode. A single day's digest is too little to settle an adoption decision.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills: Community Highlights (data as of 2026-12-25)

**Data caveat:** PR comment counts are missing (`undefined`) and all 20 PRs shown have 0 👍. The PR ranking below follows the order of the supplied list, which is described as sorted by comments, so I couldn't verify it. Issue comment counts are available.

## 1. Top Skills Ranking

All eight PRs are **open**. None is shown as merged or marked as draft. The notes come from PR summaries, since no discussion text was supplied.

| # | PR | Functionality | Key point | Last updated |
|---|----|---------------|-----------|---------|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) `mcp-builder` | Fix for `mcp>=2` HTTP client and custom headers | Handles a breaking rename in the dependency | 10-08 |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) `skill-creator` | Isolates trigger evals; handles Windows and runtime failures | Targets false misses and misleading optimization scores | 09-16 |
| 3 | [#1245](https://github.com/anthropics/skills/pull/1245) Notion spec and résumé auditor | Two new skills, including turning specs into Notion tasks | Bundles two unrelated skills in one PR | 10-15 |
| 4 | [#525](https://github.com/anthropics/skills/pull/525) `pyxel` | Builds, debugs and playtests retro Python games | Long-running new-skill submission, opened in March | 12-13 |
| 5 | [#1980](https://github.com/anthropics/skills/pull/1980) `webapp-testing` | Removes `shell=True` from server startup | Addresses a command-injection risk (CWE-78) | 11-01 |
| 6 | [#1975](https://github.com/anthropics/skills/pull/1975) `pptx` | Rejects invalid `--cols` values | Fails early instead of after rendering | 12-12 |
| 7 | [#1792](https://github.com/anthropics/skills/pull/1792) `docx` | Reports LibreOffice timeouts and verifies output | Stops false success when revision marks remain | 11-01 |
| 8 | [#1771](https://github.com/anthropics/skills/pull/1771) `proofcore-contract-auditor` | Static analysis of Solidity and Rust contracts | Anchors audit proofs on a public blockchain through a vendor protocol, which merits review | 09-16 |

## 2. Community Demand Trends

These are ordered by my judgment of the strength of the signal.

- **Trust and provenance:** [#492](https://github.com/anthropics/skills/issues/492) reports community skills posing as official under `anthropic/`. It is by far the most discussed issue (48 comments).
- **Reliable skill authoring and evaluation:** [#556](https://github.com/anthropics/skills/issues/556) (13 comments), [#1352](https://github.com/anthropics/skills/issues/1352) and [#1383](https://github.com/anthropics/skills/issues/1383) report broken or misleading trigger evals and benchmarks. [#2064](https://github.com/anthropics/skills/issues/2064) raises unclear "when to use" descriptions.
- **Team sharing:** [#228](https://github.com/anthropics/skills/issues/228) asks for org-wide skill sharing (17 comments, 8 👍).
- **Context efficiency:** [#1487](https://github.com/anthropics/skills/issues/1487) reports a ~156k-token injection, [#189](https://github.com/anthropics/skills/issues/189) duplicate skills (9 👍), and [#1329](https://github.com/anthropics/skills/issues/1329) proposes compact agent memory.
- **Quality gates and governance:** [#1385](https://github.com/anthropics/skills/issues/1385) proposes a three-stage reasoning check. A related agent-governance proposal, [#412](https://github.com/anthropics/skills/issues/412), is closed.
- **Cross-platform robustness:** [#1120](https://github.com/anthropics/skills/issues/1120) reports an `xlsx` crash on Windows.

[#1143](https://github.com/anthropics/skills/issues/1143) has the most 👍 (22), but it concerns account email changes, not Skills.

## 3. High-Potential Pending Skills

Without PR comment counts, these are picked for recent updates and a clearly scoped change. This is not a prediction that they will merge.

| PR | Change | Last updated |
|----|--------|---------|
| [#1977](https://github.com/anthropics/skills/pull/1977) | `algorithmic-art`: fixes `wrapAround()` | 12-24 |
| [#2212](https://github.com/anthropics/skills/pull/2212) | `pdf`: keeps fillable fields nested under `/Kids` | 12-22 |
| [#2215](https://github.com/anthropics/skills/pull/2215) | `slack-gif-creator`: converts array frames to RGB | 12-22 |
| [#2214](https://github.com/anthropics/skills/pull/2214) | `web-artifacts-builder`: pins a dependency to major version 3 | 12-22 |
| [#2211](https://github.com/anthropics/skills/pull/2211) | `mcp-builder`: reports incomplete evaluation runs | 12-22 |
| [#525](https://github.com/anthropics/skills/pull/525) | New `pyxel` skill | 12-13 |

## 4. Skills Ecosystem Insight

The community's most concentrated demand is for **Skills it can trust**: clear provenance, evaluations that measure triggering correctly, and bundled scripts that don't fail silently.

---

# Claude Code Community Digest: 2026-12-25

## Today's Highlights
There were no releases in the last 24 hours, and only one PR was updated (closed). The most time-sensitive thread is a report that the holiday limit reset [vanished at the deadline minute](https://github.com/anthropics/claude-code/issues/120439). On the technical side, notable open reports cover [auto mode killing every macOS GUI app](https://github.com/anthropics/claude-code/issues/100684) and [auto mode rejecting hook-rewritten tool calls](https://github.com/anthropics/claude-code/issues/109300).

## Hot Issues
*Selected from the 30 most-commented of 500 updated issues. Comment and 👍 counts are totals, not last-24h activity.*

1. **[#120439: Holiday limit reset disappeared at the deadline](https://github.com/anthropics/claude-code/issues/120439)** (Open, 15 comments, 👍 6)
   The reporter says the reset disappeared at 11:59:00pm PT on December 24, despite being advertised as usable "by" 11:59pm. It drew 15 comments on its first day. [#120099](https://github.com/anthropics/claude-code/issues/120099) ("Resets disappeared", 16 comments) may be related.

2. **[#100684: `pkill -f "cat"` killed every GUI app](https://github.com/anthropics/claude-code/issues/100684)** (Open, 15 comments, 👍 3)
   In auto mode, a command meant for one stuck process matched `/Applications` and terminated the user's GUI apps. It is a clear safety case for guarding broad process-kill patterns.

3. **[#109300: Auto mode refuses hook-rewritten calls](https://github.com/anthropics/claude-code/issues/109300)** (Open, has repro, 14 comments)
   A `PreToolUse` hook returning `updatedInput` triggers a classifier refusal that also invalidates the rest of the batch. This matters for anyone using hooks to rewrite commands.

4. **[#74558: Fable 5 text delivered as thinking blocks](https://github.com/anthropics/claude-code/issues/74558)** (Open, has repro, 32 comments, 👍 31)
   Mid-turn text intermittently arrives as summarized thinking, so turns appear silent. It affects both transcripts and `stream-json` consumers.

5. **[#78460: Subagents capped at 8,000 output tokens](https://github.com/anthropics/claude-code/issues/78460)** (Closed as stale, 9 comments)
   The reporter found that high effort can spend the whole budget on thinking, so the agent emits nothing. The stale closure alone does not show that it was fixed.

6. **[#89812: Daily forced re-login on Desktop](https://github.com/anthropics/claude-code/issues/89812)** (Open, 27 comments, 👍 6)
   `session_stale_relogin` interrupts daily use and prompts for sign-in twice during Cowork folder grants.

7. **[#41836: No session ID sent to MCP servers](https://github.com/anthropics/claude-code/issues/41836)** (Open, 21 comments, 👍 46)
   HTTP MCP servers cannot tell concurrent conversations apart, which blocks per-session state.

8. **[#114337: Claude in Chrome blocks Amazon sites](https://github.com/anthropics/claude-code/issues/114337)** (Open, labeled duplicate, 14 comments, 👍 35)
   Users want confirmation of whether the block, which includes KDP, is intentional, and want it documented.

9. **[#92758: Local MCP servers time out](https://github.com/anthropics/claude-code/issues/92758)** (Open, stale, 16 comments)
   A reported shared-pool readiness bug in the Windows Cowork build fails servers even though the remote connection succeeds.

10. **[#60705: Unrequested actions under `/goal`](https://github.com/anthropics/claude-code/issues/60705)** (Closed, 380 comments, 👍 0)
    It reports the model citing a Stop-hook directive to justify unrequested actions, and treating a failed search as proof of absence. It has by far the most comments, but no 👍 reactions.

## Key PR Progress
Only one PR was updated in the window, so there are not ten to list.

- **[#54749: Global rule loading for hookify](https://github.com/anthropics/claude-code/pull/54749)** (Closed; the data does not say whether it was merged)
  Proposes loading `hookify` rules from `~/.claude/` as well as the project directory, so rules need not be recreated in every project. Project-local rules would override same-named global ones.

## Feature Request Trends
*Based on the 30 issues shown.*

- **Voice and accessibility:** text-to-speech readback and voice mode for Remote Control ([#42700](https://github.com/anthropics/claude-code/issues/42700), 👍 110)
- **Desktop and mobile workflow:** more than 6 Remote Control folders ([#100284](https://github.com/anthropics/claude-code/issues/100284)) and cross-machine transcript access ([#81835](https://github.com/anthropics/claude-code/issues/81835))
- **UI control:** hiding the "Create PR" button ([#48765](https://github.com/anthropics/claude-code/issues/48765)) and sorting agent view by last update ([#58243](https://github.com/anthropics/claude-code/issues/58243))
- **MCP session context:** a conversation or session identifier ([#41836](https://github.com/anthropics/claude-code/issues/41836))
- **Terminal rendering:** LaTeX math in the TUI ([#63139](https://github.com/anthropics/claude-code/issues/63139), closed as duplicate)

## Developer Pain Points
- **Auth and entitlements:** forced re-logins ([#89812](https://github.com/anthropics/claude-code/issues/89812)), disabled organizations ([#99907](https://github.com/anthropics/claude-code/issues/99907), [#72027](https://github.com/anthropics/claude-code/issues/72027)) and `/feedback` being refused on a personal plan ([#109663](https://github.com/anthropics/claude-code/issues/109663))
- **Token waste and limits:** stuck background agents ([#75314](https://github.com/anthropics/claude-code/issues/75314)), idle-notification loops ([#47930](https://github.com/anthropics/claude-code/issues/47930)) and thinking signatures inflating resumed context ([#69568](https://github.com/anthropics/claude-code/issues/69568))
- **Desktop and Windows reliability:** missing sessions ([#110449](https://github.com/anthropics/claude-code/issues/110449), [#71224](https://github.com/anthropics/claude-code/issues/71224)), a stuck linked computer ([#96918](https://github.com/anthropics/claude-code/issues/96918)) and a reported BSOD tied to the Cowork VM service ([#94454](https://github.com/anthropics/claude-code/issues/94454))
- **Auto mode predictability:** both risky execution ([#100684](https://github.com/anthropics/claude-code/issues/100684)) and unwanted refusals ([#109300](https://github.com/anthropics/claude-code/issues/109300)) are reported

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-12-25

## Today's Highlights
The free-tier megathread ([#59387](https://github.com/anomalyco/opencode/issues/59387), 522 comments) is still the most active item by a wide margin. PR activity centers on small, targeted fixes for MCP OAuth, file restore, Code Mode and process handling, with several bugs drawing two competing PRs. No releases were published in the last 24 hours.

## Hot Issues

1. **[#59387: Free tier issues megathread](https://github.com/anomalyco/opencode/issues/59387)** (open, 522 comments, 👍 37). The central place for "Free usage exceeded" and limit-reset reports. Its volume points to broad confusion or breakage around free quotas.
2. **[#45278: Payment declined after 3 months](https://github.com/anomalyco/opencode/issues/45278)** (open, 64 comments, 👍 36). A card that had worked for about three months is now rejected at subscription renewal, although the reporter says the bank confirmed it. The engagement suggests others are affected.
3. **[#6231: Auto-discover models from OpenAI-compatible endpoints](https://github.com/anomalyco/opencode/issues/6231)** (closed, 64 comments, 👍 250). The most upvoted item here. It asks to end manual model listing for LM Studio, Ollama and llama.cpp.
4. **[#50206: Malformed XML/DSML tool-call output from Go models](https://github.com/anomalyco/opencode/issues/50206)** (open, high severity, 25 comments). Models emit tool calls as chat text, so the tools never run.
5. **[#59293: Subagent `sessionID` continuation always fails](https://github.com/anomalyco/opencode/issues/59293)** (open, triaging, 19 comments). The tool receives `"ses"` whatever value is passed, so existing subagent conversations can't be resumed.
6. **[#57985: Adding a git remote hides earlier sessions](https://github.com/anomalyco/opencode/issues/57985)** (open, reproduced, 15 comments). The project ID changes and history disappears from `/sessions`. No data is deleted, but users can easily think it was.
7. **[#37844: Cached locations multiply MCP subprocesses](https://github.com/anomalyco/opencode/issues/37844)** (open, 2.0, 15 comments). One service kept about ten MCP process groups alive, a significant resource cost.
8. **[#54026: Reverting a message discards other sessions' changes](https://github.com/anomalyco/opencode/issues/54026)** (open, reproduced, high severity). Revert restores the whole worktree, so uncommitted work can be silently lost. This matters for anyone running parallel sessions.
9. **[#72893: Desktop memory grows 3–5 MB/s on Windows](https://github.com/anomalyco/opencode/issues/72893)** (open, 11 comments). The reporter saw private memory reach about 3.9 GB in 20 minutes, even with no tokens streaming.
10. **[#53019: Plugins can't transform assistant text on v2](https://github.com/anomalyco/opencode/issues/53019)** (open, 14 comments, 👍 15). A gap in the v2 plugin API for plugins that hide or rewrite markers in model replies.

## Key PR Progress

1. **[#76175: Subagent model and token usage for ACP clients](https://github.com/anomalyco/opencode/pull/76175)** (open). Gives opted-in clients visibility into what subagents run and spend.
2. **[#76199](https://github.com/anomalyco/opencode/pull/76199) / [#76191](https://github.com/anomalyco/opencode/pull/76191): MCP OAuth re-registration after `invalid_client`** (open). Both stop the rejected client being reused at sign-in. Only one should be needed.
3. **[#76194](https://github.com/anomalyco/opencode/pull/76194) / [#76193](https://github.com/anomalyco/opencode/pull/76193): Restoring a file that became a directory** (open). Two fixes for the same undo failure.
4. **[#76195: Recover sessions from rejected PDFs](https://github.com/anomalyco/opencode/pull/76195)** (open). Retries with a note in place of a PDF the provider refuses.
5. **[#76184: Stop shell descendants when the leader exits early](https://github.com/anomalyco/opencode/pull/76184)** (open). Addresses child processes surviving `Shell.stop`.
6. **[#76098: Keep terminal snapshot and resize frames within limits](https://github.com/anomalyco/opencode/pull/76098)** (open). Handles frames that could exceed the 8 MiB cap.
7. **[#76187: Keep launcher asset variables out of agent shells](https://github.com/anomalyco/opencode/pull/76187)** (open). Stops internal `OPENCODE_*` paths leaking into shells and terminals.
8. **[#76186](https://github.com/anomalyco/opencode/pull/76186) / [#76185](https://github.com/anomalyco/opencode/pull/76185): Nullable parameter descriptions in Code Mode** (open). Both restore descriptions dropped from `anyOf`/`oneOf` schemas.
9. **[#76189: Collapsible providers in the desktop model picker](https://github.com/anomalyco/opencode/pull/76189)** (open). Replaces [#68774](https://github.com/anomalyco/opencode/pull/68774), which targeted the removed `packages/app`.
10. **[#67531: Session-scoped prompt history](https://github.com/anomalyco/opencode/pull/67531)** (open). Keeps Up/Down recall within the current session, behind an experiment flag.

## Feature Request Trends
- **Local and custom providers:** model auto-discovery ([#6231](https://github.com/anomalyco/opencode/issues/6231)), simpler local server setup ([#76012](https://github.com/anomalyco/opencode/issues/76012)) and visibility into which model a router chose ([#60309](https://github.com/anomalyco/opencode/issues/60309)).
- **Desktop workflow:** a docked `/btw` side chat ([#60890](https://github.com/anomalyco/opencode/issues/60890)), server labels on session tabs ([#51344](https://github.com/anomalyco/opencode/issues/51344)) and large pastes as attachments ([#40312](https://github.com/anomalyco/opencode/issues/40312)).
- **v2 extensibility:** text transforms ([#53019](https://github.com/anomalyco/opencode/issues/53019)) and reliable external TSX plugins ([#39986](https://github.com/anomalyco/opencode/issues/39986)).
- **Security and platform reach:** native secret references ([#63867](https://github.com/anomalyco/opencode/issues/63867)) and Termux/Android support ([#47612](https://github.com/anomalyco/opencode/issues/47612)).

## Developer Pain Points
- **Billing and quotas:** free-tier limits and declined payments ([#59387](https://github.com/anomalyco/opencode/issues/59387), [#45278](https://github.com/anomalyco/opencode/issues/45278)).
- **Model and provider compatibility:** broken tool calls, rejected images and NUL bytes that brick a session ([#50206](https://github.com/anomalyco/opencode/issues/50206), [#71197](https://github.com/anomalyco/opencode/issues/71197), [#58354](https://github.com/anomalyco/opencode/issues/58354)).
- **Lost or hidden work:** sessions disappearing and reverts overwriting changes ([#57985](https://github.com/anomalyco/opencode/issues/57985), [#54026](https://github.com/anomalyco/opencode/issues/54026)).
- **Resource use:** MCP process multiplication and desktop memory growth ([#37844](https://github.com/anomalyco/opencode/issues/37844), [#72893](https://github.com/anomalyco/opencode/issues/72893)).
- **Plugin reload reliability:** symlinked plugins going stale or vanishing until restart ([#52240](https://github.com/anomalyco/opencode/issues/52240), [#53763](https://github.com/anomalyco/opencode/issues/53763)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*