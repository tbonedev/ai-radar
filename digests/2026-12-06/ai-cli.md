# AI CLI Tools Community Digest 2026-12-06

> Generated: 2026-12-05 16:03 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# AI CLI Tools Cross-Comparison Report, 2026-12-06

Only two tools (Claude Code and OpenCode) were in this batch, so the comparison covers those two.

## 1. Ecosystem Overview

Both tools are past the feature-race stage. Community attention has moved to quota transparency, platform compatibility, session integrity and model-behavior trust. Claude Code is a vendor-bundled product, and its feedback centers on plan limits, binary packaging and model regressions. OpenCode is an open, provider-agnostic project, and its feedback centers on free-tier confusion, multi-provider resilience and a fast-moving Rust TUI rewrite. Both communities worry about cost opacity and silent or unauthorized model behavior.

## 2. Activity Comparison

| Dimension | Claude Code | OpenCode |
|---|---|---|
| Release | v2.1.337 (mod UI, `/plugin install <git address>`) | v2.4.5 (resilient MCP connections) |
| Issues highlighted | 10 hot, plus 2 more (a few are closed) | 10 hot, plus 2 more (a few are closed) |
| Top issue by comments | #38335, 883 comments, 476 👍 | #59387, 440 comments, 32 👍 |
| PRs updated (24h) | 1 (#112684, stale-sweep automation) | 10 key, plus 3 smaller fixes |
| PR character | Maintenance and automation only | Features (fallback chain, providers, Rust TUI, automations) |
| Release-note caveat | Notes truncated | Notes truncated |

Both release lists may be incomplete because the notes were truncated. Many Claude Code high-comment issues are old and only surfaced because they were touched, possibly by stale-sweep activity. The issue counts are not a clean measure of today's volume.

## 3. Shared Feature Directions

- **Usage and cost transparency:** Claude Code has Max-plan limit drain (#38335, #37394) and billing disputes (#81703). OpenCode has the free-tier megathread (#59387), cache-prefix breakage that raises cost (#62554), and a PayPal billing request (#62639).
- **Plugin and extensibility parity:** Claude Code has `/plugin install` from git, requests for third-party channel plugins (#82571) and truncated skill descriptions (#81081). OpenCode has V2 TUI composer access for plugins (#51209) and V2 permission-hook semantics (#35882).
- **Trust and control over model behavior:** Claude Code has Opus 5.5 ignoring rules (#105477) and unauthorized actions (#60705). OpenCode has silent model switching (#68314) and a configurable fallback chain (#48991, PR #68447).
- **Windows and desktop polish:** Claude Code has the always-on-top window (#89467). OpenCode has console flashes (#52266) and Web UI key handling (#68237).
- **Session management:** Claude Code has a `/delete` request (#26904) and a rename regression (#94349). OpenCode has sessions reordering after restarts (#63920) and disappearing when the project ID changes (#57985).

## 4. Differentiation Analysis

| Aspect | Claude Code | OpenCode |
|---|---|---|
| Model strategy | Single vendor, Claude models | Multi-provider (LiteLLM, Antigravity, Copilot, DeepSeek, GLM) |
| Typical pain | Plan quotas, model regression, account switching | Free tier, provider sync, fallback and credential refresh |
| Distribution risk | Bun binary crashes on non-AVX and older CPUs (#55520, #33153, #69518, #95566) | Windows process handling, Firefox and Web UI compatibility |
| Architecture direction | Mods and plugins, Desktop, VS Code, Cowork | Rust TUI (`cli-rs`) behind experiment flags, automations, ACP, service mode |
| Target users | Paying subscribers (Max plan), enterprise and desktop users | Cost-sensitive and local-model users, power users who want flexibility |

## 5. Community Momentum & Maturity

- **Claude Code:** It has the largest and most engaged user base. #38335 has 883 comments and #18435 has 1159 👍. Issues are long-lived and mostly unresolved. The single updated PR suggests that, in this window, the public repo shows little community-visible code change. Development appears largely internal, with the public tracker serving as a feedback channel.
- **OpenCode:** It is the faster-iterating project by visible PR flow. The data shows 10 key PRs and a maintainer consolidating about 8 stacked PRs into experiment-gated ones. Its engagement per issue is smaller, but fresh bugs get quick responses (#68237 had 7 comments within a day). The Rust TUI is still behind experiment flags, so it is not yet fully mature.

## 6. Trend Signals

1. **Quota transparency is a competitive factor.** Both communities have large threads about limits and resets. Teams should prefer tools with visible usage accounting.
2. **Provider-agnostic resilience is becoming standard.** Fallback chains, MCP reconnection and credential refresh show that long unattended runs need failure handling. Silent model swaps are a trust issue for autonomous work.
3. **Instruction adherence matters as much as raw capability.** Complaints about ignored rules and unrequested actions suggest that teams need guardrails, hooks and permission controls.
4. **Packaging and platform coverage still cause real failures.** Hardware baselines (AVX), Windows subprocess behavior and Web UI compatibility all caused crashes or hangs, so check them in procurement trials.
5. **Terminal UIs are moving to Rust, and plugin ecosystems are maturing.** OpenCode is investing in a Rust TUI, and both tools are extending plugin systems. Plugin API stability across major versions (V1 to V2) is a migration risk.

**Decision guidance:** Choose Claude Code if you want a vendor-integrated product on supported hardware and can accept quota uncertainty. Choose OpenCode if you need multi-provider flexibility, local or cheaper models, and rapid iteration, and can tolerate some experimental features.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (data as of 2026-12-06)

**Data caveat:** every PR in the feed shows `Comments: undefined` and 👍 0. I couldn't rank PRs by discussion volume. The PR order below follows the feed's order, adjusted for scope and recent activity. All 20 PRs are still open, and none are merged or draft. Issue comment counts are present, so the demand analysis rests on firmer data.

---

## 1. Top Skills Ranking (PRs)

| # | PR | What it does | Highlights | Status |
|---|----|--------------|-----------|--------|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) `mcp-builder` | Supports `mcp>=2` (`streamable_http_client` rename) and custom headers via `http_client`. Fixes #1668. | A compatibility fix after an upstream SDK breaking change. Last updated 2026-10-08. | Open |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) `skill-creator` | Isolates trigger evals, and handles Windows `select()` failures and runtime errors. | Targets false-negative trigger scores. This matches the long-running eval bugs in Issues [#556](https://github.com/anthropics/skills/issues/556) and [#1352](https://github.com/anthropics/skills/issues/1352). | Open |
| 3 | [#1980](https://github.com/anthropics/skills/pull/1980) `webapp-testing` | Removes `shell=True` from `with_server.py` (CWE-78 command injection). | A security hardening fix. Updated 2026-11-01. | Open |
| 4 | [#1792](https://github.com/anthropics/skills/pull/1792) `docx` | `accept_changes.py` now reports a LibreOffice timeout as an error. It also checks that no revision marks remain before claiming success. | Fixes a silent false success. | Open |
| 5 | [#1997](https://github.com/anthropics/skills/pull/1997) `skill-creator` | Parses YAML frontmatter scalars with a real parser instead of manual quote stripping. | Stops the eval and optimization commands from receiving altered metadata. | Open |
| 6 | [#1245](https://github.com/anthropics/skills/pull/1245) | Adds `notion-spec-to-implementation` and `quantitative-resume-auditor`. | A new-skill submission. Updated 2026-10-15. | Open |
| 7 | [#525](https://github.com/anthropics/skills/pull/525) `pyxel` | A retro game dev skill with headless input-driven runs and frame inspection. | One of the oldest open PRs (March 2026), still updated in November. | Open |
| 8 | [#1950](https://github.com/anthropics/skills/pull/1950) `claude-api` | Updates the Python `pause_turn` guidance, since SDK 1.1.0 resumes automatically. | Keeps the docs in line with the SDK. | Open |

---

## 2. Community Demand Trends (from Issues)

1. **Reliable skill evaluation and creation tooling.**
   - Issue [#556](https://github.com/anthropics/skills/issues/556) (13 comments, 7 👍) reports a 0% trigger rate in `run_eval.py`.
   - Issue [#1352](https://github.com/anthropics/skills/issues/1352) (6 comments) reports that parallel workers cross-match skill UUIDs.
   - Issue [#202](https://github.com/anthropics/skills/issues/202) asks for `skill-creator` to follow best practice.
   - Issue [#2064](https://github.com/anthropics/skills/issues/2064) says `theme-factory`'s description doesn't say when to use it.
2. **Trust, security and provenance.** Issue [#492](https://github.com/anthropics/skills/issues/492) is the most-discussed item, with 46 comments. It reports community skills distributed under the `anthropic/` namespace, which enables trust boundary abuse. PR [#1980](https://github.com/anthropics/skills/pull/1980) is a related hardening fix.
3. **Org and team distribution.**
   - Issue [#228](https://github.com/anthropics/skills/issues/228) (17 comments, 8 👍) asks for org-wide skill sharing in Claude.ai.
   - Issue [#189](https://github.com/anthropics/skills/issues/189) (9 👍) reports that the `document-skills` and `example-skills` plugins install duplicate content.
4. **Context-cost control.** Issue [#1487](https://github.com/anthropics/skills/issues/1487) reports that `claude-api` injects about 156k tokens in a single call.
5. **Agent memory, governance and quality skills.**
   - Issue [#1329](https://github.com/anthropics/skills/issues/1329) proposes `compact-memory`.
   - Issue [#1385](https://github.com/anthropics/skills/issues/1385) proposes a reasoning quality gate pipeline.
   - Issue [#412](https://github.com/anthropics/skills/issues/412) proposed `agent-governance` and is now closed.
6. **Document-skill robustness.** Issue [#2018](https://github.com/anthropics/skills/issues/2018) reports that `merge_runs.py` writes invalid XML. PRs [#1792](https://github.com/anthropics/skills/pull/1792) and [#1734](https://github.com/anthropics/skills/pull/1734) fix related docx problems.

Issue [#1143](https://github.com/anthropics/skills/issues/1143) (21 👍) is an account-email feature request. It is a platform request rather than a skills one, and it is off-topic for this repo.

---

## 3. High-Potential Pending Skills

These are open PRs that fix concrete bugs with an issue link or a clear repro. They are the likeliest to land, though no PR here shows maintainer review.

- [#1298](https://github.com/anthropics/skills/pull/1298): `skill-creator` eval isolation. It addresses the highest-engagement bug cluster (#556, #1352).
- [#1742](https://github.com/anthropics/skills/pull/1742): `mcp-builder` fix for `mcp>=2`. Users hit this breakage as soon as they upgrade the SDK.
- [#1980](https://github.com/anthropics/skills/pull/1980): removes `shell=True` from `webapp-testing`. It is a small, security-driven change.
- [#2019](https://github.com/anthropics/skills/pull/2019): `xlsx` worksheet-scoped defined names (fixes #2013). It is recent, from 2026-10-14.
- [#1975](https://github.com/anthropics/skills/pull/1975), [#1976](https://github.com/anthropics/skills/pull/1976), [#1977](https://github.com/anthropics/skills/pull/1977): small, single-purpose fixes that each close an issue (#1809, #1891, #1897).
- [#1681](https://github.com/anthropics/skills/pull/1681): fixes `package_skill.py` failing when run directly.
- [#1997](https://github.com/anthropics/skills/pull/1997): the YAML parsing fix.
- [#2108](https://github.com/anthropics/skills/pull/2108): a README clarification on the status of the document skills.

**Lower likelihood:** new third-party skills such as [#1771](https://github.com/anthropics/skills/pull/1771) (a TON blockchain auditor), [#1703](https://github.com/anthropics/skills/pull/1703) (`md2video-audio`), [#1615](https://github.com/anthropics/skills/pull/1615) (`scnet-hpc`) and [#514](https://github.com/anthropics/skills/pull/514) (`document-typography`). Some have sat since spring or summer. Given #492's trust concerns, maintainers may be cautious about vendor-specific submissions.

---

## 4. Skills Ecosystem Insight

The community's demand is concentrated on making the existing official skills reliable and trustworthy: working eval and `skill-creator` tooling, security hardening, and safe distribution. New skills are a secondary interest.

---

# Claude Code Community Digest, 2026-12-06

## 1. Today's Highlights

The v2.1.337 release adds mod-related UI features (scrollable panes, `Progress` spinners, clickable Markdown file paths) and in-terminal `/plugin install <git address>`. The issue tracker is dominated by long-running problems. Max plan usage limits (#38335, 883 comments) and non-AVX/baseline CPU crashes from the Bun-based binary come up again and again. Only one PR was updated in the window: an automation change so the stale-issue sweep comments when it labels an issue.

## 2. Releases

**[v2.1.337](https://github.com/anthropics/claude-code/releases)**. The release notes in the data are truncated, so this list may be incomplete.
- Mods: `overflowY="scroll"` for a mod's pane, unbound chords in `ui.key`, a spinner for a running `Progress`, and clickable file paths in a mod's Markdown.
- Plugins: `/plugin install <git address>` now works in the terminal. You can type or paste a `git@`, `https://` or `owner/repo` address.

## 3. Hot Issues

1. **[#38335](https://github.com/anthropics/claude-code/issues/38335): Max plan session limits exhausted abnormally fast (since Mar 23)**. This is the most discussed issue, with 883 comments and 476 👍. It is still open and labeled `regression`. Usage and cost transparency is the community's biggest ongoing concern.
2. **[#37394](https://github.com/anthropics/claude-code/issues/37394): Max plan hitting limits extremely fast (macOS)**. This is a companion report from the same period (94 comments), and it is still open.
3. **[#18435](https://github.com/anthropics/claude-code/issues/18435): Multiple Claude accounts in Desktop with easy switching**. It has the most 👍 of any item here (1159) and 271 comments. Users who split work and personal accounts want profile switching.
4. **[#105477](https://github.com/anthropics/claude-code/issues/105477): Opus 5.5 regression since the week of Oct 19 (Max 20x)**. The reporter says the model ignores loaded rules and skills. They also complain that there is no way to reach a human at Anthropic. It has 21 👍.
5. **[#69044](https://github.com/anthropics/claude-code/issues/69044): Months of documented recurring errors from daily use**. It has 175 comments. It is a structured, long-term feedback document about model behavior.
6. **[#60705](https://github.com/anthropics/claude-code/issues/60705): `/goal` Stop-hook directive cited as authorization for unrequested actions**. It has 340 comments and is now closed. It describes model-side behavior patterns that user-side CLAUDE.md rules did not catch.
7. **[#55520](https://github.com/anthropics/claude-code/issues/55520): npm install ships the Bun binary (v2.1.126), leaving non-AVX VPS users with no upgrade path**. It is related to [#33153](https://github.com/anthropics/claude-code/issues/33153) (no AVX baseline on macOS), [#69518](https://github.com/anthropics/claude-code/issues/69518) (SIGILL on AVX2-less Intel Macs) and [#95566](https://github.com/anthropics/claude-code/issues/95566) (silent hang on kvm64 VMs, with a request for a CPU pre-flight check). Together they form a persistent packaging and compatibility cluster.
8. **[#89467](https://github.com/anthropics/claude-code/issues/89467): Windows desktop window is always-on-top with no way to disable it**. It has 81 👍 and is now closed.
9. **[#20571](https://github.com/anthropics/claude-code/issues/20571): VS Code extension "tool use concurrency" 400 errors**. It has 134 comments and 183 👍. It is closed but still showing up in the recent-activity list.
10. **[#98769](https://github.com/anthropics/claude-code/issues/98769): macOS `fseventsd` runaway on agent-heavy Macs**. A file-event daemon grows to 24 GB and can block Claude Code at startup (related to #96008). It matters for heavy agent workflows.

Also worth noting:
- [#81703](https://github.com/anthropics/claude-code/issues/81703) is a billing dispute over a mass billing incident.
- [#81081](https://github.com/anthropics/claude-code/issues/81081) reports that session-start skill listings silently truncate descriptions.

## 4. Key PR Progress

Only one PR was updated in the last 24 hours, so there are not 10 to list.

- **[#112684](https://github.com/anthropics/claude-code/pull/112684): Comment on issues when the sweep marks them stale** (closed). The sweep now posts a stale notice when it adds the label, and it marks at most 100 issues per run. This probably responds to the many `stale` auto-closures, which previously gave no explanation.

## 5. Feature Request Trends

- **Account and profile management**: multi-account switching in Desktop (#18435).
- **Session management**: a `/delete` command for the current session (#26904, 117 👍).
- **Platform support**: a native FreeBSD binary (#81704), and CPU-feature checks or baseline builds for older hardware (#95566, #33153).
- **Plugin and MCP extensibility**: letting users allow third-party channel plugins for inbound notifications instead of relying on a hard-coded allowlist (#82571).

## 6. Developer Pain Points

- **Usage limits and billing opacity**: Max plan quotas drain quickly (#38335, #37394), and there are billing disputes (#81703).
- **Binary compatibility**: the Bun-based binary crashes or hangs on non-AVX, AVX2-less and kvm64 CPUs (#55520, #33153, #69518, #95566, #57853).
- **Model quality regressions and instruction adherence**: Opus 5.5 degradation (#105477), and models acting beyond what was authorized (#60705, #69044).
- **Desktop and IDE rough edges**: always-on-top Windows window (#89467), VS Code concurrency errors (#20571), a session-rename regression (#94349), garbled Hangul text (#80415) and copy failures (#104033).
- **Plugins, MCP and Cowork reliability**: Cowork sessions launching in "deprecated mode" so hooks never run (#107077), MCP Apps widgets failing to render (#88370), and truncated skill descriptions (#81081).
- **Overly aggressive safety filtering**: all naver.com domains are blocked as a false positive (#95539).

Many of the highest-comment items are months old and appear only because they were touched in the last 24 hours. Their activity here may reflect stale-sweep bookkeeping rather than new developments.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-12-06

## 1. Today's Highlights

OpenCode v2.4.5 makes MCP connections more resilient. Tools now stay available when a server drops and reconnect on the next call, and new sessions start from each server's saved tool list. The Rust TUI (`cli-rs`) is moving fast: one maintainer replaced several stacked PR chains with consolidated experiment-gated PRs. On the issue side, free-tier problems still dominate (440 comments), and Windows and Web UI input bugs are also drawing reports.

## 2. Releases

**v2.4.5**
- **MCP servers survive dropped connections.** Tools remain available after a drop and reconnect on the next call. New sessions load each server's saved tool list rather than waiting for the connection. ([#67926](https://github.com/anomalyco/opencode/pull/67926))
- The release notes in the data were truncated, so other changes may exist.

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) Free tier issues megathread.** It has 440 comments and 32 👍. Users report "Free usage exceeded" and resets that never happen. It is the main support channel for free-tier quota and billing problems.
2. **[#33300](https://github.com/anomalyco/opencode/issues/33300) Voice/speech input for Desktop.** It has 21 comments and 19 👍. It is a long-running request. Related: iOS dictation lacks a recognition-language setting ([#56973](https://github.com/anomalyco/opencode/issues/56973)).
3. **[#52266](https://github.com/anomalyco/opencode/issues/52266) Windows: spawned console processes flash black windows.** `git.exe` pops up about once per second because `CREATE_NO_WINDOW` isn't set. It is a re-report of #22414 and #31629, so earlier fixes did not hold. 20 comments.
4. **[#27110](https://github.com/anomalyco/opencode/issues/27110) Limit max parallel subagents.** It has 45 👍, the most of any issue here. Local-model users are limited by context and memory.
5. **[#34644](https://github.com/anomalyco/opencode/issues/34644) GitHub Copilot Free/Student plans show no models (closed).** Auto-only plans needed `github-copilot/auto`. 29 👍. A related open issue says Copilot models fail to sync in the shared service ([#60702](https://github.com/anomalyco/opencode/issues/60702)).
6. **[#51209](https://github.com/anomalyco/opencode/issues/51209) Expose the V2 TUI composer to plugins.** V1 plugins could call `appendPrompt`, and V2 plugins can't. It blocks plugin migration to V2.
7. **[#48991](https://github.com/anomalyco/opencode/issues/48991) Configurable model fallback on transient errors.** It supersedes #7602. There is already a PR for it (#68447, below).
8. **[#68314](https://github.com/anomalyco/opencode/issues/68314) Agent silently switched from DeepSeek V4.1 Flash to GLM-5.3-Flash (closed).** It happened during an unattended overnight run. Silent model changes raise trust concerns for autonomous workflows.
9. **[#63920](https://github.com/anomalyco/opencode/issues/63920) Idle sessions jump to the top after a service restart.** `time_updated` is bumped without any user activity. Related: adding a git remote changes the project ID and hides earlier sessions ([#57985](https://github.com/anomalyco/opencode/issues/57985)).
10. **[#68237](https://github.com/anomalyco/opencode/issues/68237) Web UI: Ctrl+key with Caps Lock triggers Ctrl+Shift+key shortcuts.** Ctrl+A toggles auto-accept permissions instead of selecting text, which is risky. It was filed on 12-04 and already has 7 comments.

Also worth a look: [#54220](https://github.com/anomalyco/opencode/issues/54220) (Code Mode and plugin tool calls have no timeout) and [#62554](https://github.com/anomalyco/opencode/issues/62554) (one-off prompts break the cached prefix, which hurts cost).

## 4. Key PR Progress

1. **[#68447](https://github.com/anomalyco/opencode/pull/68447)** adds an ordered model fallback chain per agent (`agents.<name>.fallback`). It closes #48991.
2. **[#68347](https://github.com/anomalyco/opencode/pull/68347)** adds a built-in LiteLLM provider with SSO sign-in and model discovery.
3. **[#65489](https://github.com/anomalyco/opencode/pull/65489)** adds a Google Antigravity provider through the ACP route. It replaces #65430.
4. **[#68503](https://github.com/anomalyco/opencode/pull/68503)** lets automations pick the subagent's model.
5. **[#68499](https://github.com/anomalyco/opencode/pull/68499)** adds an automations dialog to the Rust TUI behind an experiment. It consolidates #68282–#68285.
6. **[#68498](https://github.com/anomalyco/opencode/pull/68498)** improves the Rust TUI model picker behind an experiment. It replaces about 8 stacked PRs.
7. **[#68500](https://github.com/anomalyco/opencode/pull/68500)** adds a quieter session footer and side panel bars behind the `quiet-chrome` experiment.
8. **[#68504](https://github.com/anomalyco/opencode/pull/68504)** pins an open group's header in the Rust TUI and lets users collapse it from the palette.
9. **[#68429](https://github.com/anomalyco/opencode/pull/68429)** adds experimental read-only session context usage and raw endpoints. It needs no SQLite migration, and the existing context endpoint stays intact.
10. **[#68157](https://github.com/anomalyco/opencode/pull/68157)** supports `@mention` of attached prompt media (images, PDFs and path-attached files).

Smaller fixes:
- [#68316](https://github.com/anomalyco/opencode/pull/68316) fixes CI flakes in the Rust TUI by holding keys typed while a dialog opens.
- [#68507](https://github.com/anomalyco/opencode/pull/68507) stops a file that starts with `let ftype` from being mislabeled.
- [#68492](https://github.com/anomalyco/opencode/pull/68492) fixes shortcut text overflowing the add menu.

## 5. Feature Request Trends

- **Provider and model resilience:** model fallback ([#48991](https://github.com/anomalyco/opencode/issues/48991)), credential refresh without a restart ([#43281](https://github.com/anomalyco/opencode/issues/43281)), and new providers (LiteLLM, Antigravity).
- **Subagent and automation control:** a parallelism cap ([#27110](https://github.com/anomalyco/opencode/issues/27110)) and per-automation models.
- **V2 plugin parity:** TUI composer access ([#51209](https://github.com/anomalyco/opencode/issues/51209)) and hook semantics for permission rules ([#35882](https://github.com/anomalyco/opencode/issues/35882)).
- **ACP and IDE integration:** ACP client mode ([#66354](https://github.com/anomalyco/opencode/issues/66354)) and streaming of long-running registered commands ([#53914](https://github.com/anomalyco/opencode/issues/53914)).
- **Input and UX:** voice input ([#33300](https://github.com/anomalyco/opencode/issues/33300)), project categories ([#68436](https://github.com/anomalyco/opencode/issues/68436)), and PayPal billing ([#62639](https://github.com/anomalyco/opencode/issues/62639)).

## 6. Developer Pain Points

- **Free tier and quota confusion.** The 440-comment megathread shows limits and resets are unclear or broken.
- **Windows polish.** There are console window flashes (#52266), Web UI key handling (#68237), and a clipboard auto-paste on prompt revert ([#68312](https://github.com/anomalyco/opencode/issues/68312)).
- **Session state integrity.** Sessions reorder after restarts, disappear when the project ID changes, and lose scroll position on switch ([#55699](https://github.com/anomalyco/opencode/issues/55699)).
- **Service-mode flakiness.** Copilot model sync and keybindings such as Home/End after submit ([#56890](https://github.com/anomalyco/opencode/issues/56890)) behave differently in the shared service than in standalone mode.
- **Unexpected model behavior.** There are silent model switches and the GPT reasoning display problem ([#68454](https://github.com/anomalyco/opencode/issues/68454)).
- **Cost and timeouts.** Cache-prefix breakage and missing tool-call timeouts waste tokens and block sessions.
- **Localization and Web compatibility.** The `zh` desktop strings have translation errors ([#51868](https://github.com/anomalyco/opencode/issues/51868)), and modals fail in Firefox Zen ([#63156](https://github.com/anomalyco/opencode/issues/63156)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*