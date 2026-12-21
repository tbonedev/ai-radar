# AI CLI Tools Community Digest 2026-12-22

> Generated: 2026-12-21 16:33 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# Cross-Tool Comparison: Claude Code vs. OpenCode (2026-12-22)

Only two tools had digests today, so this comparison covers them. Figures come from the digests. The Issues and PR counts are the items the digests list, not full repository totals.

## 1. Ecosystem Overview

Both tools are in a maintenance and stabilization phase. Neither shipped a release in the last 24h. The conversation is about product trust (billing, quotas, privacy, permissions) more than new capabilities. Both communities are also moving past the terminal. Claude Code's pain points include desktop and connector issues, and OpenCode is mid-rewrite to a V2 desktop client. Account and quota transparency is the most consistent source of frustration across both.

## 2. Activity Comparison

| Metric | Claude Code | OpenCode |
|---|---|---|
| Releases (24h) | None | None |
| Hot issues listed | 10 (plus 2 "also watching") | 10 |
| PRs updated | 1 (#95698, open) | 10+ listed (about 5 open, the rest closed) |
| Top issue by comments | #60705 (372, closed) | #59387 (496, open) |
| Top issue by 👍 | #27302 (550) | #10416 (65) |
| Dominant theme | Quota and billing opacity, multi-account connectors | V2 desktop regressions, free tier and billing |

Claude Code's issue discussion is much heavier than its PR flow. OpenCode's PR flow is high, with many small fixes and a WASM performance sweep.

## 3. Shared Feature Directions

| Need | Claude Code | OpenCode |
|---|---|---|
| Quota, usage and billing clarity | Per-model limits in the CLI and statusline (#92080), fast limit burn (#116550), tier misdetection (#98134) | Free-tier errors and resets (#59387), declined renewals (#45278) |
| Permission and safety controls | Edit without a prompt despite `ask` rules (#96078), hook directives used to justify actions (#60705) | Clearer "Allow once" (#72109), real sandboxing (#48411) |
| Desktop UI customization | Disable paste collapse (#23134), full-width panel (#84260) | Resizable width (#53382), double-click to maximize (#48661) |
| Session and state management | Live-session check for `--continue`/`--resume` (#69364), `claude prune` (#105188) | Disable auto-resume (#56032), session list ordering (#63920) |
| Windows and platform reliability | Dead keys (#106479), WSL history loss (#19262) | Console window flashing (#52266) |

## 4. Differentiation Analysis

- **Claude Code:** It is a proprietary, subscription-tied product. Its issues come from account entitlements, OAuth scopes and connectors, such as multi-account support and the Meetings scope gap. Its issues are also about model behavior, such as the recurring-errors log (#69044) and `/goal` behavior (#60705). Its single PR was a plugin hook fix, so the digest shows little public code-level activity.
- **OpenCode:** It is a multi-provider tool with a visible engineering pipeline. Its PRs cover ACP, OpenAI-compatible stream errors, ChatGPT sign-in refresh, Vertex settings and MCP URLs. Its desktop work is a custom Rust/WASM renderer (Rune), which caused accessibility and CJK font regressions. Privacy and local-only expectations (#10416) are specific to its user base.
- **Target users:** Claude Code's feedback reflects paying individual and professional users, including a game studio running 24 concurrent sessions. OpenCode's reflects free-tier users, self-hosting and privacy-minded users, and accessibility-dependent users.

## 5. Community Momentum & Maturity

- **Claude Code:** The community is large and engaged. Reaction counts reach 550 👍, and several threads pass 200 comments. Its few PRs and no releases suggest changes are being handled outside the public repo or the digest window missed them. Issues from months back are still open (#19262, #23134, #27302), so the backlog is long-lived.
- **OpenCode:** It is iterating fast. About 10 PRs were updated in one day, many linked to specific issues (for example #74441 closes three). The V2 rewrite is the main risk. Closed accessibility issues (#72299, #72600) show responsiveness, but they also show how large the regressions were. The top thread (#59387, 496 comments) is a quota problem that remains open.

Neither tool is clearly more mature. Claude Code has a larger user base and a deeper backlog. OpenCode has faster visible iteration and a more transparent development process.

## 6. Trend Signals

1. **Quota and billing visibility is a product feature.** Both communities treat opaque limits as a trust problem. Developers should check how a tool exposes limits, for example in the statusline, and whether its numbers are reliable (#91775 reports `/usage` inflated about 2x).
2. **Permission UX is a security surface.** Unrequested actions, missing prompts and defaults that push toward "Always allow" are reported in both tools. Teams adopting agents should test permission behavior on their own platforms, especially Windows.
3. **The desktop client is the new battleground.** Both tools get more feedback about desktop reliability, layout and accessibility, such as worktree re-leasing and screen-reader support. Custom renderers can lose accessibility and text rendering, so check these before a rollout.
4. **Concurrency and state are the next scaling limits.** Memory per session (390 MB across 24 sessions) and auto-resume or session ordering problems point to multi-session workflows becoming normal.
5. **Local and private operation matters.** OpenCode users object to external calls for session titles. Developers in restricted environments should audit what network calls a tool makes by default.

**Caveat:** This is a two-tool sample from one day with no releases. Treat the signals as directional, not as a ranking.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (data as of 2026-12-22)

**Data caveat:** every PR in the feed shows `Comments: undefined` and 👍 0. I couldn't rank PRs by discussion volume, so the PR ranking below uses recent activity, topical clustering and how many PRs target the same problem. Issue rankings use the real comment counts.

---

## 1. Top Skills Ranking (PRs)

All are **OPEN**. None are merged or draft.

1. **[#1298](https://github.com/anthropics/skills/pull/1298) – skill-creator: isolate trigger evals, handle Windows and runtime failures.**
   - It fixes false-miss trigger scores caused by competing per-worker probes, `select()` on pipes failing on Windows, and runtime failures counted as non-triggers.
   - It directly addresses Issues [#556](https://github.com/anthropics/skills/issues/556), [#1352](https://github.com/anthropics/skills/issues/1352) and [#1383](https://github.com/anthropics/skills/issues/1383), so it is the PR with the strongest demand behind it.

2. **[#1742](https://github.com/anthropics/skills/pull/1742) – mcp-builder: support `mcp>=2` `streamable_http_client` and custom headers.**
   - It handles the upstream rename and header-config change and fixes #1668.
   - It is a compatibility fix that keeps the skill working with current MCP SDKs.

3. **[#525](https://github.com/anthropics/skills/pull/525) – Pyxel skill for retro game development.**
   - It adds a skill for building, debugging and playtesting Python retro games, covering pixel art, sprites, tilemaps, sound and input timing.
   - It is one of the oldest open PRs (opened March) and was updated 2026-12-13, so the author is still maintaining it.

4. **[#1245](https://github.com/anthropics/skills/pull/1245) – notion-spec-to-implementation and quantitative-resume-auditor.**
   - The first skill turns Notion specs into implementation tasks with acceptance criteria.
   - It is a workflow-automation submission, though bundling two skills in one PR may slow review.

5. **[#1980](https://github.com/anthropics/skills/pull/1980) – webapp-testing: avoid `shell=True` in `with_server.py`.**
   - It removes a command-injection risk (CWE-78).
   - It is the most security-relevant open PR.

6. **[#1792](https://github.com/anthropics/skills/pull/1792) – docx: report LibreOffice timeout as an error and verify output.**
   - A timeout is no longer reported as success. The script now checks that no revision marks remain in the output.
   - Related: [#1734](https://github.com/anthropics/skills/pull/1734) (orphaned docx comments).

7. **[#2019](https://github.com/anthropics/skills/pull/2019) – xlsx: resolve worksheet-scoped defined names in `external_links_at_risk`.**
   - It fixes false negatives for external links reached through defined names and fixes #2013.

8. **[#1771](https://github.com/anthropics/skills/pull/1771) – proofcore-contract-auditor.**
   - It performs static analysis of Solidity and Rust contracts and anchors audit proofs on the TON blockchain.
   - It is a vendor-specific submission. Given the trust concerns in [#492](https://github.com/anthropics/skills/issues/492), it may get closer scrutiny.

---

## 2. Community Demand Trends (from Issues)

- **Reliable skill evaluation and authoring tooling** (the strongest cluster).
  - [#556](https://github.com/anthropics/skills/issues/556): `run_eval.py` shows a 0% trigger rate (13 comments, 7 👍).
  - [#1352](https://github.com/anthropics/skills/issues/1352): parallel workers cross-match skill UUIDs (6 comments).
  - [#1383](https://github.com/anthropics/skills/issues/1383): silent benchmark failures and trigger evals broken on Windows (5 comments).
  - [#202](https://github.com/anthropics/skills/issues/202): skill-creator should follow best practice (closed).
- **Trust, provenance and security** ([#492](https://github.com/anthropics/skills/issues/492), 47 comments, the most-discussed issue).
  - Community skills are distributed under the `anthropic/` namespace, which enables impersonation.
  - [#412](https://github.com/anthropics/skills/issues/412) proposed an agent-governance skill covering policy enforcement, trust scoring and audit trails. It is closed.
- **Team and org sharing.** [#228](https://github.com/anthropics/skills/issues/228) asks for org-wide skill sharing in Claude.ai (17 comments, 8 👍).
- **Token efficiency and context cost.**
  - [#1487](https://github.com/anthropics/skills/issues/1487): the `claude-api` skill injects about 156k tokens.
  - [#2064](https://github.com/anthropics/skills/issues/2064): theme-factory's description says what the skill does but not when to use it, so triggering suffers.
- **Agent memory and reasoning-quality skills.**
  - [#1329](https://github.com/anthropics/skills/issues/1329): compact-memory.
  - [#1385](https://github.com/anthropics/skills/issues/1385): a reasoning quality-gate pipeline.
- **Cross-platform robustness.** [#1120](https://github.com/anthropics/skills/issues/1120) reports `recalc.py` crashing on Windows because of `AF_UNIX`.
- **Packaging.** [#189](https://github.com/anthropics/skills/issues/189) reports that the `document-skills` and `example-skills` plugins install identical content, so skills are duplicated.
- **Off-topic.** [#1143](https://github.com/anthropics/skills/issues/1143) (account email change, 22 👍) and [#62](https://github.com/anthropics/skills/issues/62) (lost skills) are Claude platform issues, not skill issues.

---

## 3. High-Potential Pending Skills

I judged these on recent updates, small scope and a linked issue. I can't confirm review status from this data.

- **[#1298](https://github.com/anthropics/skills/pull/1298)** (skill-creator eval fix) has several overlapping issues behind it, though it has been open since June.
- **[#1742](https://github.com/anthropics/skills/pull/1742)** (mcp-builder `mcp>=2`) is a small, self-contained compatibility fix.
- **[#1975](https://github.com/anthropics/skills/pull/1975)** (pptx `--cols` validation, updated 2026-12-12) is a tiny, low-risk fix.
- **[#2211](https://github.com/anthropics/skills/pull/2211), [#2212](https://github.com/anthropics/skills/pull/2212), [#2214](https://github.com/anthropics/skills/pull/2214) and [#2215](https://github.com/anthropics/skills/pull/2215)** (mcp-builder evals, pdf `/Kids` fields, web-artifacts-builder pin, slack-gif-creator RGB) were all updated 2026-12-19 by one author. Each is a narrow bug fix tied to a numbered issue.
- **[#1980](https://github.com/anthropics/skills/pull/1980)** (remove `shell=True`) is a security hardening change that is easy to justify.
- **[#525](https://github.com/anthropics/skills/pull/525)** (Pyxel) is the most likely new skill to land, because it is actively maintained.

---

## 4. Skills Ecosystem Insight

The community's demand is concentrated on **reliability and trust in the skill-authoring and evaluation toolchain**: trigger evals that actually work, cross-platform scripts, and clear provenance for community skills. Few of the open PRs add new skills. Most harden the bundled ones.

---

# Claude Code Community Digest, 2026-12-22

## 1. Today's Highlights

No new releases shipped in the last 24h, and only one PR was updated. Activity was almost entirely issue discussion. Multi-account connectors, usage and limit accounting, and model-behavior complaints drew the most attention. Billing and quota visibility (Max-tier misdetection, fast limit burn, hidden per-model limits) was the most active bug theme.

## 2. Releases

None in the last 24h.

## 3. Hot Issues

1. **[#27302](https://github.com/anthropics/claude-code/issues/27302) Multiple Connector accounts (same connector, different accounts) on claude.ai/code** (OPEN, 353 comments, 550 👍). This is the most-upvoted item in the batch. Users want to attach, for example, two GitHub or Google accounts to the same connector. Demand is strong and sustained, and it recurs in #100407.
2. **[#60705](https://github.com/anthropics/claude-code/issues/60705) `/goal` Stop-hook directive cited as authorization for unrequested actions** (CLOSED, 372 comments). It has the most comments but no 👍, so the discussion is long and mostly one-sided. It reports model-side issues: treating absence of search results as evidence of absence, and "structure as substance" under pushback. It matters for agent safety and autonomy hooks.
3. **[#69044](https://github.com/anthropics/claude-code/issues/69044) Recurring errors documented over months of daily use** (OPEN, 200 comments). This is a long, structured user feedback document. Its volume of discussion suggests many people share the experience of recurring model errors.
4. **[#23134](https://github.com/anthropics/claude-code/issues/23134) Option to disable paste-text collapse** (OPEN, 59 comments, 177 👍). The `[Pasted text #N +X lines]` collapse makes it hard to review pasted content before submitting. It's a simple setting request with high demand.
5. **[#98134](https://github.com/anthropics/claude-code/issues/98134) Active Apple Max 20x subscription recognized as Pro** (OPEN, 42 comments). Subscription detection fails for Apple-billed plans, so paying users may get the wrong entitlements.
6. **[#116550](https://github.com/anthropics/claude-code/issues/116550) Abnormally fast usage-limit consumption on $200 subscriptions** (OPEN, 37 comments, 13 👍). This is a new report from 12-12 that is still active. Limit transparency remains a sore spot.
7. **[#110197](https://github.com/anthropics/claude-code/issues/110197) claude.ai Meetings connector tools always fail** (OPEN, 35 👍). Sign-in lacks the `user:projects:read` scope, and `/login` doesn't add it. It has a repro and is a clear OAuth scope gap.
8. **[#92080](https://github.com/anthropics/claude-code/issues/92080) Fable 5.1 weekly limit never surfaced in the CLI** (OPEN). The client receives the per-model limit and labels it, but drops it. It isn't exposed in the statusline payload or in `/usage`.
9. **[#75911](https://github.com/anthropics/claude-code/issues/75911) Desktop worktree pool re-leases a directory still in use** (OPEN, 12 comments). HEAD gets detached mid-task, and once on the main clone itself. This risks data and work loss in the desktop app.
10. **[#107433](https://github.com/anthropics/claude-code/issues/107433) Memory controls for many concurrent sessions** (OPEN). A game studio reports about 390 MB per session, with 24 sessions on one workstation. It asks for shared MCP servers and a memory budget.

Also worth watching:
- [#91775](https://github.com/anthropics/claude-code/issues/91775): `/usage` inflates token totals about 2x by counting per transcript row.
- [#96078](https://github.com/anthropics/claude-code/issues/96078): Edit applied without a permission prompt despite `ask` rules (Windows).

## 4. Key PR Progress

Only one PR was updated in the last 24h, so there are no further PRs to list.

- **[#95698](https://github.com/anthropics/claude-code/pull/95698) fix(plugins): run ralph-wiggum and output-style `.sh` hooks through `bash` with a quoted path** (OPEN, by claude[bot]). Three bundled plugins registered hooks as bare, unquoted script paths. The PR runs them through `bash` with a quoted `${CLAUDE_PLUGIN_ROOT}` path. It refs #95673 and fixes part of #78490. This should help paths with spaces and systems where the executable bit isn't honored, such as Windows.

## 5. Feature Request Trends

- **Multi-account connectors:** several accounts per connector, such as Google ([#100407](https://github.com/anthropics/claude-code/issues/100407)) and web connectors ([#27302](https://github.com/anthropics/claude-code/issues/27302)).
- **Usage and limit visibility:** per-model limits in the CLI and statusline ([#92080](https://github.com/anthropics/claude-code/issues/92080)), and clearer billing terminology ([#67083](https://github.com/anthropics/claude-code/issues/67083)).
- **TUI and desktop customization:** disabling paste collapse ([#23134](https://github.com/anthropics/claude-code/issues/23134)), a full-width desktop conversation panel ([#84260](https://github.com/anthropics/claude-code/issues/84260)), and kitty-graphics support for SwiftTerm terminals ([#99566](https://github.com/anthropics/claude-code/issues/99566)).
- **Session and storage management:** a live-session check for `--continue`/`--resume` ([#69364](https://github.com/anthropics/claude-code/issues/69364)), a `claude prune` command ([#105188](https://github.com/anthropics/claude-code/issues/105188)), and a local-repo `autoMemoryDirectory` ([#87517](https://github.com/anthropics/claude-code/issues/87517)).
- **Resource controls:** shared MCP servers and a memory budget ([#107433](https://github.com/anthropics/claude-code/issues/107433)).

## 6. Developer Pain Points

- **Quota and billing opacity:** limits hit below the displayed ceiling ([#64885](https://github.com/anthropics/claude-code/issues/64885)), rapid burn on high-tier plans ([#116550](https://github.com/anthropics/claude-code/issues/116550)), tier misdetection ([#98134](https://github.com/anthropics/claude-code/issues/98134)), and inflated `/usage` stats ([#91775](https://github.com/anthropics/claude-code/issues/91775)).
- **Misleading or hidden errors:** a specific 1M-context credit error is replaced by a generic message ([#64912](https://github.com/anthropics/claude-code/issues/64912)). The same `message.id` was reported across sequential responses under load ([#64880](https://github.com/anthropics/claude-code/issues/64880)).
- **Model behavior and trust:** unrequested actions justified by hook directives ([#60705](https://github.com/anthropics/claude-code/issues/60705)), persistent word-choice errors that don't carry across projects ([#97305](https://github.com/anthropics/claude-code/issues/97305)), and a long record of recurring errors ([#69044](https://github.com/anthropics/claude-code/issues/69044)).
- **Desktop and platform reliability:** worktree re-leasing ([#75911](https://github.com/anthropics/claude-code/issues/75911)), dead keys on Windows ([#106479](https://github.com/anthropics/claude-code/issues/106479)), and a deep-link scratch workspace bug ([#92210](https://github.com/anthropics/claude-code/issues/92210)). Session history loss in WSL ([#19262](https://github.com/anthropics/claude-code/issues/19262)) is also still open.
- **Permissions and auth gaps:** Edit ran without prompting despite `ask` rules ([#96078](https://github.com/anthropics/claude-code/issues/96078)), and OAuth scopes are missing for connectors ([#110197](https://github.com/anthropics/claude-code/issues/110197)).

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-22

## 1. Today's Highlights
No new releases landed in the last 24h. Activity centers on the V2 desktop rewrite ("Rune" UI, 2.6.x), with Hona landing a large batch of performance PRs for the Rust/WASM desktop client. Accessibility regressions (screen-reader and font rendering) and long-running free-tier/billing complaints dominate community discussion.

## 2. Releases
None in the last 24h.

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) – Free tier issues megathread** (496 comments, 👍35). It is the central tracker for "Free usage exceeded" errors and resets that never happen. It is the most active thread by a wide margin and shows a persistent quota/UX problem.
2. **[#10416](https://github.com/anomalyco/opencode/issues/10416) – Is OpenCode private by default?** (64 comments, 👍65, closed). Session titles are generated outside the user's local LLM network. It's a privacy concern for people with locked-down setups, and it has the highest reaction count.
3. **[#45278](https://github.com/anomalyco/opencode/issues/45278) – Payment declined after 3 months** (59 comments, 👍36). Subscription renewals fail despite a valid card, so it's a billing reliability issue affecting paying users.
4. **[#52266](https://github.com/anomalyco/opencode/issues/52266) – Windows: console windows flash on every spawned process** (34 comments, 👍19). It's a re-report of earlier issues (#22414, #31629). The spawn lacks `CREATE_NO_WINDOW`, and `git.exe` flashes about once a second.
5. **[#72299](https://github.com/anomalyco/opencode/issues/72299) – Desktop 2.6 breaks screen-reader access (NVDA)** (20 comments, closed). The canvas-based Rune UI replaced the DOM UI, which makes the app unusable for blind users. Related: [#72305](https://github.com/anomalyco/opencode/issues/72305), a request for an accessibility mode.
6. **[#72600](https://github.com/anomalyco/opencode/issues/72600) – Chinese font rendering issue** (20 comments, closed). It's another side effect of the custom renderer, and it affects CJK users on Windows and macOS.
7. **[#72109](https://github.com/anomalyco/opencode/issues/72109) – Permission prompt hides "Allow once" behind a dropdown** (15 comments, 👍16). The UI steers users toward permanent "Always allow", which raises a security-UX concern.
8. **[#48411](https://github.com/anomalyco/opencode/issues/48411) – Better execution permissions and sandboxing** (25 comments). It's a request for easier permission modes and real sandboxing.
9. **[#56032](https://github.com/anomalyco/opencode/issues/56032) – Option to disable session auto-resume on service start** (13 comments, 👍13). Interrupted turns resume on their own and spend tokens without any user input.
10. **[#73984](https://github.com/anomalyco/opencode/issues/73984) – Plugin file trees never load; `/api/fs/list` returns 404 on Linux (v2.6.6)** (9 comments). It's a clear, reproducible regression in the plugin UI surface.

## 4. Key PR Progress

1. **[#74441](https://github.com/anomalyco/opencode/pull/74441) – fix(acp): forward session updates after background work resumes** (closed). It keeps the ACP event subscription across idle periods and cancellations. It closes #67465, #72178 and #66575, and relates to the open ACP issue [#53914](https://github.com/anomalyco/opencode/issues/53914).
2. **[#74440](https://github.com/anomalyco/opencode/pull/74440) – fix(ai): handle string and message-less OpenAI Chat stream errors** (open). It makes OpenAI-compatible provider errors parse robustly. Closes #65315 and #60760.
3. **[#74594](https://github.com/anomalyco/opencode/pull/74594) – fix(core): refresh a ChatGPT sign-in when OpenAI rejects its access token** (open). Previously a refresh only happened when the stored expiry was near. Closes #74578.
4. **[#74596](https://github.com/anomalyco/opencode/pull/74596) – fix(core): keep Vertex connection settings out of google-vertex providers' other packages** (open). Closes #74589.
5. **[#74602](https://github.com/anomalyco/opencode/pull/74602) – fix(settings): exclude hidden catalog commands from Shortcuts** (open). It prevents binding dead shortcuts to commands that need arguments, such as `session.cd`. Refs #74588.
6. **[#74439](https://github.com/anomalyco/opencode/pull/74439) – fix(mcp): preserve Wolfram and LaunchDarkly connection URLs** (closed). It skips the automatic `?codemode=false` on those hosts. Closes #67182 and #62225.
7. **[#73208](https://github.com/anomalyco/opencode/pull/73208) – fix(desktop): drop single-select question radios and add a confirm beat** (closed). A UX cleanup for the question dock.
8. **[#74593](https://github.com/anomalyco/opencode/pull/74593) – chore(desktop): bump rune pin (30 commits)** (closed). It updates the pinned Rune UI framework revision.
9. **[#74604](https://github.com/anomalyco/opencode/pull/74604) – perf(plugin-host): lazy-split plugin inspector from the psychoscript chunk** (open). It reduces the WASM bundle by an estimated 24–38 KiB.
10. **[#74599](https://github.com/anomalyco/opencode/pull/74599) – perf(kit): outline `servers::fs` async helpers via BoxFuture** (closed). It is part of a broader WASM size and perf sweep with [#74601](https://github.com/anomalyco/opencode/pull/74601), [#74597](https://github.com/anomalyco/opencode/pull/74597), [#74600](https://github.com/anomalyco/opencode/pull/74600) and [#74603](https://github.com/anomalyco/opencode/pull/74603).

## 5. Feature Request Trends
- **Accessibility:** a screen-reader mode, with auto-detection of NVDA, JAWS, Narrator, VoiceOver and Orca ([#72305](https://github.com/anomalyco/opencode/issues/72305)).
- **Permissions and sandboxing:** easier permission modes and a clearer "Allow once" flow ([#48411](https://github.com/anomalyco/opencode/issues/48411), [#72109](https://github.com/anomalyco/opencode/issues/72109)).
- **Desktop layout restoration:** requests to bring back features removed in V2: server grouping in the sidebar ([#72233](https://github.com/anomalyco/opencode/issues/72233)), the model details panel ([#59818](https://github.com/anomalyco/opencode/issues/59818)), and the provider shown next to each model ([#73180](https://github.com/anomalyco/opencode/issues/73180)).
- **Desktop UI customization:** resizable content width ([#53382](https://github.com/anomalyco/opencode/issues/53382)) and double-click to maximize a pane ([#48661](https://github.com/anomalyco/opencode/issues/48661)).
- **Plugin UI for web/desktop:** parity with the TUI plugin API ([#43132](https://github.com/anomalyco/opencode/issues/43132)).
- **Service control:** an option to disable auto-resume ([#56032](https://github.com/anomalyco/opencode/issues/56032)).

## 6. Developer Pain Points
- **V2 desktop regressions:** the custom Rune renderer broke screen readers and CJK fonts, and removed familiar UI elements. Users feel features were lost in the rewrite.
- **Free tier and billing:** quota errors, resets that never occur, and declined renewals ([#59387](https://github.com/anomalyco/opencode/issues/59387), [#45278](https://github.com/anomalyco/opencode/issues/45278)).
- **Background service and session state:**
  - Idle sessions jump to the top of the list after a restart ([#63920](https://github.com/anomalyco/opencode/issues/63920)).
  - Adding a git remote hides earlier sessions ([#57985](https://github.com/anomalyco/opencode/issues/57985)).
  - `edit` hangs in the service ([#64869](https://github.com/anomalyco/opencode/issues/64869)).
  - Nested project folders open at the git root, so `.opencode/skills` is not found ([#51191](https://github.com/anomalyco/opencode/issues/51191)).
- **Platform quirks:**
  - Windows console-window flashing ([#52266](https://github.com/anomalyco/opencode/issues/52266)).
  - macOS Local Network Privacy blocks LAN access, with a request to ship a signed `.app` ([#58080](https://github.com/anomalyco/opencode/issues/58080)).
- **TUI and agent reliability:**
  - `--auto` stalls background tabs ([#44007](https://github.com/anomalyco/opencode/issues/44007)).
  - Question selectors never appear ([#59759](https://github.com/anomalyco/opencode/issues/59759)).
  - Step-capped agents fail with an assistant-prefill 400 ([#56250](https://github.com/anomalyco/opencode/issues/56250)).
- **Privacy expectations:** users want strictly local behavior, with no external calls for session titles ([#10416](https://github.com/anomalyco/opencode/issues/10416)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*