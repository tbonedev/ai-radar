# MCP Ecosystem Digest 2026-12-06

> Issues: 53 | PRs: 33 | Projects covered: 7 | Generated: 2026-12-05 16:03 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Digest, 2026-12-06

Source: github.com/modelcontextprotocol/servers

## 1. Today's Overview

The v2.7.0 release shipped, and activity was very high. It was a security-driven release. About 30 GHSA advisories were published and closed in one day, and each had its own fix PR. All 33 PRs updated in the last 24h are merged or closed, and none are open. Of the 53 issues, 37 were closed. Most of the 16 open ones are follow-ups from the release: CI flakiness, a performance regression, and release-workflow hardening. Project health looks strong on responsiveness and security hygiene. The size of the advisory batch also shows how much confinement and symlink surface the reference servers have.

## 2. Releases

**[v2.7.0](https://github.com/modelcontextprotocol/servers/releases/tag/v2.7.0)** (tracked in [#5820](https://github.com/modelcontextprotocol/servers/issues/5820), merged via [PR #5826](https://github.com/modelcontextprotocol/servers/pull/5826))

Published npm packages:
- `@modelcontextprotocol/server-everything` 2.4.1
- `@modelcontextprotocol/server-filesystem` 2.4.2
- `@modelcontextprotocol/server-memory` 2.2.3

Python packages (CalVer 2026.12.5, stamped in [PR #5823](https://github.com/modelcontextprotocol/servers/pull/5823)):
- `mcp-server-fetch`
- `mcp-server-git`
- `mcp-server-time`

The release notes show only the first three npm rows. The table was truncated, so other packages may be listed in the full notes.

Pre-release audit changes:
- [PR #5822](https://github.com/modelcontextprotocol/servers/pull/5822) pins `cross-spawn` past three Windows-only injection advisories.
- [PR #5821](https://github.com/modelcontextprotocol/servers/pull/5821) raises `minimatch` to 11.0.8 or later, which covers two advisories.

Migration notes:
- Everyone running the git, filesystem, fetch, memory or everything servers should upgrade. The fixes change confinement behavior.
- Setups that depended on the old lenient behavior may now see refusals. Examples are symlinked `--repository` roots, `--read-only-dir` paths, and hooks or config-based filters in repositories.
- No breaking API changes are stated in the data.

## 3. Project Progress

All 33 PRs are closed or merged. Most are advisory fixes, each reviewed in a private fork and then squashed onto `v2/main`.

**Git server** (`mcp-server-git` 2026.12.5), about 15 fixes:
- Repository-root and symlink confinement:
  - [#5786](https://github.com/modelcontextprotocol/servers/pull/5786) covers checkout writes, hooks symlink and refusal leaks.
  - [#5796](https://github.com/modelcontextprotocol/servers/pull/5796), [#5797](https://github.com/modelcontextprotocol/servers/pull/5797), [#5798](https://github.com/modelcontextprotocol/servers/pull/5798) and [#5801](https://github.com/modelcontextprotocol/servers/pull/5801).
- Hostile-repo code execution through filters, gpg, hooks and submodule helpers:
  - [#5809](https://github.com/modelcontextprotocol/servers/pull/5809), [#5810](https://github.com/modelcontextprotocol/servers/pull/5810), [#5811](https://github.com/modelcontextprotocol/servers/pull/5811), [#5812](https://github.com/modelcontextprotocol/servers/pull/5812), [#5813](https://github.com/modelcontextprotocol/servers/pull/5813), [#5814](https://github.com/modelcontextprotocol/servers/pull/5814) and [#5815](https://github.com/modelcontextprotocol/servers/pull/5815).
- Other git fixes:
  - [#5795](https://github.com/modelcontextprotocol/servers/pull/5795) fixes the reflog hard-link escape.
  - [#5799](https://github.com/modelcontextprotocol/servers/pull/5799) fixes the `git_merge` DoS.
  - [#5800](https://github.com/modelcontextprotocol/servers/pull/5800) fixes `git_merge` deleting files in a replaced submodule.
  - [#5802](https://github.com/modelcontextprotocol/servers/pull/5802) fixes the `core.worktree` race.
  - [#5803](https://github.com/modelcontextprotocol/servers/pull/5803) fixes the `core.attributesFile` leak.

**Filesystem server:**
- [#5816](https://github.com/modelcontextprotocol/servers/pull/5816) fixes `--read-only-dir` bypasses (case-insensitive mounts, NFC symlink race, `move_file`).
- [#5817](https://github.com/modelcontextprotocol/servers/pull/5817) stops symlink errors from leaking outside paths.
- [#5818](https://github.com/modelcontextprotocol/servers/pull/5818) fixes non-UTF-8 allowed directories resolving to a sibling symlink.

**Fetch server:**
- [#5771](https://github.com/modelcontextprotocol/servers/pull/5771) fixes the robots.txt BOM and quadratic-memory issues and the punycode charset hang.
- [#5772](https://github.com/modelcontextprotocol/servers/pull/5772) fixes the HTML-to-Markdown OOM.

**Memory server:**
- [#5769](https://github.com/modelcontextprotocol/servers/pull/5769) fixes the planted-symlink leak.
- [#5770](https://github.com/modelcontextprotocol/servers/pull/5770) fixes the `refreshLock` symlink race.

**Everything server:**
- [#5773](https://github.com/modelcontextprotocol/servers/pull/5773) fixes the gzip resource memory DoS.

**Tooling and process:**
- [#5761](https://github.com/modelcontextprotocol/servers/pull/5761) scopes the pre-push gate to touched servers and runs each suite once.
- [#5758](https://github.com/modelcontextprotocol/servers/pull/5758) adds configurable gate lease slots.
- [#5760](https://github.com/modelcontextprotocol/servers/pull/5760) updates the security-advisory skill to one advisory per fix branch.
- [#5720](https://github.com/modelcontextprotocol/servers/pull/5720) is the Version Packages PR.

## 4. Community Hot Topics

Comment counts are low everywhere. The busiest thread has 3 comments.

- [#5742](https://github.com/modelcontextprotocol/servers/issues/5742) (3 comments): `git_reset` fails on a repo with no commits (unborn branch). Agents often work in freshly initialized repos, so this need is real.
- [#5820](https://github.com/modelcontextprotocol/servers/issues/5820), [#5827](https://github.com/modelcontextprotocol/servers/issues/5827), [#5756](https://github.com/modelcontextprotocol/servers/issues/5756) and [#5743](https://github.com/modelcontextprotocol/servers/issues/5743) (1 comment each). The first three are maintainer-driven release and process items. #5827 concerns GitHub's 2026-12-02 default block on `pull_request_target`, which stopped `main-source.yml` from running. #5743 is a filesystem symlink labeling bug.
- [#5745](https://github.com/modelcontextprotocol/servers/issues/5745) (1 comment): `git_diff` lacks `--`, so it fails when a branch name matches a path.

The data shows no reactions (👍 is 0 across the board). The underlying themes are robustness at git edge cases and hardening against hostile repositories.

## 5. Bugs & Stability

Newly open, ranked by impact:

1. **Performance regression:** [#5825](https://github.com/modelcontextprotocol/servers/issues/5825). `search_files` is about 2× slower on a 50,000-file tree than in 2.4.1. Related: [#5824](https://github.com/modelcontextprotocol/servers/issues/5824), where the bounded-walk test went from about 2 s to 13–30 s since #5817 and timed out on Windows CI. The regression is probably linked to the #5817 symlink-hardening change. No fix PR exists yet.
2. **Data integrity:** [#5829](https://github.com/modelcontextprotocol/servers/issues/5829). `edit_file` rewrites line endings on lines no edit touched, and the returned diff does not show it. No fix PR.
3. **Release pipeline:** [#5828](https://github.com/modelcontextprotocol/servers/issues/5828). The MCP Registry publish step could not see just-published package versions. It registered fetch, git, sequential-thinking and time, but refused the rest. A retry is proposed.
4. **Git edge cases:** [#5742](https://github.com/modelcontextprotocol/servers/issues/5742) (`git_reset` on an unborn branch) and [#5745](https://github.com/modelcontextprotocol/servers/issues/5745) (`git_diff` ambiguity). Neither has a fix PR.
5. **Filesystem:** [#5743](https://github.com/modelcontextprotocol/servers/issues/5743). Symlinks to directories are labeled `[FILE]`.
6. **CI flake:** [#5819](https://github.com/modelcontextprotocol/servers/issues/5819). A memory file-lock test fails intermittently on Windows.

The security issues closed today (about 30) were fixed and released in v2.7.0. They included the following:
- Confinement escapes through symlinks and hard links.
- Code execution through repository-defined filters, hooks and gpg programs.
- DoS and OOM paths in fetch, git and everything.

## 6. Feature Requests & Roadmap Signals

No explicit feature requests appear in this window. The signals are mostly hardening and documentation items:
- [#5755](https://github.com/modelcontextprotocol/servers/issues/5755): document that git `--repository` does not defend against concurrent working-tree writers.
- [#5753](https://github.com/modelcontextprotocol/servers/issues/5753): document that the filesystem allowed-directory boundary is path-based.
- [#5754](https://github.com/modelcontextprotocol/servers/issues/5754): split `rev-parse` output on newline only.
- [#5827](https://github.com/modelcontextprotocol/servers/issues/5827): record the Actions policy for `pull_request_target`.
- [#5736](https://github.com/modelcontextprotocol/servers/issues/5736): the monthly dependency refresh.

I expect the next release to carry the `search_files` performance fix, the git edge-case fixes (#5742, #5745), the `edit_file` line-ending fix and the release-workflow retry (#5828). This is a prediction, not something the data states.

## 7. User Feedback Summary

- The outside bug reports come from two people. MicroMilo filed the git and filesystem edge-case reports (#5742, #5743, #5745). za69956 filed the line-ending report (#5829). They show real agent-driven use: fresh repos, symlinked workspaces and mixed-EOL files.
- Reporters flag "Legacy" and "Modern (2026-07-28)" protocol eras, so servers are in use across both.
- The pain points are silent, wrong behavior (mislabeled symlinks, hidden line-ending changes) and hard failures on common git states.
- The data has no direct sentiment or satisfaction signal.

## 8. Backlog Watch

- [#5742](https://github.com/modelcontextprotocol/servers/issues/5742), [#5743](https://github.com/modelcontextprotocol/servers/issues/5743) and [#5745](https://github.com/modelcontextprotocol/servers/issues/5745) are community bugs open since 2026-12-02/03. They are small and well specified, and they were verified on `v2/main`. They need triage or an owner.
- [#5753](https://github.com/modelcontextprotocol/servers/issues/5753), [#5754](https://github.com/modelcontextprotocol/servers/issues/5754) and [#5755](https://github.com/modelcontextprotocol/servers/issues/5755) have been open since 2026-12-04 and have no comments.
- [#5736](https://github.com/modelcontextprotocol/servers/issues/5736), the monthly dependency refresh, has been open since 2026-12-01.
- [#5825](https://github.com/modelcontextprotocol/servers/issues/5825) and [#5824](https://github.com/modelcontextprotocol/servers/issues/5824) are the highest-priority new items, because the regression ships in the just-released 2.4.2.
- [#5827](https://github.com/modelcontextprotocol/servers/issues/5827) is a CI policy gap that blocks the `Source is v2/main` check. The merge PR #5826 noted the check could not start until a repository Action policy was set.

**Health summary:** Responsiveness and security process are excellent. The maintainer team, led by cliffhall, triaged, fixed, published and released about 30 advisories in a day. The open backlog is small and mostly low severity. The main risks are the post-release filesystem performance regression and thin community engagement on the reported edge-case bugs.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: MCP Ecosystem, 2026-12-06

## 1. Ecosystem Overview

The projects tracked here form the MCP and agent-extension layer. They are not a set of competing assistants. MCP Servers is the reference implementation. The MCP Registry and Docker MCP Registry are discovery and distribution channels. Awesome MCP Servers, Awesome Claude Code and Awesome Agent Skills are curated catalogs. The Claude Plugins marketplace is a packaged-distribution channel. Submission volume is high everywhere (175 PRs on Awesome MCP Servers, 50 on Docker MCP Registry, 19 issues on Awesome Claude Code). Review and merge capacity lags intake in most of the catalogs. Security hardening is the dominant theme, and remote Streamable HTTP servers and skills are the fastest-growing content types.

## 2. Activity Comparison

Health scores are my own assessment from the digests. They are not figures reported in the data.

| Project | Issues updated | PRs updated | Release | Health (1–10) | Note |
|---|---|---|---|---|---|
| MCP Servers | 53 (37 closed, 16 open) | 33 (0 open) | v2.7.0 | 8 | Fast response and a large security batch. Open items are a perf regression and CI flakiness. |
| MCP Registry | 0 | 1 (open) | None | 6 | Quiet. One validator PR has waited about 5 days. |
| Awesome MCP Servers | 0 | 175 (159 open, 16 merged/closed) | None | 6 | Intake is far ahead of processing. |
| Docker MCP Registry | 1 | 50 (all open) | None | 4 | Zero merges. A contributor escalated a stalled review (#8246). |
| Claude Plugins (official) | 3 | 33 (15 open, 18 merged/closed) | None | 7 | Fast fixes, but one author dominates. The `remember` pin is stale (#6963). |
| Awesome Claude Code | 19 (14 open, 5 closed) | 5 (all closed) | None | 7 | Pipeline works. Past approval waits were 5–8 months. |
| Awesome Agent Skills | 0 | 7 (all open) | None | 5 | No maintainer activity in the window. |

## 3. MCP Servers's Position

**Advantages**
- It is the only project that shipped a release (v2.7.0, six packages) and closed about 30 security advisories in one day.
- It has the highest closure rate: 37 of 53 issues are closed and no PRs are open.
- It is the reference code that the registries and catalogs point to, so it sets the behavior others follow.

**Technical approach differences**
- It maintains the server code itself (git, filesystem, fetch, memory, everything, time), with a focus on confinement, symlinks and hostile-repo defense.
- The peers are metadata and curation layers. They validate URLs, labels and manifests, and they don't ship runtime code. The exception is Claude Plugins, whose `security-guidance` plugin does ship code.

**Community size**
- Contributor volume is much smaller than in the catalogs. The busiest MCP Servers thread has 3 comments, and outside bug reports come from two people.
- Awesome MCP Servers (175 PRs) and Docker MCP Registry (50 PRs) show much wider submission interest.
- Engagement here is maintainer-driven, not crowd-driven.

**Risks**
- #5825 and #5824: the `search_files` performance regression ships in the released filesystem 2.4.2, and the data suggests it is linked to the #5817 hardening.
- #5829: `edit_file` rewrites untouched line endings.
- #5828: the registry publish step failed for some packages.
- Several community edge-case bugs (#5742, #5743, #5745) are still without owners.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| Security hardening and input validation | MCP Servers, MCP Registry, Claude Plugins, Docker MCP Registry | Symlink and hard-link confinement and hostile-repo code execution (#5786, #5809–#5815). MCPB URL dot-segment and userinfo rejection (Registry #1941). Crypto and live-key checks (Plugins #7280, #7301). Closer vetting of OSINT servers (Docker #8290, #7984). |
| Remote and hosted servers | Awesome MCP Servers, Docker MCP Registry, MCP Registry | Streamable HTTP and OAuth entries (#16515, #20525). Docker's remote entries use `tools.json` as `[]`. Several Docker submissions cite Official Registry IDs. |
| Windows reliability | MCP Servers, Claude Plugins | A Windows CI flake (#5819, #5824) and Windows-specific failures (#6963, #7307, #7142). |
| Review and triage throughput | Awesome MCP Servers, Docker MCP Registry, Awesome Agent Skills, Awesome Claude Code | 159 open PRs, zero merges, no maintainer activity and long approval waits. Automation by label is suggested. |
| Safe defaults and local-first design | Awesome MCP Servers, MCP Servers | Read-only defaults (#21817), local data access (#21825) and the `--read-only-dir` fixes (#5816). |
| Release and CI plumbing | MCP Servers, Claude Plugins | `pull_request_target` policy (#5827), registry publish retry (#5828), SHA-bump bots (#7305, #7306). |

## 5. Differentiation Analysis

| Project | Focus | Target users | Architecture |
|---|---|---|---|
| MCP Servers | Reference servers, security and release engineering | Server authors and integrators | Multi-language packages: npm and Python CalVer |
| MCP Registry | Canonical publisher metadata and validation | Publishers and clients | Go validators, URL checks |
| Awesome MCP Servers | Broadest curated server list | Discovery by developers | Markdown list with automated labels (`has-glama`, `duplicate`, etc.) and a Glama listing requirement |
| Docker MCP Registry | Containerized and remote catalog | Docker users and enterprises | Per-server manifests, CI approval gating |
| Claude Plugins | Packaged plugins and marketplace pinning | Claude Code users | Marketplace JSON with SHA pins, plus hooks |
| Awesome Claude Code | Claude Code resources, mainly skills | Claude Code practitioners | Issue form, validation bot, then bot-created PR |
| Awesome Agent Skills | Cross-agent skills | Users of Claude Code, Cursor, Codex, Windsurf and others | PR-based list, with a license and proof-of-use bar |

## 6. Community Momentum & Maturity

- **Rapidly iterating:** MCP Servers (a release plus about 30 advisories in a day) and Claude Plugins (the 2.0.23 to 2.0.24 cycle, with a Windows fix the same day it was reported).
- **High intake, constrained throughput:** Awesome MCP Servers (159 open), Docker MCP Registry (50 of 50 open, an 8-week stall in #5619) and Awesome Claude Code (batch closure after 5–8 months).
- **Quiet or stabilizing:** MCP Registry (one PR) and Awesome Agent Skills (7 open PRs, no merges). Both could be lulls, because the data covers only 24 hours.
- **Maturity:** MCP Servers has the strongest process maturity. Catalog projects are mature in intake automation, but their review staffing doesn't scale with demand.

## 7. Trend Signals

1. **Security is now the main quality bar.** About 30 advisories in one reference release, plus validator and plugin hardening, suggest agent-facing tools face hostile-input risk. Teams adopting these servers should upgrade to v2.7.0 and test their symlinked workspaces and `--read-only-dir` setups against the stricter confinement.
2. **Hardening has performance and compatibility costs.** The filesystem regression and the refusals for lenient setups show the tradeoff. Pin versions and add performance tests.
3. **Remote Streamable HTTP with OAuth is becoming the default form.** Registries need clearer policies on closed-source remote servers, and publishers should plan for hosted delivery.
4. **Skills are growing faster than servers.** Awesome Claude Code and Awesome Agent Skills are dominated by skill submissions, which include cross-agent skills. Portable, agent-neutral skills have a lower adoption barrier.
5. **Demand clusters in specific areas:** agent memory, finance and pricing data, security and OSINT, orchestration, and observability.
6. **Curation is the bottleneck.** The fastest-moving catalogs are limited by review capacity. Automated triage by label could clear PRs that pass every check, and registries that offer predictable review times will gain publishers.
7. **Agent payments (x402) are early.** One entry (#21623) raises manual-review and safety questions.

**Caveat:** Comment counts were `undefined` for most projects, and the data covers only 24 hours. Health scores and the momentum tiers are judgments from single-day snapshots, so treat them as directional.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry (Official) Digest — 2026-12-06

Repo: [modelcontextprotocol/registry](https://github.com/modelcontextprotocol/registry)

## 1. Today's Overview
Activity in the last 24 hours was very low. There was 1 PR update, no issue updates and no new releases. The only item is an open PR on MCPB URL validation, which was created on 2026-12-01 and updated on 2026-12-05. Nothing was merged or closed. This looks like a quiet day, and the data alone doesn't show whether it reflects a lull in maintainer activity or normal variation.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today, so no features or fixes landed.

One PR is in flight:
- [#1941](https://github.com/modelcontextprotocol/registry/pull/1941) `fix(validators): reject dot segments, userinfo, and query-only mcp in MCPB URLs` (open, by seedfunded). It changes `internal/validators/registries/mcpb.go` and follows the path-segment hardening pattern from #1936. The visible summary lists these changes:
  - Reject `.` and `..` dot segments in MCPB release URL paths. `isValidGitHubReleaseURL` and `isValidGitLabReleaseURL` currently allow them.
  - The PR title also covers rejecting userinfo and query-only `mcp` in MCPB URLs. The summary is truncated, so the details aren't visible.

## 4. Community Hot Topics
Discussion was minimal.
- [#1941](https://github.com/modelcontextprotocol/registry/pull/1941) is the only active item. The data shows 0 👍 and no comment count (undefined). It is a security-hardening change for the registry's URL validation. Following #1936 suggests the maintainers or contributors are working through URL-validation edge cases step by step. The underlying need is stricter validation of externally supplied package URLs. Without it, crafted URLs could be accepted that look like legitimate GitHub or GitLab release URLs but point somewhere else.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported today.

The one related item is [#1941](https://github.com/modelcontextprotocol/registry/pull/1941). It addresses validation gaps, which are a robustness and security concern rather than a user-facing crash. Severity looks low to moderate. The PR is a fix, but it is still open and unmerged.

## 6. Feature Requests & Roadmap Signals
No feature requests were filed today. The recent hardening PRs (#1936, #1941) suggest the next release may focus on stricter URL and registry validation. This is an inference from two PRs, so treat it as a weak signal.

## 7. User Feedback Summary
No issues or comments were filed today, so there's no user feedback to summarize. The only signal is indirect. Contributors care about publisher-submitted MCPB package URLs being validated rigorously.

## 8. Backlog Watch
- [#1941](https://github.com/modelcontextprotocol/registry/pull/1941) has been open for about 5 days (created 2026-12-01) with 0 reactions and no visible review activity. It would benefit from maintainer review, since validator changes affect what the registry accepts. Merge-readiness can't be judged from the available data.
- The data covers only the last 24 hours, so older long-standing issues can't be assessed here.

**Project health:** Low activity today with no regressions or releases. Contributors are making incremental security-hardening changes, and review turnaround is the main thing to watch.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Digest: 2026-12-06

Source: [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers). The data covers the last 24h. Comment counts came through as `undefined`, so the "hot" PRs below are ranked by recency and age, not by discussion.

## 1. Today's Overview
Activity is high and entirely PR-driven. There were 175 PRs updated (159 open, 16 merged or closed), 0 issues and 0 releases. This is a curated list, not a software project, so the PR queue is the project's health signal. Nearly every PR adds one MCP server entry, and the open-to-closed ratio of about 10:1 suggests submissions are arriving faster than they are processed. Many of the PRs shown were created on 2026-12-05, so new submissions are steady.

## 2. Releases
None.

## 3. Project Progress
Sixteen PRs were merged or closed today, but the data doesn't list them, so I can't say which entries were added or rejected. Items that were merged will have moved from submission to the README. Labels on open PRs show the automated checks: `has-glama`, `missing-glama`, `has-emoji`, `valid-name`, `duplicate` and `manual-review`.

## 4. Community Hot Topics
Comment data is unavailable, so these are the PRs with the most recent activity and the most notable context:

- [#21825](https://github.com/punkpeye/awesome-mcp-servers/pull/21825) Business Analyst MCP Server: local CSV, Excel and SQLite access for Claude. Its stated motive is avoiding copy-pasting sensitive spreadsheet data into chat. It is missing a Glama listing.
- [#21638](https://github.com/punkpeye/awesome-mcp-servers/pull/21638) aicostdesk-mcp: LLM API pricing and cost math, for Finance & Fintech. [#21824](https://github.com/punkpeye/awesome-mcp-servers/pull/21824) apppricedb-mcp: Shopify app pricing. Both fit a pattern of "price and cost data for agents".
- [#21823](https://github.com/punkpeye/awesome-mcp-servers/pull/21823) signalview-mcp: Hyperliquid trading signals with a verifiable track record.
- [#21819](https://github.com/punkpeye/awesome-mcp-servers/pull/21819) Dark Radar: infostealer-log lookups. [#20265](https://github.com/punkpeye/awesome-mcp-servers/pull/20265) cert-review-mcp: SEI CERT C/C++ review. Both are Security entries.
- [#19506](https://github.com/punkpeye/awesome-mcp-servers/pull/19506) Mirsad: shared, bi-temporal memory across agents.
- [#21817](https://github.com/punkpeye/awesome-mcp-servers/pull/21817) MCP-OpenStack-Ops: 128 tools, read-only by default.
- Developer tooling: [#21826](https://github.com/punkpeye/awesome-mcp-servers/pull/21826) bytepeel, [#17899](https://github.com/punkpeye/awesome-mcp-servers/pull/17899) Recovery Probe, [#21820](https://github.com/punkpeye/awesome-mcp-servers/pull/21820) snagmail, [#21816](https://github.com/punkpeye/awesome-mcp-servers/pull/21816) video-digest.

The submissions point to demand for finance and pricing data, security and threat intelligence, agent memory, local-first data access, and testing and dev utilities.

## 5. Bugs & Stability
No issues or bug reports were filed. Quality problems show up as PR flags:

1. [#21623](https://github.com/punkpeye/awesome-mcp-servers/pull/21623) AI Services API (x402 auto-payment). Its MCP manifest points at a `serveousercontent.com` tunnel URL, which is typically temporary. It also involves autonomous USDC payments and is missing a Glama listing. I'd treat this one as high-risk and review it manually.
2. [#16515](https://github.com/punkpeye/awesome-mcp-servers/pull/16515) swiftnodes-mcp. It is labeled `duplicate` and `manual-review`, and has been open since Oct 15.
3. Several PRs carry `missing-glama`: [#21825](https://github.com/punkpeye/awesome-mcp-servers/pull/21825), [#21822](https://github.com/punkpeye/awesome-mcp-servers/pull/21822), [#21821](https://github.com/punkpeye/awesome-mcp-servers/pull/21821), [#21818](https://github.com/punkpeye/awesome-mcp-servers/pull/21818), [#19506](https://github.com/punkpeye/awesome-mcp-servers/pull/19506).

## 6. Feature Requests & Roadmap Signals
No feature requests were filed. These signals come from the PRs:
- Remote and hosted servers are growing. Streamable HTTP and OAuth appear in [#16515](https://github.com/punkpeye/awesome-mcp-servers/pull/16515), [#20525](https://github.com/punkpeye/awesome-mcp-servers/pull/20525), [#21822](https://github.com/punkpeye/awesome-mcp-servers/pull/21822) and [#21818](https://github.com/punkpeye/awesome-mcp-servers/pull/21818). #16515 explicitly asks for a ☁️ marker on an entry that is both local and hosted.
- Agent payments (x402) are emerging, as in #21623.
- Categories in demand are Finance, Security, Marketing, Research, Education and Cloud Platforms. Maintainers could consider a Pricing/Cost or Agent Memory grouping if volume keeps rising.

## 7. User Feedback Summary
Contributors want:
- Privacy: local-first or stdio servers that keep data on the machine ([#21825](https://github.com/punkpeye/awesome-mcp-servers/pull/21825), [#21820](https://github.com/punkpeye/awesome-mcp-servers/pull/21820)).
- Safety: read-only and project-scoped defaults ([#21817](https://github.com/punkpeye/awesome-mcp-servers/pull/21817), [#21823](https://github.com/punkpeye/awesome-mcp-servers/pull/21823)).
- Verifiable sourcing: pricing and facts tied to official pages ([#21638](https://github.com/punkpeye/awesome-mcp-servers/pull/21638), [#21818](https://github.com/punkpeye/awesome-mcp-servers/pull/21818)).

Contributors' main friction is the Glama listing requirement. Several PRs are blocked on it. There is no direct satisfaction data.

## 8. Backlog Watch
These PRs have been open for weeks and were still updated today. They likely need maintainer attention or a contributor fix:
- [#16515](https://github.com/punkpeye/awesome-mcp-servers/pull/16515) (Oct 15): duplicate and manual-review flags.
- [#17899](https://github.com/punkpeye/awesome-mcp-servers/pull/17899) (Oct 28): all checks look satisfied, so it could be merged.
- [#19506](https://github.com/punkpeye/awesome-mcp-servers/pull/19506) (Nov 14): missing Glama.
- [#20265](https://github.com/punkpeye/awesome-mcp-servers/pull/20265), [#20274](https://github.com/punkpeye/awesome-mcp-servers/pull/20274), [#20277](https://github.com/punkpeye/awesome-mcp-servers/pull/20277) (Nov 21): they pass checks. #20274 and #20277 come from the same author in the same category.
- [#20525](https://github.com/punkpeye/awesome-mcp-servers/pull/20525) (Nov 24): it also passes checks.

With 159 open PRs, the main risk is queue growth. Automated triage by label could clear the PRs that pass every check (`has-glama`, `valid-name`, `has-emoji`).

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Digest — 2026-12-06

## 1. Today's Overview
The registry is in a high-intake, low-throughput state. In the last 24h, 50 PRs were updated and all 50 are still open. None were merged or closed, and there were no releases. The only issue is a contributor complaint about a stalled review. Most activity is new server submissions, many of them remote Streamable HTTP servers. The only batch of bulk updates came from one author, `mambabuilt`. Submission volume is healthy, but review capacity looks like the bottleneck.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today, so no features or fixes landed. The registry's content did not change.

## 4. Community Hot Topics
The data gives no usable comment counts (all show `undefined`) and no 👍 reactions. So I'm grouping the PRs by pattern, not ranking them by comments.

- **Bulk "feed" submissions from `mambabuilt`.** This author has seven PRs touched on 12-05: [#7919](https://github.com/docker/mcp-registry/pull/7919) (Remote Job Boards), [#6666](https://github.com/docker/mcp-registry/pull/6666) (Funding Rounds), [#6665](https://github.com/docker/mcp-registry/pull/6665) (Product Hunt), [#6661](https://github.com/docker/mcp-registry/pull/6661) (Company Registrations), [#6659](https://github.com/docker/mcp-registry/pull/6659) (LinkedIn Jobs), [#6650](https://github.com/docker/mcp-registry/pull/6650) (ATS Jobs) and [#4980](https://github.com/docker/mcp-registry/pull/4980) (Company Change Events). They are a coordinated lead-generation and company-intelligence suite. The simultaneous update suggests a rebase or fix pass, probably aimed at getting reviewed. [#4980](https://github.com/docker/mcp-registry/pull/4980) has been open since 2026-09-08.
- **Remote MCP servers are the dominant format.** Examples: [#7796](https://github.com/docker/mcp-registry/pull/7796) (Seventh Feed), [#8289](https://github.com/docker/mcp-registry/pull/8289) (Quadfile), [#8287](https://github.com/docker/mcp-registry/pull/8287) (CryptoMarkets), [#8286](https://github.com/docker/mcp-registry/pull/8286) (jishie), [#8285](https://github.com/docker/mcp-registry/pull/8285) (ClipSwarm), [#8284](https://github.com/docker/mcp-registry/pull/8284) (nittim), [#8283](https://github.com/docker/mcp-registry/pull/8283) (Taiwan Transit), [#8220](https://github.com/docker/mcp-registry/pull/8220) (Agentrail) and [#7718](https://github.com/docker/mcp-registry/pull/7718) (TraceCheck). Several have no public source repo ([#8288](https://github.com/docker/mcp-registry/pull/8288), [#8283](https://github.com/docker/mcp-registry/pull/8283), [#8220](https://github.com/docker/mcp-registry/pull/8220)). This raises open-source-requirement and review-policy questions.
- **Security/OSINT servers:** [#8290](https://github.com/docker/mcp-registry/pull/8290) (Dark Radar, infostealer-log lookups), [#7984](https://github.com/docker/mcp-registry/pull/7984) (BreachSpider, ICS/OT CVE matching) and [#8284](https://github.com/docker/mcp-registry/pull/8284) (code safety audits). These need closer vetting than most.

The underlying need is a faster, more predictable path from submission to catalog listing, especially for hosted servers.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported today. The one process-level problem is that CI workflows on external PRs are waiting for maintainer approval (see [#8246](https://github.com/docker/mcp-registry/issues/8246)). This blocks validation and is not a code defect. No fix PRs apply.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests. Signals from the submissions:
- Remote, no-auth Streamable HTTP servers are becoming the default submission type. Some PRs note `tools.json` as `[]` per remote-server guidance ([#8289](https://github.com/docker/mcp-registry/pull/8289)). Clearer docs or tooling for remote entries seem likely to follow.
- Several submissions cite the Official MCP Registry ID ([#7796](https://github.com/docker/mcp-registry/pull/7796), [#8289](https://github.com/docker/mcp-registry/pull/8289), [#8288](https://github.com/docker/mcp-registry/pull/8288)). That points to demand for syncing or deduplicating against it.
- Categories to watch are data feeds, security/OSINT, and agent analytics or observability.

I can't predict a next release from this data. Catalog growth depends on clearing the review queue.

## 7. User Feedback Summary
The only direct feedback is [#8246](https://github.com/docker/mcp-registry/issues/8246). The author of PR [#5619](https://github.com/docker/mcp-registry/pull/5619) (xhostd remote MCP server, streamable HTTP, OAuth) reports the following:
- The PR has been open since 2026-10-11 with no review and no replies.
- Three comments on the PR went unanswered.
- CI workflows need approval.

The pain point is no maintainer response. It's a single data point, but the number of older open PRs suggests it isn't isolated.

## 8. Backlog Watch
- [#5619](https://github.com/docker/mcp-registry/pull/5619) (xhostd): open about 8 weeks with no review. Escalated via [#8246](https://github.com/docker/mcp-registry/issues/8246). It needs CI approval and a reviewer.
- [#4547](https://github.com/docker/mcp-registry/pull/4547) (mcp-graphql-enhanced): open since 2026-07-26, more than 4 months.
- [#4980](https://github.com/docker/mcp-registry/pull/4980) (Company Change Event Feed): open since 2026-09-08, about 3 months.
- The mambabuilt feed series ([#6650](https://github.com/docker/mcp-registry/pull/6650), [#6659](https://github.com/docker/mcp-registry/pull/6659), [#6661](https://github.com/docker/mcp-registry/pull/6661), [#6665](https://github.com/docker/mcp-registry/pull/6665), [#6666](https://github.com/docker/mcp-registry/pull/6666)): open since 2026-11-05, about a month. Reviewing them as a batch would be efficient.
- Security-sensitive PRs [#8290](https://github.com/docker/mcp-registry/pull/8290) and [#7984](https://github.com/docker/mcp-registry/pull/7984) need explicit review of auth, data handling and abuse potential.

**Health assessment:** Community interest is strong (50 PRs touched in a day), but throughput is zero. Without a triage push, such as batch CI approval and a clear policy on closed-source remote servers, the backlog and contributor frustration will keep growing.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (official) Digest, 2026-12-06

## 1. Today's Overview
Activity is high and almost all of it comes from one plugin, `security-guidance`. In the last 24h, 33 PRs were updated (15 open, 18 merged or closed) and 3 issues were updated. There were no new releases. A single maintainer, `mhegazy`, authored most of the PRs. They are closing out the 2.0.23 cycle and queuing a 2.0.24 bump. Windows reliability is the main theme: the Windows concurrency issue #7307 got a fix PR (#7308) within the same day. Marketplace automation also continues, with bot-driven SHA bumps for third-party plugins.

## 2. Releases
No new releases.

## 3. Project Progress
The list shows only 8 of the 18 merged or closed PRs, so this section is partial. All of those 8 are `security-guidance` PRs, and the data doesn't say whether each was merged or closed without merging.
- **Crypto warnings:** [#7280](https://github.com/anthropics/claude-plugins-official/pull/7280) adds warnings for 8 common cryptography mistakes in Go, JS/TS, Python and Rust. [#7290](https://github.com/anthropics/claude-plugins-official/pull/7290) extends it with more cases, such as passwords stored with fast hashes like SHA-256.
- **Edit-warning fixes:** [#7291](https://github.com/anthropics/claude-plugins-official/pull/7291) fixes three edit warnings. The GitHub Actions reminder was not firing when a workflow was rewritten with Write, or on Windows. It also covers #7227.
- **Custom regex:** [#7292](https://github.com/anthropics/claude-plugins-official/pull/7292) fixes #7242. Slow Python startup was silently dropping custom regex rules. The issue is now closed.
- **Review quality:** [#7293](https://github.com/anthropics/claude-plugins-official/pull/7293) shows the second-look reviewer the whole diff, not just the first 8,000 characters.
- **Review robustness:** [#7192](https://github.com/anthropics/claude-plugins-official/pull/7192) handles review replies that are entirely a code fence. [#7213](https://github.com/anthropics/claude-plugins-official/pull/7213) reviews a printed commit in the folder where it was made.
- **Version bump:** [#7295](https://github.com/anthropics/claude-plugins-official/pull/7295) bumped to 2.0.23 and is closed. A new bump to 2.0.24 is open as [#7304](https://github.com/anthropics/claude-plugins-official/pull/7304).

## 4. Community Hot Topics
Comment counts for the PRs are missing (shown as "undefined"), so I can't rank PRs by comments. Issue activity is also thin.
- [#6963](https://github.com/anthropics/claude-plugins-official/issues/6963) (4 comments, 1 👍) is the most discussed item. The `remember` plugin entry in `marketplace.json` still pins v0.43.1, so Windows users get a PostToolUse hook that hangs until the 600 s timeout. Upstream fixed this in v0.43.2. The underlying need is a better way to keep third-party marketplace pins current. The bot SHA-bump PRs ([#7305](https://github.com/anthropics/claude-plugins-official/pull/7305), [#7306](https://github.com/anthropics/claude-plugins-official/pull/7306)) cover some plugins, but this one has been stale since 2026-10-31.
- The open `security-guidance` PR cluster is the main activity: [#7299](https://github.com/anthropics/claude-plugins-official/pull/7299) to [#7303](https://github.com/anthropics/claude-plugins-official/pull/7303), plus long-lived [#7142](https://github.com/anthropics/claude-plugins-official/pull/7142), [#7151](https://github.com/anthropics/claude-plugins-official/pull/7151) and [#7281](https://github.com/anthropics/claude-plugins-official/pull/7281). The underlying need is hardening and wider coverage for the security reviewer.

## 5. Bugs & Stability
Ranked by severity:
1. **[#6963](https://github.com/anthropics/claude-plugins-official/issues/6963), `remember` hook hang on Windows (open).** A PostToolUse hook blocks for up to 600 s on 0.43.1. The fix exists upstream, but the marketplace pin hasn't been updated, and the data shows no fix PR here.
2. **[#7307](https://github.com/anthropics/claude-plugins-official/issues/7307), `sg-reviewed-shas` corruption on native Windows (open).** `import fcntl` fails there, so appends are lockless. Concurrent reviews lose or corrupt lines. Fix PR [#7308](https://github.com/anthropics/claude-plugins-official/pull/7308) is open.
3. **[#7242](https://github.com/anthropics/claude-plugins-official/issues/7242), custom regex time limit (closed).** Rules were dropped on a slow start, and the fallback had no limit. It was fixed by [#7292](https://github.com/anthropics/claude-plugins-official/pull/7292). Only one of the three findings is described in the data I have.
4. **Robustness PRs still open:**
   - [#7300](https://github.com/anthropics/claude-plugins-official/pull/7300): a cut-short SessionStart hook could delete a working Agent SDK install.
   - [#7299](https://github.com/anthropics/claude-plugins-official/pull/7299): many merges on a slow disk could use up the hook's time limit.
   - [#7151](https://github.com/anthropics/claude-plugins-official/pull/7151): a non-numeric setting raises `ValueError` and makes every hook exit 1.
   - [#7142](https://github.com/anthropics/claude-plugins-official/pull/7142): Python starts twice per hook on Windows.

## 6. Feature Requests & Roadmap Signals
There are no explicit user feature requests today. The maintainer's PRs point to what 2.0.24 will likely contain:
- [#7302](https://github.com/anthropics/claude-plugins-official/pull/7302) reviews more file types, such as C++ variants, Dart, Elixir, Lua, Solidity, templates and `.bat`.
- [#7301](https://github.com/anthropics/claude-plugins-official/pull/7301) looks for live keys in commits, including files like `.env` and cases where no model review can run.
- [#7303](https://github.com/anthropics/claude-plugins-official/pull/7303) adds two more checks to the review instructions: unauthenticated file-streaming routes and flag injection.
- [#7308](https://github.com/anthropics/claude-plugins-official/pull/7308) fixes the Windows lost-row bug.
- [#7281](https://github.com/anthropics/claude-plugins-official/pull/7281) adds copyright headers.

[#7304](https://github.com/anthropics/claude-plugins-official/pull/7304) says it merges last, after these changes. So these PRs are likely to land together in 2.0.24.

## 7. User Feedback Summary
- **Windows users are the most affected.** Three of the issues and PRs above are Windows-specific: the hanging hook, the lockless append, and the double Python startup. Native Windows lacks `fcntl`, and Python interpreters can sit behind junction links.
- **Silent failures are a recurring complaint.** Rules dropped without a word, reviews that never run, and corrupted state files all point to a need for better error visibility.
- **Reporters are doing careful code reading.** #7242 was found by reading the code and was not reproduced end to end. Fixes also arrive quickly, for example #7307 and #7308 on the same day.

## 8. Backlog Watch
- **[#6963](https://github.com/anthropics/claude-plugins-official/issues/6963):** open for about 5 weeks (created 2026-10-31) with no linked fix PR. It needs a maintainer to bump the `remember` pin to v0.43.2 or later (v0.44.1 is the latest).
- **[#7142](https://github.com/anthropics/claude-plugins-official/pull/7142) and [#7151](https://github.com/anthropics/claude-plugins-official/pull/7151):** open since 2026-11-16 and 2026-11-17. They are both small, well-scoped stability fixes and have waited about 3 weeks.
- **Process risk:** nearly all the activity comes from one author, which concentrates review and merge on a single person. The data doesn't show review comments, so I can't say whether the PRs get independent review.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Project Digest — 2026-12-06

## 1. Today's Overview
Awesome Claude Code is a curated list that takes new entries through GitHub issue submissions and a bot-driven PR flow. Activity is steady and almost entirely submission-driven. 19 issues were updated in the last 24h (14 open, 5 closed), and 5 PRs were updated, all closed. The project had no releases. Nothing was reported as a bug or regression. The closed items are an automated batch of Skills additions. The 14 open items are new resource submissions that have passed validation and are waiting for maintainer approval.

## 2. Releases
No new releases.

## 3. Project Progress
Five bot-authored PRs closed on 2026-12-04. Each adds one Skills resource, and each matches a closed issue that carried the `approved`, `pr-created` and `validation-passed` labels:

| PR | Resource | Source issue |
|---|---|---|
| [#3870](https://github.com/hesreallyhim/awesome-claude-code/pull/3870) | kicad-happy (KiCad electronics design review skills) | [#1559](https://github.com/hesreallyhim/awesome-claude-code/issues/1559) |
| [#3871](https://github.com/hesreallyhim/awesome-claude-code/pull/3871) | career-ops (job-search pipeline as a skill and plugin) | [#1865](https://github.com/hesreallyhim/awesome-claude-code/issues/1865) |
| [#3872](https://github.com/hesreallyhim/awesome-claude-code/pull/3872) | app-it (turns a local web project into an app) | [#1966](https://github.com/hesreallyhim/awesome-claude-code/issues/1966) |
| [#3873](https://github.com/hesreallyhim/awesome-claude-code/pull/3873) | claude-dnd-skill (D&D 5e Dungeon Master plugin) | [#1984](https://github.com/hesreallyhim/awesome-claude-code/issues/1984) |
| [#3874](https://github.com/hesreallyhim/awesome-claude-code/pull/3874) | Caliper (reliability evaluation harness for agent skills) | [#2162](https://github.com/hesreallyhim/awesome-claude-code/issues/2162) |

The source issues had been open since April–July 2026 (roughly 5–8 months). All five PRs and issues were closed together on the same day. This looks like a batch release of previously approved submissions.

## 4. Community Hot Topics
Discussion volume is low. The most-commented items are the closed submissions, which had their comment threads finalized during the batch:
- [#1559 kicad-happy](https://github.com/hesreallyhim/awesome-claude-code/issues/1559): 6 comments
- [#1865 career-ops](https://github.com/hesreallyhim/awesome-claude-code/issues/1865): 5 comments
- [#2162 Caliper](https://github.com/hesreallyhim/awesome-claude-code/issues/2162): 4 comments
- [#1984 claude-dnd-skill](https://github.com/hesreallyhim/awesome-claude-code/issues/1984) and [#1966 app-it](https://github.com/hesreallyhim/awesome-claude-code/issues/1966): 3 comments each

No issue has any 👍 reactions. The 14 open submissions have 1 comment each, most likely the validation bot's result.

The open submissions show where community interest is going:
- **Skills and plugins:** [#3885 review-fix](https://github.com/hesreallyhim/awesome-claude-code/issues/3885), [#3882 Copybook](https://github.com/hesreallyhim/awesome-claude-code/issues/3882), [#3869 VidNavigator skills](https://github.com/hesreallyhim/awesome-claude-code/issues/3869), [#3867 amazon-ppc-advanced-skills](https://github.com/hesreallyhim/awesome-claude-code/issues/3867)
- **Multi-agent orchestration:** [#3883 nicodeen](https://github.com/hesreallyhim/awesome-claude-code/issues/3883), [#3880 roundtable-agent](https://github.com/hesreallyhim/awesome-claude-code/issues/3880)
- **Security and sandboxing:** [#3884 Stashbase](https://github.com/hesreallyhim/awesome-claude-code/issues/3884), [#3879 Fission](https://github.com/hesreallyhim/awesome-claude-code/issues/3879)
- **Observability, memory and remote control:** [#3881 DijiTerminal](https://github.com/hesreallyhim/awesome-claude-code/issues/3881), [#3868 amem](https://github.com/hesreallyhim/awesome-claude-code/issues/3868), [#3877 iphone-control](https://github.com/hesreallyhim/awesome-claude-code/issues/3877)
- **Docs and infrastructure:** [#3876 Squinch](https://github.com/hesreallyhim/awesome-claude-code/issues/3876), [#3875 Spaicely](https://github.com/hesreallyhim/awesome-claude-code/issues/3875)

The underlying needs are sandboxing and permission control for agents, persistent local memory, multi-agent coordination, and monitoring of parallel sessions.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported today. The one process note is that [#3878 GivAgent](https://github.com/hesreallyhim/awesome-claude-code/issues/3878) lacks the `validation-passed` label and has 0 comments, unlike the other 13 open submissions. It may have failed validation, or the validation bot may not have run on it yet. The data doesn't say which.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests for the list itself. The signals come from the submissions:
- **Categories that are growing:** Skills, Agent Orchestration, Security, and Memory & Context Persistence.
- **Newer categories:** "Remote Control, Notifications & Voice I/O" ([#3877](https://github.com/hesreallyhim/awesome-claude-code/issues/3877)) and "Observability & Monitoring > Session Monitors" ([#3881](https://github.com/hesreallyhim/awesome-claude-code/issues/3881)).
- **Cross-agent tools:** [#3883 nicodeen](https://github.com/hesreallyhim/awesome-claude-code/issues/3883) targets Claude Code, Codex and other agents, which suggests a broader focus beyond Claude Code.

The validated open submissions will probably follow the same path as the closed ones. They would get approved, then the bot would open a PR to add each one.

## 7. User Feedback Summary
Contributors are using Claude Code well outside general coding. Examples are electronics review (KiCad), job search, D&D, Amazon PPC analysis and architecture diagrams. Skills evaluation ([Caliper](https://github.com/hesreallyhim/awesome-claude-code/issues/2162)) points to concern about skill reliability. The submission template and validation workflow appear to work smoothly. 13 of 14 open submissions passed validation. No complaints about the process appear in this data.

## 8. Backlog Watch
- **Approval latency:** The five items closed on 2026-12-04 had waited 5–8 months from creation. For example, [#1559](https://github.com/hesreallyhim/awesome-claude-code/issues/1559) was created 2026-04-15 and [#2162](https://github.com/hesreallyhim/awesome-claude-code/issues/2162) on 2026-07-01. The 14 open submissions, all from 2026-12-04 and 2026-12-05, could face similar delays unless approval speeds up.
- **Unvalidated submission:** [#3878 GivAgent](https://github.com/hesreallyhim/awesome-claude-code/issues/3878) is the only open item without `validation-passed`. It has no comments and may need a maintainer to look at it.
- **Older open submissions:** This window only includes items updated in the last 24h. Older untouched submissions are outside it, so the full backlog depth can't be assessed from this data.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Digest — 2026-12-06

## 1. Today's Overview
The project had no issue activity, no releases and no merges or closures in the last 24 hours. The only activity was 7 open PRs, all "Add skill" submissions to the community list. All 7 are unmerged and have 0 👍. Comment counts weren't reported. Activity is contribution-intake only, with no maintainer-side movement visible in this window.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today, so no features advanced and no fixes landed. Seven submissions are waiting for review (see below).

## 4. Community Hot Topics
No PR or issue shows reactions (all 👍: 0), and comment counts were not reported, so none can be ranked by engagement. The submissions fall into these groups:

| PR | Section | Focus |
|---|---|---|
| [#1582](https://github.com/VoltAgent/awesome-agent-skills/pull/1582) webkubor/logo-brand-designer | Specialized Domains | Logo and brand design. The repo is MIT-licensed and reports 67 stars and 16 shipped marks. |
| [#1581](https://github.com/VoltAgent/awesome-agent-skills/pull/1581) openqodex/openqodex | Development and Testing | Runs `openqodex review` before a push. Apache 2.0, with 1,460 stars. |
| [#1580](https://github.com/VoltAgent/awesome-agent-skills/pull/1580) founden-bot/people-search | Marketing | B2B people search, LinkedIn enrichment and SMTP-verified emails. |
| [#1579](https://github.com/VoltAgent/awesome-agent-skills/pull/1579) founden-bot/genmagic-media | Community skill | Access to 450+ pay-as-you-go media models, including video generation. MIT. |
| [#1578](https://github.com/VoltAgent/awesome-agent-skills/pull/1578) opvia/gxp-agent-skills | Specialized Domains | 18 MIT-licensed skills for FDA GxP regulatory work and pharma data science. |
| [#1577](https://github.com/VoltAgent/awesome-agent-skills/pull/1577) Makson179/bello | Development and Testing | Delegates coding tasks to a supervisor, reviewer and adversary running on separate models. The author discloses a partial affiliation. |
| [#1576](https://github.com/VoltAgent/awesome-agent-skills/pull/1576) nospicyplease/amazon-ppc-advanced-skills | Community skill | Amazon PPC advertising skills. |

Underlying needs:
- **Vertical domain skills:** regulated industries (pharma and FDA), e-commerce advertising, and brand design.
- **Multi-model orchestration and code review:** bello and openqodex address review and quality gates for coding agents.
- **Cross-agent compatibility:** genmagic-media targets Claude Code, Cursor, Codex, Windsurf and OpenCode.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported, and there are no fix PRs.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests. The submissions suggest the catalog is growing in two ways:
- **More niche vertical sections:** Specialized Domains and Marketing are both receiving entries.
- **Multi-agent and review workflows:** more of the Development and Testing entries are now about orchestration.

Whether any of these are accepted depends on maintainer review.

## 7. User Feedback Summary
There is no direct feedback, since there are no issues or comments in the data. Submitters mostly cite proof of use (stars, shipped work), permissive licenses (MIT or Apache 2.0) and documentation (`SKILL.md`, README). These look like the criteria they expect reviewers to apply. Two items need maintainer attention:
- [#1579](https://github.com/VoltAgent/awesome-agent-skills/pull/1579) and [#1580](https://github.com/VoltAgent/awesome-agent-skills/pull/1580) come from the same author, `founden-bot`. They are both promotional skills for the same toolset.
- [#1577](https://github.com/VoltAgent/awesome-agent-skills/pull/1577) comes from a submitter who discloses a partial affiliation with the project.

## 8. Backlog Watch
All 7 PRs were opened on 2026-12-04 or 2026-12-05, so none is stale yet. The data covers only the last 24 hours. It doesn't show how many older PRs are waiting, and PR numbers up to #1582 imply a large cumulative queue. The oldest PRs in this batch, [#1576](https://github.com/VoltAgent/awesome-agent-skills/pull/1576), [#1577](https://github.com/VoltAgent/awesome-agent-skills/pull/1577) and [#1578](https://github.com/VoltAgent/awesome-agent-skills/pull/1578), have been open about two days and should be reviewed first if the queue is growing. Maintainers should also check for duplicate or promotional submissions, starting with the two `founden-bot` PRs.

**Health assessment:** Contributor interest is steady, but there was no maintainer activity (merges, comments or issues) in this window. Review throughput is the main thing to watch.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*