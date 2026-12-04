# MCP Ecosystem Digest 2026-12-04

> Issues: 0 | PRs: 0 | Projects covered: 7 | Generated: 2026-12-04 15:37 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

No activity in the last 24 hours.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: MCP and Agent-Skills Ecosystem, 2026-12-04

## 1. Ecosystem Overview
The tracked ecosystem is mostly curation and distribution layers: registries, awesome-lists and plugin catalogs. It is not made up of core runtime projects. Intake volume is very high: 191 PRs on Awesome MCP Servers, 50 on Docker MCP Registry, and about 25 submissions on Awesome Claude Code. Review and merge throughput is low. Almost no PRs were merged today, and no project shipped a release. The main concerns are quality control (package integrity, automated validation, vetting of closed-source or remote servers) and maintainer bandwidth. Demand is moving toward hosted remote MCP servers, agent memory, orchestration and skill security.

## 2. Activity Comparison

| Project | Issues updated | PRs updated | Release | Health (my assessment) |
|---|---|---|---|---|
| MCP Servers (core) | 0 | 0 | None | Unknown or quiet. No data in the window. |
| MCP Registry (official) | 1 (closed) | 2 (open) | None | Moderate-low. Little activity. Integrity audit #1862 is closed, but how it was resolved is unclear. |
| Awesome MCP Servers | 0 | 191 (164 open, 27 merged or closed) | None | Busy but at risk. Review throughput is the bottleneck. |
| Docker MCP Registry | 1 | 50 (all open, 0 merged) | None | Busy but at risk. Intake is strong and nothing cleared review. |
| Claude Plugins (official) | 2 | 11 (5 bot bumps) | None | Moderate-good. Bot-driven, and the human-filed bug #7278 has no response. |
| Awesome Claude Code | 25 (23 open, 2 closed) | 0 | None | Good intake automation, with a growing unmerged queue (~20 validated). |
| Awesome Agent Skills | 1 | 15 (all open) | None | Busy but at risk. Nothing was reviewed or merged today. |

The health labels are qualitative judgments from the digests. They are not computed scores.

## 3. MCP Servers' Position
- **Data gap:** The core `modelcontextprotocol/servers` repo had no activity in 24h, so I can't make evidence-based claims about its momentum. A quiet day isn't evidence of decline.
- **Role versus peers:** It is the reference implementation. The others are downstream discovery and distribution layers: MCP Registry (metadata and packages), Docker (containerized and remote catalog) and the awesome-lists (curation). Its influence shows up indirectly. The Awesome MCP Servers, Docker and Registry pipelines are full of servers built to its protocol.
- **Technical approach:** The reference repo ships code and standards. Peers ship metadata, listings and validation workflows. That makes it a low-churn upstream, and the others are high-churn.
- **Community size:** By activity today, Awesome MCP Servers (191 PRs) and Docker MCP Registry (50 PRs) show far larger contributor flow than the reference repo (0). They are not equivalent in purpose, so this isn't a like-for-like ranking.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| Automated validation and integrity | MCP Registry, Awesome MCP Servers, Awesome Claude Code, Docker | 274 uninstallable versions (#1862), Glama and name checks, `validation-passed` labels, and a suggested need for endpoint liveness checks (Docker's stale Needle endpoint, #8225). |
| Remote and hosted MCP servers | Docker, Awesome MCP Servers | Streamable HTTP and OAuth entries, and closed-source remote servers with no image. |
| Agent memory and context | Awesome MCP Servers, Awesome Claude Code, Awesome Agent Skills | persistent-memory, Memro, Memoreal, context-continuity, vestige-guardrails. |
| Security and skill supply chain | Awesome Claude Code, Awesome Agent Skills, Claude Plugins | Command firewalls, skill scanners, and `security-guidance` crypto checks (#7280). |
| Multi-agent orchestration | Awesome Claude Code, Awesome MCP Servers | 7 orchestration submissions, plus SSH multi-machine control (bunshin). |
| Language and ecosystem coverage | MCP Registry | Maven Central (#1209) is stalled at about 7 months. |
| Plugin and doc quality | Claude Plugins | Broken doc references (#169) and an undeclared dependency in `code-review` (#7278). |

## 5. Differentiation Analysis
- **MCP Registry (official):** The authoritative metadata layer. It supports npm, PyPI, NuGet, OCI and MCPB, and its main risk is data integrity.
- **Docker MCP Registry:** A catalog aimed at vendors who want visibility. Its focus is increasingly remote servers, so review and trust policy are the challenge.
- **Awesome MCP Servers:** The broadest developer-facing list. It relies on labeled automated screening, and its main constraint is volume.
- **Awesome Claude Code and Awesome Agent Skills:** Both are Claude-centric or cross-agent curation. Claude Code's list is issue-based with a validation bot. Agent Skills uses PRs and stresses portability across Claude Code, Cursor, Codex and Windsurf.
- **Claude Plugins (official):** First-party, with a bot-managed SHA bump flow. It is a plugin distribution layer, not a community list, and it is more tightly controlled.
- **Target users:** Registries serve consumers and client builders who need reliable metadata. The lists serve discoverers and authors seeking exposure.

## 6. Community Momentum & Maturity
- **Tier 1, high intake and low clearance:** Awesome MCP Servers, Docker MCP Registry, Awesome Agent Skills and Awesome Claude Code. These grow quickly, and queues are building.
- **Tier 2, moderate and automation-led:** Claude Plugins (official). It iterates through bots and a few human PRs, and its stability is reasonable.
- **Tier 3, low-activity and stabilizing:** MCP Registry and the core MCP Servers repo. The registry has long-stalled work (#1209), and the core repo is silent in this window.
- **Rapidly iterating:** The `security-guidance` plugin, with two PRs open, and the submission streams for orchestration and memory.
- **Caveat:** This is a one-day snapshot. Comment counts and reactions are mostly zero or missing, so it shows submission momentum, not engagement depth.

## 7. Trend Signals
1. **Curation now needs automation.** Intake far exceeds human review. Validation bots, liveness checks and lint automation are becoming standard (my inference from the data).
2. **Registry trust is a live issue.** A 274-entry install-failure audit shows publish-time version verification is needed.
3. **Remote and closed-source MCP servers are rising.** Policy for vetting, auth and disclosure is lagging, as in Docker's vendor-affiliation disclosures.
4. **Skill supply-chain security is an emerging category.** Scanners and firewalls are appearing alongside skills.
5. **Memory and multi-agent orchestration are the dominant new tool categories.**
6. **Cross-agent portability is a selling point.** Skills increasingly target several agent clients at once.

**For AI agent developers:** Prefer registry entries that are verified and installable. Check remote servers' auth and source transparency before adopting them. Treat third-party skills as untrusted until they have been scanned. Publish with tests, a license and stable endpoints, since reviewers and bots now screen for these.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry Digest, 2026-12-04

## 1. Today's Overview
Activity was low in the last 24 hours. One issue was updated (closed) and two PRs were updated, both still open. No releases shipped. The one substantive item is the closed audit issue #1862, which found many registry entries that point to package versions that can't be installed. The PRs are a one-word docs fix and a long-standing feature proposal for Maven Central support. Nothing merged today, so the project's output is flat.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today. Both updated PRs remain open (see Backlog Watch).

## 4. Community Hot Topics
- **[#1862](https://github.com/modelcontextprotocol/registry/issues/1862): Audit: 274 registry entries reference a package version that cannot be installed.** It has 5 comments and 0 👍, and it is the most discussed item in the window. The author checked each npm/PyPI `packages[]` entry in the latest snapshot against the publisher's own registry. They found 274 entries whose declared version doesn't exist upstream. This points to a need for **publish-time validation** and **ongoing integrity checks**, so the registry doesn't list servers that clients can't install. The issue is now closed. The data I have doesn't say how it was resolved, such as a cleanup, a validation change or a policy decision.
- **[#1209](https://github.com/modelcontextprotocol/registry/pull/1209): Add Maven Central package source for JVM MCP servers.** It has had a recent update but no visible comments or reactions. It addresses the JVM gap that issue #1102 raised. The registry currently supports npm, PyPI, NuGet, OCI and MCPB.

## 5. Bugs & Stability
- **Data integrity (medium–high):** [#1862](https://github.com/modelcontextprotocol/registry/issues/1862) reports 274 entries pointing to uninstallable versions. This hurts consumers directly, because client installs fail. The issue is closed. I can't tell from the data whether a root-cause fix, such as verifying versions when a server is published, was merged.
- No crashes or regressions were reported today.

## 6. Feature Requests & Roadmap Signals
- **JVM/Maven Central support** ([#1209](https://github.com/modelcontextprotocol/registry/pull/1209), tied to #1102). There is demand and an implementation exists. It has been open since 2026-04-26 (about 7 months) with no visible review activity. Merging looks uncertain without a maintainer decision on scope and on how the registry will verify packages from a new source.
- **Package-version validation.** The audit suggests the registry may add stronger verification of package versions, though the data doesn't confirm a planned change.

## 7. User Feedback Summary
- Consumers and ecosystem contributors want the registry's metadata to be **reliable**, so that a listed version can actually be installed.
- JVM developers want to publish to the registry from their own ecosystem.
- Community contributors still send small docs corrections, such as PlugVet's grade range in [#1949](https://github.com/modelcontextprotocol/registry/pull/1949).
- No satisfaction or dissatisfaction signals appear in today's data, such as reactions. All items have 0 👍.

## 8. Backlog Watch
- **[#1209](https://github.com/modelcontextprotocol/registry/pull/1209)** (open since 2026-04-26): a large feature PR with no visible maintainer engagement. It needs a decision to accept, request changes, or close it.
- **[#1949](https://github.com/modelcontextprotocol/registry/pull/1949)** (opened today): a trivial docs fix ("A to F" corrected to "A to D"). It can be merged quickly.
- **Follow-up on #1862:** the issue is closed, but maintainers should record how the 274 bad entries were handled and whether publish-time checks now exist.

**Health assessment:** Activity is low, with no releases or merges today. Open feature work, such as Maven Central support, is moving slowly. The registry's package-integrity checks look like the main area for improvement.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Digest, 2026-12-04

Source: github.com/punkpeye/awesome-mcp-servers

## 1. Today's Overview
Activity was high and entirely PR-driven. There were 191 PRs updated in 24h (164 open, 27 merged or closed), no issue activity and no releases. The repo works as a curated list, so almost all traffic is submissions of new MCP servers. The maintainers' automated labels (`has-glama`, `missing-glama`, `valid-name`, `has-emoji`) are what screen each submission. The data shows no comment counts, so "hot" items below are inferred from recency and label signals, not discussion volume.

## 2. Releases
None.

## 3. Project Progress
The top-20 sample shows 27 PRs merged or closed overall, but it doesn't mark which were merged. The closed PRs in the sample look like duplicates, replacements or failed submissions, not accepted additions:
- [#21704](https://github.com/punkpeye/awesome-mcp-servers/pull/21704) (Black Flag Alert) was closed and replaced by [#21710](https://github.com/punkpeye/awesome-mcp-servers/pull/21710), which fixes a conflict.
- [#21685](https://github.com/punkpeye/awesome-mcp-servers/pull/21685) (WaveSurge, Marketing) was closed with the `missing-glama` label.
- [#19556](https://github.com/punkpeye/awesome-mcp-servers/pull/19556) (smart-quota-orchestrator, Coding Agents) was closed after about 3 weeks. It had `missing-glama`, `missing-emoji` and `invalid-name`, so it failed every automated check.

No features or fixes were merged in the sample, because the repo is a list and has no code.

## 4. Community Hot Topics
Comment and reaction counts are unavailable (all 0 👍). Themes from the newest submissions:
- **Developer and OS tooling:** [#21705](https://github.com/punkpeye/awesome-mcp-servers/pull/21705) Jelly Tools, [#21686](https://github.com/punkpeye/awesome-mcp-servers/pull/21686) FxPilot (JavaFX testing), [#21712](https://github.com/punkpeye/awesome-mcp-servers/pull/21712) win-dev-doctor, [#21714](https://github.com/punkpeye/awesome-mcp-servers/pull/21714) bunshin (multi-machine control over SSH), [#21488](https://github.com/punkpeye/awesome-mcp-servers/pull/21488) gemini-local-master-hub.
- **Data and search:** [#21718](https://github.com/punkpeye/awesome-mcp-servers/pull/21718) opstoolkit-mcp (Apify actors), [#20746](https://github.com/punkpeye/awesome-mcp-servers/pull/20746) evp-public-data-mcp.
- **Agent memory and aggregation:** [#19770](https://github.com/punkpeye/awesome-mcp-servers/pull/19770) persistent-memory, [#21717](https://github.com/punkpeye/awesome-mcp-servers/pull/21717) universalmcp, [#15055](https://github.com/punkpeye/awesome-mcp-servers/pull/15055) sigistry (a verified plugin catalog).
- **Documents, browser and domain servers:** [#21716](https://github.com/punkpeye/awesome-mcp-servers/pull/21716) cmd_op (Office files), [#21711](https://github.com/punkpeye/awesome-mcp-servers/pull/21711) safari-background-mcp, [#21715](https://github.com/punkpeye/awesome-mcp-servers/pull/21715) NovaCopilot (EU regulation), [#21713](https://github.com/punkpeye/awesome-mcp-servers/pull/21713) mcu-docs-mcp (embedded).

These point to demand for servers that act on a user's real environment (their Safari session, SSH machines, Windows, Office files) and for remote, hosted Streamable HTTP endpoints.

## 5. Bugs & Stability
No issues or bug reports were filed. Process friction showed up in two places:
- Duplicate or conflicting PRs ([#21704](https://github.com/punkpeye/awesome-mcp-servers/pull/21704) → [#21710](https://github.com/punkpeye/awesome-mcp-servers/pull/21710)).
- Submissions that fail the automated checks (`missing-glama`, `invalid-name`), such as [#21717](https://github.com/punkpeye/awesome-mcp-servers/pull/21717), [#21715](https://github.com/punkpeye/awesome-mcp-servers/pull/21715) and [#21713](https://github.com/punkpeye/awesome-mcp-servers/pull/21713).

## 6. Feature Requests & Roadmap Signals
There are no formal requests. The roadmap signal is category pressure: Developer Tools, Search & Data Extraction, Aggregators, Knowledge & Memory and OS Automation are the busiest sections. As the list grows, it may need finer-grained categories or splits, but nothing in the data confirms that.

## 7. User Feedback Summary
Contributors consistently:
- Link a Glama listing (the requirement is clearly known).
- Describe servers by transport (stdio vs. Streamable HTTP/OAuth).
- Mention security controls, such as cost caps, secret redaction, loopback and bearer tokens, and read-only access.

Their main pain point is passing the automated checks. The `missing-glama` label is the most common blocker among the sampled PRs.

## 8. Backlog Watch
Several open PRs have been waiting a long time and were updated again today, probably after a bot or author action:
- [#15055](https://github.com/punkpeye/awesome-mcp-servers/pull/15055) sigistry, open since 2026-09-24 (about 10 weeks), all checks passing.
- [#17603](https://github.com/punkpeye/awesome-mcp-servers/pull/17603) gostman, open since 2026-10-25, all checks passing.
- [#19221](https://github.com/punkpeye/awesome-mcp-servers/pull/19221) opencaptions, open since 2026-11-11.
- [#19770](https://github.com/punkpeye/awesome-mcp-servers/pull/19770) persistent-memory, open since 2026-11-17.
- [#20746](https://github.com/punkpeye/awesome-mcp-servers/pull/20746) evp-public-data-mcp, open since 2026-11-25.

With 164 open PRs, review throughput is the main health risk. Maintainers could clear these check-passing PRs first.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Digest, 2026-12-04

## 1. Today's Overview
The registry saw heavy submission activity. 50 PRs and 1 issue were updated in the last 24 hours. All 50 PRs are open and none were merged or closed, so no submission cleared review today. Nearly all of the new traffic is third-party submissions of **remote (hosted) MCP servers**. There were no releases. The pattern points to a healthy intake funnel and a possible review bottleneck.

## 2. Releases
No new releases.

## 3. Project Progress
- No PRs were merged or closed today, so no features or fixes landed.
- One PR is a maintenance update, not a new listing. [#8225](https://github.com/docker/mcp-registry/pull/8225) updates the Needle remote entry to the new endpoint (`https://needle.app/mcp/v1`) and removes the retired `needle-mcp`. The old address now redirects to a not-found page.

## 4. Community Hot Topics
The data lists no comment counts (shown as `undefined`) and no reactions, so no PR or issue can be ranked by discussion. The most visible themes in today's top 20 PRs are:
- **Remote and hosted servers with no public source.** [#8239 Corral](https://github.com/docker/mcp-registry/pull/8239), [#8240 fresh-connect](https://github.com/docker/mcp-registry/pull/8240), [#8238 Peace in Space](https://github.com/docker/mcp-registry/pull/8238), [#8224 Taiwan ESG](https://github.com/docker/mcp-registry/pull/8224) and [#8223 Taiwan IPO Lottery](https://github.com/docker/mcp-registry/pull/8223) are all closed-source or hosted. Vendors want catalog visibility without shipping a container image.
- **Social, marketing and jobs tooling.** Examples are [#8237 xpost](https://github.com/docker/mcp-registry/pull/8237), [#8227 PostDovo](https://github.com/docker/mcp-registry/pull/8227), [#8236 Content Distributor](https://github.com/docker/mcp-registry/pull/8236), [#8233 TechJobs.vn](https://github.com/docker/mcp-registry/pull/8233) and [Issue #8199 Tivrin](https://github.com/docker/mcp-registry/issues/8199).
- **Agent-to-agent and communication tools.** These include [#8231 Agent Room](https://github.com/docker/mcp-registry/pull/8231), [#8226 Wayza](https://github.com/docker/mcp-registry/pull/8226) and [#8235 OmniDimension](https://github.com/docker/mcp-registry/pull/8235) (voice and phone agents).
- **Payments and finance.** [#8234 Itchin Sync](https://github.com/docker/mcp-registry/pull/8234) charges per call in USDC via x402. [#7198 SODAX](https://github.com/docker/mcp-registry/pull/7198) is a crypto data server.

## 5. Bugs & Stability
No bug or crash reports appeared today.
- Possible stale-entry problem: Needle's old endpoint is broken ([#8225](https://github.com/docker/mcp-registry/pull/8225)). A fix PR is open. This suggests other listed remote endpoints may go stale and need periodic checks.

## 6. Feature Requests & Roadmap Signals
- [Issue #8199](https://github.com/docker/mcp-registry/issues/8199) asks to add Tivrin, a remote job-search server (600k+ roles, official registry name `io.github.Tivrin/tivrin-mcp-server` v1.2.0). It is a new-server request, not a platform feature.
- Remote-server submissions with OAuth (Chronicle [#8230](https://github.com/docker/mcp-registry/pull/8230), Wayza, Content Distributor) and with no auth (EventPics [#8229](https://github.com/docker/mcp-registry/pull/8229), SODAX) are common. Expect continued investment in remote-server entry validation, OAuth handling and a policy for closed-source entries.
- Submission volume suggests the maintainers could automate checks such as endpoint liveness, schema validation and security scanning. This is my inference, not a stated request.

## 7. User Feedback Summary
Submitters did not post feedback today. Their descriptions show what they want:
- A low-friction path to list hosted services without building an image.
- Discoverability for agent products across social, jobs, ESG, gaming and payments.
- Disclosure of vendor ties. [#7386 SearchApi](https://github.com/docker/mcp-registry/pull/7386) states the author works at the vendor.
- Most entries are not open source, so trust and review standards for closed-source remote servers may matter.

## 8. Backlog Watch
These PRs were created in November, remain open, and were only touched today:
- [#7198 SODAX remote MCP server](https://github.com/docker/mcp-registry/pull/7198) has been open since 2026-11-16, about 18 days.
- [#7386 searchapi remote MCP server](https://github.com/docker/mcp-registry/pull/7386) has been open since 2026-11-19, about 15 days. It carries a vendor-interest disclosure.

Both need a maintainer decision. The batch of 50 open PRs, most opened today, also adds to the review queue. Maintainers could set triage rules for remote-only, closed-source submissions. They could also give status updates on older PRs, because the data shows no comments on them.

**Health assessment:** Contributor interest is strong, but no PR merged today, so review throughput is the main risk. The data shows no technical regressions.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (Official) Digest — 2026-12-04

## 1. Today's Overview
Activity is moderate and dominated by automation. Of 11 PRs updated in 24h, 5 are bot-generated SHA bumps (`postman`, `cloudflare`, `planetscale`, `intuit-quickbooks`, `monday-crm`). There are 2 human or Claude-authored plugin changes (`security-guidance` ×2), plus a recommender update, a README clarification and a plugin source migration. Only 2 issues were active, with no new releases. The project is healthy in throughput, but human-reported bugs have no maintainer responses visible.

## 2. Releases
No new releases.

## 3. Project Progress
Only one PR was closed today, and it was not a feature merge:
- [#7184](https://github.com/anthropics/claude-plugins-official/pull/7184) `bump(postman): d1f1cb9d → 50da85af` was closed without merging, apparently superseded by [#7286](https://github.com/anthropics/claude-plugins-official/pull/7286), which bumps `postman` to a newer SHA (`a57d3324`). That would make it routine bot housekeeping.

Open work in progress:
- [#7280](https://github.com/anthropics/claude-plugins-official/pull/7280) `security-guidance`: warns on eight common cryptography mistakes in Go, JS/TS, Python and Rust (e.g. non-constant-time token comparison). It expands coverage that previously caught only a few.
- [#7281](https://github.com/anthropics/claude-plugins-official/pull/7281) `security-guidance`: adds copyright/license headers to Python, shell and Markdown files (comments only). The PR says it should stay a draft until the next release.
- [#7285](https://github.com/anthropics/claude-plugins-official/pull/7285) moves `agentforce-adlc` source to `forcedotcom/sf-skills` and updates it from 0.12.0 to 0.13.0, because newer releases weren't being published at the old repo.
- [#7279](https://github.com/anthropics/claude-plugins-official/pull/7279) `recommender`: adds an Atlassian MCP entry (Jira, Confluence, Bitbucket Cloud) beside Linear. It also detects each tracker by its links, since issue keys like ABC-123 match both.
- [#7277](https://github.com/anthropics/claude-plugins-official/pull/7277) README: clarifies that the repo hosts Anthropic's own plugins, with directory and submission links.

## 4. Community Hot Topics
Engagement is low across the board.
- [#169](https://github.com/anthropics/claude-plugins-official/issues/169) `plugin-dev` command-development skill references non-existent scripts. It has the most engagement (2 comments, 2 👍) and has been open since 2026-01-08. Developers following the skill's "Multi-script pattern" example get broken instructions, which suggests demand for reliable plugin-authoring docs.
- No PR has visible comments or reactions. Reviewer attention appears to focus on the `security-guidance` and `agentforce-adlc` changes.

## 5. Bugs & Stability
Ranked by impact:
1. [#7278](https://github.com/anthropics/claude-plugins-official/issues/7278) `code-review` 1.0.1: the `--comment` path calls `mcp__github_inline_comment__create_inline_comment`, but no `github_inline_comment` server ships with the plugin and the command doesn't document it as a prerequisite. The result is that inline-comment posting probably fails for users without that server. No fix PR yet. It was filed 2026-12-03 with 0 comments.
2. [#169](https://github.com/anthropics/claude-plugins-official/issues/169) is a documentation bug. `skills/command-development/SKILL.md` (lines 638–640) references scripts that don't exist. It's low severity at runtime, but misleading to plugin authors. No fix PR yet.

## 6. Feature Requests & Roadmap Signals
- Better issue-tracker coverage: [#7279](https://github.com/anthropics/claude-plugins-official/pull/7279) (Atlassian support) is likely to land soon. It is small and self-contained.
- Stronger security linting: [#7280](https://github.com/anthropics/claude-plugins-official/pull/7280) is likely to ship in the next `security-guidance` release, alongside the licensing headers in [#7281](https://github.com/anthropics/claude-plugins-official/pull/7281).
- Third-party plugin sources are moving to vendor-maintained repos, as with [#7285](https://github.com/anthropics/claude-plugins-official/pull/7285).

## 7. User Feedback Summary
- Plugin authors are hitting documentation that doesn't match what the repo ships ([#169](https://github.com/anthropics/claude-plugins-official/issues/169)).
- Users of `code-review --comment` run into an undeclared external dependency ([#7278](https://github.com/anthropics/claude-plugins-official/issues/7278)). The report suggests the plugin should bundle the server or document it as a prerequisite.
- No explicit satisfaction signals appear in today's data.

## 8. Backlog Watch
- [#169](https://github.com/anthropics/claude-plugins-official/issues/169) has been open for about 11 months, with a documentation fix that is probably trivial. It needs a maintainer.
- [#7173](https://github.com/anthropics/claude-plugins-official/pull/7173) `bump(monday-crm)` has been open since 2026-11-19 (about 2 weeks). Other bumps, such as the closed #7184, show the automated bump PRs can go stale or be superseded, so the bot flow may need cleanup.
- [#7278](https://github.com/anthropics/claude-plugins-official/issues/7278) is new, but it affects a core first-party plugin and should be triaged soon.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Digest — 2026-12-04

## 1. Today's Overview
Activity today was submission-driven only. 25 issues were updated (23 open, 2 closed) and no PRs or releases were recorded. Nearly every issue is a `[Resource]` submission, and 22 of the 23 open ones carry the `validation-passed` label. That points to a working automated intake pipeline, with 12 submissions created on 2026-12-04 and 12 on 2026-12-03. The zero-PR count means nothing was merged today, so curated-list changes are waiting on maintainer action.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today. Intake automation did act on two issues. [#3852](https://github.com/hesreallyhim/awesome-claude-code/issues/3852) (kube-belay) and [#3850](https://github.com/hesreallyhim/awesome-claude-code/issues/3850) (Lode Integration Check) were auto-closed while still `validation-pending`. Lode was then resubmitted and passed as [#3853](https://github.com/hesreallyhim/awesome-claude-code/issues/3853). That looks like a retry flow in which a failed or pending validation leads to a duplicate submission. kube-belay has no passing resubmission in this window.

## 4. Community Hot Topics
Engagement is flat. Every issue has 0–2 comments and 0 👍. The one outlier is [#2076 Pushary](https://github.com/hesreallyhim/awesome-claude-code/issues/2076), an MCP server/skill in Tooling. It was created 2026-06-19 and has 2 comments, the highest count in the set. The comment on most other issues is probably the validation bot's.

Submissions by category show where the ecosystem is going:
- **Agent Orchestration (7):** [RevoFlow #3865](https://github.com/hesreallyhim/awesome-claude-code/issues/3865), [49 Agents IDE #3860](https://github.com/hesreallyhim/awesome-claude-code/issues/3860), [SClaude #3859](https://github.com/hesreallyhim/awesome-claude-code/issues/3859), [jev-harness-router #3848](https://github.com/hesreallyhim/awesome-claude-code/issues/3848), [commit-discipline #3846](https://github.com/hesreallyhim/awesome-claude-code/issues/3846), [Intent #3845](https://github.com/hesreallyhim/awesome-claude-code/issues/3845), [Hub #3842](https://github.com/hesreallyhim/awesome-claude-code/issues/3842). Most run multiple sessions or sub-agents in parallel, with a plan-approval step or a coordinator.
- **Security (3):** [Vestige #3857](https://github.com/hesreallyhim/awesome-claude-code/issues/3857), [AS Screener #3837](https://github.com/hesreallyhim/awesome-claude-code/issues/3837), [claude-skill-guard #3843](https://github.com/hesreallyhim/awesome-claude-code/issues/3843). These are a PreToolUse command firewall and two skill scanners.
- **Memory & Context (2):** [Memro #3861](https://github.com/hesreallyhim/awesome-claude-code/issues/3861), [Memoreal MCP #3844](https://github.com/hesreallyhim/awesome-claude-code/issues/3844).
- **Skills (3):** [Lode #3853](https://github.com/hesreallyhim/awesome-claude-code/issues/3853), [looks-good-to-ai #3856](https://github.com/hesreallyhim/awesome-claude-code/issues/3856), [Skills Hub #3849](https://github.com/hesreallyhim/awesome-claude-code/issues/3849).

The underlying needs are running many agents safely and in parallel, keeping persistent memory across sessions, and vetting third-party skills before they load.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported. The only stability signal is the two auto-closed `validation-pending` issues (#3852, #3850), which are pipeline events rather than product defects.

## 6. Feature Requests & Roadmap Signals
Nobody requested a feature on the list itself. Two themes in the submissions may show up as new or growing categories:
- **Observability and session monitoring:** [Paneherd #3458](https://github.com/hesreallyhim/awesome-claude-code/issues/3458) and [Kyde Score #3858](https://github.com/hesreallyhim/awesome-claude-code/issues/3858).
- **Alternative clients and IDEs:** [Rumpus #3863](https://github.com/hesreallyhim/awesome-claude-code/issues/3863), alongside 49 Agents IDE and Intent.

The Security cluster, with its focus on skill supply chain, is also growing.

## 7. User Feedback Summary
Contributors are submitting without friction, and the validation bot gives fast feedback. Two minor points came up:
- One submission, [Devhints cheatsheet #3862](https://github.com/hesreallyhim/awesome-claude-code/issues/3862), is documentation rather than a repo-based tool.
- [Claude to Figma #3847](https://github.com/hesreallyhim/awesome-claude-code/issues/3847) and [Kling AI plugin #3864](https://github.com/hesreallyhim/awesome-claude-code/issues/3864) are niche design and creative-media entries.

Resource types are broadening beyond developer tooling.

## 8. Backlog Watch
- [#2076 Pushary](https://github.com/hesreallyhim/awesome-claude-code/issues/2076) has been open since 2026-06-19, about 5.5 months. It passed validation but is still unresolved, and it is the oldest item active today.
- [#3458 Paneherd](https://github.com/hesreallyhim/awesome-claude-code/issues/3458) has been open since 2026-11-04 (about a month) and also passed validation.
- [#3849 Skills Hub](https://github.com/hesreallyhim/awesome-claude-code/issues/3849) is the only open submission without `validation-passed`. It needs a check on whether validation ran or failed.
- [#3856 looks-good-to-ai](https://github.com/hesreallyhim/awesome-claude-code/issues/3856) has no comments, unlike most peers, so confirm the bot processed it.
- About 20 validated submissions are waiting on maintainers. With no PRs merged, the intake queue is growing faster than it is cleared, and maintainer review time is the main bottleneck.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Digest, 2026-12-04

## 1. Today's Overview
Activity is steady but entirely inbound. In the last 24h there was 1 open issue and 15 open PRs. None were merged or closed, and there were no releases. Almost all of it is community submissions asking for new skills to be listed. That suggests strong discoverability and demand for the list, but no visible maintainer action today. The review queue is growing.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today, so nothing advanced. All 15 PRs are open, and 14 of them were created on 2026-12-03 or 2026-12-04.

## 4. Community Hot Topics
Nothing has comments or reactions. Every item shows 0 👍, and the comment counts are undefined or 0. The themes are in what is being submitted:

- **Context and memory for agents:**
  - [#1575](https://github.com/VoltAgent/awesome-agent-skills/pull/1575) JasperLin2333/context-continuity (cross-session handoff).
  - [#1567](https://github.com/VoltAgent/awesome-agent-skills/pull/1567) samvallad33/vestige-guardrails (102 local Rust PreToolUse guardrails plus cross-session codebase memory).
- **MCP-backed skills that connect agents to external data:**
  - [#1573](https://github.com/VoltAgent/awesome-agent-skills/pull/1573) Tivrin job search.
  - [#1572](https://github.com/VoltAgent/awesome-agent-skills/pull/1572) Chronicle software-pricing (verified, dated prices).
  - [#1564](https://github.com/VoltAgent/awesome-agent-skills/pull/1564) almighty-3d-mcp.
- **Agent payments and trust:** [#1526](https://github.com/VoltAgent/awesome-agent-skills/pull/1526) PACT, a hash-chained payment trail (quote, consent, commit, receipt) that can be verified offline.
- **Media and transcription:**
  - [#1570](https://github.com/VoltAgent/awesome-agent-skills/pull/1570) transcribe-audio.
  - [#1562](https://github.com/VoltAgent/awesome-agent-skills/pull/1562) vidnavigator/skills (YouTube, TikTok and Instagram).
- **Design and UI quality:**
  - [#1569](https://github.com/VoltAgent/awesome-agent-skills/pull/1569) ui-craft.
  - [#1563](https://github.com/VoltAgent/awesome-agent-skills/pull/1563) lawofux-skill.
- **Other submissions:**
  - [#1574](https://github.com/VoltAgent/awesome-agent-skills/pull/1574) yuanxing (prototyping workbench).
  - [#1571](https://github.com/VoltAgent/awesome-agent-skills/pull/1571) agent-skills-zh (5 Chinese-first skills).
  - [#1565](https://github.com/VoltAgent/awesome-agent-skills/pull/1565) academic-figure-skills.
  - [#1561](https://github.com/VoltAgent/awesome-agent-skills/pull/1561) gmail-privacy-shield.

The submissions lean toward cross-agent portability, with several named for Claude Code, Cursor, Codex and Windsurf. They also lean toward verifiable and offline-tested behavior, such as stdlib-only scripts with tests, MIT licenses and skills.sh listings.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported. The one maintenance item is [#1566](https://github.com/VoltAgent/awesome-agent-skills/pull/1566), which fixes a broken link. The `ai-code-review-triage` repo was renamed to `looks-good-to-ai`, so the old list entry would point at a stale URL. It is a low-risk fix.

## 6. Feature Requests & Roadmap Signals
- [#1568](https://github.com/VoltAgent/awesome-agent-skills/issues/1568) asks to add naheel0/dev-skills, a collection of about 86 stars with docs and CI, under **Community Skills → Marketing**. The name suggests a developer focus, so the Marketing category may be the wrong fit. Triage should confirm it.
- Several PRs target the same categories, mainly Development and Testing, Productivity and Collaboration, and Specialized Domains. Those sections will grow fastest.
- Two submissions are multi-skill packs ([#1571](https://github.com/VoltAgent/awesome-agent-skills/pull/1571) with 5 skills, [#1565](https://github.com/VoltAgent/awesome-agent-skills/pull/1565) with 3). The list may need a stated policy on pack versus per-skill entries.
- Given the volume, a categorization check or contribution-lint automation looks likely.

## 7. User Feedback Summary
There are no complaints or satisfaction signals. Contributors consistently point to MIT licensing, tests and public listings as evidence of quality. They are working to meet implicit vetting standards. Repeat submitters such as JasperLin2333, with two PRs today, show active promotion of their own projects.

## 8. Backlog Watch
- [#1526](https://github.com/VoltAgent/awesome-agent-skills/pull/1526) PACT has been open since 2026-11-30 with no comments or visible review. It was updated on 2026-12-03, so the author may have revised it. It is the oldest item in today's data.
- [#1562](https://github.com/VoltAgent/awesome-agent-skills/pull/1562) and [#1561](https://github.com/VoltAgent/awesome-agent-skills/pull/1561) have been open since 2026-12-03 without review.
- The data only covers items updated in the last 24h. With 15 PRs opened in a few days and none merged today, the full backlog is probably larger. The maintainers should triage it.
- The rename fix [#1566](https://github.com/VoltAgent/awesome-agent-skills/pull/1566) is a quick merge that would prevent a broken link.

**Health assessment:** Contributor interest is high, but review throughput is not visible today. Merge activity and review comments are the signals to watch.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*