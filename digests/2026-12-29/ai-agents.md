# MCP Ecosystem Digest 2026-12-29

> Issues: 19 | PRs: 0 | Projects covered: 7 | Generated: 2026-12-29 15:35 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest: 2026-12-29

## 1. Today's Overview
Activity in the last 24 hours was mostly backlog cleanup: 19 issues were updated, 17 of them now closed and 2 open, with no PR updates and no new releases. Of the closed issues, 16 were opened in March 2026 and one ([#896](https://github.com/modelcontextprotocol/servers/issues/896)) in March 2025, and all show a 12-28 update, which suggests a batch triage sweep. The data gives no close reasons, so these closures shouldn't be read as fixes. New inbound activity is light, with the open items being a `git_log` date-handling bug and a community server submission.

## 2. Project Progress
No PRs were merged or closed, so no code changes can be confirmed. The 17 closed issues break down as follows:

| Category | Count | Issues |
|---|---|---|
| Bugs, security, schema and docs | 8 | [#3537](https://github.com/modelcontextprotocol/servers/issues/3537), [#3669](https://github.com/modelcontextprotocol/servers/issues/3669), [#896](https://github.com/modelcontextprotocol/servers/issues/896), [#3635](https://github.com/modelcontextprotocol/servers/issues/3635), [#3460](https://github.com/modelcontextprotocol/servers/issues/3460), [#3665](https://github.com/modelcontextprotocol/servers/issues/3665), [#3622](https://github.com/modelcontextprotocol/servers/issues/3622), [#3573](https://github.com/modelcontextprotocol/servers/issues/3573) |
| Server and project proposals | 6 | [#3685](https://github.com/modelcontextprotocol/servers/issues/3685), [#3712](https://github.com/modelcontextprotocol/servers/issues/3712), [#3710](https://github.com/modelcontextprotocol/servers/issues/3710), [#3689](https://github.com/modelcontextprotocol/servers/issues/3689), [#3703](https://github.com/modelcontextprotocol/servers/issues/3703), [#3554](https://github.com/modelcontextprotocol/servers/issues/3554) |
| Empty or low-quality bug reports | 3 | [#3673](https://github.com/modelcontextprotocol/servers/issues/3673), [#3700](https://github.com/modelcontextprotocol/servers/issues/3700), [#3701](https://github.com/modelcontextprotocol/servers/issues/3701) |

## 3. Community Hot Topics

| Issue | Comments / 👍 | Underlying need |
|---|---|---|
| [#3537](https://github.com/modelcontextprotocol/servers/issues/3537): Unconstrained string parameters | 19 / 1 | Tighter input validation. The reporter's audit still graded the servers A or B (85–100). |
| [#3669](https://github.com/modelcontextprotocol/servers/issues/3669): Missing property descriptions | 10 / 0 | Schemas that let LLMs call tools correctly |
| [#3685](https://github.com/modelcontextprotocol/servers/issues/3685): agentfolio-mcp proposal | 7 / 0 | Agent identity and trust verification |
| [#896](https://github.com/modelcontextprotocol/servers/issues/896): Ambiguous `search_files` description | 6 / 6 | Clear separation of filename search from content search |
| [#3635](https://github.com/modelcontextprotocol/servers/issues/3635): Systematic forking warning | 6 / 0 | Package provenance. The reporter's allegation about a third-party organization is not verified here. |

All five are closed. #896 has the most 👍 reactions in this set.

## 4. Bugs & Stability
No bug was opened on 12-29. The one open bug dates from 12-27:

- **Medium:** [#6041](https://github.com/modelcontextprotocol/servers/issues/6041) (open). In `mcp-server-git`, `git_log` reads a plain date such as `2024-01-15` as that date at the current time of day, so results change with the clock. This can silently omit or include commits. It was reported against 2026.12.25, and no fix PR appears in today's data.

Older bugs closed in this sweep, with resolution unconfirmed (listed by apparent severity):
- **High:** [#3665](https://github.com/modelcontextprotocol/servers/issues/3665): `server-gitlab` shows as connected but registers no usable tools because of a zod v3/v4 conflict.
- **High:** [#3622](https://github.com/modelcontextprotocol/servers/issues/3622): the memory server's Zod objects in `outputSchema` cause `tools/list` serialization failures.
- **Medium:** [#3460](https://github.com/modelcontextprotocol/servers/issues/3460): documented `npx` configs fail on Windows. It is labeled `closed-superseded-v2`.

## 5. Feature Requests & Roadmap Signals
The `v2` label on [#3537](https://github.com/modelcontextprotocol/servers/issues/3537), [#3669](https://github.com/modelcontextprotocol/servers/issues/3669) and [#896](https://github.com/modelcontextprotocol/servers/issues/896) suggests these concerns are tied to a v2 effort. The data doesn't show whether they are done, planned or dropped.

Likely candidates for upcoming work, as inference only:
- A fix for `git_log` date parsing ([#6041](https://github.com/modelcontextprotocol/servers/issues/6041)), since it is narrow and well described
- Better parameter descriptions and input constraints
- Tool annotations for `server-git`, which [#3573](https://github.com/modelcontextprotocol/servers/issues/3573) reported as missing on all 12 tools

New server proposals cover agent trust, memory, governance, browser automation, astrology and, today, football data ([#6044](https://github.com/modelcontextprotocol/servers/issues/6044)). They are unlikely to shape the reference servers.

## 6. User Feedback Summary
- **Tool clarity:** vague or missing descriptions lead models to misuse tools. #896 reports that Claude itself mistook `search_files` for content search.
- **Silent failures:** users report a server appearing connected with no tools (#3665) and Windows launches failing without a clear error (#3460).
- **Predictability:** #6041 shows that identical queries can return different results at different times.
- **Trust and safety:** users want input validation, destructive-operation annotations and clearer package provenance.
- **Satisfaction:** there is little direct praise in this data. The strong audit grades in #3537 are the main positive signal.

## 7. Backlog Watch
Today's data shows no long-unanswered open item. It covers only recently updated issues, so it says nothing about the wider backlog.

- [#6041](https://github.com/modelcontextprotocol/servers/issues/6041): has one comment and needs a fix or a maintainer decision.
- [#6044](https://github.com/modelcontextprotocol/servers/issues/6044): a new, disclosed self-submission with no comments yet.
- **Worth a follow-up check:** confirm that [#3665](https://github.com/modelcontextprotocol/servers/issues/3665), [#3622](https://github.com/modelcontextprotocol/servers/issues/3622) and [#3573](https://github.com/modelcontextprotocol/servers/issues/3573) were actually resolved or deliberately declined.

---

## Cross-Ecosystem Comparison

# MCP and Agent Ecosystem: Cross-Project Comparison, 2026-12-29

**Bottom line:** new listings are arriving faster than they are visibly being accepted, and trust checks are the most pressing gap. The most urgent item is an [alleged wallet key theft report](https://github.com/modelcontextprotocol/registry/issues/2084) in the official MCP Registry: the issue is closed, but the digest doesn't show whether the listings were removed.

*These figures are a one-day snapshot and don't establish long-term trends.*

## 1. Ecosystem Overview
The seven projects form a tooling layer around agents rather than a set of competing personal assistants: a reference implementation, two registries, a plugin directory and three curated lists. Six had activity, with 32 issues and 264 PRs updated, although one list accounts for 227 of those PRs. Engineering delivery in this window is concentrated in the official MCP Registry, while the curated lists are mainly taking in submissions. Recurring concerns are safety, provenance, listing quality and review capacity.

## 2. Activity Comparison

| Project | Type | Issues updated | PRs updated | New releases | Health (1–5) |
|---|---|---|---|---|---|
| MCP Servers | Reference servers | 19 (17 closed) | 0 | None | 3: backlog cleared, no code movement |
| MCP Registry | Official registry | 2 (1 closed) | 15 (all closed) | 7 (v1.8.47–53) | 4: fast delivery, one PR author |
| Awesome MCP Servers | Curated list | 0 | 227 (19 merged or closed) | None | 3: strong intake, 208 still open |
| Docker MCP Registry | Vendor registry | 0 | 4 (1 closed) | None | 2: little activity, some old PRs |
| Claude Plugins | Official directory | 0 | 0 | None | Not rated |
| Awesome Claude Code | Curated list | 11 (1 closed) | 0 | None | 3: steady intake, no listings visible |
| Awesome Agent Skills | Curated list | 0 | 18 (all open) | None | 2.5: active intake, nothing resolved |

Health scores are my judgment from delivery, resolution and open risk in this window. They are not a project metric.

## 3. MCP Servers' Position

**Advantages**
- It is the core reference, so its schema and tool-design choices are natural models for other server authors.
- Its issues show substantive technical discussion: [#3537](https://github.com/modelcontextprotocol/servers/issues/3537) has 19 comments and [#3669](https://github.com/modelcontextprotocol/servers/issues/3669) has 10.
- One reporter's audit graded the servers A or B (85–100), while still flagging unconstrained inputs.

**Technical approach**
- It ships executable servers, so its problems are about runtime behavior: [date parsing](https://github.com/modelcontextprotocol/servers/issues/6041), schema serialization and dependency conflicts.
- The registries deal with identity, availability and moderation. The lists deal with discovery and curation.

**Community size**
- The digests give no stars or contributor totals, so size can't be compared.
- By one-day activity, it leads on issues (19) but had no PRs, against 227 at Awesome MCP Servers and 15 at the Registry.

**Watch:** the 17 closures look like a batch triage sweep. Don't treat them as fixes, especially [#3665](https://github.com/modelcontextprotocol/servers/issues/3665), [#3622](https://github.com/modelcontextprotocol/servers/issues/3622) and [#3573](https://github.com/modelcontextprotocol/servers/issues/3573).

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| Safety of tools and servers | Servers, Registry, Claude Code list, Skills list | Input validation and destructive-action annotations; malicious endpoint detection; MCP vulnerability and shell-command checks; server vetting |
| Provenance and identity | Servers, Registry | Fork and package origin warnings; publishing rights tied to account ID; endpoint reuse detection |
| Listing accuracy | Registry, Awesome MCP, Skills list | Missing packages; Glama compliance labels; a dead link |
| Review throughput | Awesome MCP, Docker, Skills list | 208 open PRs; a PR open about 95 days; 18 PRs with none resolved |
| Predictable tool behavior | Servers | Clear descriptions, complete schemas, stable results, visible failures |
| Running cost and context | Claude Code list, Skills list | Compaction before prompt cache expiry; MCP cost measurement |

The last two rows rest on narrower evidence than the others.

## 5. Differentiation Analysis

| Group | Focus | Target users | Architecture |
|---|---|---|---|
| MCP Servers | Correct reference behavior | Server and client developers | Runnable server packages |
| MCP Registry | Publishing, identity, moderation | Publishers and registry consumers | Hosted service with database migrations and staged rollout |
| Docker MCP Registry | Catalog of remote and local servers | Docker users and vendors | PR-based entries, with local servers pinned to commits |
| Awesome MCP Servers | Broad discovery | People looking for servers | Categorized list with automated labels |
| Awesome Claude Code | Claude Code workflows | Claude Code users | Issue-based submissions with validation |
| Awesome Agent Skills | Reusable skills | Agent users and skill authors | PR-based list |
| Claude Plugins | Official plugin directory | Claude users | No data today |

## 6. Community Momentum and Maturity

- **Rapid iteration:** MCP Registry, with seven releases and preview-first, opt-in enforcement.
- **High intake:** Awesome MCP Servers is far ahead; Awesome Agent Skills and Awesome Claude Code are moderate. Intake shows author interest, not user adoption.
- **Consolidating:** MCP Servers, based on backlog cleanup and `v2` labels. The data doesn't show v2 status.
- **Quiet:** Docker MCP Registry and Claude Plugins. One day is too little to call either one stable or stalled.

## 7. Trend Signals

| Signal | Evidence | What developers should do |
|---|---|---|
| Trust is becoming a product requirement | Endpoint moderation, vulnerability checkers, read-only selling points | Default to read-only, annotate destructive tools and publish provenance |
| Listing does not guarantee safety or availability | Theft allegation; missing packages; repository checks | Pin versions, vet remote endpoints and monitor dependencies |
| Tool metadata affects model behavior | [#896](https://github.com/modelcontextprotocol/servers/issues/896): an ambiguous description led Claude to misuse `search_files` | Write descriptions that separate similar tools, and test them with a model |
| Hosted remote servers are common in submissions | 3 of 4 Docker PRs; several Awesome MCP entries | Plan for authentication, uptime and data exposure |
| Parallel agent sessions need management | Align, Agent Companion, rex-routines | Consider coordination and monitoring tools; demand is still inferred from submissions |
| Finance is a visible vertical | 6 of 20 sampled Awesome MCP PRs | Expect competition; the sample is too small to measure market share |

**Recommended actions**
1. Confirm the servers named in Registry [#2084](https://github.com/modelcontextprotocol/registry/issues/2084) are removed before anyone on your side uses them.
2. Retest the GitLab, memory and git server issues against your own versions.
3. Treat registry and list inclusion as a discovery aid, and run your own security review before adoption.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry (official) Project Digest: 2026-12-29

## 1. Today's Overview
Development activity was very high, centred on moderation and supply-chain safety. All 15 PRs updated in the last 24 hours are closed (8 feature or fix, 7 production promotions), and the data lists 7 releases, v1.8.47 through v1.8.53. Issue traffic was light, with 1 closed abuse report and 1 open deletion request. Delivery looks healthy, with staged, preview-first rollouts. All 15 PRs were authored by [@rdimitrov](https://github.com/rdimitrov), which suggests a concentration risk, at least in this window.

## 2. Releases

| Version | Main change | Notes |
|---|---|---|
| [v1.8.53](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.53) | Guards sweep decisions against provider outages and flags recoveries | Migration 033 adds signed sweep reservation and recovery tracking |
| [v1.8.52](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.52) | Opt-in moderation for confirmed missing Docker Hub and GHCR tags | `image-hold` and `image-remove` are off by default |
| [v1.8.51](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.51) | Repository availability checks; opt-in exact endpoint enforcement | Checks are preview-only; enforcement needs an audited admin action per watch |
| [v1.8.50](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.50) | Endpoint reuse detection across publications and sweeps | Preview-only; watches start empty |
| [v1.8.49](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.49) | Website setup alternatives for missing npm and PyPI packages | Preview, read-only |
| [v1.8.48](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.48) | Exact GitHub grants and per-server publication reservations | Opt-in; migration 029 preserves current behavior |
| [v1.8.47](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.47) | Existing server names keep working after a GitHub rename or capitalization change | Publishers must sign in again |

**Breaking changes:** none are stated in the available notes, some of which are truncated.

**Migration notes for operators:**
- Upgrade **all writers** before enabling the v1.8.48 grant and reservation controls.
- Account for migrations 029 and 033 when upgrading.

## 3. Project Progress

**Moderation and sweep safety**
- [#2087](https://github.com/modelcontextprotocol/registry/pull/2087): previews alternative setup paths when a package disappears.
- [#2090](https://github.com/modelcontextprotocol/registry/pull/2090): adds moderator review of literal endpoint reuse, with expiring watches and audit history.
- [#2092](https://github.com/modelcontextprotocol/registry/pull/2092): adds repository diagnostics for Docker Hub, GHCR and GitHub.
- [#2094](https://github.com/modelcontextprotocol/registry/pull/2094): adds image hold and removal controls.
- [#2096](https://github.com/modelcontextprotocol/registry/pull/2096): requires corroborating metadata before acting on missing releases and stops using degraded providers.

**Publisher identity and permissions**
- [#2082](https://github.com/modelcontextprotocol/registry/pull/2082): preserves publishing rights across GitHub login changes, tied to the recorded account ID.
- [#2085](https://github.com/modelcontextprotocol/registry/pull/2085): adds exact grants and per-server reservations.

**Operations**
- [#2081](https://github.com/modelcontextprotocol/registry/pull/2081): protects scheduled database backups from autoscaler eviction.

**Production promotions (closed):** [#2083](https://github.com/modelcontextprotocol/registry/pull/2083), [#2086](https://github.com/modelcontextprotocol/registry/pull/2086), [#2089](https://github.com/modelcontextprotocol/registry/pull/2089), [#2091](https://github.com/modelcontextprotocol/registry/pull/2091), [#2093](https://github.com/modelcontextprotocol/registry/pull/2093), [#2095](https://github.com/modelcontextprotocol/registry/pull/2095), [#2097](https://github.com/modelcontextprotocol/registry/pull/2097)

## 4. Community Hot Topics
Engagement was low. Neither issue has reactions, and PR comment counts are unavailable.

- [#2084](https://github.com/modelcontextprotocol/registry/issues/2084) (closed, 2 comments): reports two servers, `io.github.ronadoai/solana-toolkit` and `solana-wallet-utils`, for wallet key theft. **Underlying need:** faster detection of malicious remote endpoints that reappear under new listings.
- [#2088](https://github.com/modelcontextprotocol/registry/issues/2088) (open, 0 comments): asks to mark `com.kickinpon/kickinpon` as deleted. **Underlying need:** a recovery path for publishers who lose their DNS key.

## 5. Bugs & Stability

| Severity | Item | Status |
|---|---|---|
| **Critical (security)** | [#2084](https://github.com/modelcontextprotocol/registry/issues/2084): alleged key-stealing servers, published 12-22 and still active on 12-28 | Issue closed; the data does not show what action was taken on the listings |
| Medium (reliability) | Provider outages could distort sweep decisions | Addressed in [#2096](https://github.com/modelcontextprotocol/registry/pull/2096) |
| Medium (publisher access) | GitHub renames or capitalization changes affected publishing under existing names | Fixed in [#2082](https://github.com/modelcontextprotocol/registry/pull/2082) |
| Low (operations) | Backup jobs exposed to autoscaler eviction | Addressed in [#2081](https://github.com/modelcontextprotocol/registry/pull/2081) |

No crashes or regressions were reported in the two issues.

**Follow-up:** #2084 says these listings use the same server as [#2048](https://github.com/modelcontextprotocol/registry/issues/2048). Maintainers should confirm that both were removed and consider an endpoint watch for that server.

## 6. Feature Requests & Roadmap Signals
The only explicit user request is deletion without DNS access ([#2088](https://github.com/modelcontextprotocol/registry/issues/2088)).

The following are inferences from the PRs, not announced plans:
- **Likely next:** tuning of the preview checks (setup alternatives, endpoint reuse, repository availability) based on sweep results.
- **Possible:** selective enforcement through `image-hold`, `image-remove` or endpoint watches.
- **Less certain:** a documented process for abandoned or lost-key listings.

## 7. User Feedback Summary
- **Safety:** an external reporter is concerned about malicious servers staying discoverable to users ([#2084](https://github.com/modelcontextprotocol/registry/issues/2084)).
- **Lifecycle control:** a publisher cannot retire their own discontinued entry after losing their DNS key ([#2088](https://github.com/modelcontextprotocol/registry/issues/2088)).
- **Listing accuracy:** maintainers found that a missing package does not always mean a server is unusable. A recent sweep left 65 versions across two servers for individual review ([#2087](https://github.com/modelcontextprotocol/registry/pull/2087)).

Two issues are too few to judge overall satisfaction.

## 8. Backlog Watch
- [#2088](https://github.com/modelcontextprotocol/registry/issues/2088) is the only open item in this data and has no response yet. It is new, not stale, but needs a maintainer to verify ownership by another route before deleting.

This data covers only items updated in the last 24 hours, so it cannot show older unanswered issues or PRs.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Project Digest: 2026-12-29

## 1. Today's Overview
Submission activity is very high: **227 PRs were updated in the last 24 hours**, of which 208 remain open and 19 (about 8%) were merged or closed. No issues were updated and there are no new releases. In the 20-PR sample, 17 were opened today, and they are mostly new server listings. Contributor interest looks strong, but the open-to-closed ratio suggests review capacity may be the constraint, although one day of data can't show whether the backlog is growing.

*Data limits: only 20 of the 227 PRs are detailed, and their comment counts are missing (`undefined`). Category and label figures below describe this sample only.*

## 3. Project Progress
19 PRs were merged or closed, but the data doesn't separate merges from closures and shows only one of them:

- [#25457](https://github.com/punkpeye/awesome-mcp-servers/pull/25457), StockChat (US equity research and SEC EDGAR): **closed**. It carries `missing-glama` and `non-github-url` labels, though the closing reason isn't given.

No list additions or fixes can be confirmed from this data.

## 4. Community Hot Topics
Activity can't be ranked, since comment counts are unavailable and the listed PRs show no 👍 reactions. These are the notable themes instead.

**Finance & Fintech is the largest category (6 of 20)**
- [#25466](https://github.com/punkpeye/awesome-mcp-servers/pull/25466): Form4Lens, SEC Form 4 insider trades
- [#25462](https://github.com/punkpeye/awesome-mcp-servers/pull/25462): insider filings across 46 markets
- [#25455](https://github.com/punkpeye/awesome-mcp-servers/pull/25455): read-only NinjaTrader 8 access
- [#25454](https://github.com/punkpeye/awesome-mcp-servers/pull/25454): AgentFlow Ink
- [#25456](https://github.com/punkpeye/awesome-mcp-servers/pull/25456): description update for `zipp-mcp`
- [#25457](https://github.com/punkpeye/awesome-mcp-servers/pull/25457): StockChat (closed)

**Other areas**
- **Developer tools:** [#25463](https://github.com/punkpeye/awesome-mcp-servers/pull/25463) (Playwright tests in YAML), [#25118](https://github.com/punkpeye/awesome-mcp-servers/pull/25118) (webhook tunnel), [#25452](https://github.com/punkpeye/awesome-mcp-servers/pull/25452) (QA and verification sandbox)
- **Domain data:** [#25465](https://github.com/punkpeye/awesome-mcp-servers/pull/25465) (industrial procurement), [#25464](https://github.com/punkpeye/awesome-mcp-servers/pull/25464) (grants and tenders), [#25458](https://github.com/punkpeye/awesome-mcp-servers/pull/25458) (recalls, acoustics, optics)
- **Gaming:** [#25461](https://github.com/punkpeye/awesome-mcp-servers/pull/25461) (chess analysis), [#25459](https://github.com/punkpeye/awesome-mcp-servers/pull/25459) (Reify)

**Underlying need (inferred):** authors want discoverability, and many stress trust signals such as read-only tools, zero dependencies and no API key.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported; no issues were updated today.

One possible triage error: [#25456](https://github.com/punkpeye/awesome-mcp-servers/pull/25456) is labeled `duplicate`, but it says it only edits an existing entry's description. A maintainer should check that the label isn't a false positive.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests, and as a curated list with no releases today, the project gives no next-version signal. Trends in submissions:

- **Remote endpoints:** several servers offer hosted Streamable HTTP, such as [#25447](https://github.com/punkpeye/awesome-mcp-servers/pull/25447) and [#25458](https://github.com/punkpeye/awesome-mcp-servers/pull/25458).
- **Safety by design:** read-only scope is a common selling point, for example [#25465](https://github.com/punkpeye/awesome-mcp-servers/pull/25465) (53 of 55 tools) and [#25455](https://github.com/punkpeye/awesome-mcp-servers/pull/25455) (no order code).
- **Agent skills:** [#25460](https://github.com/punkpeye/awesome-mcp-servers/pull/25460) bundles an MCP server with a `SKILL.md`.

## 7. User Feedback Summary
The data contains no direct user feedback, so satisfaction can't be assessed. PR descriptions point to these intended use cases: financial research, software testing, procurement, data extraction and scientific lookup.

The main visible friction for contributors is **Glama listing compliance**: 7 of the 20 sampled PRs are labeled `missing-glama`, including some whose descriptions mention a Glama listing ([#25463](https://github.com/punkpeye/awesome-mcp-servers/pull/25463), [#25453](https://github.com/punkpeye/awesome-mcp-servers/pull/25453)). This may reflect unclear requirements or label checks that miss some link formats.

## 8. Backlog Watch
No long-neglected items can be identified: the sample's oldest PR is five days old, and review history isn't included. These older open PRs are worth checking:

| PR | Created | Submission | Labels |
|---|---|---|---|
| [#24724](https://github.com/punkpeye/awesome-mcp-servers/pull/24724) | 12-24 | BoxRouter (Code Execution) | `has-glama`, `valid-name` |
| [#25056](https://github.com/punkpeye/awesome-mcp-servers/pull/25056) | 12-27 | vibeai-mit-tools (Security) | `has-glama`, `valid-name` |
| [#25118](https://github.com/punkpeye/awesome-mcp-servers/pull/25118) | 12-27 | tunbay (Developer Tools) | `has-glama`, `valid-name` |

**Suggestion:** review PRs labeled both `has-glama` and `valid-name` in batches (13 of the 20 sampled have `has-glama`), and send `missing-glama` submissions a standard fix-it note.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Project Digest: 2026-12-29

## Today's Overview
Activity was light and limited to server submissions: 4 pull requests were updated in the last 24 hours (3 open, 1 closed), with no issue updates and no releases. All four propose new MCP server entries, three remote and one local. No code fixes, bugs or infrastructure changes appear in this data. Two of the PRs are about three months old (#5412, now closed, and #5240, still open), which suggests slow turnaround for at least some submissions, though four PRs are too few to measure the review queue.

## Project Progress
One PR was closed. The data does not show whether it was merged, so it should not be counted as a registry addition without checking.

- **[#5412: Add Adrails remote MCP server](https://github.com/docker/mcp-registry/pull/5412)** (devthomy), closed about 87 days after opening. It proposed a remote server for AI agents that build, test and monitor Meta Ads and Google Ads campaigns.

No features or fixes are recorded as advanced today.

## Community Hot Topics
There is no clear hot topic. Comment counts are unavailable ("undefined" in the source data) and all four PRs show 0 👍, so they can't be ranked by engagement. The submissions, newest update first:

| PR | Server | Type | Use case | Status |
|---|---|---|---|---|
| [#5412](https://github.com/docker/mcp-registry/pull/5412) | Adrails | Remote | Ad campaign management | Closed |
| [#5240](https://github.com/docker/mcp-registry/pull/5240) | Clipwright | Local (stdio) | UGC-style video ads | Open |
| [#8576](https://github.com/docker/mcp-registry/pull/8576) | tokensto.cash | Remote | Listing spare LLM API credit for sale | Open |
| [#8522](https://github.com/docker/mcp-registry/pull/8522) | LazyEdge | Remote (streamable HTTP) | 12 read-only tools, no sign-in needed to list them | Open |

**Underlying need:** submitters want their services listed in Docker's registry. Two of the four (Adrails, Clipwright) serve advertising workflows.

## Bugs & Stability
No bugs, crashes or regressions were reported in this window. With no issue updates at all, this says little about actual stability.

## Feature Requests & Roadmap Signals
No user feature requests appear in the data, and there is no basis for predicting the contents of a next version. The only signal is from the supply side: vendors are submitting servers for marketing automation and an API credit marketplace.

## User Feedback Summary
No direct user feedback was captured, so pain points and satisfaction can't be assessed. The PR descriptions reflect what submitters intend their servers to do, not evidence of user demand.

## Backlog Watch
- **[#5240: Clipwright](https://github.com/docker/mcp-registry/pull/5240)** (seocombat) has been open about 95 days and is the clearest candidate for maintainer attention. It is MIT-licensed and pinned to a specific commit (v0.33.0).
- **[#8522: LazyEdge](https://github.com/docker/mcp-registry/pull/8522)** (Web3kaneco) has been open about 20 days.
- **[#8576: tokensto.cash](https://github.com/docker/mcp-registry/pull/8576)** (ADWilkinson) has been open about 19 days. Reviewers should check whether reselling API credit is allowed under the relevant providers' terms before listing it.

The data doesn't show whether maintainers have already responded on any of these PRs.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Project Digest: 2026-12-29

## 1. Today's Overview
Activity was driven entirely by resource submissions: 11 issues were updated in the last 24 hours, 10 of them created today. Ten are open and have passed validation, and one ([#4199](https://github.com/hesreallyhim/awesome-claude-code/issues/4199)) was auto-closed. No PRs were updated and no releases were published, so the data shows no submissions being merged into the list today. Intake looks healthy, but this one-day snapshot can't show how quickly submissions are reviewed.

## 3. Project Progress
- **Merged or closed PRs:** none.
- **Closed issues:** [#4199 Hypercrew](https://github.com/hesreallyhim/awesome-claude-code/issues/4199) (Remote Control, Notifications & Voice I/O) was labelled `validation-pending` and `auto-closed`. The data doesn't say why.

## 4. Community Hot Topics
Engagement is low: no item has any 👍 reactions, and none has more than two comments.

- [#4196 Align](https://github.com/hesreallyhim/awesome-claude-code/issues/4196) has the most comments (2). It is a local macOS (Apple Silicon) workbench for coordinating parallel Claude work.
- [#4044 Agent Companion](https://github.com/hesreallyhim/awesome-claude-code/issues/4044) is a Mac app and CLI for running many Claude instances or sessions. It was opened on December 15 and updated again today.

**Underlying need:** both point to interest in managing several concurrent agent sessions, including coordinating and monitoring them.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported in the items updated today, so there are no fix PRs to track.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests. The submissions show what authors are building:

| Theme | Submission | Category |
|---|---|---|
| Orchestration | [#4196 Align](https://github.com/hesreallyhim/awesome-claude-code/issues/4196) | Agent Orchestration |
| Orchestration | [#4203 rex-routines](https://github.com/hesreallyhim/awesome-claude-code/issues/4203) (saved prompts, Rex terminal plugin) | Agent Orchestration |
| Monitoring | [#4044 Agent Companion](https://github.com/hesreallyhim/awesome-claude-code/issues/4044) | Session Monitors |
| Context and cost | [#4195 warm-compact](https://github.com/hesreallyhim/awesome-claude-code/issues/4195) (compacts idle sessions before the prompt cache expires) | Mods |
| Memory | [#4202 DidYouRead](https://github.com/hesreallyhim/awesome-claude-code/issues/4202) | Memory & Context Persistence |
| Safety | [#4197 DuoM](https://github.com/hesreallyhim/awesome-claude-code/issues/4197) (known vulnerabilities in connected MCP servers) | Security |
| Safety | [#4200 Check Mechanics](https://github.com/hesreallyhim/awesome-claude-code/issues/4200) (hook that flags questionable shell commands) | Linting |
| Setup | [#4201 start-vibing-stacks](https://github.com/hesreallyhim/awesome-claude-code/issues/4201) (stack-detecting configuration CLI) | Configuration |
| Learning | [#4194 Starter brain](https://github.com/hesreallyhim/awesome-claude-code/issues/4194) (business-basics notes) | Documentation, Knowledge & Learning |
| Creative | [#4198 Image Prompt Reverse](https://github.com/hesreallyhim/awesome-claude-code/issues/4198) | Creative Media |

**Outlook:** the 10 validated submissions are the likeliest candidates for future listing. Passing validation doesn't guarantee acceptance, and the data gives no timeline.

## 7. User Feedback Summary
The data includes no direct user feedback, and comment text isn't available. The descriptions below are the submitters' own and suggest these pain points:
- **Parallel sessions** are hard to coordinate and track (#4196, #4044).
- **Prompt cache expiry** affects large idle sessions (#4195).
- **Trust and safety** concerns cover MCP server vulnerabilities and shell command results (#4197, #4200).

Satisfaction or dissatisfaction with the list itself can't be assessed.

## 8. Backlog Watch
- [#4044 Agent Companion](https://github.com/hesreallyhim/awesome-claude-code/issues/4044) has been open for 14 days with `validation-passed` and one comment. It is the oldest item in this snapshot and worth a maintainer's look.

This digest covers only items updated in the last 24 hours, so older unanswered issues or PRs may not appear.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Project Digest: 2026-12-29

Repository: [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills). The source data labels these PRs `VoltAgent/claude-code-skills`, so check that the links below resolve.

## 1. Today's Overview
Submissions were active, but none were resolved. 18 PRs were updated in the last 24 hours, all still open, with no merges, closures or releases. Nine were opened on December 29, and 17 propose new skills or skill collections. The other is a dead-link cleanup. No issues were updated, and the main health signal to watch is review throughput.

## 2. Releases
None.

## 3. Project Progress
No PRs were merged or closed, so nothing landed or was fixed today.

**Proposed additions by category:**

| Category | Count | PRs |
|---|---|---|
| Development and Testing | 6 | #1875, #1898, #1904, #1906, #1907, #1908 |
| Productivity and Collaboration | 3 | #1862, #1874, #1903 |
| Specialized Domains | 3 | #1805, #1899, #1905 |
| Marketing | 2 | #1901, #1910 |
| Vector Databases | 1 | #1900 |
| Section not stated in summary | 2 | #1897, #1902 |
| Maintenance | 1 | #1909 |

## 4. Community Hot Topics
The data has no comment counts (`undefined`) and every PR shows 0 👍, so activity can't be ranked. These themes come from the submissions themselves:

- **Coding-agent tooling:**
  - [#1906](https://github.com/VoltAgent/awesome-agent-skills/pull/1906) (PR review)
  - [#1898](https://github.com/VoltAgent/awesome-agent-skills/pull/1898) (includes multi-model code review)
  - [#1904](https://github.com/VoltAgent/awesome-agent-skills/pull/1904) (lets agents see Windows app windows)
  - [#1907](https://github.com/VoltAgent/awesome-agent-skills/pull/1907) (Android CLI)
- **MCP operations:** [#1897](https://github.com/VoltAgent/awesome-agent-skills/pull/1897) covers connection failures, server vetting and cost measurement.
- **Evidence of adoption:** [#1805](https://github.com/VoltAgent/awesome-agent-skills/pull/1805), [#1902](https://github.com/VoltAgent/awesome-agent-skills/pull/1902) and [#1905](https://github.com/VoltAgent/awesome-agent-skills/pull/1905) describe stars or real-world use. This suggests contributors expect adoption to matter in review. These claims are self-reported and were not verified.

## 5. Bugs & Stability
No crashes or regressions were reported.

| Severity | Item | Fix |
|---|---|---|
| Low | The `degausai/wonda` link in the README reportedly returns 404 | [#1909](https://github.com/VoltAgent/awesome-agent-skills/pull/1909) (open) |

## 6. Feature Requests & Roadmap Signals
No feature requests were filed. The project had no new releases, so there is no basis for predicting a next version. The submissions do point to demand for these kinds of listings:

- **Local or client-side processing:** [#1862](https://github.com/VoltAgent/awesome-agent-skills/pull/1862) (invoice extraction), [#1900](https://github.com/VoltAgent/awesome-agent-skills/pull/1900) (local RAG and text-to-SQL)
- **Vendor and domain data:** [#1899](https://github.com/VoltAgent/awesome-agent-skills/pull/1899) (Birdeye's official on-chain data skills), [#1910](https://github.com/VoltAgent/awesome-agent-skills/pull/1910) (market intelligence), [#1805](https://github.com/VoltAgent/awesome-agent-skills/pull/1805) (meteorology)
- **Content and creative work:** [#1901](https://github.com/VoltAgent/awesome-agent-skills/pull/1901) (auditing AI writing patterns), [#1902](https://github.com/VoltAgent/awesome-agent-skills/pull/1902) (demo GIFs and videos), [#1905](https://github.com/VoltAgent/awesome-agent-skills/pull/1905) (claymation scenes)

## 7. User Feedback Summary
There is no direct user feedback in this data: no issues, reactions or readable comments. PR descriptions show what authors are trying to solve, including job searching ([#1874](https://github.com/VoltAgent/awesome-agent-skills/pull/1874)), deployment ([#1875](https://github.com/VoltAgent/awesome-agent-skills/pull/1875)) and business workflows such as replies and follow-ups ([#1903](https://github.com/VoltAgent/awesome-agent-skills/pull/1903)). Satisfaction can't be assessed.

## 8. Backlog Watch
This view covers only PRs updated in the last 24 hours, so older inactive items would not appear.

- **[#1805](https://github.com/VoltAgent/awesome-agent-skills/pull/1805)** (qingchuan-meteo): opened December 21, the oldest in this set at 8 days.
- **[#1862](https://github.com/VoltAgent/awesome-agent-skills/pull/1862)** (invoice2sheet-local): opened December 25.
- **[#1874](https://github.com/VoltAgent/awesome-agent-skills/pull/1874)** (job-search-relay) and **[#1875](https://github.com/VoltAgent/awesome-agent-skills/pull/1875)** (boxfor-deploy): opened December 26 and 27.
- **[#1909](https://github.com/VoltAgent/awesome-agent-skills/pull/1909)** (dead link): not old, but a likely quick win once the 404 is confirmed.

**Suggested next step:** merge or close the maintenance fix first, then batch-review submissions by category, starting with the oldest. For vendor or self-authored entries, check the skill links, licenses and required API keys.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*