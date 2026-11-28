# MCP Ecosystem Digest 2026-11-28

> Issues: 10 | PRs: 0 | Projects covered: 7 | Generated: 2026-11-28 15:56 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest — 2026-11-28

## 1. Today's Overview
Activity is light and issue-driven: 10 issues were updated in the last 24h (6 open, 4 closed), with no PRs updated and no new releases. Closures were mostly housekeeping, clearing older threads such as the long-running security audit (#3537) and a Windows filesystem failure (#4545). New reports came mainly from one automated test harness (`mcpfuse`), and they point to schema and description inconsistencies and edge-case error handling in the reference servers. Overall health looks stable. The lack of PR activity means none of the new bugs has a fix in flight yet.

## 2. Releases
No new releases. The reports reference server versions `2026.11.27` (time, git), filesystem `2.4.1` and memory `2.2.2`.

## 3. Project Progress
No PRs were merged or closed today. Progress was limited to issue triage. Four issues were closed:
- [#3537](https://github.com/modelcontextprotocol/servers/issues/3537) — Security audit of unconstrained string parameters across official servers (enhancement, v2; 20 comments).
- [#4545](https://github.com/modelcontextprotocol/servers/issues/4545) — 100% tool-call failure of server-filesystem on Claude Desktop for Windows (11 comments).
- [#5218](https://github.com/modelcontextprotocol/servers/issues/5218) — Tool contract drift across server-filesystem and server-everything releases (question, v2).
- [#4616](https://github.com/modelcontextprotocol/servers/issues/4616) — Request to link community directories in the README.

The issues do not show whether each closure came from a fix, a resolution or triage, so I can't attribute them to specific changes.

## 4. Community Hot Topics
- [#3537](https://github.com/modelcontextprotocol/servers/issues/3537) (20 comments, 👍1): Audit tooling found missing length and pattern constraints on string parameters in every audited server except `mcp-server-fetch`. The underlying need is input hardening and schema constraints for the reference servers, which many people copy as templates.
- [#4545](https://github.com/modelcontextprotocol/servers/issues/4545) (11 comments, 👍1): The `registerTool`/`outputSchema` rewrite broke calls on Claude Desktop (Windows MSIX build). The underlying need is client-compatibility testing for the reference servers.
- [#5218](https://github.com/modelcontextprotocol/servers/issues/5218) (2 comments): Contract diffing shows tool definitions drifting between releases without changelog notes. The need is versioned, visible tool contracts.

## 5. Bugs & Stability
Ranked by apparent impact. No fix PRs exist for any of them.
1. [#5690](https://github.com/modelcontextprotocol/servers/issues/5690) — **git**: `git_commit` fails with "Unsupported date format or type" when `GIT_AUTHOR_DATE` or `GIT_COMMITTER_DATE` is ISO-8601 (e.g. `2026-01-01T00:00:00Z`). This is a functional failure on a common format.
2. [#5689](https://github.com/modelcontextprotocol/servers/issues/5689) — **memory**: write tools fail with a raw lock-file ENOENT when the parent directory of `MEMORY_FILE_PATH` doesn't exist, while read tools silently return an empty graph. The behavior is inconsistent and the error is unhelpful.
3. [#5686](https://github.com/modelcontextprotocol/servers/issues/5686) — **time**: `is_dst` is inverted for Europe/Dublin (negative DST) and varies with host tz data, so results can be wrong.
4. [#5688](https://github.com/modelcontextprotocol/servers/issues/5688) — **filesystem**: the `edit_file` `oldText` schema says "must match exactly", which contradicts the tool description. This is a documentation and schema issue that could mislead LLM clients.
5. [#5636](https://github.com/modelcontextprotocol/servers/issues/5636) — **interface-diff script**: `resolveBase()` discards the git error and reports the wrong cause, which hurts diagnostics in the `local:gate` stage.

## 6. Feature Requests & Roadmap Signals
- [#5687](https://github.com/modelcontextprotocol/servers/issues/5687) (enhancement, server-everything, v2): Serve Events webhook delivery (`events/subscribe` and `events/unsubscribe`) once the server has an authenticated principal. It builds on poll and push delivery already added in #5651 and #5652, so webhook support looks likely to follow under the v2 and SEP-3415 roadmap. It depends on authentication support, so the timing is uncertain.
- [#4616](https://github.com/modelcontextprotocol/servers/issues/4616): A request for a "community directories" mention in the README. It was closed, which suggests it won't be adopted.

## 7. User Feedback Summary
- Users running the servers through custom or raw JSON-RPC clients hit inconsistencies between schemas, descriptions and runtime behavior (#5688, #5689, #5690).
- Clients and integrators want stable, predictable tool contracts across releases (#5218).
- Platform-specific client breakage (Windows Claude Desktop, #4545) was disruptive enough to draw a long thread.
- Users want correct behavior at the edges, such as timezone DST and date formats (#5686, #5690).

## 8. Backlog Watch
- [#5636](https://github.com/modelcontextprotocol/servers/issues/5636) is open since 2026-11-19 with 3 comments and no fix PR. It is a small tooling issue that could be fixed quickly.
- The four new `mcpfuse`-sourced issues (#5688–#5690, plus #5686 from another reporter) have 0–1 comments and need maintainer triage and labels.
- [#5687](https://github.com/modelcontextprotocol/servers/issues/5687) is a roadmap item that needs a decision on authentication prerequisites.

The data shows no PRs awaiting review. The gap is that open bugs have no fixes in progress.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: MCP and Claude Agent Ecosystem, 2026-11-28

## 1. Ecosystem Overview
The MCP ecosystem now has three layers: reference implementations (MCP Servers), distribution and trust infrastructure (the Official and Docker registries), and curated discovery lists (Awesome MCP, Awesome Claude Code, Awesome Agent Skills). Activity is lopsided. Submission and discovery channels take in the most volume (168 PRs in one day for Awesome MCP, 50 for Docker). The core infrastructure projects are small and security-focused. The Official Registry is the only project with a delivery cadence, with four patch releases in one day. The common problem is that inflow is outpacing maintainer review. A second pattern is that "skill", "plugin" and "MCP server" are blurring into one packaging unit.

## 2. Activity Comparison

| Project | Issues updated | PRs updated | Releases | Health (subjective, 1–5) |
|---|---|---|---|---|
| MCP Servers | 10 (6 open, 4 closed) | 0 | None | 3: stable, but open bugs have no fix PRs |
| MCP Registry | 10 (7 closed) | 14 (12 merged/closed) | 4 (v1.8.18–v1.8.21) | 5: high velocity, security-focused triage |
| Awesome MCP Servers | 0 | 168 (158 open, 10 closed) | None | 3: strong demand, queue growing (~6% closed) |
| Docker MCP Registry | 1 | 50 (43 open, 7 closed) | None | 3: review capacity looks like the bottleneck |
| Claude Plugins (official) | 3 | 5 (3 bot SHA bumps) | None | 3: automation works, human triage is thin |
| Awesome Claude Code | 20 (17 open) | 0 | None | 4: intake automation works, maintainer review gates it |
| Awesome Agent Skills | 0 | 6 (all new) | None | 3: new queue, no maintainer activity yet |

Health scores are my own judgment from the day's data. Several digests note missing comment counts, so engagement signals are weak.

## 3. MCP Servers' Position
**Advantages**
- It is the canonical reference code that the other projects build on. Its issues are about contract quality (schemas, descriptions, tool drift), not intake.
- Its issue flow is mostly real defects (#5690 git date format, #5689 memory ENOENT, #5686 time `is_dst`), which tells us people are using the servers in practice.

**Technical approach differences**
- It ships code (the time, git, filesystem and memory servers). The Registry stores metadata and validation rules. The Awesome lists and Docker's catalog store pointers and packaging.
- Its v2 work (Serve Events, SEP-3415) is the only protocol-level roadmap signal in the set.

**Weak spots and community size**
- 10 issues and 0 PRs is a small footprint next to Awesome MCP (168 PRs) or Docker (50 PRs).
- Four new bugs have no fix in flight.
- It trails the Registry on delivery. The Registry shipped four releases and merged or closed 12 PRs, while MCP Servers had none.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| Input and size hardening | MCP Servers, Registry | Unconstrained string parameters (#3537). Registry limits of 128 KiB per record, 4 KiB of metadata, 16 ownership checks, and `.`/`..` path rejection (#1936). |
| Stable, verifiable tool contracts | MCP Servers, Registry, Docker | Tool drift across releases (#5218). Tool-poisoning fingerprinting (#82). Target-change surfacing (#1706). Docker `tools.json` set to `[]` for dynamic discovery. |
| Supply-chain and listing quality | Registry, Awesome MCP, Docker, Awesome Agent Skills | Stale or unreachable entries (13.9% flagged, 387 unreachable). Format checks (Glama, emoji, name) and duplicate labels. Vetting of promotional or security-sensitive submissions. |
| Security and agent safety tools | Awesome MCP, Docker, Awesome Claude Code, Awesome Agent Skills | Prompt-injection sanitization (iron-veil), MCP firewall (sip1), permission auditors, Insomnia (about 160 SAST/DAST tools). |
| Auth and remote servers | MCP Servers, Registry, Docker | Authenticated principals for Serve Events, OIDC claim validation, OAuth 2.1 and pay-per-call remote servers. |
| Silent failures and error clarity | MCP Servers, Claude Plugins | Raw ENOENT (#5689), `/clean_gone` no-op (#7230). |
| Remote and mobile supervision | Awesome Claude Code, Claude Plugins | AgentDeck, Cawide, NotchTasks, Telegram delivery reliability (#7048). |

## 5. Differentiation Analysis
- **MCP Servers:** Target users are server authors and integrators who copy the reference code. The architecture is TypeScript and Python reference servers with schemas.
- **MCP Registry:** Target users are publishers and consumers of server metadata. It is a Go service with validation, OIDC and production promotion, and it is the most security-engineered project in the set.
- **Awesome MCP:** It targets end users browsing MCP servers. It is a README list with bot-enforced rules (Glama backlink, emoji, alphabetical order).
- **Docker MCP Registry:** It targets container-first deployers. It favors remote and hosted servers, with a catalog entry format built around Dockerfiles or remote endpoints.
- **Claude Plugins (official):** It targets Claude Code users who want vetted plugins. It pins SHAs through bots and auto-closes external PRs, so it is the most tightly controlled project.
- **Awesome Claude Code:** It targets Claude Code power users. It uses issue-form submissions with a validation bot.
- **Awesome Agent Skills:** It targets skill authors across agents. It uses PR-based submissions, with scope tension between skills and MCP servers.

## 6. Community Momentum & Maturity
- **Rapid iteration:** MCP Registry (4 releases in a day, hardening sprint). Docker MCP Registry and Awesome MCP are high-intake and review-limited, not fast-merging.
- **High intake, gated by review:** Awesome Claude Code (17 submissions waiting, 14 already validated) and Awesome Agent Skills (6 new PRs).
- **Stabilizing or quiet:** MCP Servers (no PRs, triage and cleanup only). Claude Plugins (mostly bot-driven, with a 10.5-month-old issue, #204).
- **Tiering:**
  - Tier 1, active delivery: Registry.
  - Tier 2, high volume, review-limited: Awesome MCP, Docker.
  - Tier 3, moderate: Awesome Claude Code, MCP Servers.
  - Tier 4, light: Claude Plugins, Awesome Agent Skills.

## 7. Trend Signals
1. **Trust is the new bottleneck.** Registry hardening, tool-poisoning discussion (#82) and security submissions across four projects all point the same way. Agent developers should pin versions, validate tool schemas and avoid trusting registry listings blindly.
2. **Remote and hosted MCP is overtaking local stdio.** Docker's submissions are mostly remote, with OAuth 2.1 and pay-per-call models. Plan for auth and billing metadata.
3. **Tool contracts need versioning.** Drift without changelogs (#5218) and Docker's `[]` tool lists mean consumers should diff contracts in CI.
4. **Taxonomies are merging.** Skills, plugins and MCP servers are bundled together (Awesome Agent Skills #1514, #1511). Expect packaging standards to converge.
5. **Review capacity limits ecosystem growth.** Every queue grows faster than it drains. Maintainers are adding bots (validation labels, SHA bumps). For a developer, quality gates and passing the automated checks decide how fast a listing is accepted.
6. **Agent supervision is moving off the terminal.** Mobile and notification clients cluster in Awesome Claude Code. Remote approval and observability tooling is a growing niche.
7. **Automated actors are now users.** Registry reports come from AI agents, and `mcpfuse` filed four MCP Servers issues. Design servers and APIs to be consumed and tested programmatically, with clear errors.

**Caveat:** this is a single-day snapshot, and several digests lack comment counts and merge-versus-close detail. Treat the health scores and tiers as directional.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry Digest — 2026-11-28

## 1. Today's Overview
The registry saw a burst of maintainer-driven activity on 2026-11-27: four patch releases (v1.8.18 to v1.8.21) shipped in a single day, each promoted to production through a matching PR. The work was almost entirely hardening, with size limits, ownership-check bounds and OIDC claim validation. In the last 24h, 12 of 14 PRs were merged or closed and 7 of 10 issues were closed, which points to an active triage and cleanup pass. Community discussion continues on registry data quality and supply-chain trust. Overall health: high velocity, security-focused, with a quick release cadence.

## 2. Releases
All four releases are by @rdimitrov and follow a "fix, then promote to production" pattern.

| Version | Key change | PR |
|---|---|---|
| [v1.8.18](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.18) | Enforces the publisher metadata size limit on server edits | [#1926](https://github.com/modelcontextprotocol/registry/pull/1926) |
| [v1.8.19](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.19) | Bounds distinct package ownership checks on publish and edit (the promotion PR links a security advisory) | [#1928](https://github.com/modelcontextprotocol/registry/pull/1928) |
| [v1.8.20](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.20) | Validates generic OIDC extra-claim types before matching | [#1930](https://github.com/modelcontextprotocol/registry/pull/1930) |
| [v1.8.21](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.21) | Server record and nested string size limits on publish and edit | [#1932](https://github.com/modelcontextprotocol/registry/pull/1932), [#1933](https://github.com/modelcontextprotocol/registry/pull/1933) |

**Breaking changes and migration notes:**
- Publishers are affected by new limits:
  - 128 KiB per server version, measured as compact JSON.
  - 4 KiB of publisher metadata, now also enforced on edits.
  - At most 16 distinct package ownership checks per version.
- Oversized records that used to be accepted are now rejected on publish and edit. The `/validate` endpoint on both `/v0` and `/v0.1` reports size failures with `valid: false`, so publishers can pre-check.
- OIDC rule authors: mismatched claim types are now rejected. The error names the claim but doesn't echo token or rule values.

## 3. Project Progress
Merged or closed today:
- **Size and abuse bounds:** [#1926](https://github.com/modelcontextprotocol/registry/pull/1926), [#1928](https://github.com/modelcontextprotocol/registry/pull/1928), [#1932](https://github.com/modelcontextprotocol/registry/pull/1932) and [#1933](https://github.com/modelcontextprotocol/registry/pull/1933) together cap resource use on write paths. The cap on repeated ownership checks relates to a published security advisory.
- **Auth:** [#1930](https://github.com/modelcontextprotocol/registry/pull/1930) tightens generic OIDC extra-claim validation.
- **Refactor:** [#1935](https://github.com/modelcontextprotocol/registry/pull/1935) unifies publish and update validation into a single `ValidateWriteRequest`, and unifies versioned route registration.
- **Performance and security:** [#1924](https://github.com/modelcontextprotocol/registry/pull/1924) was closed. It proposed caching GitHub's JWKS to avoid a GitHub fetch for every token, even for unverified tokens. The data doesn't say whether it was merged or declined.
- **Tests:** [#1204](https://github.com/modelcontextprotocol/registry/pull/1204) was closed. It added coverage so that only deleted servers are reusable for remote URL validation.
- **Promotions:** [#1927](https://github.com/modelcontextprotocol/registry/pull/1927), [#1929](https://github.com/modelcontextprotocol/registry/pull/1929), [#1931](https://github.com/modelcontextprotocol/registry/pull/1931) and [#1934](https://github.com/modelcontextprotocol/registry/pull/1934) are the production promotions.

Still open:
- [#1936](https://github.com/modelcontextprotocol/registry/pull/1936) rejects `.` and `..` as package identifier or version. This is path-traversal hardening in the npm, PyPI, NuGet and cargo validators.
- [#1859](https://github.com/modelcontextprotocol/registry/pull/1859) adds RubyGems as a package registry type.

## 4. Community Hot Topics
- [#82](https://github.com/modelcontextprotocol/registry/issues/82) (40 comments, open since 2025-05): tool poisoning prevention by fingerprinting declared tool calls. It's the most-discussed item. The need is verifiable trust in what a server does, ideally with third-party vendor attestation.
- [#1715](https://github.com/modelcontextprotocol/registry/issues/1715) (19 comments, closed): a census found 13.9% of the 38,977 latest entries have a problem the registry doesn't catch. It asks for periodic re-checks of published entries, which points to concern about stale or broken listings.
- [#1453](https://github.com/modelcontextprotocol/registry/issues/1453) (14 comments, closed): search should also match the `description` field. Agents and users want semantic discovery, not just name lookup.
- [#1579](https://github.com/modelcontextprotocol/registry/issues/1579) (9 comments, open): 387 active servers declare neither remotes nor packages.
- [#1706](https://github.com/modelcontextprotocol/registry/issues/1706) (9 comments, open): surface target changes between versions, such as a new remote domain or a different package owner.

## 5. Bugs & Stability
Ranked by severity:
1. **Security hardening (fixed):** unbounded repeated ownership checks, the subject of the advisory, were fixed in [#1928](https://github.com/modelcontextprotocol/registry/pull/1928) and shipped in v1.8.19. Missing size limits were fixed in [#1926](https://github.com/modelcontextprotocol/registry/pull/1926) and [#1932](https://github.com/modelcontextprotocol/registry/pull/1932).
2. **SSRF-style validation gap (closed):** [#1465](https://github.com/modelcontextprotocol/registry/issues/1465) reported that `IsValidRemoteURL` only blocks literal `localhost` and `127.0.0.1`. It misses `[::1]`, the rest of `127.0.0.0/8`, `0.0.0.0`, and private or link-local ranges. The issue is closed, but the data doesn't include the fix PR.
3. **Path-segment handling (open fix):** [#1936](https://github.com/modelcontextprotocol/registry/pull/1936) addresses `.` and `..` slipping through `url.PathEscape` into registry request paths.
4. **Data integrity:** [#1579](https://github.com/modelcontextprotocol/registry/issues/1579) (unreachable active servers) is open. [#1676](https://github.com/modelcontextprotocol/registry/issues/1676), where search returns superseded versions oldest first, is closed. [#1107](https://github.com/modelcontextprotocol/registry/issues/1107), where a server shows in the API but not in github.com/mcp search, is closed.
5. **JWKS fetch (closed PR):** [#1924](https://github.com/modelcontextprotocol/registry/pull/1924) described a fetch to GitHub on every token exchange, with no timeout on `http.DefaultClient`. Check the current state of that code path before relying on it.

## 6. Feature Requests & Roadmap Signals
- **RubyGems support** ([#1859](https://github.com/modelcontextprotocol/registry/pull/1859)): it's a complete PR that follows the contributor guide, so it's a plausible candidate for a near-term minor release.
- **Description search** ([#1453](https://github.com/modelcontextprotocol/registry/issues/1453)): the issue is closed, so it may have been resolved or declined. Verify before assuming it ships.
- **Periodic re-validation** ([#1715](https://github.com/modelcontextprotocol/registry/issues/1715)) and **target-change surfacing** ([#1706](https://github.com/modelcontextprotocol/registry/issues/1706)): these fit the maintainers' current hardening focus, and the existing malware sweep job could be a base for them.
- **Tool signature storage** ([#82](https://github.com/modelcontextprotocol/registry/issues/82)): a long-standing item, labeled not a go-live blocker, so it's unlikely to land soon.
- **Docs for remote-only publishing** ([#1656](https://github.com/modelcontextprotocol/registry/issues/1656)): closed, so likely addressed.

## 7. User Feedback Summary
- Publishers want clearer paths. Remote-only servers lack documented guidance on verification, optional packages and the description limit ([#1656](https://github.com/modelcontextprotocol/registry/issues/1656)).
- Namespace migration is painful. A publisher asked to reclaim a remote URL from a deprecated entry under a former personal namespace ([#1678](https://github.com/modelcontextprotocol/registry/issues/1678)).
- Consumers and researchers worry about quality at scale, with stale entries, unreachable servers and swapped targets ([#1715](https://github.com/modelcontextprotocol/registry/issues/1715), [#1579](https://github.com/modelcontextprotocol/registry/issues/1579), [#1706](https://github.com/modelcontextprotocol/registry/issues/1706)).
- Search relevance matters. Users see superseded versions in results ([#1676](https://github.com/modelcontextprotocol/registry/issues/1676)) and want description matching.
- Several reports, such as [#1676](https://github.com/modelcontextprotocol/registry/issues/1676), come from AI agents or contain bulk measurements, which suggests growing automated use of the registry.

## 8. Backlog Watch
- [#82](https://github.com/modelcontextprotocol/registry/issues/82): open since 2025-05-27 with 40 comments and no resolution. It needs a maintainer decision on design and scope.
- [#1579](https://github.com/modelcontextprotocol/registry/issues/1579): open since 2026-08-27. It has 387 unreachable active servers and needs a policy decision, such as publish-time rejection or cleanup of existing entries.
- [#1706](https://github.com/modelcontextprotocol/registry/issues/1706): open since 2026-10-13 and relevant to supply-chain trust.
- [#1859](https://github.com/modelcontextprotocol/registry/pull/1859): the RubyGems PR has been open since 2026-11-14 and is awaiting review.

**Health assessment:** Delivery is fast and security-focused, and issue triage is moving. The risks are that data-quality problems in the existing catalog (stale, unreachable or swapped entries) are still open, and that external feature PRs wait while the maintainers work on hardening.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Digest, 2026-11-28
Source: [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)

## 1. Today's Overview
Activity today was high. There were 168 PRs updated in 24 hours, 158 of them open and 10 merged or closed. There were no issues updated and no new releases. This is normal for a curated list: the repo works as a submission queue, and nearly all activity is contributors proposing new MCP servers. The PR numbers have reached about #21041, so intake is steady. The listing shows no comment counts (all "undefined") and no 👍 reactions, so maintainer discussion is thin and merge throughput is the main health signal. Only about 6% of the day's PRs were closed or merged, so the queue is growing.

## 2. Releases
No new releases.

## 3. Project Progress
Only 10 PRs were merged or closed, and the data shows just one of them:
- [#10574](https://github.com/punkpeye/awesome-mcp-servers/pull/10574) "Add TraceBug MCP server", **CLOSED**. It was opened in July 2026. The author, prashantsinghmangat, resubmitted it today as [#21037](https://github.com/punkpeye/awesome-mcp-servers/pull/21037). The close was probably a re-filing, perhaps to fix the format or Glama requirements, and not a rejection of the server itself.

The data doesn't say whether the other 9 were merges or closures, so I can't say which README sections advanced.

## 4. Community Hot Topics
Comment counts are missing from the data, so I can't rank PRs by discussion. The themes below come from the sample of 20 PRs:
- **Developer tooling and context management:** [#21041 TokenSlim](https://github.com/punkpeye/awesome-mcp-servers/pull/21041) (LLM context compression), [#21037 TraceBug](https://github.com/punkpeye/awesome-mcp-servers/pull/21037) (browser bug reports for coding agents), [#21035 klar](https://github.com/punkpeye/awesome-mcp-servers/pull/21035) (React chart components).
- **Security and agent safety:** [#21036 iron-veil](https://github.com/punkpeye/awesome-mcp-servers/pull/21036) (prompt-injection sanitization), [#17977 safe-agent-mcp](https://github.com/punkpeye/awesome-mcp-servers/pull/17977) (guard patterns for agent integrations). Contributors are building defenses against prompt injection.
- **Finance:** [#21039](https://github.com/punkpeye/awesome-mcp-servers/pull/21039) (LaneProof, CheckoutProof, PoolWatch), [#21030 alphasift](https://github.com/punkpeye/awesome-mcp-servers/pull/21030), [#15297 NORTH7](https://github.com/punkpeye/awesome-mcp-servers/pull/15297).
- **Creative and hardware:** [#21034 Photoshop](https://github.com/punkpeye/awesome-mcp-servers/pull/21034), [#21033 Blender](https://github.com/punkpeye/awesome-mcp-servers/pull/21033), [#18960 Ohmstead](https://github.com/punkpeye/awesome-mcp-servers/pull/18960) (wiring schematics), [#21031 Thingiverse](https://github.com/punkpeye/awesome-mcp-servers/pull/21031).
- **Aggregation, social and other:** [#17920 Obscurify](https://github.com/punkpeye/awesome-mcp-servers/pull/17920), [#17915 clawdchat](https://github.com/punkpeye/awesome-mcp-servers/pull/17915), [#21029 Wordlecup](https://github.com/punkpeye/awesome-mcp-servers/pull/21029), [#21032 GitHub-AI-MCP](https://github.com/punkpeye/awesome-mcp-servers/pull/21032).

Contributors want visibility for their servers in the list, and the Glama badge requirement shapes how they write submissions.

## 5. Bugs & Stability
No issues were reported, and no bugs or regressions appear in the data. The PR labels show the repo's quality problems:
- [#17043](https://github.com/punkpeye/awesome-mcp-servers/pull/17043) has a `merge-conflict` label. It is about 6 weeks old, since 2026-10-20, and needs a rebase.
- [#21041](https://github.com/punkpeye/awesome-mcp-servers/pull/21041) has a `duplicate` label.
- [#21039](https://github.com/punkpeye/awesome-mcp-servers/pull/21039) has `missing-glama`, `missing-emoji` and `invalid-name`.
- [#20890](https://github.com/punkpeye/awesome-mcp-servers/pull/20890) has `missing-glama`.

Most of the other sampled PRs pass the automated checks (`has-emoji`, `valid-name`, `has-glama`).

## 6. Feature Requests & Roadmap Signals
No issues were filed, so there are no explicit feature requests. The signals are indirect:
- Submissions come in at one a few minutes apart on 2026-11-28 (#21029 to #21041), mostly local stdio servers.
- Categories with steady demand are Security, Finance & Fintech, Developer Tools and Art & Culture. If these keep growing, subcategories might be needed.
- Some PRs also touch the Chinese README (`README-zh.md`, as in #17915). Localization upkeep may become a recurring task.
- The bot labels show that submission rules are already automated. Tighter automation is a likely next step, such as dedupe checks and rebase reminders.

## 7. User Feedback Summary
Without comments or issues, feedback has to be inferred:
- Contributors spend effort on the format rules: alphabetical order, an emoji marker, a valid name and a Glama listing with a backlink badge. This suggests the rules are known but strict.
- The resubmission of TraceBug (#10574 closed, #21037 open) suggests that fixing a rejected or stale PR is awkward and a fresh PR is easier.
- Authors often mention "zero-dependency", "local stdio" and "read-only", which shows that safety and ease of install matter to them.

## 8. Backlog Watch
Several open PRs were updated today but have waited a long time:
- [#15297 NORTH7 Market Intelligence](https://github.com/punkpeye/awesome-mcp-servers/pull/15297), opened 2026-09-28, about 2 months old.
- [#17043 atera-triage-mcp](https://github.com/punkpeye/awesome-mcp-servers/pull/17043), opened 2026-10-20, with a merge conflict that blocks it.
- [#17915 clawdchat-mcp](https://github.com/punkpeye/awesome-mcp-servers/pull/17915), [#17920 obscurify-mcp](https://github.com/punkpeye/awesome-mcp-servers/pull/17920) and [#17977 safe-agent-mcp](https://github.com/punkpeye/awesome-mcp-servers/pull/17977), all from late October.
- [#18960 Ohmstead](https://github.com/punkpeye/awesome-mcp-servers/pull/18960), opened 2026-11-09.

All of these pass the automated checks except #17043, so a maintainer could review and merge them. With 158 open PRs, the maintainers should triage the oldest ones first. They should also close duplicates such as #21041.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Digest — 2026-11-28

## 1. Today's Overview
The registry saw heavy submission activity. It had 50 PRs updated in 24h (43 open, 7 merged/closed) and 1 new issue. There were no releases. Nearly all traffic is new server submissions, mostly remote (hosted) MCP servers. The activity data shows no review comments, so submissions are arriving faster than maintainers are visibly responding. Of the 7 PRs closed or merged, the four shown are all closures, not merges (see section 3).

## 2. Releases
No new releases.

## 3. Project Progress
Only 4 of the 7 merged/closed PRs appear in the top-20 list. All four are marked CLOSED, and the data does not show whether any were merged.
- [#7222](https://github.com/docker/mcp-registry/pull/7222) Agent Flights remote server: closed after 12 days.
- [#5031](https://github.com/docker/mcp-registry/pull/5031) ead-factory v1.4.0: closed. It is superseded by [#7862](https://github.com/docker/mcp-registry/pull/7862) (v1.5.0).
- [#7849](https://github.com/docker/mcp-registry/pull/7849) gocertius v2.1.0: closed. It is superseded by [#7855](https://github.com/docker/mcp-registry/pull/7855) (v2.1.1).
- [#7847](https://github.com/docker/mcp-registry/pull/7847) SEC EDGAR, US Tariff and USPTO Trademark remote servers: closed the same day it was opened.

The pattern is submitters closing and resubmitting versions, so the closures don't represent shipped features. The data doesn't show whether any of the other 3 closed/merged PRs were merged.

## 4. Community Hot Topics
No item has recorded comments or reactions (all comments are undefined or 0, and 👍 is 0), so there is no true "hot" item. These are the most notable by theme:
- **Remote and hosted servers dominate.** Examples are [#7867 Evidence](https://github.com/docker/mcp-registry/pull/7867) (public and licensed data), [#7866 StampMCP](https://github.com/docker/mcp-registry/pull/7866) (print and mail PDFs), [#7864 deframer](https://github.com/docker/mcp-registry/pull/7864) (Framer to code), [#7863 Weppa](https://github.com/docker/mcp-registry/pull/7863) (managed hosting), [#7852 ExpiryRegister](https://github.com/docker/mcp-registry/pull/7852), [#7830 CaptureBatch](https://github.com/docker/mcp-registry/pull/7830), [#7859 AI2Human](https://github.com/docker/mcp-registry/pull/7859), [#7858 Agent Desk](https://github.com/docker/mcp-registry/pull/7858), [#7857 FiveSocket MT5](https://github.com/docker/mcp-registry/pull/7857) and [#7856 themes.dev](https://github.com/docker/mcp-registry/pull/7856). This suggests vendors want Docker's catalog as a distribution channel for hosted APIs.
- **Security tooling.** [#7861 Insomnia](https://github.com/docker/mcp-registry/pull/7861) (offensive security and SAST, 159 tools) and [Issue #7865 sip1-mcp-firewall](https://github.com/docker/mcp-registry/issues/7865) (a zero-egress local MCP firewall) show demand for securing MCP traffic.
- **Vertical and regulated domains.** Examples are the trucking-compliance server [#7860 CDL Waypoint](https://github.com/docker/mcp-registry/pull/7860), the e-signature servers ead-factory and gocertius, and the TCPA compliance server Agent Desk.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported today. Process friction is the only stability signal. Repeated version-bump PRs (ead-factory, gocertius) suggest that updating an existing entry is clumsy and submitters open new PRs instead.

## 6. Feature Requests & Roadmap Signals
- [Issue #7865](https://github.com/docker/mcp-registry/issues/7865) is a submission request, not a feature request. It asks to list sip1-mcp-firewall (npm `@shuliak-corp/sip1-mcp` v3.1.0, Apache-2.0, non-root Dockerfile on `node:22-alpine`).
- Submissions with `tools.json` set to `[]` (dynamic discovery) appear in several remote servers, such as Evidence and SEC EDGAR. This hints at a need for first-class support for dynamic-tool remote servers.
- Several servers use OAuth 2.1 or pay-per-call models (x402/USDC). Better documented handling of auth and monetization metadata is a plausible roadmap item. This is an inference, not something maintainers have stated.

## 7. User Feedback Summary
No direct user feedback or comments are present. These are the signals from the submissions:
- Submitters work from templates, with checklists and "Basic Requirements" sections, so the process is well understood.
- Some entries are prepared with AI assistants (for example [#6704 archlang](https://github.com/docker/mcp-registry/pull/6704) says so explicitly).
- Remote servers with no public source repo ([#7863 Weppa](https://github.com/docker/mcp-registry/pull/7863) lists none) test how the registry treats closed-source, hosted services.

## 8. Backlog Watch
These older PRs are still open and updated today, with no visible maintainer response:
- [#5240 Clipwright](https://github.com/docker/mcp-registry/pull/5240): open since 2026-09-25 (about 2 months), a local stdio server pinned to v0.33.0 that may need a rebase or version refresh.
- [#6704 archlang](https://github.com/docker/mcp-registry/pull/6704): open since 2026-11-06 (about 3 weeks).
- [#7830 CaptureBatch](https://github.com/docker/mcp-registry/pull/7830): open since 2026-11-27.

**Health assessment:** The inflow is strong, with 43 open PRs and no recorded comments in the sampled data. The bottleneck looks like maintainer review capacity. Triage, automated validation feedback or a stale-PR policy would help. The caveat is that the data shows only the top 20 of 50 PRs, and comment counts are undefined, so the lack of reviewer engagement may be a data gap rather than reality.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (Official) Digest — 2026-11-28

## 1. Today's Overview
Activity is light but steady. Over the last 24h there were 3 issues and 5 PRs updated, with no new releases. Of the 5 PRs, 3 are automated SHA bumps from github-actions[bot] (mercadopago, zoom-plugin, crowdsec), which suggests the plugin-pinning pipeline is working. The one substantive new report is a concrete bug in `commit-commands`. The project looks healthy mechanically. Human-driven triage looks thin, because external PRs are closed automatically and long-standing items go unresolved.

## 2. Releases
No new releases.

## 3. Project Progress
- No PRs were merged today. The only closed PR is the external one below.
- [#7231](https://github.com/anthropics/claude-plugins-official/pull/7231) (closed): `fix(commit-commands): make clean_gone select gone branches by upstream field`. It was auto-closed under the repo's external-PR policy. The author said as much and opened it only as a reference diff for #7230.
- Three open bot PRs bump plugin SHAs after `claude plugin validate` passed in a shared workflow run:
  - [#7233](https://github.com/anthropics/claude-plugins-official/pull/7233) mercadopago `755d3374 → 7b639909`
  - [#7234](https://github.com/anthropics/claude-plugins-official/pull/7234) zoom-plugin `86e25923 → 8bb4ec2d`
  - [#7232](https://github.com/anthropics/claude-plugins-official/pull/7232) crowdsec `9bca8a76 → 4d0f577c`

## 4. Community Hot Topics
- [#204](https://github.com/anthropics/claude-plugins-official/issues/204) Code Simplifier plugin contains ES-specific instructions. It has 7 👍 and 2 comments, the most reactions in the window. It has been open since 2026-01-12. The prompt hard-codes JavaScript/React conventions (ES modules, `function` keyword, React patterns). The underlying need is for the plugin to follow each project's own standards rather than assume a JS stack.
- [#7048](https://github.com/anthropics/claude-plugins-official/pull/7048) telegram: eight fixes for messages that never arrive. It is a draft, updated 11-27, and the author flags two items needing human input. It shows demand for reliability in the Telegram channel plugin, and it needs a maintainer decision on whether to split it.
- [#7230](https://github.com/anthropics/claude-plugins-official/issues/7230) `/clean_gone` is a silent no-op. It has no comments yet, but it is clear and reproducible.

## 5. Bugs & Stability
Ranked by severity:
1. [#7230](https://github.com/anthropics/claude-plugins-official/issues/7230) `commit-commands` `/clean_gone` never deletes anything. Step 1 runs `git branch -v` and step 3 filters with `grep '\[gone\]'`, which cannot match the git output. The command reports success while doing nothing, so it fails silently. The fix diff in #7231 was auto-closed, so no fix is pending and a maintainer would need to re-implement it.
2. [#7048](https://github.com/anthropics/claude-plugins-official/pull/7048) Telegram plugin message-delivery failures. Eight fixes are bundled, and the author calls commits 1 and 7 the most urgent. It is still a draft.
3. [#7235](https://github.com/anthropics/claude-plugins-official/issues/7235) "hello.py" has no description and looks like noise or a test submission. It is not a bug.

## 6. Feature Requests & Roadmap Signals
- No explicit new feature requests today.
- Implicit signal from #204: make Code Simplifier language-agnostic or configurable. This is a plausible small prompt-level change.
- The Telegram reliability work in #7048 may land if a maintainer picks it up, but that is uncertain given the draft state and the open questions.

## 7. User Feedback Summary
- Users want plugins that follow their own project conventions, not baked-in assumptions (#204).
- Silent failures are a pain point. A command that claims success but does nothing (#7230) erodes trust.
- Message-delivery reliability matters to Telegram channel users (#7048).
- The auto-closing of external PRs creates friction for contributors who have working fixes. The #7231 author acknowledged this.

## 8. Backlog Watch
- [#204](https://github.com/anthropics/claude-plugins-official/issues/204) has been open for about 10.5 months, with 7 👍 and a recent update. It needs a maintainer response or fix.
- [#7048](https://github.com/anthropics/claude-plugins-official/pull/7048) has been open since 2026-11-09. It is a draft with human-input questions that are still unanswered.
- [#7230](https://github.com/anthropics/claude-plugins-official/issues/7230) is a new but easily fixed bug with a ready diff in #7231, and it needs triage.
- [#7235](https://github.com/anthropics/claude-plugins-official/issues/7235) probably needs closing as invalid or spam.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Digest: 2026-11-28

## 1. Today's Overview
Activity today was submission-driven. 20 issues were updated in 24 hours, and none of them were PRs or releases. 17 issues are open and 3 are closed. All 20 are `resource-submission` issues, so no bug reports, feature requests or discussion threads appeared. The automated validation pipeline looks healthy. 15 of the 20 carry `validation-passed` and 1 carries `validation-failed`. Three more were auto-closed, and one (#3694) has no validation label yet. No PRs were updated, so the maintainer has not merged any of these submissions yet.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today. The only closures are three issues auto-closed by the bot while still in `validation-pending`: [#3704](https://github.com/hesreallyhim/awesome-claude-code/issues/3704), [#3696](https://github.com/hesreallyhim/awesome-claude-code/issues/3696) and [#3693](https://github.com/hesreallyhim/awesome-claude-code/issues/3693). These closures are not feature work. The list itself did not change today, and 17 submissions are waiting for review.

## 4. Community Hot Topics
No issue drew meaningful engagement. Every issue has 0 👍, and each has 1 comment, which is probably the validation bot's. The exception is #3694, with 0 comments. The more useful signal is which categories the submissions fall into:

- **Remote control, notifications and mobile:** [#3705 AgentDeck](https://github.com/hesreallyhim/awesome-claude-code/issues/3705) is an E2E-encrypted mobile client. [#3702 Cawide](https://github.com/hesreallyhim/awesome-claude-code/issues/3702) runs Claude Code in a persistent PTY from an iPhone. [#3693 NotchTasks](https://github.com/hesreallyhim/awesome-claude-code/issues/3693) shows permission requests on the desktop. Users want to supervise agents away from the terminal.
- **Skills:** [#3708 Video Editor](https://github.com/hesreallyhim/awesome-claude-code/issues/3708), [#3700 Damdit](https://github.com/hesreallyhim/awesome-claude-code/issues/3700), [#3701 k8s-security-audit](https://github.com/hesreallyhim/awesome-claude-code/issues/3701) and [#3689 100x Engineer](https://github.com/hesreallyhim/awesome-claude-code/issues/3689).
- **Security and permissions:** [#3698 Safe Vibe Coding Kit](https://github.com/hesreallyhim/awesome-claude-code/issues/3698) and [#3692 AI Access Auditor](https://github.com/hesreallyhim/awesome-claude-code/issues/3692), which audits permission allowlists.
- **Orchestration and quota:** [#3707 quota-boss](https://github.com/hesreallyhim/awesome-claude-code/issues/3707) and [#3694 subagent-toolkit](https://github.com/hesreallyhim/awesome-claude-code/issues/3694).
- **Memory and observability:** [#3699 MemoraX Code](https://github.com/hesreallyhim/awesome-claude-code/issues/3699) for cross-session memory, and [#3696 reinwatch](https://github.com/hesreallyhim/awesome-claude-code/issues/3696) for monitoring subagents.
- **Creative media:** [#3688 vedit](https://github.com/hesreallyhim/awesome-claude-code/issues/3688) provides MCP-driven video editing.

## 5. Bugs & Stability
No bugs or crashes were reported.

There are two process problems:
1. [#3708](https://github.com/hesreallyhim/awesome-claude-code/issues/3708) carries `validation-failed`. The data doesn't say why, so the submitter needs to check the bot comment.
2. Three submissions were auto-closed in `validation-pending`. [#3704](https://github.com/hesreallyhim/awesome-claude-code/issues/3704) kept the template placeholder title `<name of your resource>`, which suggests the form was filled in carelessly. Closing is presumably the bot's response to missing or incomplete fields.

No fix PRs exist or are needed.

## 6. Feature Requests & Roadmap Signals
No one asked for a feature on the list itself. The category names the submissions use do show where the ecosystem is moving:
- Categories used today include "Remote Control, Notifications & Voice I/O", "Providers, Runtime & Integration Infrastructure" and "Memory & Context Persistence". These look like a newer, finer-grained taxonomy.
- Mobile clients and agent supervision tools are the largest single cluster, with three submissions.
- [#3691 Oh My Claude](https://github.com/hesreallyhim/awesome-claude-code/issues/3691) targets DeepSeek Harness. It suggests Claude Code-adjacent tooling is spreading to other model backends.

I can't predict from this data which, if any, of these will be accepted. The maintainer's decision is the gate.

## 7. User Feedback Summary
Submitters didn't leave direct feedback. Their descriptions suggest these needs:
- Control and visibility into long-running agents, from phone or desktop ([#3705](https://github.com/hesreallyhim/awesome-claude-code/issues/3705), [#3702](https://github.com/hesreallyhim/awesome-claude-code/issues/3702), [#3696](https://github.com/hesreallyhim/awesome-claude-code/issues/3696)).
- Safer permission handling and security guardrails ([#3692](https://github.com/hesreallyhim/awesome-claude-code/issues/3692), [#3698](https://github.com/hesreallyhim/awesome-claude-code/issues/3698)).
- Persistent memory across sessions ([#3699](https://github.com/hesreallyhim/awesome-claude-code/issues/3699)).
- Using several AI subscriptions or free tiers together ([#3707](https://github.com/hesreallyhim/awesome-claude-code/issues/3707)).
- Domain workflows such as Kubernetes audits, website audits, PR descriptions ([#3690 Tracetoon](https://github.com/hesreallyhim/awesome-claude-code/issues/3690)), paper figures ([#3695](https://github.com/hesreallyhim/awesome-claude-code/issues/3695)) and video editing.

## 8. Backlog Watch
Today's data covers only issues updated in the last 24 hours, so it can't show long-standing items. It shows these points:
- 17 open submissions are awaiting maintainer review, and 14 of them have already passed validation. That is a queue of roughly 14 items ready to act on. Reviewing them would stop it growing.
- [#3694 subagent-toolkit](https://github.com/hesreallyhim/awesome-claude-code/issues/3694) has no validation label and no comments. The validation bot may have missed it, because its title lacks the `[Resource]:` prefix variants other issues use. Maintainers should check that the workflow ran.
- [#3708](https://github.com/hesreallyhim/awesome-claude-code/issues/3708) is the only `validation-failed` item. It needs a fix from the submitter or a maintainer ruling.

**Health assessment:** Submission volume is high and automation handles intake well. The maintainer review step is the bottleneck, and no PR activity was recorded today.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Digest — 2026-11-28

## 1. Today's Overview
Activity today was submission-only. Six PRs were opened and none were merged or closed. No issues were updated and there were no releases. All six are community "add a skill/listing" requests (#1510–#1515). None has comments or reactions yet. Maintainer review capacity is the bottleneck, not contributor interest. The project's health is good as a discovery hub, but triage keeps up poorly with the inflow.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed in the last 24 hours, so no content was added to the list today. Six submissions are waiting for review.

## 4. Community Hot Topics
No item has comments or 👍 reactions, so there are no "hot" threads. The submissions cluster into these themes:

| PR | Theme | Notes |
|---|---|---|
| [#1515](https://github.com/VoltAgent/awesome-agent-skills/pull/1515) | Creative and media | A pack of 87 free MIT skills from Skillry: B-roll effects, launch scenes, PPT decks |
| [#1514](https://github.com/VoltAgent/awesome-agent-skills/pull/1514) | Security | Insomnia MCP and skill, with about 160 SAST/DAST/CVE tools across 10 engines. It is listed on the Official MCP Registry. |
| [#1513](https://github.com/VoltAgent/awesome-agent-skills/pull/1513) | Payments and commerce | PACT (Protocol for Agent-initiated Commerce Transactions). The author flags an acronym clash with an unrelated project. |
| [#1512](https://github.com/VoltAgent/awesome-agent-skills/pull/1512) | Knowledge and reference | Edgepedia, a keyless, read-only encyclopedia with 519,000+ cited articles |
| [#1511](https://github.com/VoltAgent/awesome-agent-skills/pull/1511) | Marketing | NameIO plugin, 15 GEO/AEO and SEO skills paired with a hosted OAuth 2.1 MCP server |
| [#1510](https://github.com/VoltAgent/awesome-agent-skills/pull/1510) | Crypto and finance | ours.meme, perp market creation on BNB Chain |

Underlying needs:
- Contributors use the list as a distribution channel.
- Many submissions bundle an MCP server with a skill, so the line between "skill" and "MCP integration" is blurring.
- Domain-specific skills (security, payments, marketing) are growing.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported. This is a curated list, not a runtime project.

## 6. Feature Requests & Roadmap Signals
There were no explicit feature requests. The PRs suggest some signals:
- **Taxonomy pressure.** Submissions such as #1514, #1511 and #1512 are MCP-centric. The maintainers may need clearer rules on what counts as a "skill" versus an MCP server.
- **Category growth.** Security, Marketing, Specialized Domains and Creative are active areas. These sections may need subcategories.
- **Bulk packs.** #1515 (87 skills) and #1514 (160 tools) raise the question of whether a repo gets one line or several.

## 7. User Feedback Summary
There was no direct user feedback. Contributor behavior shows:
- Contributors follow the list rules and mention alphabetical ordering, licensing (MIT) and valid `SKILL.md` frontmatter (#1513, #1512).
- #1513 shows awareness of naming collisions in the ecosystem.
- Several submissions are promotional, for example #1510 (a crypto product) and #1514 (a security tool). Quality and relevance vetting will matter for the list's credibility.

## 8. Backlog Watch
All six PRs are new (created 2026-11-28), so none is overdue. The PR numbers run up to #1515 and today's PRs have not been triaged. I can't tell from today's data how large the older backlog is. I'd recommend that maintainers:
- Review the security and finance-related submissions (#1514, #1510) for safety and trust, since they involve offensive-security tooling and financial-trading functionality.
- Resolve the "skill vs. MCP" scope question before merging #1514, #1511 and #1512.
- Check older open PRs for staleness. They are not in today's 24-hour window.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*