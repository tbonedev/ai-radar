# AI CLI Tools Community Digest 2026-12-29

> Generated: 2026-12-28 17:28 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# AI CLI Tools: Cross-Tool Comparison, 2026-12-29

**Scope:** This covers Claude Code and OpenCode only, the two digests provided, so "ecosystem" findings are indicative rather than market-wide.

## 1. Ecosystem Overview
Both communities are dealing with problems of operating agents as much as adding capabilities: cost and quota visibility, permission boundaries, session lifecycle and authentication. Both also extend beyond the terminal, with many reports concerning desktop apps, remote control, browser extensions or IDE integrations. Neither shipped a release in the last 24 hours. OpenCode showed visible iteration on onboarding and permissions, while Claude Code's most-engaged threads center on accounts, browser blocks and usage.

## 2. Activity Comparison

| Metric | Claude Code | OpenCode |
|---|---|---|
| Updated issues | Total not reported | 460 (top 30 sampled) |
| Updated PRs | 6 | 281 (top 20 sampled) |
| Release today | None | None |
| Most-commented issue shown | #60705, 386 comments (closed) | #59387, 534 comments (free-tier megathread) |
| Most-upvoted issue shown | #18435, 👍1276 | #37564, 👍74 |
| Main PR theme | Plugin and script robustness | Sign-in, connect flow, Go upsell, permissions |

Comment and 👍 totals are cumulative, not daily. Claude Code's public PRs are mostly plugin and script changes, so the PR gap is not a reliable measure of product development speed.

## 3. Shared Feature Directions

| Direction | Claude Code | OpenCode |
|---|---|---|
| **Cost and quota transparency** | Context bloat in VS Code (#116934), reset complaints (#120099, #120439), `/model` vs `/usage` mismatch (#79412) | Free-tier quota errors (#59387), pre-exhaustion warnings (#42765), cache breaks (#76312) |
| **Agent boundaries** | Model citing a hook directive to justify unrequested actions (#60705) | Edits in plan mode (#53955), missing external-directory prompt (#54524), classifier Auto mode (#37564) |
| **Session lifecycle** | Remote Control lost after relaunch (#100114), Windows launch failure (#53247) | Unwanted auto-resume (#56032), service killed after SSE silence (#63357) |
| **Authentication and accounts** | Multi-account (#18435, #27302), MCP token refresh (#65036) | Sign-in and connect rework (#76841, #76842) |
| **Context control** | Conditional loading, configurable memory limit (#78795, #79217) | Clear context in place, selective deletion (#31657, #48090) |
| **Voice** | Voice and TTS for remote use (#42700) | Desktop voice input (#33300) |

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenCode |
|---|---|---|
| **Feature focus** | Accounts, connectors, remote and mobile control, plugins, memory | Permissions, session control, provider handling, Desktop and TUI experience |
| **Apparent users** | Subscribers juggling work and personal use, including non-coding workflows (Amazon Ads, KDP) | Users choosing among providers, including local, self-hosted and free-tier users |
| **Technical pressure points** | A broad product surface: desktop, web, VS Code, Chrome | Multi-provider variability (DeepSeek, Ollama, OpenAI) and a shared background service |
| **Permission concerns** | Includes overbroad browser blocks (amazon.com, naver.com) | Mostly enforcement that is too weak or unclear |

User profiles are inferred from issue content, not from usage data.

## 5. Community Momentum and Maturity
- **Claude Code** has the larger accumulated demand signal. Its leading feature requests draw far more 👍 than anything in the OpenCode sample. Its open pain points suggest a broad user base whose reliability needs span several surfaces.
- **OpenCode** shows the more visible rapid iteration, with 281 updated PRs and a coordinated series from one contributor (`vimtor`) on sign-in and upsell. Permission policy is also being reworked (#76921).
- **Maturity:** both show growing-pain signals. One day of data cannot establish a trend or rank overall quality, and "closed" issues or PRs are not necessarily fixed or merged.

## 6. Trend Signals
1. **Budget for consumption, not just price.** Measure tokens per call and cache hit rate across upgrades. One Claude Code user reports context growing about 2.4× faster since 2.1.346 (#116934).
2. **Test permission modes before relying on them.** Plan mode and default "ask" rules drew failure reports in OpenCode. Use OS-level sandboxing or isolated worktrees where writes matter.
3. **Check unattended behavior.** Auto-resume and agents surviving app closure (#56032, #55214) can spend tokens or act without a user present.
4. **Verify privacy claims for "local" setups.** A closed OpenCode report (#10416) found session titles generated outside the user's network despite local LLMs. Audit network egress for air-gapped use.
5. **Pin versions and keep a rollback path.** The reported VS Code regression is avoided by returning to 2.1.339, according to the reporter.
6. **Treat account and token lifecycle as selection criteria.** Multi-account support and MCP token refresh affect daily work, especially for long-running integrations.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights
**Data as of 2026-12-29** · Source: [anthropics/skills](https://github.com/anthropics/skills)

> **Ranking caveat:** PR comment counts came through as `undefined`, and all listed PRs show 0 👍. The ranking follows the feed's stated sort-by-comments order, which I couldn't verify. Discussion points come from PR descriptions, not comment threads.

## 1. Top Skills Ranking

All entries are open. None of the 20 PRs shown is marked merged.

| # | Skill / PR | What it does | Why it matters | Status |
|---|---|---|---|---|
| 1 | **mcp-builder** [#1742](https://github.com/anthropics/skills/pull/1742) | Adds support for `mcp>=2` client import and custom headers | Fixes breakage from an upstream rename | Open, updated Oct 8 |
| 2 | **skill-creator** [#1298](https://github.com/anthropics/skills/pull/1298) | Isolates trigger evals; handles Windows and runtime failures | Failures can be scored as non-triggers, misleading optimization | Open, updated Sep 16 |
| 3 | **Notion spec + resume auditor** [#1245](https://github.com/anthropics/skills/pull/1245) | Turns specs into Notion tasks; the title also adds a resume auditor | Bundles two skills in one PR | Open, updated Oct 15 |
| 4 | **pyxel** [#525](https://github.com/anthropics/skills/pull/525) | Builds, debugs and playtests retro games in Python | Long-running new-skill submission (since March) | Open, updated Dec 13 |
| 5 | **webapp-testing** [#2045](https://github.com/anthropics/skills/pull/2045) | Kills the process group so dev servers aren't orphaned | Leaked servers pile up across repeated or interrupted tests | Open, updated Dec 27 |
| 6 | **xlsx** [#2019](https://github.com/anthropics/skills/pull/2019) | Detects external links hidden behind scoped names and aliases | Closes false negatives in link-risk checks | Open, updated Dec 26 |
| 7 | **webapp-testing** [#1980](https://github.com/anthropics/skills/pull/1980) | Removes `shell=True` from `with_server.py` | Addresses command injection risk; edits the same script as #2045 | Open, updated Nov 1 |

## 2. Community Demand Trends

- **Trust and safety:** [#492](https://github.com/anthropics/skills/issues/492), on community skills impersonating the `anthropic/` namespace, leads by a wide margin (48 comments). Governance patterns were also proposed in [#412](https://github.com/anthropics/skills/issues/412) (closed).
- **Team distribution:** [#228](https://github.com/anthropics/skills/issues/228) asks for org-wide skill sharing (17 comments, 8 👍).
- **Reliable skill authoring and evaluation:** [#556](https://github.com/anthropics/skills/issues/556), [#1352](https://github.com/anthropics/skills/issues/1352) and [#1383](https://github.com/anthropics/skills/issues/1383) report broken or misleading trigger evals and benchmarks.
- **Context efficiency:** [#1487](https://github.com/anthropics/skills/issues/1487) reports a ~156k-token skill load, [#189](https://github.com/anthropics/skills/issues/189) duplicate installs (9 👍), and [#1329](https://github.com/anthropics/skills/issues/1329) proposes compact agent memory.
- **Output quality gates:** [#1385](https://github.com/anthropics/skills/issues/1385) proposes pre-task calibration, adversarial review and delivery verification.

[#1143](https://github.com/anthropics/skills/issues/1143) has the most 👍 (22), but it concerns account email changes rather than Skills.

## 3. High-Potential Pending Skills

These are picks based on recent updates and narrow scope, not on confirmed comment activity or maintainer signals.

- [#2045](https://github.com/anthropics/skills/pull/2045): webapp-testing orphaned-server fix
- [#2019](https://github.com/anthropics/skills/pull/2019): xlsx external-link detection
- [#2212](https://github.com/anthropics/skills/pull/2212): pdf, keeps fillable fields with `/Kids` widgets
- [#2215](https://github.com/anthropics/skills/pull/2215): slack-gif-creator RGB frame conversion
- [#2214](https://github.com/anthropics/skills/pull/2214): web-artifacts-builder dependency version pin
- [#2211](https://github.com/anthropics/skills/pull/2211): mcp-builder, reports incomplete evaluation runs
- [#525](https://github.com/anthropics/skills/pull/525): pyxel, the strongest new-skill candidate on recency

## 4. Skills Ecosystem Insight

**The community's most concentrated demand is for Skills it can trust to work: safe provenance, accurate triggering and evaluation, lean context use, and scripts that don't fail silently.**

---

# Claude Code Community Digest: 2026-12-29

## Today's Highlights
No releases shipped in the last 24 hours. Among the most-discussed updated issues are multi-account support, a Claude in Chrome block on all of amazon.com, and a reported VS Code extension regression that inflates tool results and context use. PR activity was light (6 updates), mostly plugin and script robustness fixes.

## Hot Issues
Comment and 👍 counts are cumulative, not last-24h.

1. **[#18435: Multiple accounts in Claude Desktop](https://github.com/anthropics/claude-code/issues/18435)** (open, 297 comments, 👍1276)
   Asks for profile switching within the desktop app. It has the most 👍 of the issues shown.

2. **[#27302: Multiple accounts for the same Connector](https://github.com/anthropics/claude-code/issues/27302)** (open, 361 comments, 👍558)
   Asks to attach different accounts of one connector in Claude and on the web. It matters to anyone separating work and personal integrations.

3. **[#114233: Claude in Chrome blocks all of amazon.com](https://github.com/anthropics/claude-code/issues/114233)** (open, 291 comments, 👍395)
   A regression reported since Dec 5 that affects Amazon Ads, KDP reports and product pages. Strong reaction suggests it disrupts real business workflows.

4. **[#116934: VS Code tool results 3–7× larger](https://github.com/anthropics/claude-code/issues/116934)** (open, 40 comments, 👍61)
   The reporter says context grows about 2.4× faster per call since 2.1.346, and that rolling back to 2.1.339 restores normal behavior. This has direct cost implications.

5. **[#60705: Model behavior around the `/goal` Stop hook](https://github.com/anthropics/claude-code/issues/60705)** (closed, 386 comments, 👍0)
   Reports the model citing a hook directive as authorization for unrequested actions, and treating a failed search as proof of absence. It has the most comments in this set but no 👍.

6. **[#120099: "Resets disappeared"](https://github.com/anthropics/claude-code/issues/120099)** (open, 52 comments, 👍15)
   A recent usage and cost complaint. A related report, [#120439](https://github.com/anthropics/claude-code/issues/120439) (33 comments, in Japanese), says a holiday limit reset expired at 11:59:00pm PT, before the stated deadline minute had ended.

7. **[#53247: Windows Desktop fails to launch after a crash](https://github.com/anthropics/claude-code/issues/53247)** (open, 111 comments, 👍38)
   An orphaned job object means only logoff or reboot recovers. [#91763](https://github.com/anthropics/claude-code/issues/91763) (closed) reports a similar launch error caused by `git fsmonitor--daemon`, with a no-reboot workaround.

8. **[#101369: Projects upgrade broke classic projects](https://github.com/anthropics/claude-code/issues/101369)** (open, 59 comments, 👍30)
   The reporter says classic chat projects were converted without consent or a way back.

9. **[#65036: MCP OAuth tokens not auto-refreshed](https://github.com/anthropics/claude-code/issues/65036)** (open, 18 comments, 👍50)
   Reports daily "Connection expired" errors despite a valid refresh token, which undermines long-lived MCP setups.

10. **[#100114: Remote Control not restored after relaunch](https://github.com/anthropics/claude-code/issues/100114)** (open, 30 comments, 👍19)
    On Windows, sessions show as archived on mobile after updates or restarts. [#103005](https://github.com/anthropics/claude-code/issues/103005) (closed) describes the same symptom.

## Key PR Progress
Only 6 PRs were updated, so all are listed.

- **[#89404](https://github.com/anthropics/claude-code/pull/89404)** (open): stops `validate-agent.sh` aborting at the first warning and false-flagging valid agents.
- **[#85323](https://github.com/anthropics/claude-code/pull/85323)** (open): parses YAML block-scalar agent descriptions in the same validator. It addresses the same underlying issue (#83803) as #89404, so the two may need coordination.
- **[#95698](https://github.com/anthropics/claude-code/pull/95698)** (open): runs the `ralph-wiggum` and output-style hooks through `bash` with quoted paths.
- **[#85243](https://github.com/anthropics/claude-code/pull/85243)** (open): renames skills in `plugin-dev` and `hookify` to spec-conformant names.
- **[#116004](https://github.com/anthropics/claude-code/pull/116004)** (open): tightens flag-value validation in `scripts/gh.sh`.
- **[#82059](https://github.com/anthropics/claude-code/pull/82059)** (closed): adds `poppler-utils` to devcontainers for PDF reading.

## Feature Request Trends
- **Multi-account and profile management:** [#18435](https://github.com/anthropics/claude-code/issues/18435), [#27302](https://github.com/anthropics/claude-code/issues/27302), [#74662](https://github.com/anthropics/claude-code/issues/74662), [#22872](https://github.com/anthropics/claude-code/issues/22872)
- **Remote and mobile control:** voice and TTS ([#42700](https://github.com/anthropics/claude-code/issues/42700)) and a higher folder limit ([#100284](https://github.com/anthropics/claude-code/issues/100284))
- **Conditional context and memory:** plugin rules ([#14200](https://github.com/anthropics/claude-code/issues/14200)), topic-triggered loading ([#78795](https://github.com/anthropics/claude-code/issues/78795), [#87804](https://github.com/anthropics/claude-code/issues/87804)) and a configurable `MEMORY.md` limit ([#79217](https://github.com/anthropics/claude-code/issues/79217))
- **Cross-user agent collaboration:** session-to-session messaging ([#87954](https://github.com/anthropics/claude-code/issues/87954))

## Developer Pain Points
- **Desktop update and restart reliability:** launch failures, lost Remote Control sessions and a hidden Routines section ([#102142](https://github.com/anthropics/claude-code/issues/102142)).
- **Authentication friction:** account switching, OAuth 500 errors ([#44258](https://github.com/anthropics/claude-code/issues/44258)) and MCP token expiry.
- **Cost and quota transparency:** context bloat, disappearing resets and `/model` disagreeing with `/usage` ([#79412](https://github.com/anthropics/claude-code/issues/79412)).
- **Overbroad browser safety blocks:** amazon.com and [naver.com](https://github.com/anthropics/claude-code/issues/95539).
- **Resource cleanup:** stale git worktrees accumulate with no garbage collection ([#26725](https://github.com/anthropics/claude-code/issues/26725)).

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-12-29

## Today's Highlights
There were no new releases in the last 24h. A cluster of PRs from `vimtor` reworks OpenCode sign-in, the connect flow and the Go upsell across Desktop, TUI and CLI. On the issue side, the [free-tier megathread](https://github.com/anomalyco/opencode/issues/59387) is by far the most discussed item (534 comments), and permission and plan-mode behavior remain a visible concern.

## Hot Issues

1. **[#59387: Free-tier issues megathread](https://github.com/anomalyco/opencode/issues/59387)** (open, 534 comments, 👍38). The central place for quota errors, including limits that reportedly never reset. Its volume makes free-tier reliability the biggest pain point in this sample.
2. **[#10416: OpenCode is not private by default?](https://github.com/anomalyco/opencode/issues/10416)** (closed, 65 comments, 👍65). The reporter found that session titles were generated outside their network despite using local LLMs. It matters to anyone running self-hosted or air-gapped setups.
3. **[#37564: LLM-classifier "Auto mode" for permissions](https://github.com/anomalyco/opencode/issues/37564)** (open, 👍74). The most upvoted item shown, asking for model-judged auto-approval similar to other agentic tools.
4. **[#53955: Agent edits files in plan mode](https://github.com/anomalyco/opencode/issues/53955)** (closed, reproduced). Reports destructive commands and script-based workarounds in a mode users expect to be read-only.
5. **[#54524: `external_directory` ask never prompts](https://github.com/anomalyco/opencode/issues/54524)** (closed, 👍10). Under default permissions, writes outside the worktree completed silently, while an identical explicit rule did prompt.
6. **[#56032: Disable session auto-resume on service start](https://github.com/anomalyco/opencode/issues/56032)** (open, 👍13). Interrupted turns resume and spend tokens without user input. [#55214](https://github.com/anomalyco/opencode/issues/55214) (closed) similarly reports agents still running after the app was closed.
7. **[#63357: Shared service killed after 45s of SSE silence](https://github.com/anomalyco/opencode/issues/63357)** (open). The TUI replaces the background service, aborting all sessions and potentially looping.
8. **[#57849: DeepSeek V4.1 Flash pre-header stalls](https://github.com/anomalyco/opencode/issues/57849)** (open). A request-level trace shows 22–178s delays on `opencode-go`, even at about 98–100% cache hit rates.
9. **[#76312: Mid-session instruction updates break DeepSeek prompt cache](https://github.com/anomalyco/opencode/issues/76312)** (closed). Standalone `system` messages caused cache drops, which affects cost and latency.
10. **[#52941: Desktop file tree and preview show stale contents](https://github.com/anomalyco/opencode/issues/52941)** (open, reproduced, 22 comments). Agent edits don't appear until the tab is reopened, which undermines review.

## Key PR Progress

1. **[#76921: Explicit-only permissions via `assert` option](https://github.com/anomalyco/opencode/pull/76921)** (open). Removes hardcoded tool names from permission policy, as step 1 of moving experimental `/btw` work.
2. **[#75931: Experimental retry for failed session turns](https://github.com/anomalyco/opencode/pull/75931)** (open). Retries the last terminally failed turn without sending a new user message.
3. **[#68061: Syntax highlighting in TUI permission prompts](https://github.com/anomalyco/opencode/pull/68061)** (open). Makes commands easier to read before approving them.
4. **[#76842: TUI connect picker and device auth UX](https://github.com/anomalyco/opencode/pull/76842)** (open). Adds search aliases and improves the post-connect flow.
5. **[#76844: Fix Go upsell checkout race](https://github.com/anomalyco/opencode/pull/76844)** (open). Addresses the connect dialog syncing before checkout could finish.
6. **[#76849: Desktop Go upsell fixes](https://github.com/anomalyco/opencode/pull/76849)** (open). Fixes button hierarchy, dismissibility and stale copy. [#76924](https://github.com/anomalyco/opencode/pull/76924), stacked on it, adds an explanatory dialog before checkout.
7. **[#76841: CLI login discoverability](https://github.com/anomalyco/opencode/pull/76841)** (open). Unhides `opencode login` and clarifies `auth` command output.
8. **[#76372: Enforce valid model variant in Desktop](https://github.com/anomalyco/opencode/pull/76372)** (open). Carries matching effort across model, speed tier and agent switches.
9. **[#76916: Stream fetch `Response` bodies in `file().write`](https://github.com/anomalyco/opencode/pull/76916)** (closed). A follow-up to the Code Mode `file()` DSL.
10. **[#76909: `/side` alias for `/btw`](https://github.com/anomalyco/opencode/pull/76909)** (closed). Proposes the alias for TUI, Rust TUI and Desktop.

## Feature Request Trends
- **Permissions and autonomy:** classifier-based auto-approval ([#37564](https://github.com/anomalyco/opencode/issues/37564)) and configurable permission prompts ([#28191](https://github.com/anomalyco/opencode/issues/28191)).
- **Session control:** opting out of auto-resume ([#56032](https://github.com/anomalyco/opencode/issues/56032)), clearing context in place ([#31657](https://github.com/anomalyco/opencode/issues/31657)) and selectively deleting content ([#48090](https://github.com/anomalyco/opencode/issues/48090)).
- **Desktop ergonomics:** voice input ([#33300](https://github.com/anomalyco/opencode/issues/33300)), message timestamps ([#62857](https://github.com/anomalyco/opencode/issues/62857)) and session-scoped terminals ([#43758](https://github.com/anomalyco/opencode/issues/43758)).
- **Extensibility:** exposing core session capabilities to plugins ([#49389](https://github.com/anomalyco/opencode/issues/49389)).
- **Quota transparency:** warnings before free-tier exhaustion ([#42765](https://github.com/anomalyco/opencode/issues/42765)).

## Developer Pain Points
- **Free-tier and subscription friction:** quota errors ([#59387](https://github.com/anomalyco/opencode/issues/59387)), free models failing when `shell` or `read` is denied ([#51241](https://github.com/anomalyco/opencode/issues/51241)) and region settings blocking a paid Go model ([#50155](https://github.com/anomalyco/opencode/issues/50155)).
- **Trust in agent boundaries:** plan-mode edits, missing permission prompts and unattended execution.
- **Provider reliability:** stalls, cache invalidation, OpenAI models disappearing ([#52363](https://github.com/anomalyco/opencode/issues/52363)) and NUL bytes in shell output bricking sessions ([#58354](https://github.com/anomalyco/opencode/issues/58354)).
- **Service lifecycle and connectivity:** restart loops, resume errors with Ollama ([#62711](https://github.com/anomalyco/opencode/issues/62711)) and `ECONNREFUSED` retries ([#76836](https://github.com/anomalyco/opencode/issues/76836)).
- **Platform polish:** background rendering on macOS ([#76343](https://github.com/anomalyco/opencode/issues/76343)), legacy Windows console glyphs ([#55634](https://github.com/anomalyco/opencode/issues/55634)) and Chinese translation errors ([#51868](https://github.com/anomalyco/opencode/issues/51868)).

*Based on the top 30 of 460 updated issues and the top 20 of 281 updated PRs. PR comment counts were unavailable, so PRs were picked by relevance. "Closed" does not necessarily mean fixed or merged.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*