# MCP Ecosystem Digest 2026-12-15

> Issues: 2 | PRs: 0 | Projects covered: 7 | Generated: 2026-12-15 03:07 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest — 2026-12-15

## 1. Today's Overview
Activity on modelcontextprotocol/servers was low over the last 24 hours. Two issues were updated and both are still open. There were no PRs, no merges and no new releases. Both issues concern the `filesystem` server (v2.4.3), and both are about efficiency: memory use and response size. Neither has a fix in progress yet. Project health looks stable but quiet, and today's signal comes from issues rather than code changes.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today, so no features or fixes advanced. Both open issues have no linked PR.

## 4. Community Hot Topics
Engagement was light. Neither issue has any 👍 reactions.

- **[#5968](https://github.com/modelcontextprotocol/servers/issues/5968) – `read_text_file` loads whole files** (2 comments, updated 2026-12-15). This is the most active item. The reporter says a 210 MB log becomes a 424 MB response and about 1.8 GB of server RSS. The underlying need is bounded, streaming reads (size limits, `head`/`tail`/range parameters, or a clear error for oversized files), so that agents pointed at large logs can't exhaust memory.
- **[#5970](https://github.com/modelcontextprotocol/servers/issues/5970) – Opt-in compact JSON for `directory_tree`** (0 comments). The reporter benchmarked `@modelcontextprotocol/server-filesystem@2.4.3` with a custom Python MCP SDK client (MCPBudget). The underlying need is token efficiency: pretty-printed JSON wastes context-window budget for LLM clients.

## 5. Bugs & Stability
1. **[#5968](https://github.com/modelcontextprotocol/servers/issues/5968) – High severity** (`bug`, `v2`). `read_text_file` has no size guard. Memory use is about 8.5× the file size (1.8 GB RSS for 210 MB). The response is also doubled in size (424 MB). A single call on a large file could crash or stall the server, or exhaust the client's context. The reporter says the same code is on `main` (`readTextFileHandler` in `server.ts`, `readFileContent` in `lib.ts`), so it is not specific to the npm release. No fix PR exists.

## 6. Feature Requests & Roadmap Signals
- **[#5970](https://github.com/modelcontextprotocol/servers/issues/5970)** asks for opt-in compact JSON for `directory_tree`. It is labeled `enhancement` and `v2`. It is small, backward-compatible (opt-in) and easy to implement, so it is a plausible quick win. Nothing yet suggests it will land in the next version.
- Both issues carry the `v2` label, which suggests the maintainers are triaging the filesystem server's behavior as part of the v2 line. The data doesn't show a release plan.

## 7. User Feedback Summary
- Users are running the filesystem server over stdio via npx, and at least one is benchmarking it for token cost.
- The pain points are resource safety (memory and response size on large files) and token overhead (verbose JSON output).
- Neither report complains about functionality. Both are about scaling and cost when the server is used with real-world data and LLM clients.

## 8. Backlog Watch
The data covers only the last 24 hours, so it doesn't show long-standing backlog items.

- [#5968](https://github.com/modelcontextprotocol/servers/issues/5968) needs maintainer triage soon. It is a resource-exhaustion risk, it affects `main`, and a fix PR would be straightforward to add.
- [#5970](https://github.com/modelcontextprotocol/servers/issues/5970) has no comments and needs a first maintainer response.

---

## Cross-Ecosystem Comparison

# AI Agent Ecosystem Cross-Project Comparison, 2026-12-15

Scope: 7 projects in the MCP and agent-extension layer. The input is a 24-hour window with no star or contributor counts. Health scores are my own judgment (1–10), based on 24-hour signals only.

## 1. Ecosystem Overview
The ecosystem around agents is converging on a **distribution and trust layer**: registries, curated lists and plugin catalogs that decide which MCP servers, skills and plugins agents can discover and run. Submission volume is far above review capacity. Awesome MCP Servers has 194 open PRs, Docker MCP Registry has 47, and Awesome Claude Code has about 28 validated submissions waiting. Meanwhile, the reference implementation (`modelcontextprotocol/servers`) is quiet, and the real engineering work is in registry infrastructure and security tooling. The common themes are remote (hosted) MCP servers, automated validation, resource and token efficiency, and supply-chain trust.

## 2. Activity Comparison

| Project | Issues updated | PRs updated | Release | Health (1–10) | Notes |
|---|---|---|---|---|---|
| MCP Servers (reference) | 2 | 0 | None | 6 | Quiet. A high-severity memory bug (#5968) has no fix PR. |
| MCP Registry (official) | 1 | 3 (all closed) | **v1.8.31** | 9 | Fast cadence, with AI Catalog shipped and instrumented within a day. |
| Awesome MCP Servers | 0 | 210 (194 open, 16 closed) | None | 5 | Strong intake, but review is the bottleneck. |
| Docker MCP Registry | 1 | 50 (47 open, 3 closed) | None | 5 | Remote servers dominate. Items open since September. |
| Claude Plugins (official) | 8 | 9 (6 closed) | None | 7 | Active maintainers. A CI-breaking bug (#7223) is open. |
| Awesome Claude Code | 32 (31 open) | 0 | None | 6 | The validation bot works, but nothing is converted into list entries. |
| Awesome Agent Skills | 0 | 10 (9 open) | None | 7 | Steady, healthy inflow. No review is visible yet. |

The 24-hour window can't show long-term health.

## 3. MCP Servers's Position
**Advantages**
- It is the **reference implementation** for the protocol. The `v2` labels on both open issues suggest a v2 line is being triaged.
- It is the only project here that ships code that runs inside the agent loop. The others are catalogs and metadata.

**Technical differences**
- It runs as a local stdio process (`filesystem` over npx). The registries and Docker catalog increasingly index **remote, streamable-HTTP servers with OAuth**.
- Its problems are runtime concerns: unbounded `read_text_file` (about 8.5× memory, 1.8 GB RSS for a 210 MB file) and verbose JSON (#5970). Peer projects have catalog and governance problems.

**Community size**
- The data has no stars or contributor counts, so I can't compare size.
- On activity alone, it is the **lowest of the seven** (2 issues, 0 PRs), against 210 PRs at Awesome MCP Servers.
- The ecosystem's energy is at the edges, in submissions and registries, not in the core servers.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| Remote and hosted MCP servers | Awesome MCP Servers, Docker MCP Registry, MCP Registry | OAuth 2.1/PKCE and non-GitHub URLs (#23104, #8906). Docker lists vendors that want visibility without shipping an image. |
| Automated validation and intake gating | Awesome MCP Servers, Awesome Claude Code, Docker MCP Registry, Claude Plugins | Glama, `validation-passed` and `valid-name` bots. Tool-annotation checks such as readOnlyHint are emerging. |
| Supply-chain and trust | Claude Plugins, Awesome Claude Code, Awesome Agent Skills | Verified-organization gate (#7024, 49 comments), hidden-Unicode scanner (agent-xray), a vetting decision on an aggregator of 731+ skills. |
| Token and resource efficiency | MCP Servers, Claude Plugins, Awesome Claude Code | Compact JSON (#5970), memory bounds (#5968), rust-analyzer using 60+ GB, cost and usage monitors. |
| Observability | MCP Registry, Awesome Claude Code | Gateway metrics for AI Catalog (#2002), session monitors and replay tools. |
| Discovery beyond name search | MCP Registry, Awesome Agent Skills | Capability-based queries (#1959), skills categorized by domain. |
| Cross-harness portability | Awesome Claude Code, Claude Plugins | Tools covering Codex and Gemini as well as Claude Code. `asyncRewake` warnings in other harnesses (#7229). |

## 5. Differentiation Analysis

| Project | Focus | Target users | Architecture |
|---|---|---|---|
| MCP Servers | Reference server code (filesystem and others) | Server authors, client developers | Local stdio packages |
| MCP Registry | Canonical metadata API and AI Catalog | Platform operators, subregistries | Central API with replicas that serve a snapshot built every 15 minutes |
| Awesome MCP Servers | Broad, human-curated list | Developers browsing | PRs, bot labels |
| Docker MCP Registry | Containerized and remote catalog | Docker Desktop and enterprise users | Per-server PR with image or remote URL |
| Claude Plugins | Governed marketplace with hooks, MCP and LSP | Claude Code users, plugin vendors | Verified-organization gate, plugin repo |
| Awesome Claude Code | Claude Code tooling list | Claude Code power users | Issue-based submissions with a validation bot |
| Awesome Agent Skills | Skills list | Skill authors and users | PRs, categorized list |

The registry layer is the one that is moving toward **programmatic, replica-friendly distribution**. The list layers still depend on human review.

## 6. Community Momentum & Maturity
- **Rapidly iterating:** MCP Registry (v1.8.30 → v1.8.31 in about a day) and Claude Plugins (the `security-guidance` series reached 2.0.26 in one day).
- **High intake, constrained review:** Awesome MCP Servers, Docker MCP Registry and Awesome Claude Code. Awesome Agent Skills is showing early signs of the same pattern.
- **Stabilizing and quiet:** MCP Servers. It is stable, but it has an unfixed high-severity bug.
- **Long-tail risk:** old items such as Clipwright (open since September), rust-analyzer #3417 (June) and #7024 (open since November, 49 comments).

## 7. Trend Signals
1. **Hosted MCP is becoming mainstream.** Registries and lists will need to accommodate non-GitHub URLs, auth metadata and remote-only entries. Developers should plan for OAuth and streamable-HTTP support.
2. **Trust and verification are becoming gatekeepers.** The Verified-organization requirement, Unicode scanners and rollback tools show demand for provenance. Publishers should expect to prove their identity.
3. **Curation is moving to automation.** Bots, labels and tool annotations are filtering submissions, so listing requirements are becoming machine-checkable.
4. **Token and memory cost is a first-class concern.** Compact output, bounded reads and spend monitors are all now requested. Server authors should offer size limits, compact modes and clear errors.
5. **Agent payments and coordination are emerging** (x402 APIs, agent forums, shared memory) but have no policy yet.
6. **Multi-harness support is expected.** Tools that work only with Claude Code risk being ranked below portable ones.

**For decision-makers:** don't read list or catalog presence as a quality signal, because review capacity is limited. Check the repository's validation status and its security posture instead.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry (Official) Digest — 2026-12-15

## 1. Today's Overview
Activity is light but focused: 1 issue and 3 PRs were updated in the last 24h, and 1 release (v1.8.31) shipped. All three PRs were closed (merged or closed) by maintainer @rdimitrov and form a single storyline: shipping a shared, replica-friendly **AI Catalog** snapshot and promoting it to production. The one open issue is a community design proposal, not a bug. Overall health looks good: fast release cadence (v1.8.30 → v1.8.31 in about a day), no reported regressions, and operational work centered on observability.

## 2. Releases
**[v1.8.31](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.31)**
- Enables production sweep previews for seven days of observation (PR #1994).
- Promotes registry v1.8.30 and enables the AI Catalog in production (the release notes name the PR as #199…, which is truncated in the source data).
- Breaking changes: none reported.
- Migration notes: none stated. PR #2001 promotes v1.8.31 itself, so operators of self-hosted instances should expect the shared AI Catalog snapshot behavior described below.

## 3. Project Progress
All three PRs are from @rdimitrov and were closed on 2026-12-14:
- **[#2000](https://github.com/modelcontextprotocol/registry/pull/2000) — Share one scheduled AI Catalog snapshot across replicas.**
  - The snapshot is built at startup and every 15 minutes per environment.
  - Packages and private metadata are stripped in a single JSONB operation.
  - The query uses one read-only connection with a 55-second statement timeout and the existing CNPG read-only role pattern (`pg_read_all_data`).
  - This removes duplicated per-replica work and reduces database load.
- **[#2001](https://github.com/modelcontextprotocol/registry/pull/2001) — Promote v1.8.31 and share the production AI Catalog snapshot.**
  - Enables the publisher from #2000 in production.
  - A single scheduled read-only query builds the snapshot. API replicas serve it from memory and check for a new generation every 30 seconds.
- **[#2002](https://github.com/modelcontextprotocol/registry/pull/2002) — Track AI Catalog downloads, bandwidth, latency and cache revalidation at the gateway.**
  - Vector now routes `/.well-known/ai-catalog.json` to `route="ai_catalog"` instead of `other`, with query parameters stripped.
  - The existing traffic filter keeps Grafana and fixture traffic separate from real client demand.
  - This gives metrics on client demand without needing access-log queries.

Net: the AI Catalog went from build to production to observability within a day.

## 4. Community Hot Topics
Discussion volume is low. The only community-authored item is:
- **[#1959](https://github.com/modelcontextprotocol/registry/issues/1959) — Proposal: optional capability-request / discovery-query shape for subregistries** (1 comment, 0 👍; opened 2026-12-08 by @anhmtk).
  - Underlying need: agents want to ask "what can fulfill this task?" rather than do name-substring matching. The proposal acknowledges that `GET /v0.1/servers?search=` is intentionally a simple name filter and that the roadmap rules out a commercial-grade search engine in core. It therefore suggests an **optional extension for subregistries**, not a core change.
  - Signal: demand for capability-based discovery is growing, and the author is working within the registry's scope limits.

## 5. Bugs & Stability
No bugs, crashes, or regressions were reported in the last 24h. Stability-related work was proactive:
- Statement timeout and read-only access for the snapshot query (#2000).
- The 30-second generation check keeps replicas consistent (#2001).
- Gateway metrics for latency and cache revalidation make future issues visible (#2002).

Points to watch: the 15-minute snapshot refresh means catalog data can be up to about 15 minutes stale. The 55-second query timeout could matter if the dataset grows.

## 6. Feature Requests & Roadmap Signals
- **Capability-request / discovery-query extension (#1959):** Unlikely for the next release. It is framed as an extension and the core roadmap explicitly excludes advanced search, so it is more likely to stay in discussion or land in the spec or subregistry layer.
- **Likely near-term items (inferred from PR direction):** more AI Catalog hardening and metrics, plus the end of the seven-day production sweep-preview observation window. Sweep previews were enabled in v1.8.31, so a follow-up promotion or adjustment is plausible around 2026-12-21.

## 7. User Feedback Summary
Direct user feedback is thin today. The one user voice (#1959) shows agent developers hitting the limits of name-based search and wanting task-oriented discovery. Maintainer-side feedback is operational: demand for the AI Catalog needs to be measurable, hence the new gateway metrics. No dissatisfaction or complaints were recorded.

## 8. Backlog Watch
- **[#1959](https://github.com/modelcontextprotocol/registry/issues/1959)** is the only open item in the window. It is one week old with a single comment and no recorded maintainer decision. It would benefit from a maintainer response on whether this belongs in an extension or subregistry spec, or should be declined as out of scope.
- The data covers only 24h of updates, so older stale items are not visible here. Check the full issue tracker for long-unanswered items.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Digest, 2026-12-15

## 1. Today's Overview
The repo (punkpeye/awesome-mcp-servers) had no issue activity, no releases and 210 PRs updated in the last 24h. Of those, 194 are open and 16 were merged or closed. Activity is high and almost entirely submissions of new MCP servers. Only the 20 PRs with the most comments are listed, and every one of them shows "Comments: undefined", so the data can't rank them by discussion. Review throughput looks low next to intake: many PRs created in October and November were touched again today but are still open.

## 2. Releases
No new releases.

## 3. Project Progress
Sixteen PRs were merged or closed today. The sample shows only one:
- [#19717](https://github.com/punkpeye/awesome-mcp-servers/pull/19717) (novigapi/novigapi-mcp, Sports) was **closed**. The data doesn't say whether it was merged or rejected. Its sibling PRs from the same author (#19638, #19639, #19641, #19643) are still open.

The data doesn't say what was merged, so I can't report feature or fix progress for the other 15.

## 4. Community Hot Topics
Comment and reaction counts are unavailable (comments undefined, 👍 0 everywhere). These are the visible patterns instead:
- **Sports betting API cluster from `johnnycapital`:** [#19638](https://github.com/punkpeye/awesome-mcp-servers/pull/19638) (getodds), [#19639](https://github.com/punkpeye/awesome-mcp-servers/pull/19639) (prizepicks), [#19641](https://github.com/punkpeye/awesome-mcp-servers/pull/19641) (fanduelapi), [#19643](https://github.com/punkpeye/awesome-mcp-servers/pull/19643) (underdog) and [#19717](https://github.com/punkpeye/awesome-mcp-servers/pull/19717) (novig, closed). These are thin wrappers over commercial odds/data APIs, submitted in bulk on 2026-11-16. They may reflect the maintainers' "one server per PR" and anti-spam rules.
- **LuminariSoftwares guardian series:** [#17375](https://github.com/punkpeye/awesome-mcp-servers/pull/17375) (tool-guardian), [#17377](https://github.com/punkpeye/awesome-mcp-servers/pull/17377) (stack-guardian) and [#18275](https://github.com/punkpeye/awesome-mcp-servers/pull/18275) (code-guardian, has a merge conflict). They were split into one PR per server at the request in #16467.
- **Themes in new submissions:** multimedia/video tooling ([#23100](https://github.com/punkpeye/awesome-mcp-servers/pull/23100), [#23101](https://github.com/punkpeye/awesome-mcp-servers/pull/23101), [#23105](https://github.com/punkpeye/awesome-mcp-servers/pull/23105)), office documents ([#23102](https://github.com/punkpeye/awesome-mcp-servers/pull/23102)), finance and crypto due diligence ([#23096](https://github.com/punkpeye/awesome-mcp-servers/pull/23096)), monitoring ([#23098](https://github.com/punkpeye/awesome-mcp-servers/pull/23098)), and remote or hosted MCP endpoints ([#23104](https://github.com/punkpeye/awesome-mcp-servers/pull/23104), [#23091](https://github.com/punkpeye/awesome-mcp-servers/pull/23091), [#23096](https://github.com/punkpeye/awesome-mcp-servers/pull/23096)).

## 5. Bugs & Stability
No bugs or crashes were reported, because there are no issues. The only quality signals are PR labels:
- [#18275](https://github.com/punkpeye/awesome-mcp-servers/pull/18275) has a `merge-conflict` label. It needs a rebase from the author.
- [#23104](https://github.com/punkpeye/awesome-mcp-servers/pull/23104) is labeled `missing-glama` and `non-github-url`. The Glama listing is required, and the entry is a remote URL rather than a GitHub repo.

## 6. Feature Requests & Roadmap Signals
There are no issues or feature requests. The signals come from submissions:
- Remote, streamable-HTTP MCP servers with OAuth are growing in number (Liftboard [#23099](https://github.com/punkpeye/awesome-mcp-servers/pull/23099), SazM). The list's categories and its handling of non-GitHub URLs may need to account for them.
- The labels `has-emoji`, `valid-name` and `has-glama` show an automated validation bot. The Glama listing and score badge backlink are now a de facto requirement (CONTRIBUTING).
- Vertical niches are expanding: construction material prices ([#23103](https://github.com/punkpeye/awesome-mcp-servers/pull/23103)), FDA food data ([#23091](https://github.com/punkpeye/awesome-mcp-servers/pull/23091)), gym logging, and AI video workflows.

## 7. User Feedback Summary
There are no user comments in the data. Contributors' PR descriptions show a few concerns:
- Contributors take care to follow the process: alphabetical placement, one server per PR, and a Glama backlink and badge.
- Many state that they are unofficial or independent of the service they wrap (e.g. [#19641](https://github.com/punkpeye/awesome-mcp-servers/pull/19641)). This suggests concern about trademark and affiliation rules.
- Authors emphasize zero dependencies, local stdio operation, MIT licensing and no API key, which suggests security and ease of installation matter to them.

## 8. Backlog Watch
These PRs have been waiting longest and were touched today (possibly by bot relabeling), but are still open:
- [#17375](https://github.com/punkpeye/awesome-mcp-servers/pull/17375) and [#17377](https://github.com/punkpeye/awesome-mcp-servers/pull/17377), open since 2026-10-23 (about 7.5 weeks).
- [#18275](https://github.com/punkpeye/awesome-mcp-servers/pull/18275), open since 2026-11-01 and blocked by a merge conflict.
- The Sports batch from 2026-11-16 ([#19638](https://github.com/punkpeye/awesome-mcp-servers/pull/19638), [#19639](https://github.com/punkpeye/awesome-mcp-servers/pull/19639), [#19641](https://github.com/punkpeye/awesome-mcp-servers/pull/19641), [#19643](https://github.com/punkpeye/awesome-mcp-servers/pull/19643)). A maintainer could decide whether to accept or close it as a group.
- [#20776](https://github.com/punkpeye/awesome-mcp-servers/pull/20776) (website-ai-readiness-audit, Marketing), open since 2026-11-26.

**Health assessment:** Contributor interest is strong, with about 194 open PRs and many new PRs today (#23091 to #23105). Merge capacity looks like the bottleneck. A maintainer should triage the backlog of 194 open PRs and the conflicting PR.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Digest — 2026-12-15

## 1. Today's Overview
The registry saw very high submission activity: 50 PRs were updated in 24h (47 open, 3 closed/merged) against only 1 active issue and no releases. Almost every PR is a new server submission, and remote (streamable-HTTP) servers dominate. Throughput looks submission-heavy and review-light. Most PRs show 0 comments and only 3 closed, none confirmed merged. Several submissions date from September to November and are still open.

## 2. Releases
No new releases.

## 3. Project Progress
Only 3 PRs were merged or closed, and the data doesn't show any merges. The two closed PRs in the top-20 are:
- [#8791](https://github.com/docker/mcp-registry/pull/8791) OPENVINE MCP (remote, no auth), closed. It is a read-only directory of 1,272 keyless public APIs.
- [#8896](https://github.com/docker/mcp-registry/pull/8896) Anpheros FHIR remote MCP, closed. The same author immediately reopened it as [#8897](https://github.com/docker/mcp-registry/pull/8897), which suggests a resubmission, probably to fix the PR.

No registry features or fixes landed.

## 4. Community Hot Topics
Comment counts are unavailable (shown as "undefined"), so the activity picture comes from PR content and recency.
- **Remote MCP servers** are the dominant trend. Examples include [#8871 QuorumProof](https://github.com/docker/mcp-registry/pull/8871), [#8906 GPTease](https://github.com/docker/mcp-registry/pull/8906) (OAuth 2.1 with PKCE and dynamic client registration), [#8905 AuditAE](https://github.com/docker/mcp-registry/pull/8905), [#8901 Baltic Firms](https://github.com/docker/mcp-registry/pull/8901), and [#8894 CaffeineIQ](https://github.com/docker/mcp-registry/pull/8894). Vendors want catalog visibility for hosted services without shipping Docker images.
- **Agent infrastructure** is another theme: [#8904 ValorBrain](https://github.com/docker/mcp-registry/pull/8904) (shared agent memory), [#8903 OpenAgentForum](https://github.com/docker/mcp-registry/pull/8903) (agent coordination hub), and [#8899 LensExtract](https://github.com/docker/mcp-registry/pull/8899) (63 pay-per-call x402 APIs). The last of these points to emerging agent-payment use cases.
- **Duplicate or parallel submissions:** CAPIT.NET filed two PRs, [#8774](https://github.com/docker/mcp-registry/pull/8774) (7 tools) and [#8902](https://github.com/docker/mcp-registry/pull/8902) (82 tools, account connector).
- **Vertical servers:** [#8897 Anpheros FHIR](https://github.com/docker/mcp-registry/pull/8897) (healthcare), [#8570 Phishnoo](https://github.com/docker/mcp-registry/pull/8570) (security awareness), and [#8898 Velopact](https://github.com/docker/mcp-registry/pull/8898) (local e-signature, a rarer containerized stdio server).

## 5. Bugs & Stability
No bugs, crashes, or regressions were reported. The one open issue, [#5704](https://github.com/docker/mcp-registry/issues/5704), is a follow-up on a stalled PR, not a defect.

## 6. Feature Requests & Roadmap Signals
Nothing was requested explicitly. These signals come from the submissions:
- Remote server support (no image, OAuth, or no auth) is heavily used. Better docs, validation tooling, and auth guidance for remote entries are likely needs.
- Tool annotation expectations show up in submissions, such as readOnlyHint/destructiveHint in [#8902](https://github.com/docker/mcp-registry/pull/8902), so metadata checks may become a review criterion.
- Payment-gated tools such as x402 ([#8899](https://github.com/docker/mcp-registry/pull/8899)) may need a policy decision.

## 7. User Feedback Summary
Contributors want fast, low-friction listing. The follow-up issue [#5704](https://github.com/docker/mcp-registry/issues/5704) (author asinay) was filed because [PR #5281](https://github.com/docker/mcp-registry/pull/5281) (the InterSystems IRIS Agentic Dev server) seems to have had no review since October. Contributors pin versions and describe tool counts and auth up front, which shows effort to meet review requirements. Satisfaction can't be measured without maintainer comments.

## 8. Backlog Watch
- [#5704](https://github.com/docker/mcp-registry/issues/5704) and the underlying PR #5281 have been waiting since 2026-10-14 with 1 comment.
- [#5240 Clipwright](https://github.com/docker/mcp-registry/pull/5240) has been open since 2026-09-25, almost 3 months, and is the oldest item in the data.
- [#7107 Manage Bet Codes](https://github.com/docker/mcp-registry/pull/7107) has been open since 2026-11-14.
- Maintainers should triage the duplicate CAPIT.NET PRs ([#8774](https://github.com/docker/mcp-registry/pull/8774), [#8902](https://github.com/docker/mcp-registry/pull/8902)) and the Anpheros resubmission. Mass daily intake is outpacing review, so clear triage or automated validation would help.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (Official) Digest — 2026-12-15

## 1. Today's Overview
Activity was moderate and driven mostly by maintainers. Eight issues and nine PRs were updated in 24h, with no new releases. Six PRs were closed or merged, five of them in the `security-guidance` series from `mhegazy`. Issue traffic is mixed: a few substantive bugs (Telegram, claude-security, rust-analyzer-lsp) sit alongside noise (#7368 "Salom", #7371 "Remotion"). No issues were closed today. Several of them have been open for weeks.

## 2. Releases
No new releases.

## 3. Project Progress
Closed or merged PRs (the data doesn't separate merged from closed):

- **security-guidance overhaul**: this was the main thread of the day.
  - [#7372](https://github.com/anthropics/claude-plugins-official/pull/7372): changed files are now taken literally as single file names, and a name starting with `..` counts as inside the repository.
  - [#7357](https://github.com/anthropics/claude-plugins-official/pull/7357): commit review no longer drops findings just because every changed file is under `scripts/`, `dev/`, `tools/` or `examples/`.
  - [#7362](https://github.com/anthropics/claude-plugins-official/pull/7362): no `innerHTML` warning for constant strings or plain `DOMPurify.sanitize(value)`.
  - [#7373](https://github.com/anthropics/claude-plugins-official/pull/7373): bumps the plugin to 2.0.26. Per its description it merges last, after the changes above.
- [#7364](https://github.com/anthropics/claude-plugins-official/pull/7364): `claude-for-manufacturing` 1.0.1 now always shows lockout advice for seized machines in the morning pulse and daily production report. It also flags a missing or stale maintenance export.
- [#7361](https://github.com/anthropics/claude-plugins-official/pull/7361): removes the preview wording and as-is disclaimer from the MCP tunnels README and setup command. This was opened by `claude[bot]` on request via Slack.

Still open: [#7369](https://github.com/anthropics/claude-plugins-official/pull/7369) narrows the GitHub Actions workflow warning to edits where outsider-controlled text reaches a script. It is likely the next `security-guidance` change.

## 4. Community Hot Topics
- **[#7024](https://github.com/anthropics/claude-plugins-official/issues/7024)** (49 comments, 15 👍) is by far the most active thread. The directory has refused command hooks and local MCP servers from non-Verified organizations since about 2026-11-05, and users ask how an organization becomes Verified. The need is a documented, transparent verification path. Without one, many third-party plugin authors are blocked from submitting.
- **[#7223](https://github.com/anthropics/claude-plugins-official/issues/7223)**: the claude-security GitHub Action fails on every PR scan (see Bugs).
- **[#3417](https://github.com/anthropics/claude-plugins-official/issues/3417)** (2 👍): rust-analyzer resource usage in multi-crate and worktree repos. Updated today.

## 5. Bugs & Stability
Ranked by severity:

1. **[#7223](https://github.com/anthropics/claude-plugins-official/issues/7223)**: claude-security v0.13.0 Action returns HTTP 400 ("sandbox: refused a call…") about 10 seconds in, so every PR scan fails on a private repo on ubuntu-24.04. It has been open since 2026-11-25 and has no fix PR.
2. **[#3417](https://github.com/anthropics/claude-plugins-official/issues/3417)**: `rust-analyzer-lsp` spawns one `rust-analyzer` per Cargo workspace root or git worktree. Memory use reportedly reaches 60+ GB. No fix PR.
3. **[#7370](https://github.com/anthropics/claude-plugins-official/issues/7370)**: the Telegram plugin treats any "yes/no + five-letter word" message as a permission reply, based on `PERMISSION_REPLY_RE`. It swallows the message even when no request is pending, so ordinary messages can be silently lost. [#7048](https://github.com/anthropics/claude-plugins-official/pull/7048), an open draft of eleven Telegram fixes for messages that never arrive, may be related. I haven't confirmed that it covers this bug.
4. **[#7229](https://github.com/anthropics/claude-plugins-official/issues/7229)**: `code-modernization` `hooks.json` sets `asyncRewake` on all six hooks. Other harnesses print a warning on every start. This is cosmetic and doesn't affect Claude Code.
5. **[#7367](https://github.com/anthropics/claude-plugins-official/issues/7367)**: the context7 README and marketplace description promise anonymous access and `CONTEXT7_API_KEY` support. The plugin URL now requires sign-in, and `.mcp.json` no longer reads the key. This is a documentation and behavior mismatch.

## 6. Feature Requests & Roadmap Signals
- **Verified organization process** ([#7024](https://github.com/anthropics/claude-plugins-official/issues/7024)): the strongest signal. The 49 comments and 15 👍 suggest a maintainer response or documentation update is likely.
- **Single rust-analyzer instance per workspace** ([#3417](https://github.com/anthropics/claude-plugins-official/issues/3417)): a reasonable fix, but it has been open since June.
- **Harness-neutral hooks** ([#7229](https://github.com/anthropics/claude-plugins-official/issues/7229)): easy to fix and likely quick.
- **Telegram reliability** ([#7048](https://github.com/anthropics/claude-plugins-official/pull/7048)): the author says commits 1 and 7 are most urgent and offers to split the PR.
- **Near-term `security-guidance` releases**: expect further false-positive reductions, with #7369 as the next step.

## 7. User Feedback Summary
- Plugin authors are frustrated by the Verified-organization gate. The restriction is enforced but the path to compliance is unclear.
- CI users depend on the claude-security Action, and a hard failure on every scan blocks them.
- Heavy Rust and monorepo users hit resource problems with LSP integrations.
- Telegram users rely on the channel plugin and see lost messages.
- Reviewers of `security-guidance` want fewer false positives while keeping real findings.
- Catalog hygiene matters, because users notice when a listing's claims differ from how the plugin behaves (context7).

## 8. Backlog Watch
- [#7024](https://github.com/anthropics/claude-plugins-official/issues/7024) is open since 2026-11-06, with 49 comments and no resolution visible in the data. It needs an official answer.
- [#3417](https://github.com/anthropics/claude-plugins-official/issues/3417) is open since 2026-06-26, the oldest item here.
- [#7223](https://github.com/anthropics/claude-plugins-official/issues/7223) is a CI-breaking regression open since 2026-11-25.
- [#7048](https://github.com/anthropics/claude-plugins-official/pull/7048) is a draft open since 2026-11-09 that needs human input and a decision on splitting it.
- [#7221](https://github.com/anthropics/claude-plugins-official/pull/7221) is an automated vercel SHA bump open since 2026-11-25. It was validated and is waiting for review.
- Triage: [#7368](https://github.com/anthropics/claude-plugins-official/issues/7368) ("Salom") and [#7371](https://github.com/anthropics/claude-plugins-official/issues/7371) ("Remotion", empty body) are low-signal and probably need closing or a request for details.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code — Project Digest, 2026-12-15

## 1. Today's Overview
Activity is high but one-dimensional. 32 issues were updated in the last 24h (31 open, 1 closed). Nearly all are `resource-submission` entries, and 30 of the 31 open ones already carry `validation-passed`. There were 0 PRs and 0 releases, so no submission has been merged into the list today. This is a curated-list repo, not a software project. Health is best read from the submission intake rate and the size of the processing queue, not from bug or release cadence. The intake rate looks strong, and the queue is growing.

## 2. Releases
No new releases.

## 3. Project Progress
- No PRs were updated, merged or closed in the last 24h.
- The only closure was [#4037 Mario Radar](https://github.com/hesreallyhim/awesome-claude-code/issues/4037), a Security submission. It was labeled `validation-pending, auto-closed`, so the automated validator closed it, not a maintainer.
- The validation bot appears to be working as the intake gate. Submissions get `validation-passed` or are auto-closed.

## 4. Community Hot Topics
No issue drew meaningful discussion. Every item has 0–2 comments and 0 👍. The highest is [#4020 Boxdawn guard](https://github.com/hesreallyhim/awesome-claude-code/issues/4020) with 2 comments. It is a Security plugin that snapshots project files before each Bash/PowerShell command so changes can be rolled back. Most other items have 1 comment, likely the bot's validation message.

The category mix of the day's submissions shows what the community is building:
- **Observability & Monitoring** is the largest cluster. It includes session monitors ([#4044 Agent Companion](https://github.com/hesreallyhim/awesome-claude-code/issues/4044), [#4033 CodeShellManager](https://github.com/hesreallyhim/awesome-claude-code/issues/4033), [#3458 Paneherd](https://github.com/hesreallyhim/awesome-claude-code/issues/3458), [#4035 Orbit](https://github.com/hesreallyhim/awesome-claude-code/issues/4035)). It also includes usage and cost tools ([#4043](https://github.com/hesreallyhim/awesome-claude-code/issues/4043), [#4042](https://github.com/hesreallyhim/awesome-claude-code/issues/4042), [#4027 Penny](https://github.com/hesreallyhim/awesome-claude-code/issues/4027)) and session replay ([#4045 bylines](https://github.com/hesreallyhim/awesome-claude-code/issues/4045)). The need is to manage many parallel agent sessions and keep spend predictable.
- **Agent Orchestration** covers [#4032 Agent Mail P2P](https://github.com/hesreallyhim/awesome-claude-code/issues/4032), [#4026 teamlead](https://github.com/hesreallyhim/awesome-claude-code/issues/4026), [#4023 bossy](https://github.com/hesreallyhim/awesome-claude-code/issues/4023) and [#3865 revo-flow](https://github.com/hesreallyhim/awesome-claude-code/issues/3865). The theme is multi-agent coordination and cheapest-model routing.
- **Security** has [#4020](https://github.com/hesreallyhim/awesome-claude-code/issues/4020) and [#4028 agent-xray](https://github.com/hesreallyhim/awesome-claude-code/issues/4028). The latter is a scanner for hidden Unicode in skills, hooks and MCPs, which points to supply-chain concerns around skills.
- **Skills, Memory, Design and Mods** each have a few entries: [#4039](https://github.com/hesreallyhim/awesome-claude-code/issues/4039), [#4038](https://github.com/hesreallyhim/awesome-claude-code/issues/4038), [#4036](https://github.com/hesreallyhim/awesome-claude-code/issues/4036), [#4019](https://github.com/hesreallyhim/awesome-claude-code/issues/4019), [#4024](https://github.com/hesreallyhim/awesome-claude-code/issues/4024), [#4022](https://github.com/hesreallyhim/awesome-claude-code/issues/4022), [#4017](https://github.com/hesreallyhim/awesome-claude-code/issues/4017) and [#3544](https://github.com/hesreallyhim/awesome-claude-code/issues/3544).
- Cross-tool support is a recurring pattern. Several entries explicitly cover Codex or Gemini alongside Claude Code ([#4034 Henia](https://github.com/hesreallyhim/awesome-claude-code/issues/4034), [#4042](https://github.com/hesreallyhim/awesome-claude-code/issues/4042), [#4032](https://github.com/hesreallyhim/awesome-claude-code/issues/4032)).

## 5. Bugs & Stability
No bugs, crashes or regressions were reported. The only process anomaly is [#4037](https://github.com/hesreallyhim/awesome-claude-code/issues/4037), which was auto-closed in the same day. Its cause isn't visible in the data. It could be a legitimate validation failure, or it could be a false positive worth a maintainer check, since the submitted Security plugin looks like a normal entry. No fix PRs exist or are needed.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests were filed against the repo. Indirect signals:
- Observability and Usage & Cost sub-categories are filling fast. The taxonomy may need further splitting, or the list may need pruning, if this continues.
- "Start Here" is being used for an app-style entry ([#4041 BridgeBell](https://github.com/hesreallyhim/awesome-claude-code/issues/4041)). Maintainers may need to clarify what belongs in that category.
- Several submissions span multiple agent harnesses, which could prompt a policy on non-Claude-only tools.
- No roadmap or next-version signal applies, because there are no releases.

## 7. User Feedback Summary
Direct feedback is absent, since submissions are self-promotional by nature. The implied pain points are:
- Managing many concurrent Claude Code sessions and knowing which one is waiting for approval.
- Forecasting and controlling token spend and subscription limits.
- Safe rollback for destructive shell commands.
- Trust in third-party skills, hooks and MCP servers.
- Windows support ([#4046 fauxnix](https://github.com/hesreallyhim/awesome-claude-code/issues/4046)) and mobile or remote supervision ([#4041](https://github.com/hesreallyhim/awesome-claude-code/issues/4041)).

## 8. Backlog Watch
- [#4040 Sai Matrix](https://github.com/hesreallyhim/awesome-claude-code/issues/4040) is the only open item without `validation-passed`. It has no validation label and 0 comments, so the bot may not have processed it. A maintainer should check it.
- Older submissions are still open and were only touched again today: [#3458 Paneherd](https://github.com/hesreallyhim/awesome-claude-code/issues/3458) (created 2026-11-04, about 6 weeks), [#3544 pulse-and-pause](https://github.com/hesreallyhim/awesome-claude-code/issues/3544) (2026-11-08) and [#3865 revo-flow](https://github.com/hesreallyhim/awesome-claude-code/issues/3865) (2026-12-04). All three are validated and waiting for maintainer review.
- With 0 PRs, validated submissions are not being converted into list entries at the rate they arrive. About 28 validated items are in today's window alone. If this is a recurring pattern, the maintainer review step is the bottleneck.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Digest, 2026-12-15

Repo: VoltAgent/awesome-agent-skills. The data lists PR URLs under `VoltAgent/claude-code-skills`, the repo's earlier name. Treat them as the same project.

## 1. Today's Overview
Activity is moderate and entirely PR-driven. There were 0 issues, 0 releases and 10 PRs updated in the last 24h. Nine PRs are open and one was closed. All 10 are community submissions that add or edit entries in the curated list. None has any recorded comments or 👍 reactions (the comment count shows as `undefined`), so no PR has received visible maintainer review yet. The inflow looks healthy. Review responsiveness can't be judged from this data.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged today. One was closed:
- **[#1712](https://github.com/VoltAgent/claude-code-skills/pull/1712)** ("Add skills by Chainstack: chainstack and polyclaw") was closed without a merge shown. It proposed a new "Skills by Chainstack" section with two official skills. The author followed up with **[#1734](https://github.com/VoltAgent/claude-code-skills/pull/1734)**, which adds a single `chainstacklabs/chainstack` entry under *Community Skills → Specialized Domains*, "as suggested in #1712". This looks like a maintainer steer toward the existing category structure instead of a vendor-specific section. That is an inference, because the data shows no comment text.

## 4. Community Hot Topics
No PR has comments or reactions, so these are grouped by theme. Themes are my own grouping, not maintainer labels.
- **Context engineering and memory:** [#1730 wikivectors/wikivectors](https://github.com/VoltAgent/claude-code-skills/pull/1730) and [#1729 rawmemory/raw-memory](https://github.com/VoltAgent/claude-code-skills/pull/1729), a local-first SQLite and Markdown memory engine. Both target *Context Engineering*. This points to demand for persistent memory and retrieval skills.
- **Developer tooling:** [#1735 IteraCompute/agent-skills-mcp](https://github.com/VoltAgent/claude-code-skills/pull/1735), a collection of 731+ security-audited skills. [#1732 git-commit-suggest](https://github.com/VoltAgent/claude-code-skills/pull/1732) generates evidence-based Conventional Commits. [#1719 Derrors/iphone-control](https://github.com/VoltAgent/claude-code-skills/pull/1719) is an iPhone control skill.
- **Domain and vertical skills:** [#1734 Chainstack](https://github.com/VoltAgent/claude-code-skills/pull/1734) covers blockchain infrastructure. [#1733 notion-template-builder](https://github.com/VoltAgent/claude-code-skills/pull/1733) covers Notion productivity. [#1721 club-botguin](https://github.com/VoltAgent/claude-code-skills/pull/1721) is a multiplayer game for agents.
- **Listing quality:** [#1731](https://github.com/VoltAgent/claude-code-skills/pull/1731) rewrites the LintLang and Little Canary (Hermes Labs) descriptions to be more specific.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported. There were no issues.

## 6. Feature Requests & Roadmap Signals
No formal requests exist. The submissions suggest the following:
- Broader categories such as Specialized Domains and Context Engineering are drawing the most entries.
- A bulk-collection submission ([#1735](https://github.com/VoltAgent/claude-code-skills/pull/1735)) may prompt a maintainer policy decision on aggregator repos versus single skills.
- The #1712 to #1734 sequence suggests the maintainers prefer single entries under existing categories over new vendor sections.

## 7. User Feedback Summary
Contributors mostly follow `CONTRIBUTING.md`. They cite public repos, `SKILL.md` docs, an author prefix and a 10-word description (#1735, #1719). The need they express is discoverability in a curated list. #1731 shows concern that vague descriptions hide what a skill does. #1712 shows some friction over how entries are structured, since the author had to resubmit.

## 8. Backlog Watch
- **Numbering gaps:** #1719 (opened 2026-12-13) and #1721 (opened 2026-12-13) are the oldest open PRs in this window. They have been open about two days with no visible review. Neither is stale yet.
- **Watch for review latency:** the other seven open PRs were opened or updated on 2026-12-14 or 2026-12-15 and show no comments. A steady inflow of about 10 PRs a day could outpace review.
- **Needs a maintainer decision:** [#1735](https://github.com/VoltAgent/claude-code-skills/pull/1735), an aggregator of 731+ skills, may need a vetting decision.
- **Caveat:** this window covers only the last 24h and doesn't show older long-open PRs or issues.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*