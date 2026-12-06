# MCP Ecosystem Digest 2026-12-07

> Issues: 8 | PRs: 0 | Projects covered: 7 | Generated: 2026-12-06 16:06 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest — 2026-12-07

## 1. Today's Overview
Activity is low and issue-only: 8 issues were updated in the last 24h, all open, with no PRs updated, no merges and no releases. Most of the traffic is test-coverage proposals. Five of the eight come from a single author (reservoir-cmyk), who is filing hardening tasks for the `memory`, `sequentialthinking` and `everything` servers. Two issues are real defects, one in `filesystem` and one a flaky Windows CI test in `memory`. Engagement is thin: only 2 of the 8 issues have any comments, and none has reactions. The project looks stable, but nothing is moving through review today.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed in the window, and no issues were closed, so nothing advanced today. Several issues reference `v2` and the "Modern (2026-07-28)" protocol era, which suggests ongoing v2 work. Today's data shows no PR flow for it.

## 4. Community Hot Topics
Comment counts are very low, so "hot" here is relative:
- [#5829](https://github.com/modelcontextprotocol/servers/issues/5829) (filesystem `edit_file` mixed line endings): 1 comment. It is the only user-facing bug with discussion.
- [#5819](https://github.com/modelcontextprotocol/servers/issues/5819) (memory Windows CI flake): 1 comment, opened by cliffhall, who appears to be a maintainer.
- The other 6 issues have 0 comments. This includes the batch of test proposals, [#5830](https://github.com/modelcontextprotocol/servers/issues/5830)–[#5834](https://github.com/modelcontextprotocol/servers/issues/5834), and the git-server discussion [#5835](https://github.com/modelcontextprotocol/servers/issues/5835).

The underlying need is predictable edge-case behavior: exact-limit semantics, literal string handling, and file-format fidelity.

## 5. Bugs & Stability
In order of severity:
1. **[#5829](https://github.com/modelcontextprotocol/servers/issues/5829), filesystem `edit_file` (v2):** In a file with mixed line endings, `edit_file` rewrites the endings of lines that no edit touched. The returned diff also doesn't show the change. This is silent data modification and the most serious item today. It was reported against 2.4.2 (npm) and v2/main at a399368. No fix PR is linked.
2. **[#5819](https://github.com/modelcontextprotocol/servers/issues/5819), memory file-lock hand-off test:** The test "fails the acquisition on Windows once a live lock cannot be put back…" fails intermittently on Windows CI. This affects CI reliability, not users directly. It relates to the earlier hand-off work in #5565. No fix PR is linked.

## 6. Feature Requests & Roadmap Signals
- [#5835](https://github.com/modelcontextprotocol/servers/issues/5835) proposes opt-in, content-free diff inventories for the `git` server, such as name-only and stat output with reproducible CLI evidence. It compares against `cyanheads/git-mcp-server`, which exposes `nameOnly` and `stat`. It is a discussion item with no maintainer response yet, so it is unlikely to land in the next version.
- The test-coverage issues [#5830](https://github.com/modelcontextprotocol/servers/issues/5830), [#5831](https://github.com/modelcontextprotocol/servers/issues/5831), [#5832](https://github.com/modelcontextprotocol/servers/issues/5832), [#5833](https://github.com/modelcontextprotocol/servers/issues/5833) and [#5834](https://github.com/modelcontextprotocol/servers/issues/5834) are low-risk. They are the most likely to be accepted quickly if the author submits PRs. They cover:
  - at-limit size caps in `everything`
  - search and delete edge cases in `memory`
  - odd file shapes in `memory` (BOM, CRLF, zero-width characters)
  - eviction versus branch and revision references in `sequentialthinking`
  - literal-string handling in `sequentialthinking`

## 7. User Feedback Summary
- File-editing users expect byte-faithful edits. They don't expect line endings to change outside the edited region, and they expect the diff output to be accurate (#5829).
- Windows users and contributors run into platform-specific locking and CI flakiness in `memory` (#5819).
- Contributors want documented limits and semantics ("exceed", "exact match", "stored order") backed by tests. This points to a perceived gap between the docs and the tested behavior.
- No satisfaction or dissatisfaction signals appear beyond these defects.

## 8. Backlog Watch
- **Needs attention:** #5829 is a data-integrity bug in a widely used server and needs triage and a fix owner.
- **Needs attention:** #5819 is a flaky CI test that will keep adding noise until it's fixed or quarantined.
- **Awaiting a maintainer response:** #5830–#5835 have 0 comments. They are new (created 2026-12-06), so they aren't stale yet. A maintainer should say whether the five test-hardening issues should be consolidated or submitted as PRs. Maintainers should also decide whether #5835 fits the `git` server's scope.
- The data covers only the last 24h, so older long-unanswered items can't be assessed here.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: MCP and Agent Extension Ecosystem (2026-12-07)

Scope note: this is a 24-hour snapshot. Health scores (1–10) are my own judgment from throughput, defect handling and review responsiveness. They aren't in the source data. Comment counts were missing for several projects.

## 1. Ecosystem Overview
The ecosystem around Claude Code and MCP is now mostly a distribution layer: registries, catalogs, curated lists and plugin marketplaces. Contributor volume is high, with 166 PRs on Awesome MCP Servers, 50 on Docker MCP Registry and 25 issues on Awesome Claude Code. Review and merge capacity lags far behind submission volume nearly everywhere. Only the official Registry shipped code (2 releases). The reference servers repo had no PR flow. Remote, OAuth-based MCP servers and installable skills are the dominant submission types.

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Releases | Health (1–10) | Note |
|---|---|---|---|---|---|
| MCP Servers (reference) | 8 (all open) | 0 | None | 5 | No PR flow; one data-integrity bug unowned |
| MCP Registry (official) | 1 | 7 (4 open, 3 closed) | v1.8.22, v1.8.23 | 8 | Fast cadence; stale #1404 (about 5 months) |
| Awesome MCP Servers | 0 | 166 (158 open, 8 closed) | None | 5 | About 5% closed; review backlog |
| Docker MCP Registry | 2 | 50 (49 open, 1 closed) | None | 5 | Review is the bottleneck; OAuth docs gap |
| Claude Plugins (official) | 4 | 6 (3 closed) | None | 6 | Windows bugs and stale bot PRs; 2 spam issues |
| Awesome Claude Code | 25 (18 open, 7 closed) | 0 (PRs restricted) | None | 7 | Automated validation works; human review is the bottleneck |
| Awesome Agent Skills | 0 | 10 (all open) | None | 5 | Zero merges; intake outpaces review |

## 3. MCP Servers' Position

**Advantages**
- It is the reference implementation. Other projects in this set depend on its protocol semantics, and its issues refer to the v2 / "Modern (2026-07-28)" protocol era.
- Its reported problems are about behavior (exact-limit semantics, file-format fidelity), not catalog hygiene. That points to a code-quality focus the list-style repos don't share.

**Technical approach differences**
- It ships code: first-party servers (`filesystem`, `memory`, `git`, `everything`, `sequentialthinking`). Peers mostly host metadata (Registry, Docker, awesome lists) or distribute packages (Plugins, Skills).
- The Registry enforces submission rules in code (v1.8.23 requires a package, remote or HTTPS `websiteUrl`). The servers repo relies on tests and maintainer judgment.

**Community size and responsiveness**
- It is the smallest by volume: 8 issues and 0 PRs, against 166 PRs on Awesome MCP Servers and 50 on Docker.
- Only 2 of its 8 issues had comments, and none were closed. Five of the eight come from one author, so the activity is narrow and not a broad signal.
- The most serious open item is #5829, where `edit_file` silently rewrites line endings on untouched lines. It has no fix PR.

**Position:** the technical anchor of the ecosystem, but today's responsiveness is the weakest among the projects that ship code. The Registry shows faster maintainer action.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| Remote MCP with OAuth | Docker MCP Registry, Awesome MCP Servers, Awesome Agent Skills, Registry | OAuth 2.1, PKCE, dynamic client registration (DCR) and RFC 9728. Docker #7555 shows a documentation gap. |
| Listing quality gates | Registry, Awesome MCP Servers, Awesome Claude Code | Registry install-option and PyPI checks; `missing-glama`, `valid-name` labels; issue-form `validation-passed` states |
| Persistent agent memory | Awesome MCP Servers (#18285, #21932), Awesome Claude Code (#3897, #3895), MCP Servers (`memory` hardening) | Auditable, persistent memory |
| Supply-chain security and attestation | Registry (#1404 scan receipts, #1941 URL hardening), Plugins (#7301, #7310), Agent Skills (trust review of remote MCP links) | Secret detection, URL validation, attestations |
| Windows and cross-platform parity | MCP Servers (#5819, #5829), Plugins (#6966, #7309) | Encoding, file locks, line endings, theme rendering |
| Human-in-the-loop safety | Awesome MCP Servers (#21933 preview plus approval token), Awesome Claude Code (x402 payment guardrails) | Approval-gated writes and payments |

## 5. Differentiation Analysis

| Project | Focus | Target users | Architecture |
|---|---|---|---|
| MCP Servers | Reference servers and protocol behavior | Server authors, integrators | Source code and tests |
| MCP Registry | Authoritative publish and discovery API | Publishers, client builders | Versioned service with a validation and sweep pipeline |
| Awesome MCP Servers | Broad, human-curated MCP list | Developers browsing | Markdown list with label-based CI rules |
| Docker MCP Registry | Container and remote server catalog | Docker users, vendors | YAML entries, `type: remote` and Docker-built |
| Claude Plugins (official) | First-party plugin marketplace | Claude Code users | Plugins with automated SHA-bump PRs |
| Awesome Claude Code | Curated Claude Code resources | Claude Code power users | Issue-form intake with a bot (PRs restricted) |
| Awesome Agent Skills | Agent-agnostic skills list | Multi-agent users (Codex, Cursor, Claude) | PR-based list |

The main split is between projects that **distribute** (the lists and catalogs), projects that **govern** (the Registry) and the project that **implements** (the servers repo).

## 6. Community Momentum & Maturity

- **Rapid iteration:** MCP Registry. It shipped two releases in one day with data-quality tightening.
- **High intake, throttled review:** Awesome MCP Servers, Docker MCP Registry, Awesome Agent Skills. All three have large open queues and almost no closures.
- **Automated and stable:** Awesome Claude Code. Intake runs through a bot, and 13 of 18 open items are `validation-passed`.
- **Maintenance mode or stalled:** MCP Servers (no PRs, no merges, no closures) and Claude Plugins (aging bot PRs, a bug open over 5 weeks with a known one-line fix).

This is a single day of data, so "stalled" may just reflect a quiet window.

## 7. Trend Signals
1. **MCP is moving from developer tooling into business and consumer domains.** Examples are sales, e-commerce, contracts, health and finance servers. Expect catalogs to need better categorization and quality gates.
2. **Remote, OAuth-based servers are overtaking local stdio servers in catalog submissions.** Server developers should plan for OAuth 2.1, PKCE and DCR. Docker's missing OAuth documentation is an adoption risk.
3. **Registries are enforcing "installable or reachable" listings.** The Registry's new rule means repo-only entries now fail validation, so publishers should check their metadata.
4. **Skills are bundling with MCP servers and spreading to non-coding fields.** This includes biotech, urban analytics, SEO and project management. Agent-agnostic skills (Claude Code, Codex, Cursor) are in demand.
5. **Security tooling is becoming a first-class need.** The signals are scan receipts, URL hardening, secret detection and trust review of hosted MCP endpoints.
6. **Byte-faithful behavior and Windows support are now expected.** #5829 and #5819 show users expect no silent modification of data and parity across platforms.
7. **Review capacity, not supply, limits growth.** For developers, relying on automation (labels, issue forms, validation) will get listings through faster than waiting for human review.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry Digest, 2026-12-07

Repo: modelcontextprotocol/registry

## 1. Today's Overview
Activity is moderate and release-driven. The data shows 1 active issue, 7 PRs updated (4 open, 3 closed) and 2 releases (v1.8.22 and v1.8.23) in the last 24 hours. Maintainer @rdimitrov cut two releases in quick succession and opened the production promotion for v1.8.23. The release work focuses on submission validation and sweep quality. One external contributor fix (#1951) is waiting for review. Overall health is good: a fast release cadence, with no crashes or regressions reported.

## 2. Releases

**[v1.8.23](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.23)**
- Promotes v1.8.22 to production ([#1952](https://github.com/modelcontextprotocol/registry/pull/1952)).
- Flags active listings with unavailable PyPI release files ([#1953](https://github.com/modelcontextprotocol/registry/pull/1953)).
- Requires a package, a remote endpoint, or a valid HTTPS website URL on submissions ([#1954](https://github.com/modelcontextprotocol/registry/pull/1954)). The release notes are truncated in the data, so I inferred this item from PR #1954.
- **Breaking or migration note:** publish and full edit now fail validation if none of the three install options is present. A repository link alone is no longer enough. Publishers of repo-only entries must add a package, a remote or a `websiteUrl`. The validate endpoint reports a missing-install-option error. An embedded server can use `websiteUrl` alone.

**[v1.8.22](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.22)**
- Promotes v1.8.21 to production ([#1934](https://github.com/modelcontextprotocol/registry/pull/1934)).
- Unifies submission validation and versioned route registration ([#1935](https://github.com/modelcontextprotocol/registry/pull/1935)).
- Includes a perf change to `auth/github-oidc`. The data is cut off, so I can't say more.

## 3. Project Progress
Three PRs closed today, all by @rdimitrov:
- [#1954](https://github.com/modelcontextprotocol/registry/pull/1954): enforces the package, remote or website requirement on submissions.
- [#1953](https://github.com/modelcontextprotocol/registry/pull/1953): the daily sweep now checks pinned PyPI releases that have no distribution files. It reads the index once per project and confirms a suspected absence with fresh metadata. Inconclusive responses count toward the sweep's unknown total.
- [#1952](https://github.com/modelcontextprotocol/registry/pull/1952): production promotion to v1.8.22.

Together these tighten registry data quality. Listings must now be installable or reachable, and dead PyPI pins get flagged.

## 4. Community Hot Topics
No item has comment or reaction counts above zero, so there is no real discussion signal. The most notable items are:
- [#1404](https://github.com/modelcontextprotocol/registry/pull/1404), an optional security-scan receipt `_meta` extension (v1). It resolves the #1273 design thread and was updated again today. The underlying need is a standard way to attach supply-chain and security attestations to listings.
- [#1951](https://github.com/modelcontextprotocol/registry/pull/1951) / [#1950](https://github.com/modelcontextprotocol/registry/issues/1950), the latest-version logic after deletion. The need is predictable versioning for publishers.
- [#1955](https://github.com/modelcontextprotocol/registry/pull/1955), the v1.8.23 production promotion, still open.

## 5. Bugs & Stability
1. **Medium: [#1950](https://github.com/modelcontextprotocol/registry/issues/1950).** After all versions are deleted, the highest deleted version stays marked `latest`. A newly published active version is then compared against that deleted row in `createServerInTransaction`. A lower SemVer or non-SemVer version may therefore fail to become latest. A fix PR exists: [#1951](https://github.com/modelcontextprotocol/registry/pull/1951), which promotes the new active version when the current latest is deleted. It is open and has had no review comments yet.
2. **Low, hardening: [#1941](https://github.com/modelcontextprotocol/registry/pull/1941).** MCPB URL validation currently allows `.` and `..` dot segments, userinfo, and query-only forms. The PR rejects them. This is open, and was created Dec 1.

No crashes or regressions were reported.

## 6. Feature Requests & Roadmap Signals
- The security-scan receipt extension ([#1404](https://github.com/modelcontextprotocol/registry/pull/1404)) is a likely candidate for a later release. It has been open since June, so timing is uncertain.
- The near-term roadmap looks like continued validation and sweep tightening. Further listing-health checks look likely after PyPI.
- The #1951 fix and #1941 hardening are plausible for v1.8.24 or later, if reviewed. I'm inferring this from the pace, and the data doesn't confirm it.

## 7. User Feedback Summary
There is little direct user feedback. The signals come from contributor PRs:
- Publishers need version lifecycle behavior that is predictable after deletion and restoration.
- Operators and consumers want listings that are installable, with no dead PyPI pins and no metadata-only entries.
- Security-minded contributors want stricter URL validation and attestation metadata.

## 8. Backlog Watch
- [#1404](https://github.com/modelcontextprotocol/registry/pull/1404) has been open for about 5 months (since 2026-06-29). It has a converged design and needs a maintainer decision.
- [#1941](https://github.com/modelcontextprotocol/registry/pull/1941) has been open since 2026-12-01. It is a security hardening change that has had no maintainer feedback in the data.
- [#1951](https://github.com/modelcontextprotocol/registry/pull/1951) and [#1950](https://github.com/modelcontextprotocol/registry/issues/1950) are new, but they affect publisher correctness and deserve a quick review.
- Comment counts show as `undefined` for most PRs, so review activity may be undercounted.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Digest — 2026-12-07

Source: [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers). The data covers the last 24h and lists only the top 20 of 166 PRs. Comment counts came through as "undefined", so I can't rank by discussion. I ordered items by update recency and category instead.

## 1. Today's Overview
The repo is very active, with 166 PRs updated in 24h (158 open, 8 merged or closed) and no issues or releases. It is a curated list, so activity is almost entirely submissions of new MCP servers. The PR numbers run from about #21931 to #21945 within one day, which is a high intake rate. Most of this intake is waiting for review: only about 5% of updated PRs were closed or merged. The list's contribution rules appear to be enforced by labels (`has-emoji`, `valid-name`, `has-glama`/`missing-glama`).

## 2. Releases
No new releases. The project is a curated list and doesn't publish versions.

## 3. Project Progress
Eight PRs were merged or closed today. The data doesn't say which ones, and none are in the top-20 sample. All 20 visible PRs are still open, so I can't say which submissions were accepted or rejected. Merge throughput looks small against a 158-PR open set.

## 4. Community Hot Topics
Comment counts are unavailable, so these are the themes in the sample rather than a discussion ranking.

- **Agent memory and knowledge:** [#18285 dreamd](https://github.com/punkpeye/awesome-mcp-servers/pull/18285) is a Rust server for auditable memory. [#21932 The Big Council](https://github.com/punkpeye/awesome-mcp-servers/pull/21932) also targets Knowledge & Memory. Both show demand for traceable, persistent agent memory.
- **Aggregation and developer workflow:** [#21944 SelfMCP](https://github.com/punkpeye/awesome-mcp-servers/pull/21944) is a self-hosted hub that proxies other MCP servers. [#21938 aftercheck](https://github.com/punkpeye/awesome-mcp-servers/pull/21938) records agent follow-ups on shipped changes. [#20241 browsercontrol](https://github.com/punkpeye/awesome-mcp-servers/pull/20241) covers browser automation.
- **Safe database writes:** [#21933 LiteDB](https://github.com/punkpeye/awesome-mcp-servers/pull/21933) requires a preview and a single-use approval token before any write runs. This is a human-in-the-loop pattern.
- **Vertical and business servers:** the rest are domain-specific.
  - Sales and marketing: [#21945 gtmhackathons](https://github.com/punkpeye/awesome-mcp-servers/pull/21945), [#21931 plek](https://github.com/punkpeye/awesome-mcp-servers/pull/21931).
  - E-commerce: [#21935 TikTok Shop alerts](https://github.com/punkpeye/awesome-mcp-servers/pull/21935).
  - Finance: [#17189 zugferd-mcp](https://github.com/punkpeye/awesome-mcp-servers/pull/17189).
  - Customer support: [#21942 Centrex](https://github.com/punkpeye/awesome-mcp-servers/pull/21942).
  - Cloud: [#21943 PrivateByte](https://github.com/punkpeye/awesome-mcp-servers/pull/21943).
  - Contracts: [#21941 Velopact](https://github.com/punkpeye/awesome-mcp-servers/pull/21941).
  - Voice: [#21939 PyAI](https://github.com/punkpeye/awesome-mcp-servers/pull/21939).
  - Video: [#21940 PromptForge](https://github.com/punkpeye/awesome-mcp-servers/pull/21940).
  - Education: [#21857 russian-word-mcp](https://github.com/punkpeye/awesome-mcp-servers/pull/21857).
  - Health: [#21937 WeightWatchers](https://github.com/punkpeye/awesome-mcp-servers/pull/21937).
  - Gaming: [#21479 diypets](https://github.com/punkpeye/awesome-mcp-servers/pull/21479).
  - Construction: [#21934 TwoCut](https://github.com/punkpeye/awesome-mcp-servers/pull/21934).
  - Search: [#21936 Project Consulting Index](https://github.com/punkpeye/awesome-mcp-servers/pull/21936).

The underlying trend is that MCP servers are spreading from developer tooling into everyday business and consumer domains. Remote Streamable HTTP endpoints with OAuth are appearing next to local stdio servers.

## 5. Bugs & Stability
No issues or bug reports. Nothing here suggests stability problems.

The one compliance gap visible in the sample is a missing Glama listing. Four PRs carry `missing-glama`: [#21943](https://github.com/punkpeye/awesome-mcp-servers/pull/21943), [#21941](https://github.com/punkpeye/awesome-mcp-servers/pull/21941), [#21939](https://github.com/punkpeye/awesome-mcp-servers/pull/21939) and [#21932](https://github.com/punkpeye/awesome-mcp-servers/pull/21932). They will probably need follow-up before they can merge.

## 6. Feature Requests & Roadmap Signals
There are no issues, so there are no explicit requests. The submissions point to where the ecosystem is heading:
- Auditable and persistent agent memory.
- Approval-gated writes to databases and other systems.
- Self-hosted aggregators and gateways with per-device access control.
- Hosted remote servers using OAuth 2.1, PKCE and Dynamic Client Registration.

These should keep showing up as new list entries. Categories with several entries, such as Knowledge & Memory, could eventually need to be split or reorganized. That is my inference, not something the data states.

## 7. User Feedback Summary
There is no direct user feedback in the data. Submitter descriptions show what authors think matters:
- Deterministic tools with zero dependencies.
- Read-only safety, as in the TikTok Shop alerts server.
- Local-first or self-hosted options.
- Glama quality scores (for example, "A score" in #18285).

Several of the new submissions open with "Adds…" and cite a Glama badge. That suggests the contribution checklist is being followed.

## 8. Backlog Watch
Some PRs have been open a long time and were bumped again recently:
- [#17189 zugferd-mcp](https://github.com/punkpeye/awesome-mcp-servers/pull/17189) was created 2026-10-21, about 7 weeks ago, and updated today.
- [#18285 dreamd](https://github.com/punkpeye/awesome-mcp-servers/pull/18285) was created 2026-11-01, about 5 weeks ago.
- [#20241 browsercontrol](https://github.com/punkpeye/awesome-mcp-servers/pull/20241) was created 2026-11-21.
- [#21479 diypets](https://github.com/punkpeye/awesome-mcp-servers/pull/21479) was created 2026-12-02.

Overall, 158 open PRs against 8 closed or merged in the window points to a review backlog. Maintainers could use automated label-based triage. For example, they could merge PRs that carry all three passing labels and auto-comment on `missing-glama` ones. Without comment data, I can't say whether any of these PRs have had maintainer feedback.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Digest, 2026-12-07

## 1. Today's Overview
Activity was high but one-sided. Only 2 issues and 50 PRs were updated in the last 24h, and 49 of the PRs are still open. Only 1 PR was merged or closed. No releases shipped. Nearly all the volume is third-party submissions of **remote MCP servers**, mostly streamable-HTTP with OAuth. Many arrived on 2026-12-06 alone (#8329–#8341). Contributor demand is strong. Review throughput looks like the bottleneck, since submissions are piling up faster than merges. The data doesn't say which PR was merged or closed.

## 2. Releases
None.

## 3. Project Progress
Only 1 PR was merged or closed in the window, and the data doesn't identify it. No project-level feature or fix work (tooling, validation, schema) shows up in the top-20 sample, which is all new-server submissions. Progress this period is mostly intake.

## 4. Community Hot Topics
Comment counts for PRs came through as `undefined`, so the PRs below are ranked by recency and by what the submissions show.

- **[Issue #7555](https://github.com/docker/mcp-registry/issues/7555)** (1 comment, updated 12-05). The author asks how to configure the `oauth` block for a `type: remote` entry whose authorization server uses RFC 9728 metadata and dynamic client registration. The need is clear documentation for remote OAuth/DCR servers before they open a PR. This is the only visible discussion thread.
- **OAuth/DCR remote servers** are a clear pattern: [#8336 OptimizeBear](https://github.com/docker/mcp-registry/pull/8336), [#8333 Numio Para Despachos](https://github.com/docker/mcp-registry/pull/8333), [#8274 OsmO AI Phone Calls](https://github.com/docker/mcp-registry/pull/8274), [#8330 Map My Lot](https://github.com/docker/mcp-registry/pull/8330), [#8329 freebeat](https://github.com/docker/mcp-registry/pull/8329), [#5444 PostPen](https://github.com/docker/mcp-registry/pull/5444).
- **Agent-oriented and vertical-domain servers:**
  - [#8338 Heaven](https://github.com/docker/mcp-registry/pull/8338): persistent Linux computers for agents.
  - [#8332 iafri-x402](https://github.com/docker/mcp-registry/pull/8332): pay-per-call tools using x402 on Base.
  - [#8341 Mirai Insights](https://github.com/docker/mcp-registry/pull/8341): South African public data.
  - [#8340 Firmkit](https://github.com/docker/mcp-registry/pull/8340): an AI that runs a company.
  - [#8339 Brew](https://github.com/docker/mcp-registry/pull/8339): email.
  - [#8337 ClarNow](https://github.com/docker/mcp-registry/pull/8337): forms.
  - [#8334 AI4Props](https://github.com/docker/mcp-registry/pull/8334): Spanish software directory.
  - [#8331 tierlistmaps](https://github.com/docker/mcp-registry/pull/8331): tier lists and maps.
  - [#8335 Quality Island](https://github.com/docker/mcp-registry/pull/8335): no-auth Polish service.
  - [#8318 Prosto VPN](https://github.com/docker/mcp-registry/pull/8318): VPN information.
  - [#7966 Graviola](https://github.com/docker/mcp-registry/pull/7966): professional profile search.
  - [#7885 AssetFeed](https://github.com/docker/mcp-registry/pull/7885): market data.

  The underlying need is that vendors want catalog distribution for hosted services without maintaining Docker images.
- **Local/Docker-built servers** are fewer: [#5240 Clipwright](https://github.com/docker/mcp-registry/pull/5240) (stdio, video ads) and [#4179 FourA](https://github.com/docker/mcp-registry/pull/4179) (web scraping, built from `Dockerfile.stdio`).

## 5. Bugs & Stability
No bugs, crashes, or regressions were reported in the window. Neither issue is a defect report. Nothing here shows CI or registry-build instability, though the data has no CI status.

## 6. Feature Requests & Roadmap Signals
- **Remote-server onboarding guidance.** [#7555](https://github.com/docker/mcp-registry/issues/7555) shows a gap in docs or tooling for the `oauth` block with dynamic client registration. Several PRs state that DCR, PKCE, or CIMD is used, so a documentation fix or schema clarification is plausible soon.
- **New server requests.** [#8310 nbrain-uae-hie-fhir](https://github.com/docker/mcp-registry/issues/8310) asks to add a HL7/FHIR validator for UAE health information exchanges. It is a zero-data-egress, healthcare-compliance server, and so far it has no comments.
- The most likely near-term roadmap signal is continued growth of `type: remote` entries with dynamic `tools.json` (`[]`).

## 7. User Feedback Summary
- Contributors are mostly vendors listing hosted products, not end users.
- Their pain points are uncertainty about OAuth configuration for remote servers and the lack of a response after submitting. Several PRs spell out test-credential or "no auth needed" details up front, which suggests reviewers ask for them.
- Satisfaction can't be judged. There are no reactions (all 👍 are 0) and few comments.

## 8. Backlog Watch
These older PRs were updated on 12-06 but are still open:
- [#4179 FourA MCP server](https://github.com/docker/mcp-registry/pull/4179): open since 2026-07-01, about 5 months.
- [#5240 Clipwright](https://github.com/docker/mcp-registry/pull/5240): open since 2026-09-25.
- [#5444 PostPen](https://github.com/docker/mcp-registry/pull/5444): open since 2026-10-05.
- [#7885 AssetFeed](https://github.com/docker/mcp-registry/pull/7885) (11-28) and [#7966 Graviola](https://github.com/docker/mcp-registry/pull/7966) (11-30): roughly a week old.
- [Issue #7555](https://github.com/docker/mcp-registry/issues/7555): open since 2026-11-23 with only 1 comment. It needs a maintainer answer on OAuth DCR configuration, and the answer could go into the docs.
- [Issue #8310](https://github.com/docker/mcp-registry/issues/8310): new, with 0 comments.

**Health assessment:** Intake demand is strong, but 49 open PRs and only 1 merged or closed suggest a review backlog. Triage automation or batch review of the remote-server PRs would help most.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (Official) Digest — 2026-12-07

## 1. Today's Overview
Activity is low-to-moderate. Four issues and six PRs were updated in the last 24h, and there were no releases. Two of the four issues (#7311 and #7312, both titled "Lotto432") look like spam or accidental submissions. Maintainer-side work is concentrated on the `security-guidance` plugin, which has two open PRs from the same author. Three PRs were closed, including a stale automated SHA bump and a plugin version PR. Overall health is stable, but older bot PRs and a Windows bug are going unattended.

## 2. Releases
No new releases.

## 3. Project Progress
Three PRs were closed or merged. The data doesn't say whether any were merged rather than closed unmerged.
- [#6699](https://github.com/anthropics/claude-plugins-official/pull/6699) `bump(pigment)` 6fec49f4 → 8a2c2d73: an automated SHA bump, opened 2026-10-16 and closed after about 7 weeks. It was probably superseded by a newer bump.
- [#7217](https://github.com/anthropics/claude-plugins-official/pull/7217) Claude Security Plugin v0.13.0: opened 2026-11-24 and closed 2026-12-06. The data doesn't show whether it merged.
- [#7279](https://github.com/anthropics/claude-plugins-official/pull/7279) `recommender`: add Atlassian MCP next to Linear. It makes Jira repos point to the `atlassian` plugin. It also detects each tracker by its links rather than by issue-key pattern, since keys like ABC-123 match both Linear and Jira.

## 4. Community Hot Topics
Engagement is thin. No item has any 👍, and the most-discussed item has only 2 comments.
- [#6966](https://github.com/anthropics/claude-plugins-official/issues/6966) hookify: `transcript` Stop rules fail on Windows (2 comments, the highest in the set). It is a real cross-platform bug, and the discussion is still active.
- [#7301](https://github.com/anthropics/claude-plugins-official/pull/7301) and [#7310](https://github.com/anthropics/claude-plugins-official/pull/7310) `security-guidance`: these two PRs show ongoing hardening of the security review plugin. The underlying need is catching secrets and risky PR-fetch patterns that a model review misses.

## 5. Bugs & Stability
Ranked by severity:
1. **[#6966](https://github.com/anthropics/claude-plugins-official/issues/6966) hookify encoding bug (open since 2026-10-31).** `core/rule_engine.py` (line 212) opens the transcript with the platform default encoding. On Windows with Python ≤ 3.14 that is a code page such as cp1252, so UTF-8 JSONL reads as empty and Stop rules on `transcript` **always fire**. The likely fix is `open(..., encoding='utf-8')`. No fix PR is linked.
2. **[#7309](https://github.com/anthropics/claude-plugins-official/issues/7309) Theme backdrop invisible with `glass` enabled.** This affects the Windows desktop app (Windows 11, app 18.35363, Claude Code 2.1.335). A backdrop scene set through `$.theme.set` doesn't show. It has no comments and no fix PR.
3. [#7311](https://github.com/anthropics/claude-plugins-official/issues/7311) and [#7312](https://github.com/anthropics/claude-plugins-official/issues/7312) "Lotto432": no content, likely spam. Triage and close them.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests were filed today. Roadmap signals come from the PRs:
- Expanded security checks: live-key detection in commits (#7301) and flagging ambiguous PR refs and cached error pages (#7310). Both are open from the same author and are the most likely near-term additions.
- A broader recommender catalog: the Atlassian entry (#7279) suggests more third-party MCP integrations will follow.
- A new Claude Security Plugin version (#7217) suggests a v0.13.x release may follow.

## 7. User Feedback Summary
- Windows users hit two platform-specific problems today: the encoding bug in hookify and the glass-theme rendering bug in the desktop app. Windows parity is the clearest pain point.
- Plugin authors are using the theming API (`$.theme.set`, backdrop scenes), which shows growing interest in UI customization.
- Satisfaction can't be gauged from this data, since there are no reactions or long comment threads.

## 8. Backlog Watch
- [#6966](https://github.com/anthropics/claude-plugins-official/issues/6966): open for over 5 weeks, with a clearly diagnosed one-line fix. Maintainers should take it.
- [#6867](https://github.com/anthropics/claude-plugins-official/pull/6867) `bump(chrome-devtools-mcp)` a878bcad → af283441: an automated bump open since 2026-10-23, about 6 weeks. It is stale and probably needs a rebase, a refresh, or closing, as #6699 was.
- [#7301](https://github.com/anthropics/claude-plugins-official/pull/7301) and [#7310](https://github.com/anthropics/claude-plugins-official/pull/7310): open security-guidance PRs awaiting review.
- [#7309](https://github.com/anthropics/claude-plugins-official/issues/7309): the new Windows desktop bug needs triage and an owner.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Digest — 2026-12-07

## 1. Today's Overview
The repo is a curated list, so today's activity is almost entirely resource-submission intake. 25 issues were updated in the last 24 hours (18 open, 7 closed). There were 0 PRs and 0 releases. This fits the repo's policy of restricting PRs to collaborators (see #3670), which sends every submission through issue forms and automated validation. Volume is high: most issues are new (#3886–#3907). Maintainer-side discussion is minimal, with 0–2 comments per issue and no reactions.

## 2. Releases
None.

## 3. Project Progress
No PRs were merged or closed. Progress shows up in the automated pipeline:
- **Auto-closures:** Several submissions were closed by the bot: [#3892](https://github.com/hesreallyhim/awesome-claude-code/issues/3892) (PR Atlas, `validation-passed`, `auto-closed`), [#3905](https://github.com/hesreallyhim/awesome-claude-code/issues/3905) (Lanes) and [#3894](https://github.com/hesreallyhim/awesome-claude-code/issues/3894) (Litmus Trade skills). The latter two were still `validation-pending` when closed.
- **Closed without a visible auto-close label:** [#3904](https://github.com/hesreallyhim/awesome-claude-code/issues/3904) (nameio-plugin), [#3900](https://github.com/hesreallyhim/awesome-claude-code/issues/3900) (Zongyuan Root Skill Packs), [#3670](https://github.com/hesreallyhim/awesome-claude-code/issues/3670) (Skills Directory suggestion) and [#3522](https://github.com/hesreallyhim/awesome-claude-code/issues/3522) (Agent Help Network, `validation-passed`).
- **Duplicate handling:** [#3900](https://github.com/hesreallyhim/awesome-claude-code/issues/3900) was closed and resubmitted as [#3901](https://github.com/hesreallyhim/awesome-claude-code/issues/3901), which passed validation. This looks like a fix of a malformed or failed first attempt.

## 4. Community Hot Topics
Engagement is flat, with at most 2 comments and 0 👍 on any issue. The most useful signal is the category mix of today's submissions:
- **Skills (largest group):** [#3901](https://github.com/hesreallyhim/awesome-claude-code/issues/3901), [#3899](https://github.com/hesreallyhim/awesome-claude-code/issues/3899) (rhost, SSH ops), [#3890](https://github.com/hesreallyhim/awesome-claude-code/issues/3890) (Reciprocal Ruler MCP, x402 payments), [#3886](https://github.com/hesreallyhim/awesome-claude-code/issues/3886) (Bumpwise, Java/Kotlin).
- **Memory & Context Persistence:** [#3897](https://github.com/hesreallyhim/awesome-claude-code/issues/3897) (Somnia) and [#3895](https://github.com/hesreallyhim/awesome-claude-code/issues/3895) (Loom, from ClickHouse), the only submission from an established organization today.
- **Agent Orchestration:** [#3896](https://github.com/hesreallyhim/awesome-claude-code/issues/3896) (Agent Pipeline Framework) and [#3888](https://github.com/hesreallyhim/awesome-claude-code/issues/3888) (AgentOrb).
- **Observability, remote control and infrastructure:** [#3902](https://github.com/hesreallyhim/awesome-claude-code/issues/3902) (Pitwall session monitor), [#3893](https://github.com/hesreallyhim/awesome-claude-code/issues/3893) (ShiftStage, iOS/Watch), [#3898](https://github.com/hesreallyhim/awesome-claude-code/issues/3898) (agent-crossfeed), [#3891](https://github.com/hesreallyhim/awesome-claude-code/issues/3891) (claude-env-check).
- **Other categories:** Security ([#3887](https://github.com/hesreallyhim/awesome-claude-code/issues/3887), ponytail-sec), Creative Media ([#3903](https://github.com/hesreallyhim/awesome-claude-code/issues/3903), [#3381](https://github.com/hesreallyhim/awesome-claude-code/issues/3381)), Open Source Contribution & Maintenance ([#3889](https://github.com/hesreallyhim/awesome-claude-code/issues/3889)) and Documentation ([#3907](https://github.com/hesreallyhim/awesome-claude-code/issues/3907)).

Underlying needs: persistent memory across sessions, multi-agent coordination and governance, monitoring of parallel agents, and mobile or remote access to Claude Code sessions.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported. The only quality signals concern the submission pipeline:
1. **Validation failure:** [#3906](https://github.com/hesreallyhim/awesome-claude-code/issues/3906) (SkillNest) is `validation-failed`. The Display Name field contains the category text ("Lists & Collections"), and the link field has a stray "Author Name:" appended. This is a form-filling error, and it follows [#3670](https://github.com/hesreallyhim/awesome-claude-code/issues/3670), the same author's earlier suggestion that was closed.
2. **Premature closes:** Two `validation-pending` issues ([#3905](https://github.com/hesreallyhim/awesome-claude-code/issues/3905), [#3894](https://github.com/hesreallyhim/awesome-claude-code/issues/3894)) were auto-closed. The data doesn't show why, so I can't say whether this is intended behavior or a race condition.
3. **Duplicate submissions:** [#3900](https://github.com/hesreallyhim/awesome-claude-code/issues/3900) and [#3901](https://github.com/hesreallyhim/awesome-claude-code/issues/3901) are the same resource.

No fix PRs exist.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests for the repo. The category taxonomy is the more visible signal. Today's submissions use fine-grained categories such as "Observability & Monitoring > Session Monitors", "Providers, Runtime & Integration Infrastructure" and "Remote Control, Notifications & Voice I/O". Two are tagged "Start Here" or "Open Source Contribution & Maintenance". The taxonomy appears stable and well established.

One implicit request is a web-searchable skills directory ([#3670](https://github.com/hesreallyhim/awesome-claude-code/issues/3670), [#3906](https://github.com/hesreallyhim/awesome-claude-code/issues/3906)). Both were closed or failed, so a "Lists & Collections" entry for it is unlikely in the near term.

## 7. User Feedback Summary
- **Process:** Contributors follow the issue-form flow, and 13 of today's 18 open items are already `validation-passed`, so the automation works for most. The sole recurring friction is field formatting, as in #3906 and the duplicate #3900/#3901.
- **Contributor sentiment:** There is no direct feedback in the data. The #3670 author called the list "a go-to resource" and noted the PR restriction, but they were redirected to the form.
- **Use-case themes:** Many submissions are plugins or skills for Claude Code that add a safeguard or extend its reach, such as security review, SSH host operations, x402 payment guardrails, subagent routing and environment diagnostics.

## 8. Backlog Watch
- [#3381](https://github.com/hesreallyhim/awesome-claude-code/issues/3381) (Motionboard) was created 2026-10-31 and is still open, though `validation-passed`. It is the oldest open item in this window, at about 5 weeks. It needs a maintainer decision.
- **Queue growth:** 18 open submissions, most `validation-passed`, are waiting for maintainer review. The 2026-12-05 and 2026-12-06 batches ([#3886](https://github.com/hesreallyhim/awesome-claude-code/issues/3886)–[#3907](https://github.com/hesreallyhim/awesome-claude-code/issues/3907)) will add to the backlog unless they are reviewed in bulk.
- [#3906](https://github.com/hesreallyhim/awesome-claude-code/issues/3906) needs either a close or a corrected resubmission.

**Health assessment:** Intake is active and automated, but human review looks like the bottleneck. Contributors keep submitting, and there are no code, release or PR changes today.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Digest — 2026-12-07

## 1. Today's Overview
The project had a quiet day for maintainers and a busy one for contributors. No issues were updated, there were no releases, and none of the 10 updated PRs was merged or closed. All 10 are open submissions, and 9 of them were created on 2026-12-05 or 2026-12-06. Every PR has 0 reactions, and no comment counts are available in the data. That points to a review backlog, not a lack of interest. Activity is high on the intake side and low on the review side.

## 2. Releases
No new releases.

## 3. Project Progress
Nothing was merged or closed in the last 24 hours. The pipeline is ten open PRs: nine new entries and one description update.

- **New entries (9):** #1590, #1589, #1588, #1587, #1586, #1544, #1585, #1584, #1583.
- **Update to an existing entry (1):** #1591.

## 4. Community Hot Topics
No PR or issue has reactions, and no comment counts are available. I could not rank items by engagement, so the list below groups them by theme.

- **Development and Testing:** the largest group.
  - [#1590 melonbuild/skill](https://github.com/VoltAgent/awesome-agent-skills/pull/1590) converts Figma frames and canvases into production UI code.
  - [#1588 starfield17/rhost](https://github.com/VoltAgent/awesome-agent-skills/pull/1588) adds a skill with reference guides, indexed on skills.sh.
  - [#1583 xgbtxy/ap-primitives](https://github.com/VoltAgent/awesome-agent-skills/pull/1583) is v2.96.0 under MIT. The PR says the URL returned HTTP 200 and the description is within the 10-word limit.
- **Prompting for coding agents:** [#1586 gpt6-prompt-dovahzul](https://github.com/VoltAgent/awesome-agent-skills/pull/1586) is a Codex-dialect and anti-compaction prompt skill. It targets Codex, Claude Code, Grok Build and Antigravity.
- **MCP-backed and domain skills:**
  - [#1587 ClinicalTrials.gov MCP](https://github.com/VoltAgent/awesome-agent-skills/pull/1587) searches live trial data without API keys.
  - [#1585 c2g-dev/city2graph](https://github.com/VoltAgent/awesome-agent-skills/pull/1585) is in Specialized Domains.
  - [#1544 jeremy665/AI-SEO-Agent](https://github.com/VoltAgent/awesome-agent-skills/pull/1544) has 13 SEO/AEO skills and a hosted OAuth 2.1 MCP server.
- **Context engineering and productivity:**
  - [#1589 wikidrive-app/wikidrive](https://github.com/VoltAgent/awesome-agent-skills/pull/1589)
  - [#1584 jsconu/pmo-skills](https://github.com/VoltAgent/awesome-agent-skills/pull/1584). The author cites 175 unique cloners over two weeks.

The pattern is that skills now ship with MCP servers, `npx skills add` installs and skills.sh indexing. Skills are also spreading into non-coding domains such as biotech, urban analytics, SEO and project management.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported. There were no issues.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests were filed. Two signals come from the PRs:

- **Maintainer-side curation:** [#1591](https://github.com/VoltAgent/awesome-agent-skills/pull/1591) shows that authors expect to keep their entries current. In it, krisyangdev/motionboard goes from 38 to 100+ recipes. A lightweight way to update entries could become useful.
- **Proof-of-adoption:** #1584 cites clone traffic, and #1589 cites skills.sh indexing. Contributors seem to expect popularity or quality evidence to matter for acceptance. A formal inclusion bar or badge could follow, but that is my inference, not something the data states.

## 7. User Feedback Summary
There is no issue feedback today. The PRs show how contributors use the list:

- They treat the list as a distribution channel, and many mention install commands or skills.sh.
- They follow the contribution rules. #1583 explicitly checks the 10-word description limit and URL validity.
- Several skills target multiple agents (Claude Code, Cursor, Codex), so agent-agnostic skills are in demand.

## 8. Backlog Watch
- [#1544 jeremy665/AI-SEO-Agent](https://github.com/VoltAgent/awesome-agent-skills/pull/1544) is the oldest open PR in this window. It was created on 2026-12-01 and updated on 2026-12-06. It adds a hosted remote MCP endpoint, so a maintainer should check it for trust and security.
- The five PRs from 2026-12-05 and 2026-12-06 (#1586–#1591) and the earlier ones (#1583–#1585) are all unreviewed. Merge numbering suggests older PRs below #1583 were handled before these. The window data cannot show how many older PRs are still open, so I'd check the full open-PR list.
- Maintainers should review the third-party MCP links (#1587, #1544) with extra care.

**Project health:** Contributor interest is strong. Maintainer response in this window is zero, so the main risk is review latency.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*