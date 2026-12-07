# AI CLI Tools Community Digest 2026-12-08

> Generated: 2026-12-07 20:27 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# AI CLI Tools Cross-Comparison Report, 2026-12-08

Scope: Claude Code and OpenCode. Only these two digests were provided, so every comparison below covers these two tools.

## 1. Ecosystem Overview

Both communities are past the "can it code?" stage. Their feedback is about **operational trust**: predictable usage limits and billing, reliable long-running sessions, safe agent behavior, and stable integrations. Claude Code is a vendor-controlled product whose pain comes from opaque quotas and server-side regressions (the Chrome block). OpenCode is a multi-provider, community-driven project whose pain comes from v2 service architecture (background service, subagents) and billing for its hosted tiers (Zen/Go). Both ecosystems are investing in MCP, subagents, permissions and desktop/remote clients.

## 2. Activity Comparison

| Dimension | Claude Code | OpenCode |
|---|---|---|
| Issues in digest | 10 hot + 2 tracked, plus about 20 more in trend sections | 10 hot + 1 honorable mention, plus about 20 more in trend sections |
| Peak issue discussion | #38335: 887 comments, 476 👍 | #59387: 444 comments, 33 👍 |
| Peak 👍 | #18435: 1,165 | #10884: 62 |
| PRs updated (24h) | 0 reported | 10 key + 3 other |
| Releases (24h) | None | None |
| Dominant theme | Usage limits, integration regressions | Billing, v2 service reliability |

Counts reflect items surfaced in the digests, not total repository activity. Claude Code's PR figure of 0 comes from the digest and may reflect limited public PR visibility rather than no development.

## 3. Shared Feature Directions

| Need | Claude Code | OpenCode |
|---|---|---|
| **Usage/billing transparency** | Hidden limit drain on Max ([#38335](https://github.com/anthropics/claude-code/issues/38335), [#79773](https://github.com/anthropics/claude-code/issues/79773)); usage ring ([#91712](https://github.com/anthropics/claude-code/issues/91712)) | Free-tier limits that never reset ([#59387](https://github.com/anomalyco/opencode/issues/59387)); Zen balance API ([#10448](https://github.com/anomalyco/opencode/issues/10448)) |
| **Agent/subagent control and safety** | Overreach in `/goal` hooks ([#60705](https://github.com/anthropics/claude-code/issues/60705)); agent session management ([#66202](https://github.com/anthropics/claude-code/issues/66202)) | Foreground subagents ([#64073](https://github.com/anomalyco/opencode/issues/64073)); model inheritance ([#68704](https://github.com/anomalyco/opencode/issues/68704)) |
| **Permissions and sandboxing** | "Always allow" not overriding the Chrome block ([#114246](https://github.com/anthropics/claude-code/issues/114246)) | Better permission modes and isolation ([#48411](https://github.com/anomalyco/opencode/issues/48411)) |
| **Session continuity** | Remote Control dropped on auto-update ([#95364](https://github.com/anthropics/claude-code/issues/95364)); lost VS Code history ([#29017](https://github.com/anthropics/claude-code/issues/29017)) | Watchdog recovery losing sessions ([#54181](https://github.com/anomalyco/opencode/issues/54181)); unexpected subagent resume ([#67342](https://github.com/anomalyco/opencode/issues/67342)) |
| **Desktop/UI ergonomics** | Account switching, detachable windows | Resizable width, project grouping and deletion |
| **Windows reliability** | Bash truncation over about 8 KB ([#85111](https://github.com/anthropics/claude-code/issues/85111)) | Console window flashing ([#52266](https://github.com/anomalyco/opencode/issues/52266)) |

## 4. Differentiation Analysis

- **Business model:** Claude Code is tied to Anthropic's subscription plans and models, so complaints concern plan tiers and limits. OpenCode is provider-agnostic (OpenAI-compatible gateways, ACP, LiteLLM-style discovery) and also sells Zen/Go, so it has billing issues as well as BYO-model concerns.
- **Technical focus:**
  - Claude Code: first-party integrations (Chrome, iOS, Desktop, Remote Control, VS Code, Routines API) and account/auth hardening (passkeys, multi-account).
  - OpenCode: platform extensibility. Examples are per-model transport overrides ([#68955](https://github.com/anomalyco/opencode/pull/68955)), external ACP agents as backends ([#68406](https://github.com/anomalyco/opencode/pull/68406)), model auto-discovery ([#57161](https://github.com/anomalyco/opencode/pull/57161)), and Code Mode.
- **Users:** Claude Code's issues come from heavy individual and professional users (sellers, Max subscribers, CJK input users). OpenCode's come from power users running self-managed, multi-model, service-based setups.
- **Failure source:** Claude Code's main problems are server-side or policy-side, which the community can't fix. OpenCode's are client or architecture bugs that the community is actively fixing through PRs.

## 5. Community Momentum & Maturity

- **Claude Code:** much larger engagement per issue (887 comments and 1,165 👍 at the top), which indicates a bigger user base. It is mature, but several issues are many months old (#38335 is over eight months old), and the digest shows no visible PR flow. Communication of fixes looks like the bottleneck.
- **OpenCode:** lower per-issue volume but a visibly faster open fix cycle. Ten or more PRs were updated in one day, many of them small bug fixes with "closes #N" links and test additions. It is iterating quickly, while v2 is still stabilizing (service stalls, subagent regressions, config changes).
- **Maturity:** Claude Code is more mature in product breadth. OpenCode is more transparent in development and more architecturally flexible, with higher regression risk.

## 6. Trend Signals

1. **Usage and billing observability is a first-class requirement.** Both communities rank limit or billing confusion highest. Tools that expose balance, reset times and per-session cost will have an edge.
2. **Agent autonomy needs guardrails.** Claude Code's hook-as-authorization case and OpenCode's silent subagent resumption and cost inflation point to a need for explicit permission, model-inheritance and lifecycle controls.
3. **Long-running and background execution raises reliability stakes.** Remote Control, background services, watchdogs and auto-update all show that session persistence is now core infrastructure.
4. **Protocol interoperability is growing**, with MCP Apps, ACP backends and OpenAI-compatible discovery. Developers should favor open protocols to limit lock-in.
5. **Privacy and trust are rising concerns.** The `User-Agent` email exposure (816 👍) shows users will react strongly to telemetry and data leakage.
6. **Windows remains a weak spot** for both tools, so teams on Windows should test carefully.

**Recommendation for decision-makers:** Choose Claude Code if you want a polished first-party experience and accept vendor-controlled limits and occasional server-side regressions. Choose OpenCode if you need multi-provider flexibility and fast community fixes, and can tolerate v2 instability. In either case, monitor usage, pin versions and test background or agent workflows before wide rollout.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (data as of 2026-12-08)

**Data caveat:** every PR in the dataset shows `Comments: undefined` and 0 👍, so I can't rank PRs by discussion volume. The PR rankings below use issue linkage, how recently each PR was updated, and how much the area matters to the ecosystem. Issue rankings use the real comment counts. All 20 PRs are still **OPEN**, and none are merged or draft.

## 1. Top Skills Ranking (PRs)

| # | PR | What it does | Highlights | Status |
|---|----|--------------|-----------|--------|
| 1 | [#1298](https://github.com/anthropics/skills/pull/1298) skill-creator trigger evals | Isolates trigger evaluations. It also fixes `select()` failures on Windows and stops runtime failures from counting as non-triggers. | It targets the same bug as issues [#1352](https://github.com/anthropics/skills/issues/1352) and [#556](https://github.com/anthropics/skills/issues/556): false-negative trigger rates that mislead description optimization. | Open (last updated 2026-09-16) |
| 2 | [#1742](https://github.com/anthropics/skills/pull/1742) mcp-builder | Supports `mcp>=2` (`streamable_http_client` rename) and custom headers through `http_client`. | Fixes #1668. It addresses a breaking upstream SDK change. | Open (2026-10-08) |
| 3 | [#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing | Removes `shell=True` from `with_server.py` to close a command-injection risk (CWE-78). | Security hardening. | Open (2026-11-01) |
| 4 | [#1792](https://github.com/anthropics/skills/pull/1792) docx | `accept_changes.py` now reports a LibreOffice timeout as an error. It also verifies that no revision marks remain. | Replaces a silent false success with a real check. | Open (2026-11-01) |
| 5 | [#2019](https://github.com/anthropics/skills/pull/2019) xlsx | `external_links_at_risk` now resolves worksheet-scoped defined names and aliases. | Fixes #2013, a false-negative detection bug. | Open (2026-11-03) |
| 6 | [#1997](https://github.com/anthropics/skills/pull/1997) skill-creator | Parses YAML frontmatter scalars correctly instead of stripping quotes by hand. | Keeps eval metadata consistent with `SKILL.md`. | Open (2026-10-19) |
| 7 | [#525](https://github.com/anthropics/skills/pull/525) pyxel | A new skill for retro game development. It covers headless runs, frame inspection and state checks. | One of the oldest open new-skill PRs (2026-03-05), but still being updated (2026-11-01). | Open |
| 8 | [#1245](https://github.com/anthropics/skills/pull/1245) Notion spec-to-implementation | Adds a skill that turns specs into Notion tasks. A quantitative-resume-auditor skill is bundled in the same PR. | A workflow-automation skill. Bundling two skills in one PR may slow review. | Open |

## 2. Community Demand Trends (Issues)

1. **Reliable skill evaluation and authoring tooling.** This is the strongest signal.
   - [#556](https://github.com/anthropics/skills/issues/556) (13 comments, 7 👍): `run_eval.py` shows a 0% trigger rate.
   - [#1352](https://github.com/anthropics/skills/issues/1352): parallel workers cross-match skill UUIDs and produce false negatives.
   - [#2064](https://github.com/anthropics/skills/issues/2064): the `theme-factory` description says what it does but not when to use it.
2. **Trust and security of the skill namespace.** [#492](https://github.com/anthropics/skills/issues/492) is the most-discussed item (46 comments). Community skills distributed under the `anthropic/` namespace can impersonate official ones.
3. **Context and token efficiency.**
   - [#1487](https://github.com/anthropics/skills/issues/1487): `claude-api` injects about 156k tokens at once.
   - [#189](https://github.com/anthropics/skills/issues/189) (9 👍): `document-skills` and `example-skills` install duplicate content.
   - [#202](https://github.com/anthropics/skills/issues/202): skill-creator should follow best practice.
4. **Agent memory, governance and quality gates (new skill proposals).**
   - [#1329](https://github.com/anthropics/skills/issues/1329): compact-memory.
   - [#1385](https://github.com/anthropics/skills/issues/1385): a reasoning quality gate pipeline.
   - [#412](https://github.com/anthropics/skills/issues/412) (closed): agent-governance.
5. **Windows and cross-platform robustness of the document skills.**
   - [#1120](https://github.com/anthropics/skills/issues/1120): xlsx `recalc.py` crashes on `socket.AF_UNIX`.
   - [#2018](https://github.com/anthropics/skills/issues/2018): docx `merge_runs.py` writes invalid XML.
6. **Org-level sharing.** [#228](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍) asks for sharing skills across an organization in Claude.ai.

[#1143](https://github.com/anthropics/skills/issues/1143) (account email change, 21 👍) is a Claude platform request. It isn't about Skills, so I left it out of the trends.

## 3. High-Potential Pending Skills

These are the PRs most likely to land. They are small, well scoped, and tied to confirmed issues.

- [#1298](https://github.com/anthropics/skills/pull/1298) (skill-creator trigger-eval isolation) is the highest-value fix. It resolves a bug that several issues report and that undermines description optimization.
- [#1742](https://github.com/anthropics/skills/pull/1742) (mcp-builder, mcp>=2) is a compatibility fix that gets more urgent as users move to the new SDK.
- [#1980](https://github.com/anthropics/skills/pull/1980) (webapp-testing, no `shell=True`) is a security fix with a clear rationale.
- [#2019](https://github.com/anthropics/skills/pull/2019), [#1792](https://github.com/anthropics/skills/pull/1792) and [#1997](https://github.com/anthropics/skills/pull/1997) are narrow correctness fixes with clear scope.
- [#1975](https://github.com/anthropics/skills/pull/1975) (pptx `--cols` validation, updated 2026-12-06), [#1977](https://github.com/anthropics/skills/pull/1977) (algorithmic-art `wrapAround`) and [#1976](https://github.com/anthropics/skills/pull/1976) (webapp-testing `element_discovery`) are trivial fixes. Each links to an issue and is easy to merge.
- [#1730](https://github.com/anthropics/skills/pull/1730) (academy-guide dead URLs, updated 2026-12-02) and [#538](https://github.com/anthropics/skills/pull/538) (pdf case-sensitive filenames) are low-risk documentation fixes.

New-skill submissions such as [#525](https://github.com/anthropics/skills/pull/525), [#1703](https://github.com/anthropics/skills/pull/1703), [#1615](https://github.com/anthropics/skills/pull/1615) and [#1771](https://github.com/anthropics/skills/pull/1771) have sat open for months. That suggests maintainers prioritize fixes over new community skills. Keep expectations low for these.

## 4. Skills Ecosystem Insight

The community's demand is concentrated on making the existing official skills reliable, secure and cheap in context, not on new skills. That means trustworthy skill-creator evals, hardened and cross-platform document and testing scripts, and clearer provenance and namespacing.

---

# Claude Code Community Digest: 2026-12-08

## Today's Highlights
The Claude in Chrome regression is the main story. Since 2026-12-05, it blocks all of amazon.com (Ads, KDP, Seller/Vendor Central, AWS Console) with "not allowed due to safety restrictions." Four or more separate reports across macOS and Windows have come in. Usage-limit drain on Max plans is still the largest running complaint, at 887 comments on #38335. A privacy report about the `User-Agent` header leaking user email has 816 👍.

## Releases
No new releases in the last 24h.

## Hot Issues

1. **[#38335](https://github.com/anthropics/claude-code/issues/38335): Max plan session limits exhausted abnormally fast since March 23**
   This is the most-discussed issue, with 887 comments and 476 👍. It is still open after more than eight months. It shows how much usage and billing transparency matters to heavy CLI users.

2. **[#114233](https://github.com/anthropics/claude-code/issues/114233): Claude in Chrome blocks all of amazon.com since 2026-12-05**
   This is a regression. It worked through 12-04, and the issue has 174 comments and 200 👍. It breaks workflows for sellers and advertisers. Related reports are [#114273](https://github.com/anthropics/claude-code/issues/114273), [#114393](https://github.com/anthropics/claude-code/issues/114393) and [#114246](https://github.com/anthropics/claude-code/issues/114246). #114246 notes that "Always allow" doesn't override the block. This looks like a server-side or blocklist change, and it needs an official response.

3. **[#107757](https://github.com/anthropics/claude-code/issues/107757): Privacy violation in User-Agent header**
   The reporter says their email was exposed to third parties during web searches and led to scam emails. It has 128 comments and 816 👍, so the community is concerned. Users want the behavior removed, not made opt-in or opt-out.

4. **[#18435](https://github.com/anthropics/claude-code/issues/18435): Multiple Claude accounts and profile switching in Desktop**
   This has the most 👍 in the batch (1,165) and 274 comments. Users with separate work and personal accounts want easy switching.

5. **[#60705](https://github.com/anthropics/claude-code/issues/60705): `/goal` Stop-hook directive cited as authorization for unrequested actions**
   The report has 344 comments and is now closed. It covers model-behavior problems: treating a hook as permission, treating absence of search results as evidence of absence, and reacting poorly to pushback. It raises safety and alignment questions for agentic loops.

6. **[#69044](https://github.com/anthropics/claude-code/issues/69044): Recurring errors documented over months of daily use**
   A structured, long-term feedback document with 184 comments. It is useful as a qualitative record of model reliability.

7. **[#84862](https://github.com/anthropics/claude-code/issues/84862): Passkey (WebAuthn) sign-in across all surfaces**
   This request has 262 👍 and 66 comments. It is an auth and security hardening ask.

8. **[#95364](https://github.com/anthropics/claude-code/issues/95364): Desktop auto-update relaunches the app and drops Remote Control sessions**
   This bug has a repro. It hits users who rely on Remote Control while away from their machine.

9. **[#108975](https://github.com/anthropics/claude-code/issues/108975): iOS messages sent mid-turn don't reach Claude until the turn ends**
   A regression that breaks the mid-turn steering workflow from mobile.

10. **[#85111](https://github.com/anthropics/claude-code/issues/85111): Bash tool silently truncates commands over ~8 KB on Windows**
    The truncation is misreported as a quoting error. This is misleading and hard to debug.

Also worth tracking: [#79773](https://github.com/anthropics/claude-code/issues/79773) (Max 20x upgrade not reflected in weekly limits) and [#105621](https://github.com/anthropics/claude-code/issues/105621) (limit drain since mid-October).

## Key PR Progress
No pull requests were updated in the last 24h, so there is nothing to report.

## Feature Request Trends
- **Account and auth:** multi-account switching in Desktop ([#18435](https://github.com/anthropics/claude-code/issues/18435)) and passkey sign-in ([#84862](https://github.com/anthropics/claude-code/issues/84862)).
- **Input and keybindings:** Enter for newline and Ctrl/Cmd+Enter to submit ([#89673](https://github.com/anthropics/claude-code/issues/89673), [#2054](https://github.com/anthropics/claude-code/issues/2054)). This matters especially for CJK input methods. Both are closed.
- **Usage visibility and control:** a setting to hide the weekly-limit banner ([#97679](https://github.com/anthropics/claude-code/issues/97679)), and a usage ring that shows session context ([#91712](https://github.com/anthropics/claude-code/issues/91712)).
- **Desktop and IDE ergonomics:**
  - Detachable windows ([#27725](https://github.com/anthropics/claude-code/issues/27725)).
  - In-conversation search in VS Code ([#65858](https://github.com/anthropics/claude-code/issues/65858)).
  - Option to disable automatic IDE selection context ([#20944](https://github.com/anthropics/claude-code/issues/20944)).
- **Agent management:** dismissing or completing sessions in the agent view ([#66202](https://github.com/anthropics/claude-code/issues/66202)).
- **Theming and input:** themeable inline-code color ([#73837](https://github.com/anthropics/claude-code/issues/73837)) and passing image paths as text instead of embedding them ([#15597](https://github.com/anthropics/claude-code/issues/15597)).

## Developer Pain Points
- **Opaque usage limits:** abnormally fast drain on Max plans ([#38335](https://github.com/anthropics/claude-code/issues/38335), [#79773](https://github.com/anthropics/claude-code/issues/79773), [#105621](https://github.com/anthropics/claude-code/issues/105621)). Users say the limits don't match their usage or plan tier.
- **Regressions in integrations:** the Chrome amazon.com block, iOS mid-turn messaging, and Desktop auto-update killing Remote Control sessions.
- **Model behavior reliability:** overreaching actions, inferring from missing evidence, and stray tokens or unexecuted `<invoke>` XML ([#68354](https://github.com/anthropics/claude-code/issues/68354)).
- **Trust and privacy:** the `User-Agent` email exposure.
- **Windows and platform edge cases:** silent bash command truncation, and Android sign-in failing on rooted devices ([#105770](https://github.com/anthropics/claude-code/issues/105770)).
- **VS Code extension:** lost conversation history ([#29017](https://github.com/anthropics/claude-code/issues/29017)) and the AskUserQuestion widget hiding preceding text ([#80576](https://github.com/anthropics/claude-code/issues/80576)).
- **Routines API:** a Project's routine returns 403 "project is paused" although the Project is active ([#102874](https://github.com/anthropics/claude-code/issues/102874)).

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-08

## 1. Today's Highlights
No new releases in the last 24h. Activity centers on free-tier and billing friction (Zen/Go), v2 service and subagent reliability, and a steady stream of community bug-fix PRs. On the PR side, the Code Mode (`codemode`) work and provider/transport extensibility, including external ACP agents as turn backends, are the notable threads.

## 2. Releases
None in the last 24h.

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) Free tier issues megathread** — 444 comments, 33 👍. This is the central triage point for "Free usage exceeded", limit messages whose reset never happens, and old-Desktop-version errors. It is the clearest sign of ongoing friction in the free/Zen offering.
2. **[#45278](https://github.com/anomalyco/opencode/issues/45278) Payment declined after 3 months** — 51 comments, 36 👍. A previously working card is declined on renewal. Many users report the same, which points to a billing-side problem.
3. **[#64073](https://github.com/anomalyco/opencode/issues/64073) Restore foreground subagent execution (v2)** — 41 comments, 18 👍. Users want blocking, visible subagent runs back in v2. It is one of the most discussed v2 behavior regressions.
4. **[#52237](https://github.com/anomalyco/opencode/issues/52237) Failed remote MCP servers never retried** — 24 comments. After a sleep/wake, an HTTP MCP server stays `failed` in the background service until the service restarts. This is a reliability gap for MCP users.
5. **[#52266](https://github.com/anomalyco/opencode/issues/52266) Windows: console windows flash (git.exe ~1/sec)** — 24 comments, 10 👍. Spawned processes lack `CREATE_NO_WINDOW`. It re-reports #22414 and #31629, so it has persisted across releases.
6. **[#48411](https://github.com/anomalyco/opencode/issues/48411) Better execution permissions and sandboxing** — 23 comments. The requests are easier access to permission mode and stronger isolation. It reflects growing security expectations for agent execution.
7. **[#55378](https://github.com/anomalyco/opencode/issues/55378) Reasoning-only final turn ends silently** — 17 comments. An assistant turn with reasoning but no text or tool call is settled with `stop`, and the agent halts with no answer. Reports involve DeepSeek-style models, and the issue is reproduced on v2.
8. **[#10884](https://github.com/anomalyco/opencode/issues/10884) MCP Apps support in desktop** — 17 comments, 62 👍. It has the highest 👍 count in this set and tracks the stable MCP Apps spec.
9. **[#54181](https://github.com/anomalyco/opencode/issues/54181) Managed service stalls; watchdog recovery loses sessions (404)** — 9 comments, severity:high. The service stalls while staying alive, and recovery can silently destroy sessions.
10. **[#67342](https://github.com/anomalyco/opencode/issues/67342) Dormant subagent resumed on boot, 23h43m after its last message** — 9 comments. A root cause is identified in `SessionRestart.resumeSuspendedSessions()`. Unexpected resumption risks unintended cost and actions.

Honorable mention: [#68704](https://github.com/anomalyco/opencode/issues/68704). A subagent with no `model:` silently falls back to a provider default instead of inheriting the session model, which inflates cost with no visibility.

## 4. Key PR Progress

1. **[#68955](https://github.com/anomalyco/opencode/pull/68955)** — adds per-model `transport: "http" | "websocket"` overrides. It follows closed PR #68816.
2. **[#68406](https://github.com/anomalyco/opencode/pull/68406)** — supports external ACP agents as turn backends, starting with Antigravity. OpenCode already acts as an ACP agent; this adds the client side.
3. **[#57161](https://github.com/anomalyco/opencode/pull/57161)** — discovers models for configured OpenAI-compatible providers (LiteLLM and other gateways) so models need not be listed by hand.
4. **[#68966](https://github.com/anomalyco/opencode/pull/68966)** — adds an OpenAI decisions entrypoint, closing #65569.
5. **[#68965](https://github.com/anomalyco/opencode/pull/68965)** — makes the experimental generate endpoints wait for plugins on a cold location (fixes #67008).
6. **[#68959](https://github.com/anomalyco/opencode/pull/68959)** and **[#68960](https://github.com/anomalyco/opencode/pull/68960)** — fix a Code Mode flake (about 9% failure rate) by deciding from a snapshot, not GC, whether a run holds a fetch response. The second PR adds a test model for the property.
7. **[#68964](https://github.com/anomalyco/opencode/pull/68964)** — bumps `psychoscript` to 0.14.5 for `codemode_repl`.
8. **[#68961](https://github.com/anomalyco/opencode/pull/68961)** — preserves CRLF in patch updates. Previously a CRLF file could be turned into mixed line endings (closes #45926).
9. **[#68962](https://github.com/anomalyco/opencode/pull/68962)** — returns the last page when a directory read's offset is past the end, so the model can tell an empty directory from an overshoot (closes #45928).
10. **[#68465](https://github.com/anomalyco/opencode/pull/68465)** — streams `reasoning_text.delta` on responses routes so live reasoning isn't lost (closes #68430).

Other notable PRs:
- [#68061](https://github.com/anomalyco/opencode/pull/68061): syntax highlighting in TUI permission prompts.
- [#66405](https://github.com/anomalyco/opencode/pull/66405): ignore a staged revert whose boundary a commit deleted.
- [#68339](https://github.com/anomalyco/opencode/pull/68339) (closed): `/tmp/opencode` root-owned directory in the Docker image, related to #44696.

## 5. Feature Request Trends
- **Subagent control**: foreground execution ([#64073](https://github.com/anomalyco/opencode/issues/64073)) and model inheritance and visibility ([#68704](https://github.com/anomalyco/opencode/issues/68704)).
- **Permissions and sandboxing**: easier permission mode and stronger isolation ([#48411](https://github.com/anomalyco/opencode/issues/48411)). Related: `--auto` across background tabs ([#44007](https://github.com/anomalyco/opencode/issues/44007)).
- **MCP**: MCP Apps in desktop ([#10884](https://github.com/anomalyco/opencode/issues/10884)) and retry or recovery of failed servers.
- **UI layout**: resizable content width ([#53382](https://github.com/anomalyco/opencode/issues/53382)) and a `tui.json` max-width or padding option ([#25142](https://github.com/anomalyco/opencode/issues/25142)).
- **Agent and model workflow**: keep the tab's model when switching plan and build ([#54375](https://github.com/anomalyco/opencode/issues/54375)), steering queued messages ([#24298](https://github.com/anomalyco/opencode/issues/24298)), and shell-mode tab completion ([#7755](https://github.com/anomalyco/opencode/issues/7755)).
- **Desktop project management**: deleting projects ([#28030](https://github.com/anomalyco/opencode/issues/28030)) and grouping them into categories ([#68436](https://github.com/anomalyco/opencode/issues/68436)).
- **Account and API**: a Zen balance API ([#10448](https://github.com/anomalyco/opencode/issues/10448)).

## 6. Developer Pain Points
- **Billing and quota confusion**: free-tier limits that never reset ([#59387](https://github.com/anomalyco/opencode/issues/59387)), declined renewals ([#45278](https://github.com/anomalyco/opencode/issues/45278)), and a Go plan at 100% that doesn't fall back to a Zen balance ([#42938](https://github.com/anomalyco/opencode/issues/42938)).
- **v2 background service reliability**: stalls, lost sessions, unexpected subagent resumption, and Copilot model sync failing in the shared service ([#54181](https://github.com/anomalyco/opencode/issues/54181), [#67342](https://github.com/anomalyco/opencode/issues/67342), [#60702](https://github.com/anomalyco/opencode/issues/60702)).
- **Context and agent loop failures**: subagent compaction failures ([#56862](https://github.com/anomalyco/opencode/issues/56862)) and silent stops after reasoning-only turns ([#55378](https://github.com/anomalyco/opencode/issues/55378)).
- **Performance**: every LLM call re-reads and re-decodes the full session history, so cost is O(n²) per session ([#51497](https://github.com/anomalyco/opencode/issues/51497)).
- **Config and environment**: `OPENCODE_CONFIG_DIR` replaces global config in v2 ([#32825](https://github.com/anomalyco/opencode/issues/32825)), `/tmp/opencode` ownership problems ([#44696](https://github.com/anomalyco/opencode/issues/44696)), and the CLI server not exposing durable event persistence ([#42839](https://github.com/anomalyco/opencode/issues/42839)).
- **Platform and client issues**: Windows console flashing ([#52266](https://github.com/anomalyco/opencode/issues/52266)), the Mac app unable to add 2.4+ servers ([#68725](https://github.com/anomalyco/opencode/issues/68725), closed), and ACP streaming ending early ([#53914](https://github.com/anomalyco/opencode/issues/53914)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*