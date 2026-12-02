# MCP Ecosystem Digest 2026-12-02

> Issues: 2 | PRs: 0 | Projects covered: 7 | Generated: 2026-12-02 03:53 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest — 2026-12-02

## 1. Today's Overview
Activity in `modelcontextprotocol/servers` was very low over the last 24 hours. Only 2 issues were updated, and both are open. No PRs were updated, and there were no releases. One issue is a routine automated dependency sweep on the `v2` line. The other is an unsolicited promotional post. Nothing today points to a project health problem. The quiet looks like a normal low-traffic day.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today, so no features or fixes landed. The one forward-looking signal is the automated monthly dependency refresh, which targets `v2/main` (see below).

## 4. Community Hot Topics
No item has any comments or reactions (all show 0 comments and 0 👍). The two items are:

- **[#5736](https://github.com/modelcontextprotocol/servers/issues/5736): `[dependencies, v2, chore]` monthly dependency refresh** (github-actions[bot]).
  - It runs `npm outdated` across the root and every workspace.
  - It runs a `uv` lock refresh check for each Python server, plus a workflow `uses:` check.
  - It runs on a monthly schedule against `v2/main`.
  - It replaces Dependabot's version-update PRs (#4874).
  - This points to a maintainer move toward consolidated, tracked dependency hygiene rather than a stream of individual PRs.
- **[#5737](https://github.com/modelcontextprotocol/servers/issues/5737): "How we run 1000+ agents on ~15 concurrent LLM slots (MCP server published)"** (quantumblitzsmma360-coder).
  - The author promotes a third-party MCP server and asks for it to be added.
  - The link is a temporary `trycloudflare.com` tunnel URL.
  - It reads as self-promotion rather than a bug report or feature request.

## 5. Bugs & Stability
No bugs, crashes, or regressions were reported today, and there are no fix PRs.

## 6. Feature Requests & Roadmap Signals
- **Roadmap:** #5736 shows `v2` is under active maintenance. Its tooling is being standardized with a monthly sweep that replaces Dependabot version-update PRs.
- **Feature requests:** #5737 asks for a listing, but it isn't a feature request for the repo. It is unlikely to be actioned.

## 7. User Feedback Summary
There is no substantive user feedback today. #5737 hints at interest in multi-agent setups with shared, pooled LLM concurrency. The post is promotional and has no engagement, so it's weak evidence of demand.

## 8. Backlog Watch
The data covers only the last 24 hours, so it can't show long-stale items. Two points for maintainers:
- **#5737** should be reviewed for triage. The external tunnel link is unverifiable and could be spam. I'd treat the URL with caution and not connect to it. Closing or labeling it is a reasonable call.
- **#5736** is a bot-generated tracking issue. Someone should work through its findings and update the dependencies it lists. The issue stays open until they do.

**Health assessment:** Quiet but stable. There are no incidents, no regressions, and no release pressure. Maintenance automation is running on `v2`.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison: MCP Ecosystem and Agent Tooling, 2026-12-02

## 1. Ecosystem Overview
The seven projects here are mostly distribution and curation layers around the Model Context Protocol (MCP), Claude plugins and agent skills. Few of them are core runtimes. Submission volume is very high: 205 updated PRs on Awesome MCP Servers, 50 on Docker MCP Registry, and about 20 submissions a day on Awesome Claude Code. Review and governance capacity is the constraint everywhere. Security and trust (namespace hijack, tool poisoning, plugin scan limits) are moving from side concerns to core ones. Remote, OAuth-secured servers and cross-agent skill formats are the dominant technical patterns.

## 2. Activity Comparison

| Project | Issues updated | PRs updated | Release | Health (my judgment) |
|---|---|---|---|---|
| MCP Servers (core) | 2 (both open) | 0 | None | Stable but quiet (8/10) |
| MCP Registry (official) | 4 (all open) | 3 (2 open, 1 closed) | None | Active, with a security incident (#1944) pending (6/10) |
| Awesome MCP Servers | 0 | 205 (193 open, 12 closed or merged) | None | High demand, review queue overloaded (6/10) |
| Docker MCP Registry | 0 | 50 (47 open, 3 closed or merged) | None | High demand, throughput limited (6/10) |
| Claude Plugins (official) | 6 | 16 (4 open, 12 closed) | None | Moderate; several open bugs without response, and the bump pipeline is stalled (6/10) |
| Awesome Claude Code | 25 (21 open, 4 closed) | 0 | None | High inflow, no visible merges (6/10) |
| Awesome Agent Skills | 0 | 10 (all open) | None | Strong inflow, 0 merges (6/10) |

Health scores are my own rough judgments from the digests. They are not measured values. No project had a release today.

## 3. MCP Servers's Position

**Advantages**
- It is the reference implementation for the protocol, so it sets the standard other projects build on.
- It is the most stable project in the set: no bugs, no regressions and no review backlog. Maintainer attention appears to go to `v2` tooling.
- Maintenance is automated and consolidated. A monthly dependency sweep (#5736) replaces Dependabot version-update PRs.

**Technical approach differences**
- The other projects are listings, catalogs or marketplaces. This repo holds the actual server code and Python/npm workspaces, so its work is dependency hygiene and versioning rather than curation.
- Registries add policy (namespaces, DNS proof, GitHub auth, MCPB URL validation). Docker adds packaging (Dockerfiles, remote entries).

**Community size**
- It is by far the smallest in activity today, with 2 issues and 0 PRs, against 205 PRs for Awesome MCP Servers. That does not mean low interest. The inbound flow goes to the registries and lists, while this repo's contributions happen on the `v2` branch.
- Its one external signal is a suspicious self-promotion issue (#5737), so triage should stay alert to spam.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| Review and triage capacity | Awesome MCP Servers, Docker MCP Registry, Awesome Claude Code, Awesome Agent Skills, Claude Plugins | 193 open PRs; 47 open PRs; 17 `validation-passed` issues waiting; 0 merges across 10 skills PRs; `sentry` bump #6533 unreviewed since 2026-10-12 |
| Automated validation | Awesome MCP Servers (`has-glama`, `valid-name`), Awesome Claude Code (`validation-passed`), Claude Plugins (policy scan) | Labels and scans exist, but outcomes are unclear. Closures happen with `validation-pending`, and scans have a 1.5 MB limit (#7251) |
| Security and trust | MCP Registry, MCP Servers, Claude Plugins, Docker MCP Registry | DNS-proof namespace hijack (#1944); tool-poisoning fingerprints (#82); MCPB URL hardening (#1941); security-guidance truncation (#7252); secret-broker review (Docker #5937) |
| Remote servers and OAuth | Docker MCP Registry, Awesome MCP Servers, Awesome Agent Skills | Remote Streamable HTTP with OAuth 2.1/PKCE, plus skills bundled with hosted MCP servers |
| Lifecycle management | MCP Registry, Claude Plugins | Deprecation and rename recovery (#1940, #1945); stale pins (#7260) |
| Cross-platform and cross-agent compatibility | Claude Plugins, Awesome Agent Skills, Awesome Claude Code | Windows `python3` hook failure (#7253); skill format fragmentation (#1539); OpenCode and Codex interoperability |
| Cost and observability | Awesome Claude Code, MCP Servers (#5737) | Usage and spend tools, and pooled LLM concurrency |

## 5. Differentiation Analysis

- **MCP Servers:** reference code. Its users are protocol implementers and server authors.
- **MCP Registry:** the official discovery and identity layer. It has namespace ownership, authentication and takedown policy, and it targets publishers and clients.
- **Awesome MCP Servers:** a community list organized by category, with Glama listing as a gate. It is for discovery by end users and developers.
- **Docker MCP Registry:** a packaged and containerized catalog that is increasingly remote-first. It targets enterprises and Docker users.
- **Claude Plugins (official):** a curated marketplace with pinned SHAs, a bump bot and a policy scan. It is tied to Claude Code and Claude desktop.
- **Awesome Claude Code:** a resource list that uses an issue-form submission workflow with bot validation. Its focus is workflows around Claude Code.
- **Awesome Agent Skills:** a skills catalog that spans several agents (Claude Code, Cursor, Codex, Gemini CLI) and uses a PR workflow.

The main architectural split is between code (MCP Servers), identity and policy (Registry), packaging (Docker, Plugins) and curation (the three awesome lists).

## 6. Community Momentum & Maturity

- **Tier 1, high inflow, review-constrained:** Awesome MCP Servers (205 PRs), Docker MCP Registry (50 PRs), Awesome Claude Code (25 issues).
- **Tier 2, moderate and operationally active:** Claude Plugins (22 items), MCP Registry (7 items). Both have active infrastructure work and open security or reliability issues.
- **Tier 3, fresh inflow, no merges yet:** Awesome Agent Skills (10 PRs, all new).
- **Tier 4, stabilizing or quiet:** MCP Servers (2 issues), which is in maintenance mode on `v2`.

Rapidly iterating: the registry's admin auth and validator hardening, and the Docker remote-server wave. Stabilizing: the core servers repo.

Caveat: a one-day snapshot can't show a trend. Several digests also lack comment counts (shown as "undefined"), so I can't rank engagement.

## 7. Trend Signals

1. **Remote-first MCP.** Hosted Streamable HTTP servers with OAuth 2.1/PKCE are now the default pattern for new submissions (Docker, Awesome MCP Servers). Developers should plan for authentication and discovery, not just local stdio.
2. **Supply-chain security is the open problem.** The namespace hijack, 18 months of discussion on tool fingerprinting, plugin scan limits and truncated review context all point the same way. Treat third-party servers and skills as untrusted by default, and pin versions.
3. **Governance is the bottleneck.** Submission volume exceeds review capacity. Projects that automate validation (labels, scans, bumps) and auto-triage will scale better. Publishers should meet those checks up front (Glama listing, templates, licence).
4. **Skills and MCP are converging.** Skill bundles ship with hosted MCP servers, and demand for format converters and linters is growing. Write portable skills (`SKILL.md`) and avoid agent-specific lock-in.
5. **Cost and multi-agent management matter.** Usage observability, multi-account handling and parallel-agent orchestration are recurring themes.
6. **Enterprise and CI readiness.** Workload identity federation (#7254), Windows support (#7253) and namespace lifecycle tooling are requirements that real deployments are surfacing.

**Practical takeaway:** Build against the core servers and registry specs. Prefer remote OAuth servers with explicit read-only or permissioned tool models. Budget for review lag on any catalog listing, since the queues are long.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry Digest, 2026-12-02

## 1. Today's Overview
The registry had light but security-relevant activity in the last 24 hours: 4 issues updated (all open) and 3 PRs updated (2 open, 1 closed). There were no new releases. Most of the traffic is registry-operations work: namespace takedowns and deprecations, admin authentication changes, and validator hardening. Issue #1944, a DNS-proof namespace hijack, is the most serious item. Overall activity is moderate. Maintainer engagement is visible on infrastructure PRs but not yet on the new issues.

## 2. Releases
No new releases.

## 3. Project Progress
- **Closed today:** [PR #1942](https://github.com/modelcontextprotocol/registry/pull/1942) "Add GitHub sign-in for registry admins" by localden.
  - It adds `POST /auth/github-admin`. `auth.sh` uses the browser authorization code flow with PKCE.
  - The registry exchanges the code through a GitHub app used only for admin sign-in. It checks membership in the `registry-admins` team.
  - The data shows it as closed. It is not clear whether it was merged or superseded by #1943, which covers the same area.
- **In flight:**
  - [PR #1943](https://github.com/modelcontextprotocol/registry/pull/1943) switches staging admin sign-in from Google to GitHub. It gives the client secret its own Pulumi-named Secret, because adding it to the fixed-name `mcp-registry-secrets` could replace the registry Deployment.
  - [PR #1941](https://github.com/modelcontextprotocol/registry/pull/1941) hardens MCPB URL validation. It rejects `.`/`..` dot segments, userinfo, and query-only `mcp` in release URLs. It follows the path-segment hardening in #1936.

## 4. Community Hot Topics
- [Issue #82](https://github.com/modelcontextprotocol/registry/issues/82), "Preventing tool poisoning: save signatures of possible tool calls", is the most discussed item, with 43 comments and 1 👍. It was created in May 2025 and updated again on 2026-12-01.
  - The proposal is for `server.json` submitters to list every tool their server may invoke and for the registry to fingerprint them. Clients could then verify the fingerprints, and third-party vendors could scan and approve them.
  - It is labeled "not go-live blocker". Interest has lasted 18 months, which points to a continuing demand for supply-chain integrity in MCP.
- The new issues (#1940, #1944, #1945) have no comments yet. Together they show that namespace lifecycle management is a recurring pain point.

## 5. Bugs & Stability
Ranked by severity:
1. **[Issue #1944](https://github.com/modelcontextprotocol/registry/issues/1944), security.** `com.asegurus/n11-dns-proof` (v1.0.0, published 2026-11-28) was allegedly published by an attacker.
   - The reporter says the attacker used a stolen Cloudflare API token to add the DNS TXT record (`v=MCPv1; k=ed255...`) for DNS-based verification.
   - The reporter requests a takedown. No fix PR exists, and there is no maintainer response yet.
   - This exposes a weakness in DNS-proof authentication: it is only as strong as the domain owner's DNS credentials. Registry-side revocation or recovery tooling would help.
2. **[Issue #1940](https://github.com/modelcontextprotocol/registry/issues/1940), self-service failure.** The reporter says `mcp-publisher status --status dep...` (deprecate) does not work for `io.github.OrangeproAI/orangepro`. The summary is truncated, so the failure mode is unknown. This may be a CLI or auth bug, not only a one-off request.
3. **[Issue #1945](https://github.com/modelcontextprotocol/registry/issues/1945), auth limitation.** A GitHub account rename (`mitsuashi` to `siiiiiixth`) locks the owner out of the old `io.github.*` namespace. The package is unpublished, so the entry is dead.

No crashes or regressions were reported.

## 6. Feature Requests & Roadmap Signals
- **Tool fingerprinting (#82):** it remains a long-term idea. There is no sign it is scheduled for the near term.
- **Namespace migration after GitHub renames** (#1945) and **self-service deprecation or deletion when authentication fails** (#1940, #1945): three recent reports show the same gap. I'd expect a documented admin process or tooling, such as rename-aware namespace claims or a maintainer-side override.
- **Takedown and revocation process for DNS-verified namespaces** (#1944): this is likely to prompt policy or tooling work.
- The admin GitHub sign-in work (#1942/#1943) looks like the groundwork for easier maintainer moderation. It could shorten handling of the requests above. This is my inference, not something the PRs state.

## 7. User Feedback Summary
- Publishers expect to manage their own entries. When authentication breaks after a rename or a migration, they have to ask the maintainers manually.
- Publishers want clear deprecation messaging that points to a new namespace (#1940).
- Domain owners want a fast route to remove malicious entries published under their domain (#1944).
- Security-minded users still want tool-level integrity guarantees (#82).

## 8. Backlog Watch
- [Issue #82](https://github.com/modelcontextprotocol/registry/issues/82) has been open for more than 18 months with high discussion (43 comments). It needs a maintainer decision: schedule it, scope it, or close it with a rationale.
- [Issue #1944](https://github.com/modelcontextprotocol/registry/issues/1944) needs urgent maintainer attention. It is a possible active impersonation under a legitimate domain.
- Issues #1940 and #1945 are new, but they are easy to resolve and likely to recur. Handling them quickly would show that the process works.
- [PR #1941](https://github.com/modelcontextprotocol/registry/pull/1941) is an external contributor's security-hardening change that needs review. [PR #1943](https://github.com/modelcontextprotocol/registry/pull/1943) affects deployment and needs careful review.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Digest — 2026-12-02

## 1. Today's Overview
Awesome MCP Servers (punkpeye/awesome-mcp-servers) is a curated list, so its activity is almost entirely PR-driven. There were no issues and no releases in the last 24h. There were 205 PRs updated: 193 open and 12 merged or closed. That is a very high submission rate and shows continued strong demand for listing. The list of 20 PRs shown here includes none with comment counts (all "undefined"), so engagement can't be ranked. Most of the 20 are labeled `has-emoji`, `valid-name` and `has-glama`, which suggests contributors are following the automated checks. Review throughput looks like the constraint, not submission quality.

## 2. Releases
No new releases.

## 3. Project Progress
Only 12 of 205 updated PRs were merged or closed. Of the 20 shown, three are closed, and the data doesn't say whether they were merged or rejected:
- [#20996](https://github.com/punkpeye/awesome-mcp-servers/pull/20996) meka-im/google-trends-for-agent (Search & Data Extraction). It carried `missing-glama`, which may be why it closed.
- [#12893](https://github.com/punkpeye/awesome-mcp-servers/pull/12893) HappyFox MCP Server (Support & Service Management). It was opened on 2026-08-25 and also carried `missing-glama`.

Both closed PRs lacked a Glama listing. That fits Glama listing being a gating requirement, but two cases don't prove it.

## 4. Community Hot Topics
Comment and reaction counts are unavailable, because every PR reports "Comments: undefined" and 0 👍. These themes show up across the freshly opened PRs instead:
- **Finance & crypto:** [#21421](https://github.com/punkpeye/awesome-mcp-servers/pull/21421) IMALI portfolio grader, [#17442](https://github.com/punkpeye/awesome-mcp-servers/pull/17442) tariffmonitor-mcp, [#21363](https://github.com/punkpeye/awesome-mcp-servers/pull/21363) ReserveWatch.
- **Agent memory / coding agents:** [#21417](https://github.com/punkpeye/awesome-mcp-servers/pull/21417) Semurg memory, [#20571](https://github.com/punkpeye/awesome-mcp-servers/pull/20571) MemSteward, [#21416](https://github.com/punkpeye/awesome-mcp-servers/pull/21416) subagents-mcp.
- **OS and browser automation:** [#21413](https://github.com/punkpeye/awesome-mcp-servers/pull/21413) antigravity-computer-use, [#20431](https://github.com/punkpeye/awesome-mcp-servers/pull/20431) reins, [#21262](https://github.com/punkpeye/awesome-mcp-servers/pull/21262) webmcp-gate.
- **Security and data:** [#21420](https://github.com/punkpeye/awesome-mcp-servers/pull/21420) passive-subdomain-mcp, [#20097](https://github.com/punkpeye/awesome-mcp-servers/pull/20097) corridordata.

Underlying needs: authors want visibility, and a listing plus a Glama backlink works as distribution. The servers themselves lean toward keyless, local-first designs ("no API key", "zero dependencies", stdio) and toward permissioned or read-only safety models.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported, since there were zero issues. Maintenance noise to note:
- [#21419](https://github.com/punkpeye/awesome-mcp-servers/pull/21419) is labeled `duplicate`. It edits an existing sonjari entry (added in #18800) rather than adding a new one, so it needs a decision on how list updates are handled.

## 6. Feature Requests & Roadmap Signals
There are no explicit requests. Signals from the PRs:
- Categories seem to be filling up. Finance & Fintech, Knowledge & Memory, Coding Agents and OS Automation each have multiple pending entries, and the maintainers may eventually need to split or restructure them.
- Remote, hosted Streamable HTTP servers are appearing (e.g. [#13553](https://github.com/punkpeye/awesome-mcp-servers/pull/13553) ProofStack, [#21363](https://github.com/punkpeye/awesome-mcp-servers/pull/21363) ReserveWatch). The list's badge conventions (local/remote, OS) are already in use, e.g. 🍎 in #21419.
- There is no data on a next version. As a curated list, it has no versioned roadmap.

## 7. User Feedback Summary
There are no user comments in the data, so this section infers from PR descriptions only. Contributors stress that servers need no API key, have few dependencies, are read-only or consent-gated, and have a Glama listing with a README backlink. The use cases span pronunciation assessment ([#21422](https://github.com/punkpeye/awesome-mcp-servers/pull/21422)), lead finding ([#21418](https://github.com/punkpeye/awesome-mcp-servers/pull/21418)), sports odds ([#21412](https://github.com/punkpeye/awesome-mcp-servers/pull/21412)) and video processing ([#21414](https://github.com/punkpeye/awesome-mcp-servers/pull/21414)). I can't draw conclusions about satisfaction.

## 8. Backlog Watch
Several PRs have been open a long time and were updated again today. They are probably awaiting maintainer review or contributor fixes:
- [#13553](https://github.com/punkpeye/awesome-mcp-servers/pull/13553) ProofStack — open since 2026-09-03 (about 3 months).
- [#17442](https://github.com/punkpeye/awesome-mcp-servers/pull/17442) tariffmonitor-mcp — open since 2026-10-24.
- [#20097](https://github.com/punkpeye/awesome-mcp-servers/pull/20097) corridordata/mcp-server — open since 2026-11-19.
- [#20431](https://github.com/punkpeye/awesome-mcp-servers/pull/20431) V-T-V/reins and [#20571](https://github.com/punkpeye/awesome-mcp-servers/pull/20571) MemSteward — open since 2026-11-23/24.
- [#12893](https://github.com/punkpeye/awesome-mcp-servers/pull/12893) HappyFox was only closed today, after about 3 months.

Overall, with 193 PRs open against 12 resolved, the review queue is the main health risk. Wider use of automated label checks (`has-glama`, `valid-name`) to triage or auto-merge compliant PRs could help.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Digest — 2026-12-02

## 1. Today's Overview
Activity today was PR-only. The registry had no issue activity and no releases. 50 PRs were updated: 47 open and 3 merged or closed. Nearly all of them are new server submissions, and most are remote Streamable HTTP servers, often with OAuth. The queue is growing faster than it is being processed, with eight or more new submissions on 2026-12-01 and 2026-12-02 alone. The data shows no comment counts (all "undefined") and 0 👍 on every PR, so I can't tell how much maintainer feedback there has been.

## 2. Releases
No new releases.

## 3. Project Progress
Only one of the three merged or closed PRs appears in the top 20 listed:
- [#8044](https://github.com/docker/mcp-registry/pull/8044) Wapliss WhatsApp (remote, OAuth) was **closed** on the day it was created. The data doesn't say whether it was merged, rejected, or withdrawn. Closing it the same day suggests an automated check failure or a submitter withdrawal.

The other two merged or closed PRs are outside the displayed set, so I can't report them. No feature or fix work happened in the registry tooling itself.

## 4. Community Hot Topics
Comment and reaction data is unavailable, so the table below ranks PRs by recency and by submissions I judge notable, not by engagement.

| PR | Theme | Underlying need |
|---|---|---|
| [#7889](https://github.com/docker/mcp-registry/pull/7889) Prattle | Team chat for AI agents; remote with OAuth | Multi-agent coordination; the submitter says no test account is needed |
| [#8046](https://github.com/docker/mcp-registry/pull/8046) MarketPounce | Growth, outreach and lead-gen agent | Commercial and marketing automation |
| [#8045](https://github.com/docker/mcp-registry/pull/8045) TensorGrid | GPU price comparison and quotes (21 tools) | AI infrastructure cost tooling |
| [#8043](https://github.com/docker/mcp-registry/pull/8043) Octio | API marketplace for trading agents | Agent-to-API commerce |
| [#8040](https://github.com/docker/mcp-registry/pull/8040) Arche | SEC EDGAR and XBRL financial data | Financial data access for agents |

Themes across the batch:
- **Remote-first:** the great majority of submissions are hosted endpoints rather than containerized stdio servers. Examples: [#8049](https://github.com/docker/mcp-registry/pull/8049), [#8047](https://github.com/docker/mcp-registry/pull/8047), [#8042](https://github.com/docker/mcp-registry/pull/8042), [#8038](https://github.com/docker/mcp-registry/pull/8038), [#8036](https://github.com/docker/mcp-registry/pull/8036).
- **OAuth 2.1 with PKCE and dynamic client registration** is now the default pattern for authenticated remote servers.
- **Vertical and regional servers** are common. Examples: Maldives resorts ([#8049](https://github.com/docker/mcp-registry/pull/8049)), Ecuador open data ([#8048](https://github.com/docker/mcp-registry/pull/8048)), travel eSIM ([#8039](https://github.com/docker/mcp-registry/pull/8039)), recipes ([#8042](https://github.com/docker/mcp-registry/pull/8042)), SEO ([#8038](https://github.com/docker/mcp-registry/pull/8038)).

## 5. Bugs & Stability
No issues were reported, and no bug-fix PRs appear in the data. The only stability signal is the same-day closure of [#8044](https://github.com/docker/mcp-registry/pull/8044). Its cause is unknown. If it was a validation failure, a clearer failure message could help submitters.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests were filed. The submissions point to a few likely needs:
- **Remote server entries with no Dockerfile or public repository.** [#7993](https://github.com/docker/mcp-registry/pull/7993) (Grounder) has no public repo, and [#8032](https://github.com/docker/mcp-registry/pull/8032) uses a listing-only repo. The registry will probably need a clear policy and validation path for these.
- **Empty or dynamic tool lists.** [#8039](https://github.com/docker/mcp-registry/pull/8039) ships `tools.json` as `[]`, and [#8038](https://github.com/docker/mcp-registry/pull/8038) sets `dynamic.tools: true`. This suggests better support for runtime tool discovery.
- **Public no-auth read-only servers**, such as [#8049](https://github.com/docker/mcp-registry/pull/8049) and [#8039](https://github.com/docker/mcp-registry/pull/8039). They may call for a distinct trust or labeling treatment.

These are my inferences from the submissions, not stated requests.

## 7. User Feedback Summary
There is no direct user feedback in this data, because there are no issues and no visible comments. The submissions suggest that publishers want Docker's catalog as a distribution channel for hosted MCP services. Submitters pre-empt reviewer friction in their PR descriptions. They note things like "no test account needed" ([#7889](https://github.com/docker/mcp-registry/pull/7889)) and "zero delete tools" ([#8038](https://github.com/docker/mcp-registry/pull/8038)). That suggests review has turned on testability and tool safety.

## 8. Backlog Watch
These PRs are the oldest in the displayed set and are still open as of 2026-12-02. They need maintainer attention:
- [#5937](https://github.com/docker/mcp-registry/pull/5937) Portunus, a secret broker for AI agents. It was created 2026-10-21 and is about six weeks old. A secrets-handling server deserves a careful security review.
- [#6347](https://github.com/docker/mcp-registry/pull/6347) zsign, a remote e-signature server. Created 2026-10-30, about five weeks old.
- [#7246](https://github.com/docker/mcp-registry/pull/7246) cachly, shared memory for coding agents, a local stdio server built from a Dockerfile. Created 2026-11-17, about two weeks old.
- [#7889](https://github.com/docker/mcp-registry/pull/7889) Prattle. Created 2026-11-29 and still open.

**Health assessment:** Submission demand is strong, but review throughput looks limited. Several PRs are more than a month old while new ones arrive daily. A triage pass, or automation that auto-validates remote server entries, would reduce the backlog.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (Official) Digest — 2026-12-02

## 1. Today's Overview
The repo (`anthropics/claude-plugins-official`) had moderate activity: 16 PRs and 6 issues updated in 24h, with no new releases. Most PR traffic is the automated SHA-bump pipeline: 8 of the 16 PRs are `github-actions[bot]` bumps, and 3 more come from `claude[bot]`. Closed PRs outnumber open ones 12 to 4, so many are likely superseded duplicates. The main concern is the maintenance backlog. The nightly bump bot can be blocked by stale open PRs, and several `claude-security` and `security-guidance` bugs were filed on the same day.

## 2. Releases
None.

## 3. Project Progress
Many closed PRs are replaced bump PRs. The data doesn't show whether each was merged or closed unmerged, so treat "closed" as "resolved or superseded".

- **Marketplace catalog changes**
  - [#7257](https://github.com/anthropics/claude-plugins-official/pull/7257) (closed): bumps `altimate-code` from 1.0.0 (July pin) to 1.1.1.
  - [#7262](https://github.com/anthropics/claude-plugins-official/pull/7262) (open): re-adds `convex` as a skills-only entry with 14 skills, such as `convex:design`, `convex:auth` and `convex:migrate`. Existing `convex` and `convex-backend` installs are currently turned off on sync.
- **Plugin content and tooling**
  - [#7250](https://github.com/anthropics/claude-plugins-official/pull/7250) (closed): `code-modernization` gets a choice of rule-extraction depth (Standard or Thorough) and smaller shards, so dense code such as stored procedures isn't under-extracted.
  - [#7258](https://github.com/anthropics/claude-plugins-official/pull/7258) (closed): moves the `scan-plugins` pin to community commit `456db877`, so large plugins are reviewed in parts.
- **Policy scan exemption**
  - [#7251](https://github.com/anthropics/claude-plugins-official/pull/7251) (closed): exempts `aws-startup-advisor` at `437fa092` from the policy scan. The plugin has about 23 MB of text and the scan reviews at most 1.5 MB. This is a sign the scan has a size limit.
- **Automated SHA bumps**
  - `aws-startup-advisor`: [#7249](https://github.com/anthropics/claude-plugins-official/pull/7249) and [#7259](https://github.com/anthropics/claude-plugins-official/pull/7259), both closed. #7259 moves to `ac9c3f9e`, which supersedes #7249.
  - `databricks`: [#7255](https://github.com/anthropics/claude-plugins-official/pull/7255) and [#7179](https://github.com/anthropics/claude-plugins-official/pull/7179) are closed. [#7263](https://github.com/anthropics/claude-plugins-official/pull/7263) is open and targets `73ad0386`.
  - `modern-web-guidance`: [#7261](https://github.com/anthropics/claude-plugins-official/pull/7261) and [#7186](https://github.com/anthropics/claude-plugins-official/pull/7186), both closed.
  - `semgrep`: [#7119](https://github.com/anthropics/claude-plugins-official/pull/7119) is closed. [#7264](https://github.com/anthropics/claude-plugins-official/pull/7264) is open.
  - `shopify-ai-toolkit`: [#6745](https://github.com/anthropics/claude-plugins-official/pull/6745) is closed. [#7256](https://github.com/anthropics/claude-plugins-official/pull/7256) is open.

## 4. Community Hot Topics
Engagement is low. No item has any 👍, and the busiest issue has only 3 comments.

- **[#7254](https://github.com/anthropics/claude-plugins-official/issues/7254)** (3 comments): `claude-security` scans fail with HTTP 400 under GitHub Actions workload identity federation. The need is for the plugin to work in CI with keyless auth, which enterprise users increasingly expect.
- **[#7075](https://github.com/anthropics/claude-plugins-official/issues/7075)** (1 comment): the `github` plugin can't connect, the Connect button is disabled and sessions fail with "Authorization header is badly formatted". It has been open since 2026-11-10.
- **[#6623](https://github.com/anthropics/claude-plugins-official/issues/6623) and [#7260](https://github.com/anthropics/claude-plugins-official/issues/7260)**: both report the `sentry` pin being stuck. Together they point to a structural problem with the bump process.

## 5. Bugs & Stability
Ranked by severity:

1. **[#7254](https://github.com/anthropics/claude-plugins-official/issues/7254)**: `claude-security` fails every scan with HTTP 400 from the relay under WIF. The token exchange succeeds, but the session shows one turn and no model usage. This blocks the plugin's core function in this environment. No fix PR.
2. **[#7075](https://github.com/anthropics/claude-plugins-official/issues/7075)**: the `github` plugin can't connect in the Claude desktop app on macOS (v1, updated Sep 24). The plugin is unusable there. No fix PR.
3. **[#7253](https://github.com/anthropics/claude-plugins-official/issues/7253)**: `claude-security` 0.13.1 has five hooks and the skills calling `python3` by name. A python.org install on Windows only provides `python`, so the hooks fail. The reporter ran them under Git Bash's `sh` and confirmed the files are identical at `main`. No fix PR.
4. **[#7252](https://github.com/anthropics/claude-plugins-official/issues/7252)**: in `security-guidance` 2.0.21, the self-refute pass sees only the first 8,000 characters of the diff. It then wrongly refutes findings in later files as pre-existing, which creates false negatives. The report points to `plugins/security-guidance/hooks/llm.py`. No fix PR.
5. **Stale sentry pin** ([#7260](https://github.com/anthropics/claude-plugins-official/issues/7260)): the plugin is pinned to v1.4.0 and the current release is v1.4.8. It is a maintenance defect rather than a crash. [#6623](https://github.com/anthropics/claude-plugins-official/issues/6623) is closed, but #7260 says the problem persists.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests today. The signals come from PRs:
- **`convex` skills-only re-entry** ([#7262](https://github.com/anthropics/claude-plugins-official/pull/7262)) is likely to land soon. It is open and authored by `claude[bot]`.
- **Policy scan limits**: #7251 and #7258 suggest ongoing work on handling large plugins, through exemptions and reviewing in parts. A more general approach to oversized plugins may follow.
- **Bump bot behavior**: [#7260](https://github.com/anthropics/claude-plugins-official/issues/7260) implies a likely change. The bot may supersede or close stale bump PRs instead of skipping plugins that already have one open. This is my inference, not something maintainers have confirmed.
- **Cross-platform hooks**: [#7253](https://github.com/anthropics/claude-plugins-official/issues/7253) points toward interpreter detection, for example falling back to `python`.

## 7. User Feedback Summary
- **CI and enterprise users** want `claude-security` to work with workload identity federation. They report that auth succeeds but the model request then fails.
- **Windows users** hit friction when plugins assume a Unix-style interpreter name.
- **Desktop app users** can't connect the `github` connector. The error message doesn't help them fix it.
- **Plugin vendors and maintainers**, such as the `sentry` reporter, are frustrated that review lag blocks their updates. The reporter says the checks on #6533 pass but nobody has reviewed it.
- **Security-tool users** worry about false negatives from truncated diff context.

## 8. Backlog Watch
- **[#6533](https://github.com/anthropics/claude-plugins-official/pull/6533)**: the `sentry` bump PR, open since 2026-10-12, has passing checks and no review. It blocks newer bumps, and `sentry` is about four patch releases behind (v1.4.0 vs v1.4.8). This is the top item for maintainers. The PR number comes from the issue text, not the PR list.
- **[#7075](https://github.com/anthropics/claude-plugins-official/issues/7075)**: the `github` plugin connection failure has been open for over three weeks with little response.
- **[#7256](https://github.com/anthropics/claude-plugins-official/pull/7256)** (`shopify-ai-toolkit`): still open. An earlier bump, [#6745](https://github.com/anthropics/claude-plugins-official/pull/6745), sat from 2026-10-17 until it closed on 2026-12-01.
- **Slow bump PRs**: some bumps stayed open for weeks before closing, for example [#7119](https://github.com/anthropics/claude-plugins-official/pull/7119) (from 2026-11-13) and [#7186](https://github.com/anthropics/claude-plugins-official/pull/7186) (from 2026-11-20). Bumps were then replaced with newer SHAs within days. This suggests review capacity, not tooling, is the bottleneck.
- **Four new bug reports** (#7252, #7253, #7254 and #7260) have no maintainer response yet.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Digest, 2026-12-02

## 1. Today's Overview
The repository is a curated list, and the 24-hour data shows only resource-submission traffic. There were 25 issues updated, 21 open and 4 closed. There were no PRs and no releases. Nearly all issues were created on 2026-12-01, and only 3 were created on 2026-12-02. This points to a burst of submissions, probably driven by the automated submission-issue workflow. The `validation-passed` label is on 20 of the 25 issues. Maintainers have not merged anything, so the list itself did not change today.

## 2. Releases
No new releases.

## 3. Project Progress
- There were no PRs updated, merged or closed.
- 4 issues were auto-closed:
  - [#3782](https://github.com/hesreallyhim/awesome-claude-code/issues/3782) Ollie (Claude Maths Tutor). It had `validation-passed` and was still auto-closed.
  - [#3792](https://github.com/hesreallyhim/awesome-claude-code/issues/3792) Clapper
  - [#3785](https://github.com/hesreallyhim/awesome-claude-code/issues/3785) Agent GC
  - [#3783](https://github.com/hesreallyhim/awesome-claude-code/issues/3783) Bridger
- The other three auto-closed issues carry `validation-pending`. This suggests the validator closed them before validation finished, or that they failed it. The data doesn't say which.

## 4. Community Hot Topics
Engagement is low. Most issues have 1 comment, which is probably the bot's validation comment, and no issue has a 👍. The two issues with 2 comments are the closest thing to hot topics:
- [#3782](https://github.com/hesreallyhim/awesome-claude-code/issues/3782) Ollie, an eight-agent daily maths tutor. It was auto-closed after human interaction.
- [#3335](https://github.com/hesreallyhim/awesome-claude-code/issues/3335) Awesome Agent Skills (Skill123), a machine-readable directory of 769 skills. It was created 2026-10-29 and updated again on 2026-12-01.

The submissions cluster around these themes:
- **Observability & usage/cost:** [#3795](https://github.com/hesreallyhim/awesome-claude-code/issues/3795) burnrate, [#3794](https://github.com/hesreallyhim/awesome-claude-code/issues/3794) SealedRun, [#3777](https://github.com/hesreallyhim/awesome-claude-code/issues/3777) Claude Terminal Sessions, [#3785](https://github.com/hesreallyhim/awesome-claude-code/issues/3785) Agent GC. This suggests users want visibility into token spend and session activity.
- **Multi-agent and multi-account orchestration:** [#3788](https://github.com/hesreallyhim/awesome-claude-code/issues/3788) Workbench, which hands tasks to OpenCode subagents on a local GPU. Also [#3793](https://github.com/hesreallyhim/awesome-claude-code/issues/3793) fairshare, [#3781](https://github.com/hesreallyhim/awesome-claude-code/issues/3781) cam, [#3783](https://github.com/hesreallyhim/awesome-claude-code/issues/3783) Bridger and [#3787](https://github.com/hesreallyhim/awesome-claude-code/issues/3787) life.
- **Alternative clients/UIs:** [#3776](https://github.com/hesreallyhim/awesome-claude-code/issues/3776) Dakort, [#3787](https://github.com/hesreallyhim/awesome-claude-code/issues/3787) life, [#3791](https://github.com/hesreallyhim/awesome-claude-code/issues/3791) Coda.
- **Creative media:** [#3798](https://github.com/hesreallyhim/awesome-claude-code/issues/3798) Demoman, [#3792](https://github.com/hesreallyhim/awesome-claude-code/issues/3792) Clapper, [#3786](https://github.com/hesreallyhim/awesome-claude-code/issues/3786) game-sfx.
- **Skills and plugins:** [#3797](https://github.com/hesreallyhim/awesome-claude-code/issues/3797), [#3796](https://github.com/hesreallyhim/awesome-claude-code/issues/3796), [#3790](https://github.com/hesreallyhim/awesome-claude-code/issues/3790), [#3780](https://github.com/hesreallyhim/awesome-claude-code/issues/3780), [#3775](https://github.com/hesreallyhim/awesome-claude-code/issues/3775), [#3784](https://github.com/hesreallyhim/awesome-claude-code/issues/3784).

## 5. Bugs & Stability
No bugs, crashes or regressions were reported. These are all resource submissions. Two process anomalies are worth noting:
- Issues [#3789](https://github.com/hesreallyhim/awesome-claude-code/issues/3789) FeatureGraph and [#3779](https://github.com/hesreallyhim/awesome-claude-code/issues/3779) ARC Verify have no `resource-submission` or `validation-passed` label and no bot comment (0 comments). #3779 has a free-form PR-style body instead of the standard form fields. Both were probably filed outside the template, so the automation skipped them.
- [#3778](https://github.com/hesreallyhim/awesome-claude-code/issues/3778) has no `[Resource]:` title prefix, but it was still validated.

## 6. Feature Requests & Roadmap Signals
No feature requests were filed against the repository itself. The submission mix is a rough signal of where the ecosystem is going, and the list may need categories or subcategories for it. It also shows demand for:
- cost and usage observability
- multi-account management
- cross-agent interoperability (OpenCode and Codex in [#3788](https://github.com/hesreallyhim/awesome-claude-code/issues/3788) and [#3776](https://github.com/hesreallyhim/awesome-claude-code/issues/3776))
- creative and video tooling
- finance and crypto data skills ([#3796](https://github.com/hesreallyhim/awesome-claude-code/issues/3796))

The data doesn't say whether the list structure will change.

## 7. User Feedback Summary
There are no direct complaints. The submitters' stated motivations are:
- Controlling Claude Code spend, and splitting work across several subscriptions or accounts.
- Running several sessions or agents without losing track of them.
- Keeping context across long-running projects ([#3780](https://github.com/hesreallyhim/awesome-claude-code/issues/3780)).
- Reference material for troubleshooting ([#3778](https://github.com/hesreallyhim/awesome-claude-code/issues/3778)).

## 8. Backlog Watch
- [#3335](https://github.com/hesreallyhim/awesome-claude-code/issues/3335) Skill123 has been open since 2026-10-29, about 5 weeks, despite `validation-passed`. It is the oldest item in this window.
- The 17 open issues with `validation-passed` need maintainer review. No decisions are visible in the data. Review capacity may become a bottleneck if volume stays at roughly 20 submissions a day.
- [#3789](https://github.com/hesreallyhim/awesome-claude-code/issues/3789) and [#3779](https://github.com/hesreallyhim/awesome-claude-code/issues/3779) have no labels and no bot response. They need a manual look or a nudge to resubmit with the template.
- The 4 auto-closed issues, especially the three that closed with `validation-pending`, may need a check that no valid submissions were dropped.

**Health assessment:** Community interest is high, with 25 touched issues in a day. Maintainer throughput is unclear because no PRs were merged and no issues were visibly accepted. The risk is review backlog, not product defects.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Digest — 2026-12-02

## 1. Today's Overview
The project had no issue activity and no releases in the last 24 hours. Ten PRs were updated and all of them are open, with none merged or closed. Every PR adds a third-party skill or tool to the curated list. Contributor interest is high, but maintainer throughput looks like the bottleneck: the open PRs are numbered #1538–#1547 and none was processed today. The activity is almost entirely inbound submissions, which suggests the list is growing faster than it is being reviewed.

## 2. Releases
None.

## 3. Project Progress
No PRs were merged or closed today, so no features advanced and nothing was fixed. The queue below is what is waiting on review.

## 4. Community Hot Topics
No PR or issue has any recorded comments or reactions (👍 is 0 on all ten). Comment counts came through as `undefined`, so they can't be used as a signal. The submissions fall into these themes:

| Theme | PRs | Underlying need |
|---|---|---|
| **Specialized Domains** (crypto/finance data, video pricing, CLI tooling) | [#1546 Crimson-Pass/fablun](https://github.com/VoltAgent/awesome-agent-skills/pull/1546), [#1545 ai-video-pricing](https://github.com/VoltAgent/awesome-agent-skills/pull/1545), [#1543 vike-io/vike-data-cli](https://github.com/VoltAgent/awesome-agent-skills/pull/1543) | Vendors want their data and APIs usable by agents. #1543 bundles 52 skills and a remote MCP server. |
| **Marketing / SEO** | [#1544 jeremy665/AI-SEO-Agent](https://github.com/VoltAgent/awesome-agent-skills/pull/1544) (13 skills and an OAuth 2.1 MCP server), [#1538 restosignals](https://github.com/VoltAgent/awesome-agent-skills/pull/1538) | Skills are being used as a distribution channel for hosted MCP services. |
| **Development and Testing / Context Engineering** | [#1547 redhat-et/ripwire](https://github.com/VoltAgent/awesome-agent-skills/pull/1547) (17 skills), [#1541 avalonreset/cto-legends](https://github.com/VoltAgent/awesome-agent-skills/pull/1541) | Teaching agents when to run which tool, such as repo mapping and blast-radius analysis. |
| **Productivity / prompt tooling** | [#1542 luvdtu/cue-skills](https://github.com/VoltAgent/awesome-agent-skills/pull/1542), [#1540 Krocean/ppt-html](https://github.com/VoltAgent/awesome-agent-skills/pull/1540) | Prompt optimization and presentation helpers, with cross-agent installs (Claude Code, Cursor, Codex, Gemini CLI). |
| **Tooling for skills themselves** | [#1539 SkillSignal converter and security linter](https://github.com/VoltAgent/awesome-agent-skills/pull/1539) | Skills are now spread across several formats (`SKILL.md`, Cursor `.mdc`, Windsurf rules, `AGENTS.md`). That creates demand for converters and permission and security linting. |

## 5. Bugs & Stability
No bugs, crashes or regressions were reported today, and there are no issues.

## 6. Feature Requests & Roadmap Signals
- **New "Tools & Utilities" section.** [#1539](https://github.com/VoltAgent/awesome-agent-skills/pull/1539) proposes a new README section. That is a structural change, not just another list entry, so it needs a maintainer decision.
- **Bundled skills with hosted MCP servers** ([#1543](https://github.com/VoltAgent/awesome-agent-skills/pull/1543), [#1544](https://github.com/VoltAgent/awesome-agent-skills/pull/1544), [#1538](https://github.com/VoltAgent/awesome-agent-skills/pull/1538)). These may call for listing criteria on commercial or hosted offerings, such as a licence, a security review or a disclosure of paid tiers.
- **Likely next merges:** single-skill, MIT-licensed, plain-entry PRs such as [#1540](https://github.com/VoltAgent/awesome-agent-skills/pull/1540) and [#1542](https://github.com/VoltAgent/awesome-agent-skills/pull/1542). These fit existing categories and need no structural change.

## 7. User Feedback Summary
There is no direct feedback today because there are no issues or comments. The PRs do suggest a few things about contributors:
- They want skills to work across agents (Claude Code, Cursor, Codex and Gemini CLI are all mentioned).
- Authors describe their skills by licence (MIT), install method (`npx skills add`, `pip`, npm) and plugin-marketplace support.
- Format fragmentation across agents is a real pain point, as the SkillSignal PR shows.

## 8. Backlog Watch
- All ten PRs, [#1538](https://github.com/VoltAgent/awesome-agent-skills/pull/1538) through [#1547](https://github.com/VoltAgent/awesome-agent-skills/pull/1547), are fresh (created 2026-12-01 or 2026-12-02), so none is stale yet. They still have no maintainer response.
- The PR number reached 1547, which shows heavy inbound volume. Without triage automation, such as checks for licence, `SKILL.md` and category placement, the backlog may grow.
- [#1539](https://github.com/VoltAgent/awesome-agent-skills/pull/1539) needs an explicit maintainer decision, because it changes the README structure.
- The data covers only the last 24 hours, so older backlog items can't be assessed from it.

**Project health:** Community interest is strong (10 PRs in a day). Review throughput looks weak: 0 merges and 0 maintainer responses in this window.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*