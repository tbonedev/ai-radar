# MCP Ecosystem Digest 2026-12-22

> Issues: 16 | PRs: 11 | Projects covered: 7 | Generated: 2026-12-21 16:33 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Digest — 2026-12-22

## 1. Today's Overview
Activity in the last 24h was high but mostly housekeeping. It centered on the **v2.10.0** release cycle. Maintainer cliffhall closed a batch of tracker issues and stale "rollup / do not merge" verification PRs. Meanwhile, a steady stream of new bug reports against the `git` and `filesystem` servers came in, mostly from MicroMilo. 16 issues (5 open, 11 closed) and 11 PRs (1 open, 10 closed) were updated. No new releases were cut, but the Changesets "version packages" PR (#6003) is open, so a release looks imminent. Project health is good: triage is fast and automated SDK-watch bots keep dependencies current.

## 2. Releases
No new releases. [PR #6003](https://github.com/modelcontextprotocol/servers/pull/6003) (`chore: version packages`) is the only open PR. Merging it should publish the v2.10.0 versions.

## 3. Project Progress
No feature PRs merged today. The 10 closed PRs were cleanup of temporary verification rollups, which were closed unmerged by design:
- Rollups for git [#5729](https://github.com/modelcontextprotocol/servers/pull/5729) and [#5404](https://github.com/modelcontextprotocol/servers/pull/5404), memory [#5730](https://github.com/modelcontextprotocol/servers/pull/5730) and [#5477](https://github.com/modelcontextprotocol/servers/pull/5477), everything [#5717](https://github.com/modelcontextprotocol/servers/pull/5717) and [#5402](https://github.com/modelcontextprotocol/servers/pull/5402), and sequentialthinking [#5399](https://github.com/modelcontextprotocol/servers/pull/5399).
- Older feature PRs were closed or merged and updated: memory tool param descriptions ([#5461](https://github.com/modelcontextprotocol/servers/pull/5461)), the release pipeline with Changesets semver ([#4604](https://github.com/modelcontextprotocol/servers/pull/4604)), and `everything` serving both protocol eras (2026-07-28 and legacy) on SDK v2 ([#4551](https://github.com/modelcontextprotocol/servers/pull/4551)).

Closed issues show v2.10.0 fixes landing:
- Git: [#5176](https://github.com/modelcontextprotocol/servers/issues/5176) ("null" string arriving as None), [#5972](https://github.com/modelcontextprotocol/servers/issues/5972) (checkout pathspec data loss), [#5973](https://github.com/modelcontextprotocol/servers/issues/5973) (reset leaves MERGE_HEAD), [#5974](https://github.com/modelcontextprotocol/servers/issues/5974) (branch named `HEAD`).
- Dependencies: Python SDK 2.4.0 ([#5989](https://github.com/modelcontextprotocol/servers/issues/5989)), TypeScript SDK 2.6.0 ([#5984](https://github.com/modelcontextprotocol/servers/issues/5984)), Node adapter 2.1.3 ([#5985](https://github.com/modelcontextprotocol/servers/issues/5985)), TypeScript 7 ([#5875](https://github.com/modelcontextprotocol/servers/issues/5875)).
- Trackers closed: [Chores](https://github.com/modelcontextprotocol/servers/issues/5994), [Git](https://github.com/modelcontextprotocol/servers/issues/5993), [Filesystem](https://github.com/modelcontextprotocol/servers/issues/5992) v2.10.0.

## 4. Community Hot Topics
Engagement is low: no item has more than 2 comments, and there are no 👍 reactions.
- The most-commented open items are [#6013](https://github.com/modelcontextprotocol/servers/issues/6013) (filesystem `search_files` and `#`/`!` filenames) and [#6011](https://github.com/modelcontextprotocol/servers/issues/6011) (`edit_file` diffs twice), each with 1 comment.
- The underlying need is **input-handling correctness**. Pattern and ref-name semantics, such as glob metacharacters, git ref rules, and argument JSON-decoding, leak through the tool abstraction. The result is behavior that differs from what the schema or docs promise.
- [#6015](https://github.com/modelcontextprotocol/servers/issues/6015) shows CI investment, replacing a hand-written sticky comment with mcp-server-diff's comment action.

## 5. Bugs & Stability
Ranked by severity:
1. **Data loss, closed:** [#5972](https://github.com/modelcontextprotocol/servers/issues/5972). `git_checkout` silently discards uncommitted edits while reporting a branch switch.
2. **State corruption, closed:** [#5973](https://github.com/modelcontextprotocol/servers/issues/5973) (reset leaves merge state, so a later commit records an unintended merge commit) and [#5974](https://github.com/modelcontextprotocol/servers/issues/5974) (`refs/heads/HEAD` hijacks checkout and merge).
3. **Open, silent wrong results:** [#6013](https://github.com/modelcontextprotocol/servers/issues/6013) (`search_files` returns "No matches found" for names starting with `#` or `!`) and [#6012](https://github.com/modelcontextprotocol/servers/issues/6012) (`excludePatterns` still interpret glob metacharacters, contradicting the schema).
4. **Open, false refusal:** [#6014](https://github.com/modelcontextprotocol/servers/issues/6014). `git_commit` refuses valid staged changes when a path has non-UTF-8 bytes.
5. **Closed, SDK interaction:** [#5176](https://github.com/modelcontextprotocol/servers/issues/5176).

No fix PRs exist yet for the open bugs.

## 6. Feature Requests & Roadmap Signals
- [#6011](https://github.com/modelcontextprotocol/servers/issues/6011) is a performance cleanup that avoids a duplicate diff in `edit_file`. It is small and likely to be picked up soon.
- The filesystem tracker has opt-in compact JSON for `directory_tree` ([#5970](https://github.com/modelcontextprotocol/servers/issues/5970)) and large-file handling for `read_text_file` ([#5968](https://github.com/modelcontextprotocol/servers/issues/5968)). Both are listed under v2.10.0.
- I expect the open filesystem and git bugs to go into the next tracker, probably v2.11.0, because v2.10.0 trackers are already closed.

## 7. User Feedback Summary
- Users want tools to behave like their native counterparts (`git`, `.gitignore` globs), without surprises.
- The pain points are silent failures (empty results, discarded edits) and unexpected side effects. They matter more to people running agents unattended.
- Resource use on big files (a 210 MB log becoming 1.8 GB of RSS) was another concern, now tracked in v2.10.0.

## 8. Backlog Watch
- [#6003](https://github.com/modelcontextprotocol/servers/pull/6003), the version-packages PR, needs a maintainer to merge it for release.
- [#6012](https://github.com/modelcontextprotocol/servers/issues/6012), [#6014](https://github.com/modelcontextprotocol/servers/issues/6014) and [#6015](https://github.com/modelcontextprotocol/servers/issues/6015) have no comments and need triage.
- The open filesystem and git bugs lack linked fix PRs.
- Several old rollup PRs (from Oct–Nov) were only closed now. Closing them sooner after merge would reduce noise.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: MCP Ecosystem, 2026-12-22

Note: the digests are all from the MCP and agent-skills curation layer. None covers a personal AI assistant runtime. The comparison is therefore about MCP infrastructure and discovery projects. The health scores are my own judgments from the digest data, not published metrics.

## 1. Ecosystem Overview
The MCP and agent-extension ecosystem has split into three layers. The first is **reference implementations** (MCP Servers). The second is **canonical and vendor registries** (MCP Registry, Docker MCP Registry, Claude Plugins Official). The third is **community curation lists** (Awesome MCP Servers, Awesome Claude Code, Awesome Agent Skills). Contributor demand is highest in the curation layer, with 344 PRs in one list in 24h. Maintainer throughput is highest in the reference implementation, where bugs get fixed and released. Most of the review queues have more inflow than outflow. Skills, remote MCP servers and agent safety are the common themes.

## 2. Activity Comparison

| Project | Issues updated | PRs updated | Release status | Health (my assessment) |
|---|---|---|---|---|
| MCP Servers | 16 (5 open, 11 closed) | 11 (1 open, 10 closed) | None today; v2.10.0 pending in #6003 | Good: fast triage, release imminent |
| MCP Registry | 4 | 6 (1 closed, 5 open) | None | Fair: thin maintainer response, old PRs |
| Awesome MCP Servers | 0 | 344 (336 open, 8 closed or merged) | None (list) | Fair: very high inflow, about 2% closed |
| Docker MCP Registry | 0 | 10 (8 open, 2 closed) | None | Weak: slow review, oldest PR about 9 months |
| Claude Plugins Official | 3 | 5 (1 closed, 0 merged) | None | Fair: fast bug reports and fixes, no visible merges |
| Awesome Claude Code | 18 (all open) | 0 | None (list) | Fair: validation bot works, no approvals |
| Awesome Agent Skills | 1 (closed) | 50 (43 closed or merged, 7 open) | None (list) | Good: active batch triage, no stale items |

## 3. MCP Servers's Position
**Advantages**
- It has the clearest delivery pipeline. It uses Changesets, closes trackers per release, and receives automated SDK updates (Python SDK 2.4.0, TypeScript SDK 2.6.0). Close ratios are high: 11 of 16 issues and 10 of 11 PRs were closed.
- It is the only project here that ships code. The others route or list code from third parties.
- Its bugs come with concrete diagnoses. Examples are data loss in `git_checkout` (#5972) and merge-state corruption (#5973).

**Technical approach.** It is a set of reference servers (git, filesystem, memory, everything). Its quality bar is the tool contract: behavior should match the schema and native tools. The registries and lists only check metadata, naming and links.

**Community size.** It is smaller in raw volume than the lists. It has 16 issues and 11 PRs in a day, against 344 PRs for Awesome MCP Servers. Its engagement is also low: at most 2 comments per item and no 👍 reactions. Its influence comes from being the reference, not from volume.

**Weaknesses.** Open bugs #6012–#6014 have no linked fixes, and silent wrong results (#6013) are the main risk.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| Input correctness and validation | MCP Servers, Claude Plugins, MCP Registry | Glob and ref semantics (#6012, #6013), `z.strictObject` for scaffolds (#7399), BOM and cargo error codes (#1528, #2033) |
| Supply-chain and CI security | Claude Plugins, MCP Registry, Docker MCP Registry | Curl option injection (#7401), README fetch hardening (#1398), version pinning in submissions |
| Remote and Streamable HTTP servers | Awesome MCP Servers, Docker MCP Registry, MCP Registry | Hosted endpoints, OAuth 2.1 (anymail), the retired workers.dev host (#2041) |
| Lifecycle and cleanup | MCP Registry, Awesome Agent Skills, Awesome Claude Code, MCP Servers | Version and namespace retirement (#2041–#2043), dead-link removal (#1807, #4151), rollup PR cleanup |
| Duplicate and quality control | Awesome MCP Servers, Awesome Claude Code, Awesome Agent Skills | Batch submissions (mayleaf), the triple OhMySkills submission, off-scope entries |
| Agent safety and guardrails | Awesome Claude Code, Docker MCP Registry, Claude Plugins | PreToolUse guards (Kneepad, OpenGuardrail), Iris scoring, manual-only skills (#7387) |

## 5. Differentiation Analysis
- **MCP Servers.** The audience is server implementers and the agents that use them. It runs on SDK v2 in TypeScript and Python. Its focus is correct behavior.
- **MCP Registry.** The audience is publishers. It holds the canonical metadata and an HTTP API. The design questions are `is_latest` semantics and who owns a namespace.
- **Docker MCP Registry.** The audience is container users. Servers are built and distributed as Docker images. Remote servers don't fit that model well, so criteria are needed.
- **Claude Plugins Official.** The audience is Claude Code plugin authors. It holds plugins and skills with CI checks. Its schema URL has been dead for about a year (#45).
- **Awesome MCP Servers.** This is a list organized by category, with bot labels (`has-glama`, `valid-name`). It is a discovery list at very high volume.
- **Awesome Claude Code.** This list takes submissions as issues. A bot validates them, and a maintainer approves them.
- **Awesome Agent Skills.** This list takes PRs for skill listings, with a 10-word limit on descriptions. It has the best throughput of the three lists.

## 6. Community Momentum & Maturity
- **Tier 1, rapid iteration:** MCP Servers (release cycle), Awesome Agent Skills (43 of 50 PRs processed).
- **Tier 2, high inflow, constrained review:** Awesome MCP Servers (336 open), Awesome Claude Code (14 validated, awaiting approval).
- **Tier 3, slow or stalled queues:** Docker MCP Registry (oldest PR about 9 months), MCP Registry (PRs open since June and August), Claude Plugins Official (no merges, but fixes are quick to appear).
- **Stabilizing:** MCP Servers is moving to a v2.10.0 cleanup. The next tracker is probably v2.11.0 (my inference).
- **Caveat:** several digests lack comment counts and merge versus close status. Throughput figures for Awesome MCP Servers, Docker MCP Registry and Awesome Agent Skills are therefore approximate.

## 7. Trend Signals
1. **Curation is the bottleneck.** Supply of servers and skills is larger than review capacity. Expect more automation, such as bot validation, auto-labels, dedup and link checks.
2. **Skills are the fastest-growing unit of distribution.** They lead in Awesome Claude Code and Awesome Agent Skills, and they are now a security issue (#7387).
3. **Remote Streamable HTTP is becoming the default.** Registries need review criteria for hosted servers, OAuth and domain migration.
4. **Silent failure is the main complaint.** Users want empty results, discarded edits and ignored arguments to become explicit errors. This matters most for unattended agents.
5. **Supply-chain hygiene is spreading.** Pinned images, CI hardening and README fetch limits are all in progress.
6. **Registry lifecycle is immature.** Renames, deprecation and deletion have no self-service flow.

**For agent developers.** Prefer servers that validate their input strictly. Pin versions. Plan for remote transports. Treat list placement as weak evidence of quality, since the review ratios are low.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry (Official) Digest — 2026-12-22

## 1. Today's Overview
Activity is light-to-moderate: 4 issues and 6 PRs were updated in the last 24h, with no new releases. Most traffic is maintenance: a latest-version bug with competing fix PRs, and three namespace and version cleanup requests that follow GitHub account renames or host moves. One PR (#2040) was closed, apparently as a duplicate of #1951, and no PRs merged. Maintainer response looks thin, since all four issues have 0–2 comments and 5 of 6 PRs remain open.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs merged today. One was closed:
- [#2040](https://github.com/modelcontextprotocol/registry/pull/2040) "Let republished versions become latest after all versions are deleted" was closed the day it was opened. It targeted the same issue as #1951 ([#1950](https://github.com/modelcontextprotocol/registry/issues/1950)). The data doesn't say why it was closed. Competition with the older PR #1951 is the likely reason.

## 4. Community Hot Topics
Engagement is low across the board (no 👍 reactions; maximum 2 comments).
- **Latest-version promotion after deletion**: [#1950](https://github.com/modelcontextprotocol/registry/issues/1950) (2 comments), with fix PRs [#1951](https://github.com/modelcontextprotocol/registry/pull/1951) (updated 12-21) and [#2040](https://github.com/modelcontextprotocol/registry/pull/2040). Two contributors worked on the fix. The need is predictable `is_latest` semantics, so that `GET /v0/servers/{name}` doesn't 404 for a server with active versions.
- **Namespace and version retirement requests**: [#2043](https://github.com/modelcontextprotocol/registry/issues/2043), [#2042](https://github.com/modelcontextprotocol/registry/issues/2042), [#2041](https://github.com/modelcontextprotocol/registry/issues/2041). Publishers need a way to clean up stale entries.

## 5. Bugs & Stability
Ranked by severity:
1. **Public lookup can 404 after deletion** ([#1950](https://github.com/modelcontextprotocol/registry/issues/1950)). When all versions are deleted and a lower-SemVer or non-SemVer version is then published, no active row is marked latest. Fix PR: [#1951](https://github.com/modelcontextprotocol/registry/pull/1951), open. [#2040](https://github.com/modelcontextprotocol/registry/pull/2040) was an alternative and is now closed.
2. **Cargo validator error code** ([#2033](https://github.com/modelcontextprotocol/registry/pull/2033)). A missing cargo version returns `package_invalid`, not the retryable `package_version_not_found`. This means `mcp-publisher publish` doesn't retry as it does for npm, PyPI and NuGet. The fix is open.
3. **UTF-8 BOM in server.json** ([#1528](https://github.com/modelcontextprotocol/registry/pull/1528)). Windows PowerShell 5.1 output breaks `publish` and `validate` with a cryptic error. The fix is open and has been pending since August.
4. **README fetch hardening for NuGet** ([#1398](https://github.com/modelcontextprotocol/registry/pull/1398)). It adds a body size limit and redirect host-pinning. This is a security-hardening change and has been open since June.

## 6. Feature Requests & Roadmap Signals
- There is no formal self-service way to retire a namespace or versions. Three requests came in within 48h ([#2041](https://github.com/modelcontextprotocol/registry/issues/2041), [#2042](https://github.com/modelcontextprotocol/registry/issues/2042), [#2043](https://github.com/modelcontextprotocol/registry/issues/2043)). A self-service flow, such as GitHub rename migration or ownership-verified deletion, is plausible, but the data shows no PR for it.
- [#2044](https://github.com/modelcontextprotocol/registry/pull/2044) adds a community directory (Best MCP Servers) to the docs. It is low risk and likely to merge.
- Most likely in the next version: the #1951 latest-promotion fix and the cargo error-code fix (#2033).

## 7. User Feedback Summary
- GitHub account renames leave orphaned `io.github.<old>/...` entries. These still appear in search and could cause confusion or duplicates.
- Publishers moving hosts or domains (for example, the retired workers.dev host in #2041) have no direct way to withdraw old versions.
- Windows and PowerShell users hit unclear errors from the BOM issue.
- Cargo publishers get a worse experience than npm, PyPI and NuGet publishers, because the failure isn't retried.

## 8. Backlog Watch
- [#1398](https://github.com/modelcontextprotocol/registry/pull/1398) (NuGet README hardening, opened 2026-06-26) needs maintainer review. It is a follow-up to #1330 and is security-relevant.
- [#1528](https://github.com/modelcontextprotocol/registry/pull/1528) (UTF-8 BOM, opened 2026-08-11) has been waiting about 4 months.
- [#1951](https://github.com/modelcontextprotocol/registry/pull/1951) and [#1950](https://github.com/modelcontextprotocol/registry/issues/1950) have been open since 2026-12-05. The competing PR is now closed, so this one needs a decision.
- [#2041](https://github.com/modelcontextprotocol/registry/issues/2041), [#2042](https://github.com/modelcontextprotocol/registry/issues/2042) and [#2043](https://github.com/modelcontextprotocol/registry/issues/2043) have no maintainer response yet. They need ownership verification before any deletion.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Digest — 2026-12-22

## 1. Today's Overview
The repo is a pure submission pipeline today. It saw 344 PRs updated in 24h (336 open, 8 merged/closed) and no issues or releases. Most of the top-20 are new "Add X MCP server" listing PRs, numbered #24198–#24238. This shows continued strong inflow. Every PR shown carries the automated labels `has-emoji`, `valid-name` and `has-glama`, so the bot checks are working. Merge throughput is low, at about 2% of updated PRs. The review queue keeps growing.

## 2. Releases
None. The repo is a curated list and does not publish releases.

## 3. Project Progress
- 8 PRs were merged or closed today. The data doesn't say which ones or which outcome each had, so I can't describe what changed.
- Net effect: 336 PRs are still open and waiting for maintainer review.

## 4. Community Hot Topics
No PR in the data has comment counts (the field shows `undefined`) or 👍 reactions (all 0). So I can't rank by discussion. The most visible clusters are:

- **Batch submissions by `mayleaf`.** There are at least 8 near-identical PRs for vertical "quote" calculators: [#24232 LabQuote](https://github.com/punkpeye/awesome-mcp-servers/pull/24232), [#24231 DJQuote](https://github.com/punkpeye/awesome-mcp-servers/pull/24231), [#24230 BoatQuote](https://github.com/punkpeye/awesome-mcp-servers/pull/24230), [#24229 MachineQuote](https://github.com/punkpeye/awesome-mcp-servers/pull/24229), [#24228 LockQuote](https://github.com/punkpeye/awesome-mcp-servers/pull/24228), [#24227 PaveQuote](https://github.com/punkpeye/awesome-mcp-servers/pull/24227), [#24226 WashQuote](https://github.com/punkpeye/awesome-mcp-servers/pull/24226), [#24225 TowQuote](https://github.com/punkpeye/awesome-mcp-servers/pull/24225), plus [#24224 FloralQuote](https://github.com/punkpeye/awesome-mcp-servers/pull/24224) and [#24223 OpticROI](https://github.com/punkpeye/awesome-mcp-servers/pull/24223). All are zero-dependency, with a stdio CLI and hosted Streamable HTTP. They probably need a maintainer decision on bulk or near-duplicate listings.
- **Batch submissions by `Shinick-Han`.** [#24237 notion](https://github.com/punkpeye/awesome-mcp-servers/pull/24237), [#24236 docx](https://github.com/punkpeye/awesome-mcp-servers/pull/24236) and [#24235 outlook](https://github.com/punkpeye/awesome-mcp-servers/pull/24235) are standalone Rust binaries from BiteFoundry.
- **Themes.** Submissions point to demand for niche small-business and vertical tools, office and productivity connectors, and e-commerce. E-commerce examples are [Wherbi #24238](https://github.com/punkpeye/awesome-mcp-servers/pull/24238) and [Shopbo #23960](https://github.com/punkpeye/awesome-mcp-servers/pull/23960). Coding-agent and developer-tooling entries include [zpi #24219](https://github.com/punkpeye/awesome-mcp-servers/pull/24219), a Zig agent with a built-in MCP server, and [Ground Control #24198](https://github.com/punkpeye/awesome-mcp-servers/pull/24198). Others are [Hooklib #24234](https://github.com/punkpeye/awesome-mcp-servers/pull/24234) (Marketing) and [pressplot #24233](https://github.com/punkpeye/awesome-mcp-servers/pull/24233) (Data Visualization).
- **Transport trend.** Streamable HTTP and remote endpoints are common (Wherbi, Hooklib, Shopbo, mayleaf's servers). Several entries also reference the Official MCP Registry.

## 5. Bugs & Stability
No issues were reported, and there are no bug or regression signals. One process point: [#24238 Wherbi](https://github.com/punkpeye/awesome-mcp-servers/pull/24238) is labeled `missing-glama`. That means it fails the Glama-listing check the other PRs pass, so it will likely need fixes before it can merge.

## 6. Feature Requests & Roadmap Signals
There were no feature requests. The signals are about the list itself:
- Several categories keep growing: E-Commerce, Workplace & Productivity, Developer Tools, and others.
- The volume of vertical-specific entries suggests the maintainers may eventually need new categories, stricter quality bars, or dedup rules. This is my inference, not a stated plan.

## 7. User Feedback Summary
There is no direct user feedback today, because there are no issues and no comment data. Contributors seem to value two things. One is a Glama score badge and backlink. The other is alphabetical placement under the right category. Many submissions stress zero dependencies, single binaries, and the Official MCP Registry. That suggests contributors compete on installability and registry presence.

## 8. Backlog Watch
- [#20793 Kotelkin Planfix MCP](https://github.com/punkpeye/awesome-mcp-servers/pull/20793) was opened 2026-11-26 and is still open. It has no recorded comments, and it passes the bot checks (`has-glama`). It has waited about 26 days and is the oldest PR in the top-20.
- 336 open PRs updated in 24h is a large queue. The maintainers probably need triage tooling or more reviewers. Bot labels could be used to auto-merge, or to auto-close, PRs that clearly fail the checks.
- The `mayleaf` batch (10 PRs) is worth a policy decision, so it doesn't crowd out the review queue.

**Health assessment:** Contribution interest is very high, but the review throughput is low (8 of 344 closed). There are no bugs or releases to report.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Digest — 2026-12-22

## 1. Today's Overview
Docker MCP Registry (docker/mcp-registry) shows low-to-moderate activity over the last 24h. There were 10 PR updates (8 open, 2 closed), with no issue activity and no releases. Every touched PR is a third-party MCP server submission. Many are old: several were opened between March and September 2026 and were only updated today. Throughput looks limited by review and merge capacity, not by contributor interest. No PR in this window was merged. Both closures look like rejections or withdrawals, not completed additions.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged in this window. Two were closed:
- [#6529](https://github.com/docker/mcp-registry/pull/6529) — *Add facts402 and Base Memecoin Guard (x402 MCP servers)* (veselin9931). It proposed two containerized local servers (fact-checking and paid x402 API discovery, plus a Base memecoin guard). It was closed without merge, per the data provided.
- [#8254](https://github.com/docker/mcp-registry/pull/8254) — *Add anymail remote MCP server* (creathinkone). It proposed a remote streamable-HTTP server with OAuth 2.1 and dynamic client registration. It was closed after about 17 days.

The data doesn't give the closure reasons. Maintainers should confirm whether these were rejections, withdrawals, or duplicates.

## 4. Community Hot Topics
Comment and reaction counts were unavailable (comments "undefined", 👍 0 everywhere), so I can't rank by engagement. Updated PRs fall into these themes:
- **Agent memory and observability:** [#4661](https://github.com/docker/mcp-registry/pull/4661) AIPCS (persistent structured agent memory, v0.2.5) and [#2016](https://github.com/docker/mcp-registry/pull/2016) Iris (scores agent output for quality, safety and cost, and detects PII and prompt injection). Both address agent reliability and governance.
- **Remote MCP servers:** [#7427](https://github.com/docker/mcp-registry/pull/7427) ReplyNodes (web context API: URL to Markdown, search, crawl, Reddit/YouTube). This reflects growing demand for hosted servers in addition to containerized local ones.
- **Developer tooling:** [#4547](https://github.com/docker/mcp-registry/pull/4547) mcp-graphql-enhanced and [#2949](https://github.com/docker/mcp-registry/pull/2949) vardoger (personalizes coding assistants from local conversation history).
- **Regional and compliance:** [#5156](https://github.com/docker/mcp-registry/pull/5156) chestny-znak-mcp-ru and [#5223](https://github.com/docker/mcp-registry/pull/5223) inn-check-ru (both from ilyautov) cover Russian product-marking and counterparty due-diligence APIs.
- **Media:** [#5240](https://github.com/docker/mcp-registry/pull/5240) Clipwright (UGC-style video ad generation).

## 5. Bugs & Stability
No bugs, crashes or regressions were reported. There was no issue activity and no fix PRs.

## 6. Feature Requests & Roadmap Signals
There were no issue-based feature requests. The PRs suggest these signals:
- **Remote server support:** ReplyNodes and the closed anymail PR both use streamable HTTP, and anymail also uses OAuth 2.1. The registry will likely need clearer review criteria for remote servers.
- **Agent memory and evaluation:** AIPCS and Iris show demand for a catalog category around agent infrastructure.
- **Pinned, Docker-built images:** AIPCS and Clipwright pin to specific versions or commits, which suggests supply-chain hygiene is a norm for submissions.

Predicting which of these will merge next is speculative. The data has no review status or CI results, so I'd treat the pinned, well-scoped local servers as the likeliest near-term merges.

## 7. User Feedback Summary
No comments or reactions were available, so there is no direct user feedback to summarize. The submission patterns show these needs:
- Contributors want a Docker-distributed path for local and remote MCP servers.
- Several submissions (Iris, vardoger, AIPCS) serve developers building or tuning agents, not end users.
- Long-open PRs getting fresh updates may mean contributors are rebasing or pinging for review, which points to slow feedback cycles.

## 8. Backlog Watch
These PRs have been open the longest and still need maintainer attention:
- [#2016](https://github.com/docker/mcp-registry/pull/2016) Iris (iris-eval) — opened 2026-03-24, about 9 months old.
- [#2949](https://github.com/docker/mcp-registry/pull/2949) vardoger — opened 2026-04-24, about 8 months old.
- [#4547](https://github.com/docker/mcp-registry/pull/4547) mcp-graphql-enhanced — opened 2026-07-26, about 5 months old.
- [#4661](https://github.com/docker/mcp-registry/pull/4661) AIPCS — opened 2026-08-09.
- [#5156](https://github.com/docker/mcp-registry/pull/5156), [#5223](https://github.com/docker/mcp-registry/pull/5223) and [#5240](https://github.com/docker/mcp-registry/pull/5240) — all opened in September 2026.

**Health assessment:** Contributor interest is steady, but the review pipeline is slow. Eight of the ten PRs updated today are open, and the oldest has waited about nine months. The data doesn't show whether this is a staffing limit or a stricter review policy. Triage, with clear accept or reject decisions and documented criteria for remote servers, would reduce contributor churn.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (Official) Project Digest, 2026-12-22

## 1. Today's Overview
Activity is low to moderate. In the last 24 hours, 3 issues and 5 PRs were updated. No issues were closed and there were no releases. Only one PR was closed, and it was a joke or off-topic relicense attempt, not real work. Two real bug reports (#7402, #7399) came in on 2026-12-20. One of them already has a fix PR (#7405). The oldest open item is a long-standing schema link problem (#45).

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged today. One PR was closed:
- [#7404](https://github.com/anthropics/claude-plugins-official/pull/7404) "Relicense under MITNC-1.0 (MIT + NO CLAUDE)" was closed the day it was opened. It is not a project change and did not affect the codebase.

Open PRs moving toward merge:
- [#7405](https://github.com/anthropics/claude-plugins-official/pull/7405) fixes `trace_rules.py` in code-modernization so legacy source files are matched by path, not basename. It adds a `same_file(a, b)` helper that stays backward compatible. It targets #7402.
- [#7387](https://github.com/anthropics/claude-plugins-official/pull/7387) adds `disable-model-invocation: true` to the `claude-md-improver` skill, so it runs only when a person invokes it. It targets #7385.
- [#7401](https://github.com/anthropics/claude-plugins-official/pull/7401) is a CI security hardening. It stops curl option injection in the `check-mcp-urls` probe, where a PR-supplied `mcpServers.*.url` is passed to `curl` as the final argument.

## 4. Community Hot Topics
- [#45](https://github.com/anthropics/claude-plugins-official/issues/45) "json schema definition file not available" is the most engaged item, with 4 comments and 6 👍. The `$schema` URL in `.claude-plugin/marketplace.json` (`anthropic.com/claude-code/marketplace.schema.json`) appears to be a dead link. The underlying need is editor validation and autocomplete for marketplace authors, and an official, stable schema location. It has been open for about a year.
- [#7402](https://github.com/anthropics/claude-plugins-official/issues/7402) and its fix [#7405](https://github.com/anthropics/claude-plugins-official/pull/7405) show a fast report-to-fix cycle. The fix PR appeared the next day.
- [#7403](https://github.com/anthropics/claude-plugins-official/pull/7403) "No Thanks" has no substantive content, so it is noise.

## 5. Bugs & Stability
Ranked by severity:
1. **Security, CI.** [#7401](https://github.com/anthropics/claude-plugins-official/pull/7401): a PR-controlled `.mcp.json` URL can inject curl options in the `check-mcp-urls` workflow. This is an input-validation weakness in CI. A fix PR is open and needs maintainer review.
2. **Correctness, code-modernization 1.2.0.** [#7402](https://github.com/anthropics/claude-plugins-official/issues/7402): `trace_rules.py` compares files by basename only. Rules for files like `lib.rs`, `index.ts` and `__init__.py` can be attributed to the wrong module, which gives wrong rule-traceability results. Fix PR: [#7405](https://github.com/anthropics/claude-plugins-official/pull/7405).
3. **Scaffold quality, mcp-server-dev.** [#7399](https://github.com/anthropics/claude-plugins-official/issues/7399): the `build-mcp-server` scaffolds use raw Zod shapes, so misspelled tool arguments are silently dropped. The reporter suggests `z.strictObject` and a near-miss check in Phase 6. No fix PR yet.
4. **Broken reference.** [#45](https://github.com/anthropics/claude-plugins-official/issues/45): the dead schema URL. It is low severity but long-standing.

## 6. Feature Requests & Roadmap Signals
- [#7399](https://github.com/anthropics/claude-plugins-official/issues/7399) asks for stricter schemas (`z.strictObject`) and a near-miss argument check in the MCP scaffold. It is a small docs and template change and could be accepted quickly.
- [#45](https://github.com/anthropics/claude-plugins-official/issues/45) asks for a published marketplace JSON schema. It has 6 👍, the most demand in this batch, but there is no sign of progress.
- [#7387](https://github.com/anthropics/claude-plugins-official/pull/7387) points toward making side-effecting or user-driven skills manual-only. Other skills may follow.

Likely next: #7405 and #7387, which are small, scoped fixes, and then #7401.

## 7. User Feedback Summary
- Plugin authors want tooling that works out of the box, including a resolvable schema for marketplace files.
- Users of the modernization tooling are hitting correctness problems in monorepos and multi-module codebases, where file names repeat.
- MCP server authors want fewer silent failures. Typos in tool arguments should be rejected, not ignored.
- Contributors are also looking at the project's security posture (CI injection) and at skill invocation behavior, which shows scrutiny of the supply chain and of autonomous triggering.

## 8. Backlog Watch
- [#45](https://github.com/anthropics/claude-plugins-official/issues/45) is open since 2025-12-21, with 6 👍 and 4 comments. It needs a maintainer decision on publishing or fixing the schema URL.
- [#7387](https://github.com/anthropics/claude-plugins-official/pull/7387) has been open since 2026-12-17 with no visible review, and is the oldest open PR.
- [#7401](https://github.com/anthropics/claude-plugins-official/pull/7401) is a security-relevant CI fix and should get priority review.
- [#7403](https://github.com/anthropics/claude-plugins-official/pull/7403) is a non-substantive PR and can be closed.

**Health:** Contributor engagement is healthy, with bugs reported and fix PRs filed within about a day. Maintainer response is not visible in this window: no merges, no closes of valid issues, and no releases. The review backlog is the main risk.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Digest — 2026-12-22

## 1. Today's Overview
The repository saw a burst of submission activity in the last 24h: 18 issues were updated, all open, with no PRs and no releases. 16 are new `[Resource]` submissions, and 14 of those already carry `validation-passed`. Two more are `[Resource]` submissions still awaiting validation (#4148, #4145). One is a broken-link report (#4151). Zero PR activity means the curation queue is intake-heavy and waiting on maintainer action. Discussion is minimal, with 0–2 comments per issue and no reactions.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed, and no issues were closed. The submissions are in the validation and approval pipeline, but none have been processed into the list yet.

## 4. Community Hot Topics
Engagement is low across the board. The most commented item is:
- [#4147 OhMySkills](https://github.com/hesreallyhim/awesome-claude-code/issues/4147), with 2 comments. It is one of **three** submissions of the same repo (see also [#4146](https://github.com/hesreallyhim/awesome-claude-code/issues/4146) and [#4145](https://github.com/hesreallyhim/awesome-claude-code/issues/4145)). They use different categories (Skills in #4146 and #4147, Configuration in #4145) and different submitters (aquarkgn on #4145 and #4147, Tyan517 on #4146).

Themes in the submissions:
- **Security and guardrails:** [Kneepad #4160](https://github.com/hesreallyhim/awesome-claude-code/issues/4160) and [OpenGuardrail #4158](https://github.com/hesreallyhim/awesome-claude-code/issues/4158). Both are pre-execution or PreToolUse-style guards. This suggests demand for safer autonomous operation.
- **Skills:** [OhMySkills](https://github.com/hesreallyhim/awesome-claude-code/issues/4147), [Live Call Assistant #4159](https://github.com/hesreallyhim/awesome-claude-code/issues/4159), [free-state-militia-regulations #4157](https://github.com/hesreallyhim/awesome-claude-code/issues/4157), [Awesome Web Scraping Skills #4154](https://github.com/hesreallyhim/awesome-claude-code/issues/4154) and [traxy-plugin #4148](https://github.com/hesreallyhim/awesome-claude-code/issues/4148). Skills are the most popular category.
- **Orchestration:** [WildCrane #4156](https://github.com/hesreallyhim/awesome-claude-code/issues/4156) and [kwant #4153](https://github.com/hesreallyhim/awesome-claude-code/issues/4153).
- **Creative media:** [HyperFrames #4152](https://github.com/hesreallyhim/awesome-claude-code/issues/4152) and [AI Video Agent Skills #4143](https://github.com/hesreallyhim/awesome-claude-code/issues/4143).
- **Utilities and observability:** [Meat Proxy Detector #4155](https://github.com/hesreallyhim/awesome-claude-code/issues/4155), [Ephedrine #4149](https://github.com/hesreallyhim/awesome-claude-code/issues/4149) (keeps a Mac awake while Claude works), [subscope #4150](https://github.com/hesreallyhim/awesome-claude-code/issues/4150) and [Anur #4144](https://github.com/hesreallyhim/awesome-claude-code/issues/4144).

## 5. Bugs & Stability
There are no code bugs. The one maintenance item is:
- [#4151 Broken links](https://github.com/hesreallyhim/awesome-claude-code/issues/4151): the listed resources `context-tax` (gethrbr/context-tax) and NotebookLM MCP (roomi-fields/notebooklm-mcp) return 404. The reporter checked with `git ls-remote` and in a signed-in browser. Severity is low, but it affects list quality. No fix PR exists yet.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests were filed. Indirect signals:
- Several categories keep drawing submissions: Skills, Security, Agent Orchestration (including the Dynamic Workflows subcategory), and Creative Media.
- Duplicate submissions of OhMySkills suggest the submission flow could do more duplicate detection or give clearer guidance.
- Some submissions have a weak fit with the list's scope. For example, [#4157](https://github.com/hesreallyhim/awesome-claude-code/issues/4157) is a skill about militia regulations, and maintainers may want to review its relevance.

## 7. User Feedback Summary
- Contributors want better safety tooling (guardrails, pre-execution checks) for agentic use.
- Cross-agent tooling is a use case: OhMySkills manages skills across Claude Code, Cursor and Codex.
- Local-first and self-hosted tools are common: kwant (a Rust binary with SQLite), OhMySkills (Rust CLI and Tauri) and Kneepad (local).
- Users build quality-of-life tools around session behavior, such as keeping a Mac awake and reading session transcripts.
- Automated validation appears to work. Most submissions have already passed it, with one comment each, likely the bot's.

## 8. Backlog Watch
Nothing here is long-unanswered, since all items were created on 2026-12-21. Items that need maintainer attention:
- **Duplicates:** consolidate or close #4145, #4146 and #4147 (OhMySkills), keeping a single correctly categorized entry.
- **Unvalidated:** [#4148 traxy-plugin](https://github.com/hesreallyhim/awesome-claude-code/issues/4148) and [#4145](https://github.com/hesreallyhim/awesome-claude-code/issues/4145) have no `validation-passed` label and no comments.
- **Broken links:** triage [#4151](https://github.com/hesreallyhim/awesome-claude-code/issues/4151) and remove or replace the two dead entries.
- **Queue size:** 14 validated submissions are waiting for approval. With no PR activity, this backlog will grow.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Digest — 2026-12-22

Source: VoltAgent/awesome-agent-skills. The data links point to VoltAgent/claude-code-skills.

## 1. Today's Overview
Activity is high for a curated list. 50 PRs were updated in the last 24h, and 43 of them were merged or closed. Only 7 are still open. One issue was updated, a closed tool submission. No releases shipped. The maintainers cleared a large backlog of older submissions dated 2026-12-13 to 2026-12-19, which points to a batch-triage pass. New submissions kept arriving the same day (#1804–#1811).

## 2. Releases
No new releases.

## 3. Project Progress
This is a curated list, so "progress" means submissions processed. Based on the visible titles, the closed PRs cover these areas.

- **Development and Testing**
  - [#1789 mobile-design-skills](https://github.com/VoltAgent/claude-code-skills/pull/1789)
  - [#1788 swift-security-skill](https://github.com/VoltAgent/claude-code-skills/pull/1788)
  - [#1773 qa-signoff](https://github.com/VoltAgent/claude-code-skills/pull/1773)
  - [#1761 code2image-master](https://github.com/VoltAgent/claude-code-skills/pull/1761)
  - [#1747 og-social-card-audit](https://github.com/VoltAgent/claude-code-skills/pull/1747)
- **Marketing**
  - [#1770 openclips/skills](https://github.com/VoltAgent/claude-code-skills/pull/1770)
  - [#1753 sequenzy-email-marketing](https://github.com/VoltAgent/claude-code-skills/pull/1753)
- **Specialized Domains**
  - [#1804 screenplay-skills](https://github.com/VoltAgent/claude-code-skills/pull/1804)
  - [#1741 auraflaa/yolf](https://github.com/VoltAgent/claude-code-skills/pull/1741)
  - [#1734 chainstack](https://github.com/VoltAgent/claude-code-skills/pull/1734)
  - [#1721 club-botguin](https://github.com/VoltAgent/claude-code-skills/pull/1721)
- **Other**
  - [#1759 klingai-tech/skills](https://github.com/VoltAgent/claude-code-skills/pull/1759)
  - [#1758 find-design-skills](https://github.com/VoltAgent/claude-code-skills/pull/1758)
- **Issue closed:** [#1797 ReMynd tool submission](https://github.com/VoltAgent/claude-code-skills/issues/1797)

The data doesn't say whether each PR was merged or closed without merging. I can't separate acceptances from rejections, and the figures above shouldn't be read as 43 additions.

## 4. Community Hot Topics
No item has a recorded comment count. Every PR shows "undefined" and the one issue has 0 comments. Discussion is minimal, and the 👍 count is 0 across the board. The recurring themes are:

- **Specialized Domains is the busiest category.**
  - Open PRs: [#1811 free-state-militia-regulations](https://github.com/VoltAgent/claude-code-skills/pull/1811), [#1809 daily-100-fund](https://github.com/VoltAgent/claude-code-skills/pull/1809), [#1805 qingchuan-meteo](https://github.com/VoltAgent/claude-code-skills/pull/1805).
  - Several closed PRs also target this category.
- **Maintenance cleanup:** [#1807](https://github.com/VoltAgent/claude-code-skills/pull/1807) proposes removing three listings whose repos now return 404 (`degausai/wonda`, `awss1i/checking-a-page`, `OyadotAI/oya-browser`). This is a link-rot concern.
- **Other open submissions:** [#1810 LumioAgentSpec](https://github.com/VoltAgent/claude-code-skills/pull/1810) (Development and Testing), [#1808 unbot](https://github.com/VoltAgent/claude-code-skills/pull/1808) (Marketing), [#1806 orca-starter](https://github.com/VoltAgent/claude-code-skills/pull/1806) (Context Engineering).

## 5. Bugs & Stability
No bugs or crashes were reported. The one stability signal is dead links: PR #1807 reports three listed repos that now return 404. It is open and awaiting review. Note that the author of #1807 (aijacob) is also the author of the unbot submission in #1808.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests came in. Signals from the PRs:

- Contributors want a **Context Engineering** category entry, and #1806 uses it.
- The tool-submission issue #1797 (ReMynd) suggests the list also gets non-skill tool submissions. It was closed, so that path may be handled by a different route.
- Link-health pruning like #1807 is likely to continue, so a periodic dead-link check may be useful.

## 7. User Feedback Summary
There is no direct feedback, since comments are absent. Contributor behavior shows a few things:

- **Self-promotion is common.** Several PRs are self-submissions, for example #1811 (CC0, self-submitted), #1808 (author) and #1770 (a company's open-source engine).
- **Contributors follow the guidelines.** PRs cite `CONTRIBUTING.md`, public `SKILL.md` files, descriptions of 10 words or fewer, and MIT licensing (#1759, #1773).
- **Niche or off-topic entries are appearing**, such as a militia-regulations review skill and a game for agents. This raises a curation-quality question.

## 8. Backlog Watch
The reviewed batch is reasonably current, with the oldest visible item created on 2026-12-13 (#1721). All 7 open PRs were created on 2026-12-21, so none are stale. The items that need maintainer attention are:

- [#1807](https://github.com/VoltAgent/claude-code-skills/pull/1807): removing dead listings is a quick win for list quality.
- [#1811](https://github.com/VoltAgent/claude-code-skills/pull/1811) and [#1809](https://github.com/VoltAgent/claude-code-skills/pull/1809): their fit with the list's scope and quality bar needs a judgment call.

The data covers only the top 20 of 50 PRs. Open items outside that sample could not be assessed.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*