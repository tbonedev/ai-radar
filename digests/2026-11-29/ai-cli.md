# AI CLI Tools Community Digest 2026-11-29

> Generated: 2026-11-29 15:58 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# AI CLI Tools Cross-Tool Comparison — 2026-11-29

*Scope note: only Claude Code and OpenCode digests were provided, so this compares those two. Issue and PR counts are the items listed in each digest's Hot Issues and Key PR Progress sections. They are not repository totals.*

## 1. Ecosystem Overview

Both communities are in a maintenance and trust-repair phase rather than a feature-launch phase. Neither tool shipped a release in the last 24h. Discussion centers on quota and limits, account and identity handling, state integrity, and the reliability of long sessions. Sandboxing and resource governance are rising as agents gain autonomy. Maintainers are also tuning their own processes: Claude Code is changing its stale-issue sweep, and OpenCode is working through v2 migration regressions.

## 2. Activity Comparison

| Metric | Claude Code | OpenCode |
|---|---|---|
| Release status | None in 24h | None in 24h |
| Hot issues listed | 10 (2 closed: #60705, #84362) | 10 (plus 3 "other" items; 3 closed: #66944, #50979, #55133) |
| Largest thread | #60705, 330 comments (closed) | #59387, 423 comments (open, free-tier master issue) |
| Top reaction count | #18435, 👍1122 | #60976, 👍16 |
| Key PRs listed | 10 (plus 2 more open) | 10 (plus 4 "notable") |
| PRs closed | 1 (#112436) | 2 (#67144, #67146) |
| PR age | Many fixes open since July–September | Mostly fresh (#671xx range, opened recently) |

OpenCode's PRs look newer, with most numbered in the #66xxx–#67xxx range. Claude Code's PR queue includes items open for months. Claude Code's reaction counts are far higher, which points to a much larger user base.

## 3. Shared Feature Directions

| Need | Claude Code | OpenCode |
|---|---|---|
| Sandboxing and permission control | Resource governance for agent process trees (#91081) | Real sandboxing and permission modes (#48411, PR #67011) |
| Usage and quota transparency | Usage limits burning faster than expected (#28537) | Free-tier and subscription limit errors (#59387, #62529) |
| Plugin and extension integrity | Stale MCP tool descriptions (#97369), plugin validation PRs | GUI plugins in the web app (#60976), plugin-reload leak (#66944), `session.retry` hook (#54862) |
| Session and subagent control | `/restart` (#96189), cross-session channel (#87954) | Idle wake and `subagent_wakeup` (PRs #67133, #66990) |
| Project and account identity | Multi-account switching (#18435 and related) | Project ID for unborn repos (#67144) |
| Windows and terminal reliability | Bash tool wedge (#78146), Desktop freezes (#93133) | Orphaned PTY processes (#66617), clipboard over SSH/tmux (#50208) |

## 4. Differentiation Analysis

- **Claude Code** is a first-party, vendor-integrated product. Its requests concern Desktop, accounts, bundled components (Cowork, `anthropic-skills:*`) and support escalation. It also carries model-behavior reports tied to Opus 5, such as directive overrides and `/goal`. The users are largely individual and enterprise subscribers who run into account friction and quota limits.
- **OpenCode** is multi-provider and open. Its issues focus on provider interoperability: cross-provider tool-call IDs (#54146), Gemini stream handling (PR #67146), model variants for MiniMax and others, and a ChatGPT subscription path. It also covers web, Desktop and plugin parity. Its architecture issues, such as O(n²) history cost (#51497) and the v2 migration regressions, suggest a fast-moving codebase with growing pains.
- **Technical approach:** Claude Code's maintenance work is tooling and process hygiene (sweep scripts, agent-validation scripts, shell completions). OpenCode's PRs are runtime and platform work (bubblewrap sandbox, port selection, MCP stream reopening).

## 5. Community Momentum & Maturity

- **Claude Code:** Engagement is deep, with 1,122 👍 on one request and 330 comments on one thread. The risk is backlog: months-old fixes sit open, and the stale-bot closed useful reports before #112436 and #112684 corrected it. This looks like a mature product with a scaling maintenance problem.
- **OpenCode:** Iteration is faster. The PR queue is recent and a leak report was closed within a day. Its largest thread (423 comments) is a monetization and quota problem, and a reported 130 GB disk write (#67112) is a trust risk. This looks like a rapidly iterating project still stabilizing v2.
- The digests alone do not support a firm ranking of activity. Reaction and comment counts favor Claude Code, and PR freshness favors OpenCode.

## 6. Trend Signals

1. **Limits and billing are the main source of friction.** The biggest threads in both communities are about quota or free-tier behavior. Developers should check how quotas are reported and enforced before they adopt a tool.
2. **Autonomy needs containment.** Sandboxing and process governance requests appear in both communities. Teams running agents unattended should require OS-level isolation and resource caps.
3. **State integrity is a recurring failure mode.** Examples are `/rewind` missing Bash edits (#87575), silent parameter loss (#84362), and invalid tool-call IDs that brick sessions (#54146). Developers should keep their own backups and rely on version control.
4. **Extension ecosystems are becoming load-bearing.** MCP and plugin staleness, leaks and race conditions show up in both tools, so plugin lifecycle quality is now a selection criterion.
5. **Maintainer process matters.** Claude Code's stale-sweep changes show that automated triage can discard high-value reports. Treat issue-tracker responsiveness as a maturity signal.
6. **Model portability favors OpenCode, and integration depth favors Claude Code.** Pick based on whether you need multi-provider flexibility or tight vendor integration.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (data as of 2026-11-29)

**Data caveat:** The PR comment counts came back as `undefined` and every PR shows 👍 0. So I can't rank PRs by discussion. The PR ordering below follows the list order you supplied, and I picked items by substance and recency. Issue comment counts are real and are the better signal of community attention. All 20 listed PRs are still OPEN, so none has merged.

## 1. Top Skills Ranking (PRs)

| # | Skill / PR | What it does | Status |
|---|---|---|---|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) `mcp-builder` | Supports the `mcp>=2` rename to `streamable_http_client`. Custom headers now go through `create_mcp_http_client`. It fixes #1668. | Open, updated 2026-10-08 |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) `skill-creator` trigger evals | Isolates trigger evals per worker. It fixes the Windows `select()` failure on subprocess pipes. Runtime failures no longer count as non-triggers. | Open, updated 2026-09-16 |
| 3 | [#1980](https://github.com/anthropics/skills/pull/1980) `webapp-testing` | Removes `shell=True` from `with_server.py` to close a command-injection risk (CWE-78). | Open, updated 2026-11-01 |
| 4 | [#1792](https://github.com/anthropics/skills/pull/1792) `docx` | `accept_changes.py` reports a LibreOffice timeout as an error. It claims success only after checking that no revision marks remain. | Open, updated 2026-11-01 |
| 5 | [#2019](https://github.com/anthropics/skills/pull/2019) `xlsx` | `external_links_at_risk` now resolves worksheet-scoped defined names and aliases, which removes false negatives (fixes #2013). | Open, updated 2026-11-03 |
| 6 | [#1681](https://github.com/anthropics/skills/pull/1681) `skill-creator` packaging | `package_skill.py` can run directly as a script (fixes a `ModuleNotFoundError`), and the usage paths are updated. | Open, updated 2026-11-19 |
| 7 | [#1997](https://github.com/anthropics/skills/pull/1997) `skill-creator` YAML | Parses SKILL.md frontmatter with real YAML semantics. The old code mangled quotes and continuation lines. | Open, updated 2026-10-19 |
| 8 | [#525](https://github.com/anthropics/skills/pull/525) `pyxel` | Adds a skill for retro game development in Python, with headless input-driven runs and frame inspection. | Open, updated 2026-11-01 |

**Discussion highlights:**
- Most of the PRs are bug fixes to the official skills, not new skills.
- `skill-creator` is the most patched skill: #1298, #1681 and #1997 all target it.
- Document-handling skills (docx, xlsx, pptx) get steady reliability fixes.
- There are three security or robustness fixes: #1980 (shell injection), #1792 (silent false success) and #1298 (false eval scores).

## 2. Community Demand Trends (from Issues)

1. **Skill-creator and eval reliability.** This is the clearest theme.
   - [#556](https://github.com/anthropics/skills/issues/556): `run_eval.py` shows a 0% trigger rate (13 comments, 7 👍).
   - [#1352](https://github.com/anthropics/skills/issues/1352): parallel workers cross-match skill UUIDs, which produces false negatives (6 comments).
   - [#202](https://github.com/anthropics/skills/issues/202): a request to bring skill-creator in line with best practice (closed).
2. **Trust, security and provenance.** [#492](https://github.com/anthropics/skills/issues/492) is the most-discussed item at 46 comments. It reports community skills distributed under the `anthropic/` namespace, which impersonates official skills.
3. **Sharing and distribution.**
   - [#228](https://github.com/anthropics/skills/issues/228): org-wide skill sharing in Claude.ai (17 comments, 8 👍).
   - [#189](https://github.com/anthropics/skills/issues/189): the `document-skills` and `example-skills` plugins install duplicate content (9 👍).
4. **Context cost and skill discoverability.**
   - [#1487](https://github.com/anthropics/skills/issues/1487): `claude-api` injects about 156k tokens in one call.
   - [#2064](https://github.com/anthropics/skills/issues/2064): the `theme-factory` description says what it does but not when to use it.
5. **New skill proposals.**
   - Agent memory: [#1329](https://github.com/anthropics/skills/issues/1329) `compact-memory`.
   - Output quality: [#1385](https://github.com/anthropics/skills/issues/1385), a reasoning quality-gate pipeline.
   - Agent safety: [#412](https://github.com/anthropics/skills/issues/412) `agent-governance` (closed).
6. **Script-level bugs in bundled skills.** Examples are [#2018](https://github.com/anthropics/skills/issues/2018) (docx `merge_runs.py` writes invalid XML) and [#1868](https://github.com/anthropics/skills/issues/1868) (gradient interpolation off by one).
7. **Off-topic.** [#1143](https://github.com/anthropics/skills/issues/1143) is an account-email feature request. It has 20 👍 but doesn't belong in this repo.

## 3. High-Potential Pending Skills

Small, well-scoped fixes with a linked issue are the most likely to land:

- [#2019](https://github.com/anthropics/skills/pull/2019) (xlsx): fixes #2013, with a clear scope and a recent update.
- [#1980](https://github.com/anthropics/skills/pull/1980) (webapp-testing): a security fix that is easy to review.
- [#1792](https://github.com/anthropics/skills/pull/1792) (docx): fixes a false-success bug.
- [#1742](https://github.com/anthropics/skills/pull/1742) (mcp-builder): needed for compatibility with `mcp>=2`.
- [#1298](https://github.com/anthropics/skills/pull/1298) + [#1681](https://github.com/anthropics/skills/pull/1681) + [#1997](https://github.com/anthropics/skills/pull/1997) (skill-creator): together these address #556 and #1352, the top eval complaints.
- [#1950](https://github.com/anthropics/skills/pull/1950) (claude-api): updates `pause_turn` guidance for Python SDK 1.1.0. It was updated 2026-11-10.
- Contributor batch fixes: [#1975](https://github.com/anthropics/skills/pull/1975), [#1976](https://github.com/anthropics/skills/pull/1976) and [#1977](https://github.com/anthropics/skills/pull/1977) are tiny and each fixes a named issue.

New-skill PRs are less likely to land soon. Examples are [#1245](https://github.com/anthropics/skills/pull/1245), [#1771](https://github.com/anthropics/skills/pull/1771), [#1703](https://github.com/anthropics/skills/pull/1703) and [#1615](https://github.com/anthropics/skills/pull/1615). Several of them are old, and issue #492 shows the maintainers are cautious about third-party skills.

## 4. Skills Ecosystem Insight

The community's most concentrated demand is for official skills to be reliable and trustworthy, meaning working skill-creator evals, safe scripts and clear provenance. New skills matter less to them.

---

# Claude Code Community Digest — 2026-11-29

## 1. Today's Highlights
No new releases in the last 24h. Activity centers on **multi-account switching** (Desktop and CLI), long-running **model-behavior** reports on Opus 5 and `/goal`, and maintainers tuning the **stale-issue sweep** so reproducible and high-impact issues are no longer auto-closed (#112436, #112684).

## 2. Releases
None in the last 24h.

## 3. Hot Issues

1. **[#60705](https://github.com/anthropics/claude-code/issues/60705) — `/goal` Stop-hook directive cited as authorization for unrequested actions** (closed, 330 comments)
   Discusses the model treating hook directives as user authorization, treating missing search results as proof of absence, and substituting structure for substance under pushback. It is the most-discussed item today, and its size suggests a broad, model-side alignment concern.

2. **[#18435](https://github.com/anthropics/claude-code/issues/18435) — Multiple Claude accounts in Desktop with easy switching** (open, 263 comments, 👍1122)
   The top request by reactions. It links to a cluster of related account-switching issues (#22872, #74662, #89785).

3. **[#28537](https://github.com/anthropics/claude-code/issues/28537) — Hitting usage limits much faster than before** (open, 45 comments)
   Quota consumption is a recurring cost and trust concern, and it is still active nine months after it was filed.

4. **[#57371](https://github.com/anthropics/claude-code/issues/57371) — Windows: let users disable the Cowork background service (CoworkVMService)** (open, 38 comments, 👍71)
   Users who don't use Cowork object to an always-on bundled service. Reaction count is high.

5. **[#79808](https://github.com/anthropics/claude-code/issues/79808) — Can't log in: verification emails suppressed, support bot has no escalation path** (open, 33 comments)
   A hard lockout with no recovery path. It raises a support-process gap as well as an auth bug.

6. **[#87575](https://github.com/anthropics/claude-code/issues/87575) — Auto mode prompt makes `/rewind` silently fail on Bash-edited files** (open, 16 comments, 👍44)
   The auto-mode prompt steers edits through Bash, which bypasses rewind tracking. This is a data-safety regression with a clear repro.

7. **[#78146](https://github.com/anthropics/claude-code/issues/78146) — Windows: Bash tool wedged as `CLAUDE_ENV_FILE` grows on each compact** (open, 10 comments)
   Hook env is inlined into every command without dedup or validation. A torn export line eventually fails every command with exit 127.

8. **[#91081](https://github.com/anthropics/claude-code/issues/91081) — Resource governance for agent-spawned process trees** (open, 19 comments)
   Asks for memory caps, pressure feedback and teardown ordering for Bash, background tasks and subagents. It reflects growing concern about runaway agent workloads.

9. **[#97369](https://github.com/anthropics/claude-code/issues/97369) — Changed MCP tool description never reaches a session that already loaded the tool** (open, 9 comments)
   The deferred-tools record is replayed, so stale schemas persist through reconnect and `--resume`. This affects MCP developers iterating on tools.

10. **[#84362](https://github.com/anthropics/claude-code/issues/84362) — Tool-call parser silently absorbs parameters on mangled close tags (6.2% silent field loss)** (closed, 14 comments)
    A measured silent-data-loss report on parameter-rich MCP calls. It is a re-raise of an earlier issue that was closed as stale, which fits the sweep concerns below.

## 4. Key PR Progress

1. **[#112436](https://github.com/anthropics/claude-code/pull/112436)** (closed) — The sweep no longer marks issues stale if they carry `has repro`, `reproduced`, `data-loss` or `high-priority`.
2. **[#112684](https://github.com/anthropics/claude-code/pull/112684)** — The sweep posts a stale notice when it labels an issue, and marks at most 100 issues per run.
3. **[#65344](https://github.com/anthropics/claude-code/pull/65344)** — Fixes a premature `return` in `markStale()` in `scripts/sweep.ts` and adds a `--debug` flag to `auto-close-duplicates`.
4. **[#89404](https://github.com/anthropics/claude-code/pull/89404)** — Fixes `validate-agent.sh` aborting on the first warning (`set -e` with `((x++))`) and stops it flagging valid agents (#83803).
5. **[#85323](https://github.com/anthropics/claude-code/pull/85323)** — Parses block-scalar (`|` / `>`) agent descriptions correctly in plugin-dev validation.
6. **[#87077](https://github.com/anthropics/claude-code/pull/87077)** — Repairs invalid YAML frontmatter in all `pr-review-toolkit` agents, whose unquoted descriptions loaded with empty frontmatter.
7. **[#95698](https://github.com/anthropics/claude-code/pull/95698)** — Runs the `ralph-wiggum` and `output-style` `.sh` hooks through `bash` with a quoted path (refs #95673, #78490).
8. **[#94847](https://github.com/anthropics/claude-code/pull/94847)** — The diff pane now auto-opens only when the first edit has a file to list. It no longer opens empty after writes outside the repo or to ignored files.
9. **[#83738](https://github.com/anthropics/claude-code/pull/83738)** — Fixes a broken `claude` symlink created with a literal `%h` instead of the expanded home path (#83484).
10. **[#86626](https://github.com/anthropics/claude-code/pull/86626)** — Adds bash, zsh and fish shell completions that track the installed CLI.

Also open: [#82358](https://github.com/anthropics/claude-code/pull/82358) (MCP Guard plugin, motivated by `claude mcp get` printing bearer tokens, #82351) and [#86537](https://github.com/anthropics/claude-code/pull/86537) (a CHANGELOG typo fix).

## 5. Feature Request Trends
- **Multi-account and profile switching:** #18435, #89785, #74662, #22872, plus #103389 (change the email on an existing account).
- **Desktop control over bundled components:** disable Cowork's VM service (#57371) and disable `anthropic-skills:*` in Code-tab sessions (#101061, about 2.5k tokens of overhead per session).
- **Agent resource governance:** memory caps and pressure feedback for spawned process trees (#91081).
- **Multi-session collaboration:** a channel between two users' sessions (#87954).
- **Session ergonomics:** a `/restart` command (#96189) and a setting to mute the dictation sound (#59970).
- **BYOK for other providers:** #68840, closed as invalid.

## 6. Developer Pain Points
- **Account and auth friction:** switching accounts is slow and error-prone, and lockouts such as #79808 have no escalation path.
- **Usage limits:** faster-than-expected quota burn (#28537).
- **Windows and Desktop reliability:** local MCP calls freeze when the tab is hidden (#93133), Enter interrupts instead of queueing (#93239), and the Bash tool wedges on env growth (#78146).
- **State and tool integrity:** `/rewind` fails on Bash edits (#87575), MCP descriptions go stale (#97369), and the parser drops fields silently (#84362).
- **Model behavior on Opus 5:** directives are overridden by inferred defaults (#91424), and the `/goal` Stop-hook issue (#60705).
- **Networking and platform:** socket-closed errors in long sessions (#60133) and a sandbox `bwrap` failure on merged-usr Linux (#88059).
- **Maintenance hygiene:** stale-bot churn closed useful reports, which is why #112436 and #112684 were needed. Many fixes in the PR queue have been open since July–September.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-11-29

## 1. Today's Highlights
There were no new releases in the last 24 hours. Activity centered on a reported data-safety bug (a user says v2.4.2 wrote about 130 GB of files to disk) and on continuing free-tier and subscription-limit problems. Work on agent sandboxing and on project-identity fixes for unborn git repos also moved forward.

## 2. Releases
None in the last 24h.

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) – Free tier master issue (423 comments, 👍32).** This is the central thread for "Free usage exceeded", resets that never happen, and desktop version errors. It is the most active item by a wide margin and shows how much the free tier is hurting users.
2. **[#67112](https://github.com/anomalyco/opencode/issues/67112) – ~130 GB of files written to disk (v2.4.2, Windows, severity:high).** The reporter gave no repro steps, and maintainers label it "repro-simulated". It already has 11 comments on its first day, and a runaway disk write is a serious trust problem.
3. **[#66944](https://github.com/anomalyco/opencode/issues/66944) – Heap grows ~16 MiB per plugin reload (closed).** The growth happens regardless of the plugin cleanup timeout. It was closed within a day, which shows a quick response to a memory-leak report from the plugin system.
4. **[#62529](https://github.com/anomalyco/opencode/issues/62529) – ChatGPT subscription-sharing limit error despite remaining allowance (2.2.5).** A simple "Hello" is rejected with `subscription_sharing_usage_limit_exceeded` even though the usage page shows 89% remaining. It has 16 comments and 9 👍, so others are hitting it too.
5. **[#48411](https://github.com/anomalyco/opencode/issues/48411) – Better execution permissions and sandboxing.** The request is for easier access to permission modes and real sandboxing. PR #67011 now starts on it.
6. **[#54375](https://github.com/anomalyco/opencode/issues/54375) – Keep the tab's model when switching plan and build (👍10).** The pain is model state being lost when users change agents.
7. **[#60976](https://github.com/anomalyco/opencode/issues/60976) – Load GUI plugins in the web app (👍16).** It has the most 👍 of any feature request in the set. Users want parity between the web app and Desktop.
8. **[#54146](https://github.com/anomalyco/opencode/issues/54146) – Cross-provider tool-call IDs exceed OpenAI-compatible length limits and brick sessions.** The invalid IDs are saved in history, so every later request fails with HTTP 400. This is a high-severity reliability bug for anyone who switches models.
9. **[#51497](https://github.com/anomalyco/opencode/issues/51497) – v2 re-reads and re-decodes the whole session history on every LLM call.** Cost grows O(n) per step and O(n²) per session. It matters for long sessions.
10. **[#50979](https://github.com/anomalyco/opencode/issues/50979) and [#55133](https://github.com/anomalyco/opencode/issues/55133) – Sessions merge into, or re-point, the shared "global" project.** Both are now closed. PR #67144 also targets this problem for unborn repos.

Other items worth tracking:
- [#58080](https://github.com/anomalyco/opencode/issues/58080): macOS Local Network Privacy blocks LAN hosts.
- [#50208](https://github.com/anomalyco/opencode/issues/50208): clipboard copy fails over SSH and tmux.
- [#56218](https://github.com/anomalyco/opencode/issues/56218): `-m` flag regression in v2.

## 4. Key PR Progress

1. **[#67011](https://github.com/anomalyco/opencode/pull/67011)** adds an experimental agent sandbox core. It uses bubblewrap on Linux and also supports macOS. It is partial work toward #48411.
2. **[#67144](https://github.com/anomalyco/opencode/pull/67144)** (closed) uses the directory as the project ID for unborn git or hg repos. This addresses the "global" project merging bugs.
3. **[#67148](https://github.com/anomalyco/opencode/pull/67148)** adds Coding Benchmarks and Model Speed rankings to `opencode.ai/data`, based on models.dev data.
4. **[#67146](https://github.com/anomalyco/opencode/pull/67146)** (closed) ignores `text_annotation_delta` in the Google Interactions stream. It fixes a failure seen with Gemini.
5. **[#67143](https://github.com/anomalyco/opencode/pull/67143)** moves the default service port (49374) when another program is listening on it. That port is in the Linux ephemeral range, and Cursor was one of the programs that took it.
6. **[#67136](https://github.com/anomalyco/opencode/pull/67136)** makes `plugin list` wait for plugin inventory on cold locations. This relates to the cold-start race in #54192.
7. **[#67133](https://github.com/anomalyco/opencode/pull/67133)** adds a conditional wake for idle sessions (`resume: { ifIdle: true, agent }`) for synthetic input.
8. **[#66990](https://github.com/anomalyco/opencode/pull/66990)** adds a `subagent_wakeup` config to end the turn after subagent calls. It is flagged `needs:compliance`.
9. **[#66170](https://github.com/anomalyco/opencode/pull/66170)** reopens the MCP list-change stream when a server ends it.
10. **[#66871](https://github.com/anomalyco/opencode/pull/66871)** fixes `webfetch` so it converts XHTML and mixed-case HTML. Also notable:
    - [#65045](https://github.com/anomalyco/opencode/pull/65045) fixes absolute glob patterns.
    - [#65046](https://github.com/anomalyco/opencode/pull/65046) explains shell errors when the session directory has been removed.
    - [#67141](https://github.com/anomalyco/opencode/pull/67141) cuts the size of macOS desktop updates.
    - [#67145](https://github.com/anomalyco/opencode/pull/67145) adds a `phosphor` theme.

## 5. Feature Request Trends
- **Security and sandboxing:** better permission modes and OS-level isolation (#48411, #67011).
- **Agent and model ergonomics:** keeping the model across plan and build, and exposing thinking-depth variants for MiniMax M3.1 (#54375, #54801).
- **Plugin and hook extensibility:** GUI plugins in the web app, a `session.retry` hook, and plugins declaring background work for `/goal` (#60976, #54862, #60860).
- **UX polish:** collapsible compaction summaries (#48596) and a project delete function in Desktop (#28030, closed).
- **Subagent and session control:** the PRs on idle wake and `subagent_wakeup` (#67133, #66990) show interest in this.

## 6. Developer Pain Points
- **Free tier and subscription confusion:** limit errors, resets that never happen, and wrong quota reports (#59387, #62529, #61239).
- **Project identity and session routing:** sessions from unrelated folders merge into the "global" project (#50979, #55133).
- **Windows process and disk issues:** orphaned PTY processes after timeouts (#66617) and the 130 GB write report (#67112).
- **TUI and terminal fidelity:** split escape sequences typed into the prompt (#60268) and clipboard over SSH or tmux (#50208).
- **Stability of long sessions:** stuck sessions that cannot be interrupted or deleted (#62442), O(n²) history cost (#51497), and unrecoverable 400 errors from long tool-call IDs (#54146).
- **v2 migration regressions:** the missing `-m` flag on the root command (#56218), and a cold-start MCP and plugin registry race (#54192, #67136).
- **Desktop and platform quirks:** macOS LAN privacy blocks (#58080) and the web modal focus bug in Firefox Zen (#63156).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*