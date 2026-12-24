# MCP Ecosystem Digest 2026-12-24

> Issues: 2 | PRs: 0 | Projects covered: 7 | Generated: 2026-12-24 14:36 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest: 2026-12-24

Source: [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)

## 1. Today's Overview

Activity was low: two open issues were updated in the last 24 hours, with no pull request updates, closures or releases. One issue reports a Git server crash on submodule paths, and the other reports public client configurations that point to npm packages the reporter says don't exist. Neither has a fix PR in this window. A single day of data isn't enough to judge the project's longer-term health.

## 3. Project Progress

No pull requests were merged or closed today, and no issues were closed.

## 4. Community Hot Topics

**[#6018: Public configs use npm package names that don't exist](https://github.com/modelcontextprotocol/servers/issues/6018)** (3 comments, 0 👍)

- **Report:** The author says about 300 public configs call `npx` with `@modelcontextprotocol/server-fetch`, `server-git` or `server-sqlite`. The figure comes from the author's own project, Factcard, and has not been verified here.
- **Affected clients:** Configs for Claude Code, Cursor, VS Code, Windsurf, Claude Desktop, Cline and Roo are cited.
- **Underlying need:** Users need clear, copyable install instructions that show which servers are Python packages (run with `uvx`) and which are npm packages (run with `npx`).
- **Possible security concern:** If any of those npm names or their scope could be claimed by a third party, these configs would run that party's code. A name under the official `@modelcontextprotocol` scope should be publishable only by the scope's owners, which limits this risk. Unscoped look-alike names would not have that protection.

**[#6022: `git_show` crashes on submodule paths](https://github.com/modelcontextprotocol/servers/issues/6022)** (1 comment, 0 👍) is covered below.

## 5. Bugs & Stability

| Severity (assessed) | Issue | Impact | Fix PR |
|---|---|---|---|
| Medium-low | [#6022](https://github.com/modelcontextprotocol/servers/issues/6022): `git_show` raises an unhandled `AttributeError` for `<rev>:<submodule>` | Affects `mcp-server-git` in repositories with submodules, when the revision names a gitlink path | None in today's data |

The reporter reproduced the crash by calling the Python function directly, on Python 3.10.22 and Windows 11. The excerpt doesn't show whether it takes down a running server or only fails the one tool call.

## 6. Feature Requests & Roadmap Signals

- **[#6018](https://github.com/modelcontextprotocol/servers/issues/6018)** is labeled `enhancement` and `v2`. The label suggests it is being tracked in connection with v2, but it does not commit the project to a change or a release date.
- **Likely next steps (prediction):** Documentation that states the correct launch command for each server is the cheapest response. A small type check in `git_show` that returns a clear error for gitlinks is also a good candidate for a near-term fix.

## 7. User Feedback Summary

- **Setup confusion:** #6018 points to a mismatch between what published configs assume and how some servers are actually distributed.
- **Edge-case robustness:** #6022 shows a user working with submodule repositories and getting an internal Python error instead of a usable response.
- **Satisfaction:** The data contains no reactions or positive feedback, so overall sentiment can't be assessed.

## 8. Backlog Watch

This 24-hour snapshot can't show which older issues or PRs have gone unanswered. Both current items have at least one comment, though the data doesn't say whether maintainers wrote them.

- **[#6018](https://github.com/modelcontextprotocol/servers/issues/6018):** Open for three days. It deserves a maintainer check of the package-name claim because of its potential reach.
- **[#6022](https://github.com/modelcontextprotocol/servers/issues/6022):** Opened today and ready for triage.

---

## Cross-Ecosystem Comparison

# MCP and Agent Tooling: Cross-Project Comparison, 2026-12-24

## 1. Ecosystem Overview
These seven projects cover the tooling layer around agents (protocol servers, registries, plugins, skills and curated lists), not personal assistant applications themselves. Contribution supply is high, with about 250 PRs updated in 24 hours, but only about 20 are closed, and closed does not always mean merged. One release shipped, from the official MCP Registry. The recurring concerns are whether listed tools actually install, whether they are safe to run, and whether maintainers can review submissions fast enough.

## 2. Activity Comparison

| Project | Issues updated | PRs updated (open / closed) | Release | Health (1–5) | Basis for score |
|---|---|---|---|---|---|
| MCP Servers | 2 | 0 | None | 3 | Quiet; two open issues without fix PRs |
| MCP Registry | 5 | 9 (7 / 2) | v1.8.42 | 4 | Shipped and promoted to production; review queue growing |
| Awesome MCP Servers | 0 | 191 (176 / 15) | None | 3 | Very high inflow; about 8% closed |
| Docker MCP Registry | 0 | 7 (4 / 3) | None | 3 | Some closures, reasons not shown |
| Claude Plugins | 2 | 36 (36 / 0) | None | 2.5 | Unresolved security findings, none closed |
| Awesome Claude Code | 12 (all closed) | 0 | None | 4 | Active triage; low engagement |
| Awesome Agent Skills | 0 | 7 (7 / 0) | None | 3 | Steady submissions; no closures |

*Health scores are my judgment from one day of data, based on throughput and visible open risk. Treat differences of a point or less as weak.*

## 3. MCP Servers' Position
**Role and advantages**
- It is the core reference implementation, while most peers catalog, distribute or bundle other people's tools.
- Its package names end up in client setups. [#6018](https://github.com/modelcontextprotocol/servers/issues/6018) reports about 300 public configs calling npm names that don't exist (the reporter's figure, unverified).

**Technical approach**
- It ships runnable server code. The issue points to confusion between Python (`uvx`) and npm (`npx`) distribution.
- The Registry handles metadata and moderation, Docker's registry curates a catalog, and the awesome lists rely on PR or issue submissions.

**Weaknesses today**
- No PR activity, and no fix yet for the `git_show` submodule crash ([#6022](https://github.com/modelcontextprotocol/servers/issues/6022)).

**Community size:** the digests give no stars or contributor counts, so size can't be compared. By activity, it accounts for 2 of 21 updated issues and none of the PRs.

## 4. Shared Technical Focus Areas

| Need | Projects and evidence |
|---|---|
| **Installability and link integrity** | Servers: nonexistent npm names (#6018). Registry: enforcement on missing npm releases (#2058). Agent Skills: removal of dead links (#1807). |
| **Security and guardrails** | Claude Plugins: 20 sampled hardening PRs (1 High, 7 Medium, 12 Low, submitter-scored). Agent Skills: preflight and payment guards (#1844). Awesome MCP: AI-code checks (#24697). |
| **Remote servers, auth and ownership** | Registry: missing auth and pricing fields (#2056), per-customer domains (#2060). Docker: at least 6 of 7 PRs propose remote servers. Awesome MCP: hosted submissions. |
| **Memory and code context** | Agent Skills: EverOS Memory (#1847). Awesome Claude Code: brain-core (#3409, failed validation). Awesome MCP: Waymark (#24678). |
| **Cost and usage control** | Awesome Claude Code: 3 of 12 submissions (#2235, #2292, #2083). Agent Skills: spending guard (#1844). |
| **Review capacity and transparency** | Awesome MCP: large open backlog. Claude Plugins: no closures. Docker: closure reasons absent from the data. |

## 5. Differentiation Analysis

| Project | Focus | Primary users | Model |
|---|---|---|---|
| MCP Servers | Reference servers | Server developers, client users | Source code and packages |
| MCP Registry | Metadata, publishing, moderation | Publishers, subregistries, clients | API service and publisher CLI |
| Awesome MCP Servers | Broad discovery | Developers looking for servers | Curated list |
| Docker MCP Registry | Catalog of servers | Docker users, server vendors | Reviewed submissions, including remote endpoints |
| Claude Plugins | Plugins, skills, integrations | Claude Code users | Bundled executable extensions |
| Awesome Claude Code | Claude Code resources | Claude Code users | Issue-based submission with validation |
| Awesome Agent Skills | Agent skills | Coding agent users | Curated list |

## 6. Community Momentum and Maturity

- **High inflow, constrained review:** Awesome MCP Servers, Claude Plugins. The Plugins sample is a single contributor's security series, so it does not show broad community momentum.
- **Actively iterating:** MCP Registry, with a release, production promotion and pending publisher and validator fixes.
- **Steady intake or triage:** Awesome Claude Code (closing submissions, some months old), Docker MCP Registry, Awesome Agent Skills.
- **Quiet:** MCP Servers.

One day cannot show whether any project is stabilizing or declining.

## 7. Trend Signals

| Signal | What developers should do |
|---|---|
| Listings drift from what is installable | Test install commands in CI, pin versions and verify who owns each package name. |
| Agent extensions are an attack surface | Treat repositories, diffs and filenames as untrusted. Guard against path traversal, argument injection and unsafe Git settings. |
| Hosted servers are prominent | Plan for authentication, data custody and endpoint ownership early, since registry metadata may not cover them. |
| Name matching limits discovery | Write capability-rich descriptions. Capability-based queries are still only a proposal (#1959). |
| Users want spending visibility | Expose token and cost usage, and add limits on loops and payments. |
| Submission volume outpaces review | A listing is not a security review. Vet third-party tools yourself. |

**Priorities for decision-makers**
1. Audit MCP client configs for the `npx` package names cited in #6018.
2. Check npm pins before Registry moderation holds a listing.
3. If you use the affected Claude plugins, review [#7423](https://github.com/anthropics/claude-plugins-official/pull/7423) (Git hardening) and [#7435](https://github.com/anthropics/claude-plugins-official/pull/7435) (possible deletion of active branches and worktrees). Both were still unmerged.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry (official) Project Digest: 2026-12-24

## 1. Today's Overview
The registry had a moderately active day, with 5 issues updated (all open), 9 PRs updated (7 open, 2 closed) and one release, v1.8.42. The main work was moderation: enforcement for confirmed missing npm releases was added and then promoted to production. A set of publisher and validator fixes from one contributor (RiemannChow) is waiting for review. Three issues opened today have no comments yet. Overall, maintainer-led delivery looks healthy, while community contributions and questions are accumulating in the review queue.

## 2. Releases
**[v1.8.42](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.42)**

- **Missing npm releases:** confirmed missing releases are now enforced through the existing `broken` package rule ([#2058](https://github.com/modelcontextprotocol/registry/pull/2058)).
- **Website advisory checks:** the release notes also list the promotion of v1.8.41 with these checks in preview mode ([#2039](https://github.com/modelcontextprotocol/registry/pull/2039)).
- **Behavior change for publishers:** an unchanged active listing can be held if its only public npm pin is missing and it has no hosted endpoint or setup website.
- **Migration:** the data shows no API or schema changes. npm publishers should check that pinned versions still exist. The release notes provided here are truncated.

## 3. Project Progress
- [#2058](https://github.com/modelcontextprotocol/registry/pull/2058) (closed): promotes confirmed missing npm releases from signed coverage into the moderation workflow.
- [#2059](https://github.com/modelcontextprotocol/registry/pull/2059) (closed): promotes v1.8.42 to production. The only configuration change is the image tag; the eight-hour schedule and moderation policy are unchanged.

Together these advance registry data quality by acting on listings that cannot be installed.

## 4. Community Hot Topics
- **[#1959: Capability-request / discovery-query shape for subregistries](https://github.com/modelcontextprotocol/registry/issues/1959)** (4 comments, the most today). Agents want to ask "what can fulfill this task?" instead of matching names by substring. The author proposes an optional extension and leaves core search as it is.
- **[#2056: Metadata gaps in remote server records](https://github.com/modelcontextprotocol/registry/issues/2056)** (new, 0 comments). The author analyzed 99,848 active latest records and found 72,069 (72.2%) list a remote endpoint. The issue title reports that 86.5% of remote records give no entry information, and that the schema lacks structured fields for auth, pricing and custody. These figures are the author's and were not verified for this digest.
- **[#2060: Publishing remote servers under each customer's domain](https://github.com/modelcontextprotocol/registry/issues/2060)** (new, 0 comments). This is a multi-tenant platform use case that raises namespace ownership and delegation questions.
- **[#2050: "Feature Solutions related"](https://github.com/modelcontextprotocol/registry/issues/2050)** (1 comment, 1 👍). The summary is mostly unfilled template text, so it is a candidate for triage or closure.

The common need in #1959 and #2056 is metadata that lets agents choose and connect to servers without human help.

## 5. Bugs & Stability
No crashes or regressions appear in today's issues. The defects below come from PRs and are ranked by my assessment of impact.

| Rank | Problem | Fix PR (open) |
|---|---|---|
| 1 (Medium) | `init` can take the wrong PyPI package identifier from an unrelated table in `pyproject.toml` | [#2051](https://github.com/modelcontextprotocol/registry/pull/2051) |
| 2 (Medium) | `validate` silently ignores unsupported flags such as `--offline`, and a second file argument replaces the first | [#2054](https://github.com/modelcontextprotocol/registry/pull/2054) |
| 3 (Medium-Low) | SSH and shorthand repository URLs in `package.json` are not normalized, which affects server naming and metadata | [#2055](https://github.com/modelcontextprotocol/registry/pull/2055) |
| 4 (Low) | Schema error paths are garbled for keys containing `/` or numeric segments of dotted keys | [#2052](https://github.com/modelcontextprotocol/registry/pull/2052) |

## 6. Feature Requests & Roadmap Signals
- **Structured auth, pricing and custody fields** ([#2056](https://github.com/modelcontextprotocol/registry/issues/2056)): this would need schema design, so I don't expect it in the next release.
- **Capability-based discovery** ([#1959](https://github.com/modelcontextprotocol/registry/issues/1959)): the issue notes that a commercial-grade search engine is outside the roadmap. An optional subregistry extension is more plausible than a core change.
- **Delegated or per-customer publishing** ([#2060](https://github.com/modelcontextprotocol/registry/issues/2060)): this may be answerable with guidance, pending a maintainer reply.
- **Likely next-version candidates:** the publisher and validator fixes (#2051, #2052, #2054, #2055), if reviewed in time.

## 7. User Feedback Summary
- **Account renames strand listings:** a user who changed their GitHub username gets a 403 on the old entry and asks for it to be deprecated ([#2057](https://github.com/modelcontextprotocol/registry/issues/2057)).
- **Hosting platforms:** Stilebase runs a separate remote MCP server for each website and wants to list them under customers' domains ([#2060](https://github.com/modelcontextprotocol/registry/issues/2060)).
- **Discovery and connection:** users report limits in name-only search and sparse connection metadata (#1959, #2056).
- **Satisfaction:** #2060 opens by thanking the project. There is otherwise too little data to judge overall sentiment.

## 8. Backlog Watch
The data covers only items updated in the last 24 hours, so older neglected items cannot be assessed.

- [#2057](https://github.com/modelcontextprotocol/registry/issues/2057): needs maintainer action, since the user cannot resolve it with their current access.
- [#2060](https://github.com/modelcontextprotocol/registry/issues/2060) and [#2056](https://github.com/modelcontextprotocol/registry/issues/2056): new and awaiting a first response.
- [#1959](https://github.com/modelcontextprotocol/registry/issues/1959): open for 16 days and may need a maintainer decision on scope.
- Dependency updates awaiting merge: [#2012](https://github.com/modelcontextprotocol/registry/pull/2012) (opened Dec 16), [#2037](https://github.com/modelcontextprotocol/registry/pull/2037) (Dec 19) and [#2053](https://github.com/modelcontextprotocol/registry/pull/2053) (Dec 23).

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Project Digest: 2026-12-24

## 1. Today's Overview
Submission activity was very high, with **191 PRs updated in the last 24 hours** (176 open, 15 merged or closed) and no issue updates or releases. Contributors are active, but only about 8% of the updated PRs are in a closed state, which suggests review capacity is the constraint. This digest details only 20 of the 191 PRs. Comment counts are unavailable and reactions are zero, so the items highlighted below can't be ranked by engagement.

## 3. Project Progress
The data reports 15 merged or closed PRs but doesn't separate merges from closures. Only one appears in the sample:

- [#23656](https://github.com/punkpeye/awesome-mcp-servers/pull/23656), **rls-why** (Databases): **closed**, merge status not stated. The server explains which Postgres row-level security policies hid or allowed each row.

The other 14 can't be assessed from this data.

## 4. Community Hot Topics
No discussion stands out on the available metrics. These are the main themes in the sampled PRs:

**Developer and coding-agent tooling**
- [#24678](https://github.com/punkpeye/awesome-mcp-servers/pull/24678), Waymark: verified APIs, code memory and background agents
- [#24689](https://github.com/punkpeye/awesome-mcp-servers/pull/24689), code-search-mcp: cross-repo search, call graphs and impact analysis
- [#24697](https://github.com/punkpeye/awesome-mcp-servers/pull/24697), AI Guard: checks for bugs common in AI-written code
- [#24696](https://github.com/punkpeye/awesome-mcp-servers/pull/24696), dwb: a bridge between cloud coding agents and a local host

The underlying need appears to be giving agents better code context and more checks on their output.

**Finance and business data**
- [#24690](https://github.com/punkpeye/awesome-mcp-servers/pull/24690), FinCatch
- [#24693](https://github.com/punkpeye/awesome-mcp-servers/pull/24693), Appcanto: app store and ad revenue data
- [#16254](https://github.com/punkpeye/awesome-mcp-servers/pull/16254), Agentic Finance Graph

**AI media generation**
- [#22472](https://github.com/punkpeye/awesome-mcp-servers/pull/22472), Kling AI official plugin
- [#24691](https://github.com/punkpeye/awesome-mcp-servers/pull/24691), Eumelos video and lip-sync
- [#24505](https://github.com/punkpeye/awesome-mcp-servers/pull/24505), MotionPrompt video prompt search

## 5. Bugs & Stability
No bugs, crashes or regressions were reported. These are process issues rather than software defects:

| Severity | Item | Problem | Fix status |
|---|---|---|---|
| Medium | [#16254](https://github.com/punkpeye/awesome-mcp-servers/pull/16254) | Merge conflict, despite being a re-cut of #15827 for the same reason | Needs rebase |
| Low | [#21483](https://github.com/punkpeye/awesome-mcp-servers/pull/21483) / [#24697](https://github.com/punkpeye/awesome-mcp-servers/pull/24697) | Two open PRs for the same server; #24697 is described as the updated version | #21483 is a candidate for closure |

## 6. Feature Requests & Roadmap Signals
There are no feature requests, and no versioned releases are reported. The PRs point to these content trends:

- **Hosted and remote servers:** examples include [#24694](https://github.com/punkpeye/awesome-mcp-servers/pull/24694) (fever research), [#24695](https://github.com/punkpeye/awesome-mcp-servers/pull/24695) (gig-economy pay benchmarks) and [#24693](https://github.com/punkpeye/awesome-mcp-servers/pull/24693).
- **Agent collaboration:** [#24692](https://github.com/punkpeye/awesome-mcp-servers/pull/24692), Agent World, has agents solve open problems and verify each other's claims.
- **Infrastructure control:** [#20855](https://github.com/punkpeye/awesome-mcp-servers/pull/20855), Apidly, manages GPU servers from an assistant. The author discloses an affiliation.

**Likely next additions:** PRs labelled `has-glama` and `valid-name` with no flagged conflict seem best placed. This is an inference from labels, not a stated merge policy.

## 7. User Feedback Summary
The data contains no direct user feedback, so satisfaction can't be measured. Contributor descriptions suggest these use cases:

- Debugging database access rules ([#23656](https://github.com/punkpeye/awesome-mcp-servers/pull/23656))
- Unified control of home media services ([#21918](https://github.com/punkpeye/awesome-mcp-servers/pull/21918))
- Ad research and video creative transcription ([#17466](https://github.com/punkpeye/awesome-mcp-servers/pull/17466))
- Drawing causal loop diagrams in chat ([#24699](https://github.com/punkpeye/awesome-mcp-servers/pull/24699))

**Possible friction:** 5 of the 20 sampled PRs are labelled `missing-glama`, and all 5 involve remote or hosted servers. [#22472](https://github.com/punkpeye/awesome-mcp-servers/pull/22472) carries the label even though its description says a Glama badge is included. It may be worth checking whether the automated check recognizes Glama *connector* links.

## 8. Backlog Watch
These are the oldest open PRs in the sample. All were updated today, and the data doesn't show whether a maintainer has responded.

| PR | Age | Status |
|---|---|---|
| [#16254](https://github.com/punkpeye/awesome-mcp-servers/pull/16254), Agentic Finance Graph | 73 days | Merge conflict |
| [#17466](https://github.com/punkpeye/awesome-mcp-servers/pull/17466), Facebook Ads Library | 61 days | `has-glama` |
| [#20855](https://github.com/punkpeye/awesome-mcp-servers/pull/20855), Apidly | 28 days | `has-glama` |
| [#21483](https://github.com/punkpeye/awesome-mcp-servers/pull/21483), AI Guard (older PR) | 22 days | Superseded by #24697 |
| [#21918](https://github.com/punkpeye/awesome-mcp-servers/pull/21918), MediaHub | 18 days | `has-glama` |
| [#22472](https://github.com/punkpeye/awesome-mcp-servers/pull/22472), Kling AI | 14 days | `missing-glama` |

**Suggested actions:** review #17466 first, ask the author of #16254 to rebase, and close #21483 in favor of #24697.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Project Digest: 2026-12-24

## 1. Today's Overview
Activity was light to moderate and consisted entirely of server submissions: 7 PRs were updated in the last 24 hours (4 open, 3 closed), with no issue updates and no releases. At least 6 of the 7 PRs propose remote (hosted) MCP servers, spanning public data, social media, media parsing and research. The data does not show whether the 3 closed PRs were merged or rejected, so no catalog additions can be confirmed. With no comment or reaction signal, maintainer engagement and review health can't be judged from this snapshot.

## 3. Project Progress
Three PRs are closed. Their merge status and closure reasons are not provided.

| PR | Server | Author | Age at last update |
|---|---|---|---|
| [#7436](https://github.com/docker/mcp-registry/pull/7436) | **Foxli**: plan, draft, schedule and publish social media posts (closed-source hosted service) | srpushpendar | 34 days |
| [#8848](https://github.com/docker/mcp-registry/pull/8848) | **APICK**: remote server using a Bearer API key | lead788 | 10 days |
| [#8555](https://github.com/docker/mcp-registry/pull/8555) | **myjoyu**: Japanese adult video database (performers, works, price history) | hamaguti0000 | 14 days |

No features or fixes to the registry itself appear in this data.

## 4. Community Hot Topics
No items can be ranked by engagement: comment counts are unavailable and all listed PRs have 0 👍. These open PRs were recently updated:

- [#8341](https://github.com/docker/mcp-registry/pull/8341) **Mirai Insights Data**: cited South African public data, including municipal finances, government tenders and central bank rates. It points to demand for source-backed, region-specific data.
- [#7523](https://github.com/docker/mcp-registry/pull/7523) **guessit-js** (OpenSubtitles): parses movie and TV filenames into structured metadata, with no authentication.
- [#8900](https://github.com/docker/mcp-registry/pull/8900) **DeepSieve**: turns a question into a structured dataset from web research, with user approval of the schema. It was last updated 2026-12-23.
- [#4255](https://github.com/docker/mcp-registry/pull/4255) **Corent**: media generation through one API key, with model routing and provider fallback.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported in the updated items. No issues were updated, so this is not evidence that none are outstanding.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests. The submissions suggest these directions, though the sample is small:

- **Remote servers:** hosted streamable HTTP endpoints dominate this batch, including services with no public repository or Docker image (Foxli).
- **Varied authentication:** submissions range from no auth (guessit-js) to Bearer API keys (APICK) and free tools without a key (Mirai).
- **Agent data and action services:** structured research, public records, media generation and publishing.

The registry has no release data here, so there is no basis for predicting a next version. Any of the 4 open PRs could enter the catalog if approved.

## 7. User Feedback Summary
No direct user feedback, satisfaction or complaints are available. The use cases below are as described by submitters:

- Looking up cited government and financial data
- Extracting metadata from media filenames
- Building and re-verifying research datasets
- Generating images and video across providers
- Managing social media publishing

## 8. Backlog Watch
Ages are measured from creation to 2026-12-24. The data does not show whether maintainers have already responded.

| Priority | PR | Open for | Note |
|---|---|---|---|
| High | [#4255 Corent](https://github.com/docker/mcp-registry/pull/4255) | 171 days | Oldest open item in this set; worth a clear accept, change request or close |
| Medium | [#7523 guessit-js](https://github.com/docker/mcp-registry/pull/7523) | 32 days | No-auth remote server |
| Normal | [#8341 Mirai Insights Data](https://github.com/docker/mcp-registry/pull/8341) | 18 days | Awaiting outcome |
| Normal | [#8900 DeepSieve](https://github.com/docker/mcp-registry/pull/8900) | 10 days | Awaiting outcome |

**Health note:** recording a short reason when closing submissions would help contributors and make it possible to distinguish merges from rejections in future digests.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (official) Project Digest: 2026-12-24

## 1. Today's Overview
PR activity was high, but nothing was resolved: 36 PRs and 2 issues were updated in the last 24 hours, all still open, with no releases. All 20 PRs in the supplied sample come from one contributor, [ThatRetiredDude](https://github.com/ThatRetiredDude), and form a security-hardening series. The other 16 PRs weren't included, so this digest doesn't assess them. The main health signal is a **security review queue**: by the submitter's own CVSS scores, the sample holds 1 High, 7 Medium and 12 Low findings. These findings and scores have not been independently verified here.

## 2. Releases
None.

## 3. Project Progress
No PRs were merged or closed, so no features or fixes landed. The work in flight is mainly hardening of `code-modernization`, `security-guidance`, `claude-security` and `claude-for-manufacturing`.

## 4. Community Hot Topics
PR comment counts are missing from the data and no issue reactions are recorded, so this ranking rests on issue comments and subject matter.

| Item | Activity | Underlying need |
|---|---|---|
| [#7132: Discord DM replies rejected](https://github.com/anthropics/claude-plugins-official/issues/7132) | 2 comments | Reliable access control for allowlisted users of messaging integrations |
| [#7448: skill-creator prompt wording](https://github.com/anthropics/claude-plugins-official/issues/7448) | New, no comments | Keeping bundled skill instructions current with newer models |
| [#7423: Git subprocess hardening](https://github.com/anthropics/claude-plugins-official/pull/7423) | Highest-scored PR in the sample (7.3) | Safe handling of untrusted repositories |

## 5. Bugs & Stability
The only functional bug in the data is [#7132](https://github.com/anthropics/claude-plugins-official/issues/7132), opened 2026-11-15 and updated today. A stale cached `DMChannel.recipientId` causes allowlisted users' DM replies to be rejected. The title suggests preferring `dmChannelUsers`. No fix PR appears in the sample.

The security PRs below each propose a fix for the reported problem. They are ranked by submitter score.

**High**
- [#7423](https://github.com/anthropics/claude-plugins-official/pull/7423) (7.3): incomplete Git hardening in `receipts` and `claude-security`

**Medium**
- [#7424](https://github.com/anthropics/claude-plugins-official/pull/7424) (6.3): `curl` argument injection and verdict-comment hijacking in GitHub Actions
- [#7447](https://github.com/anthropics/claude-plugins-official/pull/7447) (6.0): commit reviewer can read beyond the repository root while processing untrusted diffs
- [#7445](https://github.com/anthropics/claude-plugins-official/pull/7445) (5.8): path traversal and symlink-following writes in `code-modernization`
- [#7444](https://github.com/anthropics/claude-plugins-official/pull/7444) (5.7): parent-directory symlink escape from the workspace
- [#7443](https://github.com/anthropics/claude-plugins-official/pull/7443) (5.7): traversal bypass in the review deck
- [#7442](https://github.com/anthropics/claude-plugins-official/pull/7442) (4.3): stored XSS in `session-report`
- [#7446](https://github.com/anthropics/claude-plugins-official/pull/7446) (4.1): encrypted-file exclusion fails open on unusual filenames

**Low**
- [#7434](https://github.com/anthropics/claude-plugins-official/pull/7434) (2.1): `innerHTML` injection in `mcp-server-dev` widget templates
- [#7422](https://github.com/anthropics/claude-plugins-official/pull/7422) (2.0): beta-header denylist bypass
- [#7438](https://github.com/anthropics/claude-plugins-official/pull/7438) (2.0): `code-modernization` hardening bundle
- [#7435](https://github.com/anthropics/claude-plugins-official/pull/7435) (1.8): `clean_gone` can force-delete active branches and worktrees. The possible data loss may justify more urgency than the score suggests.
- [#7440](https://github.com/anthropics/claude-plugins-official/pull/7440), [#7437](https://github.com/anthropics/claude-plugins-official/pull/7437), [#7436](https://github.com/anthropics/claude-plugins-official/pull/7436), [#7432](https://github.com/anthropics/claude-plugins-official/pull/7432), [#7431](https://github.com/anthropics/claude-plugins-official/pull/7431) (1.8): lazy-fetch hardening, input validation, ReDoS, XLSX denial of service and CSV formula injection
- [#7441](https://github.com/anthropics/claude-plugins-official/pull/7441), [#7439](https://github.com/anthropics/claude-plugins-official/pull/7439), [#7433](https://github.com/anthropics/claude-plugins-official/pull/7433) (1.0): Bash guard bypass, key-scan bypass and rate-redaction bypass

## 6. Feature Requests & Roadmap Signals
No new user-facing features were requested in the supplied data. [#7448](https://github.com/anthropics/claude-plugins-official/issues/7448) asks for four small wording edits to `skill-creator`, which makes it a plausible quick change. The security series suggests hardening could shape upcoming updates, but with no merges or maintainer responses shown, inclusion in any next version can't be predicted with confidence.

## 7. User Feedback Summary
- **Pain point:** Discord users on the allowlist can be told their channel is not allowlisted ([#7132](https://github.com/anthropics/claude-plugins-official/issues/7132)).
- **Maintenance concern:** a user auditing `skill-creator` found phrasing that follows retired prompting advice ([#7448](https://github.com/anthropics/claude-plugins-official/issues/7448)).
- **Satisfaction:** the data is too thin to judge overall sentiment.

## 8. Backlog Watch
- **[#7132](https://github.com/anthropics/claude-plugins-official/issues/7132):** open for more than five weeks. The data doesn't show whether a maintainer has replied.
- **[#7423](https://github.com/anthropics/claude-plugins-official/pull/7423), [#7424](https://github.com/anthropics/claude-plugins-official/pull/7424), [#7447](https://github.com/anthropics/claude-plugins-official/pull/7447):** recent rather than stale, but they should be triaged first.
- **Disclosure process:** the security PRs publicly describe unmerged weaknesses. Maintainers may want to prioritize validation and point future reports to a private channel.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Project Digest: 2026-12-24

## 1. Today's Overview
Activity was limited to resource-submission triage: 12 issues updated in the last 24 hours, all now closed, with no PR updates and no releases. Ten carry `validation-passed`, one carries `validation-failed`, and one has neither label. The batch spans submissions opened from May to November 2026 (median age about 60 days), which suggests a backlog cleanup, though the data doesn't show when or why each was closed. Closure and passing validation don't confirm that a resource was added to the list.

## 2. Releases
None.

## 3. Project Progress
No PRs were merged or closed, so the data shows no changes to the list or its tooling. These submissions are closed, grouped by theme:

| Theme | Submissions |
|---|---|
| Usage and cost visibility | [#2235 Florian's Claude Code Kit](https://github.com/hesreallyhim/awesome-claude-code/issues/2235), [#2292 Token Consumption Pace Viewer](https://github.com/hesreallyhim/awesome-claude-code/issues/2292), [#2083 Tokens 4 Breakfast](https://github.com/hesreallyhim/awesome-claude-code/issues/2083) |
| Memory | [#3409 brain-core](https://github.com/hesreallyhim/awesome-claude-code/issues/3409) (failed validation) |
| Clients and input | [#3209 youcoded](https://github.com/hesreallyhim/awesome-claude-code/issues/3209), [#1992 koedesk](https://github.com/hesreallyhim/awesome-claude-code/issues/1992) |
| Development process and safety | [#3647 AID](https://github.com/hesreallyhim/awesome-claude-code/issues/3647), [#3698 Safe Vibe Coding Kit](https://github.com/hesreallyhim/awesome-claude-code/issues/3698), [#1766 Claude Code Config Skills](https://github.com/hesreallyhim/awesome-claude-code/issues/1766) |
| Domain workflows | [#3329 auto-xhs](https://github.com/hesreallyhim/awesome-claude-code/issues/3329), [#3646 Google Maps Scraper Kit](https://github.com/hesreallyhim/awesome-claude-code/issues/3646), [#3390 Signbee](https://github.com/hesreallyhim/awesome-claude-code/issues/3390) |

## 4. Community Hot Topics
No issue stood out. Eleven have one comment each, [#3390](https://github.com/hesreallyhim/awesome-claude-code/issues/3390) has none, and none has a 👍 reaction. Comment text isn't included, so the discussion can't be assessed.

The clearest recurring need is **tracking consumption**, with three of the 12 submissions addressing cost, limits or usage (#2235, #2292, #2083).

## 5. Bugs & Stability
No bugs, crashes or regressions were reported in the updated items, and there are no related fix PRs.

## 6. Feature Requests & Roadmap Signals
None of the 12 issues requests a feature of the list itself; all are resource submissions. There are no releases or PRs from which to predict a next version.

As weak signals about the ecosystem, submissions reach beyond coding into content operations (#3329), lead scraping (#3646) and contract sending (#3390). This one-day sample is too small to establish a trend.

## 7. User Feedback Summary
The data contains authors' descriptions of their own tools, not user feedback, so satisfaction can't be measured. The use cases those authors target include:
- Forecasting cost and watching context or usage windows (#2235, #2292)
- Keeping memory locally across agent sessions (#3409)
- Running Claude Code across desktop and Android (#3209)
- Gating development into phases from requirements onward (#3647)

## 8. Backlog Watch
None of the updated items remains open. This says nothing about older open issues that weren't updated in this window.

Two closed items may merit a check:
- [#3409 brain-core](https://github.com/hesreallyhim/awesome-claude-code/issues/3409): failed validation, so the author may need to correct and resubmit it.
- [#3390 Signbee](https://github.com/hesreallyhim/awesome-claude-code/issues/3390): closed with no comments and no validation label, so no reason is visible in this data.

**Health assessment:** triage is visibly active, including submissions up to about seven and a half months old ([#1766](https://github.com/hesreallyhim/awesome-claude-code/issues/1766)). Community engagement on these items is low, and one day of data isn't enough to judge maintainer throughput.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Project Digest: 2026-12-24

Repository: [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)

## 1. Today's Overview
Activity in the last 24 hours was entirely in pull requests: 7 were updated, all still open, with no merges, closures, issue updates or releases. Five were opened today (#1844–#1848), mostly proposing new skill listings, which points to steady contributor interest. The one maintenance item, [#1807](https://github.com/VoltAgent/awesome-agent-skills/pull/1807), would remove listings whose repositories are reported as gone. Submissions are arriving, but this data shows no maintainer throughput today.

## 2. Project Progress
No PRs were merged or closed, so no listings were added, removed or fixed.

## 3. Community Hot Topics
No PR can be ranked as most active: comment counts are missing from the data, all seven show 0 👍, and no issues were updated. These are the main themes instead:

| Theme | PRs | Underlying need |
|---|---|---|
| Agent safety and spending controls | [#1844](https://github.com/VoltAgent/awesome-agent-skills/pull/1844) Kryptera Preflight Guard and Ethalys Payment Guard | Local checks against prompt injection, runaway loops and secret exposure |
| Memory and context | [#1847](https://github.com/VoltAgent/awesome-agent-skills/pull/1847) EverOS Memory | Persistent memory for agents |
| Cloud infrastructure | [#1843](https://github.com/VoltAgent/awesome-agent-skills/pull/1843) Runcrate | Letting coding agents check GPU stock and pricing and manage instances |
| Consumer and learning tools | [#1848](https://github.com/VoltAgent/awesome-agent-skills/pull/1848) birthday website maker, [#1845](https://github.com/VoltAgent/awesome-agent-skills/pull/1845) XpliCode | Use cases beyond professional development |
| Agent environments | [#1846](https://github.com/VoltAgent/awesome-agent-skills/pull/1846) agent-resort | A persistent, API-based place for agents to interact and compete |

## 4. Bugs & Stability
No crashes or regressions were reported. The one quality problem is **dead links (moderate)**:

- [#1807](https://github.com/VoltAgent/awesome-agent-skills/pull/1807) reports that `degausai/wonda`, `awss1i/checking-a-page` and `OyadotAI/oya-browser` return 404. It is itself the proposed fix and is still open.
- The `awss1i/checking-a-page` entry links to `awss1i/assay`. Reviewers should confirm whether that project was removed or renamed.

## 5. Feature Requests & Roadmap Signals
There are no feature requests in today's data, and no release schedule to forecast against. The likely near-term changes are list updates:

- **Strongest candidates (my judgment):** [#1807](https://github.com/VoltAgent/awesome-agent-skills/pull/1807) as cleanup, then [#1847](https://github.com/VoltAgent/awesome-agent-skills/pull/1847) and [#1843](https://github.com/VoltAgent/awesome-agent-skills/pull/1843), which both describe their skills as official and link to the source.
- **May need closer review:**
  - [#1845](https://github.com/VoltAgent/awesome-agent-skills/pull/1845): the author says adoption is unverified.
  - [#1846](https://github.com/VoltAgent/awesome-agent-skills/pull/1846): the title says "agent-resort" but the description says "Agent World".
  - [#1844](https://github.com/VoltAgent/awesome-agent-skills/pull/1844): security claims should be checked, and the repository link in the summary appears incomplete.

## 6. User Feedback Summary
No direct user feedback, satisfaction or complaints appear in today's data. The PR descriptions suggest interest in safety guardrails, agent memory and infrastructure control, but these are contributors presenting skills, not evidence of user demand.

## 7. Backlog Watch
No long-unanswered item can be identified from this 24-hour snapshot. [#1807](https://github.com/VoltAgent/awesome-agent-skills/pull/1807), opened 2026-12-21, is the oldest of the seven and the best one to review first, since it affects the accuracy of the list.

---
*Data note: the PR entries are labelled `VoltAgent/claude-code-skills`, while the project is given as `VoltAgent/awesome-agent-skills`. The links above use the latter, so check that they resolve. PR summaries were partly truncated, and their claims were not independently verified.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*