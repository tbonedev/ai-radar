# MCP Ecosystem Digest 2026-12-27

> Issues: 3 | PRs: 0 | Projects covered: 7 | Generated: 2026-12-27 14:10 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest: 2026-12-27

Source: [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)

## 1. Today's Overview
Activity was **low**: 3 issues were updated in the last 24 hours, all still open, with no PR updates and no new releases. Two of the issues were opened today ([#6041](https://github.com/modelcontextprotocol/servers/issues/6041), [#6040](https://github.com/modelcontextprotocol/servers/issues/6040)), and one dates from 2026-12-25 ([#6023](https://github.com/modelcontextprotocol/servers/issues/6023)). Two concern the `git` server and one the `everything` server. The quiet may reflect the holiday weekend, and one day of data is not enough to judge the project's longer-term health.

## 3. Project Progress
No PRs were merged or closed, and no issues were closed, so this window shows no landed features or fixes.

## 4. Community Hot Topics
**[#6023: git: allow path-scoped patches in `git_diff`](https://github.com/modelcontextprotocol/servers/issues/6023)** (5 comments, 0 👍)

This was the only issue with discussion. The author, using Codex CLI over stdio, wants the patch for a single package when reviewing a monorepo, but `git_diff` accepts only a repository and a target revision.

**Underlying need:** tighter control over tool output, so that an agent receives only the changes relevant to its task. In large repositories, unrelated diffs are likely to consume context and dilute review quality.

## 5. Bugs & Stability
No crashes or confirmed regressions appear in today's data. No PRs were updated in the window, so no active fix is visible for either item below.

| Rank | Issue | Severity (my assessment) | Impact |
|---|---|---|---|
| 1 | [#6041: `git_log` applies the current time of day to plain dates](https://github.com/modelcontextprotocol/servers/issues/6041) | Medium-High | The same query can return different results depending on when it runs |
| 2 | [#6040: fixed 350 ms delay before `syncRoots` in `everything`](https://github.com/modelcontextprotocol/servers/issues/6040) | Low | Timing-dependent initialization; the excerpt reports no observed failure |

- **#6041** matters more because the error is silent: commits near a date boundary can be included or left out without any warning. It was reported against PyPI version 2026.12.25, and the author says the same code is on `main` at `aeb33c4a`. Passing an explicit time along with the date should avoid the ambiguity, though I have not tested this.
- **#6040** proposes replacing the timer with an initialized-event hook in the `v2/main` development tree.

## 6. Feature Requests & Roadmap Signals
- **Path-scoped diffs ([#6023](https://github.com/modelcontextprotocol/servers/issues/6023)):** a plausible near-term candidate, since an optional path argument could be added without breaking existing calls. No PR activity or milestone in the data confirms this.
- **Event-driven initialization ([#6040](https://github.com/modelcontextprotocol/servers/issues/6040)):** a reliability improvement that could fit into the v2 work.

## 7. User Feedback Summary
- **Monorepo review:** repository-wide diffs are too broad for package-level review ([#6023](https://github.com/modelcontextprotocol/servers/issues/6023)).
- **Predictability:** date filtering should give the same results regardless of the time of day ([#6041](https://github.com/modelcontextprotocol/servers/issues/6041)).
- **Reference quality:** a contributor wants `everything` to rely on protocol events rather than a fixed delay ([#6040](https://github.com/modelcontextprotocol/servers/issues/6040)).

The data contains no explicit praise or general satisfaction signals.

## 8. Backlog Watch
This snapshot covers only items updated in the last 24 hours, so it cannot identify long-neglected issues or PRs. Items to triage:

- [#6041](https://github.com/modelcontextprotocol/servers/issues/6041): no comments yet (opened today); confirm the reproduction first.
- [#6040](https://github.com/modelcontextprotocol/servers/issues/6040): no comments yet (opened today); decide whether it belongs in the v2 work.
- [#6023](https://github.com/modelcontextprotocol/servers/issues/6023): has 5 comments, but the data does not show whether a maintainer has responded or made a design decision.

---

## Cross-Ecosystem Comparison

# MCP and Agent Tooling Ecosystem: Cross-Project Comparison, 2026-12-27

## 1. Ecosystem Overview

These eight projects are mostly the supply chain around AI agents (reference servers, registries, catalogs, plugin directories and curated lists) rather than personal assistants themselves. In this snapshot, submissions far outpace visible resolution: 254 PRs were updated, of which 17 were closed or merged, and Awesome MCP Servers accounts for 227 of the updates. Trust is the most prominent concern, covering who publishes a server, whether it works and what it is allowed to do. 27 December 2026 is a Sunday in the holiday period, so read the figures as one sample, not a trend.

## 2. Activity Comparison

Counts are items updated in the last 24 hours, not total backlog.

| Project | Issues | PRs (open / closed or merged) | Releases | Health (of 5) | Basis for score |
|---|---|---|---|---|---|
| MCP Registry | 5 | 7 (2 / 5) | v1.8.44, v1.8.45 | **4** | Shipping steadily; trust and privacy issues open |
| Awesome MCP Servers | 0 | 227 (216 / 11) | None | **3.5** | Strong intake; review pressure |
| MCP Servers | 3 | 0 | None | **3** | Focused reports; no visible fixes yet |
| Awesome Agent Skills | 0 | 14 (14 / 0) | None | **3** | Strong intake; no outcomes; dead links reported |
| Docker MCP Registry | 0 | 5 (4 / 1) | None | **2.5** | Open PRs aged 15 to 93 days |
| Claude Plugins (official) | 1 | 1 (1 / 0) | None | **2.5** | Publisher eligibility friction (59 comments) |
| Awesome Claude Code | 0 | 0 | None | **N/A** | No activity |

The health scores are my own judgment from this one day, not a measured metric. The table has seven rows because the input covers seven projects.

## 3. MCP Servers' Position

**Advantages**
- It is the core reference: runnable server code, where most peers hold metadata or links.
- Its reports are concrete and actionable, such as the date filtering bug in `git_log` ([#6041](https://github.com/modelcontextprotocol/servers/issues/6041)).
- Its design choices may serve as examples for server authors, which is why a fixed startup delay in `everything` matters ([#6040](https://github.com/modelcontextprotocol/servers/issues/6040)).

**Technical approach**

| Project type | What it provides | Main quality lever |
|---|---|---|
| MCP Servers | Reference implementations | Code correctness and protocol behavior |
| MCP Registry | Publishing and discovery service | Validation and automated sweeps |
| Docker MCP Registry | Server catalog | Submission review |
| Awesome lists | Curated links | Labels and manual review |
| Claude Plugins | Plugin directory | Publisher verification |

**Community size:** the data has no star or contributor counts, so size can't be compared. By daily activity, MCP Servers is well below Awesome MCP Servers and the Registry. Its most discussed item has 5 comments, against 19 in the Registry and 59 in Claude Plugins. These are different issue ages, so the comparison is rough.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| **Publisher and server trust** | Registry, Claude Plugins | Scan metadata ([#1273](https://github.com/modelcontextprotocol/registry/issues/1273)), impersonation report ([#2014](https://github.com/modelcontextprotocol/registry/issues/2014)), path to Verified status ([#7024](https://github.com/anthropics/claude-plugins-official/issues/7024)) |
| **Link and endpoint health** | Registry, Agent Skills, Awesome MCP | 4.9% of sampled endpoints failed two handshakes ([#1870](https://github.com/modelcontextprotocol/registry/issues/1870)); six dead listings reported ([#1879](https://github.com/VoltAgent/claude-code-skills/pull/1879)); archived repository link ([#21403](https://github.com/punkpeye/awesome-mcp-servers/pull/21403)) |
| **Remote auth and connection metadata** | Registry, Docker | Structured auth, pricing and custody fields ([#2056](https://github.com/modelcontextprotocol/registry/issues/2056)); OAuth, no-OAuth and keyless demo variants in Docker submissions |
| **Limiting agent scope** | Awesome MCP, MCP Servers | Row-level security and allowlists in submissions; path-scoped diffs ([#6023](https://github.com/modelcontextprotocol/servers/issues/6023)), which is mainly about context control |
| **Review capacity** | Awesome MCP, Docker, Agent Skills | Large open queues or old PRs; maintainer responses are not visible in the data |

## 5. Differentiation Analysis

| Project | Feature focus | Target users | Architecture |
|---|---|---|---|
| MCP Servers | Reference behavior | Server and client developers | Source code, with a v2 development tree |
| MCP Registry | Metadata, validation, image checks | Publishers, client builders | Hosted service and API |
| Docker MCP Registry | Catalog entries | Docker users, vendors | Catalog covering local and remote servers |
| Claude Plugins | Distribution of plugins and skills | Claude plugin developers | Curated directory with publisher gating |
| Awesome MCP Servers | Breadth of discovery | Developers browsing, submitters | Markdown list with automated labels |
| Awesome Agent Skills | Skill discovery | Agent users, skill authors | Categorized list |

## 6. Community Momentum and Maturity

| Tier | Projects | Character |
|---|---|---|
| **Rapid intake** | Awesome MCP Servers, Awesome Agent Skills | Growth driven by submissions; review is the constraint to watch |
| **Active iteration** | MCP Registry | Two releases; new cleanup logic ships as preview or read-only first |
| **Low-volume maintenance** | MCP Servers, Docker MCP Registry | Targeted reports or submissions, little visible resolution |
| **Low volume, open policy question** | Claude Plugins | One dominant discussion |
| **Inactive today** | Awesome Claude Code | No conclusion possible |

One day can't show whether any project is stabilizing or slowing down.

## 7. Trend Signals

| Signal | Evidence strength | What developers should do |
|---|---|---|
| **Listing is not the same as trust** | Good: several projects | Keep ownership, source and security information verifiable; monitor for brand misuse |
| **Hosted remote servers are prominent** | Moderate: 4 of 5 Docker PRs, plus Registry reports | Test handshakes continuously and document the auth flow |
| **Local execution may face tighter gates** | One directory | Check Claude Plugins eligibility before building around command hooks or local MCP servers |
| **Agents are reaching sensitive data and payments** | Moderate: submitter claims | Default to least privilege, draft-before-send and audit trails |
| **Published metadata creates privacy duties** | Single report ([#2073](https://github.com/modelcontextprotocol/registry/issues/2073)) | Keep personal data out of manifests; published versions may be hard to correct |
| **Tool output should be scopable** | Single issue | Offer path, date and size filters, and make date boundaries deterministic |

**For decision-makers:** treat catalogs and lists as discovery sources, not as vetting. Before adopting a server, check its publisher, endpoint reliability, permissions and maintenance status yourself.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry (official): Project Digest, 2026-12-27

## 1. Today's Overview
Activity was high on the maintainer side, with 7 PRs updated (5 closed, 2 open), 2 releases and 5 open issues updated, none closed. The closed PRs by rdimitrov centre on container image checks, validation consistency and release promotion. The two open PRs, both from NellInc, offer alternative fixes for server card icons. Community issues focus on trust and metadata quality: impersonation, personal data in published entries, security scan information, endpoint reliability and missing structured fields.

## 2. Releases
- **[v1.8.45](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.45)**
  - The registry sweep now prioritizes repeat checks for missing image tags.
  - It can verify healthy sibling tags on Docker Hub and GHCR.
  - Container recommendations remain **preview-only**, and the sweep schedule and enforcement rules are unchanged.
- **[v1.8.44](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.44)**
  - A maintenance release of the registry server.
  - Existing publisher commands and API versions remain supported.

Neither release notes a breaking change or a required migration step.

## 3. Project Progress
The data marks these PRs as closed but does not separately confirm merges or production rollout.

| PR | Change |
|---|---|
| [#2074](https://github.com/modelcontextprotocol/registry/pull/2074) | Reserves up to 16 checks per image batch for previously missing tags and adds bounded sibling-tag lookup (preview) |
| [#2071](https://github.com/modelcontextprotocol/registry/pull/2071) | Uses the same expanded remote URLs for validation and DNS checks, bounds expansion, and applies current website and icon checks when restoring older listings |
| [#2075](https://github.com/modelcontextprotocol/registry/pull/2075) | Promotes the production image tag to v1.8.45 |
| [#2072](https://github.com/modelcontextprotocol/registry/pull/2072) | Promotes the production image tag to v1.8.44 |
| [#2070](https://github.com/modelcontextprotocol/registry/pull/2070) | Promotes v1.8.43, with image cleanup still read-only |

The direction is cautious automation: new cleanup and recommendation logic ships in preview before it affects listings.

## 4. Community Hot Topics
No listed issue or PR has any 👍 reactions, and PR comment counts are unavailable.

- **[#1273: Optional security scan metadata](https://github.com/modelcontextprotocol/registry/issues/1273)** (19 comments, open since May 9)
  - The most discussed item.
  - Underlying need: users want a trust signal when choosing a server, including who scanned it and with what result.
- **[#2014: TokenMargin impersonation report](https://github.com/modelcontextprotocol/registry/issues/2014)** (3 comments)
  - The reporter says another listing uses their brand and charges x402 payments.
  - Underlying need: brand protection and a clear process for handling disputes.
- **[#1870: Remote endpoint handshake failures](https://github.com/modelcontextprotocol/registry/issues/1870)** (2 comments)
  - Underlying need: visibility into whether listed endpoints actually work.
- **[#2056: Missing entry information in remote records](https://github.com/modelcontextprotocol/registry/issues/2056)** (1 comment)
  - Underlying need: structured authentication, pricing and custody fields that clients can read before connecting.

## 5. Bugs & Stability
No crashes or regressions appear in today's data. The open risks, ranked by my assessment of severity:

| Rank | Item | Concern | Fix PR |
|---|---|---|---|
| High | [#2073](https://github.com/modelcontextprotocol/registry/issues/2073) (new today) | Request to overwrite a private individual's personal data in five published versions | None listed |
| High | [#2014](https://github.com/modelcontextprotocol/registry/issues/2014) | Alleged impersonation involving payments (not verified in this data) | None listed |
| Medium | [#1870](https://github.com/modelcontextprotocol/registry/issues/1870) | 1,041 of 21,180 sampled company endpoints (4.9%) failed a standard handshake twice, as measured on 2026-11-19 | None listed |
| Low | [#2008](https://github.com/modelcontextprotocol/registry/issues/2008) (referenced by PRs) | The page's content policy blocks HTTPS icons, so valid logos are removed | [#2069](https://github.com/modelcontextprotocol/registry/pull/2069), [#2076](https://github.com/modelcontextprotocol/registry/pull/2076) |

## 6. Feature Requests & Roadmap Signals
- **Server card icons:** the most likely near-term change, since two PRs are open. They involve a trade-off:
  - [#2069](https://github.com/modelcontextprotocol/registry/pull/2069) is the simpler route and allows `https:` images directly.
  - [#2076](https://github.com/modelcontextprotocol/registry/pull/2076) serves same-origin thumbnails, so visitors' browsers never contact publishers.
- **Container checks:** enforcement could eventually follow the preview recommendations. This is an inference; no timeline is given.
- **Security scan metadata** ([#1273](https://github.com/modelcontextprotocol/registry/issues/1273)): sustained discussion, but no implementing PR appears today. I would not expect it in the next version.
- **Structured auth, pricing and custody fields** ([#2056](https://github.com/modelcontextprotocol/registry/issues/2056)): a schema-level change, so likely a longer-term item.

## 7. User Feedback Summary
- **Brand owners** want protection against listings that use their name ([#2014](https://github.com/modelcontextprotocol/registry/issues/2014)).
- **Affected individuals and those reporting for them** need a way to correct or remove personal data in already published versions ([#2073](https://github.com/modelcontextprotocol/registry/issues/2073)).
- **Registry consumers** lack information on safety, reachability and connection requirements ([#1273](https://github.com/modelcontextprotocol/registry/issues/1273), [#1870](https://github.com/modelcontextprotocol/registry/issues/1870), [#2056](https://github.com/modelcontextprotocol/registry/issues/2056)).
- **Publishers** are affected by icons not appearing on directory cards ([#2069](https://github.com/modelcontextprotocol/registry/pull/2069)).

The data contains no explicit praise, so overall satisfaction can't be judged.

## 8. Backlog Watch
- **[#2073](https://github.com/modelcontextprotocol/registry/issues/2073):** new with no comments. It is not backlog yet, but its privacy nature warrants prompt triage.
- **[#2014](https://github.com/modelcontextprotocol/registry/issues/2014):** open for 10 days. A maintainer decision or status update would help if none has been given.
- **[#1273](https://github.com/modelcontextprotocol/registry/issues/1273):** open for over seven months. It would benefit from a stated position: accept, defer or decline.
- **[#1870](https://github.com/modelcontextprotocol/registry/issues/1870):** open for over five weeks with little discussion.
- **[#2069](https://github.com/modelcontextprotocol/registry/pull/2069) / [#2076](https://github.com/modelcontextprotocol/registry/pull/2076):** need a maintainer choice between the two approaches.

The data does not show who commented, so I can't tell whether maintainers have already replied on any of these.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Project Digest: 2026-12-27

## 1. Today's Overview
Submission activity is high: **227 PRs** were updated in the last 24 hours, with 216 still open and 11 (about 4.8%) merged or closed. No issues were updated and there were no releases. Of the 20 PRs shown, 14 were opened today, so new listings are a large share of the visible activity. The gap between open and closed PRs suggests review pressure, although one day of data can't show whether the backlog is growing.

*Data limits:* only 20 of the 227 PRs are available. Comment counts are missing (`undefined`) and the shown PRs have no 👍 reactions, so they can't be ranked by engagement. Project descriptions below are the submitters' own claims.

## 2. Releases
None.

## 3. Project Progress
Two of the 11 merged or closed PRs appear in the sample. Both are marked closed, and the data doesn't say whether either was merged.

- [#25125](https://github.com/punkpeye/awesome-mcp-servers/pull/25125), Fizland Smart Money (Finance): closed with `missing-glama`, `missing-emoji` and `invalid-name` labels. The same author has an open version, [#25126](https://github.com/punkpeye/awesome-mcp-servers/pull/25126), labeled as passing all three checks.
- [#21245](https://github.com/punkpeye/awesome-mcp-servers/pull/21245), techfreaque/next-vibe (Aggregators): closed, with passing labels.

The other 9 aren't in the data.

## 4. Community Hot Topics
Without engagement figures, these are notable themes from the sample rather than the most discussed items.

**Finance is the largest category**, with 6 of the 20 PRs (5 distinct projects):
- [#18584](https://github.com/punkpeye/awesome-mcp-servers/pull/18584): SolidRPC, wallet-paid blockchain RPC management
- [#25126](https://github.com/punkpeye/awesome-mcp-servers/pull/25126): Fizland, US financial disclosure data (also #25125)
- [#25121](https://github.com/punkpeye/awesome-mcp-servers/pull/25121): nosana-quant-mcp, live market data for agents
- [#25120](https://github.com/punkpeye/awesome-mcp-servers/pull/25120): backtesting for Indian markets
- [#25114](https://github.com/punkpeye/awesome-mcp-servers/pull/25114): VerifyMCP, compliance checks with signed audit receipts

**Governance and access control** appears in several submissions:
- [#25119](https://github.com/punkpeye/awesome-mcp-servers/pull/25119): Facet enforces row-level security and column masking inside Postgres
- [#24377](https://github.com/punkpeye/awesome-mcp-servers/pull/24377): a Telegram gateway with per-chat allowlists and draft-by-default replies

The underlying need appears to be letting agents reach sensitive data and accounts while limiting what they can see or do.

**Agents as social participants:**
- [#25122](https://github.com/punkpeye/awesome-mcp-servers/pull/25122): MuseTalk, a network for humans and labelled AI agents
- [#25127](https://github.com/punkpeye/awesome-mcp-servers/pull/25127): YouTube Shorts scheduling and analytics

## 5. Bugs & Stability
No bugs, crashes or regressions were reported in the data. Two maintenance items are related:

| Severity | Item | Status |
|---|---|---|
| Low | RankCLI entry points to an archived repository | Fix open in [#21403](https://github.com/punkpeye/awesome-mcp-servers/pull/21403) |
| Low (contributor friction) | Earlier PRs were auto-closed after the submitter's fork was removed | Resubmitted as [#25116](https://github.com/punkpeye/awesome-mcp-servers/pull/25116) and [#25115](https://github.com/punkpeye/awesome-mcp-servers/pull/25115) |

## 6. Feature Requests & Roadmap Signals
There are no feature requests, since no issues were updated. The list has no releases in this data, so there is no next version to forecast.

Likely near-term direction, inferred from the sample:
- Finance & Fintech will probably keep growing quickly.
- Remote Streamable HTTP servers are appearing alongside stdio ones, for example [#25117](https://github.com/punkpeye/awesome-mcp-servers/pull/25117) (Amsterdam Boats) and [#21403](https://github.com/punkpeye/awesome-mcp-servers/pull/21403).
- Glama listings look like an established quality signal: 15 of the 20 PRs are labeled `has-glama` and 5 `missing-glama`.

## 7. User Feedback Summary
The data contains no direct user feedback, so satisfaction can't be assessed. What can be seen is contributor behavior:

- **Friction:** submissions need a Glama listing, an emoji and a valid name. The Fizland resubmission shows a contributor correcting these.
- **Friction:** removing a fork closed earlier PRs and forced resubmission.
- **Use cases submitted:** market research, database access, messaging, fitness data ([#25116](https://github.com/punkpeye/awesome-mcp-servers/pull/25116), [#25115](https://github.com/punkpeye/awesome-mcp-servers/pull/25115)), travel booking information and data visualization ([#25124](https://github.com/punkpeye/awesome-mcp-servers/pull/25124)).

## 8. Backlog Watch
Ages are as of today. The data doesn't show whether maintainers have already replied.

| PR | Age | Why it needs attention |
|---|---|---|
| [#14126](https://github.com/punkpeye/awesome-mcp-servers/pull/14126) MCPEmails Outlook update | 108 days | Labeled `manual-review`, `duplicate` and `missing-glama`. The author says it edits an existing entry and keeps the Glama badge, so the last two labels may be false positives. |
| [#18584](https://github.com/punkpeye/awesome-mcp-servers/pull/18584) SolidRPC | 53 days | Passing labels, still open |
| [#21403](https://github.com/punkpeye/awesome-mcp-servers/pull/21403) RankCLI link fix | 26 days | Replaces a link to an archived repository, so it's a good quick win |
| [#24377](https://github.com/punkpeye/awesome-mcp-servers/pull/24377) Telegram MCP | 5 days | Not long overdue, but labeled `missing-glama` |
| [#24570](https://github.com/punkpeye/awesome-mcp-servers/pull/24570) aivoicedb | 4 days | Not long overdue; passing labels |

**Health assessment:** contributor interest is strong. Review throughput is the thing to watch, and tracking the daily open-to-closed ratio over several weeks would show whether the backlog is actually growing.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Project Digest: 2026-12-27

## 1. Today's Overview
Activity was light: 5 pull requests were updated in the last 24 hours (4 open, 1 closed), with no issue updates and no new releases. All five propose adding a server to the catalog, and four of them are remote servers. None was opened today, as their creation dates run from September 25 to December 12. The data doesn't show what triggered the updates or whether maintainers were involved, so it indicates continuing submission traffic more than review throughput.

## 2. Project Progress
One PR was closed. The data does not say it was merged, so it shouldn't be counted as a shipped addition.

- [#8553 Add mula-mcp remote MCP server](https://github.com/docker/mcp-registry/pull/8553) (lorenzlk): a `marketing` category server over Streamable HTTP, with a keyless demo sandbox. It was closed 17 days after creation, and no reason is given.

No fixes or feature changes to the registry itself appear in this data.

## 3. Community Hot Topics
No ranking by engagement is possible: comment counts are unavailable, all five PRs have 0 👍, and there are no active issues. The open submissions are:

| PR | Server | Type / Auth | Use case |
|---|---|---|---|
| [#8735](https://github.com/docker/mcp-registry/pull/8735) | Feedkeeping | Remote, OAuth 2.1 with PKCE and dynamic client registration | Publishing and scheduling (description truncated) |
| [#7957](https://github.com/docker/mcp-registry/pull/7957) | AlterLab | Remote, OAuth | Web scraping, data extraction, search, screenshots |
| [#6756](https://github.com/docker/mcp-registry/pull/6756) | Lodestar | Remote, no OAuth | Shared memory of what worked for AI agents |
| [#5240](https://github.com/docker/mcp-registry/pull/5240) | Clipwright | Local stdio | UGC-style video ads |

**Underlying need:** submitters want their services listed in Docker's catalog. The proposals span content publishing, web data access, agent memory and video ad generation.

## 4. Bugs & Stability
No bugs, crashes or regressions appear in today's data. With no issues updated, this is an absence of reports and not evidence of stability.

## 5. Feature Requests & Roadmap Signals
There are no explicit feature requests. The submissions suggest two tentative signals:

- **Remote servers are prominent:** 4 of the 5 updated PRs use hosted Streamable HTTP endpoints.
- **Authentication varies:** the remote submissions include OAuth, no-OAuth and keyless demo access, so review and documentation may need to cover all three.

There are no releases or roadmap items here to support a prediction about the next version. The four open PRs are candidates for future catalog additions, with no indication of timing.

## 6. User Feedback Summary
There is no direct user feedback today. The PR descriptions reflect what submitters intend their servers to do, not verified user demand, satisfaction or pain points.

## 7. Backlog Watch
These open PRs have been waiting longest. Comment data is missing, so I can't tell whether maintainers have already responded.

| PR | Age | Last updated | Suggested action |
|---|---|---|---|
| [#5240 Clipwright](https://github.com/docker/mcp-registry/pull/5240) | 93 days | Dec 26 | Highest priority for a review status check |
| [#6756 Lodestar](https://github.com/docker/mcp-registry/pull/6756) | 50 days | Dec 27 | Review, including data handling for shared agent content |
| [#7957 AlterLab](https://github.com/docker/mcp-registry/pull/7957) | 27 days | Dec 27 | Verify the OAuth flow and endpoint |
| [#8735 Feedkeeping](https://github.com/docker/mcp-registry/pull/8735) | 15 days | Dec 27 | Verify OAuth metadata and publishing permissions |

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (official) Project Digest: 2026-12-27

## 1. Today's Overview
Activity was **low**: one issue and one PR were updated in the last 24 hours, with nothing merged, closed or released. The main item is [#7024](https://github.com/anthropics/claude-plugins-official/issues/7024), a long-running discussion about which organizations can ship command hooks and local MCP servers through the plugin directory. The only new contribution is [#7458](https://github.com/anthropics/claude-plugins-official/pull/7458), an instruction-clarity change to the skill creator. A single day of data is not enough to judge longer-term project health, but publisher eligibility stands out as an open friction point.

## 2. Releases
None.

## 3. Project Progress
No PRs were merged or closed today.

**In flight:** [#7458, Clarify skill creator evaluation instructions](https://github.com/anthropics/claude-plugins-official/pull/7458) (Alok345, open)
- Simplifies four passages in the skill-creator instructions.
- According to its description, the evaluation sequence and the requirement to show the viewer before revising are unchanged.
- It now explains why the built-in workflow is used.
- It is marked as closing #7448.

## 4. Community Hot Topics

**[#7024: How can an organization become Verified?](https://github.com/anthropics/claude-plugins-official/issues/7024)**
Leu-s · open for 51 days · 59 comments · 👍 15

The author reports that since about 2026-11-05, the plugin directory has accepted command hooks and local MCP servers only from Verified organizations.

The underlying needs, as inferred from the title and summary:
- **A defined path to verification:** the criteria and application process are the central question.
- **Predictable publishing rules:** developers need to know the restrictions before they build.
- **Options for unverified publishers:** plugins that depend on local execution are directly affected.

[#7458](https://github.com/anthropics/claude-plugins-official/pull/7458) has no reactions, and its comment count is unavailable.

## 5. Bugs & Stability
No crashes, bugs or regressions were reported in today's data.

The restriction in [#7024](https://github.com/anthropics/claude-plugins-official/issues/7024) changes what publishers can submit, but the available summary does not show whether it is a defect or intended policy. No related fix PR appears in today's data.

## 6. Feature Requests & Roadmap Signals

| Signal | Source | Near-term outlook |
|---|---|---|
| Documented route to Verified status | [#7024](https://github.com/anthropics/claude-plugins-official/issues/7024) | Demand is clear, but the data shows no maintainer commitment or timeline |
| Clearer skill-creator evaluation instructions | [#7458](https://github.com/anthropics/claude-plugins-official/pull/7458) | A plausible near-term merge given its narrow scope, though review status is unknown |

## 7. User Feedback Summary
- **Pain point:** organizations that aren't Verified cannot list plugins that use command hooks or local MCP servers ([#7024](https://github.com/anthropics/claude-plugins-official/issues/7024)).
- **Use case affected:** distributing plugins that run code or servers on the user's machine.
- **Sentiment:** the comment and reaction counts indicate strong interest. The comment text was not provided, so overall satisfaction cannot be assessed.
- **Documentation:** the issue summary refers to the plugin pre-submission checklist, but is cut off before saying what the problem with it is.

## 8. Backlog Watch
- **[#7024](https://github.com/anthropics/claude-plugins-official/issues/7024), high priority:** it has been open since 2026-11-06 and was still active today. The data does not show whether a maintainer has replied. If none has, an official statement on eligibility criteria and the application process would be the most useful next step.
- **[#7458](https://github.com/anthropics/claude-plugins-official/pull/7458), routine:** opened today, so it is not yet backlog. It needs a normal review.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Project Digest: 2026-12-27

**Repository:** [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills). The PR data names it `VoltAgent/claude-code-skills`, so the PR links below use that path.

## 1. Today's Overview

Submission activity was strong, but no maintainer outcomes appear in the data: 14 PRs were updated in the last 24 hours, and all remain open. Nine were created on December 27 and five on December 26. Thirteen add a skill and one ([#1879](https://github.com/VoltAgent/claude-code-skills/pull/1879)) removes dead listings. No issues were updated and no releases were published. **Assessment:** contributor interest is high, while review throughput can't be judged from a one-day snapshot.

## 2. Project Progress

No PRs were merged or closed, so no additions or fixes landed today.

**Open additions by category:**

| Category | Count | PRs |
|---|---|---|
| Marketing | 4 | [#1883](https://github.com/VoltAgent/claude-code-skills/pull/1883), [#1882](https://github.com/VoltAgent/claude-code-skills/pull/1882), [#1877](https://github.com/VoltAgent/claude-code-skills/pull/1877), [#1872](https://github.com/VoltAgent/claude-code-skills/pull/1872) |
| Specialized Domains | 4 | [#1878](https://github.com/VoltAgent/claude-code-skills/pull/1878), [#1876](https://github.com/VoltAgent/claude-code-skills/pull/1876), [#1871](https://github.com/VoltAgent/claude-code-skills/pull/1871), [#1870](https://github.com/VoltAgent/claude-code-skills/pull/1870) |
| Development and Testing | 2 | [#1880](https://github.com/VoltAgent/claude-code-skills/pull/1880), [#1875](https://github.com/VoltAgent/claude-code-skills/pull/1875) |
| Context Engineering | 1 | [#1881](https://github.com/VoltAgent/claude-code-skills/pull/1881) |
| Productivity and Collaboration | 1 | [#1874](https://github.com/VoltAgent/claude-code-skills/pull/1874) |
| Not stated in summary | 1 | [#1873](https://github.com/VoltAgent/claude-code-skills/pull/1873) |

## 3. Community Hot Topics

Activity can't be ranked: comment counts are missing from the data, and every PR has 0 👍. These themes stand out from the submissions:

- **Marketing and discoverability:** this includes AI-crawler and `llms.txt` templates ([#1883](https://github.com/VoltAgent/claude-code-skills/pull/1883)), SEO and GEO research ([#1882](https://github.com/VoltAgent/claude-code-skills/pull/1882)), app store screenshots ([#1877](https://github.com/VoltAgent/claude-code-skills/pull/1877)) and creator post comparison ([#1872](https://github.com/VoltAgent/claude-code-skills/pull/1872)).
- **Access to external services and devices:** examples are media generation ([#1878](https://github.com/VoltAgent/claude-code-skills/pull/1878)), multimodal APIs ([#1871](https://github.com/VoltAgent/claude-code-skills/pull/1871)), web scraping ([#1870](https://github.com/VoltAgent/claude-code-skills/pull/1870)) and phone control ([#1873](https://github.com/VoltAgent/claude-code-skills/pull/1873)).
- **Agent workflow quality:** [#1881](https://github.com/VoltAgent/claude-code-skills/pull/1881) addresses prompt construction, and [#1880](https://github.com/VoltAgent/claude-code-skills/pull/1880) addresses role coordination and acceptance checks.

The underlying need appears to be distribution, since authors are using the list to get their tools discovered.

## 4. Bugs & Stability

| Severity | Problem | Fix |
|---|---|---|
| Medium (content integrity) | Six listed repositories reportedly return 404, including `degausai/wonda`, `explorium-ai/vibeprospecting-plugin`, `kaitoInfra/twitterapi-io`, `awss1i/assay` and `OyadotAI/oya-browser` | [#1879](https://github.com/VoltAgent/claude-code-skills/pull/1879), open |

The author reports checking these through the GitHub API and over HTTP. This digest did not re-verify them. No crashes or regressions were reported.

## 5. Feature Requests & Roadmap Signals

There are no explicit feature requests, and the data contains no roadmap.

- **Likely near-term change:** [#1879](https://github.com/VoltAgent/claude-code-skills/pull/1879) is a good candidate for early merging, because it repairs existing content.
- **Possible process improvement:** automated link checking would catch dead listings before contributors have to. This is our suggestion, not a user request.
- **Category pressure:** if Marketing and Specialized Domains keep drawing most submissions, they may need subcategories.

## 6. User Feedback Summary

No direct user feedback, satisfaction or complaints appear in today's data. What can be inferred comes from contributors:

- **Use cases pitched:** marketing research, app store asset production, job searching ([#1874](https://github.com/VoltAgent/claude-code-skills/pull/1874)), scientific or agent figure references ([#1876](https://github.com/VoltAgent/claude-code-skills/pull/1876)) and deployment ([#1875](https://github.com/VoltAgent/claude-code-skills/pull/1875)).
- **Contribution norms:** several PRs cite the list's placement or format rules, such as the description of 10 words or fewer.
- **Self-promotion:** several submitters say they maintain or founded what they are adding, including [#1880](https://github.com/VoltAgent/claude-code-skills/pull/1880), [#1877](https://github.com/VoltAgent/claude-code-skills/pull/1877) and [#1872](https://github.com/VoltAgent/claude-code-skills/pull/1872). Reviewers should check quality and adoption claims independently, including the star counts cited in #1880 and #1876.

## 7. Backlog Watch

No long-unanswered items can be identified, since the data covers only PRs updated in the last 24 hours, all created December 26 or 27.

**Suggested review order:**
1. [#1879](https://github.com/VoltAgent/claude-code-skills/pull/1879): dead-link removal.
2. [#1870](https://github.com/VoltAgent/claude-code-skills/pull/1870) to [#1874](https://github.com/VoltAgent/claude-code-skills/pull/1874): the oldest submissions in this batch.
3. [#1873](https://github.com/VoltAgent/claude-code-skills/pull/1873): warrants a closer security look, as it controls real phones.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*