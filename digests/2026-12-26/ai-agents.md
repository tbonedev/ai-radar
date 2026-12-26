# MCP Ecosystem Digest 2026-12-26

> Issues: 11 | PRs: 11 | Projects covered: 7 | Generated: 2026-12-26 13:56 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest: 2026-12-26

## 1. Today's Overview

Activity was high and centred on the v2.10.0 release, security hardening and release-process cleanup. In the last 24 hours, 11 issues were updated (8 closed, 3 open) and 11 PRs were updated (10 closed or merged, 1 open). A git server security advisory (GHSA-wmqp-mjqx-wrvr) was fixed and released. A related filesystem follow-up is still open, with a fix under review. Maintenance looks responsive but concentrated: `cliffhall` authored 9 of the 11 PRs, and the other 2 came from automation.

## 2. Releases

**[v2.10.0](https://github.com/modelcontextprotocol/servers/releases/tag/v2.10.0)**

| Package | Version | Registry |
|---|---|---|
| `@modelcontextprotocol/server-everything` | 2.5.1 | npm |
| `@modelcontextprotocol/server-filesystem` | 2.6.0 | npm |
| `mcp-server-fetch` | 2026.12.25 | Python (CalVer) |
| `mcp-server-git` | 2026.12.25 | Python (CalVer) |
| `mcp-server-time` | 2026.12.25 | Python (CalVer) |

The release notes supplied are cut off at `server-memory`, so this table may be incomplete. Python versions come from [PR #6031](https://github.com/modelcontextprotocol/servers/pull/6031).

- **Security:** `mcp-server-git` 2026.12.25 fixes [GHSA-wmqp-mjqx-wrvr](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-wmqp-mjqx-wrvr) ([#6024](https://github.com/modelcontextprotocol/servers/issues/6024)). Unsanitized git stderr could leak credentials embedded in remote URLs.
- **Breaking changes:** none are mentioned in the available data.
- **Migration:** users of `mcp-server-git` should upgrade to 2026.12.25 or later.

## 3. Project Progress

**Security and dependencies**
- [#6027](https://github.com/modelcontextprotocol/servers/pull/6027) and [#6033](https://github.com/modelcontextprotocol/servers/pull/6033): git advisory fix, in two parts.
- [#6030](https://github.com/modelcontextprotocol/servers/pull/6030): raises the `hono` override to `^4.13.26` (GHSA-fchq-xxfc-3c5m), deliberately avoiding a jump to 5.x.
- [#6029](https://github.com/modelcontextprotocol/servers/pull/6029): upgrades the MCP Python SDK to 2.4.1 in `fetch`, `git` and `time`.

**Release**
- [#6003](https://github.com/modelcontextprotocol/servers/pull/6003) (npm version packages), [#6031](https://github.com/modelcontextprotocol/servers/pull/6031) (Python versions) and [#6032](https://github.com/modelcontextprotocol/servers/pull/6032) (`v2/main` → `main`).

**Process, CI and docs**
- [#6028](https://github.com/modelcontextprotocol/servers/pull/6028): replaces the custom interface-diff comment step with `mcp-server-diff`'s comment action, building on a commit from `SamMorrowDrums`.
- [#6037](https://github.com/modelcontextprotocol/servers/pull/6037): the release skill now checks for open advisory cards. This closes a gap that let v2.10.0 ship while a follow-up was still in Todo ([#6035](https://github.com/modelcontextprotocol/servers/issues/6035)).
- [#6039](https://github.com/modelcontextprotocol/servers/pull/6039): `SECURITY.md` now says `filesystem` does not promise limits on time or memory ([#6038](https://github.com/modelcontextprotocol/servers/issues/6038)).

## 4. Community Hot Topics

Engagement was light: no listed issue has any 👍 reactions, and PR comment counts are unavailable.

| Item | Comments | Underlying need |
|---|---|---|
| [#4958](https://github.com/modelcontextprotocol/servers/issues/4958): tool-definition authorization and parameter bounds (closed as duplicate) | 5 | Tighter, auditable tool schemas on reference servers, which others are likely to copy |
| [#6023](https://github.com/modelcontextprotocol/servers/issues/6023): path-scoped `git_diff` (open) | 3 | Smaller, more relevant tool output when reviewing one package in a monorepo |

#4958 comes from the author of a third-party security scanner reporting that tool's findings.

## 5. Bugs & Stability

Ranked by severity (my assessment):

1. **High, fixed:** credential leak through git error output, [#6024](https://github.com/modelcontextprotocol/servers/issues/6024). Fixed by #6027 and #6033 and released.
2. **Medium, fix open:** `read_media_file` and `resources/read` have no size limit, [#6034](https://github.com/modelcontextprotocol/servers/issues/6034). A large file can exceed the TypeScript SDK's default 10 MiB stdio limit and end the session. Fix: [#6036](https://github.com/modelcontextprotocol/servers/pull/6036).
3. **Medium, no fix PR listed:** `git_show` treats a merge commit as having a single parent, [#6026](https://github.com/modelcontextprotocol/servers/issues/6026). This could give clients an incomplete view of a merge. The reporter says the same code path is on both `v2/main` and `main`.

## 6. Feature Requests & Roadmap Signals

These predictions are inferences from the data, not stated plans.

- **Likely next release:** the filesystem size bound ([#6036](https://github.com/modelcontextprotocol/servers/pull/6036)), since it is already in review and tied to an advisory follow-up.
- **Plausible:** path filtering for `git_diff` ([#6023](https://github.com/modelcontextprotocol/servers/issues/6023)), a narrow request with a clear use case.
- **Plausible:** a fix for merge commits in `git_show` ([#6026](https://github.com/modelcontextprotocol/servers/issues/6026)).

## 7. User Feedback Summary

- **Monorepo review:** a Codex CLI user finds `git_diff` returns more than they need when reviewing a single package ([#6023](https://github.com/modelcontextprotocol/servers/issues/6023)).
- **Git history accuracy:** a user running the server from a clone reported the merge-commit handling problem ([#6026](https://github.com/modelcontextprotocol/servers/issues/6026)).
- **Security expectations:** outside scrutiny of tool definitions continues ([#4958](https://github.com/modelcontextprotocol/servers/issues/4958)). Maintainers are also drawing a clearer line between security vulnerabilities and resource-usage bugs ([#6039](https://github.com/modelcontextprotocol/servers/pull/6039)).

The data is too thin to judge overall user satisfaction.

## 8. Backlog Watch

No long-unanswered items appear in this data. It only covers items updated in the last 24 hours, so it says nothing about the older backlog. Worth following:

- [#6036](https://github.com/modelcontextprotocol/servers/pull/6036): the only open PR, pending review or merge.
- [#6026](https://github.com/modelcontextprotocol/servers/issues/6026): open bug with no linked fix.
- [#6023](https://github.com/modelcontextprotocol/servers/issues/6023): open feature request that may need a maintainer decision.

---

## Cross-Ecosystem Comparison

# MCP and Agent Ecosystem: Cross-Project Comparison, 2026-12-26

## 1. Ecosystem Overview

These seven projects show the supply layer around agents (reference servers, registries, catalogs, plugins and skill lists) rather than personal assistant runtimes. Publisher interest is strong, led by 202 updated PRs on Awesome MCP Servers, while the lists and catalogs show little completed review. The recurring concern is trust: whether a listed tool is reachable, authentic, safe and clear about what it can do. This is a one-day snapshot on a holiday date, so it doesn't establish trends.

## 2. Activity Comparison

Counts are items updated in the last 24 hours.

| Project | Issues (open / closed) | PRs (open / merged or closed) | Release | Health (of 10) |
|---|---|---|---|---|
| **MCP Servers** | 11 (3 / 8) | 11 (1 / 10) | v2.10.0 | **8.5** |
| **MCP Registry** | 17 (7 / 10) | 7 (6 / 1) | v1.8.43, production rollout pending | **8** |
| **Awesome MCP Servers** | 0 | 202 (192 / 10) | None | **6** |
| **Docker MCP Registry** | 0 | 7 (6 / 1) | None | **4.5** |
| **Claude Plugins** | 3 (3 / 0) | 1 (1 / 0) | None | **5** |
| **Awesome Agent Skills** | 0 | 9 (9 / 0) | None | **5** |
| **Awesome Claude Code** | 0 | 0 | None | N/A |

Health scores are my judgment, weighing completed work, responsiveness to defects and visible backlog. They are not a measured metric.

## 3. MCP Servers' Position

**Advantages**
- **Completed work:** it closed 10 of 11 updated PRs and 8 of 11 issues, and shipped a release.
- **Security response:** the credential leak in `mcp-server-git` (GHSA-wmqp-mjqx-wrvr) was fixed and released.
- **Process learning:** the release skill now checks for open advisory cards ([#6037](https://github.com/modelcontextprotocol/servers/pull/6037)), and `SECURITY.md` separates resource limits from security promises ([#6039](https://github.com/modelcontextprotocol/servers/pull/6039)).

**Technical approach:** it ships runnable code (TypeScript packages on npm and Python packages), while the other projects mainly manage metadata, listings or plugins. Its design choices can therefore spread when developers copy them.

**Risks**
- `cliffhall` authored 9 of 11 PRs, and automation authored the other 2.
- The unbounded file read ([#6034](https://github.com/modelcontextprotocol/servers/issues/6034)) has a fix in review.
- The merge-commit bug in `git_show` ([#6026](https://github.com/modelcontextprotocol/servers/issues/6026)) has no linked fix.

**Community size:** the data has no star or contributor counts, so size can't be compared. By activity alone, its PR volume (11) is far below Awesome MCP Servers (202), and its issue volume is below the Registry's (17).

## 4. Shared Technical Focus Areas

| Need | Projects and evidence |
|---|---|
| **Trust and verification** | Registry: security scan metadata (#1273) and impersonation (#2014). Claude Plugins: route to Verified status (#7024). MCP Servers: scrutiny of tool definitions (#4958). Docker: a closed-source submission (#7711) raises the question of verification criteria. |
| **Financial risk controls** | Registry: `moneyMovement` field (#1977, #2046). Awesome MCP: 4 of 20 sampled PRs are finance-related, including a pre-trade firewall. Agent Skills: trading and token-safety skills (#1861, #1867). |
| **Local, read-only or self-hosted operation** | Awesome MCP: SMS, memory and Spain data servers (#24964, #24968, #24962). Agent Skills: local invoice extraction and local signing (#1862, #1861). |
| **Discovery by task** | Registry: capability-query shape (#1959). Docker: anclum search service (#7740, closed). Awesome MCP: extension discovery (#23976). |
| **Listing quality and review capacity** | Registry: dead endpoints (#1579, #2063). Awesome MCP: 192 updated PRs still open. Docker: open PRs aged 10 to 105 days. |
| **Tool reliability** | MCP Servers: output scoping and size limits (#6023, #6034). Claude Plugins: hook repository detection (#7457) and lost Telegram messages (#7048). |

## 5. Differentiation Analysis

| Project | Focus | Primary users | Architecture or model |
|---|---|---|---|
| MCP Servers | Reference implementations | Server developers, MCP client users | npm and Python packages |
| MCP Registry | Canonical metadata, namespaces, validation | Publishers, subregistries, clients | Hosted registry service with automated checks |
| Awesome MCP Servers | Breadth of discovery | Publishers seeking visibility, developers browsing | PR-curated list |
| Docker MCP Registry | Catalog distribution (today's batch mostly remote servers) | Server publishers, Docker users | PR submissions with validation |
| Claude Plugins | Vendor-governed plugin directory | Claude Code users and publishers | Plugins with hooks and MCP servers, gated by verification |
| Awesome Agent Skills | Task instructions, often bundled | Coding-assistant users, vendors | PR-curated list of skills |
| Awesome Claude Code | No signal today | Not assessed | Not assessed |

The main trade-off is openness against control. Awesome lists take broad submissions. The official Claude directory restricts command hooks and local MCP servers to Verified organizations.

## 6. Community Momentum and Maturity

| Tier | Projects | Reading |
|---|---|---|
| **Shipping and maintaining** | MCP Servers, MCP Registry | Releases, defect fixes and cleanup suggest a hardening phase |
| **High intake** | Awesome MCP Servers | Large submission volume; review throughput is the constraint to watch |
| **Moderate intake** | Awesome Agent Skills, Docker MCP Registry | Submissions arriving, little or nothing completed today |
| **Policy and reliability pressure** | Claude Plugins | Few items, but a long verification thread (57 comments, 15 👍) and a security-relevant bug |
| **Quiet** | Awesome Claude Code | No activity; one day does not indicate dormancy |

## 7. Trend Signals

These are inferences from a single day of data.

1. **Listing alone says little about quality.** Check endpoint health, keep your listing current and secure a domain namespace early.
2. **Risk disclosure may become metadata.** If your tool moves money or changes state, document that now. The registry schema proposals are still undecided.
3. **Treat error output and tool inputs as attack surface.** Sanitize subprocess stderr, bound file and response sizes, and constrain parameters in tool schemas.
4. **Design for context efficiency.** Offer scoped queries such as path filters, so agents receive only relevant output.
5. **Test guardrails against ordinary input.** A leading shell comment was enough to break repository detection in a security hook (#7457).
6. **Plan around platform gates.** Publishers of hooks or local servers should factor in Claude's Verified requirement.
7. **Skills and MCP servers are being packaged together.** `bump-tools-mcp` pairs 8 skills with a 36-tool remote server, a pattern worth considering for product integrations.

**Data caveats:** comment counts are missing for several projects, and the Awesome MCP themes come from 20 sampled PRs out of 202. The Agent Skills source data also names its repository inconsistently (`claude-code-skills` and `awesome-agent-skills`), so verify those links before publishing.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry (official) Project Digest: 2026-12-26

## 1. Today's Overview
Activity is moderately high: 17 issues updated in the last 24h (7 open, 10 closed), 7 PRs (6 open, 1 closed) and one release, v1.8.43. The main thread is registry hygiene, including dead endpoints, unreachable records, impersonation reports and missing container images. Contributors also opened small fixes for validators and the web UI. Trust and data-quality questions, such as security scan metadata and money-movement disclosure, remain open design discussions. The project looks healthy and actively maintained, though several older proposals are still unresolved.

## 2. Releases
**[v1.8.43](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.43)**
- Promotes registry v1.8.42 for confirmed missing npm releases ([#2059](https://github.com/modelcontextprotocol/registry/pull/2059)).
- Bumps two GitHub Actions dependencies ([#2053](https://github.com/modelcontextprotocol/registry/pull/2053)).
- The supplied release notes are truncated, so this list is incomplete. They show no breaking changes or migration steps.
- Production rollout is still pending in [#2070](https://github.com/modelcontextprotocol/registry/pull/2070), which changes only the production image tag. Image cleanup stays read-only.

## 3. Project Progress
- **[#2068](https://github.com/modelcontextprotocol/registry/pull/2068) (closed): preview of missing container tag cleanup and reconciled admin actions.**
  - A container image is confirmed missing only after two signed sweeps, a healthy separate tag in the same repository and a final live check.
  - Image recommendations stay outside automated enforcement and approval.
  - #2070 indicates this work is part of v1.8.43.

**Closed issues:**
- **Dead or unreachable listings:** [#1579](https://github.com/modelcontextprotocol/registry/issues/1579), [#1692](https://github.com/modelcontextprotocol/registry/issues/1692), [#2061](https://github.com/modelcontextprotocol/registry/issues/2061), [#2062](https://github.com/modelcontextprotocol/registry/issues/2062), [#2063](https://github.com/modelcontextprotocol/registry/issues/2063)
- **Impersonation or removal:** [#1708](https://github.com/modelcontextprotocol/registry/issues/1708), [#1938](https://github.com/modelcontextprotocol/registry/issues/1938)
- **Namespace migrations:** [#1768](https://github.com/modelcontextprotocol/registry/issues/1768), [#1789](https://github.com/modelcontextprotocol/registry/issues/1789)
- **Promotional post:** [#2065](https://github.com/modelcontextprotocol/registry/issues/2065)

The data does not show how each of these was resolved.

## 4. Community Hot Topics
| Item | Comments | Underlying need |
|---|---|---|
| [#1273](https://github.com/modelcontextprotocol/registry/issues/1273) Security scan metadata (open) | 18 | A way for users to judge a server's safety before installing it |
| [#1579](https://github.com/modelcontextprotocol/registry/issues/1579) 387 active servers with no `remotes` or `packages` (closed) | 11, 👍 1 | Assurance that "active" means reachable |
| [#1977](https://github.com/modelcontextprotocol/registry/issues/1977) Money-movement field (open) | 11 | Machine-readable disclosure of financial risk; has a draft PR, [#2046](https://github.com/modelcontextprotocol/registry/pull/2046) |
| [#1214](https://github.com/modelcontextprotocol/registry/issues/1214) Grafana alerts via Pulumi (open) | 5 | Versioned, reviewable operational configuration |
| [#1959](https://github.com/modelcontextprotocol/registry/issues/1959) Capability-discovery query shape (open) | 4 | Task-based discovery beyond name substring search |

PR comment counts were not available.

## 5. Bugs & Stability
No crashes or regressions in the registry service appear in today's data. Ranked by likely impact:

1. **High (trust): possible brand impersonation with payments.** [#2014](https://github.com/modelcontextprotocol/registry/issues/2014) reports that `tokenmargin-radar` uses the TokenMargin brand and charges x402 payments. It is still open, with no fix PR listed. Separately, [#2062](https://github.com/modelcontextprotocol/registry/issues/2062) (closed) reports that the listing's deployment is disabled.
2. **Medium (availability): dead endpoints in active listings.**
   - [#2063](https://github.com/modelcontextprotocol/registry/issues/2063): recheck of 136 `app.wishpool` versions.
   - [#2061](https://github.com/modelcontextprotocol/registry/issues/2061): RugRadar deployment disabled.
   - [#2064](https://github.com/modelcontextprotocol/registry/issues/2064) (open): awaiting publisher confirmation for Relay Agents.
3. **Medium (validation): compound version ranges accepted as specific versions**, contrary to the docs. Fix PR: [#2067](https://github.com/modelcontextprotocol/registry/pull/2067).
4. **Low–medium (error reporting): NuGet outages return `publish_failed`** instead of `package_registry_unavailable`. Fix PR: [#2066](https://github.com/modelcontextprotocol/registry/pull/2066).
5. **Low (UI): valid HTTPS server icons are blocked** by the page's content security policy. Fix PR: [#2069](https://github.com/modelcontextprotocol/registry/pull/2069), which fixes [#2008](https://github.com/modelcontextprotocol/registry/issues/2008).

## 6. Feature Requests & Roadmap Signals
These are judgments from the data, not maintainer commitments.

- **Most likely soon:** the fixes in #2067, #2066 and #2069. They are narrow and address specific defects.
- **Possible, longer review:** Go module package support ([#1321](https://github.com/modelcontextprotocol/registry/pull/1321)). It has an implementation and updated today, but has been open since May.
- **Uncertain:**
  - `moneyMovement` declaration ([#2046](https://github.com/modelcontextprotocol/registry/pull/2046)) and security scan metadata ([#1273](https://github.com/modelcontextprotocol/registry/issues/1273)). Both change the schema and raise the question of how claims would be verified.
  - Capability-discovery extension ([#1959](https://github.com/modelcontextprotocol/registry/issues/1959)). It is framed for subregistries rather than core search.

## 7. User Feedback Summary
- **Listing quality:** people running censuses of the registry report records that no client can reach or install (#1579, #1692).
- **Identity and ownership:** publishers report copied names or brands (#2014, #1708, #1938).
- **Namespace migration:** users need maintainer help to move to domain namespaces or recover after a GitHub account rename ([#1771](https://github.com/modelcontextprotocol/registry/issues/1771), #1768, #1789). In #1771, the old registration still reserves the service's remote URL.
- **Risk signals:** users want more than name and description when choosing servers, particularly for security and financial actions (#1273, #1977).

## 8. Backlog Watch
These are flagged by age or urgency. The data does not show whether maintainers have already replied.

| Item | Open since | Why it needs attention |
|---|---|---|
| [#1214](https://github.com/modelcontextprotocol/registry/issues/1214) Grafana alert rules | 2026-04-27 | Alerts and dashboards are unversioned and could be lost in a database reset |
| [#1273](https://github.com/modelcontextprotocol/registry/issues/1273) Security scan metadata | 2026-05-09 | Most-discussed item; needs a direction decision |
| [#1321](https://github.com/modelcontextprotocol/registry/pull/1321) Go package type | 2026-05-30 | About seven months open |
| [#1771](https://github.com/modelcontextprotocol/registry/issues/1771) Namespace migration | 2026-10-30 | Publisher is blocked; only 1 comment |
| [#2014](https://github.com/modelcontextprotocol/registry/issues/2014) Impersonation report | 2026-12-17 | Involves payments, so it should be prioritized |

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Digest: 2026-12-26

## 1. Today's Overview
Submission activity is high: 202 PRs were updated in the last 24 hours, of which 192 remain open and 10 (about 5%) were merged or closed. No issues were updated and there are no new releases. In the 20 PRs sampled, 14 were opened today, and nearly all propose new server listings. The main health signal to watch is review throughput, although one day of update data can't show whether the backlog is growing.

*Data limits: comment counts are missing ("undefined"), so the sample can't be treated as a true ranking by discussion. It contains only open PRs, and its descriptions are truncated.*

## 3. Project Progress
10 PRs were merged or closed, but the data doesn't identify them or separate merges from closures. No specific additions or fixes can be reported.

## 4. Community Hot Topics
With no comment or reaction signal (all sampled PRs show 0 👍), these are themes in the submissions rather than measured popularity.

**Finance & Fintech (4 of 20 PRs)**
- [#24970 Atlas Risk Guard](https://github.com/punkpeye/awesome-mcp-servers/pull/24970): pre-trade risk firewall and MCP proxy
- [#24965 eu-italy-business-mcp](https://github.com/punkpeye/awesome-mcp-servers/pull/24965): EU and Italian business checks, including VAT and IBAN validation
- [#24944 six-way-reconcile](https://github.com/punkpeye/awesome-mcp-servers/pull/24944): offline reconciliation
- [#24961 statementdrop-mcp](https://github.com/punkpeye/awesome-mcp-servers/pull/24961): local bank statement parsing and reconciliation

The apparent need is for checkable, deterministic operations around money, often run locally or read-only.

**Knowledge & Memory (3 of 20)**
- [#24968 evo-engram](https://github.com/punkpeye/awesome-mcp-servers/pull/24968): local-first Markdown and SQLite memory
- [#24966 Vaultra](https://github.com/punkpeye/awesome-mcp-servers/pull/24966)
- [#24638 Brainplug](https://github.com/punkpeye/awesome-mcp-servers/pull/24638): runs locally on Windows, macOS and Linux

Persistent agent memory remains a recurring area, with local operation emphasized in two of the three descriptions.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported in this data. Two list-quality items merit a check:

1. **Possible attribution mismatch (medium):** [#24930](https://github.com/punkpeye/awesome-mcp-servers/pull/24930) is titled `orbidlegal/cross-border-legal-playbooks` but links to `lui8998/cross-border-legal-playbooks`. The description says Orbid Legal maintains it; confirm which path should be listed.
2. **Entry correction (low):** [#12344](https://github.com/punkpeye/awesome-mcp-servers/pull/12344) updates the CastleMap name and data license. It is the proposed fix, but carries `duplicate` and `manual-review` labels.

## 6. Feature Requests & Roadmap Signals
No feature requests appear in the data, and with no releases there is no version to forecast. Likely areas of list growth, based on this sample:

- **Local and read-only servers:** examples include [#24964 sms-mcp](https://github.com/punkpeye/awesome-mcp-servers/pull/24964) (self-hosted, read-only) and [#24962 spain-daily-mcp](https://github.com/punkpeye/awesome-mcp-servers/pull/24962) (local, read-only).
- **Agent safety and security:** [#24875 Ouroboros Sentinel](https://github.com/punkpeye/awesome-mcp-servers/pull/24875) and [#24970](https://github.com/punkpeye/awesome-mcp-servers/pull/24970).
- **Hosted commercial services:** [#24716 CXRove](https://github.com/punkpeye/awesome-mcp-servers/pull/24716) and [#24963 RunAIAPI](https://github.com/punkpeye/awesome-mcp-servers/pull/24963).
- **Real-world device control:** [#24971 tinkerforge-warp-mcp](https://github.com/punkpeye/awesome-mcp-servers/pull/24971) reads and controls an EV charger.

## 7. User Feedback Summary
There is no direct user feedback: no issues, and no comment text. PR descriptions reflect what submitters intend to solve, not confirmed user satisfaction. Use cases include model reliability probing ([#18656](https://github.com/punkpeye/awesome-mcp-servers/pull/18656)), extension discovery ([#23976](https://github.com/punkpeye/awesome-mcp-servers/pull/23976)) and job search ([#24960](https://github.com/punkpeye/awesome-mcp-servers/pull/24960)).

On submission compliance, 17 of 20 sampled PRs carry `has-glama`. The other three carry `missing-glama`: [#12344](https://github.com/punkpeye/awesome-mcp-servers/pull/12344), [#24967](https://github.com/punkpeye/awesome-mcp-servers/pull/24967) and [#24963](https://github.com/punkpeye/awesome-mcp-servers/pull/24963).

## 8. Backlog Watch

| PR | Opened | Age | Why it needs attention |
|---|---|---|---|
| [#12344](https://github.com/punkpeye/awesome-mcp-servers/pull/12344) CastleMap update | 2026-08-17 | 131 days | One-line change, refreshed today to avoid conflicts; needs a manual decision on the `duplicate` label |
| [#18656](https://github.com/punkpeye/awesome-mcp-servers/pull/18656) ModelLens | 2026-11-05 | 51 days | Has `has-glama` and `valid-name` labels but is still open |
| [#23976](https://github.com/punkpeye/awesome-mcp-servers/pull/23976) agenteca-mcp | 2026-12-20 | 6 days | Still open; worth including in the next review batch |

**Suggested maintainer action:** review #12344 and #18656 first, then batch-process compliant new submissions. Ask the three `missing-glama` submitters to complete their listings.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Project Digest: 2026-12-26

## 1. Today's Overview
Activity was light and consisted entirely of server submissions: 7 pull requests were updated in the last 24 hours (6 open, 1 closed), with no issue updates and no new releases. Six of the seven titles explicitly describe remote (hosted) MCP servers; the seventh, SandboxAPIs, doesn't say in the data provided. Contributor interest is visible, but the data shows no confirmed merges. The open PRs have been waiting between 10 and 105 days, which suggests review throughput is worth watching.

## 3. Project Progress
- **Closed:** [#7740 Add anclum remote MCP server](https://github.com/docker/mcp-registry/pull/7740), closed 30 days after opening. It proposed a read-only, no-auth search service over MCP servers, agent skills and AI tools. The data doesn't show whether it was merged or rejected, or why.
- **Features and fixes:** No confirmed additions to the catalogue and no fixes in this window.

## 4. Community Hot Topics
Comment counts are unavailable (reported as `undefined`) and all listed PRs have 0 👍, so they can't be ranked by engagement. These are the notable submissions by theme:

| PR | Submission | What it suggests publishers want |
|---|---|---|
| [#5073](https://github.com/docker/mcp-registry/pull/5073) | Zambo: "verifiable work layer" with 153 tools | Distribution for large, multi-tool hosted platforms |
| [#5485](https://github.com/docker/mcp-registry/pull/5485) | SandboxAPIs: read-only replicas of 21 developer and SaaS APIs | Test environments for agents that don't touch live systems |
| [#9003](https://github.com/docker/mcp-registry/pull/9003) | Videofy: OAuth 2.1 with PKCE and dynamic client registration | Standards-based authentication for hosted servers |
| [#8830](https://github.com/docker/mcp-registry/pull/8830) | PixelVault: image, video and audio service | Media capabilities for agents |

## 5. Bugs & Stability
No bugs, crashes or regressions appear in today's data, and no fix PRs were updated. With no issue activity at all, this is not by itself evidence that the registry is stable.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests were filed, and there are no releases to indicate version timing. The submissions offer indirect signals:
- **Remote servers:** Hosted endpoints dominate this batch, so remote-server validation and review guidance are likely to matter.
- **Authentication variety:** The batch includes both no-auth endpoints (anclum, SuanLinFang's unauthenticated discovery) and OAuth (Videofy, PixelVault's `/oauth` endpoint). Clear handling of both would help.
- **Closed-source services:** [#7711 Football Finder](https://github.com/docker/mcp-registry/pull/7711) states that its source is not public. Trust and verification criteria for such entries are a possible policy topic.

No roadmap items can be predicted with confidence from this data.

## 7. User Feedback Summary
The data contains no end-user feedback, so satisfaction can't be assessed. The PR authors are publishers, and their submissions point to these intended use cases:
- Finding tools by task (anclum)
- Testing agents against API replicas (SandboxAPIs)
- Media handling (PixelVault, Videofy)
- Consumer lookups such as football match search (Football Finder)

[#5073](https://github.com/docker/mcp-registry/pull/5073) reports that local validation with `go run ./cmd/validate` passed all checks. This is the author's own report.

## 8. Backlog Watch
All six open PRs, oldest first. Whether maintainers have already responded can't be determined without comment data, and a recent update date doesn't necessarily mean a review happened.

| PR | Submission | Opened | Age (days) |
|---|---|---|---|
| [#5073](https://github.com/docker/mcp-registry/pull/5073) | Zambo | 2026-09-12 | 105 |
| [#5485](https://github.com/docker/mcp-registry/pull/5485) | SandboxAPIs | 2026-10-06 | 81 |
| [#7089](https://github.com/docker/mcp-registry/pull/7089) | SuanLinFang | 2026-11-14 | 42 |
| [#7711](https://github.com/docker/mcp-registry/pull/7711) | Football Finder | 2026-11-25 | 31 |
| [#8830](https://github.com/docker/mcp-registry/pull/8830) | PixelVault | 2026-12-14 | 12 |
| [#9003](https://github.com/docker/mcp-registry/pull/9003) | Videofy | 2026-12-16 | 10 |

**Suggested priority:** Check [#5073](https://github.com/docker/mcp-registry/pull/5073) and [#5485](https://github.com/docker/mcp-registry/pull/5485) first, as both have been open for more than 80 days. Their broad scope (153 tools and 21 API replicas) may call for more review effort.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (official) Project Digest: 2026-12-26

## 1. Today's Overview
Activity was light: three open issues and one open PR were updated in the last 24 hours, with nothing closed, merged or released. Discussion centers on access to the plugin directory, where [#7024](https://github.com/anthropics/claude-plugins-official/issues/7024) has 57 comments and 15 👍. A newly reported bug in `security-guidance` ([#7457](https://github.com/anthropics/claude-plugins-official/issues/7457)) deserves prompt triage because it affects how the hook finds the repository for commits and pushes. The Telegram plugin accounts for one new feature request and the only updated PR.

## 3. Project Progress
No PRs were merged or closed today.

One draft remains in flight: [PR #7048](https://github.com/anthropics/claude-plugins-official/pull/7048), "telegram: eleven fixes for messages that never arrive" (noahzweben, updated 2026-12-25). It has one commit per fix, and the author offers to split it. Commits 1 and 7 are flagged as most urgent.

## 4. Community Hot Topics
**[#7024: How can an organization become Verified?](https://github.com/anthropics/claude-plugins-official/issues/7024)** (57 comments, 15 👍)
- Since about 2026-11-05, the directory has accepted command hooks and local MCP servers only from Verified organizations.
- The title asks how an organization can obtain that status.
- **Underlying need:** a clear, documented route to verification, so publishers can plan around the restriction.

The other two issues have no comments or reactions yet.

## 5. Bugs & Stability
**High: [#7457](https://github.com/anthropics/claude-plugins-official/issues/7457), `security-guidance` fails to resolve the repository after a leading `#` comment**
- **Trigger:** a Bash command with a `#` comment before `cd` or `git -C`.
- **Effect:** `toplevel_from_command` returns `None`, and the hook carries on with a fallback directory, apparently the session's (the summary is truncated).
- **Risk:** my inference is that commits or pushes to another repository could be checked against the wrong one, or missed.
- **Regression:** reported as present since version 2.0.20.
- **Fix PR:** none appears in today's data.

**Message delivery (ongoing, not new today):** [PR #7048](https://github.com/anthropics/claude-plugins-official/pull/7048) addresses cases where Telegram messages never arrive. It is still a draft.

## 6. Feature Requests & Roadmap Signals
**[#7456: Telegram topics in private chats, one Claude Code session per topic](https://github.com/anthropics/claude-plugins-official/issues/7456)**
- It asks the plugin (v0.0.7) to use `message_thread_id`, supported for private chats since Bot API 9.3.
- The use case is a personal assistant bot with a separate conversation for each subject.

**Outlook:** I would not expect topic support in the next version. The request is one day old with no responses, and session-per-topic routing is likely a larger change than a bug fix. Fixes from #7048 are the more plausible near-term Telegram changes, though its draft status leaves timing open.

## 7. User Feedback Summary
- **Publishing friction:** the Verified-only rule in #7024 limits what unverified organizations can list, and the long thread suggests it matters to many participants.
- **Reliability of safety tooling:** #7457 shows that an ordinary shell habit, commenting a command, can disrupt the security hook's repository detection.
- **Messaging reliability:** #7048 points to several separate paths by which Telegram messages can be lost.
- **Richer assistant workflows:** #7456 shows interest in using Telegram as a multi-conversation front end to Claude Code.

The data contains no explicit positive feedback, and the sample is too small to judge overall satisfaction.

## 8. Backlog Watch
| Item | Age | Why it needs attention |
|---|---|---|
| [#7024](https://github.com/anthropics/claude-plugins-official/issues/7024) | 50 days | Heavily discussed policy question that is still open. The data does not show whether a maintainer has replied. |
| [PR #7048](https://github.com/anthropics/claude-plugins-official/pull/7048) | 47 days | The author says they need two things from a human. A decision on splitting the PR could also help review. |
| [#7457](https://github.com/anthropics/claude-plugins-official/issues/7457) | New | Not yet backlog, but should be triaged early given its security relevance. |

**Health assessment:** today's data shows continued user engagement but no completed work. The main priorities are answering the verification question, triaging #7457 and moving #7048 toward review. One day of activity is not enough to establish a trend.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Project Digest: 2026-12-26

Repository: [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)

## 1. Today's Overview

Submission activity was steady, with 9 pull requests updated in the last 24 hours (6 opened on December 26 and 3 on December 25). All 9 remain open, so nothing was merged or closed. There were no issue updates and no new releases. All of the PRs propose new skill listings, which points to continued contributor interest, but this one-day window can't show how quickly maintainers review them.

*Note: the source data names these PRs under `VoltAgent/claude-code-skills`. The links below use the `awesome-agent-skills` repository named for this digest, so check that they resolve.*

## 2. Project Progress

No PRs were merged or closed today, so no listings were added and no fixes landed.

**Pending additions by category:**

| Category | PRs | Count |
|---|---|---|
| Specialized Domains | #1861, #1864, #1867 | 3 |
| Development and Testing | #1866, #1868 | 2 |
| Context Engineering | #1869 | 1 |
| Marketing | #1865 | 1 |
| Productivity and Collaboration | #1862 | 1 |
| Not stated in the summary | #1863 | 1 |

## 3. Community Hot Topics

No ranking is possible: comment counts are missing from the data, all 9 PRs show 0 👍 reactions, and there are no active issues. The submissions below stand out by scope.

- **[#1868: froala/froala-skills](https://github.com/VoltAgent/awesome-agent-skills/pull/1868)**: 10 skills, described as official, for integrating and maintaining the Froala HTML editor. It suggests that vendors see skills as a way to support their products inside coding assistants.
- **[#1863: bump-tools-mcp](https://github.com/VoltAgent/awesome-agent-skills/pull/1863)**: 8 audio skills plus a remote MCP server exposing 36 tools. It combines instructions with hosted tooling.
- **[#1864: dubai-property-skills](https://github.com/VoltAgent/awesome-agent-skills/pull/1864)**: 5 skills with Python calculators for Dubai property fees, mortgage limits and rent caps. It reflects demand for jurisdiction-specific rules.
- **[#1861: defi-agent-skills](https://github.com/VoltAgent/awesome-agent-skills/pull/1861)**: 3 skills covering prediction-market intelligence, trading and cross-chain swaps.

**Other submissions:**
- [#1869: KRouter](https://github.com/VoltAgent/awesome-agent-skills/pull/1869), context engineering
- [#1867: solana-token-safety](https://github.com/VoltAgent/awesome-agent-skills/pull/1867), pre-trade token screening
- [#1866: igotchu](https://github.com/VoltAgent/awesome-agent-skills/pull/1866), 218 checks across 12 audit domains
- [#1865: neougc/agent-skills](https://github.com/VoltAgent/awesome-agent-skills/pull/1865), video ad analysis and model price quotes
- [#1862: invoice2sheet-local](https://github.com/VoltAgent/awesome-agent-skills/pull/1862), local invoice extraction

## 4. Bugs & Stability

No bugs, crashes or regressions were reported in the last 24 hours, and none of the PR summaries describes a fix.

**Review considerations (not reported defects):**
- **Funds at risk:** [#1861](https://github.com/VoltAgent/awesome-agent-skills/pull/1861) involves local transaction signing for trading, and [#1867](https://github.com/VoltAgent/awesome-agent-skills/pull/1867) produces safety scores that could influence trades. Both merit a security review.
- **Remote dependency:** [#1863](https://github.com/VoltAgent/awesome-agent-skills/pull/1863) relies on an external MCP endpoint.
- **Accuracy:** [#1864](https://github.com/VoltAgent/awesome-agent-skills/pull/1864) encodes legal and financial rules that may go out of date.

## 5. Feature Requests & Roadmap Signals

No feature requests were filed, and there is not enough evidence to predict the contents of a next version. The submissions do show where contributors are heading:

- **Finance and crypto:** #1861, #1867
- **Local or zero-dependency execution:** #1861, #1862
- **Verification and auditing:** #1866, #1867
- **Multi-skill bundles:** #1861, #1863, #1864, #1865, #1868

If bundles keep arriving, maintainers may want a clear rule on whether each repository gets one entry or several.

## 6. User Feedback Summary

There is no direct user feedback today, so satisfaction can't be assessed. The PR descriptions indicate these intended use cases, as stated by submitters and not independently verified:

- Integrating, troubleshooting and upgrading third-party software (#1868)
- Checking risk before a trade (#1867)
- Extracting invoice data without sending it to a server (#1862)
- Comparing costs before rendering video (#1865)
- Calculating regulated property costs (#1864)

## 7. Backlog Watch

No long-unanswered items can be identified, because the data covers only items updated in the last 24 hours. The immediate queue is the 9 open PRs. The three opened on December 25 ([#1861](https://github.com/VoltAgent/awesome-agent-skills/pull/1861), [#1862](https://github.com/VoltAgent/awesome-agent-skills/pull/1862), [#1863](https://github.com/VoltAgent/awesome-agent-skills/pull/1863)) are the oldest in this set. A full backlog review would need all open issues and PRs, with their comment history.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*