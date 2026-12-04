# AI CLI Tools Community Digest 2026-12-04

> Generated: 2026-12-04 15:37 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# Cross-Tool Comparison Report — AI CLI Ecosystem, 2026-12-04

*Scope note: only two tools (Claude Code and OpenCode) were included in today's digests. Comparisons cover these two only, and the data has limits that I flag below.*

## 1. Ecosystem Overview

The AI CLI landscape has moved from "can the agent code" to "can it be governed, extended and resumed reliably." Claude Code's news is enterprise control: admin-managed hooks, a managed status line, and base-URL support for Bedrock and other cloud providers. OpenCode's work centers on runtime durability, with suspend/resume for Code Mode scripts and a Rust TUI rewrite (cli-rs). Both communities report reliability problems on Windows and in their IDE or desktop clients. Both also report friction around quotas and usage limits.

## 2. Activity Comparison

| Metric | Claude Code | OpenCode |
|---|---|---|
| Release today | v2.1.336 (enterprise hooks/status line, cloud base URLs; notes truncated) | None in 24h (v2.4.4 is current; GitHub "Latest" flag still on v1.19.6) |
| Issues listed | 10 hot issues; many are old issues touched or bulk-closed | 10 hot issues, mostly active v2 bugs |
| PRs listed | 1 updated in 24h (#80195, automated account, low credibility) | 10+ notable PRs, including a stacked Code Mode series and a cli-rs TUI series |
| Largest thread | #91870 Mods, 288 comments | #59387 Free-tier megathread, 437 comments |
| Top-voted item | #87647 auto-close policy, 👍159 | #43039 no-password `serve` flag, 👍43 |

Caveat: Claude Code's issue counts mostly reflect triage and bulk-closing, per its own digest. They are not new reports. Its low PR count reflects the public repo's workflow, where most development is not visible as PRs. It does not show low activity.

## 3. Shared Feature Directions

- **Session continuity and resume:** Claude Code users want cross-machine resume (#31992) and archived sessions in the sidebar (#102116). OpenCode is building durable resume for Code Mode (#68172, #68168) and has bugs where sessions resume unexpectedly (#67342, #54180).
- **Permissions and sandbox correctness:** Claude Code has the `excludedCommands` sandbox regression (#95455). OpenCode has the unenforced `.env` ask policy (#67938) and Plan mode letting shell commands through (#67886).
- **MCP and tool-registry reliability:** Claude Code reports worktree sessions that don't load user MCP servers (#47733) and a server broken by the stateless-spec rollout (#81965). OpenCode reports servers that don't restart after transport errors (#53226) and tools missing after `mcp.add` (#51089).
- **Extensibility:** Claude Code's Mods, hooks and plugins (#91870) and OpenCode's Code Mode scripting both aim to let users extend agent behavior.
- **Windows stability:** Claude Code Desktop lags (#26302) and loses Remote Control (#100114). OpenCode flashes console windows (#52266) and wrote about 130GB to disk (#67112).
- **Usage and quota transparency:** Claude Code reports unexpected "limit reached" messages (#61828). OpenCode reports free-tier limits that never reset (#59387).

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenCode |
|---|---|---|
| Focus | Enterprise governance, IDE and Desktop integration, hooks and plugins | Runtime durability, TUI quality, desktop and web layout |
| Target users | Enterprise and Max-plan users, VS Code users | Open-source and free-tier users, self-hosters (`serve`), power users |
| Technical approach | Managed by admin console; cloud-provider base URLs | Stacked PRs for suspend/resume, blob store for attachments, Rust TUI |
| Distribution | Closed development, with issue triage by policy | Open PR workflow with visible contributors and stacked changes |
| Friction | Auto-closed bug reports, VS Code regressions | Free-tier confusion, v2 migration gaps |

## 5. Community Momentum & Maturity

- **Claude Code:** The community is large and engaged, with threads of 288, 165 and 62 comments. Its most-voted item is a complaint about issue auto-closing (#87647, 👍159), which signals tension over triage. Release cadence is high (v2.1.336), and the product reads as mature, with the work moving toward enterprise features. The long-running VS Code regressions suggest the maintainers are stretched across surfaces.
- **OpenCode:** It has the more visible development. Many stacked PRs, a large TUI series and fast fixes show an active contributor base. The v1-to-v2 transition is still rough (migration gaps, resume bugs, a stale "Latest" flag), so it is in a rapid-iteration phase and less settled. The free-tier megathread has 437 comments, so demand is high and so is cost-related friction.

## 6. Trend Signals

1. **Durable, resumable agents are becoming a baseline requirement.** Both tools invest in it, and the bugs they report show it is hard to do correctly. Developers should test restart behavior before adopting either tool for long-running work.
2. **Enterprise control is a competitive axis.** Managed hooks, managed status lines and cloud base URLs show that governance is moving into the product. Teams with compliance needs should evaluate these features first.
3. **Permission and sandbox semantics are a common weak point.** Both tools had policy-enforcement gaps today. Verify that deny and ask rules really apply before relying on them.
4. **Extensibility is converging on scripting and hooks.** Mods, hooks and Code Mode all point the same way. Expect extension ecosystems to matter more than the core agent loop.
5. **Support and triage policy affects trust.** Bulk auto-closing of bug reports drew the strongest reaction in the Claude Code community. Open and visible PR workflows, as in OpenCode, are a differentiator for teams that want to follow fixes.
6. **Cost and quota clarity drive complaints.** Both communities raise usage-limit issues. Expect demand for clearer, more predictable metering.

*Limits: this report covers two tools and one day of data. Claude Code's release notes were truncated, and many of its issue counts reflect triage activity. Treat the momentum judgments as directional.*

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (data as of 2026-12-04)

**Data caveat:** every PR in the data shows `Comments: undefined`, so I can't rank PRs by comment count. The PR order below follows the sort order of the supplied list. I used each PR's linked issues, its recent updates and its theme as signals of attention. All 20 listed PRs are still **OPEN**. None is merged or marked draft.

## 1. Top Skills Ranking

| # | PR | Skill | What it does and why it matters | Status |
|---|----|-------|-------------------------------|--------|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) | `mcp-builder` | Fixes the `mcp>=2` rename of `streamablehttp_client` to `streamable_http_client`. Custom headers now go through `create_mcp_http_client`. Closes #1668. | Open |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) | `skill-creator` | Isolates trigger evals and handles Windows and runtime failures. It targets false misses, `select()` failing on Windows pipes, and runtime errors that were scored as non-triggers. It is closely tied to Issues [#556](https://github.com/anthropics/skills/issues/556) and [#1352](https://github.com/anthropics/skills/issues/1352). | Open |
| 3 | [#1980](https://github.com/anthropics/skills/pull/1980) | `webapp-testing` | Removes `shell=True` from `with_server.py` to close a CWE-78 command-injection risk. | Open |
| 4 | [#1792](https://github.com/anthropics/skills/pull/1792) | `docx` | `accept_changes.py` now reports a LibreOffice timeout as an error. It also checks that no revision marks remain before claiming success. | Open |
| 5 | [#2019](https://github.com/anthropics/skills/pull/2019) | `xlsx` | `external_links_at_risk` now resolves worksheet-scoped defined names and aliases, which removes false negatives. Closes #2013. | Open |
| 6 | [#1997](https://github.com/anthropics/skills/pull/1997) | `skill-creator` | Parses YAML frontmatter with a real parser instead of manual quote stripping, so eval and optimization commands see the metadata as written. | Open |
| 7 | [#525](https://github.com/anthropics/skills/pull/525) | `pyxel` (new) | Skill for retro game development in Python. It covers headless input-driven runs and frame inspection. It has been open since March. | Open |
| 8 | [#1245](https://github.com/anthropics/skills/pull/1245) | `notion-spec-to-implementation` and `quantitative-resume-auditor` (new) | Turns specs into Notion tasks that Claude Code can implement, with acceptance criteria and progress tracking. | Open |

**Discussion highlights:** Attention is on fixing existing official skills (skill-creator, docx, xlsx, webapp-testing, mcp-builder) rather than adding new ones. Security hardening (#1980) and cross-platform reliability (#1298) are the clearest themes.

## 2. Community Demand Trends

Issue comment counts are real, so these are ranked by them.

- **Reliable skill triggering and evaluation tooling:**
  - [#556](https://github.com/anthropics/skills/issues/556) (13 comments) reports a 0% trigger rate in `run_eval.py`.
  - [#1352](https://github.com/anthropics/skills/issues/1352) reports that parallel workers cross-match skill UUIDs, giving false-negative trigger rates.
  - [#2064](https://github.com/anthropics/skills/issues/2064) says `theme-factory` descriptions say what the skill does but not when to use it.
  - Together these show that skill discoverability and measurement is the top pain point.
- **Security and trust:**
  - [#492](https://github.com/anthropics/skills/issues/492) (46 comments, the most discussed issue) reports community skills distributed under the `anthropic/` namespace, which enables trust-boundary abuse.
  - PR #1980 is the code-level counterpart.
- **Sharing and distribution:**
  - [#228](https://github.com/anthropics/skills/issues/228) (17 comments) asks for org-wide skill sharing in Claude.ai.
  - [#189](https://github.com/anthropics/skills/issues/189) reports duplicate skills from the `document-skills` and `example-skills` plugins.
- **Context and token efficiency:**
  - [#1487](https://github.com/anthropics/skills/issues/1487) says the `claude-api` skill injects about 156k tokens in one call.
  - [#202](https://github.com/anthropics/skills/issues/202) (closed) asked for skill-creator to follow best practice.
- **New skill proposals:**
  - [#1329](https://github.com/anthropics/skills/issues/1329) proposes compact-memory (symbolic agent state).
  - [#1385](https://github.com/anthropics/skills/issues/1385) proposes a reasoning quality-gate pipeline.
  - [#412](https://github.com/anthropics/skills/issues/412) proposed agent-governance and is closed.
  - These fit agent memory, quality assurance and governance.
- **Document-skill correctness:** [#2018](https://github.com/anthropics/skills/issues/2018) (`docx` merge_runs writes invalid XML) and [#1868](https://github.com/anthropics/skills/issues/1868) (slack-gif-creator gradient off by one).
- **Off-topic:** [#1143](https://github.com/anthropics/skills/issues/1143) (account email change, 21 👍) and [#62](https://github.com/anthropics/skills/issues/62) (disappeared skills) are Claude.ai product issues, not skill issues.

## 3. High-Potential Pending Skills

These are small, scoped fixes linked to confirmed issues. They are the most likely to land first.

- [#1298](https://github.com/anthropics/skills/pull/1298) (skill-creator trigger-eval isolation) addresses the two most active eval bugs, #556 and #1352.
- [#1980](https://github.com/anthropics/skills/pull/1980) (webapp-testing `shell=True` removal) is a security fix that is easy to review.
- [#1742](https://github.com/anthropics/skills/pull/1742) (mcp-builder `mcp>=2`) fixes a breaking SDK change.
- [#2019](https://github.com/anthropics/skills/pull/2019) (xlsx defined names) and [#1792](https://github.com/anthropics/skills/pull/1792) (docx timeout) are small correctness fixes. [#1734](https://github.com/anthropics/skills/pull/1734) (orphaned docx comments) is similar but has no description.
- [#1997](https://github.com/anthropics/skills/pull/1997) (YAML frontmatter) and [#1681](https://github.com/anthropics/skills/pull/1681) (`package_skill.py` direct execution) are skill-creator fixes. [#1681](https://github.com/anthropics/skills/pull/1681) has been open since August with an update on 2026-11-19.
- A batch of one-line fixes by gerardrecinto, [#1975](https://github.com/anthropics/skills/pull/1975), [#1976](https://github.com/anthropics/skills/pull/1976) and [#1977](https://github.com/anthropics/skills/pull/1977), each closes a specific issue.
- [#1950](https://github.com/anthropics/skills/pull/1950) updates the claude-api `pause_turn` guidance for Python SDK 1.1.0.
- [#2108](https://github.com/anthropics/skills/pull/2108) clarifies the status of the document skills in the README.

**New-skill PRs are less likely to land soon.** Examples are [#525](https://github.com/anthropics/skills/pull/525), [#514](https://github.com/anthropics/skills/pull/514), [#1703](https://github.com/anthropics/skills/pull/1703), [#1615](https://github.com/anthropics/skills/pull/1615) and [#1771](https://github.com/anthropics/skills/pull/1771). Several have sat open for months, and some have had no update since early in their life. #1771 is a third-party blockchain-anchoring service, so it needs extra scrutiny.

## 4. Skills Ecosystem Insight

The community's demand is concentrated on making the existing official skills trustworthy and measurable (reliable triggering and evals, security hardening, cross-platform correctness, and clear provenance) rather than on new skills.

---

# Claude Code Community Digest — 2026-12-04

## 1. Today's Highlights

Claude Code **v2.1.336** shipped with enterprise-focused changes. Organization-managed hooks and a status line from the Enterprise Admin Console are now applied, and there is new base-URL support for cloud providers such as Amazon Bedrock. The community is most active on the "Mods" extensibility thread (#91870, 288 comments) and on the policy that auto-closes issues (#87647). VS Code extension and Windows Desktop regressions are still the most commented bug areas.

## 2. Releases

**[v2.1.336](https://github.com/anthropics/claude-code/releases)**. The release notes in the data were truncated, so this covers only the visible items.
- Hooks and a status line configured in the Enterprise Admin Console are now applied to Claude Code. This includes hooks already saved in the console.
- Base URL configuration is now supported for Amazon Bedrock, Mantle and Google Cloud's Agent Platform. The list was cut off after "M…".

## 3. Hot Issues

1. **[#91870](https://github.com/anthropics/claude-code/issues/91870) — Mods: make Claude 10x more extensible** (288 comments, 👍132). This is the largest thread by far. It covers hooks and plugins, and the maintainers are posting regular community updates. The Oct 1 update says Mods are now live, and feedback is still being worked through.
2. **[#69044](https://github.com/anthropics/claude-code/issues/69044) — Months of documented recurring errors** (165 comments). A daily user's structured, German-language log of model failures. Its high comment count suggests many others see the same patterns.
3. **[#87647](https://github.com/anthropics/claude-code/issues/87647) — 6k+ "has repro" issues auto-closed** (30 comments, 👍159). Since 2026-11-26, issues labeled `has repro`, `reproduced`, `data-loss` or `high-priority` are exempt. Other issues need at least 10 👍 or a comment every 14 days. This matters for how bug reports are triaged.
4. **[#26302](https://github.com/anthropics/claude-code/issues/26302) — Claude Desktop severe UI lag on Windows** (62 comments, 👍49). A performance regression after an update.
5. **[#8660](https://github.com/anthropics/claude-code/issues/8660) — VS Code edit preview/diff not showing** (56 comments, 👍95, closed). Reported in 2025 and still being updated in 2026. Related closed VS Code diff issues: [#8451](https://github.com/anthropics/claude-code/issues/8451), [#8509](https://github.com/anthropics/claude-code/issues/8509), [#16297](https://github.com/anthropics/claude-code/issues/16297).
6. **[#25128](https://github.com/anthropics/claude-code/issues/25128) — Drag and drop broken in the VS Code chat panel** (42 comments, 👍63). It works in the CLI. It is a regression that has stayed open for months.
7. **[#101369](https://github.com/anthropics/claude-code/issues/101369) — Projects upgrade wiped classic projects** (20 comments, 👍17). Users report there is no opt-out and no way back.
8. **[#100114](https://github.com/anthropics/claude-code/issues/100114) — Windows Desktop: Remote Control not restored after relaunch** (21 comments). Sessions end up archived on mobile. Related: [#92276](https://github.com/anthropics/claude-code/issues/92276), where scheduled-task sessions never auto-enable Remote Control.
9. **[#63751](https://github.com/anthropics/claude-code/issues/63751) — Cyber-safeguard false positives contaminate the whole session** (19 comments). A single hit on legitimate hardening work affects the rest of the session.
10. **[#95455](https://github.com/anthropics/claude-code/issues/95455) — `excludedCommands` "every part must match" drops single commands with pre-subcommand flags** (15 comments). `git -C`, `-c` and `--git-dir` are affected. It is a sandbox regression introduced in 2.1.277.

## 4. Key PR Progress

Only one PR was updated in the last 24 hours:
- **[#80195](https://github.com/anthropics/claude-code/pull/80195)** — "fix: Instantly hitting usage limits with Max subscription". It was opened by an automated "EMP_Agent" account. It claims a verified fix but gives no concrete code details. Treat it with caution. Its relation to the real usage-limit complaints (e.g. [#61828](https://github.com/anthropics/claude-code/issues/61828)) is unclear.

There are no other notable PRs in this window, so the list is not padded to 10.

## 5. Feature Request Trends

- **Extensibility:** Mods, hooks and plugins ([#91870](https://github.com/anthropics/claude-code/issues/91870)).
- **Session continuity:** cross-machine session resume ([#31992](https://github.com/anthropics/claude-code/issues/31992)). Users also want archived sessions visible in the Desktop sidebar ([#102116](https://github.com/anthropics/claude-code/issues/102116)).
- **VS Code workflow:** queued messages instead of interrupting the current task ([#30677](https://github.com/anthropics/claude-code/issues/30677)).
- **Channels and MCP:** messages that wake idle sessions ([#44380](https://github.com/anthropics/claude-code/issues/44380)).

## 6. Developer Pain Points

- **VS Code extension reliability:** this is the largest cluster. Reports cover missing diffs, ignored permissions and `CLAUDE_CONFIG_DIR`, broken MCP servers, @-mentions, fork conversation, and drag and drop. Most were closed in this window (their `Updated` timestamps show activity), though the underlying frustration is long-running.
- **Windows Desktop:** UI lag and Remote Control regressions.
- **Issue triage:** many users are unhappy that bug reports are auto-closed.
- **Model and safety behavior:** false-positive safeguards, plus the recurring-errors feedback.
- **MCP and permissions:** worktree sessions don't load user-level MCP servers ([#47733](https://github.com/anthropics/claude-code/issues/47733)). The MCP stateless-spec rollout broke a server ([#81965](https://github.com/anthropics/claude-code/issues/81965)). Sandbox command exclusions are also affected.
- **Usage limits:** unexpected "limit reached" messages ([#61828](https://github.com/anthropics/claude-code/issues/61828)).

*Note: many items above are old issues that were touched or bulk-closed on 2026-12-04, so the "updated" counts probably reflect triage activity rather than new reports.*

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-04

## 1. Today's Highlights
No new releases landed in the last 24h. Activity centered on the **Code Mode durability stack** (suspend/resume across restarts), a large **cli-rs TUI polish** series, and recurring **free-tier/Zen** complaints. v2 session-lifecycle bugs (restart-resume, migration gaps, declined-call semantics) are the dominant technical theme in Issues.

## 2. Releases
None in the last 24h. (Note: PR [#67910](https://github.com/anomalyco/opencode/pull/67910) notes GitHub's "Latest" flag still sits on v1.19.6 while v2.4.4 is current.)

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) Free tier issues megathread** (437 comments, 32 👍). The canonical place for "Free usage exceeded" and reset failures. It is by far the most active thread, which shows the scale of free-tier friction. Related: [#58781](https://github.com/anomalyco/opencode/issues/58781) (closed, Desktop 1.19.4).
2. **[#67112](https://github.com/anomalyco/opencode/issues/67112) ~130GB of files written to disk** (v2.4.2, Windows, severity:high). It has no repro steps yet and is a serious data and disk-safety concern. 12 comments.
3. **[#52266](https://github.com/anomalyco/opencode/issues/52266) Windows console windows flash (git.exe ~1/sec)**. A re-report of #22414 and #31629. The cause is a missing `CREATE_NO_WINDOW`, so it's a long-standing, easily fixed annoyance.
4. **[#67342](https://github.com/anomalyco/opencode/issues/67342) Dormant subagent resumed 23h43m after its last message**. The root cause was traced to `resumeSuspendedSessions()` at boot. Related: [#54180](https://github.com/anomalyco/opencode/issues/54180) (a declined tool call is recorded as shutdown, so the turn resumes after restart).
5. **[#50130](https://github.com/anomalyco/opencode/issues/50130) V1 sessions created after the v1→v2 migration are never imported**. The migration key is `completed`, so later V1 sessions are orphaned. Reproduced.
6. **[#43039](https://github.com/anomalyco/opencode/issues/43039) Add a no-password flag for `opencode2 serve`** (43 👍). It has the most upvotes among the feature requests, from users who want the V1 behavior of no auth by default.
7. **[#67938](https://github.com/anomalyco/opencode/issues/67938) `*.env` read "ask" policy not enforced in 2.4.3**. The docs promise a prompt, but reads happen silently. It's a permissions and security gap (closed).
8. **[#59339](https://github.com/anomalyco/opencode/issues/59339) v2 `doom_loop` is in the schema but never asserted**. Repeated tool-call loops can run indefinitely. The reporter has a fix ready and wants to align on the approach first.
9. **[#56862](https://github.com/anomalyco/opencode/issues/56862) Subagents fail on context compaction** when they read large files (~100–400KB), even though the context limit is known.
10. **[#63743](https://github.com/anomalyco/opencode/issues/63743) `opencode upgrade` via npm uses `--force` and pulls ~2GB of platform optionalDependencies**. The upgrade path is wasteful.

## 4. Key PR Progress

1. **[#68172](https://github.com/anomalyco/opencode/pull/68172)** Resume a suspended Code Mode script after a restart. It is the base of the stack.
2. **[#68168](https://github.com/anomalyco/opencode/pull/68168)** Suspend running Code Mode scripts on a planned handoff.
3. **[#68170](https://github.com/anomalyco/opencode/pull/68170)** Stop shells left by scripts that can't resume. Stacked on #68172; part of #66478.
4. **[#68313](https://github.com/anomalyco/opencode/pull/68313)** Retry only GET/HEAD fetches across a Code Mode resume. Bumps psychoscript to 0.11.0 for per-call idempotency.
5. **[#67909](https://github.com/anomalyco/opencode/pull/67909)** Store pasted attachments in the blob store and give the agent a file path.
6. **[#68315](https://github.com/anomalyco/opencode/pull/68315)** Filter the blob list by MIME type, to support a media gallery with Image/Video/Audio tabs.
7. **[#67886](https://github.com/anomalyco/opencode/pull/67886)** Ask before shell commands in Plan mode. The Plan agent denied edits but had no rule for shell. Closes #67750 and #53955.
8. **[#66784](https://github.com/anomalyco/opencode/pull/66784)** Configurable close-to-tray on desktop. Closes #58035.
9. **[#67531](https://github.com/anomalyco/opencode/pull/67531)** Scope prompt history to the session, behind an experiment. Closes #52154.
10. **cli-rs TUI series by simonklee**: [#68254](https://github.com/anomalyco/opencode/pull/68254) (sticky group header), [#68255](https://github.com/anomalyco/opencode/pull/68255) (collapse from palette), [#68306](https://github.com/anomalyco/opencode/pull/68306) (model facts on the highlighted row only), [#68305](https://github.com/anomalyco/opencode/pull/68305) (prompt box balance) and [#68316](https://github.com/anomalyco/opencode/pull/68316) (fix CI flakes by holding keys typed as a dialog opens).

Also noted: [#68308](https://github.com/anomalyco/opencode/pull/68308) (inbox retry race fix, closes #61381) and [#58782](https://github.com/anomalyco/opencode/pull/58782) (Claude Agent provider, closed).

## 5. Feature Request Trends
- **Desktop/Web layout control:** group sidebar sessions by project ([#55446](https://github.com/anomalyco/opencode/issues/55446)), resizable content width ([#53382](https://github.com/anomalyco/opencode/issues/53382)), and per-subdirectory multi-repo change tracking ([#45498](https://github.com/anomalyco/opencode/issues/45498)).
- **Server and auth flexibility:** a no-auth flag for `serve` ([#43039](https://github.com/anomalyco/opencode/issues/43039)).
- **Agent safety and loop control:** `doom_loop` enforcement ([#59339](https://github.com/anomalyco/opencode/issues/59339)) and clearer external-directory prompts ([#67371](https://github.com/anomalyco/opencode/issues/67371)).
- **Input and attachments:** Office file drag-and-drop ([#27689](https://github.com/anomalyco/opencode/issues/27689)) and multi-line paste preview ([#14670](https://github.com/anomalyco/opencode/issues/14670)).
- **Notification polish:** skip the permission sound when auto-approve is on ([#48579](https://github.com/anomalyco/opencode/issues/48579)).

## 6. Developer Pain Points
- **Free-tier and quota confusion:** "Free usage exceeded" errors that never reset ([#59387](https://github.com/anomalyco/opencode/issues/59387)).
- **v2 session lifecycle fragility:** unexpected resumes after a restart ([#67342](https://github.com/anomalyco/opencode/issues/67342), [#54180](https://github.com/anomalyco/opencode/issues/54180)), unimported sessions ([#50130](https://github.com/anomalyco/opencode/issues/50130)), and subagent continuation failures ([#59293](https://github.com/anomalyco/opencode/issues/59293)).
- **Windows rough edges:** console flashing ([#52266](https://github.com/anomalyco/opencode/issues/52266)) and the runaway disk writes in #67112.
- **Desktop and TUI input glitches:** Home/End breaking after submit ([#56890](https://github.com/anomalyco/opencode/issues/56890)), a delayed prompt restore on Stop ([#67809](https://github.com/anomalyco/opencode/issues/67809)), a false "Copied to clipboard" toast ([#59664](https://github.com/anomalyco/opencode/issues/59664)), and the context meter showing 0 after compaction ([#56605](https://github.com/anomalyco/opencode/issues/56605)).
- **MCP and tool-registry races:** local servers not restarting after a transport error ([#53226](https://github.com/anomalyco/opencode/issues/53226)) and tools missing right after `mcp.add` ([#51089](https://github.com/anomalyco/opencode/issues/51089)).
- **Permission-policy gaps:** the `.env` ask policy not enforced ([#67938](https://github.com/anomalyco/opencode/issues/67938)) and Plan mode letting shell commands through (fix in #67886).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*