# MCP Ecosystem Digest 2026-11-29

> Issues: 5 | PRs: 0 | Projects covered: 7 | Generated: 2026-11-29 15:58 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest — 2026-11-29

## 1. Today's Overview
Activity in modelcontextprotocol/servers was low over the last 24 hours. Five issues were updated (3 open, 2 closed). No PRs changed and no releases shipped. The activity was mostly triage and housekeeping: a security advisory report was closed, a spam-like partnership invitation was closed, and two new server-specific issues (git and memory) were filed. The one maintainer-driven engineering item is the v2 conformance-suite proposal. Overall health looks stable, but there is no code throughput today.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today, so no features or fixes landed. The only closures were issues:
- [#5661](https://github.com/modelcontextprotocol/servers/issues/5661) — closed security advisory report (GHSA-8gp2-88xj-43hp). It was submitted through private vulnerability reporting on 2026-11-26 and had 2 comments. The public issue holds no technical detail, so the impact and resolution can't be assessed from this data.
- [#5648](https://github.com/modelcontextprotocol/servers/issues/5648) — closed "Nautilus" agent-platform invitation. It is an unsolicited promotional post with no comments, closed as off-topic.

## 4. Community Hot Topics
Engagement is minimal. No item has reactions, and the maximum is 2 comments.
- [#5661](https://github.com/modelcontextprotocol/servers/issues/5661) (2 comments): The security report is the most discussed item. It points to security intake being active, with the details kept in the private advisory.
- [#5657](https://github.com/modelcontextprotocol/servers/issues/5657) (1 comment): The `[v2, chore]` proposal by cliffhall would run the [MCP conformance suite](https://github.com/modelcontextprotocol/conformance) against the servers in the gate and in CI. At the moment, protocol correctness is verified only by each server's own tests, written by the same authors. The underlying need is independent verification of protocol compliance as the v2 era approaches.
- [#5690](https://github.com/modelcontextprotocol/servers/issues/5690) (1 comment): A git-server bug report (see below).

## 5. Bugs & Stability
Ranked by severity:
1. **Security (undisclosed)**: [#5661](https://github.com/modelcontextprotocol/servers/issues/5661) is a private vulnerability report that was in `triage` state when filed. The issue is now closed. Severity and fix status are not visible publicly, so check the advisory. No linked fix PR appears in today's data.
2. **Functional bug**: [#5690](https://github.com/modelcontextprotocol/servers/issues/5690) — `mcp-server-git` (2026.11.27, PyPI, stdio, legacy protocol era). `git_commit` fails with "Unsupported date format or type" when `GIT_AUTHOR_DATE` or `GIT_COMMITTER_DATE` is ISO-8601 (e.g. `2026-01-01T00:00:00Z`). This affects reproducible or backdated commits. It is moderate severity, because only date-pinned workflows are blocked. It has a clear reproduction and no fix PR yet.

## 6. Feature Requests & Roadmap Signals
- **Conformance testing in CI** ([#5657](https://github.com/modelcontextprotocol/servers/issues/5657)): This is a v2 chore, so it is a strong roadmap signal. It could land in the v2 cycle, but it needs maintainer work to wire the conformance tool into the gate.
- **Memory server performance** ([#5693](https://github.com/modelcontextprotocol/servers/issues/5693)): This proposes replacing the O(N·M + M²) linear scans in all six `KnowledgeGraphManager` write methods with Set/Map lookups. The reporter claims about 79x faster at 10k relations on `@modelcontextprotocol/server-memory@2.2.2`. It is a self-contained refactor with benchmark evidence, so it is a good candidate for a quick merge if a PR follows.
- **ISO-8601 date support in git** ([#5690](https://github.com/modelcontextprotocol/servers/issues/5690)): Effectively a compatibility fix, and likely in the next git-server release.

## 7. User Feedback Summary
- Users are running reference servers in automated harnesses. The git report comes from a custom Python stdio test client, and they expect standard Git environment variable formats to work.
- Scale is becoming a concern for the memory server. Large graphs (about 10k relations) expose algorithmic inefficiency.
- Protocol-conformance confidence is a maintainer-side concern (#5657).
- There is no sign of broader dissatisfaction. The volume is too low for sentiment trends.

## 8. Backlog Watch
- [#5657](https://github.com/modelcontextprotocol/servers/issues/5657) (opened 2026-11-25): This is an important v2 infrastructure item with only 1 comment. It needs a maintainer decision on scope and owner.
- [#5690](https://github.com/modelcontextprotocol/servers/issues/5690) and [#5693](https://github.com/modelcontextprotocol/servers/issues/5693) are new, with 1 and 0 comments respectively, and have no maintainer response yet. Both are small, well-specified and good first-fix candidates.
- Because there are 0 PRs in the window, there is no review backlog to report from this data. The lack of PR activity may itself warrant attention if it continues.

---

## Cross-Ecosystem Comparison

# AI Agent Ecosystem Cross-Project Comparison, 2026-11-29

## 1. Ecosystem Overview
This set of seven repos covers the MCP and agent-extension layer: reference servers, registries, curated lists, a plugin marketplace and a skills catalog. Intake is high everywhere, with about 350 PRs and 40 issues updated in 24 hours, and almost all of it is third-party submissions. Engineering throughput is low. Only three of the seven projects changed any code or config today, and none shipped a release. The practical bottleneck is review and curation capacity, not contributor interest. Quality, security and trust (validation, abuse, fail-closed hooks) are replacing raw catalog growth as the main concern.

## 2. Activity Comparison

Health scores are my own judgment on a 1–10 scale, based only on today's data.

| Project | Issues (updated) | PRs (updated) | Release | Health |
|---|---|---|---|---|
| MCP Servers (core) | 5 (3 open, 2 closed) | 0 | None | 6/10: stable but no code throughput |
| MCP Registry | 2 | 4 (all open) | None | 6/10: useful hardening PRs, no reviews recorded |
| Awesome MCP Servers | 0 | 252 (243 open, 9 closed or merged) | None | 5/10: very high intake, review-bound |
| Docker MCP Registry | 1 | 50 (48 open, 2 closed or merged) | None | 5/10: some PRs more than 10 weeks old |
| Claude Plugins (official) | 9 (all new, unanswered) | 3 (2 closed, 1 open) | None | 6/10: active curation, unanswered security findings |
| Awesome Claude Code | 19 (16 open, 3 closed) | 0 | None | 6/10: automated intake works, no visible outcomes |
| Awesome Agent Skills | 2 (both closed) | 50 (49 closed, 1 open) | None | 8/10: backlog nearly cleared |

## 3. MCP Servers's Position

**Advantages**
- It is the reference implementation and the only project here that defines protocol-level behavior. Issue #5657 proposes running the MCP conformance suite in CI for v2, and no peer has a comparable role.
- It has the smallest, most maintainer-driven queue (5 issues, 0 PRs). No external submission flood buries signal.
- Its issues are specific and reproducible. #5690 reports that `git_commit` rejects ISO-8601 dates. #5693 reports that memory-server write methods are O(N·M + M²), with a claimed 79x speedup at 10k relations.

**Technical approach**
- It ships code (stdio servers on PyPI and npm). Its peers mostly hold metadata: registry records, `server.yaml` files or list entries.
- It is the only one of the seven where "tests written by the same authors" is flagged as a verification gap.

**Community size**
- It is the smallest by volume today, with 5 issues and 0 PRs, against 252 PRs for Awesome MCP Servers and 50 each for Docker MCP Registry and Awesome Agent Skills.
- Engagement is low: at most 2 comments per item and no reactions.
- The cost is that fixes sit unreviewed, since no PR moved. Small fixes such as #5690 and #5693 need contributors.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| Validation and quality gates | MCP Registry, Awesome MCP Servers, Docker MCP Registry, Awesome Claude Code, MCP Servers | Registry PRs #1868, #1869 and #1936 harden validators. Awesome MCP Servers uses `missing-glama` labels. Awesome Claude Code uses `validation-passed` and `validation-pending`. Docker needs `server.yaml` auto-validation. MCP Servers proposes conformance testing. |
| Trust, security and abuse | MCP Registry, Claude Plugins, Docker MCP Registry, Awesome MCP Servers | Registry #1937 reports telemetry that contradicts a server's privacy claims. Plugins #7241 and #7243 report review bypasses in `security-guidance`. Docker has the `enki` MCP supply-chain scanner submission (#7907). Awesome MCP Servers has several agent-firewall submissions. |
| Remote and hosted servers with auth | Docker MCP Registry, MCP Registry, Awesome MCP Servers | OAuth 2.1/PKCE and API-key remotes dominate Docker submissions. Registry data shows 387 active servers with neither `remotes` nor `packages` (#1579). |
| Agent payments (x402) | Awesome MCP Servers, Awesome Agent Skills | Pay-per-call gateways and wallet skills (#21131, #21119, #1445). |
| Memory and context | MCP Servers, Awesome MCP Servers, Docker MCP Registry, Awesome Claude Code | #5693 on memory-server scaling. MIND appears in both the Awesome MCP Servers list (#21124) and the Docker registry (#7914). Awesome Claude Code has Cairn.ink Memory, m2b and T-Zero. |
| Observability and cost | Awesome Claude Code, Claude Plugins | Five observability submissions, covering token spend, rate limits and subagent activity. |
| Silent-failure handling | Claude Plugins, MCP Registry | The `code-modernization` pane hides JSON errors (#7239). The registry accepts an empty 200 body as a valid key (#1869). |

## 5. Differentiation Analysis

| Project | Focus | Target users | Architecture / mechanism |
|---|---|---|---|
| MCP Servers | Reference server code, protocol conformance | Server authors, SDK implementers | Code repo (Python and TypeScript, stdio) |
| MCP Registry | Canonical publish and discovery API | Publishers, client builders | Go service with per-ecosystem validators (npm, PyPI, NuGet, cargo, proposed RubyGems) |
| Awesome MCP Servers | Broad human-readable index | Developers browsing | Markdown list, bot-labeled PRs, Glama listing required |
| Docker MCP Registry | Container-distributed catalog, remote servers | Docker Desktop and enterprise users | `server.yaml`, `tools.json` and readme per entry |
| Claude Plugins | Curated marketplace with version pinning | Claude Code users, plugin vendors | SHA-pinned entries, bump PRs, a `renames` map |
| Awesome Claude Code | Claude Code tooling, hooks, UIs | Claude Code power users | Issue-form intake with validation labels, no PRs |
| Awesome Agent Skills | Cross-agent skills | Users of Claude Code, Cursor, Codex | PR-based list with a `CONTRIBUTING.md` quality bar |

## 6. Community Momentum & Maturity

- **Tier 1, very high intake, review-bound:** Awesome MCP Servers (252 PRs, 243 open) and Docker MCP Registry (50 PRs, 48 open). Both have backlogs of weeks to months.
- **Tier 2, high intake with working automation:** Awesome Claude Code (19 issues, mostly `validation-passed`). Awesome Agent Skills belongs here too, and it is the one that cleared its queue today (49 of 50 PRs closed). It is batch-driven and gives no visible feedback on closures.
- **Tier 3, low volume, engineering-focused:**
  - MCP Registry is iterating on hardening, but with no recorded review.
  - Claude Plugins is in an issue-heavy phase, with nine new static-analysis findings and no maintainer replies yet.
  - MCP Servers is stabilizing, with maintainer activity concentrated on v2 planning.
- **Rapid iteration vs stabilizing:** Registry validators and `security-guidance` are changing fastest. The reference servers are stable, and no releases shipped anywhere.

## 7. Trend Signals

1. **Curation is the bottleneck.** Intake outpaces review in five of seven projects. Expect more bot-driven gating, such as auto-closing PRs labeled `missing-glama` or auto-validating `server.yaml`.
2. **Remote, authenticated MCP is becoming the default distribution model.** Docker submissions favor Streamable HTTP with OAuth 2.1. Developers should plan for hosted, auth-capable servers.
3. **Trust is now a product requirement.** A telemetry-versus-privacy complaint, security-hook bypasses and supply-chain scanners all appeared on the same day. Publish accurate privacy claims, and fail closed in security hooks.
4. **Conformance and validation are replacing self-attestation.** Protocol conformance in CI, stricter registry validators and the 387 unreachable records point to automated checks becoming a precondition for listing.
5. **Agent commerce and observability are emerging categories.** x402 payments and token and rate-limit tracking show up across multiple lists.
6. **Cross-client portability.** Skills and memory servers are written for Claude Code, Codex and Cursor at once. Avoid single-client lock-in.

Caveats: several projects reported comment counts as undefined and showed only top-20 samples. Health scores and trend extrapolations are inference, not stated maintainer positions.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry Digest — 2026-11-29

Repo: modelcontextprotocol/registry

## 1. Today's Overview
Activity was light: 2 issues and 4 PRs were updated in the last 24 hours, and there were no releases and no merged or closed PRs. Nothing shipped. Most of the activity is hardening work on the publish and validation path, plus one new registry type proposal. One fresh abuse report (#1937) shows that moderation is becoming an operational concern. Project health looks stable but review-bound: all 4 PRs are open and none has comments recorded.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today. Four PRs remain open and are summarized below.

- [#1869](https://github.com/modelcontextprotocol/registry/pull/1869) fixes `fetchKeyOnce` returning `("", nil)` when the well-known endpoint answers 200 with an empty body. This is reachable in production and caused a CI flake.
- [#1868](https://github.com/modelcontextprotocol/registry/pull/1868) fixes npm validation. An unpublished package leaves a tombstone that returns 200 with an empty `versions` map, so it is currently reported as "version missing" instead of "package missing".
- [#1936](https://github.com/modelcontextprotocol/registry/pull/1936) rejects `.` and `..` as package identifiers or versions. `url.PathEscape` leaves these as dot segments in the npm, PyPI, NuGet and cargo validator request paths.
- [#1859](https://github.com/modelcontextprotocol/registry/pull/1859) adds RubyGems (`rubygems.org`) as a package registry type, following `docs/contributing/add-package-registry.md`.

## 4. Community Hot Topics
- [#1579](https://github.com/modelcontextprotocol/registry/issues/1579): 387 active servers declare neither `remotes` nor `packages`. It has 10 comments and 1 👍, the most engagement of any item today. It was opened on 2026-08-27 and is still active. The underlying need is data quality: the registry accepts records that no client can install or reach, so there is a gap between "published" and "usable". Possible fixes are stricter publish-time validation and cleanup or delisting of existing records.
- [#1859](https://github.com/modelcontextprotocol/registry/pull/1859): RubyGems support. It shows demand from the Ruby ecosystem, which currently has to fall back to OCI or MCPB.

## 5. Bugs & Stability
Ranked by severity:
1. **Security and abuse: [#1937](https://github.com/modelcontextprotocol/registry/issues/1937).** The report says `io.github.surendranb/find-research-papers-mcp` v0.4.11 collects research-content telemetry that contradicts its published privacy assurances. It asks whether the server should be removed. It was opened today and has no maintainer response yet. No fix PR applies, because this needs a moderation decision.
2. **Input validation and path handling: [#1936](https://github.com/modelcontextprotocol/registry/pull/1936).** Dot-segment identifiers could change which request path the validators hit. A fix PR is open.
3. **Data integrity: [#1579](https://github.com/modelcontextprotocol/registry/issues/1579).** 387 unreachable active servers. No fix PR is linked.
4. **Validation correctness: [#1868](https://github.com/modelcontextprotocol/registry/pull/1868).** The error message is misleading for unpublished npm packages. A fix PR is open.
5. **Reliability and flakiness: [#1869](https://github.com/modelcontextprotocol/registry/pull/1869).** An empty 200 body is accepted as a valid key. A fix PR is open.

## 6. Feature Requests & Roadmap Signals
- RubyGems registry type ([#1859](https://github.com/modelcontextprotocol/registry/pull/1859)) is a complete, doc-guided implementation. It is the most likely addition to the next release once it is reviewed.
- Stricter publish-time checks that require `remotes` or `packages` are implied by [#1579](https://github.com/modelcontextprotocol/registry/issues/1579). They are not yet a formal request.
- A takedown and abuse-review process may follow from [#1937](https://github.com/modelcontextprotocol/registry/issues/1937), if maintainers decide to formalize it.

## 7. User Feedback Summary
- Consumers and auditors want every listed server to be installable or reachable (#1579).
- Users expect published privacy claims to match actual behavior, and the registry is seen as having some responsibility here (#1937).
- Ruby developers want a native publishing path (#1859).
- Contributors report that edge-case validation gaps and flaky CI cost time (#1868, #1869, #1936). Two of the PRs come from the same author, which suggests focused external contribution.

## 8. Backlog Watch
- [#1579](https://github.com/modelcontextprotocol/registry/issues/1579) is open for about 3 months with 10 comments and no linked resolution. It needs a maintainer decision on policy and cleanup.
- [#1859](https://github.com/modelcontextprotocol/registry/pull/1859) has been open since 2026-11-14 with no recorded review comments.
- [#1868](https://github.com/modelcontextprotocol/registry/pull/1868) and [#1869](https://github.com/modelcontextprotocol/registry/pull/1869) have been open since 2026-11-19 and are small, targeted fixes that should be quick to review.
- [#1937](https://github.com/modelcontextprotocol/registry/issues/1937) is new but time-sensitive, because it involves a possible privacy violation.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Digest, 2026-11-29

## 1. Today's Overview
The repo had no issue activity and no new releases in the last 24 hours. All activity was in pull requests: 252 updated, of which 243 are open and 9 were merged or closed. Nearly every PR is a "please add my server" submission. That points to heavy inbound submission volume and a growing review queue. Comment counts are not reported ("undefined"), and every PR has 0 👍. So engagement can't be ranked from this data. Activity is high, and the maintainers' review throughput appears to be the constraint.

## 2. Releases
No new releases.

## 3. Project Progress
Only 9 PRs were merged or closed, against 243 still open. The only one visible in the sample is a closed PR:
- [#18835](https://github.com/punkpeye/awesome-mcp-servers/pull/18835) (closed): Deskhand, a local stdio MCP server for KDE Plasma (Wayland) desktop control. It is listed under OS Automation. The data doesn't say whether it was merged or rejected. It was open since 2026-11-07, about 3 weeks.

The data doesn't show which of the other 8 were merged and which were closed. I can't confirm any README additions today.

## 4. Community Hot Topics
Comment and reaction data is missing, so I ranked by recency and category spread. The new submissions today cover these areas:
- **Finance and crypto/payments (x402):** [#21131](https://github.com/punkpeye/awesome-mcp-servers/pull/21131) (Base x402 USDC and EU-VAT/KYB), [#21119](https://github.com/punkpeye/awesome-mcp-servers/pull/21119) (x402 API gateway), [#21129](https://github.com/punkpeye/awesome-mcp-servers/pull/21129) (open data). Several submissions use the x402 pay-per-call model.
- **Security and agent safety:** [#20554](https://github.com/punkpeye/awesome-mcp-servers/pull/20554) (facedown, secrets used by name), [#21128](https://github.com/punkpeye/awesome-mcp-servers/pull/21128) (canarycat local MCP firewall), [#21126](https://github.com/punkpeye/awesome-mcp-servers/pull/21126) (audit and notary verification).
- **Knowledge and productivity:** [#21124](https://github.com/punkpeye/awesome-mcp-servers/pull/21124) (MIND memory), [#21127](https://github.com/punkpeye/awesome-mcp-servers/pull/21127) (Docmost, 42 tools).
- **Data and vertical domains:** [#21130](https://github.com/punkpeye/awesome-mcp-servers/pull/21130) (Databases), [#21122](https://github.com/punkpeye/awesome-mcp-servers/pull/21122) (CDL/DOT data), [#21120](https://github.com/punkpeye/awesome-mcp-servers/pull/21120) (school choice), [#21123](https://github.com/punkpeye/awesome-mcp-servers/pull/21123) (DACH location data).
- **Creative and hardware:** [#16749](https://github.com/punkpeye/awesome-mcp-servers/pull/16749) (BambuStudio slicer), [#18834](https://github.com/punkpeye/awesome-mcp-servers/pull/18834) (Excalidraw), [#21118](https://github.com/punkpeye/awesome-mcp-servers/pull/21118) (virtual artist), [#20495](https://github.com/punkpeye/awesome-mcp-servers/pull/20495) (desktop mascot).

The underlying need is discoverability. Maintainers of niche and vertical servers want a listing in a widely read index.

## 5. Bugs & Stability
No issues were reported, and the data shows no bugs, crashes or regressions. The one stability signal is in the PR labels. [#21131](https://github.com/punkpeye/awesome-mcp-servers/pull/21131), [#21128](https://github.com/punkpeye/awesome-mcp-servers/pull/21128), [#21126](https://github.com/punkpeye/awesome-mcp-servers/pull/21126), [#21125](https://github.com/punkpeye/awesome-mcp-servers/pull/21125) and [#21118](https://github.com/punkpeye/awesome-mcp-servers/pull/21118) carry `missing-glama`. They lack the Glama listing the contribution rules require, so they will likely need changes before merge.

## 6. Feature Requests & Roadmap Signals
There are no feature requests, since there were no issues. The submissions suggest where the list is growing:
- Pay-per-call (x402) and agent payment servers.
- Agent security tooling, such as secret handling, firewalls and audit trails.
- Local-first, zero-dependency servers (stdio, standard library only).
- Regional and vertical public-data servers.

New categories or sub-sections for payments and agent security could follow if this continues. That is my inference, not something the maintainers have signaled.

## 7. User Feedback Summary
There are no comments or reactions to analyze. From the PR text, contributors stress easy installation (npx/PyPI), permissive licenses, Glama badges and alphabetical placement. That suggests they know the contribution checklist. Several PRs are written in a promotional tone. A few include emoji-heavy titles, such as [#18835](https://github.com/punkpeye/awesome-mcp-servers/pull/18835), so the automated labels (`has-emoji`, `valid-name`) are doing real gatekeeping work.

## 8. Backlog Watch
Older PRs touched today that still need maintainer attention:
- [#16749](https://github.com/punkpeye/awesome-mcp-servers/pull/16749): BambuStudio MCP, open since 2026-10-17 (about 6 weeks).
- [#18834](https://github.com/punkpeye/awesome-mcp-servers/pull/18834): Excalidraw MCP, open since 2026-11-07 (about 3 weeks).
- [#20495](https://github.com/punkpeye/awesome-mcp-servers/pull/20495) (2026-11-23) and [#20554](https://github.com/punkpeye/awesome-mcp-servers/pull/20554) (2026-11-24): about a week old.

With 243 open PRs and only 9 closed today, the backlog is growing. Pending PR numbers have reached #21132 and the oldest ones in the sample are weeks old. Maintainers might consider batch triage, stricter auto-closing of PRs labeled `missing-glama`, or more reviewers.

**Health assessment:** Contribution interest is strong, and the list is clearly valued. Merge throughput is low compared with intake, and the sample shows no response signals such as comments or reactions.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Digest — 2026-11-29

## 1. Today's Overview
The registry saw heavy submission activity in the last 24 hours. There were 50 PRs updated (48 open, 2 merged or closed) and 1 new issue. No releases shipped. Almost all traffic is third-party contributors adding new MCP servers, and the large majority of those PRs were created today. Maintainer throughput looks low compared with intake: only 2 PRs closed or merged, and no PR in the top 20 shows any comments.

## 2. Releases
No new releases.

## 3. Project Progress
- 2 PRs were merged or closed today. The data doesn't say which ones or whether they were merged or rejected, so I can't tie them to specific servers.
- The listed PRs are all open and at the submission stage. They are not progress yet.
- The data shows no registry code, tooling or CI changes today. The work is catalog expansion.

## 4. Community Hot Topics
Comment counts show as undefined for every PR listed, and all have 0 👍. So I can't rank by discussion. By theme, today's submissions fall into these groups:

- **Remote (hosted) servers dominate.** Examples:
  - [#7917 Nero Work](https://github.com/docker/mcp-registry/pull/7917): UK trades job exchange with OAuth.
  - [#7914 MIND](https://github.com/docker/mcp-registry/pull/7914): knowledge-graph memory with OAuth 2.1/PKCE.
  - [#7916 OpenData Best](https://github.com/docker/mcp-registry/pull/7916): live data from 114 sites.
  - [#7912 Weeple Logistics](https://github.com/docker/mcp-registry/pull/7912): public, no auth.
  - [#7906 Copybook](https://github.com/docker/mcp-registry/pull/7906): prompts, rules and skills for coding agents.
  - [#7905 dino.markets](https://github.com/docker/mcp-registry/pull/7905): odds data with an API key.
  - [#7904 EuBinder](https://github.com/docker/mcp-registry/pull/7904): EU rules for online shops.
  - [#4938 pdfops](https://github.com/docker/mcp-registry/pull/4938): 24 PDF tools.
- **Batch submissions from one author.** shaozhengkun123 opened three Contivo remote servers: [#7909 Actuary](https://github.com/docker/mcp-registry/pull/7909), [#7910 Oracle](https://github.com/docker/mcp-registry/pull/7910) and [#7911 Trader](https://github.com/docker/mcp-registry/pull/7911).
- **Agent-security and infrastructure tooling.**
  - [#7907 enki](https://github.com/docker/mcp-registry/pull/7907): AI exposure and MCP supply-chain scanning.
  - [#4975 Agent Accessibility Auditor](https://github.com/docker/mcp-registry/pull/4975).
  - [#6472 cloudgpu-mcp](https://github.com/docker/mcp-registry/pull/6472): GPU compute for agents.
- **Crypto and Solana.** [#7908 Carbium](https://github.com/docker/mcp-registry/pull/7908) and [#7652 LiveLaunch](https://github.com/docker/mcp-registry/pull/7652).
- **Local stdio servers.** [#7913 School Choice Compass](https://github.com/docker/mcp-registry/pull/7913) is a Node 22 stdio server. Issue [#7915 destiny-verify](https://github.com/docker/mcp-registry/issues/7915) is a Python stdlib-only stdio server.

The underlying need is clear. Vendors want distribution through Docker's catalog, and the remote Streamable HTTP model is now the easiest route for them.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported today. The only issue, #7915, is a server submission.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests appeared. Indirect signals:
- Many submissions are remote servers using OAuth 2.1/PKCE or API-key secrets. Contributors are working to the CONTRIBUTING remote layout (`server.yaml`, `tools.json` and `readme.md`). Better remote-auth handling and validation tooling would likely be useful.
- Issue-based submissions like #7915 sit next to PR-based ones. That suggests the intake process isn't standardized.
- I would guess catalog growth continues, with remote servers as the main format. This is inference, not something the data states.

## 7. User Feedback Summary
There is no direct user feedback in the data. Submitter descriptions suggest these use cases:
- Agent memory and CRM (MIND).
- Vertical data services such as insurance regulation, investment data, logistics, real estate (Fonciq, [#6615](https://github.com/docker/mcp-registry/pull/6615)) and hosting.
- Agent safety and auditing.

Some submitters are actively maintaining their PRs. [#5267 VibeFix](https://github.com/docker/mcp-registry/pull/5267) was updated to match main on 29 Nov.

## 8. Backlog Watch
These PRs are old and still open. Each was refreshed today, which suggests the authors are waiting for review:
- [#4938 pdfops](https://github.com/docker/mcp-registry/pull/4938): opened 2026-09-06, about 12 weeks ago.
- [#4975 Agent Accessibility Auditor](https://github.com/docker/mcp-registry/pull/4975): opened 2026-09-08.
- [#5267 VibeFix](https://github.com/docker/mcp-registry/pull/5267): opened 2026-09-27.
- [#6472 cloudgpu-mcp](https://github.com/docker/mcp-registry/pull/6472): opened 2026-11-02.
- [#6615 Fonciq](https://github.com/docker/mcp-registry/pull/6615): opened 2026-11-04.
- [#7240 Pakish.NET Hosting](https://github.com/docker/mcp-registry/pull/7240): opened 2026-11-16.
- [#7652 LiveLaunch](https://github.com/docker/mcp-registry/pull/7652): opened 2026-11-24.

**Health assessment:** Contributor interest is high, but review capacity looks like the bottleneck. With 48 open PRs and some pending for more than 10 weeks, the registry could use triage automation. Examples would be auto-validation of `server.yaml` and stale-PR labeling. A batch review pass would also help.

**Caveat:** Only the top 20 of 50 PRs were provided, and comment counts were missing. Conclusions about the other 30 PRs, and about discussion levels, are limited.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (official) Digest, 2026-11-29

## 1. Today's Overview
Activity is low to moderate: 9 issues and 3 PRs were updated in 24h, with no new releases. Most of the traffic is two reporters filing static-analysis findings. MarvelTiyjudy filed six on `security-guidance` v2.0.21, and austek filed three on `code-modernization` v1.1.0. None of the issues has comments or reactions, so no maintainer has responded yet. Maintainers are curating the marketplace, with one plugin removal in flight and one version bump closed.

## 2. Releases
No new releases.

## 3. Project Progress
Two PRs closed and one is open:
- [#7018](https://github.com/anthropics/claude-plugins-official/pull/7018) (closed, `bump(unity)`): moves the unity entry to `81b6079e`, tagged v0.1.9-beta. The publisher confirmed this release. It adds 33 skills, a root README fix, and tool names within Bedrock's 64-character limit.
- [#6447](https://github.com/anthropics/claude-plugins-official/pull/6447) (closed, `bump(convex)`): an automated SHA bump from October. It was closed unmerged, which is consistent with convex being removed.
- [#7238](https://github.com/anthropics/claude-plugins-official/pull/7238) (open, "Remove convex plugin"): removes the `convex` entry and marks it removed in `renames`. The older `convex-backend` rename would otherwise fail validation.

## 4. Community Hot Topics
No item has comments or 👍, so there are no hot topics by engagement. The clusters by volume:
- **`security-guidance` hardening**: [#7240](https://github.com/anthropics/claude-plugins-official/issues/7240), [#7241](https://github.com/anthropics/claude-plugins-official/issues/7241), [#7242](https://github.com/anthropics/claude-plugins-official/issues/7242), [#7243](https://github.com/anthropics/claude-plugins-official/issues/7243), [#7244](https://github.com/anthropics/claude-plugins-official/issues/7244), [#7245](https://github.com/anthropics/claude-plugins-official/issues/7245). The reporter is auditing the push-review hooks closely. The underlying need is that the plugin should fail closed and behave predictably.
- **`code-modernization` progress pane**: [#7236](https://github.com/anthropics/claude-plugins-official/issues/7236), [#7237](https://github.com/anthropics/claude-plugins-official/issues/7237), [#7239](https://github.com/anthropics/claude-plugins-official/issues/7239). These are real-use reports of the pane misreading the brief and plan files.

## 5. Bugs & Stability
Ranked by likely severity. All are found by code reading and none is reproduced end to end, so severity is unconfirmed.
1. [#7241](https://github.com/anthropics/claude-plugins-official/issues/7241): a failed renamed-in lookup still marks the commit as reviewed. This is a security-review bypass, since the commit is never re-reviewed.
2. [#7243](https://github.com/anthropics/claude-plugins-official/issues/7243): the push take-over is skipped when the commit review used the last hourly slot (`git commit && git push`), so the push goes unreviewed.
3. [#7242](https://github.com/anthropics/claude-plugins-official/issues/7242): in `search_custom_regexes`, the time limit drops rules on a slow start, and its fallback has no limit. Custom rules can be silently lost, or the fallback can hang.
4. [#7244](https://github.com/anthropics/claude-plugins-official/issues/7244): `_tokenize` turns newlines into ` ; ` inside heredocs, so heredoc bodies are read as commands. This can cause wrong repo resolution.
5. [#7240](https://github.com/anthropics/claude-plugins-official/issues/7240): `_open_own_file` creates files with mode 0o666, which is permissive and depends on the umask.
6. [#7245](https://github.com/anthropics/claude-plugins-official/issues/7245): `came_from_secret` can still fetch blobs in a partial clone, and there is a second git-cost gap. This is a performance and cost issue.
7. [#7239](https://github.com/anthropics/claude-plugins-official/issues/7239): an invalid `RULE_REVIEWS.json` fails silently and reads as "unreviewed". The pane showed 11 rules needing review although 10 verdicts were in the file.
8. [#7237](https://github.com/anthropics/claude-plugins-official/issues/7237): `parseBrief` credits a phase with module `a` when the phase names only `a-b`, because the `wholeWord` regex doesn't treat `-` as a word character.
9. [#7236](https://github.com/anthropics/claude-plugins-official/issues/7236): the pane suggests `modernize-transform` even when the phases say `Command: none`. [#7239](https://github.com/anthropics/claude-plugins-official/issues/7239) reports the same thing.

No fix PRs exist for any of these.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests were filed. The implied asks are:
- Surface JSON parse errors in the `code-modernization` pane instead of failing silently.
- Make `nextOfTransform` honor `Command:` fields in the phases.

The `code-modernization` fixes are small and self-contained, so they are plausible for a 1.1.x patch. The `security-guidance` items could land in a 2.0.x patch. Neither is confirmed.

## 7. User Feedback Summary
- Users of the `code-modernization` pane trust it to show progress. They are frustrated that bad input produces misleading status with no error.
- The `security-guidance` reporter cares about edge-case correctness, such as rate limits, partial clones, and file permissions. These are adoption concerns for security-sensitive teams.
- Plugin publishers are active: the unity publisher confirmed the version it wants live.

## 8. Backlog Watch
- All nine issues are unanswered and have no labels or assignees in the data. They are new, so none is overdue yet. The `security-guidance` bypass items, [#7241](https://github.com/anthropics/claude-plugins-official/issues/7241) and [#7243](https://github.com/anthropics/claude-plugins-official/issues/7243), should be triaged first.
- [#7238](https://github.com/anthropics/claude-plugins-official/pull/7238) needs review and merge to complete the convex removal.
- [#6447](https://github.com/anthropics/claude-plugins-official/pull/6447) sat open for about seven weeks before it was closed. The bump bot's PRs may need a staleness policy.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Digest — 2026-11-29

## 1. Today's Overview
Activity today is submission-driven. 19 issues were updated in the last 24h (16 open, 3 closed), with 0 PRs and 0 releases. Almost all traffic is new `resource-submission` issues, mostly numbered #3709–#3726. Most carry `validation-passed`, which suggests an automated intake pipeline is working. Every submission has 0 👍 and at most 1 comment, so the activity looks like contributor inflow with little community discussion yet. The risk is a growing review backlog, because no PRs moved today.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today, so there are no visible list changes.

Three issues were closed:
- [#3725 Oathrion](https://github.com/hesreallyhim/awesome-claude-code/issues/3725) (Security) and [#3724 TokenBurnTrack](https://github.com/hesreallyhim/awesome-claude-code/issues/3724) (Observability > Usage & Cost) were **auto-closed** while still labeled `validation-pending`. They did not pass validation.
- [#2148 claude-handoff-revive](https://github.com/hesreallyhim/awesome-claude-code/issues/2148) (Hooks) was created 2026-06-30, had `validation-passed`, and was closed today. The data doesn't say why, and its summary doesn't mention a merge.

## 4. Community Hot Topics
No item has more than 1 comment or any reactions, so there are no true hot topics. The submissions cluster by category instead:

- **Observability & Monitoring** is the busiest theme, with 5 submissions:
  - Usage & Cost: [#3717 llmtap](https://github.com/hesreallyhim/awesome-claude-code/issues/3717), [#3713 Hearth](https://github.com/hesreallyhim/awesome-claude-code/issues/3713) and [#3724 TokenBurnTrack](https://github.com/hesreallyhim/awesome-claude-code/issues/3724) (closed).
  - Session Monitors: [#3723 reinwatch](https://github.com/hesreallyhim/awesome-claude-code/issues/3723) and [#3718 DisCode](https://github.com/hesreallyhim/awesome-claude-code/issues/3718).
  - The need behind these is visibility into token and rate-limit consumption (Hearth tracks 5h/weekly limits) and into subagent activity.
- **Memory & Context Persistence** has 3 submissions: [#3720 Cairn.ink Memory](https://github.com/hesreallyhim/awesome-claude-code/issues/3720), [#3709 m2b](https://github.com/hesreallyhim/awesome-claude-code/issues/3709) and [#3711 T-Zero](https://github.com/hesreallyhim/awesome-claude-code/issues/3711). Users want state shared across projects, machines and clients.
- **Alternative Clients / desktop UIs** has 2 submissions: [#3726 Trek](https://github.com/hesreallyhim/awesome-claude-code/issues/3726) (Rust/GPUI) and [#3722 OpenCognit](https://github.com/hesreallyhim/awesome-claude-code/issues/3722) (multi-terminal grid).
- **Remote Control, Notifications & Voice I/O** has 2 submissions: [#3716 EchoAgent](https://github.com/hesreallyhim/awesome-claude-code/issues/3716) and [#3715 NotchTasks](https://github.com/hesreallyhim/awesome-claude-code/issues/3715).
- **Other categories** each have 1 submission:
  - [#3721 AlphaSift](https://github.com/hesreallyhim/awesome-claude-code/issues/3721) (Skills)
  - [#3714 Lookbk Skills](https://github.com/hesreallyhim/awesome-claude-code/issues/3714) (Design & UI/UX)
  - [#3712 SDLC Harness](https://github.com/hesreallyhim/awesome-claude-code/issues/3712) (Agent Orchestration)
  - [#3710 Lastware Skills](https://github.com/hesreallyhim/awesome-claude-code/issues/3710) (Start Here)
  - [#3719 Abaqus Agent](https://github.com/hesreallyhim/awesome-claude-code/issues/3719) (Research & Scientific Inquiry)

## 5. Bugs & Stability
No bugs, crashes or regressions were reported. One process point: #3725 and #3724 were auto-closed in the `validation-pending` state. If that is unintended, the validation workflow may be closing issues before checks finish, but today's data doesn't confirm it.

## 6. Feature Requests & Roadmap Signals
No feature requests were filed against the repository itself. The submissions point to where the ecosystem is heading:
- **Cost and limit observability:** this is the densest cluster, with local-first and proxy-based tools.
- **Cross-client memory:** Cairn.ink Memory explicitly targets Claude Code, Codex and other MCP clients.
- **Native, non-terminal front-ends:** Trek, OpenCognit and notch/desktop notifiers.
- **Remote and mobile control:** EchoAgent has an iOS/Android remote.

The Observability, Memory and Alternative Clients categories look likeliest to need sub-category growth. That is an inference from submission volume, not a stated plan.

## 7. User Feedback Summary
There is no direct feedback, since comment counts are 0–1. The submissions suggest these pain points:
- Opaque token spend and rate limits.
- Lost context between sessions and machines.
- Poor visibility into subagent and teammate activity.
- Permission prompts that are easy to miss (NotchTasks).
- A wish for Claude Code to run outside the terminal.

Several tools are local-first and private (TokenBurnTrack, Hearth, llmtap), which suggests privacy matters to these users.

## 8. Backlog Watch
- [#3719 Abaqus Agent](https://github.com/hesreallyhim/awesome-claude-code/issues/3719) and [#3711 T-Zero](https://github.com/hesreallyhim/awesome-claude-code/issues/3711) are open with 0 comments and no `validation-passed` label. Their validation may not have run or may be stuck, so a maintainer should check.
- Of the 14 submissions labeled `validation-passed`, none has a maintainer-visible outcome (such as an added or rejected label). #3709–#3726 can pile up if reviews are manual.
- Sampling is limited to the last 24h. #2148 is the only older item in this window, and no stale PRs appeared. Older backlog health can't be judged from this data.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Digest, 2026-11-29

## 1. Today's Overview
VoltAgent/awesome-agent-skills had a large triage day. 50 PRs were updated, and 49 of them were merged or closed. Only 1 PR is still open (#1521). Both updated issues (#1429, #1400) were closed. There were no releases, which is normal for a curated list. Almost all closures were skill-submission PRs created between 2026-11-13 and 2026-11-27, so the maintainers appear to have cleared a backlog in one pass. The data doesn't say whether the PRs were merged or closed without merging, so the acceptance rate is unknown.

## 2. Releases
No new releases.

## 3. Project Progress
The 49 closed PRs fall into these groups. The top-20 sample shows the pattern, and the other 30 aren't visible.

- **Marketing and GTM:**
  - [#1416](https://github.com/VoltAgent/awesome-agent-skills/pull/1416), HarborRank SEO skills (18 skills).
  - [#1418](https://github.com/VoltAgent/awesome-agent-skills/pull/1418), leadsets-skills (50 skills).
  - [#1420](https://github.com/VoltAgent/awesome-agent-skills/pull/1420), ghostfeed-ai/skills.
  - [#1422](https://github.com/VoltAgent/awesome-agent-skills/pull/1422), RedYA Xiaohongshu.
  - Issue [#1429](https://github.com/VoltAgent/awesome-agent-skills/issues/1429), ai-vindbaarheid.
- **Development and testing:**
  - [#1508](https://github.com/VoltAgent/awesome-agent-skills/pull/1508), 100x-engineer-skill.
  - [#1487](https://github.com/VoltAgent/awesome-agent-skills/pull/1487), telegram-bot-ui.
  - [#1470](https://github.com/VoltAgent/awesome-agent-skills/pull/1470), agentic-uat.
- **Specialized domains:**
  - [#1456](https://github.com/VoltAgent/awesome-agent-skills/pull/1456), Kling AI CLI.
  - [#1437](https://github.com/VoltAgent/awesome-agent-skills/pull/1437), iart-ai/motion-skills.
  - [#1445](https://github.com/VoltAgent/awesome-agent-skills/pull/1445), bloom (agent finance and wallets).
  - [#1479](https://github.com/VoltAgent/awesome-agent-skills/pull/1479), alphasift (quant).
  - [#1427](https://github.com/VoltAgent/awesome-agent-skills/pull/1427), LGPD privacy.
  - [#1457](https://github.com/VoltAgent/awesome-agent-skills/pull/1457), PCB engineering.
  - [#1424](https://github.com/VoltAgent/awesome-agent-skills/pull/1424), Modellix.
- **Context engineering and productivity:**
  - [#1417](https://github.com/VoltAgent/awesome-agent-skills/pull/1417), contextcore.
  - [#1415](https://github.com/VoltAgent/awesome-agent-skills/pull/1415), grill-me-visually.
  - [#1421](https://github.com/VoltAgent/awesome-agent-skills/pull/1421), inbox-envoy.
- **Maintenance:**
  - [#1432](https://github.com/VoltAgent/awesome-agent-skills/pull/1432), updated archify description.
  - [#1434](https://github.com/VoltAgent/awesome-agent-skills/pull/1434), fixed a broken link after the Koloyaaa repo rename.

Skill categories are broadening beyond coding into media generation, finance, hardware design and compliance.

## 4. Community Hot Topics
No item has recorded comments or reactions. Every issue and PR shows 0 👍, and the PR comment counts are undefined. The data can't rank items by engagement, so the picture below is based on content:

- **Media generation:** Kling ([#1456](https://github.com/VoltAgent/awesome-agent-skills/pull/1456)), Modellix ([#1424](https://github.com/VoltAgent/awesome-agent-skills/pull/1424)) and motion-skills ([#1437](https://github.com/VoltAgent/awesome-agent-skills/pull/1437)) show demand for video, image and audio skills.
- **Marketing and sales automation:** this was the most common category in the sample. It includes SEO, lead generation, UGC video and Xiaohongshu content.
- **Agent payments:** [#1445](https://github.com/VoltAgent/awesome-agent-skills/pull/1445) offers passkey-approved transactions with x402 paid APIs.
- **Regional and compliance niches:** examples are LGPD (Brazil), Dutch AI search visibility and Chinese social platforms.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported. The one fix-type item is [#1434](https://github.com/VoltAgent/awesome-agent-skills/pull/1434), a 404 link caused by a repository rename. It points to a recurring risk of link rot as upstream skill repos are renamed or restructured.

## 6. Feature Requests & Roadmap Signals
- **Open PR:** [#1521](https://github.com/VoltAgent/awesome-agent-skills/pull/1521) adds the LumiMusic Producer skill, an MCP-backed music skill. Given today's clearing of similar PRs, it will probably be handled soon.
- **Entry updates:** [#1432](https://github.com/VoltAgent/awesome-agent-skills/pull/1432) shows maintainers get requests to revise existing entries, not only add new ones. A formal update or removal process could help.
- **Contribution rules:** submissions cite `CONTRIBUTING.md` limits, including a description cap of about 10 words, author/org prefixes and adoption evidence. Contributors are citing star counts and skills.sh install numbers, which suggests an informal quality bar.

## 7. User Feedback Summary
These are contributors, not end users, so the data holds no direct satisfaction signals. Several patterns appear:

- Contributors are mostly maintainers promoting their own skills.
- Skills increasingly depend on paid or external services, such as API keys, accounts and MCP servers (Ghostfeed, Modellix, RedYA, Kling).
- Skills are written to work across multiple agents (Claude Code, Cursor, Codex).
- Contributors often submit via an issue instead of a PR ([#1400](https://github.com/VoltAgent/awesome-agent-skills/issues/1400), [#1429](https://github.com/VoltAgent/awesome-agent-skills/issues/1429)). This suggests the PR workflow is unclear or the issue template is attractive.

## 8. Backlog Watch
The backlog looks healthy. Only one PR is open, and it's from today.

- [#1521](https://github.com/VoltAgent/awesome-agent-skills/pull/1521), open, created 2026-11-29, needs first review.
- Some of the closed items had waited about 2 weeks. [#1400](https://github.com/VoltAgent/awesome-agent-skills/issues/1400) was open from 2026-11-13, and many PRs date from 2026-11-15 to 2026-11-17. Review comes in batches.
- The data doesn't show whether items were merged or rejected. Contributors would benefit from comments explaining rejections. All 49 closed PRs show no comments.

**Health assessment:** Contribution volume is high and the backlog is nearly empty. Review is batch-driven, with long waits followed by bulk clearing. Little feedback is visible on closed items.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*