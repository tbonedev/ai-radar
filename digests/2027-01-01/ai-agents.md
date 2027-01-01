# MCP Ecosystem Digest 2027-01-01

> Issues: 8 | PRs: 0 | Projects covered: 7 | Generated: 2027-01-01 15:32 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest: 2027-01-01

## 1. Today's Overview
Activity was moderate and limited to issues: 8 were updated in the last 24 hours (7 open, 1 closed), with no PR updates and no releases. Four are bug reports about correctness or data safety, three in the Git server and one in the Memory server. Three are automated dependency-maintenance items, and one is a closed enhancement for the Everything server. The bug reports are specific, citing versions or source commits, but the data shows no fix PR activity for them yet. One day of data, on a public holiday in many places, is too little to indicate a trend.

## 2. Releases
None.

## 3. Project Progress
- **Merged or closed PRs:** none.
- **Closed issue:** [#6040](https://github.com/modelcontextprotocol/servers/issues/6040) asked to replace the Everything server's fixed 350 ms delay before `syncRoots` with a hook on the `initialized` event (`v2/main`). The data does not show how it was resolved or which change, if any, closed it.

## 4. Community Hot Topics
No item has any 👍 reactions, so comment count is the only engagement signal.

| Item | Comments | Topic |
|---|---|---|
| [#6072](https://github.com/modelcontextprotocol/servers/issues/6072) | 5 | `git_log` date filtering can omit commits |
| [#6071](https://github.com/modelcontextprotocol/servers/issues/6071) | 5 | `git_show` drops mode-only changes |
| [#6065](https://github.com/modelcontextprotocol/servers/issues/6065) | 3 | `git_commit` race with other git processes |
| [#6073](https://github.com/modelcontextprotocol/servers/issues/6073) | 3 | Memory saves not synced to disk |
| [#6040](https://github.com/modelcontextprotocol/servers/issues/6040) | 3 | Startup timing in the Everything server |

**Underlying need:** these reports ask for tool results that agents can trust. A successful response should mean the data is complete and the write is safe.

## 5. Bugs & Stability
The severity ranking is my assessment from the titles and summaries. I did not reproduce these bugs, and none carries a severity label in the data.

| Rank | Severity | Issue | Impact | Fix PR |
|---|---|---|---|---|
| 1 | High | [#6065](https://github.com/modelcontextprotocol/servers/issues/6065) (Git) | A commit made concurrently by another git process can be dropped or undone. Reported on 2026.12.25 and `v2/main` | None seen |
| 2 | High | [#6073](https://github.com/modelcontextprotocol/servers/issues/6073) (Memory 2.2.4) | A save that reported success can be lost on power failure | None seen |
| 3 | Medium | [#6072](https://github.com/modelcontextprotocol/servers/issues/6072) (Git) | `git_log` with `start_timestamp` can silently omit a matching ancestor when commit timestamps go backwards | None seen |
| 4 | Medium | [#6071](https://github.com/modelcontextprotocol/servers/issues/6071) (Git) | `git_show` omits an executable-bit change, which could mislead code review | None seen |

**Dependency advisories** (filed by automation, severity not stated in the data):
- [#6070](https://github.com/modelcontextprotocol/servers/issues/6070): bump `minimatch` to 11.0.25 (2 advisories)
- [#6074](https://github.com/modelcontextprotocol/servers/issues/6074): bump `@isaacs/nonrecursive-glob-match` to 1.1.11 (1 advisory)

## 6. Feature Requests & Roadmap Signals
- No new open feature requests appear in today's data.
- [#6075](https://github.com/modelcontextprotocol/servers/issues/6075), the monthly dependency refresh, and both advisory issues target `v2/main`.
- **Likely next-version candidates (speculative):** the two dependency bumps and the monthly refresh. A fix for #6065 would also be a reasonable priority because of its data-integrity impact. No release timeline is given.

## 7. User Feedback Summary
- **Shared repositories:** #6065 points to a risk when the Git server works in a repository that another git process is also writing to.
- **Persistent memory:** #6073 shows an expectation that a successful save survives a crash or power loss.
- **History and review accuracy:** #6072 and #6071 concern incomplete output that an agent might accept as complete.
- **Satisfaction:** the data contains no explicit praise or complaint beyond the bug reports themselves.

## 8. Backlog Watch
- **No long-unanswered items can be identified.** The data covers only items updated in the last 24 hours, and the oldest was created on 2026-12-27.
- **Needs triage:** [#6065](https://github.com/modelcontextprotocol/servers/issues/6065) and [#6073](https://github.com/modelcontextprotocol/servers/issues/6073) should be checked for maintainer acknowledgement. Comment counts alone don't show whether a maintainer has replied.
- **Awaiting first comment:** [#6074](https://github.com/modelcontextprotocol/servers/issues/6074) and [#6075](https://github.com/modelcontextprotocol/servers/issues/6075), both automated and newly filed.

---

## Cross-Ecosystem Comparison

# MCP and Agent Tooling: Cross-Project Comparison, 2027-01-01

## 1. Ecosystem Overview
These seven projects cover the tooling layer around AI agents (reference servers, registries, catalogs, plugins and skills) rather than personal assistant applications. Most visible activity is supply-side: the two largest awesome lists account for 197 of 216 updated PRs (91%). Engineering signals center on trust, meaning correct tool results, safe writes, vetted listings and well-behaved processes. This is a single holiday-period snapshot, so it shows current activity, not trends in momentum.

## 2. Activity Comparison
Counts are items updated in the last 24 hours. "Closed" PRs include merged ones and, where the data doesn't separate them, rejected ones. Health scores are my judgment from shipping or triage activity and visible unresolved risk.

| Project | Issues | PRs (open / closed) | Releases | Health (/10) | Main factor | Confidence |
|---|---|---|---|---|---|---|
| MCP Registry | 2 | 15 (2 / 13) | 5 | **8** | Active delivery; abuse report unanswered; work concentrated in one author | Medium |
| Awesome Agent Skills | 0 | 50 (7 / 43) | None | **7** | High closure rate; acceptance rate unknown | Low |
| MCP Servers | 8 | 0 | None | **6** | Specific bug reports, no fix PRs seen | Low |
| Awesome MCP Servers | 0 | 147 (136 / 11) | None | **6** | Strong supply; possible review pressure | Low |
| Docker MCP Registry | 0 | 4 (3 / 1) | None | **5** | Open PRs are 27–44 days old | Low |
| Claude Plugins | 3 | 0 | None | **4** | Process leak open for 120 days | Low |
| Awesome Claude Code | 1 | 0 | None | **n/a** | Too little data to score | n/a |

## 3. MCP Servers' Position

**Role and advantages**
- It is the core reference in this set: runnable server code, whereas the Registry is a discovery service and the others are mainly catalogs or plugin collections.
- Its reports are detailed, citing versions or source commits, which gives maintainers a concrete starting point.

**Technical approach**

| | MCP Servers | Peers |
|---|---|---|
| Focus | Tool behavior (Git, Memory, Everything) | Registry: publishing, validation, operations. Catalogs: listing and review |
| Typical risk | Data loss or incomplete output | Suspicious or stale listings, review delay |
| Delivery today | No PRs or releases | Registry shipped 5 releases |

**Community size:** the digests contain no stars, contributor counts or downloads, so size can't be compared. By daily activity, MCP Servers has the most issues (8) but far fewer updated items than Awesome MCP Servers (147), Agent Skills (50) or the Registry (17).

**Priority:** triage [#6065](https://github.com/modelcontextprotocol/servers/issues/6065) (concurrent commits can be lost) and [#6073](https://github.com/modelcontextprotocol/servers/issues/6073) (saves not synced to disk). Reference code is likely to be copied, so these patterns could spread.

## 4. Shared Technical Focus Areas

| Need | Projects and evidence |
|---|---|
| **Trust and security vetting** | Registry: abuse report [#2130](https://github.com/modelcontextprotocol/registry/issues/2130), scan receipts [#1404](https://github.com/modelcontextprotocol/registry/pull/1404). Awesome MCP: rug-pull detection [#25898](https://github.com/punkpeye/awesome-mcp-servers/pull/25898). Agent Skills: config auditing (#1817, #1943). MCP Servers: dependency advisories (#6070, #6074) |
| **Runtime reliability** | MCP Servers: Git and Memory integrity (#6065, #6071–#6073). Claude Plugins: orphaned processes [#5745](https://github.com/anthropics/claude-plugins-official/issues/5745). Registry: stalled workers and rollouts (#2138, #2143) |
| **Remote access and auth** | Docker: 3 of 4 submissions are remote, 2 use OAuth 2.1. Registry: OAuth preview (#2131). Awesome MCP: hosted endpoints (#25900, #25890, #25891) |
| **Constrained agent actions** | Awesome MCP: read-only tools (#23179, #25834, #25893). Docker: read-only tools (#8572). Agent Skills: phone-based approval (#1853) |
| **Listing lifecycle** | Registry: defunct-domain deletion [#2142](https://github.com/modelcontextprotocol/registry/issues/2142), migration previews (#2136). Awesome MCP: replacement submission (#25896) |
| **Review capacity** | Awesome MCP: 136 open PRs among those updated. Docker: ageing submissions |

Catalog evidence mostly reflects what submitters are building, not proven user demand.

## 5. Differentiation Analysis

| Project | Feature focus | Target users | Architecture or model |
|---|---|---|---|
| MCP Servers | Reference tools | Server developers, integrators | Server implementations |
| MCP Registry | Publishing, validation, discovery | Publishers, downstream catalogs | Hosted API with namespace verification |
| Docker MCP Registry | Catalog of containerized and remote servers | Docker users, server authors | PR-based submissions |
| Claude Plugins | Official plugins | Claude Code users | Plugins, some running local processes |
| Awesome MCP Servers | Broad server directory | Developers seeking tools | Community-curated list |
| Awesome Claude Code | Claude Code resources | Claude Code users | Issue-based submissions |
| Awesome Agent Skills | Agent skills | Agent users and skill authors | PR-curated list |

## 6. Community Momentum and Maturity

| Tier | Projects | Reading |
|---|---|---|
| **Rapidly iterating** | MCP Registry | The only project with releases |
| **High intake** | Awesome MCP Servers, Awesome Agent Skills | Heavy submissions; Agent Skills closed 86% of updated PRs, Awesome MCP 7.5% |
| **Moderate** | MCP Servers | Issue activity without visible code movement |
| **Quiet** | Docker MCP Registry, Claude Plugins, Awesome Claude Code | Low activity today |

"Quiet" should not be read as "stable". Judging maturity would need several weeks of data.

## 7. Trend Signals

| Signal | What agent developers can do |
|---|---|
| A successful tool response may hide incomplete or unsafe results | Test for silent omissions, concurrent writers and crash durability |
| An `active` listing is not a safety guarantee | Vet publishers, pin versions and detect schema changes after approval |
| Local plugin processes can outlive their sessions | Add exit handling that survives a stalled event loop, and monitor for orphans |
| Submissions lean toward remote servers and OAuth | Plan for token handling and endpoint outages |
| Read-only and approval-gated designs recur | Default to least privilege; require approval for spending, posting or device control |
| Catalog supply is high and vetting capacity is uncertain | Treat catalogs as discovery sources and run your own evaluation |

**Data caveats:** the Awesome MCP Servers digest details 20 of 147 PRs, and Agent Skills 20 of 50. The Agent Skills PR records name a different repository (`claude-code-skills`), so verify its PR references before publishing. Bug severity and the #2130 abuse claim have not been independently verified.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry (official) Project Digest: 2027-01-01

## 1. Today's Overview

Activity was **very high on the maintainer side and light on the community side**: 5 releases and 15 updated PRs (13 closed or merged, 2 open), against 2 updated issues. Work centred on registry hygiene (sweep notices, repository migration previews), limits on outbound probes, publisher login tooling and rollout resilience. Most PRs, including all the release promotions, were authored by `rdimitrov`, so delivery appears concentrated in one contributor. Both open issues concern listings that should probably no longer be active, one of them an abuse report, and neither had comments in this snapshot.

## 2. Releases

The release notes provided are truncated, and none of the visible text declares a breaking change.

| Version | Changes | Operator and publisher notes |
|---|---|---|
| [v1.8.68](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.68) | Keeps all distinct publisher notices from the bounded sweep samples | Publishers listed after the first 100 notices could previously miss warnings. Validation still shows up to five per server. |
| [v1.8.67](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.67) | Distinguishes verified GitHub username changes from possible ownership transfers | Unknown ownership and identity conflicts still require review |
| [v1.8.66](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.66) | Previews repository migrations and replacement listings under the same namespace | Administrators can review suggested deprecations after two qualifying sweeps |
| [v1.8.65](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.65) | Separates website code examples from prose; rejects invalid search text | `/v0/servers` and `/v0.1/servers` now return HTTP 400 for some input. [PR #2133](https://github.com/modelcontextprotocol/registry/pull/2133) identifies invalid UTF-8 and embedded NUL in search. |
| [v1.8.64](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.64) | Shares probe request limits across replicas; adds a read-only OAuth preview | **Includes database migration 036** (short-lived reservation table) |

**Migration notes:**
- Self-hosters upgrading across v1.8.64 should account for migration 036.
- API clients that send malformed search strings should expect HTTP 400 from v1.8.65.

## 3. Project Progress

**Features and fixes**
- [#2144](https://github.com/modelcontextprotocol/registry/pull/2144): keeps publisher notices across the full sweep sample
- [#2139](https://github.com/modelcontextprotocol/registry/pull/2139): recognizes verified GitHub username changes
- [#2136](https://github.com/modelcontextprotocol/registry/pull/2136): previews repository migrations and shows sweep notices during online validation
- [#2133](https://github.com/modelcontextprotocol/registry/pull/2133): fixes website command parsing and search input validation
- [#2131](https://github.com/modelcontextprotocol/registry/pull/2131): bounds outbound probes and previews OAuth-protected MCP alternatives
- [#2140](https://github.com/modelcontextprotocol/registry/pull/2140): adds `--print-record` to DNS and HTTP publisher login

**Reliability and observability**
- [#2138](https://github.com/modelcontextprotocol/registry/pull/2138): hardens gateway workers and adds a phased Grafana ingress split
- [#2143](https://github.com/modelcontextprotocol/registry/pull/2143): keeps the Registry serving during compact staging rollouts
- [#2135](https://github.com/modelcontextprotocol/registry/pull/2135): counts domain authentication failures by stage and proof format

**Production promotions**
- Closed: [#2132](https://github.com/modelcontextprotocol/registry/pull/2132) (v1.8.64), [#2134](https://github.com/modelcontextprotocol/registry/pull/2134) (v1.8.65), [#2137](https://github.com/modelcontextprotocol/registry/pull/2137) (v1.8.66), [#2141](https://github.com/modelcontextprotocol/registry/pull/2141) (v1.8.67)
- Open: [#2145](https://github.com/modelcontextprotocol/registry/pull/2145) (v1.8.68)

## 4. Community Hot Topics

No item stands out by engagement. Both issues have 0 comments and 0 reactions, and PR comment counts are not available in this data. The items below are ranked by significance.

- [Issue #2130](https://github.com/modelcontextprotocol/registry/issues/2130): abuse report on 10 `io.github.turnazeynep081/*` servers. **Need:** downstream catalogs that ingest the Registry want timely takedowns of suspicious listings.
- [Issue #2142](https://github.com/modelcontextprotocol/registry/issues/2142): deletion request for `ai.imarda/imarda`. **Need:** a way to retire listings when the domain that proved ownership is gone.
- [PR #1404](https://github.com/modelcontextprotocol/registry/pull/1404): optional security-scan receipt `_meta` extension. **Need:** a standard way to attach security evidence to listings. It follows design discussion in #1273.

## 5. Bugs & Stability

| Severity | Item | Fix status |
|---|---|---|
| **High (security)** | [#2130](https://github.com/modelcontextprotocol/registry/issues/2130): 10 servers reportedly tied to a lookalike Heleket invoice domain, all `active` on 31 December at about 21:00 UTC. The claim is the reporter's and has not been verified here. | No fix PR or response visible |
| **High (availability)** | A stalled gateway worker caused 941 client errors per 1,000 attempts in a one-worker staging test | Addressed by [#2138](https://github.com/modelcontextprotocol/registry/pull/2138) (closed) |
| **Medium** | [#2142](https://github.com/modelcontextprotocol/registry/issues/2142): listing points to a shut-down service on a parked domain | Needs maintainer action |
| **Medium** | Later publishers could miss all sweep warnings | Fixed in [#2144](https://github.com/modelcontextprotocol/registry/pull/2144), v1.8.68 |
| **Low** | Website checks misread prose such as "npx is missing" as a package; invalid search text was not rejected | Fixed in [#2133](https://github.com/modelcontextprotocol/registry/pull/2133), v1.8.65 |

## 6. Feature Requests & Roadmap Signals

Neither issue updated today is an explicit feature request, so these are inferences.

- **Likely next in production:** v1.8.68, through [#2145](https://github.com/modelcontextprotocol/registry/pull/2145).
- **Possible near-term work:**
  - OAuth support moving beyond preview
  - Repository migration previews leading to administrator-applied deprecations
- **Potential need:** a recovery or deletion path for publishers who lose their verification domain ([#2142](https://github.com/modelcontextprotocol/registry/issues/2142)).
- **Less certain:** security-scan receipts ([#1404](https://github.com/modelcontextprotocol/registry/pull/1404)). The PR is still open, and nothing here indicates when it might merge.

## 7. User Feedback Summary

- **Downstream consumers** use the Registry as a catalog source and cross-check it against OSV ([#2130](https://github.com/modelcontextprotocol/registry/issues/2130)). An `active` status on a suspicious server is their concern.
- **Lifecycle management** is a pain point: [#2142](https://github.com/modelcontextprotocol/registry/issues/2142) says the requester cannot delete the listing because namespace verification depended on the now-defunct domain.
- **Publisher onboarding** is being smoothed by [#2140](https://github.com/modelcontextprotocol/registry/pull/2140), which provides the DNS or HTTPS record before the first login.
- The data is too thin to judge overall satisfaction.

## 8. Backlog Watch

- [PR #1404](https://github.com/modelcontextprotocol/registry/pull/1404): open since 29 June 2026 (about six months) and updated today. It needs a clear maintainer decision on the v1 extension.
- [Issue #2130](https://github.com/modelcontextprotocol/registry/issues/2130): recent, but **should be triaged first** because of the potential user harm.
- [Issue #2142](https://github.com/modelcontextprotocol/registry/issues/2142): new and awaiting an administrator, since the requester reports being unable to act.

This digest covers only items updated in the last 24 hours, so it is not a full backlog audit.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers: Project Digest, 2027-01-01

## 1. Today's Overview
Submission activity is high: 147 PRs were updated in the last 24 hours, with no issue updates and no releases. Of those PRs, 136 (92.5%) remain open and 11 (7.5%) were merged or closed, which points to a review queue that may be under pressure, though one day of data can't show a trend. In the 20 PRs sampled, Finance & Fintech (5) and Security (4) are the most common categories. Contributor interest looks strong, but review throughput is the main health indicator to watch.

*Scope: details below cover only the 20 PRs provided, out of 147. Comment counts were unavailable.*

## 2. Project Progress
11 PRs were merged or closed today, but the data doesn't separate the two, and only one appears in the sample:

- [#25895](https://github.com/punkpeye/awesome-mcp-servers/pull/25895), PerpWiki MCP (Finance & Fintech): **closed**. It carried `missing-glama` and `non-github-url` labels. These may explain the closure, but no reason is given.

No merged additions can be confirmed from this data.

## 3. Community Hot Topics
Comment counts are missing and the sampled PRs show no 👍 reactions, so popularity can't be ranked. These are notable for their content:

| PR | Submission | Underlying need |
|---|---|---|
| [#25898](https://github.com/punkpeye/awesome-mcp-servers/pull/25898) | sievewire: runtime firewall and rug-pull detector | Detecting tool schemas that change after approval |
| [#17325](https://github.com/punkpeye/awesome-mcp-servers/pull/17325) | pgsafe-mcp: PostgreSQL/SQLite guard | Read-only database access with PII redaction |
| [#25818](https://github.com/punkpeye/awesome-mcp-servers/pull/25818) | atillayalcin-ai-os: security and governance | Stateless governance tooling |
| [#21187](https://github.com/punkpeye/awesome-mcp-servers/pull/21187) | Cohorra: 20 read-only quant tools | Market risk analysis without write access |
| [#25329](https://github.com/punkpeye/awesome-mcp-servers/pull/25329) | Orvado: AI video and image generation | Media generation with visible pricing |

## 4. Bugs & Stability
No bugs, crashes or regressions were reported, as there were no issue updates. This reflects an absence of reports, not a verified clean state.

## 5. Feature Requests & Roadmap Signals
There are no explicit feature requests. The project is a curated list with no releases today, so "next version" predictions don't really apply. These themes in new submissions are inferred signals:

- **Agent security:** [#25898](https://github.com/punkpeye/awesome-mcp-servers/pull/25898), [#25897](https://github.com/punkpeye/awesome-mcp-servers/pull/25897) (agentshield), [#25716](https://github.com/punkpeye/awesome-mcp-servers/pull/25716) (Sumlator, web intelligence filed under Security), [#25818](https://github.com/punkpeye/awesome-mcp-servers/pull/25818)
- **Read-only design:** [#23179](https://github.com/punkpeye/awesome-mcp-servers/pull/23179) (Agent Ward), [#25834](https://github.com/punkpeye/awesome-mcp-servers/pull/25834) (Rattear), [#25893](https://github.com/punkpeye/awesome-mcp-servers/pull/25893) (Airframes)
- **Hosted remote endpoints:** [#25900](https://github.com/punkpeye/awesome-mcp-servers/pull/25900) (Brevily), [#25890](https://github.com/punkpeye/awesome-mcp-servers/pull/25890) (cmo-decision), [#25891](https://github.com/punkpeye/awesome-mcp-servers/pull/25891) (iShine B2B)

## 6. User Feedback Summary
The data contains no direct user feedback. The following use cases come from submitters' own descriptions, which are unverified:

- **Safety before action:** pre-trade checks for Solana swaps ([#23179](https://github.com/punkpeye/awesome-mcp-servers/pull/23179)).
- **Cost awareness:** tracking free tiers of AI APIs ([#25789](https://github.com/punkpeye/awesome-mcp-servers/pull/25789)).
- **Web access for agents:** local access routing ([#25892](https://github.com/punkpeye/awesome-mcp-servers/pull/25892)).

**Contributor friction:** 4 of the 20 sampled PRs are labeled `missing-glama` ([#25900](https://github.com/punkpeye/awesome-mcp-servers/pull/25900), [#25898](https://github.com/punkpeye/awesome-mcp-servers/pull/25898), [#25894](https://github.com/punkpeye/awesome-mcp-servers/pull/25894), [#25895](https://github.com/punkpeye/awesome-mcp-servers/pull/25895)). The Glama listing requirement may be a common stumbling point.

## 7. Backlog Watch
These are the oldest open PRs in the sample. All were updated today and carry `has-glama` and `valid-name`, so they are good candidates for maintainer review. The data doesn't show whether maintainers have already responded.

| PR | Submission | Age |
|---|---|---|
| [#17325](https://github.com/punkpeye/awesome-mcp-servers/pull/17325) | pgsafe-mcp (Databases) | 70 days |
| [#21187](https://github.com/punkpeye/awesome-mcp-servers/pull/21187) | Cohorra (Finance) | 32 days |
| [#22854](https://github.com/punkpeye/awesome-mcp-servers/pull/22854) | opuas-mcp (Sports) | 19 days |
| [#23179](https://github.com/punkpeye/awesome-mcp-servers/pull/23179) | Agent Ward (Finance) | 17 days |

Also worth checking: [#25896](https://github.com/punkpeye/awesome-mcp-servers/pull/25896) (fpl-context-mcp) says it replaces #15152, so that older PR should be closed if it's still open.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Project Digest: 2027-01-01

## 1. Today's Overview
Activity was light: 4 pull requests were updated in the last 24 hours (3 open, 1 closed), with no issue updates and no releases. All 4 PRs propose adding an MCP server, so the visible work is catalog growth rather than changes to registry tooling or fixes. Three of the four are remote servers (SkillTotal, Lanesra, Deframer), and one serves its content from inside a container (laravel-mcp-companion). The 3 open PRs are 27 to 44 days old, which may point to a review queue, though this small sample can't establish it.

## 2. Releases
No new releases.

## 3. Project Progress
One PR was closed. The data does not say whether it was merged, so it should not yet be counted as a catalog addition.

- [#8572: Add SkillTotal (remote)](https://github.com/docker/mcp-registry/pull/8572), by pezhik, closed 22 days after opening. It proposes a streamable HTTP server with no sign-in or API key, offering two read-only tools: `check_component` and `check_components`.

No features or fixes to the registry itself appear in today's data.

## 4. Community Hot Topics
Comment counts are unavailable and all 4 PRs have no 👍 reactions, so they can't be ranked by engagement. The open submissions, oldest first:

| PR | Server | Type | Apparent need |
|---|---|---|---|
| [#7329](https://github.com/docker/mcp-registry/pull/7329) | laravel-mcp-companion | Documentation inside the container | Version-specific Laravel docs (6.x to 13.x) and first-party service docs for coding assistants |
| [#7864](https://github.com/docker/mcp-registry/pull/7864) | deframer-remote | Remote, OAuth 2.1 | Converting published Framer sites into TypeScript or static HTML projects |
| [#8294](https://github.com/docker/mcp-registry/pull/8294) | Lanesra | Remote, OAuth 2.1 | Visibility into AI answer engines such as ChatGPT and Perplexity |

## 5. Bugs & Stability
No bugs, crashes or regressions were reported in the last 24 hours, and no fix PRs appear. With no issue activity at all, this is not strong evidence of stability.

## 6. Feature Requests & Roadmap Signals
There are no user feature requests in today's data. The submissions suggest some directions, though four PRs are too few to call a trend:

- **Remote servers:** 3 of 4 submissions use Streamable HTTP.
- **Authentication:** [#8294](https://github.com/docker/mcp-registry/pull/8294) and [#7864](https://github.com/docker/mcp-registry/pull/7864) use OAuth 2.1 with PKCE, while [#8572](https://github.com/docker/mcp-registry/pull/8572) needs no credentials.
- **Developer tooling:** Laravel documentation and Framer-to-code conversion both target development workflows.

The next catalog additions could include any of the three open PRs. The data shows no review status or approvals, so there is no basis for predicting which will land first. There were also no releases to indicate a versioned roadmap.

## 7. User Feedback Summary
No direct user feedback is available, so satisfaction and pain points can't be assessed. The use cases above come from contributors' own descriptions of their servers and don't demonstrate user demand.

## 8. Backlog Watch
These open PRs merit a maintainer check. All were updated within the last two days, but the data does not show who updated them or whether a maintainer has responded.

| PR | Opened | Age | Last updated |
|---|---|---|---|
| [#7329: laravel-mcp-companion](https://github.com/docker/mcp-registry/pull/7329) | 2026-11-18 | 44 days | 2027-01-01 |
| [#7864: deframer-remote](https://github.com/docker/mcp-registry/pull/7864) | 2026-11-28 | 34 days | 2026-12-31 |
| [#8294: Lanesra](https://github.com/docker/mcp-registry/pull/8294) | 2026-12-05 | 27 days | 2026-12-31 |

[#7329](https://github.com/docker/mcp-registry/pull/7329) is the first to check, as it has been open longest.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (official) Project Digest: 2027-01-01

## 1. Today's Overview

Activity was very low: 3 issues updated in the last 24 hours (2 open, 1 closed), with no PR updates and no new releases. The one substantive item is [#5745](https://github.com/anthropics/claude-plugins-official/issues/5745), a resource leak in the `telegram` plugin where orphaned processes accumulate and consume CPU. The other two issues, [#7468](https://github.com/anthropics/claude-plugins-official/issues/7468) and [#7467](https://github.com/anthropics/claude-plugins-official/issues/7467), have empty summaries and non-descriptive titles, so they appear to be noise. This one-day snapshot, around the New Year holiday, is too small to judge the project's overall health.

## 3. Project Progress

No pull requests were merged, closed or updated, so the data shows no features or fixes advancing today.

The one closed issue, [#7467](https://github.com/anthropics/claude-plugins-official/issues/7467), is titled with an external repository URL. It may be a misdirected plugin submission and does not indicate engineering progress.

## 4. Community Hot Topics

**[#5745: telegram: orphaned `server.ts` processes accumulate and burn CPU](https://github.com/anthropics/claude-plugins-official/issues/5745)** (6 comments, 1 👍)

This is the only issue with any discussion or reactions. The underlying need is reliable process lifecycle management for users who run several Claude Code sessions concurrently on one host: plugin servers should exit when their parent session does.

## 5. Bugs & Stability

No new, clearly described bugs were opened. One existing bug was updated.

| Severity | Issue | Details | Fix PR |
|---|---|---|---|
| High (my assessment) | [#5745](https://github.com/anthropics/claude-plugins-official/issues/5745) | Orphaned `bun server.ts` processes in the `telegram` plugin | None seen in today's data |

Figures from the reporter:
- **Process count:** 27 of 31 live processes were orphaned (about 87%).
- **Age:** the oldest was 6.8 days old.
- **CPU:** together they used 131.7% on a 2-core machine, roughly two thirds of its total capacity.
- **Suspected design weakness:** the title says all four shutdown paths share one event loop. This suggests that a stalled or starved loop could disable every path at once.

A safeguard that does not depend on that event loop, such as an external watchdog, is worth evaluating. That is my suggestion based on the title and truncated summary; I have not reviewed the code or the full thread.

## 6. Feature Requests & Roadmap Signals

No feature requests appear in today's data, and there is no basis for predicting what the next version will contain. A fix for [#5745](https://github.com/anthropics/claude-plugins-official/issues/5745) would be a reasonable priority, but nothing shows that one is scheduled.

## 7. User Feedback Summary

- **Pain point:** leftover `telegram` plugin processes steadily consume CPU on a small host ([#5745](https://github.com/anthropics/claude-plugins-official/issues/5745)).
- **Use case:** several concurrent Claude Code sessions on a shared or long-running machine.
- **Satisfaction:** the data contains one detailed complaint and no positive feedback, which is not enough to gauge overall sentiment.

## 8. Backlog Watch

- **[#5745](https://github.com/anthropics/claude-plugins-official/issues/5745):** open for 120 days (since 2026-09-03). It needs maintainer triage if that has not happened; the data does not show whether any of the 6 comments came from maintainers.
- **[#7468](https://github.com/anthropics/claude-plugins-official/issues/7468):** titled only "J", with no comments. It is a candidate for closure as invalid after a quick check.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Project Digest: 2027-01-01

Source: [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)

## Today's Overview

Activity was very low in the last 24 hours: one issue was updated, with no PR updates and no new releases. That issue, a resource submission for "Option Desk" ([#3589](https://github.com/hesreallyhim/awesome-claude-code/issues/3589)), is now closed. No bugs or regressions appear in the data. A single day's snapshot isn't enough to judge overall project health or activity trends.

## Project Progress

No PRs were merged or closed.

The one closed item is [#3589: [Resource]: Option Desk](https://github.com/hesreallyhim/awesome-claude-code/issues/3589):
- **Submitter:** Iman
- **Category:** Documentation, Knowledge & Learning > Data Visualization
- **Resource:** [Iman/agent-driven-options-desk-and-skills](https://github.com/Iman/agent-driven-options-desk-and-skills), described as a Claude Code plugin with eight skills (the rest of the description is truncated)
- **Labels:** `resource-submission`, `validation-passed`
- **Timeline:** opened 2026-11-10, last updated 2026-12-31

The data doesn't show whether the resource was added to the list. `validation-passed` and a closed state don't by themselves confirm acceptance.

## Community Hot Topics

There was no notable discussion. [#3589](https://github.com/hesreallyhim/awesome-claude-code/issues/3589) has 1 comment and no 👍 reactions, and the comment's content isn't included.

The submission suggests some interest in listing domain-specific plugins, here options and financial data visualization. One submission is too little to call it a trend.

## Bugs & Stability

No bugs, crashes or regressions appear in today's data, and there are no related fix PRs.

## Feature Requests & Roadmap Signals

No feature requests were updated today. The data gives no basis for predicting what will be in a next version.

## User Feedback Summary

There is no direct feedback on satisfaction or pain points. The only use case visible is an author seeking to have a Claude Code plugin listed.

## Backlog Watch

No long-unanswered issues or PRs can be identified, because the data covers only items updated in the last 24 hours. A separate query of open items, sorted by oldest update, would be needed to assess the backlog.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills: Project Digest, 2027-01-01

**Repository:** [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)

> **Data notes**
> - PR records name the repo `VoltAgent/claude-code-skills`. The links below assume the PR numbers belong to `awesome-agent-skills`, so check them before publishing.
> - Comment counts are `undefined`, so PRs can't be ranked by discussion.
> - "Closed" is not split into merged and rejected.
> - Only 20 of the 50 updated PRs are detailed: all 7 open ones and 13 of the 43 merged or closed.

## 1. Today's Overview
PR activity was **high**, with 50 PRs updated in the last 24 hours, 43 of them merged or closed and 7 still open. No issues were updated and no releases were published. The visible PRs are submissions of skills to the curated list. The figures suggest active triage, but without merge status they don't show how many skills were accepted.

## 3. Project Progress
The data doesn't confirm that any of these were merged. The 13 closed PRs shown cover these areas:

| Area | PRs |
|---|---|
| Developer tooling and infrastructure | [#1843 runcrate](https://github.com/VoltAgent/awesome-agent-skills/pull/1843) (cloud GPUs), [#1817 riglint](https://github.com/VoltAgent/awesome-agent-skills/pull/1817) (agent config auditing), [#1873 phone-cli](https://github.com/VoltAgent/awesome-agent-skills/pull/1873) (iOS and Android control), [#1812 pressplot](https://github.com/VoltAgent/awesome-agent-skills/pull/1812) (charts) |
| Data and context | [#1900 local-rag-text2sql-duckdb](https://github.com/VoltAgent/awesome-agent-skills/pull/1900), [#1932 watch](https://github.com/VoltAgent/awesome-agent-skills/pull/1932) (video understanding) |
| Productivity and writing | [#1826 claude-ghost-writer](https://github.com/VoltAgent/awesome-agent-skills/pull/1826), [#1815 career-centre](https://github.com/VoltAgent/awesome-agent-skills/pull/1815) |
| Marketing and media | [#1854 postkey-mcp](https://github.com/VoltAgent/awesome-agent-skills/pull/1854), [#1934 image-text-edit-planner](https://github.com/VoltAgent/awesome-agent-skills/pull/1934) |
| Specialized domains | [#1864 dubai-property-skills](https://github.com/VoltAgent/awesome-agent-skills/pull/1864), [#1931 porelab-inci-checker](https://github.com/VoltAgent/awesome-agent-skills/pull/1931), [#1829 mozhenzhen](https://github.com/VoltAgent/awesome-agent-skills/pull/1829) |

## 4. Community Hot Topics
Comment data is missing and the listed PRs show no 👍 reactions. These open PRs are notable for their content:

- [#1853 Pushary](https://github.com/VoltAgent/awesome-agent-skills/pull/1853): lets an agent ask a question on your phone and wait for the answer. **Need:** human approval when you're away from the terminal.
- [#1943 agentshunt](https://github.com/VoltAgent/awesome-agent-skills/pull/1943): an auditing skill that cites npm downloads, an MCP Registry listing and a Glama score. **Need:** ways to show a submission is trustworthy.
- [#1942 miaoyan](https://github.com/VoltAgent/awesome-agent-skills/pull/1942): an official skill for a Markdown app with about 8.9k stars. **Need:** established apps want agents to handle their formats correctly.
- [#1941 model-migrate-flagos](https://github.com/VoltAgent/awesome-agent-skills/pull/1941): five related AI infrastructure skills in one PR, although the title names one.

Popularity figures come from the submitters and weren't independently checked.

## 5. Bugs & Stability
No bugs, crashes or regressions appear in today's data.

## 6. Feature Requests & Roadmap Signals
There are no feature requests, and no basis for predicting a next release. Submissions point to these areas of supply:

- **Agent oversight and auditing:** #1853, #1943, #1817
- **Agents acting on external systems:** phones (#1873), GPU instances (#1843), social publishing (#1854)
- **Local-first tools:** #1942, #1900, [#1833 creative-workshop](https://github.com/VoltAgent/awesome-agent-skills/pull/1833)
- **Multi-model orchestration:** [#1939 minhas-skills](https://github.com/VoltAgent/awesome-agent-skills/pull/1939)

Skills that spend money, post publicly or control devices may deserve closer security review before listing.

## 7. User Feedback Summary
The data contains no direct user feedback, so satisfaction can't be assessed. The PR descriptions are authors' pitches. The use cases they describe include remote approvals, auditing agent setups, property fee calculations and cosmetic ingredient checks.

## 8. Backlog Watch
No long-neglected items are visible. These are the oldest open PRs shown, and the data doesn't say whether a maintainer has replied:

| PR | Opened | Age | Last update |
|---|---|---|---|
| [#1833 creative-workshop](https://github.com/VoltAgent/awesome-agent-skills/pull/1833) | 2026-12-23 | 9 days | 2026-12-31 |
| [#1853 Pushary](https://github.com/VoltAgent/awesome-agent-skills/pull/1853) | 2026-12-24 | 8 days | 2027-01-01 |

The other open PRs were created on December 31 or January 1: [#1939](https://github.com/VoltAgent/awesome-agent-skills/pull/1939), [#1940 publish-to-duomika](https://github.com/VoltAgent/awesome-agent-skills/pull/1940), #1941, #1942 and #1943.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*