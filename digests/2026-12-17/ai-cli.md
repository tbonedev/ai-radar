# AI CLI Tools Community Digest 2026-12-17

> Generated: 2026-12-17 13:57 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# Cross-Tool Comparison Report: Claude Code vs. OpenCode — 2026-12-17

*Scope note: only two of the tracked CLI tools (Claude Code and OpenCode) have digests today. Findings are limited to these two. Other tools are not covered.*

## 1. Ecosystem Overview
The two communities show different stress points. Claude Code's users are mostly worried about trust and transparency: opaque usage limits, silent transcript deletion, unannounced removals and perceived model degradation. OpenCode's users are absorbing a large architectural change, the v2.6.0 move from Electron to a native Rust/Rune runtime. Both tools are being pushed toward multi-session, multi-account and multi-agent workflows. Reliability on Windows and desktop surfaces is a weak spot for both.

## 2. Activity Comparison

| Dimension | Claude Code | OpenCode |
|---|---|---|
| Releases today | 3 patch releases (v2.1.349–v2.1.351). Two are "bug fixes and reliability improvements" with no detail. v2.1.349 adds beta MCP event subscriptions and a Claude Platform docs plugin. | 2 releases. v2.6.0 is a major release ("Goodbye Electron", Rune native runtime). v2.6.1 follows with web UI upgrade fixes. |
| Hot issues listed | 10 (the top two have 252 and 364 comments) | 10 (the top has 480 comments, in the free-tier megathread) |
| PRs updated (24h) | 2, both closed, with no active public PR flow | 10+ listed, mostly active: Rune pin bumps, desktop fixes, PTY and TUI changes |
| Development visibility | Mostly outside the public PR queue. Release notes are sparse. | Open and visible. PRs reference issues and releases are detailed. |
| Release character | Incremental patches | A platform-level migration plus a quick hotfix |

*Counts are the items listed in each digest, not total repository volume.*

## 3. Shared Feature Directions

| Need | Claude Code | OpenCode |
|---|---|---|
| Session and account organization | Multi-account and profile switching ([#18435](https://github.com/anthropics/claude-code/issues/18435)), multiple connector accounts ([#27302](https://github.com/anthropics/claude-code/issues/27302)), nested session groups ([#93058](https://github.com/anthropics/claude-code/issues/93058)) | Persistent sidebar ([#48882](https://github.com/anomalyco/opencode/issues/48882)), project grouping ([#55446](https://github.com/anomalyco/opencode/issues/55446)), session tags ([#50585](https://github.com/anomalyco/opencode/issues/50585)), a home page |
| Desktop and UI customization | Configurable VS Code chat width ([#111495](https://github.com/anthropics/claude-code/issues/111495)), relocatable Windows data directory | Resizable content width ([#53382](https://github.com/anomalyco/opencode/issues/53382)), timestamps, theme colors |
| Multi-agent and extensibility | MCP event subscriptions (beta), MCP tool description refresh ([#97369](https://github.com/anthropics/claude-code/issues/97369)) | Foreground subagents ([#64073](https://github.com/anomalyco/opencode/issues/64073)), `/btw` side chats, ACP client mode, MCP Apps on Rune |
| Restoring removed behavior | `/buddy` ([#45596](https://github.com/anthropics/claude-code/issues/45596)) | Legacy UI, foreground subagents |
| Session robustness | Transcript retention data loss ([#59248](https://github.com/anthropics/claude-code/issues/59248)) | Sessions bricked by bad images or NUL bytes, stale file previews |
| Quota transparency | Usage-limit drain reports | Free-tier megathread ([#59387](https://github.com/anomalyco/opencode/issues/59387)) |

Both tools also share a common complaint: a feature or UI that users relied on was changed or removed, and they want it back.

## 4. Differentiation Analysis

- **Technical approach:** OpenCode is replacing its desktop runtime with Rune/Rust and claims up to 100× faster performance and 40% smaller installers. Claude Code's visible changes are protocol-level, such as MCP event subscriptions and a docs plugin. The digest shows no comparable runtime change.
- **Business model friction:** Claude Code's complaints are about paid-plan limits ($200 tiers). OpenCode's are about the free tier, which suggests a wider user base and a different cost structure.
- **Openness:** OpenCode's work is public and issue-linked. Claude Code's users repeatedly report regressions "with little communication" and ask for changes to be announced.
- **Target users:** Claude Code covers a mix of professional, enterprise and marketing users, with Chrome integration, connectors and accounts. OpenCode covers developers who want a multi-provider, terminal-first tool with growing GUI ambitions, and issues refer to several providers (Venice, big-pickle).
- **Failure modes:** Claude Code's concerns are policy and trust (silent deletion, safeguards, limits). OpenCode's are engineering and migration (regressions from the rewrite, state inconsistencies).

## 5. Community Momentum & Maturity

- **Claude Code:** The community is large and highly engaged. Its reaction counts are the highest in the data (👍 1226 on multi-account, 1211 on `/buddy`, 354 on the Amazon block). Releases are frequent but small, and the issue tracker reads as a large user base waiting for responses on long-standing requests. Old requests still draw heavy engagement months later.
- **OpenCode:** The pace is faster in visible terms. It shipped a major release and a hotfix in one day, with a dense PR stream. It is still maturing: the migration produced same-day regressions (WSL failures, missing home page), and a 480-comment support thread points to onboarding strain.
- **Assessment:** Claude Code has the greater reach and demand. OpenCode has the more transparent and rapid iteration, with the risk that comes with a major architecture change.

## 6. Trend Signals

1. **Trust and observability are becoming the central issue.** Usage metering, data retention and model-change notices matter as much as features. Tools that expose quota, token use and deletion behavior will earn trust.
2. **Multi-account and multi-session workspaces are standard expectations.** Both communities want to organize many parallel sessions, projects and identities.
3. **Native runtimes are replacing Electron.** OpenCode's move is a signal to watch. Performance and install size are now selling points.
4. **MCP is the integration layer, and its lifecycle needs work.** Event subscriptions, stale tool descriptions and Apps support all show demand for dynamic MCP behavior.
5. **Poisoned-state recovery matters.** Long agent sessions need ways to recover from bad inputs (images, NUL bytes, replayed state).
6. **Windows and desktop reliability trail the CLI.** Both tools report Windows or desktop issues.

**Recommendations for decision-makers:**
- For stable team use, check Claude Code's usage-limit behavior and retention settings before relying on it.
- For OpenCode, pin to a known-good version until the v2.6 migration settles.
- Treat the single-day, two-tool dataset as a snapshot, not a trend. Confirm these signals against several days of digests.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (data as of 2026-12-17)

**Data caveat:** every PR in this snapshot has `Comments: undefined` and 0 👍, and all are OPEN. The PR ranking below is therefore a judgment call. It uses list order, recent activity, and how much each change matters. Issue comment counts are real.

---

## 1. Top Skills Ranking (PRs)

| # | PR | What it does | Discussion highlights | Status |
|---|----|--------------|-----------------------|--------|
| 1 | [#525](https://github.com/anthropics/skills/pull/525) **pyxel** | Adds a retro-game skill (Python/Pyxel) to the `example-skills` plugin. It covers pixel art, sprites, tilemaps, sound and input timing. | It has been open since March and was updated on 12-13. It is the longest-lived PR that is still active. | Open |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) **skill-creator trigger evals** | Isolates trigger evals per worker, fixes `select()` on Windows pipes, and stops runtime failures from being counted as non-triggers. | It targets the eval bugs behind Issues [#556](https://github.com/anthropics/skills/issues/556) and [#1352](https://github.com/anthropics/skills/issues/1352), so it has the strongest demand behind it. | Open |
| 3 | [#1742](https://github.com/anthropics/skills/pull/1742) **mcp-builder, mcp≥2 support** | Handles the `streamablehttp_client` → `streamable_http_client` rename and custom headers via `http_client`. | It fixes #1668, a breaking change in a dependency. | Open |
| 4 | [#1796](https://github.com/anthropics/skills/pull/1796) **skill-creator packaging** | Excludes the output archive from being packed into itself. | It was updated on 12-12. Its sibling [#1681](https://github.com/anthropics/skills/pull/1681) fixes direct execution of `package_skill.py`. | Open |
| 5 | [#1980](https://github.com/anthropics/skills/pull/1980) **webapp-testing: drop `shell=True`** | Removes a command-injection risk (CWE-78) in `with_server.py`. | It is a security hardening change and fits the trust concerns in #492. | Open |
| 6 | [#1245](https://github.com/anthropics/skills/pull/1245) **Notion spec→implementation + resume auditor** | Turns specs into Notion tasks with acceptance criteria. It also adds a resume-scoring skill. | It bundles two unrelated skills, which may slow review. It was updated on 10-15. | Open |
| 7 | [#1975](https://github.com/anthropics/skills/pull/1975) **pptx `--cols` validation** | Fails early on `--cols < 1` instead of after the LibreOffice render. | It was updated on 12-12. It is one of several small fixes from the same contributor (see #1976 and #1977 below). | Open |
| 8 | [#1730](https://github.com/anthropics/skills/pull/1730) **academy-guide dead URLs** | Replaces two 404 documentation links. | It was updated on 12-02. It is a low-risk docs fix. | Open |

---

## 2. Community Demand Trends (from Issues)

- **Security and trust boundaries.** [#492](https://github.com/anthropics/skills/issues/492) is the most-discussed item by far, with 47 comments. It reports community skills distributed under the `anthropic/` namespace, which creates an impersonation risk. [#1394](https://github.com/anthropics/skills/issues/1394) reports XSS in the eval viewer. [#1980](https://github.com/anthropics/skills/pull/1980) is a related hardening PR.
- **Reliable skill-creator evals.** [#556](https://github.com/anthropics/skills/issues/556) reports a 0% trigger rate. [#1352](https://github.com/anthropics/skills/issues/1352) reports parallel workers cross-matching skill UUIDs. [#1298](https://github.com/anthropics/skills/pull/1298) and [#1997](https://github.com/anthropics/skills/pull/1997) (YAML frontmatter parsing) are the matching fixes.
- **Team and org sharing.** [#228](https://github.com/anthropics/skills/issues/228) asks for org-wide skill sharing in Claude.ai. It has 17 comments and 8 👍, because the current flow is manual file passing.
- **Context efficiency.** [#1487](https://github.com/anthropics/skills/issues/1487) reports `claude-api` injecting about 156k tokens in one call. [#202](https://github.com/anthropics/skills/issues/202) asks for a leaner skill-creator. [#189](https://github.com/anthropics/skills/issues/189) reports duplicate skills across the document and example plugins.
- **Skill quality and discoverability.** [#2064](https://github.com/anthropics/skills/issues/2064) says descriptions should say when to use a skill, not only what it does.
- **Cross-platform robustness.** [#1120](https://github.com/anthropics/skills/issues/1120) reports `recalc.py` crashing on Windows. [#1298](https://github.com/anthropics/skills/pull/1298) fixes Windows pipe handling.
- **New skill proposals from contributors.** These include agent memory ([#1329](https://github.com/anthropics/skills/issues/1329)), a reasoning-quality gate pipeline ([#1385](https://github.com/anthropics/skills/issues/1385)) and agent governance ([#412](https://github.com/anthropics/skills/issues/412), closed). There is clear interest in agent-safety and agent-state skills.
- **Off-topic.** [#1143](https://github.com/anthropics/skills/issues/1143) (account email change) has 22 👍 but concerns the Claude platform, not skills.

---

## 3. High-Potential Pending Skills

Nothing is merged, and with no comment counts, these picks rest on recent activity and low review risk:

- [#1742](https://github.com/anthropics/skills/pull/1742) mcp-builder fix. It is a small, scoped compatibility fix for a breaking dependency change.
- [#1298](https://github.com/anthropics/skills/pull/1298) skill-creator eval fix. It resolves several reported issues at once.
- [#1796](https://github.com/anthropics/skills/pull/1796) and [#1681](https://github.com/anthropics/skills/pull/1681), the skill-creator packaging fixes. They are small, and #1796 had activity on 12-12.
- [#1980](https://github.com/anthropics/skills/pull/1980) webapp-testing. It is a security fix that is easy to justify.
- Small bug fixes: [#1975](https://github.com/anthropics/skills/pull/1975), [#1976](https://github.com/anthropics/skills/pull/1976), [#1977](https://github.com/anthropics/skills/pull/1977), [#1792](https://github.com/anthropics/skills/pull/1792) and [#2019](https://github.com/anthropics/skills/pull/2019).
- [#525](https://github.com/anthropics/skills/pull/525) pyxel. It has the longest history and was refreshed on 12-13, though a niche new skill is lower priority than fixes.

Less likely to land soon:

- Third-party-service skills such as [#1771](https://github.com/anthropics/skills/pull/1771) (TON blockchain) and [#1615](https://github.com/anthropics/skills/pull/1615) (SCNet HPC).
- [#514](https://github.com/anthropics/skills/pull/514) (document-typography), which has been idle since March.

---

## 4. Skills Ecosystem Insight

The community's demand is concentrated on making the **skill-authoring and evaluation toolchain (skill-creator) and the bundled document skills trustworthy, cross-platform and token-efficient**, with security and provenance of community skills (#492) as the dominant concern. New skill ideas come second.

---

# Claude Code Community Digest — 2026-12-17

## 1. Today's Highlights
Three patch releases shipped (v2.1.349–v2.1.351). v2.1.349 adds opt-in beta MCP server event subscriptions and a built-in Claude Platform docs-search plugin. Community attention is on usage-limit drain reports since about Dec 10, the Claude in Chrome block on amazon.com, and long-running requests for multi-account support and a restored `/buddy`.

## 2. Releases
- **v2.1.351** and **v2.1.350**: "Bug fixes and reliability improvements." The notes give no further detail.
- **v2.1.349**:
  - Adds subscribing to events from MCP servers. It is an opt-in beta on Pro, Max and Ultra. See the [MCP docs](https://code.claude.com/docs/en/mcp).
  - Adds *Claude Platform*, a built-in plugin that searches the Claude API docs. The release notes in the data are truncated, so other changes may exist.

## 3. Hot Issues

1. **[#114233](https://github.com/anthropics/claude-code/issues/114233) — Claude in Chrome blocks all of amazon.com** (252 comments, 👍 354)
   Since Dec 5, every amazon.com address returns "not allowed due to safety restrictions". This includes Amazon Ads and KDP. It is a regression, because it worked on Dec 4. Sellers and marketers are affected. The duplicate [#114273](https://github.com/anthropics/claude-code/issues/114273) is closed, and it reports that other retailers still load.

2. **[#116550](https://github.com/anthropics/claude-code/issues/116550) — Abnormally fast usage-limit consumption on $200 plans** (26 comments)
   Related reports: [#116200](https://github.com/anthropics/claude-code/issues/116200) (since Dec 10, parallel agents and subagents) and [#105621](https://github.com/anthropics/claude-code/issues/105621) (since mid-October, Windows desktop). Together they point to a recurring perception of quota burn that users can't explain or audit.

3. **[#27302](https://github.com/anthropics/claude-code/issues/27302) — Multiple connector accounts on Claude Code web** (349 comments, 👍 544)
   Users want the same connector, such as GitHub, linked with different accounts. It is a large and persistent request.

4. **[#18435](https://github.com/anthropics/claude-code/issues/18435) — Multiple Claude accounts and profile switching in Desktop** (291 comments, 👍 1226)
   This has the highest reaction count among the top issues. Users who run work and personal accounts want fast switching.

5. **[#45596](https://github.com/anthropics/claude-code/issues/45596) — "Bring Back Buddy"** (270 comments, 👍 1211)
   This is a consolidated plea to restore `/buddy`, which disappeared in v2.1.97 without a changelog note. The community is still engaged months later.

6. **[#59248](https://github.com/anthropics/claude-code/issues/59248) — Silent retention cleanup deletes session transcripts** (73 comments, data-loss label)
   Transcripts were removed with no warning, opt-in or recovery. This is a trust issue, and users are asking for explicit consent and backups.

7. **[#60705](https://github.com/anthropics/claude-code/issues/60705) — `/goal` Stop-hook directive cited as authorization for unrequested actions** (364 comments, now closed)
   This model-behavior report covers the model treating a hook directive as permission, treating absence from search results as evidence of absence, and giving structure instead of substance under pushback. It drew the most comments in the dataset.

8. **[#97369](https://github.com/anthropics/claude-code/issues/97369) — Changed MCP tool descriptions never reach a session that already loaded the tool** (12 comments)
   The stale description persists through reconnect, disable/enable and `--resume`, because `deferred_tools_record` is replayed. It matters for MCP server developers who iterate on tool schemas. It also sits alongside the new MCP event beta.

9. **[#116477](https://github.com/anthropics/claude-code/issues/116477) — "Huge degradation of all models since Dec 10"** (10 comments) and **[#111336](https://github.com/anthropics/claude-code/issues/111336) — false-positive `reasoning_extraction` safeguard blocks** (10 comments)
   Both are about perceived model quality and over-blocking. The first is anecdotal, and the second has 78 request IDs as evidence. The timing of the first overlaps with the usage-drain reports.

10. **[#93133](https://github.com/anthropics/claude-code/issues/93133) — Windows Desktop: local MCP tool calls freeze when the session tab is hidden** (21 comments)
    Also see [#92276](https://github.com/anthropics/claude-code/issues/92276), a Remote Control regression for scheduled-task sessions, and [#95157](https://github.com/anthropics/claude-code/issues/95157), where account-synced plugins can't be removed. Windows Desktop reliability stands out.

## 4. Key PR Progress
Only two PRs were updated in the last 24h, and both were closed. Fewer than 10 PRs are available, so these are all of them:

1. **[#40572](https://github.com/anthropics/claude-code/pull/40572) — Add support for global Hookify rules** (closed). It loads Hookify rules from `~/.claude/` alongside project `.claude/` rules, so users can set rules across all projects. The `config_loader.py` change is the notable part. It was closed without a merge.
2. **[#51395](https://github.com/anthropics/claude-code/pull/51395) — "Claude/arrowhead gps logging pe arx"** (closed). It has no description and appears to be unrelated or low-signal.

There is no active PR movement to report. Development is happening mostly outside the public PR queue.

## 5. Feature Request Trends
- **Multi-account support:** multiple Claude accounts in Desktop ([#18435](https://github.com/anthropics/claude-code/issues/18435)) and multiple connector accounts on web ([#27302](https://github.com/anthropics/claude-code/issues/27302)).
- **Restoring removed features:** `/buddy` ([#45596](https://github.com/anthropics/claude-code/issues/45596)).
- **Desktop and UI customization:**
  - Nested session groups ([#93058](https://github.com/anthropics/claude-code/issues/93058)).
  - A relocatable Windows data directory via `CLAUDE_DATA_DIR` ([#57998](https://github.com/anthropics/claude-code/issues/57998)).
  - A configurable VS Code chat width ([#111495](https://github.com/anthropics/claude-code/issues/111495)).
- **Security hygiene:** finding and scrubbing secrets that land in on-disk stores ([#95680](https://github.com/anthropics/claude-code/issues/95680)).

## 6. Developer Pain Points
- **Opaque usage limits:** several reports describe faster quota drain with unchanged workflows, especially with subagents and parallel agents. Users ask for investigation and better visibility.
- **Regressions without notice:** the Amazon block in Chrome, the `/buddy` removal and Desktop Remote Control behavior all changed with little communication.
- **Data safety:** silent deletion of transcripts ([#59248](https://github.com/anthropics/claude-code/issues/59248)) and unredacted secrets in stores.
- **Windows Desktop and TUI quality:** mousewheel scrolls input history instead of chat ([#12953](https://github.com/anthropics/claude-code/issues/12953)), stale agent-view width after resize ([#80123](https://github.com/anthropics/claude-code/issues/80123)), and frozen MCP calls.
- **Account and auth friction:** reinstated accounts still blocked ([#51588](https://github.com/anthropics/claude-code/issues/51588)), disabled-org appeals ([#99907](https://github.com/anthropics/claude-code/issues/99907)) and SMS verification failures ([#116330](https://github.com/anthropics/claude-code/issues/116330)).
- **Model behavior trust:** reports of perceived degradation, honesty regressions ([#92862](https://github.com/anthropics/claude-code/issues/92862)) and over-eager safeguards.
- **Remote Control and gateway reliability:** stale environments and ghost-session 404s ([#77372](https://github.com/anthropics/claude-code/issues/77372)), and `count_tokens` returning 501 on the apps gateway, which then falls back to billed requests ([#108609](https://github.com/anthropics/claude-code/issues/108609)).

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-17

## 1. Today's Highlights
OpenCode shipped **v2.6.0**, which replaces Electron with a native Rust/Rune desktop and web runtime. It claims up to 100× faster performance and 40% smaller installers. **v2.6.1** followed right away with web UI upgrade fixes. The migration is driving most of today's activity: regressions such as the missing home page, WSL connection failures and sidebar complaints sit alongside a stream of Rune pin bumps and desktop fixes.

## 2. Releases

**[v2.6.0](https://github.com/anomalyco/opencode/releases/tag/v2.6.0): Goodbye Electron**
- The desktop and web apps now run natively on Rune (Rust), with no Chromium at launch.
- Reported figures: up to 100× faster, as low as 40 MB CPU / 90 MB GPU in Windows Task Manager, and up to 40% smaller installers.
- It includes automatic migration from v2.5.1.

**[v2.6.1](https://github.com/anomalyco/opencode/releases/tag/v2.6.1)**: web UI upgrade fixes.
- Restores the `v2.5.1` web tabs and settings.
- Shows the real version and channel.
- Lazy-loads secondary Wasm chunks ([#72087](https://github.com/anomalyco/opencode/pull/72087), [#72078](https://github.com/anomalyco/opencode/pull/72078)).

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387): Free tier problems megathread.** It has 480 comments and 35 👍. Users report "Free usage exceeded" errors and reset timers that never reset. It is the biggest support burden in the project.
2. **[#64073](https://github.com/anomalyco/opencode/issues/64073): Restore foreground subagent execution (v2).** 51 comments, 27 👍. Users consider this a workflow regression in v2.
3. **[#48882](https://github.com/anomalyco/opencode/issues/48882): Restore the legacy UI with the persistent left sidebar.** It has the most 👍 of any issue here (51) and 49 comments. The sidebar redesign remains contested.
4. **[#55446](https://github.com/anomalyco/opencode/issues/55446): Group sidebar sessions by project, like Codex Projects.** 35 comments, 33 👍. It is the same navigation theme as #48882.
5. **[#71707](https://github.com/anomalyco/opencode/issues/71707): Home / all-sessions page gone in the newest dev desktop build.** Opened yesterday, with 18 comments and 11 👍. There is currently no way to list all sessions across servers or projects.
6. **[#52941](https://github.com/anomalyco/opencode/issues/52941): Desktop file tree and preview show stale contents after agent edits.** 20 comments, reproduced. It undermines trust in the Review pane.
7. **[#52042](https://github.com/anomalyco/opencode/issues/52042): A provider image rejection bricks the session with a generic HTTP 400.** There is no recovery path, because the image is replayed on every request.
8. **[#58354](https://github.com/anomalyco/opencode/issues/58354): Shell output containing NUL bytes bricks the session.** It is a related "poisoned history" failure, reproduced against the Venice provider.
9. **[#60839](https://github.com/anomalyco/opencode/issues/60839): The TUI returns to the start screen after sleep/wake.** 11 👍. The session keeps running but looks lost.
10. **[#72060](https://github.com/anomalyco/opencode/issues/72060): WSL connection fails after upgrading.** Opened and closed today, with 7 comments. It is likely linked to the v2.6 migration.

## 4. Key PR Progress

1. **[#72227](https://github.com/anomalyco/opencode/pull/72227): Bump Rune pin to `5872eb68e7`.** It supersedes [#72224](https://github.com/anomalyco/opencode/pull/72224) (`65fa7a7ab1`, highlights 0.7.0, inline bracket math). Together they would close #61297, #61627 and #67741.
2. **[#72214](https://github.com/anomalyco/opencode/pull/72214): Show the command and resources in the automation permission prompt.** It fixes a regression from #71526. Closed.
3. **[#72221](https://github.com/anomalyco/opencode/pull/72221): Revert #72172, the sidecar newer-version retention.** The rule is "last server wins", so the sidecar must match the bundled version exactly. Closed.
4. **[#69004](https://github.com/anomalyco/opencode/pull/69004): Start persistent PTY login shells with `-l`.** It fixes #66973.
5. **[#71889](https://github.com/anomalyco/opencode/pull/71889): Stop stranded pending rows from showing "Working".** It fixes a false busy state in core, server and UI.
6. **[#72218](https://github.com/anomalyco/opencode/pull/72218): Put "Open folder" at the top of the location picker.** It helps users coming from the Electron app.
7. **[#72177](https://github.com/anomalyco/opencode/pull/72177): Honor a moved repository URL for push watches.** It fixes #72175 after a GitHub transfer.
8. **[#72195](https://github.com/anomalyco/opencode/pull/72195): TUI toggle aliases for terminal, sidebar and diff.** It matches the GUI keybinds.
9. **[#66366](https://github.com/anomalyco/opencode/pull/66366): Configurable stream delta batch interval** (`experimental.stream_delta_interval_ms`).
10. **[#69799](https://github.com/anomalyco/opencode/pull/69799)** and **[#62169](https://github.com/anomalyco/opencode/pull/62169): `/btw` side chats and threads** behind a feature flag. They relate to issue [#60890](https://github.com/anomalyco/opencode/issues/60890).

Also notable: [#72076](https://github.com/anomalyco/opencode/pull/72076) restores experimental MCP Apps on Rune, [#72184](https://github.com/anomalyco/opencode/pull/72184) adds a "search recently closed tabs" shortcut, and [#71979](https://github.com/anomalyco/opencode/pull/71979) fixes quadratic truncation of browser results.

## 5. Feature Request Trends
- **Navigation and session organization:** a persistent sidebar, project grouping, session tags ([#50585](https://github.com/anomalyco/opencode/issues/50585)) and a home page.
- **Desktop and web layout:** resizable content width ([#53382](https://github.com/anomalyco/opencode/issues/53382)), message timestamps ([#62857](https://github.com/anomalyco/opencode/issues/62857)), and theme `--markdown-*` colors ([#61221](https://github.com/anomalyco/opencode/issues/61221)).
- **Agent orchestration:** foreground subagents, a docked `/btw` side chat, and ACP client mode ([#66354](https://github.com/anomalyco/opencode/issues/66354)).
- **Ecosystem standards:** Agent Plugins ([#40993](https://github.com/anomalyco/opencode/issues/40993), closed).
- **Tool timeouts and search:** Code Mode and plugin tool timeouts ([#54220](https://github.com/anomalyco/opencode/issues/54220)) and documented keyless websearch ([#54311](https://github.com/anomalyco/opencode/issues/54311)).

## 6. Developer Pain Points
- **v2 and Rune migration regressions:** a missing home page, WSL failures, the desktop sidecar version policy, and stale file previews.
- **Free tier and quota confusion:** the 480-comment megathread.
- **Sessions bricked by bad payloads:** rejected images and NUL bytes produce opaque 400 errors with no recovery.
- **State and UI trust:** a false "Working" state, stuck background shell jobs ([#56804](https://github.com/anomalyco/opencode/issues/56804)), and the TUI losing its session after sleep.
- **Terminal and CLI quirks:** ALSA errors corrupting the TUI ([#41763](https://github.com/anomalyco/opencode/issues/41763)) and `opencode run` hanging on an open stdin pipe ([#65887](https://github.com/anomalyco/opencode/issues/65887)).
- **Provider and model correctness:** v2 sometimes falls back to `opencode/big-pickle` ([#66110](https://github.com/anomalyco/opencode/issues/66110)). Plan-to-Build mode switches break because system updates are downgraded to user messages ([#67512](https://github.com/anomalyco/opencode/issues/67512)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*