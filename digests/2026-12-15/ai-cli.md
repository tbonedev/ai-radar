# AI CLI Tools Community Digest 2026-12-15

> Generated: 2026-12-15 03:07 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# Cross-Tool Comparison Report: Claude Code vs. OpenCode (2026-12-15)

Only two of the tracked tools had digests today: Claude Code and OpenCode. Every conclusion below is limited to those two.

## 1. Ecosystem Overview

The two tools sit at different points in the AI CLI market. Claude Code is a vendor-run, closed-ecosystem product. Its community talks about accounts, billing, usage limits and verification as much as about the CLI. OpenCode is an open, multi-provider tool. Its community concentrates on service stability, subagent orchestration and the reliability of free-tier and third-party model access. Both communities report silent failures: dropped assistant text in Claude Code, and tool calls emitted as literal text in OpenCode. Both are also moving from single-session chat toward background and multi-agent workflows (`--bg` sessions, v2 subagents), and that shift is where most regressions appear.

## 2. Activity Comparison

| Dimension | Claude Code | OpenCode |
|---|---|---|
| Release status | v2.1.347 (`/eval-builder` beta, auto-mode allow prompt) | None in the last 24h |
| Hot issues listed | 10 | 10 |
| Most-discussed issue | #34229 phone verification (757 comments, 818 👍) | #59387 free tier (467 comments, 👍33) |
| Highest 👍 | #18435 multi-account switching (1202) | #11176 VS Code extension (167) |
| PRs updated (24h) | 0 | ~10 notable (release pipeline, ACP backends, TUI and clipboard fixes) |
| Dominant theme | Accounts, auth and usage limits | v2 service reliability, free tier and billing |

Claude Code's issue activity is far larger in absolute terms, with higher comment and 👍 counts. Its PR activity is not visible in this data. OpenCode shows steady PR flow without a release.

## 3. Shared Feature Directions

- **Subagent and background-session reliability.** Both tools have problems here. Claude Code has artifact and `--bg` regressions (#113617, #113677). OpenCode lacks cancellation and observability for v2 subagents (#36423, #59566, #59293).
- **Multi-account and auth flexibility.** Claude Code users want account switching (#18435, #55621, #27302). OpenCode users report provider-auth and subscription-limit errors (#62529).
- **IDE integration.** Claude Code has a VS Code multi-account request (#55621). OpenCode has an official VS Code extension request (#11176, 167 👍).
- **Finer permission and session control.** Claude Code asks for pre-approving `EnterWorktree` (#77069). OpenCode asks for persistent "Allow always" permissions (#20066) and for controlling auto-resume on service start (#56032).
- **Extensibility.** Claude Code has the "Mods" proposal (#91870). OpenCode has the Agent Plugins standard (#40993, closed).
- **Platform quirks.** Both communities report Windows and Linux terminal, clipboard and process issues.

## 4. Differentiation Analysis

- **Product model.** Claude Code is tied to one vendor's plans and accounts, so its friction is commercial: verification, usage accounting (headless `-p` costs about 1.8× more of the window, #97074) and limit resets. OpenCode is multi-provider, so its friction is integration: malformed tool calls from some models (#50206), opaque provider 400 errors (#52042) and quota errors on the free tier.
- **Target users.** Claude Code covers individual developers, enterprise and Desktop users, plus Chrome and Cowork surfaces. OpenCode skews toward power users who run local and remote services, tunnels (`pair --remote`), Ollama and self-managed setups.
- **Technical approach.** Claude Code is moving toward managed capabilities: server-side MCP artifacts, `/eval-builder` for testing code review, and auto-mode guardrails. OpenCode is rebuilding around a v2 service architecture, with ACP external-agent backends (#68406), a release-pipeline refactor and a client/server split. That split exposes deadlocks and cold-start races (#70743, #54654).
- **Security posture.** Claude Code's community raises secret leakage in tool output (#80153) and unrequested background `git fetch` (#84698). OpenCode's top concerns are availability and correctness rather than data exposure.

## 5. Community Momentum & Maturity

- **Claude Code** has the larger and more engaged community. Its top threads have hundreds of comments and four-digit 👍 counts, and it shipped a release today. Maturity shows in feature breadth (evals, auto mode, connectors). The weaknesses are server-side changes made without announcement, and regressions that arrive faster than they are fixed.
- **OpenCode** is iterating quickly in the open, with about ten PRs of visible activity, including refactors and bug fixes opened and closed within a day. It is less mature operationally. The v2 service has a new severe deadlock, and the free tier is the biggest community pain point. Several PRs (#71135, #71151) were closed within a day of opening, which suggests churn.
- **Caveat:** Claude Code reports no PRs in this window, so this data can't compare how fast each team merges fixes.

## 6. Trend Signals

1. **Usage and cost transparency is a core product requirement.** Limit drain, headless billing differences and free-tier quotas are the top complaints in both communities. Developers should track per-run consumption and avoid assuming interactive and headless costs are the same.
2. **Multi-agent and background execution is the stress point.** Cancellation, observability, recovery and artifact handling are the open problems. Teams adopting subagents in CI or unattended runs should pin versions and test upgrades.
3. **Silent failures are worse than loud ones.** Dropped text, tool calls emitted as text and non-retried MCP servers all fail without a clear error. Check transcripts and logs rather than trusting the UI.
4. **Account and identity management is a growing enterprise concern.** Multi-account switching and verification lockouts affect adoption in organizations with several identities.
5. **Open versus managed is a real trade-off.** OpenCode gives provider choice and self-hosting, at the cost of provider-specific edge cases. Claude Code gives a more integrated and polished stack, at the cost of vendor lock-in and opaque server-side changes.
6. **Secret hygiene and guardrails are becoming standard expectations.** Environment redaction, auto-mode approvals and loop detection (`doom_loop`, #59339) are all on the roadmap or requested.

**Bottom line for decision-makers:** Choose Claude Code for an integrated, vendor-supported experience, and budget for usage-limit management and for regression risk from server-side changes. Choose OpenCode for provider flexibility and open development, and expect rougher v2 service stability for now. For either tool, test upgrades before rolling them out to unattended or CI workloads.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (data as of 2026-12-15)

**Data caveat:** every PR in this dataset has `Comments: undefined` and 👍 0, so I can't rank PRs by discussion volume. The PR ranking below uses source order, recency of updates, scope, and ties to open issues. Issue comment counts are real.

## 1. Top Skills Ranking (PRs)

| # | PR | What it does | Highlights | Status |
|---|----|--------------|------------|--------|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) `mcp-builder` | Supports the `mcp>=2` rename `streamablehttp_client` → `streamable_http_client`. Sends custom headers through `create_mcp_http_client`. | Fixes #1668. Without it, `connections.py` breaks on current MCP SDKs. | Open |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) `skill-creator` | Isolates trigger evals. Fixes `select()` on Windows pipes. Stops runtime failures from counting as "non-triggers". | Targets the false-negative trigger rates in issues [#1352](https://github.com/anthropics/skills/issues/1352) and [#556](https://github.com/anthropics/skills/issues/556). | Open |
| 3 | [#1245](https://github.com/anthropics/skills/pull/1245) | Adds `notion-spec-to-implementation`, which turns Notion specs into implementable tasks, and `quantitative-resume-auditor`. | Workflow-automation skill. It bundles two unrelated skills in one PR. | Open |
| 4 | [#525](https://github.com/anthropics/skills/pull/525) `pyxel` | Retro game development in Python: sprites, tilemaps, sound, playtesting. Targets the `example-skills` plugin. | Open since March and still updated on 2026-12-13. | Open |
| 5 | [#1980](https://github.com/anthropics/skills/pull/1980) `webapp-testing` | Removes `shell=True` from `with_server.py` (CWE-78 command injection). | Security hardening. | Open |
| 6 | [#1792](https://github.com/anthropics/skills/pull/1792) `docx` | `accept_changes.py` now reports `soffice` timeouts as errors. It checks that the output has no `w:ins`/`w:del`/`w:moveFrom`/`w:moveTo` revision marks. | Fixes silent false success. | Open |
| 7 | [#1997](https://github.com/anthropics/skills/pull/1997) and [#1796](https://github.com/anthropics/skills/pull/1796) `skill-creator` | #1997 parses YAML frontmatter correctly instead of stripping quotes by hand. #1796 stops the packager from adding its own output archive to itself. | Both touch the eval and packaging path. #1796 was updated 2026-12-12. | Open |
| 8 | [#1771](https://github.com/anthropics/skills/pull/1771) `proofcore-contract-auditor` | Static analysis of Solidity and Rust contracts, with audit proofs anchored on the TON blockchain. | Niche third-party Web3 skill. It ties to an external protocol, so expect a trust and scope review. | Open |

All listed PRs are open. None are merged or draft in this slice.

## 2. Community Demand Trends (from Issues)

- **Reliable skill-creator and eval tooling.** This is the strongest cluster:
  - [#556](https://github.com/anthropics/skills/issues/556) (13 comments, 7 👍): `run_eval.py` has a 0% trigger rate.
  - [#1352](https://github.com/anthropics/skills/issues/1352): parallel workers cross-match skill UUIDs.
  - [#1394](https://github.com/anthropics/skills/issues/1394): eval-viewer XSS.
  - [#202](https://github.com/anthropics/skills/issues/202): skill-creator should follow best practice.
- **Trust, security, and provenance.** [#492](https://github.com/anthropics/skills/issues/492) is the most-discussed issue (46 comments). Community skills are distributed under the `anthropic/` namespace, which enables impersonation. Related: [#1394](https://github.com/anthropics/skills/issues/1394) and PR [#1980](https://github.com/anthropics/skills/pull/1980).
- **Sharing and distribution.**
  - [#228](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍): org-wide skill sharing in Claude.ai.
  - [#189](https://github.com/anthropics/skills/issues/189): `document-skills` and `example-skills` install duplicate content.
- **Context efficiency and skill descriptions.**
  - [#1487](https://github.com/anthropics/skills/issues/1487): the `claude-api` skill injects about 156k tokens at once.
  - [#2064](https://github.com/anthropics/skills/issues/2064): `theme-factory` says what it does but not when to use it.
- **Windows and cross-platform robustness.** [#1120](https://github.com/anthropics/skills/issues/1120) (`socket.AF_UNIX` crash in xlsx `recalc.py`) and the Windows `select()` problem in PR #1298.
- **Agent-quality and governance skills proposed by contributors.**
  - [#1329](https://github.com/anthropics/skills/issues/1329): compact-memory.
  - [#1385](https://github.com/anthropics/skills/issues/1385): a reasoning quality gate pipeline.
  - [#412](https://github.com/anthropics/skills/issues/412): agent-governance, now closed.
- **Off-topic:** [#1143](https://github.com/anthropics/skills/issues/1143) asks to change the account email. It has the most 👍 (22) but is a platform request, not a skill request.

## 3. High-Potential Pending Skills

PR comment counts are unavailable. These are picked for small scope, a linked issue, and recent activity, so they are the most likely to merge:

- [#1742](https://github.com/anthropics/skills/pull/1742): `mcp-builder` `mcp>=2` compatibility. A breaking SDK change makes this time-sensitive.
- [#1298](https://github.com/anthropics/skills/pull/1298): the skill-creator eval fixes. It resolves a cluster of open issues (#556, #1352).
- [#1975](https://github.com/anthropics/skills/pull/1975): pptx `--cols` validation. It fixes #1809 and was updated 2026-12-12.
- [#1796](https://github.com/anthropics/skills/pull/1796): the packager self-inclusion fix. It was updated 2026-12-12.
- [#2019](https://github.com/anthropics/skills/pull/2019): xlsx defined-name and alias resolution. It fixes #2013.
- [#1792](https://github.com/anthropics/skills/pull/1792): the docx timeout and verification fix.
- [#1980](https://github.com/anthropics/skills/pull/1980): the `shell=True` removal. Security fixes tend to get priority, but it needs care because it changes how `cd <dir> && <cmd>` chains work.
- [#525](https://github.com/anthropics/skills/pull/525): `pyxel`. It has been alive for 9 months with fresh updates, but it is a feature skill, so it depends on maintainer appetite.

PR [#2108](https://github.com/anthropics/skills/pull/2108) is a docs clarification. It explains that the document skills here are snapshots, which connects to the sync and provenance confusion above.

## 4. Skills Ecosystem Insight

The community's demand is concentrated on making the skill-authoring, eval, and document-script toolchain reliable, secure, and trustworthy across platforms, more than on new domain skills.

---

# Claude Code Community Digest: 2026-12-15

## 1. Today's Highlights
v2.1.347 shipped `/eval-builder` (beta, paid plans). It tests `/code-review` against your past pull requests, so you can check whether a `REVIEW.md` change helps. Community activity is mostly about account and usage friction: multi-account support, phone/SMS verification and faster-draining usage limits. A cluster of regressions around artifacts, the Bash tool and silently dropped assistant text is also drawing attention.

## 2. Releases
**[v2.1.347](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)** (the release notes in the data are truncated, so only these two items are confirmed):
- Added `/eval-builder` (beta, paid Claude plans). It replays `/code-review` on your past PRs so you can see whether a `REVIEW.md` change improves results.
- Added a prompt to allow an action that auto mode blocked, shown when Claude stops without it. For a command in the terminal, the prompt uses a key shortcut that starts with `ctrl+x`, but the text is cut off.

## 3. Hot Issues

1. **[#34229](https://github.com/anthropics/claude-code/issues/34229) Phone verification** (757 comments, 818 👍). It is the most-discussed item by far and is labeled `invalid`. It is a sign-in/verification problem, not a CLI bug. Related: [#116330](https://github.com/anthropics/claude-code/issues/116330), where SMS codes can't be sent to a Malaysian number and an Ultra account is locked out.
2. **[#27302](https://github.com/anthropics/claude-code/issues/27302) Multiple Connector accounts** (345 comments, 537 👍). Users want the same connector with different accounts on claude.ai/code. It is a long-running request touching auth, MCP and GitHub integration.
3. **[#18435](https://github.com/anthropics/claude-code/issues/18435) Multi-account switching in Claude Desktop** (286 comments, 1202 👍). It has the highest 👍 count in the set. The VS Code equivalent is [#55621](https://github.com/anthropics/claude-code/issues/55621) (95 👍).
4. **[#91870](https://github.com/anthropics/claude-code/issues/91870) "Mods": make Claude 10x more extensible** (290 comments). It is a hooks/plugins extensibility proposal, and the author has posted community updates. The latest says it is live and being iterated on from feedback.
5. **[#97074](https://github.com/anthropics/claude-code/issues/97074) Headless `claude -p` burns about 1.8× more of the 5-hour window per token than interactive** (80 comments, 188 👍). It is a reproducible cost-accounting discrepancy that matters for CI and automation users.
6. **[#105621](https://github.com/anthropics/claude-code/issues/105621) Usage limits drain much faster since mid-October** (23 comments). It is labeled `duplicate`, which points to a wider pattern of limit complaints. See also [#111743](https://github.com/anthropics/claude-code/issues/111743) (limit resets removed, no support path).
7. **[#74260](https://github.com/anthropics/claude-code/issues/74260) Assistant text blocks silently dropped when followed by more thinking** (35 comments, `data-loss`). Text is never rendered and is missing from the transcript JSONL. It was reproduced on 2.1.201 across platforms.
8. **[#114337](https://github.com/anthropics/claude-code/issues/114337) Claude in Chrome blocks Amazon sites** (29 👍). Since about Dec 4, users get "This site is not allowed due to safety restrictions." They are asking whether this is intended and want it documented.
9. **[#113617](https://github.com/anthropics/claude-code/issues/113617) and [#113677](https://github.com/anthropics/claude-code/issues/113677) Artifact regressions.** Server-side, `--bg` sessions were switched from the built-in `ArtifactData` to the `claude-artifacts` MCP server, which broke unattended writers. Separately, since 2.1.334, artifact comment wake no longer arms in local CLI sessions.
10. **[#80153](https://github.com/anthropics/claude-code/issues/80153) Redact sensitive env values from Bash tool output.** A bare `env` in an agent command leaked secrets into a persisted transcript. The request is for redaction and an optional AST guard for env-dumping commands.

## 4. Key PR Progress
No pull requests were updated in the last 24 hours, so there is nothing to report for this section.

## 5. Feature Request Trends
- **Multi-account and profile switching** in Desktop, VS Code and connectors ([#18435](https://github.com/anthropics/claude-code/issues/18435), [#55621](https://github.com/anthropics/claude-code/issues/55621), [#27302](https://github.com/anthropics/claude-code/issues/27302)).
- **Extensibility** through hooks, plugins and mods ([#91870](https://github.com/anthropics/claude-code/issues/91870)).
- **Session continuity and handoff** ([#11455](https://github.com/anthropics/claude-code/issues/11455)).
- **Finer permission control**, such as pre-approving `EnterWorktree` for custom paths ([#77069](https://github.com/anthropics/claude-code/issues/77069)).
- **Secret hygiene** in tool output ([#80153](https://github.com/anthropics/claude-code/issues/80153)).
- **Cowork and Desktop configurability and accessibility**, including a configurable VM bundle location ([#56089](https://github.com/anthropics/claude-code/issues/56089)) and RTL support for Hebrew and Arabic ([#38005](https://github.com/anthropics/claude-code/issues/38005)).

## 6. Developer Pain Points
- **Usage limits and billing opacity.** Limits drain faster, headless runs cost more per token, and plan upgrades or resets fail without a clear support path ([#97074](https://github.com/anthropics/claude-code/issues/97074), [#105621](https://github.com/anthropics/claude-code/issues/105621), [#111743](https://github.com/anthropics/claude-code/issues/111743), [#111595](https://github.com/anthropics/claude-code/issues/111595)).
- **Auth and verification failures.** Phone/SMS verification blocks accounts, and Linux Desktop forces about daily re-login ([#89812](https://github.com/anthropics/claude-code/issues/89812)). The Meetings connector fails for lack of the `user:projects:read` scope ([#110197](https://github.com/anthropics/claude-code/issues/110197)).
- **Regressions and unannounced server-side changes** affecting artifacts and background sessions.
- **Tool-layer bugs:**
  - `pkill -f` and `pgrep -f` match the tool's own wrapper on Linux ([#93607](https://github.com/anthropics/claude-code/issues/93607)).
  - The PowerShell `Remove-Item` guard over-blocks legitimate commands ([#73524](https://github.com/anthropics/claude-code/issues/73524)).
  - Windows drive-letter case isn't canonicalized in project keys ([#75855](https://github.com/anthropics/claude-code/issues/75855)).
  - Attaching to a background session never enables mouse tracking ([#91142](https://github.com/anthropics/claude-code/issues/91142)).
- **Model-behavior concerns.** Users report unrequested actions and weak handling of pushback ([#60705](https://github.com/anthropics/claude-code/issues/60705), [#69044](https://github.com/anthropics/claude-code/issues/69044)).
- **Trust and transparency.** Desktop runs unrequested background `git fetch` with no way to disable it ([#84698](https://github.com/anthropics/claude-code/issues/84698)). A workflow harness relays a stale user message to `agent()` calls ([#96640](https://github.com/anthropics/claude-code/issues/96640)).
- **Browser integration.** Claude in Chrome loses its tab group on Vivaldi ([#107896](https://github.com/anthropics/claude-code/issues/107896)) and blocks Amazon sites.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-15

## 1. Today's Highlights

No new releases in the last 24h. The community is still working through free-tier usage errors (the 467-comment mega-thread) and v2 service stability, including a new deadlock report in `serve --service` mode. On the PR side, Hona's desktop and release-pipeline refactors dominate, and several Claude Agent context-window fixes were opened and closed.

## 2. Releases

None in the last 24h.

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) — Free tier issues (467 comments, 👍33).** This is the central thread for "Free usage exceeded" and non-resetting quota errors. It is the most active item by far and shows how much the free tier's reliability matters to users.
2. **[#45278](https://github.com/anomalyco/opencode/issues/45278) — Payment declined after 3 months (54 comments, 👍36).** Renewals fail even though the card and bank are fine. Billing problems like this block paying users.
3. **[#11176](https://github.com/anomalyco/opencode/issues/11176) — Official VS Code extension (45 comments, 👍167).** It has the most upvotes in the set and is a long-running demand for native IDE integration.
4. **[#52237](https://github.com/anomalyco/opencode/issues/52237) — Failed remote MCP servers are never retried (25 comments).** After a macOS sleep/wake, a failed server stays in `failed` state until the background service restarts. Restarting the TUI or creating a new session doesn't help.
5. **[#50206](https://github.com/anomalyco/opencode/issues/50206) — Malformed XML/DSML tool-call output from Go models (22 comments).** Models emit DSML-style text instead of valid tool-call payloads, so tool execution fails.
6. **[#70743](https://github.com/anomalyco/opencode/issues/70743) — `serve --service` deadlocks on Linux (11 comments).** All threads park on a futex about 2 minutes after start, which leads to a "Restarting service…" and "port already in use" loop. It is new (opened 12-13) and severe.
7. **[#36423](https://github.com/anomalyco/opencode/issues/36423) — No cancellation for background subagents in v2 (20 comments).** It links to [#59566](https://github.com/anomalyco/opencode/issues/59566), which asks for child-session observability and recovery tools, and [#59293](https://github.com/anomalyco/opencode/issues/59293), where `sessionID` continuation fails with "Subagent session not found: ses".
8. **[#62529](https://github.com/anomalyco/opencode/issues/62529) — ChatGPT subscription-sharing limit error despite remaining allowance (20 comments).** A provider-auth problem on 2.2.5 that rejects even a plain "Hello".
9. **[#52042](https://github.com/anomalyco/opencode/issues/52042) — A provider's image rejection bricks the session (14 comments).** A pasted image is replayed on every request and fails with a generic HTTP 400, and there is no recovery path.
10. **[#50814](https://github.com/anomalyco/opencode/issues/50814) — After compaction, tool calls are emitted as literal text (9 comments).** The tools never run and the session returns nothing, so the failure is silent.

## 4. Key PR Progress

1. **[#71136](https://github.com/anomalyco/opencode/pull/71136)** — Consolidates the release pipeline DAG, isolates publish secrets, removes dead `beta` paths and cuts cross-job I/O.
2. **[#71149](https://github.com/anomalyco/opencode/pull/71149)** — `pair --remote` now falls back to a cached tunnel certificate when the OpenTunnel API returns a typed 503 (closes #69407).
3. **[#71150](https://github.com/anomalyco/opencode/pull/71150)** — The TUI enters shell mode only for a `!` typed into an empty prompt (closes #71148).
4. **[#71141](https://github.com/anomalyco/opencode/pull/71141)** — Adds `experimental.session.generate`, so clients can send one-shot side questions with attachments.
5. **[#68406](https://github.com/anomalyco/opencode/pull/68406)** — Supports external ACP agents as turn backends, starting with Antigravity.
6. **[#67307](https://github.com/anomalyco/opencode/pull/67307)** — The TUI falls back to wl-clipboard/xclip when the native clipboard is unavailable on Linux.
7. **[#71138](https://github.com/anomalyco/opencode/pull/71138)** — State-only automation updates are saved without reauthorizing the action (closes #71133).
8. **[#71135](https://github.com/anomalyco/opencode/pull/71135) / [#71151](https://github.com/anomalyco/opencode/pull/71151)** — Refresh Claude Agent context windows on startup and model switches, and use a 1M fallback when none is measured (both for #61020). Both are now closed, so check whether they were superseded.
9. **[#66581](https://github.com/anomalyco/opencode/pull/66581)** — Adds a complete Galician translation for V2. It supersedes #58702, which the stale-PR bot closed.
10. **[#71154](https://github.com/anomalyco/opencode/pull/71154)** — Bumps the desktop `anomalyco/rune` pin (+18 commits). Several related desktop refactors (#71144, #71145, #71146, #71147) were closed the same day. Also see the Nix hash update [#70812](https://github.com/anomalyco/opencode/pull/70812).

## 5. Feature Request Trends

- **IDE and ecosystem integration:** an official VS Code extension ([#11176](https://github.com/anomalyco/opencode/issues/11176)) and the Agent Plugins standard ([#40993](https://github.com/anomalyco/opencode/issues/40993), closed).
- **Subagent orchestration:** cancellation, status and context inspection, fork and prompt, and recovery ([#36423](https://github.com/anomalyco/opencode/issues/36423), [#59566](https://github.com/anomalyco/opencode/issues/59566)).
- **Session control:** fork or revert from AI messages ([#8689](https://github.com/anomalyco/opencode/issues/8689)), an option to disable auto-resume on service start ([#56032](https://github.com/anomalyco/opencode/issues/56032)), and persistent "Allow always" permissions ([#20066](https://github.com/anomalyco/opencode/issues/20066), closed).
- **Guardrails:** a `doom_loop` assertion for repeated tool-call loops in v2 ([#59339](https://github.com/anomalyco/opencode/issues/59339)).
- **UI customization:** configurable prompt shortcuts ([#43088](https://github.com/anomalyco/opencode/issues/43088)), TUI content max-width ([#25142](https://github.com/anomalyco/opencode/issues/25142)), a message timestamp toggle in v2 ([#49742](https://github.com/anomalyco/opencode/issues/49742)), and a "Retry Now" button for rate limits ([#15988](https://github.com/anomalyco/opencode/issues/15988)).
- **Web UI:** auto-sync projects from the server ([#13626](https://github.com/anomalyco/opencode/issues/13626)).

## 6. Developer Pain Points

- **Free-tier and billing friction:** quota errors that never reset, declined renewals, and provider limit errors that don't match the user's allowance (#59387, #45278, #62529).
- **v2 service and state reliability:** deadlocks, MCP servers that never reconnect, and cold-start races where `plugin list` returns empty on its first call, like the earlier `mcp.list`, `skill.list`, `agent.list` and `model.list` races ([#54654](https://github.com/anomalyco/opencode/issues/54654), #52237, #70743).
- **Tool-call integrity:** malformed DSML output and tool calls emitted as text after compaction break agent loops without a clear error (#50206, #50814).
- **Opaque provider errors:** a generic 400 hides the provider's real message and leaves the session unrecoverable (#52042).
- **v2 regressions and platform quirks:**
  - Missing message timestamps (#49742).
  - Desktop side panel never opens in the Inbox layout ([#67681](https://github.com/anomalyco/opencode/issues/67681)).
  - `opencode run` hangs with local Ollama on Windows ([#65367](https://github.com/anomalyco/opencode/issues/65367)).
  - Duplicate notifications from multiple TUI instances ([#51014](https://github.com/anomalyco/opencode/issues/51014)).
  - WSL2 clipboard problems ([#65913](https://github.com/anomalyco/opencode/issues/65913)).
  - iOS dictation has no language setting ([#56973](https://github.com/anomalyco/opencode/issues/56973)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*