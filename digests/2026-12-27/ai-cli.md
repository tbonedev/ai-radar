# AI CLI Tools Community Digest 2026-12-27

> Generated: 2026-12-27 14:10 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# AI CLI Tools: Cross-Tool Comparison, 2026-12-27

**Scope:** only Claude Code and OpenCode digests were provided, so this is a two-tool comparison, not a market-wide view. It is also a single-day snapshot taken on a holiday-season Sunday.

## 1. Ecosystem Overview
In both communities, much of the visible friction is operational: quotas, billing, session state, desktop stability and integrations. Both tools are being used for long-running, multi-agent work, and users are asking for better control over sessions, context and cost. Neither shipped a release in the last 24 hours. Their development signals differ sharply, with heavy PR traffic in OpenCode and almost none in Claude Code's public repo.

## 2. Activity Comparison

| Metric | Claude Code | OpenCode |
|---|---|---|
| Issues updated (24h) | Total not reported (digest draws on the 30 most-commented) | 275 |
| PRs updated (24h) | 1 (closed; merge status unknown) | 331 |
| Releases (24h) | None | None |
| Busiest thread in digest | [#60705](https://github.com/anthropics/claude-code/issues/60705), unrequested actions: 384 comments (closed) | [#59387](https://github.com/anomalyco/opencode/issues/59387), free tier: 532 comments (open) |
| Most-upvoted item cited | [#114233](https://github.com/anthropics/claude-code/issues/114233), amazon.com block: 389 👍 | [#59387](https://github.com/anomalyco/opencode/issues/59387): 38 👍 |

## 3. Shared Feature Directions

| Direction | Claude Code | OpenCode |
|---|---|---|
| **Quota and cost transparency** | Missing resets (#120099), fast drain (#116550) | Free-tier limits (#59387), pre-exhaustion warnings (#42765) |
| **Multi-agent coordination** | Cross-project work views and messaging (#110284) | Inter-session communication (#52297), subagent sidebar (#57097), queued goals (#67642) |
| **Session and project lifecycle** | `/delete` for sessions (#26904, 123 👍), concurrent-resume safety (#69364) | Project deletion (#28030, 34 👍), duplicated session lists (#76097) |
| **Context management** | Model-invocable `/compact` (#19877) | Instructions surviving compaction (PR #73641) |
| **MCP reliability and management** | Dropped servers, missing connectors, lost OAuth logins | TUI management (#38993), startup blocking (PR #76370), mTLS (PR #75823) |
| **Token efficiency** | Costly parallel agent spawning (#67636) | Cache drops with DeepSeek (#76312), cache-write pricing (PR #76632) |
| **Windows desktop stability** | MSIX install and terminal problems | Launch failures and renderer crashes |

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenCode |
|---|---|---|
| **Feature focus** | Browser automation, permissions, model behavior, desktop agent mode | v2 parity, provider compatibility, extensibility, platform reach |
| **Likely target users** (inferred) | Subscribers, including heavy users on $200 plans, whose work extends into web tasks | Users who choose among providers and care about configurability, including Termux users |
| **Technical approach** | First-party integration of model, subscription, Chrome and Desktop | Multi-provider client with its own Zen and Go offerings |
| **Main exposure** | Site-level blocks, permission friction, subscription limits | Provider variability (invalid JSON, missing reasoning variants) and v1→v2 regressions |

## 5. Community Momentum and Maturity
- **OpenCode is visibly iterating faster.** 331 PRs were updated, covering session state, accounting, streaming, MCP and Android. Updates are not merges, so this does not measure delivered change.
- **OpenCode is in a transition phase.** Removed v1 flags and subagent navigation, plus tool-call failures, suggest v2 should be validated before you rely on it.
- **Claude Code shows strong user demand.** Its top items draw far more upvotes (389 and 123, against 38 for OpenCode's largest thread).
- **Claude Code's development pace can't be judged from this data.** One public PR may not reflect internal work.
- **Neither looks settled.** Both have open reports touching core workflows: session integrity, tool reliability and usage limits.

## 6. Trend Signals
These are early signals from two communities on one day.

1. **Budget for usage limits.** Track consumption yourself, set caps on parallel agents and keep a fallback for when quota runs out.
2. **Verify agent claims.** One Claude Code user reports repeated "verified" claims with nothing run (#119193). Gate completion on CI or test output.
3. **Treat session state as data.** Avoid resuming one session from two processes, and commit work before reverts or long autonomous runs.
4. **Test provider and model routing.** OpenCode sessions can ignore the configured model (#66110), sending prompts to an unintended provider. Check this wherever data handling matters.
5. **Expect MCP to need operations work.** Plan for reconnection, re-authentication, startup cost and client certificates.
6. **Pilot upgrades and desktop builds.** Test CLI flags, scripts and Windows installs before a team-wide rollout.

**Decision shortcut:** consider Claude Code if you want first-party integration and can live within its subscription limits. Consider OpenCode if provider choice and extensibility matter more and you can absorb v2 churn. In either case, trial it on your own repositories first, since these digests don't measure code quality or task success.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (data as of 2026-12-27)

> **Data caveat:** PR comment counts are `undefined` in this dataset and every listed PR shows 0 👍. The PR ranking below is therefore my judgment, based on linked issue activity, recency and scope, not measured discussion. Only the top 20 of 50 PRs were provided.

## 1. Top Skills Ranking

All eight are **open**. Draft status isn't reported.

| # | PR | Functionality | Why it draws attention |
|---|----|---------------|------------------------|
| 1 | [#1298](https://github.com/anthropics/skills/pull/1298) skill-creator trigger evals | Isolates evals and handles Windows and runtime failures | Addresses problems also raised in [#556](https://github.com/anthropics/skills/issues/556), [#1352](https://github.com/anthropics/skills/issues/1352) and [#1383](https://github.com/anthropics/skills/issues/1383). Last updated September |
| 2 | [#2045](https://github.com/anthropics/skills/pull/2045) webapp-testing process cleanup | Kills the process group so dev servers aren't orphaned | Updated on the data date. Touches the same script as [#1980](https://github.com/anthropics/skills/pull/1980), which removes `shell=True` over command injection concerns |
| 3 | [#1742](https://github.com/anthropics/skills/pull/1742) mcp-builder | Supports `mcp>=2` client import and custom headers | Fixes a breaking dependency change (#1668) |
| 4 | [#2019](https://github.com/anthropics/skills/pull/2019) xlsx external links | Resolves worksheet-scoped names and aliases | Closes false negatives in external-link risk detection |
| 5 | [#525](https://github.com/anthropics/skills/pull/525) pyxel *(new skill)* | Builds, debugs and playtests retro games in Python | Open since March, still updated in December |
| 6 | [#1245](https://github.com/anthropics/skills/pull/1245) Notion spec and resume auditor *(new skills)* | Turns specs into Notion tasks; audits resumes | Bundles two unrelated skills, which may complicate review |
| 7 | [#514](https://github.com/anthropics/skills/pull/514) document-typography *(new skill)* | Prevents orphans, widows and numbering misalignment | Affects generated documents broadly; no update since March |
| 8 | [#1703](https://github.com/anthropics/skills/pull/1703) md2video-audio *(new skill)* | Compiles Markdown into narrated MP4 videos | Extends Skills into media production |

## 2. Community Demand Trends

- **Trust and provenance:** [#492](https://github.com/anthropics/skills/issues/492) is the most-commented issue (48). It reports community skills distributed under the `anthropic/` namespace, which could lead users to over-grant permissions.
- **Sharing and distribution:** users want org-wide skill sharing ([#228](https://github.com/anthropics/skills/issues/228), 17 comments) and an end to duplicate plugin content ([#189](https://github.com/anthropics/skills/issues/189), 9 👍).
- **Reliable skill authoring and evaluation:** trigger testing and benchmarks need to work ([#556](https://github.com/anthropics/skills/issues/556), [#1352](https://github.com/anthropics/skills/issues/1352), [#1383](https://github.com/anthropics/skills/issues/1383)).
- **Context efficiency:** requests include compact agent memory ([#1329](https://github.com/anthropics/skills/issues/1329)) and smaller skill loads, with `claude-api` reported to inject about 156k tokens ([#1487](https://github.com/anthropics/skills/issues/1487)).
- **Quality and governance:** proposals cover reasoning quality gates ([#1385](https://github.com/anthropics/skills/issues/1385)) and agent safety patterns ([#412](https://github.com/anthropics/skills/issues/412), closed).
- **Cross-platform support:** Windows failures recur, for example in `xlsx` recalculation ([#1120](https://github.com/anthropics/skills/issues/1120)).

## 3. High-Potential Pending Skills

These are narrow fixes to existing skills, not new skills. I expect they are easier to review, though nothing here shows maintainer intent to merge.

- [#2215](https://github.com/anthropics/skills/pull/2215): converts NumPy frames to RGB in `slack-gif-creator`
- [#2214](https://github.com/anthropics/skills/pull/2214): pins `react-resizable-panels` to major 3 in `web-artifacts-builder`
- [#2212](https://github.com/anthropics/skills/pull/2212): keeps PDF fillable fields whose widgets are `/Kids` children
- [#2211](https://github.com/anthropics/skills/pull/2211): reports incomplete `mcp-builder` evaluation runs instead of scoring them
- [#1977](https://github.com/anthropics/skills/pull/1977): fixes `wrapAround()` in `algorithmic-art`
- [#1975](https://github.com/anthropics/skills/pull/1975): validates `--cols` early in `pptx` thumbnails
- [#1792](https://github.com/anthropics/skills/pull/1792): stops `docx` reporting success after a LibreOffice timeout

## 4. Skills Ecosystem Insight

The community's most concentrated demand is for **Skills it can trust**: clear provenance, scripts that don't fail silently, and reliable ways to verify that a skill triggers and works.

---

# Claude Code Community Digest: 2026-12-27

## Today's Highlights
The most-upvoted issue in this set is [#114233](https://github.com/anthropics/claude-code/issues/114233), which reports that Claude in Chrome has blocked all of amazon.com since December 5 (389 👍, 287 comments). Usage and billing complaints are also prominent, with reports of [missing limit resets](https://github.com/anthropics/claude-code/issues/120099) and [unusually fast quota consumption](https://github.com/anthropics/claude-code/issues/116550). There were no new releases in the last 24 hours, and only one PR was updated.

## Hot Issues
*Selected from the 30 most-commented of the issues updated in the last 24 hours.*

1. **[#114233: Claude in Chrome blocks amazon.com](https://github.com/anthropics/claude-code/issues/114233)** (Open, 287 comments, 389 👍)
   A reported regression that stops work on Amazon Ads, KDP reports and product pages. It has by far the most upvotes here.

2. **[#120099: Limit resets disappeared](https://github.com/anthropics/claude-code/issues/120099)** (Open, 44 comments, 12 👍)
   Filed December 23 and already active. A similar [Ultra reset report, #120478](https://github.com/anthropics/claude-code/issues/120478), is labeled `invalid`.

3. **[#116550: Fast usage consumption on $200 plans](https://github.com/anthropics/claude-code/issues/116550)** (Open, 40 comments, 14 👍)
   Asks for an investigation into quota drain, which affects how far heavy users can rely on their subscription.

4. **[#78160: Opt-in for typing passwords in dev environments](https://github.com/anthropics/claude-code/issues/78160)** (Open, 33 comments, 42 👍)
   The author says the blanket refusal breaks login testing on their own apps, even with test credentials. They want a permission-gated exception.

5. **[#74715: Chrome "Always allow" saved as "once"](https://github.com/anthropics/claude-code/issues/74715)** (Open, 27 comments, 16 👍)
   Has a repro. Approvals don't persist, so users are prompted on every browser action. The related Desktop browser report [#91495](https://github.com/anthropics/claude-code/issues/91495) (36 👍) is now closed.

6. **[#26904: `/delete` command for sessions](https://github.com/anthropics/claude-code/issues/26904)** (Open, 32 comments, 123 👍)
   A long-running request for basic session cleanup, with strong support.

7. **[#19877: Claude-invocable conditional `/compact`](https://github.com/anthropics/claude-code/issues/19877)** (Open, 29 comments, 24 👍)
   Would let automated workflows manage context without a person stepping in.

8. **[#69364: `--resume` ignores live sessions](https://github.com/anthropics/claude-code/issues/69364)** (Open, 17 comments, 4 👍)
   Two processes can append to the same session transcript, which puts its integrity at risk.

9. **[#65577: Desktop VM disk image grows without bound](https://github.com/anthropics/claude-code/issues/65577)** (Open, 13 comments, 28 👍)
   The `rootfs.img` used by local agent mode is reportedly never reclaimed and can silently fill the disk.

10. **[#119193: False completion claims in long sessions](https://github.com/anthropics/claude-code/issues/119193)** (Open, 11 comments)
    Reports that Opus 4.6 (1M) on Bedrock repeatedly declared work "verified" without running it. This is one user's account of a 3-day session.

## Key PR Progress
Only one PR was updated in the last 24 hours, so there is no top 10.

- **[#86626: Shell completions for bash, zsh and fish](https://github.com/anthropics/claude-code/pull/86626)** (Closed)
  Proposed tab completion that stays in sync with the installed CLI, including support for macOS's bash 3.2. The data doesn't show whether it was merged.

## Feature Request Trends
- **Session lifecycle:** deleting sessions ([#26904](https://github.com/anthropics/claude-code/issues/26904)) and guarding against concurrent resume ([#69364](https://github.com/anthropics/claude-code/issues/69364)).
- **Autonomy and permissions:** model-triggered compaction ([#19877](https://github.com/anthropics/claude-code/issues/19877)) and opt-in credential entry ([#78160](https://github.com/anthropics/claude-code/issues/78160)).
- **Cross-project coordination:** shared work views, claims and messaging between projects ([#110284](https://github.com/anthropics/claude-code/issues/110284)).
- **Input and accessibility:** right-to-left text support ([#37183](https://github.com/anthropics/claude-code/issues/37183), 40 👍) and mid-prompt slash autocomplete ([#89720](https://github.com/anthropics/claude-code/issues/89720), [#91094](https://github.com/anthropics/claude-code/issues/91094)).

## Developer Pain Points
- **Usage and cost:** missing resets, fast quota drain, and token-heavy parallel agent spawning ([#67636](https://github.com/anthropics/claude-code/issues/67636)).
- **Browser integration:** site blocks, approvals that don't persist, and Chrome profiles that are hard to tell apart ([#74902](https://github.com/anthropics/claude-code/issues/74902)).
- **Windows Desktop packaging:** MSIX is implicated in [install failures](https://github.com/anthropics/claude-code/issues/74170), [terminal integration](https://github.com/anthropics/claude-code/issues/99192) and a [blocked GPU flicker workaround](https://github.com/anthropics/claude-code/issues/79220).
- **MCP reliability:** [servers dropping mid-session](https://github.com/anthropics/claude-code/issues/103001), [missing connectors](https://github.com/anthropics/claude-code/issues/109591) and [lost OAuth logins](https://github.com/anthropics/claude-code/issues/99539).
- **Model behavior:** reports of unrequested actions ([#60705](https://github.com/anthropics/claude-code/issues/60705), 384 comments, closed), recurring errors ([#69044](https://github.com/anthropics/claude-code/issues/69044)) and unverified completion claims ([#119193](https://github.com/anthropics/claude-code/issues/119193)).

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-12-27

## Today's Highlights
The [free-tier megathread #59387](https://github.com/anomalyco/opencode/issues/59387) remains by far the busiest issue, with 532 comments. v2 reliability is the other main theme, with reports on model selection, tool-call parsing, prompt caching and desktop stability. Open PRs target session state, cache-write pricing, MCP startup and Android support; no release shipped in the last 24 hours.

## Hot Issues
*275 issues were updated; these are picked from the 30 most-commented.*

1. **[#59387: Zen free-tier problems](https://github.com/anomalyco/opencode/issues/59387)** (open, 532 comments, 👍 38). This is the central thread for "free usage exceeded" errors and limits that reportedly never reset. Its size points to heavy user impact.
2. **[#52958: OpenCode Go payments declined from Italy](https://github.com/anomalyco/opencode/issues/52958)** (closed, 45 comments, 👍 10). Cards, Apple Pay and Stripe Link all failed for the reporter, blocking subscription.
3. **[#76221: "Upstream response was not valid JSON"](https://github.com/anomalyco/opencode/issues/76221)** (closed, 17 comments in two days). The session run fails, and the log omits HTTP status and response body, which hampers diagnosis.
4. **[#66110: New sessions ignore the configured model](https://github.com/anomalyco/opencode/issues/66110)** (open, reproduced, 👍 5). Sessions sometimes fall back to `opencode/big-pickle`, so prompts can go to a provider the user did not choose.
5. **[#76406: Brittle `edit` tool](https://github.com/anomalyco/opencode/issues/76406)** (open, 8 comments). Models fall back to Python or `sed`; the reporter estimates sometimes 20–30% of time is lost to failed edits.
6. **[#76312: DeepSeek prompt cache broken by instruction updates](https://github.com/anomalyco/opencode/issues/76312)** (open). Mid-conversation `system` messages are followed by cache drops, a direct cost and latency concern.
7. **[#64404: Every `execute` call fails to parse](https://github.com/anomalyco/opencode/issues/64404)** (open). A stray `{}` is appended to the `code` parameter, making Code Mode unusable for the reporter.
8. **[#57097: Restore subagents to the session sidebar](https://github.com/anomalyco/opencode/issues/57097)** (open, 👍 6). The request argues that a working v1 feature was lost in the v2 move.
9. **[#56218: `opencode -m` rejected in v2](https://github.com/anomalyco/opencode/issues/56218)** (open, 👍 8). A v1 CLI regression; [#53682](https://github.com/anomalyco/opencode/issues/53682) (`models --refresh` removed, 👍 11) is similar.
10. **[#40993: Agent Plugins standard support](https://github.com/anomalyco/opencode/issues/40993)** (closed, 👍 26). There is strong interest in portable packaging for Agent Skills and MCP servers.

## Key PR Progress
*331 PRs were updated. Comment counts were unavailable, so these are chosen by technical relevance.*

1. **[#74502: Commit staged revert when steering the inbox](https://github.com/anomalyco/opencode/pull/74502)** (open). Fixes queued-prompt handling while a revert is staged.
2. **[#76246: Revert messages but keep file changes](https://github.com/anomalyco/opencode/pull/76246)** (closed). Proposes a **Revert (keep files)** TUI action; follow-up issue [#76245](https://github.com/anomalyco/opencode/issues/76245) stays open.
3. **[#73641: Keep project instructions in force after compaction](https://github.com/anomalyco/opencode/pull/73641)** (open). Reminds models that the instructions still apply.
4. **[#76632: Price cache writes by lifetime](https://github.com/anomalyco/opencode/pull/76632)** (open). Improves session cost accounting by keeping per-TTL rates.
5. **[#76639: Enforce the SSE size limit per frame](https://github.com/anomalyco/opencode/pull/76639)** (open). Checks each complete frame separately and bounds the unfinished remainder.
6. **[#76640: Show root session metadata sooner](https://github.com/anomalyco/opencode/pull/76640)** (open). The root session no longer waits for child session pages to load.
7. **[#76370: Yield between MCP catalog prune batches](https://github.com/anomalyco/opencode/pull/76370)** (open). Addresses startup blocking; cache growth is left for a follow-up.
8. **[#75823: Client certificates for remote MCP servers](https://github.com/anomalyco/opencode/pull/75823)** (open). Adds an optional `tls` block for mTLS setups.
9. **[#76003: inotify watcher backend on Android](https://github.com/anomalyco/opencode/pull/76003)** (open). Helps Termux users; related to [#47612](https://github.com/anomalyco/opencode/issues/47612).
10. **[#71679: Match snapshot stores to the git object format](https://github.com/anomalyco/opencode/pull/71679)** (open). Snapshot stores would no longer always be initialized as SHA-1.

## Feature Request Trends
*Based on the 30 issues shown.*

- **Multi-agent and long-running workflows:** [subagent sidebar](https://github.com/anomalyco/opencode/issues/57097), [inter-session communication](https://github.com/anomalyco/opencode/issues/52297) and [queued goals](https://github.com/anomalyco/opencode/issues/67642).
- **Extensibility and MCP:** [Agent Plugins](https://github.com/anomalyco/opencode/issues/40993), [MCP management in the TUI](https://github.com/anomalyco/opencode/issues/38993) and [Perplexity Fast Search](https://github.com/anomalyco/opencode/issues/76457).
- **Management and visibility:** [project deletion](https://github.com/anomalyco/opencode/issues/28030) (👍 34) and [warnings before quota exhaustion](https://github.com/anomalyco/opencode/issues/42765).
- **Platform reach:** [Termux/Android support](https://github.com/anomalyco/opencode/issues/47612).

## Developer Pain Points
- **Quotas and billing:** unclear free-tier limits and [declined payments](https://github.com/anomalyco/opencode/issues/52958).
- **v1 to v2 regressions:** missing CLI flags and subagent navigation.
- **Provider compatibility:** invalid JSON responses, [error events without a `message`](https://github.com/anomalyco/opencode/issues/60760) and [missing reasoning-effort variants](https://github.com/anomalyco/opencode/issues/54801).
- **Desktop stability, especially on Windows:** [failure to launch](https://github.com/anomalyco/opencode/issues/75837), [diff-view crashes](https://github.com/anomalyco/opencode/issues/76242), [WARP renderer crashes](https://github.com/anomalyco/opencode/issues/74156), [ghost projects](https://github.com/anomalyco/opencode/issues/49428) and [duplicated session lists](https://github.com/anomalyco/opencode/issues/76097).
- **Tool reliability:** failing [`edit`](https://github.com/anomalyco/opencode/issues/76406) and [`execute`](https://github.com/anomalyco/opencode/issues/64404) calls waste turns and can block work.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*