# MCP Ecosystem Digest 2026-12-01

> Issues: 41 | PRs: 28 | Projects covered: 7 | Generated: 2026-11-30 19:54 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest — 2026-12-01

## 1. Today's Overview
Activity was very high but almost entirely maintainer-driven: 41 issues and 28 PRs were updated in 24h, and 27 of the 28 PRs and 33 of the 41 issues were closed. The work was a coordinated **v2.7.0 release-prep sweep** led by `cliffhall`. Per-server tracker issues (#5694–#5699) were opened, fixes were merged, and temporary "do not merge" rollup PRs were used to check CI on the combined trees. The only open PR is the Changesets bot's [#5720 "chore: version packages"](https://github.com/modelcontextprotocol/servers/pull/5720), so a v2.7.0 publish looks imminent. No releases shipped today. Project health looks strong, with fast triage and a short turnaround from issue to PR to close.

## 2. Releases
No new releases. [PR #5720](https://github.com/modelcontextprotocol/servers/pull/5720) is the pending version bump. Trackers cover Everything, Memory, Fetch, Filesystem, Git and Time at v2.7.0.

## 3. Project Progress
Merged/closed PRs by server:

- **Memory (largest batch, tracker #5696):**
  - [#5707](https://github.com/modelcontextprotocol/servers/pull/5707): `create_entities` stores a repeated observation once.
  - [#5708](https://github.com/modelcontextprotocol/servers/pull/5708): `create_relations` now reports a `skipped` array.
  - [#5711](https://github.com/modelcontextprotocol/servers/pull/5711): a repeated delete item is counted once.
  - [#5713](https://github.com/modelcontextprotocol/servers/pull/5713): a missing memory-file directory gives an actionable error on every tool.
  - [#5719](https://github.com/modelcontextprotocol/servers/pull/5719): crash-left lock guards are cleared by rename-aside, fixing a race.
  - [#5724](https://github.com/modelcontextprotocol/servers/pull/5724): Set/Map lookups in the write tools (~79x faster at 10k relations).
  - [#5715](https://github.com/modelcontextprotocol/servers/pull/5715): deterministic heartbeat test.
  - [#5706](https://github.com/modelcontextprotocol/servers/pull/5706): README on unreadable lines.
  - [#5705](https://github.com/modelcontextprotocol/servers/pull/5705) and [#5701](https://github.com/modelcontextprotocol/servers/pull/5701): characterization tests.
- **Git (tracker #5697):**
  - [#5727](https://github.com/modelcontextprotocol/servers/pull/5727): `git_branch` returns bare branch names.
  - [#5726](https://github.com/modelcontextprotocol/servers/pull/5726): ISO-8601 dates are accepted in `GIT_AUTHOR_DATE` and `GIT_COMMITTER_DATE`.
  - [#5722](https://github.com/modelcontextprotocol/servers/pull/5722): all tool input properties are described.
  - [#5710](https://github.com/modelcontextprotocol/servers/pull/5710): the server instructions name `--repository`.
- **Everything:**
  - [#5703](https://github.com/modelcontextprotocol/servers/pull/5703): an unusable gzip limit falls back to the default.
  - [#5702](https://github.com/modelcontextprotocol/servers/pull/5702): tests that error paths leak no credentials.
- **Filesystem:**
  - [#5704](https://github.com/modelcontextprotocol/servers/pull/5704): `oldText` schema wording.
  - [#5712](https://github.com/modelcontextprotocol/servers/pull/5712): ship the LICENSE in the package.
  - [#5714](https://github.com/modelcontextprotocol/servers/pull/5714): the same LICENSE fix for the other three TS servers.
- **Time:** [#5716](https://github.com/modelcontextprotocol/servers/pull/5716) fixes `is_dst` for negative-DST zones.
- **Fetch:** [#5721](https://github.com/modelcontextprotocol/servers/pull/5721) fixes Readability tests that failed under load.
- **Infra and docs:**
  - [#5725](https://github.com/modelcontextprotocol/servers/pull/5725): Docker images now exit on `docker stop`.
  - [#5709](https://github.com/modelcontextprotocol/servers/pull/5709): extends the GitHub pacing rule to expensive reads.
- **Rollups, closed without merging:** [#5717](https://github.com/modelcontextprotocol/servers/pull/5717), [#5718](https://github.com/modelcontextprotocol/servers/pull/5718), [#5729](https://github.com/modelcontextprotocol/servers/pull/5729) and [#5730](https://github.com/modelcontextprotocol/servers/pull/5730).

## 4. Community Hot Topics
Comment counts are low, with a maximum of 6, and no issue has meaningful 👍 reactions.

- [#5609](https://github.com/modelcontextprotocol/servers/issues/5609) (6 comments): the memory README does not explain skipped or unreadable lines. Operators need to know how to recover a corrupted memory file.
- [#5653](https://github.com/modelcontextprotocol/servers/issues/5653), [#5647](https://github.com/modelcontextprotocol/servers/issues/5647) and [#5641](https://github.com/modelcontextprotocol/servers/issues/5641) (4 comments each): consistency of tool semantics and schemas for agents.
- [#5636](https://github.com/modelcontextprotocol/servers/issues/5636) (4 comments, open): `interface-diff` swallows the git error.
- The common theme is that **tool metadata and result clarity matter for LLM callers**. Examples are undescribed parameters, ambiguous "Deleted N of M" messages and a `* ` prefix in branch names.

## 5. Bugs & Stability
Ranked by impact. All but #5176 and #5636 have fixes merged.

1. [#5624](https://github.com/modelcontextprotocol/servers/issues/5624): a lock-guard race could remove a live guard, risking concurrent writes. Fixed by #5719.
2. [#5641](https://github.com/modelcontextprotocol/servers/issues/5641): the `git_branch` `* ` prefix broke downstream checkout, diff and merge calls. Fixed by #5727.
3. [#5690](https://github.com/modelcontextprotocol/servers/issues/5690): `git_commit` rejected ISO-8601 dates. Fixed by #5726.
4. [#5689](https://github.com/modelcontextprotocol/servers/issues/5689): raw ENOENT on writes while reads silently succeeded. Fixed by #5713.
5. [#5653](https://github.com/modelcontextprotocol/servers/issues/5653), [#5654](https://github.com/modelcontextprotocol/servers/issues/5654) and [#5655](https://github.com/modelcontextprotocol/servers/issues/5655): memory count and skip reporting. Fixed by #5707, #5708 and #5711.
6. [#5686](https://github.com/modelcontextprotocol/servers/issues/5686): inverted `is_dst` for Europe/Dublin. Fixed by #5716.
7. [#5642](https://github.com/modelcontextprotocol/servers/issues/5642): a non-numeric gzip cap silently disabled the limit. Fixed by #5703.
8. [#5611](https://github.com/modelcontextprotocol/servers/issues/5611): five Docker images ignored `docker stop`. Fixed by #5725.
9. Flaky tests [#5680](https://github.com/modelcontextprotocol/servers/issues/5680) and [#5658](https://github.com/modelcontextprotocol/servers/issues/5658). Fixed by #5715 and #5721.
10. **Still open:**
    - [#5176](https://github.com/modelcontextprotocol/servers/issues/5176): the string `"null"` arrives as `None`. It is blocked on python-sdk#3055.
    - [#5636](https://github.com/modelcontextprotocol/servers/issues/5636): `interface-diff` reports the wrong cause. It has no linked fix PR.

## 6. Feature Requests & Roadmap Signals
- [#5731](https://github.com/modelcontextprotocol/servers/issues/5731): the memory `read_graph` description contradicts its filtering parameters. This is a small fix and a likely candidate for the next memory release.
- [#5687](https://github.com/modelcontextprotocol/servers/issues/5687): Events webhook delivery in Everything. It is waiting on typescript-sdk#3209, so it is unlikely in v2.7.0.
- [#5657](https://github.com/modelcontextprotocol/servers/issues/5657): run the MCP conformance suite in the gate and CI. It signals a push for protocol correctness.
- [#5659](https://github.com/modelcontextprotocol/servers/issues/5659): a public agent skill to steer agents to `mcp-server-git` over shell git. It was closed today.
- [#5723](https://github.com/modelcontextprotocol/servers/issues/5723): a request for a delete tool in filesystem. It is likely to meet resistance on safety grounds, and the reporter selected the "everything" server by mistake.
- [#5728](https://github.com/modelcontextprotocol/servers/issues/5728): an opt-in MergeSeal GitHub Action for agent-authored PRs. It is a third-party tool proposal.

## 7. User Feedback Summary
Reporters are mostly integrators writing custom Python JSON-RPC clients, plus a few automated test harnesses. Their pain points:
- Tool output and schema text that misleads an LLM or client: [#5688](https://github.com/modelcontextprotocol/servers/issues/5688), [#5731](https://github.com/modelcontextprotocol/servers/issues/5731), [#5647](https://github.com/modelcontextprotocol/servers/issues/5647).
- Silent failures: [#5642](https://github.com/modelcontextprotocol/servers/issues/5642), [#5654](https://github.com/modelcontextprotocol/servers/issues/5654).
- Packaging and licensing clarity: [#5639](https://github.com/modelcontextprotocol/servers/issues/5639).
- Operational behavior such as Docker shutdown and file locks.

Maintainers responded quickly, with most issues closed within days. Some reports look like unsolicited promotion, for example [#5660](https://github.com/modelcontextprotocol/servers/issues/5660) and [#5728](https://github.com/modelcontextprotocol/servers/issues/5728).

## 8. Backlog Watch
- [#5176](https://github.com/modelcontextprotocol/servers/issues/5176): open since 2026-10-19 and blocked on an upstream SDK fix.
- [#5061](https://github.com/modelcontextprotocol/servers/issues/5061): open since 2026-10-07. It asks for a GitHub App so sweep-filed issues can be added to the V2 board.
- [#5636](https://github.com/modelcontextprotocol/servers/issues/5636): a bug in repo tooling with no fix PR.
- [#5657](https://github.com/modelcontextprotocol/servers/issues/5657): conformance suite integration, with a single comment so far.
- [#5687](https://github.com/modelcontextprotocol/servers/issues/5687): waiting on the SDK.
- [#5720](https://github.com/modelcontextprotocol/servers/pull/5720): the release PR needs a maintainer to merge it.
- New and untriaged: [#5731](https://github.com/modelcontextprotocol/servers/issues/5731), [#5728](https://github.com/modelcontextprotocol/servers/issues/5728) and [#5723](https://github.com/modelcontextprotocol/servers/issues/5723).

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison: MCP Ecosystem, 2026-12-01

## 1. Ecosystem Overview

The projects in this set are mostly the **MCP supply chain**, not agent runtimes. They cover the reference servers, the official registry, three curated catalogs (Awesome MCP Servers, Docker MCP Registry, Awesome Claude Code and Agent Skills lists) and the Claude plugin marketplace. Submission volume is very high: PR numbers passed #21250 on Awesome MCP Servers and #7970 on Docker MCP Registry. Maintainer throughput is much lower, and only the reference servers are clearing work. Hosted remote servers, guardrails and cross-agent skills are growing fastest. Trust, integrity and provenance are the recurring concerns.

## 2. Activity Comparison

| Project | Issues updated | PRs updated | Release | Health (1–10) | Note |
|---|---|---|---|---|---|
| MCP Servers | 41 (33 closed) | 28 (27 closed) | None; v2.7.0 PR #5720 pending | **9** | Release-prep sweep, fast triage |
| MCP Registry | 3 (all open) | 3 (1 closed) | None | **6** | Slow, security-focused design phase |
| Awesome MCP Servers | 0 | 184 (169 open, 15 closed) | None | **6** | Heavy intake, review bottleneck |
| Docker MCP Registry | 3 (all closed) | 50 (47 open, 3 closed) | None | **5** | Submission-heavy, little visible review |
| Claude Plugins (official) | 1 | 6 (1 closed) | None | **5** | Stalled SHA bumps (#6451) block a partner |
| Awesome Claude Code | 36 (28 open, 8 closed) | 0 | None | **5** | Issue-form intake; no merge activity |
| Awesome Agent Skills | 0 | 11 (all open) | None | **6** | Healthy intake; no review yet, but the PRs are only about a day old |

The health scores are my own judgment. They weigh closure rate, review activity and the risk of backlog growth.

## 3. MCP Servers's Position

**Advantages**
- **Only project with a visible close loop.** 27 of 28 PRs and 33 of 41 issues were closed in 24h. Every peer shows stalled or growing queues.
- **Release discipline.** It uses per-server trackers (#5694–#5699), Changesets and rollup PRs to check CI on combined trees before publishing v2.7.0.
- **It sets the reference semantics** that the catalogs list and the registry describes.

**Technical approach differences**
- It ships code in several languages (TypeScript and Python servers such as Memory, Git, Fetch and Time) and deals with correctness at the tool level: schemas, error messages, locking and Docker shutdown. The registry is metadata and validation, and the catalogs are listings.
- Its quality work is aimed at LLM callers: described parameters, bare branch names and a `skipped` array in results.

**Community size**
- It is the smallest by item volume, though still sizable at 69 items. Awesome MCP Servers has 184 PRs, Docker MCP Registry 50 and Awesome Claude Code 36. This is because it is a code project with a maintainer-led flow, not a submission queue. Contributors are mostly integrators and test harnesses, with a few promotional submissions (#5660, #5728).

**Weak spots**
- Two items are open: #5176, blocked on python-sdk#3055, and #5636, which has no fix PR. #5687 (Events webhooks) depends on typescript-sdk#3209, so the servers' roadmap partly depends on the SDKs.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| **Trust, integrity and provenance** | MCP Registry, Awesome MCP Servers, Docker MCP Registry, Awesome Claude Code, Awesome Agent Skills | Content hashes for npm/PyPI/OCI (#1783), tool fingerprinting (#82), scan receipts (#1404), endpoint ownership (#1860), signature-based authorization (Docker #7970), a verifiable payment trail (Skills #1526) |
| **Agent guardrails and safe defaults** | Awesome MCP Servers, Awesome Claude Code, MCP Servers, Claude Plugins | Read-only proxies, confirmation gates, secret scanning, sandboxing (Claude Code #3762, #3741), and fixes for destructive commands (Plugins #7247) |
| **Tool metadata clarity for LLMs** | MCP Servers, MCP Registry | Undescribed parameters, ambiguous result messages (#5647, #5731), and unclear npm launch semantics (Registry #1939) |
| **Remote and hosted servers** | Docker MCP Registry, Awesome MCP Servers, MCP Servers | Streamable HTTP with OAuth 2.1 and API keys, and webhook delivery (#5687) |
| **Cross-agent portability** | Awesome Agent Skills, Awesome Claude Code, Awesome MCP Servers | One SKILL.md across Claude Code, Codex, Cursor and Copilot |
| **Orchestration, memory and observability** | Awesome Claude Code, Docker MCP Registry | Kanban-style multi-session tooling, session handoff, cost and usage monitoring, shared agent rooms and graph memory |
| **Automated pipelines that stall** | Claude Plugins, Awesome Claude Code, MCP Servers | SHA bumps (#6451), validation bots that auto-close (#3751), and the conformance suite in CI (#5657) |

## 5. Differentiation Analysis

| Project | Role | Target users | Architecture |
|---|---|---|---|
| MCP Servers | Reference implementations | Integrators, SDK authors | Code and releases, with a monorepo and trackers |
| MCP Registry | Canonical metadata and discovery | Publishers, clients, scanners | `server.json` schema, validators and `_meta` extensions |
| Awesome MCP Servers | Broad curated directory | Developers looking for servers | Markdown list with PR bot checks (Glama, emoji and name validation) |
| Docker MCP Registry | Containerised catalog | Docker users and hosting providers | YAML entries, local containers and remote endpoints |
| Claude Plugins (official) | Marketplace for one vendor | Claude Code users and partners | Plugin manifests, pinned SHAs and bump bots |
| Awesome Claude Code | Tooling around one agent | Claude Code power users | Issue-form intake with a validation bot |
| Awesome Agent Skills | Cross-agent skills | Multi-agent developers | PR-based list of SKILL.md repositories |

The main split is between **producers of correctness** (Servers, Registry) and **aggregators** (the four lists and catalogs). The Registry and Docker catalog differ on trust: the first defines schemas and integrity, and the second is a hosted-service front door.

## 6. Community Momentum & Maturity

- **Tier 1, rapidly iterating:** MCP Servers, which is closing nearly everything it opens, with a release imminent.
- **Tier 2, high intake, review-limited:** Awesome MCP Servers (169 open PRs), Docker MCP Registry (47 open) and Awesome Claude Code (28 open issues, 0 PRs). Contributors are interested, but throughput is the limit.
- **Tier 3, slow or stalled:** MCP Registry (#82 open for about 18 months, #1404 about 5 months) and Claude Plugins (four of five open PRs older than 3 weeks, with no comments).
- **Too early to judge:** Awesome Agent Skills. Its 11 PRs are about a day old, and none has been reviewed yet.
- **Stabilizing:** the reference servers' tool surface (v2.7.0). The registry schema is still being extended, with integrity and scan fields.

## 7. Trend Signals

1. **Trust is becoming the main gap.** Five of the seven projects have integrity, provenance, guardrail or sandboxing items, from tool-poisoning defences to signed authorization. Developers should expect clients to start requiring verifiable metadata, and should plan for hashes and scan receipts.
2. **Remote servers are replacing local stdio.** Docker's submissions are mostly hosted streamable-HTTP servers with OAuth. Building for remote deployment, auth and webhooks is increasingly the default.
3. **Tool descriptions are an interface for LLMs.** The Servers fixes show that parameter text and result wording cause real agent failures. Treat schema and error text as tested product surface.
4. **Portability is expected.** Skills and servers are written to work across Claude Code, Codex, Cursor and Copilot, so avoid vendor-specific assumptions.
5. **Curation is the bottleneck.** Submissions outpace review in the lists and catalogs. Expect more automation (validation bots, batch merging), and be aware of the bot failure modes seen here (auto-closing pending items, duplicates, stuck bump PRs).
6. **Safety-by-default is a selling point.** Read-only modes, allowlists and confirmation prompts feature in submissions, and the `/clean_gone` data-loss risk (#7247, closed unmerged) shows what is at stake.

**Caveats:** Several digests lack comment counts or merge-versus-close detail (Registry #1936, Awesome MCP Servers #19206, Docker's 3 closed PRs). Health scores are subjective, and the figures cover one 24h window.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry (official) Digest — 2026-12-01

## 1. Today's Overview
Activity is low-to-moderate: 3 issues and 3 PRs were updated in the last 24h, with no new releases. All three issues are open, and most are older threads that were revisited. The one PR closure (#1936) is a validator-hardening fix. Discussion centers on supply-chain trust: content integrity, tool-signature fingerprinting, and security-scan receipts. Overall the project looks healthy but is in a slow-moving, security-focused design phase.

## 2. Releases
No new releases.

## 3. Project Progress
- **[#1936](https://github.com/modelcontextprotocol/registry/pull/1936) (closed)**: `fix(validators): reject "." and ".." as package identifier or version`. The npm, PyPI, NuGet and cargo validators build request paths with `url.PathEscape`. That function encodes `/` but not `.`. A value of exactly `.` or `..` therefore stayed a dot segment in the request path, which is a path-traversal-style input-validation gap. The PR was marked closed. The data doesn't say whether it was merged or closed unmerged, so check before assuming the fix landed.

No other PRs were merged today.

## 4. Community Hot Topics
- **[#82](https://github.com/modelcontextprotocol/registry/issues/82) — Preventing tool poisoning (41 comments, 👍1)**: This is the most-discussed item. It was opened in May 2025 and is explicitly labelled "not go-live blocker". The idea is for `server.json` submitters to list every tool their server may invoke. The registry would fingerprint and store those tools so clients or third-party scanners can verify them. The underlying need is protection against rug-pull and tool-poisoning attacks, where a server changes its tool definitions after approval.
- **[#1783](https://github.com/modelcontextprotocol/registry/issues/1783) — Optional content-integrity fields for npm/PyPI/OCI (11 comments)**: MCPB packages already carry `fileSha256`, but npm and PyPI entries have no equivalent. OCI entries can only embed a digest in the image reference. Clients therefore cannot verify that the installed bytes match what the registry entry describes.
- **[#1404](https://github.com/modelcontextprotocol/registry/pull/1404) — Security-scan receipt `_meta` extension (v1)**: Open since June 2026. It resolves #1273 and adds an optional `io.modelcontextprotocol.registry/security-scan…` extension. It is a small, scoped v1 that came out of a multi-contributor design discussion.

These three share one theme: verifiable provenance and integrity for registry entries, which is the main driver of community interest.

## 5. Bugs & Stability
No crashes or regressions were reported today. By severity:
1. **Input validation (security-relevant)**: [#1936](https://github.com/modelcontextprotocol/registry/pull/1936) fixes the `.` / `..` path-segment gap in the package validators. It is closed; confirm whether it was merged.
2. **Trust-model gap**: [#1860](https://github.com/modelcontextprotocol/registry/issues/1860) reports that 1,335 reverse-DNS endpoints (about 4.9% of the total) have no runnable check that the endpoint matches the namespace. This follows #494 removing the domain requirement in Nov 2025. It is a measurement and design concern, not a defect, and no fix PR exists yet.

## 6. Feature Requests & Roadmap Signals
- **Content-integrity fields** ([#1783](https://github.com/modelcontextprotocol/registry/issues/1783)): This is a plausible near-term schema addition. It is optional and backward-compatible, and it parallels the existing MCPB `fileSha256`.
- **Security-scan receipts** ([#1404](https://github.com/modelcontextprotocol/registry/pull/1404)): This is the most mature item, since it already has a PR. It is the likeliest to ship soon, once it gets maintainer review.
- **Tool fingerprinting** ([#82](https://github.com/modelcontextprotocol/registry/issues/82)): It has high interest but has been open for 18 months. It is a larger design change, so it is unlikely in the next version.
- **Endpoint-ownership verification** ([#1860](https://github.com/modelcontextprotocol/registry/issues/1860)): It is an emerging proposal built on measured data, and it is early.

## 7. User Feedback Summary
- Publishers and consumers want **verifiable integrity** across all package types, not only MCPB.
- Clients want trustworthy signals about **who controls a remote endpoint**. `io.github.*` publishers and PaaS-hosted servers were the reason the domain requirement was dropped.
- Documentation gaps remain. [#1939](https://github.com/modelcontextprotocol/registry/pull/1939) clarifies how npm stdio launch commands are derived and where `runtimeArguments` belong, which relates to #650. This suggests new publishers find invocation semantics unclear.

## 8. Backlog Watch
- **[#82](https://github.com/modelcontextprotocol/registry/issues/82)**: Open about 18 months with 41 comments and no resolution. It needs a maintainer decision on scope, or on splitting it into actionable pieces.
- **[#1404](https://github.com/modelcontextprotocol/registry/pull/1404)**: Open about 5 months with 0 reactions. A converged design is waiting on review.
- **[#1783](https://github.com/modelcontextprotocol/registry/issues/1783)** and **[#1860](https://github.com/modelcontextprotocol/registry/issues/1860)**: Both are recent, with limited maintainer visibility in the data. They are worth triaging into a single "integrity and provenance" roadmap theme alongside #82 and #1404.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Digest — 2026-12-01

## 1. Today's Overview
The repository saw no issue activity and no releases in the last 24 hours. All activity was in pull requests: 184 updated, of which 169 are open and 15 are merged or closed. Nearly every PR is a "please add my server" submission. Many arrived on 2026-11-30 (#21252–#21263). The PR numbers climbed past #21250, which points to a very high intake rate. Review capacity appears to be the bottleneck, not contributor interest. Activity is high, and the project's value is as a curated directory, not as shipped code.

## 2. Releases
No new releases.

## 3. Project Progress
The data gives only a count: 15 PRs were merged or closed. Only one of them appears in the top-20 sample. [#19206](https://github.com/punkpeye/awesome-mcp-servers/pull/19206), SalyyS1/mcp-slim (MCP token optimizer and secret firewall), was **closed** on 2026-11-30. The data doesn't say whether it was merged or rejected. It was opened on 2026-11-11, so it spent about 19 days in review.

I can't say which entries were merged, because the sample doesn't include them.

## 4. Community Hot Topics
The comment counts are all `undefined` and every sampled PR shows 0 👍. The comment data is missing, so I can't rank PRs by discussion. The sample is probably ordered by update time. These are the themes in the new submissions:

- **Safety and guardrails for agents.** This is the strongest theme.
  - [#21256](https://github.com/punkpeye/awesome-mcp-servers/pull/21256) Soloknuckle: a quality gate with secret scanning and destructive-command checks.
  - [#21261](https://github.com/punkpeye/awesome-mcp-servers/pull/21261) pgleash: a read-only Postgres proxy that blocks destructive statements.
  - [#21262](https://github.com/punkpeye/awesome-mcp-servers/pull/21262) webmcp-gate: asks the user before risky browser actions.
  - [#21254](https://github.com/punkpeye/awesome-mcp-servers/pull/21254) gamewarden: policy tiers, rate limits and kill switches for game agents.
  - [#19206](https://github.com/punkpeye/awesome-mcp-servers/pull/19206) mcp-slim: a secret firewall.
- **Coding agents and developer testing.** These are [#21258](https://github.com/punkpeye/awesome-mcp-servers/pull/21258) DAIV (a self-hosted GitLab/GitHub agent) and [#20794](https://github.com/punkpeye/awesome-mcp-servers/pull/20794) qikly (fault injection).
- **Vertical and domain servers.** Finance ([#21259](https://github.com/punkpeye/awesome-mcp-servers/pull/21259), [#21255](https://github.com/punkpeye/awesome-mcp-servers/pull/21255), [#21257](https://github.com/punkpeye/awesome-mcp-servers/pull/21257)), health ([#21253](https://github.com/punkpeye/awesome-mcp-servers/pull/21253)), marketing ([#13209](https://github.com/punkpeye/awesome-mcp-servers/pull/13209), [#20283](https://github.com/punkpeye/awesome-mcp-servers/pull/20283)), and media ([#20742](https://github.com/punkpeye/awesome-mcp-servers/pull/20742)).
- **Communication and local apps.** [#21252](https://github.com/punkpeye/awesome-mcp-servers/pull/21252) agent-kakao and [#20845](https://github.com/punkpeye/awesome-mcp-servers/pull/20845) keelhob (WordPress).

The underlying need is trust. Contributors want agents to act on real systems with controls like read-only defaults, confirmation prompts and allowlists.

## 5. Bugs & Stability
No issues were reported, and none of the sampled PRs is a bug fix. Nothing to rank. The only quality signal is the automated label set: `missing-glama` appears on [#21256](https://github.com/punkpeye/awesome-mcp-servers/pull/21256) and [#21259](https://github.com/punkpeye/awesome-mcp-servers/pull/21259). Those PRs lack the required Glama listing and will probably be blocked until it's added.

## 6. Feature Requests & Roadmap Signals
There are no issues, so there are no direct feature requests. The submissions imply where demand is heading:
- Guardrail, proxy and policy-enforcement servers are likely to be a growing share of the list.
- Hosted remote servers using Streamable HTTP are appearing next to stdio servers ([#21259](https://github.com/punkpeye/awesome-mcp-servers/pull/21259), [#21255](https://github.com/punkpeye/awesome-mcp-servers/pull/21255)).
- Niche and regional categories keep growing: Norwegian company data, KakaoTalk and the Chinese Bible.
- Contributors keep adding entries to Coding Agents, Finance & Fintech and Marketing. The sample suggests the maintainers may eventually want to split or reorganize those sections.

This is inference from the sample, not a stated roadmap.

## 7. User Feedback Summary
There's no direct user feedback, because the issue and comment data is empty. The submissions show what authors value:
- Local-first and self-hosted operation, with no external service.
- Safe defaults, such as read-only mode and allowlists.
- Compliance with the contribution rules. Authors point to Glama listings and backlink badges, and #20283 has a dedicated "Glama Backlink Verification" section.
- Disclosure of commercial affiliation. [#21260](https://github.com/punkpeye/awesome-mcp-servers/pull/21260) states "I'm the founder" up front.

Some PRs are marked with 🤖🤖🤖 in the title ([#13209](https://github.com/punkpeye/awesome-mcp-servers/pull/13209), [#15855](https://github.com/punkpeye/awesome-mcp-servers/pull/15855)). I read this as a convention for agent-submitted PRs. The sample doesn't confirm it.

## 8. Backlog Watch
Old PRs that are still open and need maintainer attention:
- [#13209](https://github.com/punkpeye/awesome-mcp-servers/pull/13209) afterlaunch/mcp (Marketing): opened 2026-08-30, about 3 months old, with all validation labels passing.
- [#15855](https://github.com/punkpeye/awesome-mcp-servers/pull/15855) skulitom/Anode (Windows GUI automation): opened 2026-10-06, about 8 weeks old, with all validation labels passing.
- [#20283](https://github.com/punkpeye/awesome-mcp-servers/pull/20283), [#20742](https://github.com/punkpeye/awesome-mcp-servers/pull/20742), [#20745](https://github.com/punkpeye/awesome-mcp-servers/pull/20745), [#20794](https://github.com/punkpeye/awesome-mcp-servers/pull/20794) and [#20845](https://github.com/punkpeye/awesome-mcp-servers/pull/20845) have waited 4–10 days.

**Health assessment:** Contribution volume is very high, and the sampled PRs pass the automated checks (`valid-name`, `has-glama`, `has-emoji`). With 169 PRs open, the queue is growing faster than it is cleared. Triage, batch merging of PRs that already pass the checks, or more automation would keep older submissions from going stale.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Digest, 2026-12-01

## 1. Today's Overview
The registry saw heavy submission traffic but no maintainer output. 50 PRs were updated in 24 hours: 47 are open and 3 are merged or closed. There were no new releases. Issues were quiet: the 3 updated issues were all closed, and none are open. Nearly all new PRs are remote MCP server submissions created on 2026-11-30, so contributor interest is high. The data shows no review activity in the top 20, and comment counts are undefined, so review throughput is unclear.

## 2. Releases
No new releases.

## 3. Project Progress
- The data does not list which 3 PRs were merged or closed, so I can't name specific catalog additions.
- The 3 closed issues are all duplicate CorpusIQ requests from one author (Ben-Home): [#4096](https://github.com/docker/mcp-registry/issues/4096), [#4495](https://github.com/docker/mcp-registry/issues/4495) and [#4770](https://github.com/docker/mcp-registry/issues/4770). They were created between June and August 2026 and all closed on 2026-11-30. This looks like a batch cleanup of a long-running request thread. Each issue has 1 comment.

## 4. Community Hot Topics
Comment counts are undefined for the PRs, so I ranked by recency and submission type. No item shows measurable discussion or 👍 reactions.
- **Ace Data Cloud bundle.** [#7807](https://github.com/docker/mcp-registry/pull/7807) groups 12 hosted endpoints (media, search, conversation) in one provider PR. Separate PRs also add the [Wan](https://github.com/docker/mcp-registry/pull/7967) and [HappyHorse](https://github.com/docker/mcp-registry/pull/7968) servers. Submitters seem unsure whether to bundle or split, and the review burden grows either way.
- **mambalabsdev scraper series.** Four PRs came from one author: [#7972 Luma Events](https://github.com/docker/mcp-registry/pull/7972), [#7973 Likee](https://github.com/docker/mcp-registry/pull/7973), [#7974 PageSpeed](https://github.com/docker/mcp-registry/pull/7974) and [#7975 Image/PDF OCR](https://github.com/docker/mcp-registry/pull/7975). This is demand for data-extraction tools.
- **Agent infrastructure.** [#7971 Memoreal](https://github.com/docker/mcp-registry/pull/7971) adds graph memory. [#7970 NTI Trust](https://github.com/docker/mcp-registry/pull/7970) adds deny-by-default authorization with ML-DSA-87 signatures. [#7969 Station](https://github.com/docker/mcp-registry/pull/7969) adds shared rooms for agents.
- **Web access.** [#7978 Wick](https://github.com/docker/mcp-registry/pull/7978) gives agents browser-grade fetching through Cronet.

The main theme is that **remote, hosted servers** (streamable-http with OAuth or API-key auth) now dominate submissions. Examples are [#7977 Crossly](https://github.com/docker/mcp-registry/pull/7977), [#7976 reelsfarm](https://github.com/docker/mcp-registry/pull/7976), [#7966 Graviola](https://github.com/docker/mcp-registry/pull/7966), [#7965 SearchPipe](https://github.com/docker/mcp-registry/pull/7965), [#7964 WatchFor](https://github.com/docker/mcp-registry/pull/7964) and [#7979 Arteon Tools](https://github.com/docker/mcp-registry/pull/7979). Local stdio containers, such as [#7963 Cleverence Label](https://github.com/docker/mcp-registry/pull/7963), are the minority.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported in the data, and there are no fix PRs. One possible process problem: [#4495](https://github.com/docker/mcp-registry/issues/4495) says "fork is currently blocked", which suggests the contributor hit a contribution barrier. The data doesn't say whether this is a registry problem or a user-side one.

## 6. Feature Requests & Roadmap Signals
- **Remote server support.** The scale of remote submissions suggests the remote-server contribution path ([CONTRIBUTING.md](https://github.com/docker/mcp-registry/blob/main/CONTRIBUTING.md#-adding-a-r...)) will keep growing. Further automation of validation and templates, such as the apify-based API-key template in [#7965](https://github.com/docker/mcp-registry/pull/7965), is likely.
- **Bundled provider submissions.** [#7807](https://github.com/docker/mcp-registry/pull/7807) may push maintainers to set guidance on grouping many endpoints from one provider.
- **Security and trust tooling.** Servers like [NTI](https://github.com/docker/mcp-registry/pull/7970) and [nulucre-mcp](https://github.com/docker/mcp-registry/pull/6337) (x402 micropayments) point to demand for agent authorization and paid-API patterns. This is my inference, not a stated maintainer plan.

## 7. User Feedback Summary
- Submitters mainly want a low-friction way to list hosted services in the catalog. Many submissions mention OAuth 2.1 with dynamic client registration, which suggests this auth model is now standard.
- Use cases are broad: crosslisting for resellers, social content, uptime monitoring, OCR, wallet scoring, and business intelligence (CorpusIQ).
- The only direct feedback is the fork-blocked comment in [#4495](https://github.com/docker/mcp-registry/issues/4495). The CorpusIQ author filed three separate requests over about two months, which suggests slow or unclear responses.

## 8. Backlog Watch
- [#6337 nulucre-mcp](https://github.com/docker/mcp-registry/pull/6337) was opened 2026-10-29. It is the oldest PR in the top 20, about a month old, and is still open.
- [#7568 Sitelemetry](https://github.com/docker/mcp-registry/pull/7568) was opened 2026-11-23 and is still open.
- [#7807 Ace Data Cloud](https://github.com/docker/mcp-registry/pull/7807) was opened 2026-11-27. It is a large bundled PR that needs a maintainer decision on structure.
- Across the registry, 47 open PRs against few visible merges suggest a growing review queue. A triage pass or automated validation would help.
- The CorpusIQ issues stayed open for 3 to 5 months before closing, which shows the lag that earlier submissions faced.

*Caveat: the data lists only the top 20 of 50 PRs and gives no comment counts, so these conclusions are limited to what is visible.*

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (Official) Digest — 2026-12-01

## 1. Today's Overview
Activity is low-to-moderate: 1 issue and 6 PRs were updated in the last 24h, with no new releases. Only one PR closed (#7247). The other 5 open PRs include several stale items that were touched again today. The main signal is a stalled automated bump pipeline (#6451) that is now blocking a partner plugin and has drawn an external issue. Project health is stable, but marketplace maintenance, especially SHA bump handling, needs attention.

## 2. Releases
No new releases.

## 3. Project Progress
- **Closed, not merged:** [#7247 commit-commands: stop clean_gone deleting unmerged work](https://github.com/anthropics/claude-plugins-official/pull/7247). It was opened and closed on 2026-11-29. It proposed safety checks for `/clean_gone`, which currently runs `git branch -D` and `git worktree remove --force` without checking whether the work was merged. The data doesn't say why it was closed. The underlying data-loss risk may still exist unless a replacement lands.
- **Open work moving:** [#7238](https://github.com/anthropics/claude-plugins-official/pull/7238) removes the `convex` plugin. It also marks the name as removed in `renames`, because `convex-backend` still points to `convex` and would otherwise fail validation.

## 4. Community Hot Topics
No item has comments or 👍 reactions, so there are no hot topics by engagement. These items matter most by impact:
- [#7248](https://github.com/anthropics/claude-plugins-official/issues/7248) is a partner (Google Cloud) complaint that the marketplace pin is stale. It is the only issue today.
- [#6451](https://github.com/anthropics/claude-plugins-official/pull/6451) is the root cause of #7248. The underlying need is that automated SHA bumps must not stall.
- [#7048](https://github.com/anthropics/claude-plugins-official/pull/7048) bundles eight Telegram fixes for messages that never arrive. The author flags commits 1 and 7 as most urgent and offers to split the PR.

## 5. Bugs & Stability
Ranked by severity:
1. **Stale plugin pin, [#7248](https://github.com/anthropics/claude-plugins-official/issues/7248).** The data-agent-kit plugin is pinned to a September 2026 version, and 3 newer releases are not picked up. The fix is to merge or resolve [#6451](https://github.com/anthropics/claude-plugins-official/pull/6451), which has been open since 2026-10-11.
2. **Telegram messages never arrive, [#7048](https://github.com/anthropics/claude-plugins-official/pull/7048).** This is a draft with eight fixes, so there is a reliability problem in the channel plugin. The fix is not merged.
3. **ralph-loop stop hook, [#5605](https://github.com/anthropics/claude-plugins-official/pull/5605).** The hook has three bugs. A bare word can cause false completion. Whitespace-asymmetric promise matching can also end the loop early. A frozen iteration counter can make the loop run forever. A fix PR is open from 2026-08-25.
4. **Destructive `/clean_gone`, [#7247](https://github.com/anthropics/claude-plugins-official/pull/7247).** It can delete unmerged work. The fix PR was closed.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests today. Roadmap signals are about marketplace housekeeping:
- Plugin removal and rename hygiene ([#7238](https://github.com/anthropics/claude-plugins-official/pull/7238)) is likely to merge soon. It is small and mechanical.
- Automated SHA bumps ([#6451](https://github.com/anthropics/claude-plugins-official/pull/6451), [#6961](https://github.com/anthropics/claude-plugins-official/pull/6961)) are likely to merge once the blocker is cleared. The bot validated both with `claude plugin validate`.

## 7. User Feedback Summary
The one external voice is a partner maintainer (belluru, for Google Cloud). They released 3 versions that users can't get through the official marketplace. This shows that plugin authors depend on bump PRs being merged promptly. The Telegram PR suggests end users hit silent message loss. The ralph-loop PR suggests users hit loops that end early or never end.

## 8. Backlog Watch
These items need maintainer attention:
- [#6451 data-agent-kit bump](https://github.com/anthropics/claude-plugins-official/pull/6451): open about 7 weeks, and it now blocks a partner.
- [#6961 setup-mcp-agent-analytics bump](https://github.com/anthropics/claude-plugins-official/pull/6961): open since 2026-10-31, about 4 weeks. It may also go stale, so check whether other bumps are stuck.
- [#5605 ralph-loop fix](https://github.com/anthropics/claude-plugins-official/pull/5605): open about 3 months, the oldest item. It is authored by bcherny and fixes loop-termination bugs.
- [#7048 Telegram fixes](https://github.com/anthropics/claude-plugins-official/pull/7048): a draft since 2026-11-09. It needs a human decision on splitting it and on two items the author asked a human to supply.

**Health assessment:** Contributors are active, but review and merge throughput is lagging. Four of the five open PRs are more than 3 weeks old, and none has any comments.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Digest — 2026-12-01

## 1. Today's Overview
Activity today was high but narrow. All 36 updated items are Issues, and 0 are PRs, so the repo is acting as a submission intake queue. Almost every item (35 of 36) is a `[Resource]` submission created on 2026-11-30. 28 are open and 8 are closed. The closures are mostly `auto-closed` items with a `validation-pending` label, plus one older resource issue. There were no releases and no code changes. Project health looks good on the community side, because contributors keep submitting. The risk is on the maintainer side. Curation capacity (PR/merge throughput) is zero today.

## 2. Releases
None.

## 3. Project Progress
No PRs were merged or closed today, so no features or fixes advanced. The only closure activity is on Issues:
- [#1757 claude-brewcode](https://github.com/hesreallyhim/awesome-claude-code/issues/1757) was closed and updated on 2026-11-30. It is a Multi-Purpose resource submitted in May 2026, so a months-old submission was resolved.
- Seven same-day submissions were `auto-closed` while still `validation-pending`: [#3764](https://github.com/hesreallyhim/awesome-claude-code/issues/3764), [#3757](https://github.com/hesreallyhim/awesome-claude-code/issues/3757), [#3753](https://github.com/hesreallyhim/awesome-claude-code/issues/3753), [#3751](https://github.com/hesreallyhim/awesome-claude-code/issues/3751), [#3749](https://github.com/hesreallyhim/awesome-claude-code/issues/3749), [#3738](https://github.com/hesreallyhim/awesome-claude-code/issues/3738). That is six items. The sixth auto-closed item doesn't appear in the list, so the closed count of 8 isn't fully visible in the data.

## 4. Community Hot Topics
Comment counts are flat (1–2 per issue, with no 👍), so there is no single hot thread. The bot validation comment is probably the one comment on most issues. Themes by submission category:
- **Agent Orchestration** (most numerous): [#3765 Atlas ADE](https://github.com/hesreallyhim/awesome-claude-code/issues/3765), [#3756 kanopy](https://github.com/hesreallyhim/awesome-claude-code/issues/3756), [#3752 agent-teamwork](https://github.com/hesreallyhim/awesome-claude-code/issues/3752), [#3747 Spool](https://github.com/hesreallyhim/awesome-claude-code/issues/3747), [#3745 Bello](https://github.com/hesreallyhim/awesome-claude-code/issues/3745). The underlying need is to run many Claude Code sessions, loops and kanban-style workflows.
- **Security**: [#3762 Oathrion](https://github.com/hesreallyhim/awesome-claude-code/issues/3762), [#3758 kaimon](https://github.com/hesreallyhim/awesome-claude-code/issues/3758), [#3744 TartarOS](https://github.com/hesreallyhim/awesome-claude-code/issues/3744), [#3741 claude-gh-guard](https://github.com/hesreallyhim/awesome-claude-code/issues/3741). The need is guardrails, auditing and sandboxing for unattended agents.
- **Memory & Context Persistence**: [#3755 claude-handoff](https://github.com/hesreallyhim/awesome-claude-code/issues/3755), [#3748 Wefty](https://github.com/hesreallyhim/awesome-claude-code/issues/3748), and the auto-closed [#3749 tagteam](https://github.com/hesreallyhim/awesome-claude-code/issues/3749). The need is session handoff across machines and across compaction.
- **Observability**: [#3754 swarmy](https://github.com/hesreallyhim/awesome-claude-code/issues/3754), [#3746 agent-eye](https://github.com/hesreallyhim/awesome-claude-code/issues/3746).
- **Infrastructure and clients**: [#3763 bwat](https://github.com/hesreallyhim/awesome-claude-code/issues/3763), [#3740 claude-lb](https://github.com/hesreallyhim/awesome-claude-code/issues/3740), [#3739 Kangentic](https://github.com/hesreallyhim/awesome-claude-code/issues/3739), [#3738 Trek](https://github.com/hesreallyhim/awesome-claude-code/issues/3738).
- **Other categories**: Testing ([#3760 Argent](https://github.com/hesreallyhim/awesome-claude-code/issues/3760)), Research ([#3750](https://github.com/hesreallyhim/awesome-claude-code/issues/3750)), Docs/Learning ([#3759](https://github.com/hesreallyhim/awesome-claude-code/issues/3759)), Creative Media ([#3761](https://github.com/hesreallyhim/awesome-claude-code/issues/3761)), Lists ([#3743 SkillDex](https://github.com/hesreallyhim/awesome-claude-code/issues/3743)), Configuration ([#3742](https://github.com/hesreallyhim/awesome-claude-code/issues/3742)), Skills ([#3737 Sparkedin](https://github.com/hesreallyhim/awesome-claude-code/issues/3737)).

## 5. Bugs & Stability
No bugs, crashes or regressions were reported. One process quirk is worth noting. [#3751](https://github.com/hesreallyhim/awesome-claude-code/issues/3751) (Atlas ADE) was auto-closed while still `validation-pending`. It was resubmitted as [#3765](https://github.com/hesreallyhim/awesome-claude-code/issues/3765), which has `validation-passed`. This suggests the validation bot can auto-close a valid submission before validation finishes, so duplicates result. This is an inference from the labels and not confirmed.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests. The submission mix does hint at where the ecosystem and the list's categories are heading:
- Orchestration and kanban-style tooling is growing, with Kangentic, kanopy, Spool and Atlas ADE all arriving in one day.
- Security and sandboxing are well represented, with 4 submissions.
- Several category names look new or refined, such as "Providers, Runtime & Integration Infrastructure", "Observability & Monitoring > Usage & Cost" and "Research & Scientific Inquiry". The taxonomy may be expanding.
- Submissions increasingly target multi-agent or cross-agent use, for example Wefty and SkillDex, which cover agents beyond Claude Code.

## 7. User Feedback Summary
Contributors have no direct complaints in this data. The main pain points are implied by what they build:
- Running unattended or long-lived agents safely (sandboxes, pre-commit guards).
- Losing context when sessions end or compact, or when work moves between machines.
- Visibility into many concurrent agents, and into their cost.

Submitters use the issue form consistently, and most pass validation. Seven auto-closures of pending items suggest some friction, or tight bot timeouts, in the submission workflow.

## 8. Backlog Watch
- **Open volume**: 28 open submissions, all created on the same day. If the maintainer reviews in batches, a backlog is building. Nothing in this window shows PRs adding accepted entries.
- **Zero PR activity**: Approved resources need an inclusion step, and none happened today. Maintainers should check that approved submissions are actually being merged into the list.
- **Auto-close behavior**: The auto-closed `validation-pending` items ([#3764](https://github.com/hesreallyhim/awesome-claude-code/issues/3764), [#3757](https://github.com/hesreallyhim/awesome-claude-code/issues/3757), [#3753](https://github.com/hesreallyhim/awesome-claude-code/issues/3753), [#3749](https://github.com/hesreallyhim/awesome-claude-code/issues/3749), [#3738](https://github.com/hesreallyhim/awesome-claude-code/issues/3738)) should be reviewed. The reason for closure isn't visible, and some authors may need guidance to resubmit.
- **Older item**: [#1757](https://github.com/hesreallyhim/awesome-claude-code/issues/1757) shows that older submissions are still being cleared.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Digest, 2026-12-01

## 1. Today's Overview
Activity today was moderate and one-sided. 11 PRs were updated and all are open. None were merged or closed, and there were 0 issues and 0 releases. Every PR adds a community skill to the list. Ten were created on 2026-11-30 and one (#1524) on 2026-11-29. The PR numbers run from #1524 to #1534. That is a steady stream of submissions. No comments or reactions appear on any of them, so the maintainers have not engaged with the batch. The project is healthy on contributor interest and shows a review bottleneck.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today, so nothing advanced. The 11 open PRs are all pending additions:

| Category | PRs |
|---|---|
| Community Skills > Development and Testing | #1534 mvanhorn/printing-press, #1531 ai-driven-dev/framework, #1533 DietrichGebert/ponytail, #1532 nia-teams/agent-bridge, #1530 tasteray/skills (the data doesn't state its category), #1527 komako-workshop/stringers, #1525 orphik/specprism |
| Community Skills > Specialized Domains | #1529 Lao-Young/merchandising-planning-skills, #1526 Balanov/pact, #1524 awesome-aeco/awesome-aeco |
| Community Skills > Productivity and Collaboration | #1528 worklittle/job-search |

## 4. Community Hot Topics
No PR or issue has comments or 👍 reactions, so there are no "hot" threads by engagement. The most notable submissions by content are:

- **[#1533 DietrichGebert/ponytail](https://github.com/VoltAgent/awesome-agent-skills/pull/1533)**: the submitter reports about 202k stars, which is unusually high for a community skill. Because the author handle (auxwy168) differs from the repo owner, maintainers may want to check that the submission is legitimate and the star count is accurate.
- **[#1531 ai-driven-dev/framework](https://github.com/VoltAgent/awesome-agent-skills/pull/1531)**: a large bundle of 58 skills in 9 plugins covering the workflow from spec to draft PR. It works across Claude Code, Codex, Cursor and Copilot.
- **[#1534 mvanhorn/printing-press](https://github.com/VoltAgent/awesome-agent-skills/pull/1534)**: generates CLIs from API docs or OpenAPI specs. It drives Claude Code and Codex.
- **[#1532 nia-teams/agent-bridge](https://github.com/VoltAgent/awesome-agent-skills/pull/1532)**: SKILL.md playbooks for many agents (Claude Code, Codex, Antigravity, Droid, Pi).
- **[#1530 tasteray/skills](https://github.com/VoltAgent/awesome-agent-skills/pull/1530)**: a resubmission of closed #106. The repo is now 10 months old with 28 stars, which meets the earlier "resubmit once mature" invitation.

The submissions point to demand for cross-agent skills (the same SKILL.md working in Claude Code, Codex and Cursor), spec-driven development workflows, and niche domains such as AECO, merchandising, payments and job search.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported today, and there are no fix PRs. The 0 issues cover the whole period.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests. The submissions suggest where the list is growing:
- **Verifiable and agentic commerce:** [#1526 PACT](https://github.com/VoltAgent/awesome-agent-skills/pull/1526) offers a hash-chained payment trail (quote, consent, commit, receipt).
- **Vertical domains:** [#1524 AECO](https://github.com/VoltAgent/awesome-agent-skills/pull/1524) and [#1529 merchandising planning](https://github.com/VoltAgent/awesome-agent-skills/pull/1529).
- **Skills plus MCP bundles:** [#1527 stringers](https://github.com/VoltAgent/awesome-agent-skills/pull/1527) (indie mobile builders) and [#1528 job-search](https://github.com/VoltAgent/awesome-agent-skills/pull/1528).
- **Spec and traceability validation:** [#1525 specprism](https://github.com/VoltAgent/awesome-agent-skills/pull/1525) uses EARS requirements and deterministic validators.

Since PRs are the only change, these sections of the list will probably keep growing in the next round of merges. I can't infer a roadmap from the data.

## 7. User Feedback Summary
The data has no comments, so there is no direct feedback. The PR descriptions show what contributors expect:
- They want their skills to be listed in a curated, trusted list.
- They emphasise MIT licensing, a standard `SKILL.md` and real usage (for example #1533, #1527).
- They show a wish for cross-agent compatibility.
- A returning submitter (#1530) indicates that the maturity bar for inclusion is known and that people respect it.

## 8. Backlog Watch
- **All 11 open PRs (#1524-#1534)** have no reviews or comments. The oldest, [#1524](https://github.com/VoltAgent/awesome-agent-skills/pull/1524), is only about a day old, so none is stale yet. The batch is still worth triaging before the queue builds up.
- **[#1533](https://github.com/VoltAgent/awesome-agent-skills/pull/1533)** needs maintainer attention because its star count and the submitter's identity are unusual.
- **[#1530](https://github.com/VoltAgent/awesome-agent-skills/pull/1530)** has explicit history (closed #106) and should get a clear decision.
- **[#1531](https://github.com/VoltAgent/awesome-agent-skills/pull/1531)**: the 58-skill bundle may need a review of how it should be listed (as one entry or several).

The data covers only the last 24 hours, so older backlog items are not visible here.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*