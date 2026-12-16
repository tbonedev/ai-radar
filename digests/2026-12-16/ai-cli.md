# AI CLI Tools Community Digest 2026-12-16

> Generated: 2026-12-16 02:46 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# AI CLI Tools Cross-Tool Comparison, 2026-12-16

Scope: Claude Code and OpenCode, the two tools in today's digests. All figures come from the digests. They count the items each digest lists, not the full platform totals.

## 1. Ecosystem Overview

Both communities have moved past basic coding assistance. Their open issues now concern agent orchestration (`/goal`, subagents), extensibility (hooks, mods, plugins), account and quota management, and desktop clients. The pain points are mostly operational: usage limits, auth friction, Windows polish and silent regressions. Claude Code's feedback centers on its first-party product experience (billing, accounts, Chrome and Desktop). OpenCode's centers on multi-provider reliability (the Go gateway, DeepSeek, ChatGPT-subscription auth) and fast open-source iteration.

## 2. Activity Comparison

| Dimension | Claude Code | OpenCode |
|---|---|---|
| Hot issues listed | 10 | 10 entries, covering about 16 issue numbers |
| Most active thread | #34229 phone verification (757 comments, 818 👍) | #59387 free-tier issues (473 comments, 33 👍) |
| Highest 👍 | #18435 multi-account (1213) | #59387 (33) |
| PRs updated in 24h | 1 (docs only, #27717) | About 14 referenced (features and fixes) |
| Release today | v2.1.348 | None |
| Release highlights | `UserPromptSubmit` hook `attachments`; fullscreen text selection and link opening | None. `session_tools` graduated to release builds via PR #71503 |
| New regressions | Amazon.com block in Chrome (#114233), Desktop usage ring removed (#116860) | DeepSeek V4.1 Flash 400s (#71450, #71197), runaway disk writes (#67112) |

Claude Code's engagement is much higher per issue, with very large comment and 👍 counts. Its PR visibility is almost nil, which is typical of a mostly closed development process. OpenCode shows the opposite pattern, with modest per-issue engagement and heavy public PR flow.

## 3. Shared Feature Directions

| Need | Claude Code | OpenCode |
|---|---|---|
| Multi-agent and subagent control | Cross-session channel (#87954), `/goal` Stop-hook control (#94041) | Foreground subagents (#64073), child-session tools (#59566), subagent `sessionID` continuation (#59293) |
| Extensibility and automation | Hooks, plugins and mods (#91870); hook `attachments` | Cross-session tools (PR #71503), goal plugin (PR #71545) |
| Persistence and continuity | Settings sync (#22648), portable memory (#25739), session handoff (#11455) | Permissions across sessions (#20066), project rename without losing history (#44256) |
| Desktop UI configurability | Usage indicator (#90708), spellcheck languages (#88502) | Message timestamps (#62857), Inbox side panel (#67681), session sorting (PR #71529) |
| Account and quota clarity | Multi-account (#18435, #27302), faster-than-expected limit drain (#116550) | Free-tier resets (#59387), ChatGPT quota mismatch (#62529) |
| Windows quality | Console windows flash on every subprocess spawn (#66540) | Console flash (#52266), startup panic (PR #71544) |
| Session recovery | Safety-flag contamination of a whole session (#63751) | One bad image bricks a session (#52042) |

## 4. Differentiation Analysis

- **Product posture.** Claude Code is a vendor-integrated product. Its issues cover Claude in Chrome, claude.ai connectors, the Desktop app and plan tiers. OpenCode is provider-agnostic. Its issues revolve around routing across gateways and models (Go, DeepSeek, ChatGPT sign-in).
- **Target users.** Claude Code serves paying subscribers on $100–$200 plans and non-developer or hybrid users (Amazon Ads and KDP workflows, `/buddy` attachment). OpenCode appeals more to power users who bring their own models, run multi-client and self-hosted setups (`opencode acp`, machine links, local server auth), and use free tiers.
- **Technical approach.**
  - Claude Code puts safety and policy in the product itself (cyber safeguards, domain blocks), and extensibility goes through hooks and mods.
  - OpenCode is moving toward a client/server architecture. Evidence includes managed-service ports, multi-user login groundwork (PR #65871), peer control with relays, and a cli-rs port (PR #71518).
- **Failure modes.** Claude Code's failures are policy-driven and server-side (account verification, domain blocks, usage metering). OpenCode's are integration-driven (provider payload mismatches, DSML tool-call garbage, route-dependent context limits).

## 5. Community Momentum & Maturity

- **Claude Code** has the larger and more emotionally invested community. Its top issues run to hundreds of comments and 1,000+ 👍. The issues are long-lived: #34229 has been open since March and #18435 is a long-standing demand. It shipped a release today, but visible fixes to the backlog are scarce. The community reads silent product changes (`/buddy`, usage ring, effort setting) as maturity gaps in communication, not in features.
- **OpenCode** shows faster visible iteration, with about 14 PRs surfaced in 24 hours across desktop UX, Windows stability, subagents and server architecture. Its release train paused today, so builds appear to ship continuously. Quality signals are mixed: high-severity Windows and provider issues stay open, and the risk is that fast iteration outpaces regression control (the 1214 DeepSeek build change broke image sessions).

## 6. Trend Signals

1. **Cost and quota transparency is now a top-tier requirement.** Both communities report limit confusion (#116550, #59387, #62529). Tools that show remaining quota and cache effects will have an edge.
2. **Agent loops need stop and recovery controls.** Examples are the `/goal` re-firing (#94041), subagent continuation and brickable sessions. Developers should expect to need explicit cancel, acknowledge and resume primitives.
3. **Multi-account and multi-profile support is becoming table stakes** for professional and team use.
4. **Silent behavior changes erode trust.** Changelog discipline matters as much as feature velocity, so decision-makers should weigh a vendor's communication record.
5. **Multi-provider routing introduces a new class of bugs** (modality support, context limits, tool-call formats). Teams that depend on gateways should pin model builds and test image and long-context paths.
6. **Windows remains a recurring weak spot** in both tools (console flashing in each). Windows-heavy teams should validate this before standardizing.

**Reference guidance:** Choose Claude Code for a tightly integrated, vendor-supported experience, and accept policy and quota opacity. Choose OpenCode for model and provider flexibility and a fast-moving, inspectable codebase, and budget for integration testing and occasional regressions.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (as of 2026-12-16)

**Data caveat:** every PR in this feed has `Comments: undefined` and 👍 0. I could not rank PRs by comment count. The PR order below follows the feed's order, and I weighted recent activity and relevance to core skills. Issue comment counts are real. All 20 PRs shown are still **OPEN**, and none are merged.

## 1. Top Skills Ranking (PRs)

| # | PR | What it does | Status / notes |
|---|---|---|---|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) mcp-builder: `mcp>=2` support | Handles the rename to `streamable_http_client` and moves custom headers to `http_client`. Fixes #1668. | Open, last updated 2026-10-08. A compatibility fix for the MCP SDK v2 migration. |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) skill-creator: isolate trigger evals | Fixes false-negative trigger scores caused by competing per-worker probes, Windows `select()` failures, and runtime errors counted as non-triggers. | Open. Overlaps with issues [#556](https://github.com/anthropics/skills/issues/556) and [#1352](https://github.com/anthropics/skills/issues/1352). |
| 3 | [#525](https://github.com/anthropics/skills/pull/525) pyxel skill | Retro game development in Python: sprites, tilemaps, sound, and playtesting. | Open since March, updated 2026-12-13. It is the most recently active new-skill PR. |
| 4 | [#1245](https://github.com/anthropics/skills/pull/1245) notion-spec-to-implementation + quantitative-resume-auditor | Turns Notion specs into implementation tasks with acceptance criteria. | Open, updated 2026-10-15. It bundles two unrelated skills, which may slow review. |
| 5 | [#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing: drop `shell=True` | Removes a command-injection risk (CWE-78) in `with_server.py`. | Open. A security hardening fix. |
| 6 | [#1792](https://github.com/anthropics/skills/pull/1792) docx: LibreOffice timeout handling | Reports a timeout as an error and checks the output for leftover revision marks before claiming success. | Open. Improves docx reliability. |
| 7 | [#2019](https://github.com/anthropics/skills/pull/2019) xlsx: external-link detection | Resolves worksheet-scoped defined names and aliases in `external_links_at_risk`. Fixes #2013. | Open. |
| 8 | [#1796](https://github.com/anthropics/skills/pull/1796) skill-creator: exclude output archive | Stops the packager from adding the archive it is writing into itself. | Open, updated 2026-12-12. |

## 2. Community Demand Trends (from Issues)

1. **Reliable skill evaluation and authoring tooling.** This is the strongest theme, with [#556](https://github.com/anthropics/skills/issues/556) (13 comments, 0% trigger rate), [#1352](https://github.com/anthropics/skills/issues/1352) (parallel workers cross-match UUIDs), [#1394](https://github.com/anthropics/skills/issues/1394) (eval-viewer XSS) and [#202](https://github.com/anthropics/skills/issues/202) (skill-creator should follow best practice).
2. **Security and trust.** [#492](https://github.com/anthropics/skills/issues/492) has the most comments of any issue (46). It reports community skills distributed under the `anthropic/` namespace, which blurs the trust boundary.
3. **Sharing and distribution.** [#228](https://github.com/anthropics/skills/issues/228) asks for org-wide skill sharing in Claude.ai, and [#189](https://github.com/anthropics/skills/issues/189) reports duplicate skills from the `document-skills` and `example-skills` plugins.
4. **Context efficiency.** [#1487](https://github.com/anthropics/skills/issues/1487) reports `claude-api` injecting about 156k tokens in one call. [#2064](https://github.com/anthropics/skills/issues/2064) says the `theme-factory` description doesn't say when to use it.
5. **Windows and cross-platform robustness.** [#1120](https://github.com/anthropics/skills/issues/1120) covers an `AF_UNIX` crash in xlsx `recalc.py`.
6. **Proposed new skill directions:**
   - Agent memory: [#1329](https://github.com/anthropics/skills/issues/1329) (compact-memory).
   - Output quality gates: [#1385](https://github.com/anthropics/skills/issues/1385) (reasoning quality gate pipeline).
   - Agent safety: [#412](https://github.com/anthropics/skills/issues/412) (agent-governance, closed).
7. **Off-topic note:** [#1143](https://github.com/anthropics/skills/issues/1143) has the most 👍 (22). It is a Claude account-email request, not a skill request.

## 3. High-Potential Pending Skills

These are open, recently active, and small or low-risk, so they are the likeliest to land:
- [#1796](https://github.com/anthropics/skills/pull/1796) (skill-creator packaging fix, updated 12-12): small and self-contained.
- [#1975](https://github.com/anthropics/skills/pull/1975) (pptx `--cols` validation, updated 12-12): a one-line argparse fix for #1809.
- [#525](https://github.com/anthropics/skills/pull/525) (pyxel, updated 12-13): the only actively maintained new-skill PR.
- [#1730](https://github.com/anthropics/skills/pull/1730) (academy-guide dead URLs, updated 12-02): trivial doc fix.
- [#1681](https://github.com/anthropics/skills/pull/1681) (package_skill.py direct execution, updated 11-19).
- [#1298](https://github.com/anthropics/skills/pull/1298) and [#1742](https://github.com/anthropics/skills/pull/1742): high-impact fixes tied to heavily discussed issues, though they have sat unmerged for months.
- [#1980](https://github.com/anthropics/skills/pull/1980) (webapp-testing `shell=True` removal): a security fix that deserves priority.

Many of these PRs have been open for months, so the review backlog may matter more than technical merit.

## 4. Skills Ecosystem Insight

The community's demand is concentrated on making the existing skills and the skill-creator/eval toolchain reliable, secure, and token-efficient. That means trigger evals, Windows support, injection safety and context bloat. New domain skills come second.

---

# Claude Code Community Digest, 2026-12-16

## 1. Today's Highlights

v2.1.348 adds `attachments` to `UserPromptSubmit` hook input, so hooks now receive the images and documents sent with a prompt. It also adds keyboard text selection and link opening in fullscreen mode. On the community side, usage-limit drain on $200 plans, a Claude in Chrome block on amazon.com, and UI regressions in the Desktop app (the missing usage ring) dominate the new reports.

## 2. Releases

**[v2.1.348](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)**. The release notes in the data are truncated, so this covers only the visible items.
- `UserPromptSubmit` hooks now receive `attachments`: the images and documents sent with the prompt, with a file path for each image. Hooks can inspect or log attachments without parsing the transcript.
- Fullscreen mode gains keys to select text and open links. `Shift+Left` at an empty prompt shows a cursor to select from, and `Ctrl+]` is also added (its function is cut off in the notes).

## 3. Hot Issues

1. **[#34229](https://github.com/anthropics/claude-code/issues/34229) Phone verification** (757 comments, 818 👍, open, labeled `invalid`). This is the most active thread by a wide margin, and it has been open since March. It points to a persistent account-verification blocker. The `invalid` label suggests it is not really a CLI bug, but users keep gathering there.
2. **[#60705](https://github.com/anthropics/claude-code/issues/60705) `/goal` Stop-hook behavior cited as authorization for unrequested actions** (360 comments, closed). It reports model-side patterns that user `CLAUDE.md` rules did not catch. Examples are treating absence from search results as evidence of absence, and substituting structure for substance under pushback. It matters for agent-safety and instruction-following.
3. **[#114233](https://github.com/anthropics/claude-code/issues/114233) Claude in Chrome blocks all of amazon.com** (244 comments, 346 👍, regression). Since Dec 5 every amazon.com page returns "not allowed due to safety restrictions". This breaks Amazon Ads and KDP workflows that worked through Dec 4. It looks like a server-side policy change.
4. **[#18435](https://github.com/anthropics/claude-code/issues/18435) Multiple Claude accounts in the Desktop app** (291 comments, 1213 👍). It has the highest 👍 count of any issue today and is a long-running demand for profile switching.
5. **[#45596](https://github.com/anthropics/claude-code/issues/45596) Bring back `/buddy`** (267 comments, 1209 👍). The `/buddy` skill disappeared in v2.1.97 with no changelog entry. The thread shows strong emotional attachment, and users complain about the unannounced removal.
6. **[#27302](https://github.com/anthropics/claude-code/issues/27302) Multiple connector accounts on claude.ai/code** (346 comments, 540 👍). Users want the same connector (such as GitHub) with different accounts. It touches auth, MCP and web integration.
7. **[#91870](https://github.com/anthropics/claude-code/issues/91870) "Mods" for extensibility** (292 comments). The author reports it is live, with continuing community updates. It is a hooks and plugins extensibility effort.
8. **[#116550](https://github.com/anthropics/claude-code/issues/116550) Abnormally fast usage-limit consumption on $200 plans** (18 comments, new Dec 12). It echoes the older [#100746](https://github.com/anthropics/claude-code/issues/100746) (closed). Cost transparency remains a sore spot.
9. **[#116860](https://github.com/anthropics/claude-code/issues/116860) Desktop (Windows): usage ring gone since the Dec 13 web update** (13 comments, 12 👍, regression). It relates to [#90708](https://github.com/anthropics/claude-code/issues/90708), which asks for the context-usage indicator or a configurable footer widget.
10. **[#94041](https://github.com/anthropics/claude-code/issues/94041) Native `/goal` Stop hook re-fires indefinitely** (13 comments, `area:hooks`). There is no way to acknowledge a hold, and only the built-in repeated-block safety valve ends the loop. It connects to the model-behavior concerns in #60705.

## 4. Key PR Progress

Only one PR was updated in the last 24 hours, so there is no list of 10:

- **[#27717](https://github.com/anthropics/claude-code/pull/27717) docs: Add missing frontmatter fields to command reference** (closed). It adds five documented fields (`name`, `user-invocable`, `context`, `agent`, `hooks`) that were missing from the plugin-dev frontmatter reference doc.

## 5. Feature Request Trends

- **Multi-account and profile management:** several accounts in Desktop ([#18435](https://github.com/anthropics/claude-code/issues/18435)) and several connector accounts on the web ([#27302](https://github.com/anthropics/claude-code/issues/27302)).
- **Cross-device continuity:** account-level settings sync ([#22648](https://github.com/anthropics/claude-code/issues/22648)), portable project memory ([#25739](https://github.com/anthropics/claude-code/issues/25739)) and session handoff ([#11455](https://github.com/anthropics/claude-code/issues/11455)).
- **Extensibility:** hooks, plugins and mods ([#91870](https://github.com/anthropics/claude-code/issues/91870)).
- **Multi-agent collaboration:** a cross-session channel between two users' sessions ([#87954](https://github.com/anthropics/claude-code/issues/87954)).
- **Desktop UI configurability:** context-usage indicator ([#90708](https://github.com/anthropics/claude-code/issues/90708)) and multiple simultaneous spellcheck languages ([#88502](https://github.com/anthropics/claude-code/issues/88502)).
- **Personality and fun features:** restoring `/buddy` ([#45596](https://github.com/anthropics/claude-code/issues/45596)).

## 6. Developer Pain Points

- **Usage limits and cost opacity.** Limits drain faster than expected ([#116550](https://github.com/anthropics/claude-code/issues/116550), [#100746](https://github.com/anthropics/claude-code/issues/100746)). Prompt-cache invalidation after tool results is a suspected cause ([#91514](https://github.com/anthropics/claude-code/issues/91514)). Subscription tiers are misrecognized ([#98134](https://github.com/anthropics/claude-code/issues/98134)).
- **Instruction adherence.** `CLAUDE.md` rules are ignored ([#2544](https://github.com/anthropics/claude-code/issues/2544)). Users document recurring model errors over months ([#69044](https://github.com/anthropics/claude-code/issues/69044)).
- **Safety false positives.** One cyber-safeguard hit can contaminate a whole session ([#63751](https://github.com/anthropics/claude-code/issues/63751)). Chrome blocks whole domains without explanation ([#114233](https://github.com/anthropics/claude-code/issues/114233)).
- **Auth and account friction.** Phone verification ([#34229](https://github.com/anthropics/claude-code/issues/34229)) and forced daily re-login on Linux Desktop ([#89812](https://github.com/anthropics/claude-code/issues/89812)).
- **Windows and Desktop polish.** Console windows flash on every subprocess spawn ([#66540](https://github.com/anthropics/claude-code/issues/66540)). Agent view uses a stale terminal width after a resize ([#80123](https://github.com/anthropics/claude-code/issues/80123)). Spellcheck cannot be turned off ([#58693](https://github.com/anthropics/claude-code/issues/58693)).
- **Tool correctness.** Write/Edit silently decode `\uXXXX` in file content ([#72957](https://github.com/anthropics/claude-code/issues/72957)).
- **Silent product changes and regressions.** Examples are the `/buddy` removal, the Dec 13 usage-ring removal ([#116860](https://github.com/anthropics/claude-code/issues/116860)) and the removal of the effort setting from Project settings ([#106126](https://github.com/anthropics/claude-code/issues/106126)).

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-12-16

## 1. Today's Highlights
No new releases landed in the last 24h. Activity centered on DeepSeek V4.1 Flash on the Go gateway: the 1214 build triggered HTTP 400 errors and rejected sessions that contain images. Several Windows reliability issues also stayed prominent, including a disk-write runaway and console-window flashing. On the PR side, the project graduated cross-session tools (`session.create` and `session.prompt`) to release builds and shipped a flurry of desktop UX features.

## 2. Releases
None in the last 24h.

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) Free tier issues (473 comments, 33 👍).** This is the canonical thread for "Free usage exceeded" errors and resets that never happen. It is by far the most active issue, which suggests the free-tier quota and reset logic is a major source of user friction.
2. **[#64073](https://github.com/anomalyco/opencode/issues/64073) Restore foreground subagent execution (43 comments, 26 👍).** Users want blocking subagent runs back in v2. It is the top feature request by engagement.
3. **[#52266](https://github.com/anomalyco/opencode/issues/52266) Windows: spawned console processes flash black windows (29 comments, 17 👍).** The spawn path doesn't pass `CREATE_NO_WINDOW`, so `git.exe` flashes about once per second. It is a re-report of earlier issues, so the problem has recurred.
4. **[#50206](https://github.com/anomalyco/opencode/issues/50206) Malformed XML/DSML tool-call output from Go models (severity:high, 23 comments).** Models emit DSML text instead of valid tool-call payloads, so tool execution fails.
5. **[#71450](https://github.com/anomalyco/opencode/issues/71450) and [#71197](https://github.com/anomalyco/opencode/issues/71197) DeepSeek V4.1 Flash HTTP 400s (13 and 10 comments).** After Go switched to the 1214 build, sessions with history images fail with "multimodal input is not supported". Long agent sessions also fail with `invalid_request_error`. Related: [#50761](https://github.com/anomalyco/opencode/issues/50761) (route-dependent context limits) and [#57849](https://github.com/anomalyco/opencode/issues/57849) (21–178s header stalls).
6. **[#67112](https://github.com/anomalyco/opencode/issues/67112) Software wrote about 130GB to disk (severity:high, Windows, v2.4.2).** There is no repro steps yet and the report is serious. Triage has labeled it repro-simulated.
7. **[#62529](https://github.com/anomalyco/opencode/issues/62529) ChatGPT subscription-sharing limit error despite available allowance (21 comments, 11 👍).** The error appears while the usage page shows plenty of quota left. A related sign-in failure with HTTP 403 is in [#69700](https://github.com/anomalyco/opencode/issues/69700).
8. **[#52042](https://github.com/anomalyco/opencode/issues/52042) A provider image rejection bricks the session (15 comments).** The generic 400 hides the real provider error, and there is no recovery path.
9. **[#54267](https://github.com/anomalyco/opencode/issues/54267) Relaunch fails with "Managed service port already in use" (15 comments).** The fixed port collides with a previous background service that hasn't exited.
10. **[#59293](https://github.com/anomalyco/opencode/issues/59293) Subagent `sessionID` continuation always fails (13 comments).** The tool receives `"ses"` instead of the real ID. Related: [#59566](https://github.com/anomalyco/opencode/issues/59566), which asks for child-session observability and recovery tools.

## 4. Key PR Progress

1. **[#71503](https://github.com/anomalyco/opencode/pull/71503)** (closed): Graduates the `session_tools` flag so `opencode.session.create` and `opencode.session.prompt` work in release builds. Automations can then report back to a session.
2. **[#71544](https://github.com/anomalyco/opencode/pull/71544):** Fixes a Windows Desktop startup panic when stdio handles are invalid or closed (closes #71533).
3. **[#71545](https://github.com/anomalyco/opencode/pull/71545):** Stops the goal plugin's startup sweep from pausing goals owned by another live server. This matters for `opencode acp` and standalone setups (fixes #62145).
4. **[#71540](https://github.com/anomalyco/opencode/pull/71540):** Keeps a background subagent's TUI activity summary in the running state while its child works.
5. **[#71517](https://github.com/anomalyco/opencode/pull/71517):** Preserves output-limit continuations in Code Mode `agent()` and `worker.ask()` results. Previously they returned only the newest assistant message.
6. **[#71528](https://github.com/anomalyco/opencode/pull/71528):** Quiet-cancels persistent shells when `opencode run` exits. It follows up on #71470 and #71481.
7. **[#65871](https://github.com/anomalyco/opencode/pull/65871):** Adds local server identity and auth options. It is the first piece of multi-user login (#65873) and changes nothing for a running server yet.
8. **[#67111](https://github.com/anomalyco/opencode/pull/67111):** Makes experimental machine links recoverable, with timeouts on peer control requests, and makes relays opt-in.
9. **[#68061](https://github.com/anomalyco/opencode/pull/68061):** Adds syntax highlighting for commands in TUI permission prompts (closes #54700).
10. **Desktop UX batch:** [#71526](https://github.com/anomalyco/opencode/pull/71526) makes permission prompts more compact. [#71531](https://github.com/anomalyco/opencode/pull/71531) adds an opt-in confirmation before archiving. [#71530](https://github.com/anomalyco/opencode/pull/71530) adds a toggle for image-paste @mentions. [#71529](https://github.com/anomalyco/opencode/pull/71529) adds Sort by to the Sessions menu. [#70509](https://github.com/anomalyco/opencode/pull/70509) (closed) added moving sessions between projects. Also in flight: [#71518](https://github.com/anomalyco/opencode/pull/71518), which ports TUI and Mini fixes to cli-rs.

## 5. Feature Request Trends
- **Subagent and orchestration control:** foreground execution ([#64073](https://github.com/anomalyco/opencode/issues/64073)) and child-session status, messages, fork and cancel tools ([#59566](https://github.com/anomalyco/opencode/issues/59566)).
- **Persistence:** permissions that persist across sessions ([#20066](https://github.com/anomalyco/opencode/issues/20066)) and renaming or moving project folders without losing history ([#44256](https://github.com/anomalyco/opencode/issues/44256)).
- **Agent and model ergonomics:** keeping the tab's model when switching between plan and build ([#54375](https://github.com/anomalyco/opencode/issues/54375)).
- **Desktop UI:** message timestamps in transcripts ([#62857](https://github.com/anomalyco/opencode/issues/62857)), a working side panel in Inbox layout ([#67681](https://github.com/anomalyco/opencode/issues/67681)), and session sorting, archive confirmation and image-paste control (addressed by the PRs above).
- **Resilience:** falling back to HTTP when a WebSocket connection limit is hit ([#69151](https://github.com/anomalyco/opencode/issues/69151)).

## 6. Developer Pain Points
- **Go gateway and DeepSeek instability:** HTTP 400s, multimodal rejection, DSML tool-call garbage, context-limit differences between routes, and long stalls. Opaque error messages make these hard to diagnose.
- **Usage limits and auth confusion:** free-tier exhaustion and reset bugs, and ChatGPT subscription errors or 403s that don't match actual quota.
- **Windows quality:** console window flashing, startup panics, runaway disk writes, and sign-in failures.
- **Session and service lifecycle bugs:** stuck background jobs ([#56804](https://github.com/anomalyco/opencode/issues/56804)), port conflicts, duplicate notifications across TUI instances ([#51014](https://github.com/anomalyco/opencode/issues/51014)), and a Plan-mode guard that blocks writes to the plan directory it names ([#46358](https://github.com/anomalyco/opencode/issues/46358)).
- **Unrecoverable sessions:** a single bad image or request can brick a session, with no recovery path.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*