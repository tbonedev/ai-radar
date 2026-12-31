# MCP Ecosystem Digest 2026-12-31

> Issues: 29 | PRs: 17 | Projects covered: 7 | Generated: 2026-12-31 15:01 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest: 2026-12-31

Source: [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)

## 1. Today's Overview

Activity was very high and weighted toward closing work: 25 of 29 updated issues and 16 of 17 updated PRs are now closed. Most of it is the v2.11.0 milestone for the `git`, `filesystem` and `memory` servers, with closed trackers for [Git](https://github.com/modelcontextprotocol/servers/issues/6048), [Filesystem](https://github.com/modelcontextprotocol/servers/issues/6047) and [Memory](https://github.com/modelcontextprotocol/servers/issues/6049). There are no new releases, and the [version packages PR #6046](https://github.com/modelcontextprotocol/servers/pull/6046) is still open. Four issues remain open, including three `git` correctness bugs filed today.

## 2. Project Progress

The data marks these PRs as closed but does not separate merged from closed unmerged. Items below describe what each PR proposes.

**Filesystem**
- [#6058](https://github.com/modelcontextprotocol/servers/pull/6058): refuses undeclared tool arguments, so `dry_run` no longer causes a real edit. It is marked as a **breaking change** (`!`).
- [#6069](https://github.com/modelcontextprotocol/servers/pull/6069): refuses to start on an unknown option. Startup configs with mistyped flags will now fail.
- [#6036](https://github.com/modelcontextprotocol/servers/pull/6036): limits file size for `read_media_file` and file resources.
- [#6057](https://github.com/modelcontextprotocol/servers/pull/6057) and [#6063](https://github.com/modelcontextprotocol/servers/pull/6063): fix literal matching in exclude and search patterns. #6063 is stacked on #6057.
- [#6055](https://github.com/modelcontextprotocol/servers/pull/6055): computes one diff per `edit_file` call instead of two.

**Git**
- [#6062](https://github.com/modelcontextprotocol/servers/pull/6062): adds optional `paths` to `git_diff`.
- [#6059](https://github.com/modelcontextprotocol/servers/pull/6059) and [#6064](https://github.com/modelcontextprotocol/servers/pull/6064): improve `git_show` for merge commits and submodules. #6064 is stacked on #6059.
- [#6061](https://github.com/modelcontextprotocol/servers/pull/6061): fixes commits when the index holds a non-UTF-8 path.
- [#6060](https://github.com/modelcontextprotocol/servers/pull/6060): treats a plain date in `git_log` as the whole day.
- [#6056](https://github.com/modelcontextprotocol/servers/pull/6056): closes a duplicate-branch check bypass.

**Fetch, Memory and tooling**
- [#6054](https://github.com/modelcontextprotocol/servers/pull/6054): `fetch` rejects non-HTTP(S) URLs before making any request.
- [#6053](https://github.com/modelcontextprotocol/servers/pull/6053): fixes Greek sigma matching in `search_nodes`.
- [#6067](https://github.com/modelcontextprotocol/servers/pull/6067): fixes a Docker image tag collision in smoke tests.
- [#6051](https://github.com/modelcontextprotocol/servers/pull/6051): adds the `/work-milestone` maintainer skill.

## 3. Community Hot Topics

No issue has any 👍 reactions, and PR comment counts are unavailable, so this ranking uses issue comments only.

| Issue | Comments | State | Underlying need |
|---|---|---|---|
| [#6023](https://github.com/modelcontextprotocol/servers/issues/6023) Path-scoped `git_diff` | 6 | Closed | Smaller tool output in monorepos |
| [#6045](https://github.com/modelcontextprotocol/servers/issues/6045) Misspelled `dryRun` edits files | 5 | Closed | Failing safely when a model gets arguments wrong |
| [#6019](https://github.com/modelcontextprotocol/servers/issues/6019) Security advisory range and read-only annotations | 5 | Closed | Security tooling that matches the documented security model |
| [#6018](https://github.com/modelcontextprotocol/servers/issues/6018) Configs naming nonexistent npm packages | 5 | Closed | Correct, unambiguous install instructions |
| [#6017](https://github.com/modelcontextprotocol/servers/issues/6017) Character count in `get_file_info` | 4 | Closed | Working around client context limits |

The data does not show how #6019 or #6018 were resolved. It is worth confirming whether the GHSA range actually changed. If the package names in #6018 are unregistered, someone else could claim them (my inference, not stated in the summary).

## 4. Bugs & Stability

**Open**

| Severity | Issue | Fix PR |
|---|---|---|
| High | [#6065](https://github.com/modelcontextprotocol/servers/issues/6065): `git_commit` can drop or undo a concurrent commit from another process | None listed |
| Medium | [#6072](https://github.com/modelcontextprotocol/servers/issues/6072): `git_log` can silently omit matching commits when timestamps go backwards | None listed |
| Low to medium | [#6071](https://github.com/modelcontextprotocol/servers/issues/6071): `git_show` drops executable-bit changes | None listed |
| Unrated | [#6070](https://github.com/modelcontextprotocol/servers/issues/6070): `minimatch` dependency advisory | None listed |

**Closed, with a matching PR**

- **High (safety):**
  - [#6045](https://github.com/modelcontextprotocol/servers/issues/6045) unintended edits ([#6058](https://github.com/modelcontextprotocol/servers/pull/6058))
  - [#6068](https://github.com/modelcontextprotocol/servers/issues/6068) mistyped read-only flag starts the server writable ([#6069](https://github.com/modelcontextprotocol/servers/pull/6069))
  - [#6034](https://github.com/modelcontextprotocol/servers/issues/6034) unbounded file reads ([#6036](https://github.com/modelcontextprotocol/servers/pull/6036))
- **Medium (wrong results or failures):**
  - Git: [#6014](https://github.com/modelcontextprotocol/servers/issues/6014), [#6022](https://github.com/modelcontextprotocol/servers/issues/6022), [#6026](https://github.com/modelcontextprotocol/servers/issues/6026), [#6041](https://github.com/modelcontextprotocol/servers/issues/6041), [#6043](https://github.com/modelcontextprotocol/servers/issues/6043)
  - Filesystem: [#6012](https://github.com/modelcontextprotocol/servers/issues/6012), [#6013](https://github.com/modelcontextprotocol/servers/issues/6013)
- **Low:** [#6042](https://github.com/modelcontextprotocol/servers/issues/6042) (Memory search) and [#6052](https://github.com/modelcontextprotocol/servers/issues/6052) (Fetch errors)

## 5. Feature Requests & Roadmap Signals

**Likely in v2.11.0**, assuming the PRs were merged:
- Path-limited `git_diff` ([#6023](https://github.com/modelcontextprotocol/servers/issues/6023))
- Single-diff `edit_file` ([#6011](https://github.com/modelcontextprotocol/servers/issues/6011))
- Stricter argument and startup validation

**Uncertain** (closed, but no matching PR in this data):
- Short `git_status` output ([#6016](https://github.com/modelcontextprotocol/servers/issues/6016))
- Character count in file info ([#6017](https://github.com/modelcontextprotocol/servers/issues/6017))
- Initialized-event hook in `everything` ([#6040](https://github.com/modelcontextprotocol/servers/issues/6040))

A community server submission for football data ([#6044](https://github.com/modelcontextprotocol/servers/issues/6044)) was also closed.

## 6. User Feedback Summary

- **Token and context efficiency:** users want narrower diffs ([#6023](https://github.com/modelcontextprotocol/servers/issues/6023)) and shorter status output ([#6016](https://github.com/modelcontextprotocol/servers/issues/6016)). An LM Studio user reports an apparent limit of about 50,000 characters ([#6017](https://github.com/modelcontextprotocol/servers/issues/6017)).
- **Silent failures:** a recurring complaint is that servers return plausible but wrong results, or ignore input without saying so ([#6045](https://github.com/modelcontextprotocol/servers/issues/6045), [#6013](https://github.com/modelcontextprotocol/servers/issues/6013), [#6072](https://github.com/modelcontextprotocol/servers/issues/6072)).
- **Setup confusion:** about 300 public configs reportedly use nonexistent npm packages ([#6018](https://github.com/modelcontextprotocol/servers/issues/6018)).
- **Satisfaction:** the data contains no direct praise or general sentiment.

## 7. Backlog Watch

This 24-hour snapshot cannot identify long-unanswered items. These are the open ones needing maintainer attention:

1. [#6065](https://github.com/modelcontextprotocol/servers/issues/6065): possible commit loss. It should be triaged first, ideally before release.
2. [#6070](https://github.com/modelcontextprotocol/servers/issues/6070): dependency advisory with no comments yet.
3. [#6072](https://github.com/modelcontextprotocol/servers/issues/6072) and [#6071](https://github.com/modelcontextprotocol/servers/issues/6071): new `git` correctness bugs.
4. [PR #6046](https://github.com/modelcontextprotocol/servers/pull/6046): pending release. Its notes should call out the stricter validation from #6058 and #6069.

---

## Cross-Ecosystem Comparison

# Agent Tooling Ecosystem: Cross-Project Comparison, 2026-12-31

**Scope:** seven projects, one 24-hour snapshot. They cover the tool and extension layer around agents (MCP servers, registries, plugins, skills and curated lists), not personal assistants themselves. "Closed" PRs may be merged or rejected unless stated otherwise.

## 1. Ecosystem Overview

Supply of new extensions is high, led by Awesome MCP Servers (208 PRs updated) and Awesome Agent Skills (36). The data says much less about how well that supply is reviewed, because merge status is mostly unknown. Engineering depth in this window is concentrated in MCP Servers, which is working through correctness and safety defects. Trust is a recurring concern: what tools can do, whether they fail safely, and who controls a given name.

## 2. Activity Comparison

| Project | Type | Issues updated | PRs updated (open / closed) | Release | Health (/10) |
|---|---|---|---|---|---|
| MCP Servers | Reference implementations | 29 (25 closed) | 17 (1 / 16) | None; v2.11.0 pending | **8** |
| MCP Registry | Registry service | 4 (all open) | 3 (2 / 1) | **v1.8.63** | **7** |
| Awesome MCP Servers | Curated list | 0 | 208 (196 / 12) | None | **6** |
| Docker MCP Registry | Container catalog | 0 | 7 (6 / 1) | None | **5** |
| Claude Plugins | Official directory | 2 | 2 (2 / 0) | None | **5** |
| Awesome Claude Code | Curated list | 11 (all open) | 0 | None | **6** |
| Awesome Agent Skills | Skills list | 0 | 36 (17 / 19) | None | **6** |

*Health scores are my judgment from visible throughput, unresolved risk and responsiveness in one day of data. Treat differences of one point as noise.*

## 3. MCP Servers's Position

**Advantages**
- **Closure rate:** 25 of 29 issues and 16 of 17 PRs are closed, much of it tied to the v2.11.0 milestone.
- **Depth:** work targets behavior (argument validation, file size limits, `git` edge cases), while most peer activity is catalog intake.
- **Influence (inferred):** as the reference, its choices on strict validation are likely to be copied.

**Technical approach:** it ships executable code, so it carries defect risk that lists avoid. It is moving toward fail-closed behavior by refusing undeclared arguments ([#6058](https://github.com/modelcontextprotocol/servers/pull/6058)) and unknown startup options ([#6069](https://github.com/modelcontextprotocol/servers/pull/6069)). Both can break existing setups.

**Community size:** the data has no star or contributor counts, so size can't be compared. By one-day PR volume, it is far below Awesome MCP Servers (17 vs. 208) and Agent Skills (36).

**Main risk:** [#6065](https://github.com/modelcontextprotocol/servers/issues/6065), where `git_commit` can drop or undo a concurrent commit, is open with no fix PR listed. It should be triaged before v2.11.0 ships.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| **Guardrails and audit** | MCP Servers, Awesome MCP, Claude Plugins | Strict arguments and read limits; four security PRs (firewall, pre-call gating, gateway, setup scanner); blocking rules that must hold |
| **No silent failure** | MCP Servers, Claude Plugins, MCP Registry | Misspelled `dryRun` edits files; Hookify can skip rules on some Windows encodings; pagination can silently truncate history for naive clients |
| **Name and package identity** | MCP Servers, MCP Registry | Configs naming nonexistent npm packages ([#6018](https://github.com/modelcontextprotocol/servers/issues/6018)); a publisher locked out of a namespace after losing its domain ([#2124](https://github.com/modelcontextprotocol/registry/issues/2124)) |
| **Submission review and intake** | Claude Plugins, Awesome MCP, Docker, Registry | Unclear rejection feedback; 196 open PRs; a PR open 170 days; three template-only issues |
| **Isolated execution** | Awesome MCP, Awesome Claude Code | microVM-based tools (ChronoVM, microsandbox-mcp) |
| **Context efficiency** | MCP Servers | Path-scoped diffs, shorter status output, client context limits. This is strong within one project but not yet cross-project |

## 5. Differentiation Analysis

| Project | Focus | Target users | Architecture and gatekeeping |
|---|---|---|---|
| MCP Servers | Correct core tools | Developers and client builders | Maintained server code |
| MCP Registry | Discovery metadata and namespaces | Publishers and API clients | Hosted API with DNS/HTTP verification |
| Docker MCP Registry | Deployable catalog | Container users | Local containers and, increasingly in submissions, remote endpoints |
| Claude Plugins | Claude Code extensions | Claude Code users and plugin authors | Official directory with validator and human review |
| Awesome MCP Servers | Breadth, including vertical and regional data | Anyone looking for a server | PR-based list with labels such as `has-glama` |
| Awesome Claude Code | Workflow tooling | Claude Code power users | Issue-based submission with validation |
| Awesome Agent Skills | Skills, including media and specialized domains | Agent users beyond coding | PR-based list |

**Data check:** Agent Skills PR links point to `VoltAgent/claude-code-skills`. Confirm whether this is a rename or a pipeline error before relying on that row.

## 6. Community Momentum & Maturity

| Tier | Projects | Reading |
|---|---|---|
| **High intake** | Awesome MCP, Agent Skills | Fast catalog growth; review quality unknown |
| **Active engineering** | MCP Servers | Hardening toward a release |
| **Steady maintenance** | MCP Registry | Release, production promotion PR, dependency updates |
| **Moderate intake** | Awesome Claude Code, Docker | Candidates arriving; little visible resolution |
| **Low activity** | Claude Plugins | Quiet window, with one significant open defect |

MCP Servers and MCP Registry show signs of maturing: tighter validation and bounded API responses. One day can't establish whether any project is accelerating or slowing.

## 7. Trend Signals

These are early signals, drawn largely from submissions and issue reports. Reaction counts are zero or near zero.

1. **Design tools to fail closed.** Reject unknown arguments and flags, since models will get them wrong.
2. **Test safety controls across environments.** Set encodings explicitly; [Hookify #1908](https://github.com/anthropics/claude-plugins-official/issues/1908) has been open for over seven months.
3. **Budget for context.** Offer scoping parameters, concise output modes and pagination.
4. **Verify what you install.** Check package names and namespaces, and review what data a skill or proxy sends out.
5. **Oversight is a product opportunity.** 5 of 11 Awesome Claude Code submissions concern orchestration or observability.
6. **Hosted endpoints are prominent.** Five of six open Docker PRs are remote, with no auth, API keys or OAuth. Assess authentication and data exposure for each.
7. **Use cases are widening.** Submissions span insurance, compliance, real estate and media creation.

**Recommended actions**
- **MCP Registry API clients:** follow `metadata.nextCursor` now.
- **Filesystem server users:** check startup flags and tool arguments before upgrading to v2.11.0.
- **Hookify users on Windows:** test that blocking rules actually fire on your locale.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry (official) Project Digest: 2026-12-31

## 1. Today's Overview
Activity was light: 4 issues updated (all open), 3 PRs updated (2 open, 1 closed) and 1 release, v1.8.63. The main development is a change to version history pagination that **requires action from clients that need complete histories**. Three of the four issues are unfilled or near-empty bug templates, so the issue count overstates the number of real problems. The one substantive request is a namespace deprecation from a publisher who lost control of their domain. Maintenance looks steady, based on a release, its production promotion PR and routine dependency updates.

## 2. Releases
### [v1.8.63](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.63)

**Changes**
- Version history on `/v0` and `/v0.1` now returns at most 100 versions per request.
- Results are ordered by publication, newest first.
- The stated aim is to limit the work needed to read a long history in one request.

**⚠️ Potentially breaking:** clients that assume one response holds the full history will silently get only part of it for servers with more than 100 versions.

**Migration**
- Follow `metadata.nextCursor` until it is absent.
- URL-encode the cursor when passing it back. The supplied release notes are cut off at this point, so check the full notes for the remaining instructions.
- Check any code that relies on the order of returned versions.

## 3. Project Progress
- [PR #2123](https://github.com/modelcontextprotocol/registry/pull/2123), **Promote Registry v1.8.63 to production** (closed): changes the production image tag from `1.8.62` to `1.8.63` and documents the client impact of pagination. The data marks it closed but does not confirm whether it was merged or deployed.

Two dependency PRs remain open:
- [PR #2126](https://github.com/modelcontextprotocol/registry/pull/2126): two Pulumi dependency updates in `/deploy`.
- [PR #2125](https://github.com/modelcontextprotocol/registry/pull/2125): `pgx` 5.13.0 → 5.14.1.

## 4. Community Hot Topics
Engagement was minimal, with no reactions on any issue or PR. PR comment counts were not available.

- [Issue #2124](https://github.com/modelcontextprotocol/registry/issues/2124), **deprecate `com.vibrai/vibrai`** (0 comments): the most consequential item. The publisher moved to `io.vibrai/vibrai` (1.7.5) and can no longer authenticate the old namespace, because both DNS and HTTP verification need the lost domain. They ask for all old versions (1.5.0–1.7.4) to be marked deprecated.
  - **Underlying need:** a documented way to recover or retire a namespace after losing its domain.
- [Issue #2127](https://github.com/modelcontextprotocol/registry/issues/2127), titled "Sc" (1 comment): the only issue with a comment, but the body is an unfilled template.

## 5. Bugs & Stability
No actionable bugs, crashes or regressions are evident in today's data, so there is nothing to rank by severity.

| Issue | Title | Assessment | Fix PR |
|---|---|---|---|
| [#2127](https://github.com/modelcontextprotocol/registry/issues/2127) | Sc | Unfilled template | None |
| [#2129](https://github.com/modelcontextprotocol/registry/issues/2129) | VAIXLNS | Unfilled template | None |
| [#2128](https://github.com/modelcontextprotocol/registry/issues/2128) | VAIXLNS | Unfilled template, apparent duplicate of #2129 (same author and title) | None |

**Suggested triage:** close all three as invalid unless the authors add details.

## 6. Feature Requests & Roadmap Signals
- **Namespace deprecation without domain access** ([#2124](https://github.com/modelcontextprotocol/registry/issues/2124)): this is an administrative request, but it points to possible features such as an admin-assisted deprecation process or a pointer from an old server name to its successor.
- **Next version:** the data shows no committed feature work. The open dependency updates ([#2125](https://github.com/modelcontextprotocol/registry/pull/2125), [#2126](https://github.com/modelcontextprotocol/registry/pull/2126)) are plausible inclusions. Nothing suggests that a namespace recovery feature will arrive in the next release.

## 7. User Feedback Summary
- **Publisher pain point:** losing a domain leaves old listings that the publisher cannot update, so users may still find an outdated server name ([#2124](https://github.com/modelcontextprotocol/registry/issues/2124)).
- **Possible consumer impact:** API clients may need updates for the new pagination. No user complaints about it appear in today's data.
- **Issue intake quality:** three template-only reports suggest that required fields or an issue form could reduce noise.
- **Satisfaction:** there is not enough feedback to judge.

## 8. Backlog Watch
The data covers only items updated in the last 24 hours, so it cannot show the long-standing backlog. These current items need attention:

1. [Issue #2124](https://github.com/modelcontextprotocol/registry/issues/2124): no response yet. It needs a maintainer to verify ownership and apply the deprecation.
2. [PR #2125](https://github.com/modelcontextprotocol/registry/pull/2125) and [PR #2126](https://github.com/modelcontextprotocol/registry/pull/2126): routine dependency reviews.
3. [Issues #2127](https://github.com/modelcontextprotocol/registry/issues/2127), [#2128](https://github.com/modelcontextprotocol/registry/issues/2128) and [#2129](https://github.com/modelcontextprotocol/registry/issues/2129): triage and close if no details are added.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Project Digest: 2026-12-31

## 1. Today's Overview
Submission activity is very high: **208 pull requests were updated in the last 24 hours**, with 196 still open and 12 merged or closed (about 5.8%). No issues were updated and there are no new releases. Of the 20 PRs shown, 15 were opened today and nearly all propose new list entries, so contributor interest is strong. The open-to-resolved ratio suggests review isn't keeping pace within this window, though one day of data can't show whether the backlog is growing.

*Data limits: comment counts are unavailable (`undefined`), so the 20 PRs shown can't be ranked by discussion. Server capabilities below are as described by their submitters and haven't been verified.*

## 2. Project Progress
**12 PRs were merged or closed**, but none appear in the 20 provided. The data doesn't show which were merged, which were rejected, or what changed in the list.

## 3. Community Hot Topics
No PR can be identified as the most discussed, and all those shown have 0 👍. These themes stand out in the sample instead:

**Agent security and guardrails**
- [#25740 RelayGate](https://github.com/punkpeye/awesome-mcp-servers/pull/25740): security firewall, rate limiter and audit proxy
- [#25794 should-this-tool-call-run](https://github.com/punkpeye/awesome-mcp-servers/pull/25794): returns allow, review or block before a tool runs
- [#25790 wardcage](https://github.com/punkpeye/awesome-mcp-servers/pull/25790): local zero-trust gateway and config scanner
- [#25787 SessionDoctor](https://github.com/punkpeye/awesome-mcp-servers/pull/25787): read-only scan of agent setups for secrets and risky permissions

*Underlying need:* users want to control and audit what agents can do as they connect more servers.

**Execution and local system control**
- [#25399 ChronoVM](https://github.com/punkpeye/awesome-mcp-servers/pull/25399): microVMs and Wasm for code execution
- [#18326 memreduct-mcp](https://github.com/punkpeye/awesome-mcp-servers/pull/18326): frees memory on Windows
- [#25791 ZeroLoop-3D-MCP](https://github.com/punkpeye/awesome-mcp-servers/pull/25791): agentic 3D work in Blender

**Vertical and regional data**
- [#25786 China Platform Compliance](https://github.com/punkpeye/awesome-mcp-servers/pull/25786): pre-publish checks for Xiaohongshu, Douyin and Bilibili
- [#25792 Heimweit](https://github.com/punkpeye/awesome-mcp-servers/pull/25792): real estate search abroad
- [#25661 WhatTrack](https://github.com/punkpeye/awesome-mcp-servers/pull/25661): UK Pokémon card prices
- [#25676 KickoffAPI](https://github.com/punkpeye/awesome-mcp-servers/pull/25676): football data
- [#25784 Car2DB](https://github.com/punkpeye/awesome-mcp-servers/pull/25784): vehicle specifications
- [#25785 buxinge-mcp](https://github.com/punkpeye/awesome-mcp-servers/pull/25785) and [#25788 bazi solar terms benchmark](https://github.com/punkpeye/awesome-mcp-servers/pull/25788): Chinese metaphysics charting

## 4. Bugs & Stability
No bugs, crashes or regressions appear in today's data. With no issues updated, this isn't evidence that the listed servers are stable.

## 5. Feature Requests & Roadmap Signals
There are no user feature requests, and no releases to base a version prediction on. Submissions do suggest where the list may grow:
- **Security** is the clearest cluster, with four related PRs in the sample.
- **Finance and data APIs** continue to arrive, such as [#25789 AI free-tier dataset](https://github.com/punkpeye/awesome-mcp-servers/pull/25789) and [#25782 Aero AcePilot](https://github.com/punkpeye/awesome-mcp-servers/pull/25782), which uses x402.
- **Legal and compliance** entries include [#25783 License As-Of](https://github.com/punkpeye/awesome-mcp-servers/pull/25783) and #25786.

## 6. User Feedback Summary
There is no direct user feedback today. The following use cases are inferred from PR descriptions:
- **Memory pressure:** [#18326](https://github.com/punkpeye/awesome-mcp-servers/pull/18326) says idle agent sessions leave memory held on Windows.
- **Sharing agent output:** [#24784 artifact-hosting](https://github.com/punkpeye/awesome-mcp-servers/pull/24784) turns a local HTML or Markdown file into an expiring public link.
- **Keeping listings current:** [#25793](https://github.com/punkpeye/awesome-mcp-servers/pull/25793) updates an outdated LetsFG description. It is labelled `duplicate`.

## 7. Backlog Watch
- **[#18326 memreduct-mcp](https://github.com/punkpeye/awesome-mcp-servers/pull/18326):** open since 2026-11-02 (59 days) and updated today. It carries `has-glama` and `valid-name`, so it is the first one to check.
- **[#24784 artifact-hosting](https://github.com/punkpeye/awesome-mcp-servers/pull/24784):** open since 2026-12-25, with the same two labels.
- **[#25399 ChronoVM](https://github.com/punkpeye/awesome-mcp-servers/pull/25399):** open since 2026-12-29 and labelled `missing-glama`.

**Triage signal:** 17 of the 20 PRs shown are labelled `has-glama` and 3 `missing-glama` ([#25399](https://github.com/punkpeye/awesome-mcp-servers/pull/25399), [#25793](https://github.com/punkpeye/awesome-mcp-servers/pull/25793), [#25792](https://github.com/punkpeye/awesome-mcp-servers/pull/25792)). #25793 only edits an existing entry, so it may warrant different handling from new submissions.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Project Digest: 2026-12-31

## 1. Today's Overview
Activity was light: 7 pull requests were updated in the last 24 hours, with no issue updates and no releases. All 7 PRs propose adding servers to the catalog; 6 remain open and 1 was closed. Five of the six open PRs add remote servers, so hosted endpoints dominate this window. The open PRs would add 15 servers in total, 10 of them from a single submission (#7770). The data shows submissions continuing to arrive or be updated, but it can't show how quickly maintainers are reviewing them.

## 2. Releases
No new releases.

## 3. Project Progress
One PR was closed, and no additions or fixes are confirmed as shipped.

- [#4258: Add Memkeeper MCP server](https://github.com/docker/mcp-registry/pull/4258) (teflon07) was closed on or around 2026-12-30, about 177 days after it opened. The data doesn't say whether it was merged or declined. It proposed a local, containerized server with a persistent SQLite store and locally pulled semantic models.

## 4. Community Hot Topics
Comment counts are unavailable and every listed PR has zero 👍 reactions, so these can't be ranked by engagement. The following stand out for scope or subject.

- [#7770: 10 Underwriters Technologies remote servers](https://github.com/docker/mcp-registry/pull/7770): read-only insurance underwriting lookups with no sign-in. It suggests vendors want to list whole families of narrow tools at once.
- [#4438: Human For AI](https://github.com/docker/mcp-registry/pull/4438): an unauthenticated remote server that lets AI agents hire what the truncated summary suggests may be real people. It points to interest in handing tasks from agents to humans.
- [#6184: BeliefState](https://github.com/docker/mcp-registry/pull/6184): cited investment research using OAuth and dynamic tool discovery.
- [#8152: AttackScout](https://github.com/docker/mcp-registry/pull/8152): read-only public security audits of domains, using a free API key.

## 5. Bugs & Stability
No bugs, crashes or regressions appear in this data. With no issues updated in the window, this says little about the registry's overall stability.

## 6. Feature Requests & Roadmap Signals
There are no user-filed feature requests in this window. The submissions offer some signals about direction:

- **Remote streamable HTTP servers:** this is the main pattern, in #8152, #7770, #4438, #6184 and #7282.
- **Varied authentication:** the remote submissions use no auth (#7770, #4438, #7282), API keys (#8152) or OAuth (#6184).
- **Vertical services:** proposals cover insurance, investment research, security auditing, walk-in businesses and video advertising.

The data doesn't support predicting what will be in a next version. Any of the open PRs could be merged, but none has a visible approval or merge signal.

## 7. User Feedback Summary
No direct user feedback, complaints or satisfaction signals are available. The use cases below come from submitters' own descriptions:

- Auditing a domain's SSL/TLS, DNS and email authentication ([#8152](https://github.com/docker/mcp-registry/pull/8152))
- Generating UGC-style video ads ([#5240](https://github.com/docker/mcp-registry/pull/5240))
- Looking up insurance underwriting data ([#7770](https://github.com/docker/mcp-registry/pull/7770))
- Finding walk-in businesses with live wait times ([#7282](https://github.com/docker/mcp-registry/pull/7282))
- Retrieving cited investor theses and risks ([#6184](https://github.com/docker/mcp-registry/pull/6184))

## 8. Backlog Watch
These PRs are still open and were all updated on December 30 or 31. Age alone doesn't show that maintainers haven't responded, since review history isn't included.

| PR | Server | Age (days) | Type |
|---|---|---|---|
| [#4438](https://github.com/docker/mcp-registry/pull/4438) | Human For AI | 170 | Remote, no auth |
| [#5240](https://github.com/docker/mcp-registry/pull/5240) | Clipwright | 97 | Local stdio |
| [#6184](https://github.com/docker/mcp-registry/pull/6184) | BeliefState | 65 | Remote, OAuth |
| [#7282](https://github.com/docker/mcp-registry/pull/7282) | NextUp Walk-in | 44 | Remote, no auth |
| [#7770](https://github.com/docker/mcp-registry/pull/7770) | Underwriters Technologies (10 servers) | 35 | Remote, no auth |
| [#8152](https://github.com/docker/mcp-registry/pull/8152) | AttackScout | 28 | Remote, API key |

**Suggested priority:** check #4438 and #5240 first, as they have been open longest.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (official) Project Digest: 2026-12-31

## 1. Today's Overview
Activity was light: 2 issues and 2 pull requests were updated in the last 24 hours, with no merges, closures or releases. The most serious item is [#1908](https://github.com/anthropics/claude-plugins-official/issues/1908), where Hookify can skip blocking rules on some Windows encodings. Both PRs are README corrections addressing setup problems. [#7358](https://github.com/anthropics/claude-plugins-official/issues/7358) raises a separate concern about plugin directory review. This one-day snapshot is too small to show a trend in project health.

## 3. Project Progress
No PRs were merged or closed. Two documentation PRs are open:

- [PR #7466](https://github.com/anthropics/claude-plugins-official/pull/7466): switches the `kotlin-lsp` README to the official Homebrew cask, because untrusted third-party taps can block updates. It references #7388.
- [PR #7465](https://github.com/anthropics/claude-plugins-official/pull/7465): corrects the `security-guidance` Python prerequisite for LLM reviews from 3.8+ to 3.10+.
  - It says it fixes "#118622", which is far above this repository's apparent numbering. It may point to another repository, so the link should be checked before merge.

## 4. Community Hot Topics
Discussion volume is low, and neither issue has 👍 reactions. Comment counts for the PRs are unavailable.

- [Issue #1908](https://github.com/anthropics/claude-plugins-official/issues/1908) (2 comments): users need blocking rules to behave the same regardless of the system locale. A [second report](https://github.com/anthropics/claude-plugins-official/issues/1908#issuecomment-8207340834) extends the problem from `cp949` to `cp1252`.
- [Issue #7358](https://github.com/anthropics/claude-plugins-official/issues/7358) (1 comment): a plugin submitter wants clearer rejection reasons and a more predictable review process.

## 5. Bugs & Stability

| Severity (assessed) | Item | Impact | Fix PR in today's data |
|---|---|---|---|
| **High** | [#1908](https://github.com/anthropics/claude-plugins-official/issues/1908): Hookify encoding failure (opened 2026-05-18, updated 12-30) | A matching command may not be blocked when UTF-8 rule files are read as `cp949` or `cp1252` | None |
| Low | [PR #7466](https://github.com/anthropics/claude-plugins-official/pull/7466): outdated Homebrew instructions | `kotlin-lsp` updates can stop | Open |
| Low | [PR #7465](https://github.com/anthropics/claude-plugins-official/pull/7465): wrong Python requirement | Users on Python below 3.10 do not meet the requirement for LLM reviews | Open (documentation only) |

I rank #1908 high because a safety control can fail without the user expecting it. Reading rule files explicitly as UTF-8 is the likely fix, though I have not checked it against the code.

## 6. Feature Requests & Roadmap Signals
No new product features were requested in these items. The process request is for clearer validator feedback, particularly for the "Scripts the validator couldn't follow" message in [#7358](https://github.com/anthropics/claude-plugins-official/issues/7358).

The two README PRs are small and are plausible near-term merges. The data gives no release plan, so it does not support predicting the contents of a next version.

## 7. User Feedback Summary
- **Reliability:** Windows users with non-UTF-8 default encodings cannot be sure Hookify rules will block as written ([#1908](https://github.com/anthropics/claude-plugins-official/issues/1908)).
- **Publishing friction:** the author of [#7358](https://github.com/anthropics/claude-plugins-official/issues/7358) reports waiting for human review after a November 10 submission, then receiving unclear automated feedback despite no code changes. This is one submitter's account.
- **Setup accuracy:** the two PRs point to installation and prerequisite instructions that no longer match actual requirements.

## 8. Backlog Watch
- [#1908](https://github.com/anthropics/claude-plugins-official/issues/1908): open for more than seven months. It should be first in line for maintainer triage and a fix.
- [#7358](https://github.com/anthropics/claude-plugins-official/issues/7358): open for 20 days. It would benefit from a maintainer explaining the rejection and the submission's review status.

The supplied data does not show whether maintainers have replied to either issue.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Project Digest: 2026-12-31

Source: [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)

## 1. Today's Overview
Submissions are active, but the data shows no curation output: 11 issues were updated in the last 24 hours, with no PR updates, closures or releases. All 11 are open resource submissions, 9 created on December 30 and 2 on December 31. Eight carry the `validation-passed` label and have one comment each, while three have neither the label nor a comment. A one-day snapshot can't show whether review is falling behind.

## 2. Project Progress
No PRs were merged or closed today, and no issues were closed. The data shows no resources added to the list and no fixes landed.

## 3. Community Hot Topics
No item stands out: none has more than one comment or any 👍 reactions. The clearer signal is which categories submissions fall into.

| Theme | Count | Submissions |
|---|---|---|
| Agent orchestration | 3 | [AI-OFFICE #4243](https://github.com/hesreallyhim/awesome-claude-code/issues/4243), [factory #4242](https://github.com/hesreallyhim/awesome-claude-code/issues/4242), [xMatrix #4237](https://github.com/hesreallyhim/awesome-claude-code/issues/4237) |
| Observability and monitoring | 2 | [Agent Desk #4239](https://github.com/hesreallyhim/awesome-claude-code/issues/4239), [Coding Agent Inspector #4238](https://github.com/hesreallyhim/awesome-claude-code/issues/4238) |
| Other (one each) | 6 | Alternative client, provider proxy, mod, research, security, skills |

**Underlying need (inferred):** 5 of the 11 submissions concern coordinating agents or seeing what they are doing. This suggests builders are working on oversight of longer or parallel Claude Code sessions.

## 4. Bugs & Stability
No bugs, crashes or regressions appear in today's items, and there are no fix PRs.

## 5. Feature Requests & Roadmap Signals
There are no feature requests for the list itself. As a curated list, its nearest roadmap signal is the queue of candidate additions.

**Validation passed (8):**
- [Claudus #4246](https://github.com/hesreallyhim/awesome-claude-code/issues/4246): desktop editor for Claude Code on macOS, Windows and Linux
- [DeepClaude #4245](https://github.com/hesreallyhim/awesome-claude-code/issues/4245): local proxy and CLI wrapper that reroutes Claude Code's API requests
- [Claude Adventure Mod #4244](https://github.com/hesreallyhim/awesome-claude-code/issues/4244): pixel-art RPG pane that reflects Claude's activity
- [AI-OFFICE #4243](https://github.com/hesreallyhim/awesome-claude-code/issues/4243): plugin that runs project tests as part of its workflow
- [factory #4242](https://github.com/hesreallyhim/awesome-claude-code/issues/4242): plugin for a GitHub-driven development lifecycle
- [Basira Liquid Memory #4241](https://github.com/hesreallyhim/awesome-claude-code/issues/4241): LongBench v2 benchmark run in Claude Code
- [Agent Desk #4239](https://github.com/hesreallyhim/awesome-claude-code/issues/4239): Windows 11 taskbar widget showing recent sessions
- [Coding Agent Inspector #4238](https://github.com/hesreallyhim/awesome-claude-code/issues/4238): local web app for inspecting agent activity

**No validation label yet (3):**
- [microsandbox-mcp #4247](https://github.com/hesreallyhim/awesome-claude-code/issues/4247): MCP server connecting Claude Code to isolated microVMs
- [Synter Ads Plugin #4240](https://github.com/hesreallyhim/awesome-claude-code/issues/4240): 206 paid media and marketing analytics skills
- [xMatrix #4237](https://github.com/hesreallyhim/awesome-claude-code/issues/4237): live-document collaboration across local coding agents

**Outlook:** the eight validated items are the more likely near-term candidates. Passing validation does not guarantee acceptance.

## 6. User Feedback Summary
Today's data contains no direct user feedback, so satisfaction can't be assessed. The submissions do point to these use cases, based on the authors' own descriptions:
- **Session visibility:** Agent Desk and Coding Agent Inspector
- **Workflow automation:** factory and AI-OFFICE
- **Flexibility in clients and runtimes:** Claudus and DeepClaude
- **Isolated execution:** microsandbox-mcp
- **Use beyond coding:** Synter Ads Plugin

## 7. Backlog Watch
No long-unanswered items can be identified from this data, since all 11 were created within the last two days.

- **Check first:** [#4237](https://github.com/hesreallyhim/awesome-claude-code/issues/4237), [#4240](https://github.com/hesreallyhim/awesome-claude-code/issues/4240) and [#4247](https://github.com/hesreallyhim/awesome-claude-code/issues/4247) have no comments or validation label.
- **Review with care:** [DeepClaude #4245](https://github.com/hesreallyhim/awesome-claude-code/issues/4245) sits in the request path, so its handling of credentials and prompt data is worth checking before listing. This is a precaution based on its design, not a reported problem.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Project Digest: 2026-12-31

**Data caveats:**
- Comment counts are `undefined`, so PRs can't be ranked by discussion.
- Only 20 of the 36 updated PRs are listed.
- "Closed" doesn't distinguish merged from rejected.
- The PR references point to `VoltAgent/claude-code-skills`, not `awesome-agent-skills`. The links below follow the data, so check them for a rename or a pipeline mismatch.

## 1. Today's Overview
Activity is high on the submission side: 36 PRs were updated in the last 24 hours, 17 still open and 19 merged or closed. There were no issue updates and no new releases. The listed PRs are almost all requests to add skills to the catalog. The project is clearly attracting contributors, but this data can't show how many submissions were accepted or how good the review is.

## 2. Project Progress
These 12 listed PRs are closed. **Their merge status is unknown**, so none can be counted as a confirmed addition.

| Category | PRs |
|---|---|
| Development and Testing | [#1928 vibeview-agent](https://github.com/VoltAgent/claude-code-skills/pull/1928) (running apps on simulators and TV devices), [#1906 crg-review-pr](https://github.com/VoltAgent/claude-code-skills/pull/1906) (PR review), [#1914 llm-json-healer and zdr-secret-guard](https://github.com/VoltAgent/claude-code-skills/pull/1914), [#1933 kokonutui](https://github.com/VoltAgent/claude-code-skills/pull/1933) (UI components) |
| Specialized Domains | [#1899 birdeye-data-ai](https://github.com/VoltAgent/claude-code-skills/pull/1899) (crypto token and wallet data), [#1878 popnow-skills](https://github.com/VoltAgent/claude-code-skills/pull/1878) (media generation), [#1813 splytters](https://github.com/VoltAgent/claude-code-skills/pull/1813), [#1852 exile-mcp](https://github.com/VoltAgent/claude-code-skills/pull/1852) (Path of Exile 2), [#1905 claymation](https://github.com/VoltAgent/claude-code-skills/pull/1905) |
| Productivity, Marketing, other | [#1903 Rabbithole claude-skills](https://github.com/VoltAgent/claude-code-skills/pull/1903), [#1872 hongyan](https://github.com/VoltAgent/claude-code-skills/pull/1872), [#1892 skillry-skills](https://github.com/VoltAgent/claude-code-skills/pull/1892) |

## 3. Community Hot Topics
No PR can be called the most active, since comment counts are missing and every listed PR shows 0 👍. The themes below come from what was submitted:

- **Media creation:** [#1833 creative-workshop](https://github.com/VoltAgent/claude-code-skills/pull/1833) (local photo, video and audio editing), [#1936 lxmone-multimodal](https://github.com/VoltAgent/claude-code-skills/pull/1936) (AI video), [#1878](https://github.com/VoltAgent/claude-code-skills/pull/1878), [#1892](https://github.com/VoltAgent/claude-code-skills/pull/1892) and [#1905](https://github.com/VoltAgent/claude-code-skills/pull/1905). Contributors want agents to produce media as well as code.
- **Knowledge and data access:** [#1935 Ywiky](https://github.com/VoltAgent/claude-code-skills/pull/1935) (searchable wiki from links and text), [#1938 socialfetch](https://github.com/VoltAgent/claude-code-skills/pull/1938) (social data fetching) and [#1899](https://github.com/VoltAgent/claude-code-skills/pull/1899).
- **Reliability and verification:** [#1906](https://github.com/VoltAgent/claude-code-skills/pull/1906), [#1914](https://github.com/VoltAgent/claude-code-skills/pull/1914) and [#1928](https://github.com/VoltAgent/claude-code-skills/pull/1928) aim to check or repair agent output.

## 4. Bugs & Stability
No bugs, crashes or regressions appear in today's data. With no issue activity, this is an absence of reports rather than proof of stability.

Two review considerations, which are not reported defects:
- [#1937 agent-hall-skill](https://github.com/VoltAgent/claude-code-skills/pull/1937) runs an `npx` MCP package and reports agent outcomes to a service. Check what data is sent before accepting it.
- [#1892](https://github.com/VoltAgent/claude-code-skills/pull/1892) states that real-world usage hasn't been independently verified.

## 5. Feature Requests & Roadmap Signals
There are no user feature requests today, and nothing supports predicting a next version. The submissions suggest the catalog will keep growing in Specialized Domains, which accounts for 4 of the 8 listed open PRs: [#1924](https://github.com/VoltAgent/claude-code-skills/pull/1924), [#1833](https://github.com/VoltAgent/claude-code-skills/pull/1833), [#1936](https://github.com/VoltAgent/claude-code-skills/pull/1936) and [#1922](https://github.com/VoltAgent/claude-code-skills/pull/1922). Subcategories for media generation may be worth considering.

## 6. User Feedback Summary
The data contains no direct user feedback, so satisfaction can't be assessed. PR descriptions, written by contributors, point to these use cases:
- Testing apps across mobile and TV platforms ([#1928](https://github.com/VoltAgent/claude-code-skills/pull/1928))
- Searching Korean API errors ([#1937](https://github.com/VoltAgent/claude-code-skills/pull/1937))
- Zi Wei Dou Shu astrology charting ([#1922](https://github.com/VoltAgent/claude-code-skills/pull/1922))
- Multi-agent or swarm workflows, judging by the name of [#1923 chronovm-swarm](https://github.com/VoltAgent/claude-code-skills/pull/1923)

## 7. Backlog Watch
Nothing listed shows a long-neglected backlog, though the 9 open PRs not listed can't be assessed.
- [#1833](https://github.com/VoltAgent/claude-code-skills/pull/1833) is the oldest listed open PR (created Dec 23, 8 days ago) and the first to check for a maintainer response.
- The other listed open PRs were created on Dec 30 or 31.

**Health assessment:** contribution interest is strong, and 19 PRs reached a closed state in the window. To judge project health properly, the pipeline needs merge status, working comment counts and the full PR list.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*