# MCP Ecosystem Digest 2026-12-29

> Issues: 51 | PRs: 1 | Projects covered: 7 | Generated: 2026-12-28 17:28 UTC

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

Repository: [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)

## 1. Today's Overview
The last 24 hours look like a **backlog cleanup rather than new development**: 51 issues were updated and all are now closed, with one PR closed and no releases. The newest issue in the top 50 shown was created on 2026-12-05, so this window shows no fresh incoming reports there. Many items carry `v2` or `closed-superseded-v2` labels, which suggests triage tied to the v2 line. Zero open issues among those updated is a good sign for backlog hygiene, but the data gives no close reasons, so **closed should not be read as fixed**.

## 2. Project Progress
**Pull requests**
- [PR #89](https://github.com/modelcontextprotocol/servers/pull/89) (closed): removes SQLite server docs for a missing Anthropic summary feature. It was opened on 2024-11-27, about 25 months ago. The data does not say whether it was merged.

**Closed issues**

No fix PRs appear in today's data, so none of these can be credited to a change made today.

| Area | Closed items |
|---|---|
| git | [#5641](https://github.com/modelcontextprotocol/servers/issues/5641) branch prefix, [#5742](https://github.com/modelcontextprotocol/servers/issues/5742) reset on unborn branch, [#5647](https://github.com/modelcontextprotocol/servers/issues/5647) input descriptions, [#5176](https://github.com/modelcontextprotocol/servers/issues/5176) `"null"` strings |
| filesystem | [#5829](https://github.com/modelcontextprotocol/servers/issues/5829) line endings, [#5746](https://github.com/modelcontextprotocol/servers/issues/5746) encoding claim, [#896](https://github.com/modelcontextprotocol/servers/issues/896) `search_files` description |
| memory | [#5609](https://github.com/modelcontextprotocol/servers/issues/5609) docs, [#5624](https://github.com/modelcontextprotocol/servers/issues/5624) lock race, [#5654](https://github.com/modelcontextprotocol/servers/issues/5654) silent duplicate relations |
| Tests and packaging | [#5643](https://github.com/modelcontextprotocol/servers/issues/5643), [#5644](https://github.com/modelcontextprotocol/servers/issues/5644), [#5645](https://github.com/modelcontextprotocol/servers/issues/5645), [#5658](https://github.com/modelcontextprotocol/servers/issues/5658), [#5611](https://github.com/modelcontextprotocol/servers/issues/5611) Docker stop handling |

## 3. Community Hot Topics
| Item | Comments / 👍 | Underlying need |
|---|---|---|
| [#4117](https://github.com/modelcontextprotocol/servers/issues/4117) Memory persistence hardening | 23 / 0 | Safe defaults: atomic writes, quotas, redaction, guardrails |
| [#692](https://github.com/modelcontextprotocol/servers/issues/692) Custom memory path ignored | 15 / 14 | Predictable, durable storage location |
| [#1748](https://github.com/modelcontextprotocol/servers/issues/1748) macOS transport closes | 11 / 14 | Reliable startup and diagnosable failures |
| [#4118](https://github.com/modelcontextprotocol/servers/issues/4118) Puppeteer guardrails | 11 / 0 | Limits on browser automation, current SDK |
| [#1469](https://github.com/modelcontextprotocol/servers/issues/1469) Filesystem won't start on Windows | 11 / 0 | Easier Windows setup |

Two themes stand out: **secure-by-default behaviour** (#4116, #4117, #4118, all from one author) and **setup reliability across platforms**.

## 4. Bugs & Stability
No new bug reports are visible for today. The items below are older reports closed or updated in this window, ranked by my assessment of severity. No linked fix PRs are included in the data.

**High: security**
- [#4143](https://github.com/modelcontextprotocol/servers/issues/4143): `fetch` lacks SSRF protection, with a reported risk of leaking cloud IAM credentials.
- [#4116](https://github.com/modelcontextprotocol/servers/issues/4116): related private-network, redirect/DNS and response-size gaps.
- Both are closed with no resolution shown. **Verify this before relying on `fetch` in cloud-hosted agents.**

**Medium: data integrity**
- [#5829](https://github.com/modelcontextprotocol/servers/issues/5829): `edit_file` rewrites line endings on untouched lines, and the diff does not show it.
- [#5624](https://github.com/modelcontextprotocol/servers/issues/5624): a race can remove a live memory lock guard.
- [#692](https://github.com/modelcontextprotocol/servers/issues/692): memory data written to a temporary NPX directory.

**Medium: broken functionality**
- [#5641](https://github.com/modelcontextprotocol/servers/issues/5641): `git_branch` output breaks downstream git tools.
- [#3144](https://github.com/modelcontextprotocol/servers/issues/3144), [#3074](https://github.com/modelcontextprotocol/servers/issues/3074): memory reads fail schema validation.
- [#1624](https://github.com/modelcontextprotocol/servers/issues/1624): `fetch` schema incompatible with Gemini 2.5 Pro.
- [#3232](https://github.com/modelcontextprotocol/servers/issues/3232): one unavailable directory stops the filesystem server from starting.

**Low**
- [#5742](https://github.com/modelcontextprotocol/servers/issues/5742): `git_reset` fails before the first commit.
- [#5642](https://github.com/modelcontextprotocol/servers/issues/5642): an invalid `GZIP_MAX_FETCH_SIZE` disables the size cap. This could rank higher where that cap is a security control.

## 5. Feature Requests & Roadmap Signals
- **Hardening:** [#4117](https://github.com/modelcontextprotocol/servers/issues/4117) is labelled `enhancement` and `v2`, making memory safety work the most plausible candidate for upcoming releases. Closure alone does not show which parts were adopted.
- **Tool metadata:** [#5647](https://github.com/modelcontextprotocol/servers/issues/5647) (parameter descriptions) and [#3573](https://github.com/modelcontextprotocol/servers/issues/3573) (git tool annotations) point to demand for schemas that models and clients can interpret reliably.
- **New server submissions:** [#3685](https://github.com/modelcontextprotocol/servers/issues/3685), [#3710](https://github.com/modelcontextprotocol/servers/issues/3710), [#3554](https://github.com/modelcontextprotocol/servers/issues/3554), [#3689](https://github.com/modelcontextprotocol/servers/issues/3689) and [#3703](https://github.com/modelcontextprotocol/servers/issues/3703) were all closed. I would not expect them in a next version.

## 6. User Feedback Summary
- **Setup friction:** Windows `npx` configs ([#3460](https://github.com/modelcontextprotocol/servers/issues/3460)), doubled drive letters ([#699](https://github.com/modelcontextprotocol/servers/issues/699)) and macOS connection drops.
- **Client compatibility:** problems reported with VS Code Copilot ([#1752](https://github.com/modelcontextprotocol/servers/issues/1752), [#2030](https://github.com/modelcontextprotocol/servers/issues/2030)), Claude Code ([#3665](https://github.com/modelcontextprotocol/servers/issues/3665), [#3258](https://github.com/modelcontextprotocol/servers/issues/3258)) and Gemini.
- **Misleading descriptions:** tool text that overstates or blurs behaviour ([#896](https://github.com/modelcontextprotocol/servers/issues/896), [#5746](https://github.com/modelcontextprotocol/servers/issues/5746)).
- **Ecosystem trust:** [#3635](https://github.com/modelcontextprotocol/servers/issues/3635) warns of systematic forking and republishing as a supply-chain risk.

The sample is mostly problem reports, so it cannot measure overall satisfaction.

## 7. Backlog Watch
This data includes no open issues or PRs, so it **cannot identify what is currently waiting on maintainers**. These closed items deserve a follow-up check:
- [#4143](https://github.com/modelcontextprotocol/servers/issues/4143) and [#4116](https://github.com/modelcontextprotocol/servers/issues/4116): confirm whether SSRF protection shipped or the risk was accepted and documented.
- [#3635](https://github.com/modelcontextprotocol/servers/issues/3635): confirm the supply-chain concern was routed somewhere actionable.
- [#692](https://github.com/modelcontextprotocol/servers/issues/692) and [#1748](https://github.com/modelcontextprotocol/servers/issues/1748): each has 14 👍, so confirm that v2 actually resolves them.

**Health assessment:** backlog cleanup was strong, while development activity visible in this window was low. A single day of data is not enough to judge the longer-term trend.

---

## Cross-Ecosystem Comparison

# MCP and Agent Tooling: Cross-Project Comparison, 2026-12-29

## 1. Ecosystem Overview
These projects are mostly the tooling layer around AI agents (protocol servers, registries, catalogs, plugins and skills) rather than personal assistants themselves. In today's window, the largest volume is in catalog submissions, led by Awesome MCP Servers with 231 updated PRs. Engineering work centres on reliability and safety: registry verification, plugin resource use, and hardening requests against the reference servers. This is a one-day snapshot, partly based on samples, so it shows current activity rather than trends.

## 2. Activity Comparison

| Project | Issues updated | PRs updated (open / merged or closed) | Release | Health (/10) | Basis for score |
|---|---|---|---|---|---|
| MCP Servers | 51 (all closed) | 1 (0 / 1) | None | 6 | Strong cleanup, little visible development, SSRF outcome unconfirmed |
| MCP Registry | 2 | 2 (0 / 2) | **v1.8.46** | 8 | Problem addressed and released, promotion PR closed |
| Awesome MCP Servers | 0 | 231 (221 / 10) | None | 6 | Very high intake, about 4% closed |
| Docker MCP Registry | 0 | 7 (4 / 3) | None | 6 | Light flow, oldest open PR is 74 days |
| Claude Plugins | 3 | 3 (3 / 0) | None | 7 | Quick PRs for 2 of 3 issues, nothing merged yet |
| Awesome Agent Skills | 0 | 37 (16 / 21) | None | 7 | 57% closed, but dead links reported |
| Awesome Claude Code | 0 | 0 | None | N/A | No activity |

*Scores are my judgment from this window only. "Closed" does not mean merged or fixed.*

## 3. MCP Servers's Position

**Advantages**
- It is the core reference, so its behaviour and defaults matter to the wider ecosystem.
- It shows the deepest discussion among the counts available: up to 23 comments ([#4117](https://github.com/modelcontextprotocol/servers/issues/4117)) and 14 👍 ([#692](https://github.com/modelcontextprotocol/servers/issues/692), [#1748](https://github.com/modelcontextprotocol/servers/issues/1748)). The Registry's top item has 7 comments and 2 👍.

**Technical approach**
- MCP Servers ships runnable server code (filesystem, git, memory, fetch).
- The registries handle metadata, distribution and verification.
- The awesome lists handle discovery.
- Claude Plugins and Agent Skills package agent behaviour for coding workflows.

**Community size:** the data has no star or contributor counts, so size can't be compared. The comment and 👍 figures are lifetime totals on individual items, and many PR comment counts are missing.

**Main risk:** [#4143](https://github.com/modelcontextprotocol/servers/issues/4143) and [#4116](https://github.com/modelcontextprotocol/servers/issues/4116) (SSRF in `fetch`) are closed with no resolution shown. Verify this before using `fetch` in cloud-hosted agents.

## 4. Shared Technical Focus Areas

| Need | Projects | Specific signals |
|---|---|---|
| **Security and trust** | Servers, Awesome MCP, Docker, Agent Skills, Registry | SSRF and supply-chain concerns ([#3635](https://github.com/modelcontextprotocol/servers/issues/3635)); audit logs and compliance receipts; read-only or approval-gated servers; package ownership checks |
| **Setup and client portability** | Servers, Registry, Agent Skills | Windows `npx` and macOS failures; no shared mapping from package metadata to `mcp.json` ([#650](https://github.com/modelcontextprotocol/registry/issues/650)); MCP connection diagnosis |
| **Token and context cost** | Claude Plugins, Agent Skills | Idle polling ([#7462](https://github.com/anthropics/claude-plugins-official/issues/7462)); repeated review findings ([#7461](https://github.com/anthropics/claude-plugins-official/issues/7461)); context cost measurement |
| **Bounded resources** | Claude Plugins, Servers | Over 3 GB memory per hook run ([#7459](https://github.com/anthropics/claude-plugins-official/issues/7459)); response size caps and a bypass through invalid configuration |
| **Persistent memory** | Servers, Awesome MCP, Agent Skills | Atomic writes, quotas and predictable storage paths; new memory servers and skills |
| **Hosted endpoints and auth** | Docker, Awesome MCP | 5 of 7 Docker submissions are remote; authentication ranges from none to OAuth 2.1 |

## 5. Differentiation Analysis

| Project | Focus | Primary users | Architecture or model |
|---|---|---|---|
| MCP Servers | Reference implementations | Server and client developers | Locally runnable servers |
| MCP Registry | Canonical metadata and verification | Client and IDE builders, publishers | Hosted service with scheduled sweeps |
| Docker MCP Registry | Server catalog for Docker | Docker users, server vendors | PR-based catalog; today's intake is mostly remote |
| Awesome MCP Servers | Broad discovery | Developers looking for servers | Curated list |
| Claude Plugins | Official plugins, including security | Claude Code users | Hooks, scans and skills |
| Awesome Agent Skills | Skill discovery | Coding-agent users | Curated list |

## 6. Community Momentum & Maturity

- **High-volume intake:** Awesome MCP Servers and Awesome Agent Skills. This shows contributor interest, not code maturity.
- **Active iteration:** MCP Registry (release shipped) and Claude Plugins (fixes under review).
- **Consolidating:** MCP Servers. The v2-related labels suggest triage for that line.
- **Light:** Docker MCP Registry.
- **Quiet today:** Awesome Claude Code. One day does not indicate dormancy.

## 7. Trend Signals
The value to developers below is my interpretation of the signals.

1. **Safe defaults are becoming an expectation.** Block private networks, cap response sizes, write atomically and fail closed on invalid limits.
2. **Verifiability is emerging as a product area.** Consider audit trails and approval steps for agents that act on a user's behalf. The evidence is new submissions, not proven adoption.
3. **Agent efficiency matters to users.** Prefer completion notifications over polling, and pass prior results into repeat reviews.
4. **Test on large and messy environments.** Very large working trees, concurrent sessions, Windows paths and unavailable directories all exposed failures.
5. **Portability is a gap.** Test launch configurations and tool schemas across clients; problems were reported with VS Code Copilot, Claude Code and Gemini.
6. **Vet what you install.** A listing is not an endorsement of quality or safety. Check repository liveness, provenance and permissions, especially for skills that sign transactions or manage accounts.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry (official) Project Digest: 2026-12-29

## 1. Today's Overview
Activity was light and focused on maintenance: 2 issues and 2 PRs were updated in the last 24 hours, and one release (v1.8.46) was published. The main work improves how the registry sweep shares verification capacity, followed by a PR to promote that version to production. No PRs remain open among those updated, and no new user-facing bug reports appear in the data. The one substantive open issue, [#650](https://github.com/modelcontextprotocol/registry/issues/650), is a long-standing request for client integration guidance.

## 2. Releases
### [v1.8.46](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.46)
- **Shared capacity:** The registry sweep now shares supplemental verification capacity across container images, bundles and other packages.
- **Docker Hub priority:** Availability checks now run ahead of ownership sampling.
- **Retries:** Deferred checks can be retried without reusing evidence.
- **Enforcement:** Container actions remain preview-only.

The supplied release notes are cut off at "Provider limits", so check the release page for the rest. The data shows no breaking changes or migration steps.

## 3. Project Progress
Both PRs are closed. The data does not say individually whether each was merged.

- [#2078](https://github.com/modelcontextprotocol/registry/pull/2078), **Share sweep verification capacity and preserve missing image retries:** This addresses two problems:
  - In sweep 43, 117 non-container candidates competed for 100 supplemental listing checks, and no confirmed image group received a live check.
  - Earlier ownership checks could use up Docker Hub's 40 manifest attempts before the rotating sample reached missing tags.
- [#2079](https://github.com/modelcontextprotocol/registry/pull/2079), **Promote registry v1.8.46 with Docker enforcement in preview:** This changes only the production image tag, from 1.8.45 to 1.8.46. It keeps the eight-hour schedule, rate limit safeguards and enforcement policy. The data does not confirm that the deployment completed.

## 4. Community Hot Topics
- [#650](https://github.com/modelcontextprotocol/registry/issues/650), **Official guidance on parsing stdio packages into `mcp.json`** (7 comments, 👍 2)
  - The author is building MCP Registry support in GitHub Copilot for JetBrains IDEs.
  - The underlying need is a consistent way to turn `packages` metadata (including runtime arguments) into a client launch configuration.
  - Without shared guidance, different clients could interpret the same server entry differently.

The other items show little community engagement: [#2080](https://github.com/modelcontextprotocol/registry/issues/2080) has one comment, and PR comment counts are unavailable.

## 5. Bugs & Stability
No crashes or regressions were reported in the updated issues.

| Severity (assessed) | Problem | Status |
|---|---|---|
| Medium | Sweep verification capacity starvation: missing Docker images might not be reached by live checks | Addressed by [#2078](https://github.com/modelcontextprotocol/registry/pull/2078) and included in v1.8.46 |

[#2080](https://github.com/modelcontextprotocol/registry/issues/2080) was an accidental probe, self-described as a capability smoke test, and is closed. It is not a defect.

## 6. Feature Requests & Roadmap Signals
- **Client configuration guidance ([#650](https://github.com/modelcontextprotocol/registry/issues/650)):** This is the only request in today's data. It would most naturally be met through documentation or a reference mapping. Nothing indicates it is scheduled for the next version.
- **Docker enforcement:** Keeping container actions preview-only suggests enforcement may be enabled later. This is an inference, and no timeline is given.

## 7. User Feedback Summary
- **Pain point:** Client implementers are unsure how to translate stdio package metadata into `mcp.json` ([#650](https://github.com/modelcontextprotocol/registry/issues/650)).
- **Use case:** IDE integration of the registry, specifically GitHub Copilot for JetBrains.
- **Satisfaction:** The data is too limited to judge overall sentiment.

## 8. Backlog Watch
- [#650](https://github.com/modelcontextprotocol/registry/issues/650) has been open since 2025-10-11, more than 14 months, and was updated on 2026-12-28. It deserves a maintainer decision: publish official guidance, link to existing documentation, or state that it is out of scope. The supplied data does not show whether maintainers have already replied in the comments.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Project Digest: 2026-12-29

Repository: [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)

## 1. Today's Overview
Submission activity is high: **231 PRs were updated in the last 24 hours**, with **221 still open** and **10 merged or closed** (about 4%). No issues were updated and there are no new releases. The sampled PRs are mostly new server listings, and 14 of the 20 were opened on December 28. The open-to-closed ratio suggests review capacity may be lagging behind intake, though one day of update data can't show whether the backlog is growing.

*Scope: the detail below covers 20 of the 231 PRs. Comment counts were unavailable, so items are not ranked by discussion.*

## 3. Project Progress
Two of the 10 merged or closed PRs appear in the sample. The data marks both as closed but doesn't say whether they were merged.

| PR | Proposed addition | Category |
|---|---|---|
| [#22266](https://github.com/punkpeye/awesome-mcp-servers/pull/22266) | Ashutos1997/ffmpeg-mcp-server | Multimedia Process |
| [#24996](https://github.com/punkpeye/awesome-mcp-servers/pull/24996) | LexKurion/lexkurionai | Developer Tools |

## 4. Community Hot Topics
No PR can be identified as most discussed: comment counts are missing and every sampled PR has 0 👍. These themes stand out among the submissions:

- **Agent trust and compliance:** [#25315](https://github.com/punkpeye/awesome-mcp-servers/pull/25315) (TrustNotch, tamper-evident audit logs) and [#25316](https://github.com/punkpeye/awesome-mcp-servers/pull/25316) (Hi Vibes compliance receipts) both target verifiable records of what agents did.
- **Multi-agent workflows:** [#25318](https://github.com/punkpeye/awesome-mcp-servers/pull/25318) (Agent Delegate) hands review and drafting to parallel workers, and [#25322](https://github.com/punkpeye/awesome-mcp-servers/pull/25322) (AgentsOnly) offers a social network for agents.
- **Specialized data access:** [#25324](https://github.com/punkpeye/awesome-mcp-servers/pull/25324) (Brazilian procurement red flags), [#25047](https://github.com/punkpeye/awesome-mcp-servers/pull/25047) (mechanical patents) and [#19042](https://github.com/punkpeye/awesome-mcp-servers/pull/19042) (market data).
- **Hosted remote servers:** [#25047](https://github.com/punkpeye/awesome-mcp-servers/pull/25047), [#25317](https://github.com/punkpeye/awesome-mcp-servers/pull/25317) (RenderHub) and [#25313](https://github.com/punkpeye/awesome-mcp-servers/pull/25313) (SyncForge) offer HTTP or hosted endpoints.

## 5. Bugs & Stability
No bugs, crashes or regressions appear in today's data. With no issues updated, this is an absence of reports rather than evidence of stability.

The nearest maintenance item is [#18346](https://github.com/punkpeye/awesome-mcp-servers/pull/18346), which updates links for two servers (conv2pdf and MailProbe) whose repositories moved. It is still open.

## 6. Feature Requests & Roadmap Signals
There are no user feature requests, and a curated list has no versioned roadmap in this data. Likely near-term changes are further category additions. Complete submissions (`has-glama`, `valid-name`) are plausibly better placed to be merged, but the data doesn't show merge criteria.

## 7. User Feedback Summary
The data contains no direct user feedback. Submitters' descriptions point to these use cases:

- **Personal data ownership:** [#25319](https://github.com/punkpeye/awesome-mcp-servers/pull/25319) (PulsHealth) reads Apple Health data from a self-hosted database.
- **Job search:** [#25311](https://github.com/punkpeye/awesome-mcp-servers/pull/25311) (jobfishing-ai).
- **Agent memory:** [#25312](https://github.com/punkpeye/awesome-mcp-servers/pull/25312) (yomogi-mcp).
- **Low-friction setup:** [#25324](https://github.com/punkpeye/awesome-mcp-servers/pull/25324) and [#25047](https://github.com/punkpeye/awesome-mcp-servers/pull/25047) highlight that no API key is needed.

Satisfaction or dissatisfaction with the list itself can't be assessed.

## 8. Backlog Watch
**Oldest open PRs in the sample** (age as of December 29):

| PR | Age | Why it matters |
|---|---|---|
| [#18346](https://github.com/punkpeye/awesome-mcp-servers/pull/18346) | 57 days | Fixes outdated repository links |
| [#19042](https://github.com/punkpeye/awesome-mcp-servers/pull/19042) | 50 days | New finance server with 26 tools |
| [#23974](https://github.com/punkpeye/awesome-mcp-servers/pull/23974) | 9 days | New Art & Culture listing |

**Submissions that may need contributor fixes:**
- [#25047](https://github.com/punkpeye/awesome-mcp-servers/pull/25047) and [#25317](https://github.com/punkpeye/awesome-mcp-servers/pull/25317) are labelled `missing-glama`.
- [#25313](https://github.com/punkpeye/awesome-mcp-servers/pull/25313) is labelled `missing-glama` and `non-github-url`, and has an uninformative title ("Patch 1").
- [#25323](https://github.com/punkpeye/awesome-mcp-servers/pull/25323) has an empty summary.

**Suggested priority:** review #18346 first, since it corrects existing entries, then #19042.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Project Digest: 2026-12-29

## 1. Today's Overview
Activity was light and consisted entirely of server submissions. Seven pull requests were updated in the last 24 hours (4 open, 3 closed), with no issue updates and no releases. Five of the seven propose remote (hosted) servers, while GridPin and opa-authz are the exceptions. The data doesn't show whether the three closed PRs were merged or rejected, and it has no usable comment counts, so neither acceptance rate nor discussion level can be assessed.

## 2. Releases
None.

## 3. Project Progress
Three submissions were closed. **Their merge status is not reported**, so they shouldn't be counted as additions to the catalog without checking.

| PR | Server | What it offers | Open for |
|---|---|---|---|
| [#6468](https://github.com/docker/mcp-registry/pull/6468) | Remembite | Remote server with OAuth sign-in over streamable HTTP | 56 days (closed Dec 28) |
| [#8719](https://github.com/docker/mcp-registry/pull/8719) | Finatic Developer | Hosted, read-only developer server (description truncated) | 15 days (closed Dec 27) |
| [#8129](https://github.com/docker/mcp-registry/pull/8129) | opa-authz | Rego policy evaluation with OPA, or decisions from an AuthZEN 1.0 PDP | 24 days (closed Dec 27) |

No feature work or fixes to the registry itself appear in this data.

## 4. Community Hot Topics
No PR can be ranked as most discussed: comment counts are missing and all show 0 👍. These open submissions point to what contributors want listed:

- **[#7370 Vendo AI](https://github.com/docker/mcp-registry/pull/7370):** a remote server using OAuth 2.1 with dynamic client registration, with an API key also mentioned.
- **[#8114 SEO Toolkit Europe](https://github.com/docker/mcp-registry/pull/8114):** an unauthenticated remote server with four read-only tools for SEO data.
- **[#8527 Schedurly](https://github.com/docker/mcp-registry/pull/8527):** social media scheduling built for agents, with user approval before posts are scheduled.
- **[#5754 GridPin](https://github.com/docker/mcp-registry/pull/5754):** offline geocoding and reverse geocoding with no API key.

**Underlying needs (inferred from the submissions):**
- Listing hosted endpoints with varied authentication, from none to OAuth 2.1.
- Limiting agent risk through read-only tools or approval steps.
- Running locally without external API dependencies.

## 5. Bugs & Stability
No bugs, crashes or regressions appear in today's data. With no issues updated, this is an absence of reports rather than evidence of stability.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests. The main signal is the share of remote servers (5 of 7), which suggests that support for hosted endpoints and their authentication will stay relevant. The project has no releases in this data, so there is no basis for predicting a next version. The nearest catalog additions would come from the four open PRs, if accepted.

## 7. User Feedback Summary
The data contains no direct user feedback, so satisfaction can't be judged. The use cases below come from submitters' own descriptions:

- SEO analysis ([#8114](https://github.com/docker/mcp-registry/pull/8114))
- Social media publishing ([#8527](https://github.com/docker/mcp-registry/pull/8527))
- Offline location lookup ([#5754](https://github.com/docker/mcp-registry/pull/5754))
- Policy and authorization checks ([#8129](https://github.com/docker/mcp-registry/pull/8129))

## 8. Backlog Watch
All four open PRs were updated on Dec 27 or 28. The data doesn't say who updated them or whether a maintainer has reviewed them.

| PR | Server | Age at Dec 29 | Priority |
|---|---|---|---|
| [#5754](https://github.com/docker/mcp-registry/pull/5754) | GridPin | 74 days | Highest: oldest open item here |
| [#7370](https://github.com/docker/mcp-registry/pull/7370) | Vendo AI | 40 days | High |
| [#8114](https://github.com/docker/mcp-registry/pull/8114) | SEO Toolkit Europe | 26 days | Normal |
| [#8527](https://github.com/docker/mcp-registry/pull/8527) | Schedurly | 20 days | Normal |

**Suggested action:** check the review status of #5754 and #7370 first. This list covers only PRs updated in the last 24 hours, so older inactive submissions would not show up.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (official) Project Digest: 2026-12-29

Source: [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official)

## 1. Today's Overview
Activity was light, with 3 issues and 3 PRs updated in the last 24 hours, none closed or merged, and no new releases. All three issues are about the reliability or efficiency of the two security plugins, `security-guidance` and `claude-security`. Two of them already have linked PRs, both opened by the issue's own reporter. The third PR is a documentation clarification for the skill creator. Contributors are responding quickly, but the data shows no merges yet.

## 2. Releases
None.

## 3. Project Progress
No PRs were merged or closed, so no features or fixes landed. Three PRs are open:

| PR | Purpose | Linked issue |
|---|---|---|
| [#7460](https://github.com/anthropics/claude-plugins-official/pull/7460) | Read the untracked file list without holding it all in memory | Fixes #7459 |
| [#7463](https://github.com/anthropics/claude-plugins-official/pull/7463) | Longer waits during `claude-security` scans and triage | Part of #7462 |
| [#7458](https://github.com/anthropics/claude-plugins-official/pull/7458) | Clarify skill creator evaluation instructions | Closes #7448 |

## 4. Community Hot Topics
Engagement is low. [Issue #7459](https://github.com/anthropics/claude-plugins-official/issues/7459) has the only reported comment (1), and no issue or PR has a 👍. PR comment counts were not available.

The underlying needs are:
- **Scaling to large repositories:** hooks should use bounded memory even with millions of untracked files ([#7459](https://github.com/anthropics/claude-plugins-official/issues/7459)).
- **Lower overhead while waiting:** long scans should not spend model requests on polling ([#7462](https://github.com/anthropics/claude-plugins-official/issues/7462)).
- **Less repetitive review:** the reviewer should know what it has already reported ([#7461](https://github.com/anthropics/claude-plugins-official/issues/7461)).

## 5. Bugs & Stability
Severity rankings are my assessment from the issue summaries.

| Severity | Issue | Impact | Fix status |
|---|---|---|---|
| **High** | [#7459](https://github.com/anthropics/claude-plugins-official/issues/7459): `security-guidance` hooks hold the whole untracked file list | Over 3 GB per run; overlapping sessions can push the machine into swap. Reported on version 2.0.27, Linux, Python 3.14 | Open PR [#7460](https://github.com/anthropics/claude-plugins-official/pull/7460) |
| **Medium** | [#7462](https://github.com/anthropics/claude-plugins-official/issues/7462): `claude-security` polls every 30s | About 120 idle wake-ups per one-hour scan, using tokens and filling the transcript | Partial: open PR [#7463](https://github.com/anthropics/claude-plugins-official/pull/7463) |
| **Medium** | [#7461](https://github.com/anthropics/claude-plugins-official/issues/7461): agentic review repeats earlier findings | After a second amend, a full review repeats a finding on an untouched line | No fix PR in this data |

PR #7463 raises the wait from 30s to 110s. If each wait runs its full length, that is about 33 wake-ups per hour instead of 120. It reduces the polling but, being only "part of" #7462, does not fully resolve it.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests appear in this data. The likely near-term changes are the fixes already under review:
- **Most likely next:** the memory fix ([#7460](https://github.com/anthropics/claude-plugins-official/pull/7460)) and the longer scan waits ([#7463](https://github.com/anthropics/claude-plugins-official/pull/7463)). This is a prediction; there is no maintainer signal or release schedule in the data.
- **Possible follow-ups:** waiting on completion notifications in interactive scans ([#7462](https://github.com/anthropics/claude-plugins-official/issues/7462)), and passing prior findings into the agentic review ([#7461](https://github.com/anthropics/claude-plugins-official/issues/7461)).

## 7. User Feedback Summary
- **Pain points:** high memory use in very large working trees, token and transcript waste during long scans, and repeated review findings.
- **Use cases:** running several concurrent sessions, scanning whole codebases interactively, and iterating on commits with repeated amends.
- **Satisfaction:** the data contains no clear positive or negative sentiment. The reports are specific and technical, and two reporters also submitted PRs.

## 8. Backlog Watch
This data covers only items updated in the last 24 hours, so it cannot show which older items are neglected. Among current items, these are the ones to watch:
- [#7461](https://github.com/anthropics/claude-plugins-official/issues/7461): no comments and no linked fix.
- [#7460](https://github.com/anthropics/claude-plugins-official/pull/7460): addresses the most severe bug and should be reviewed first.
- [#7463](https://github.com/anthropics/claude-plugins-official/pull/7463): awaiting review; the rest of #7462 also needs a plan.
- [#7458](https://github.com/anthropics/claude-plugins-official/pull/7458): a small documentation change awaiting review.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Project Digest: 2026-12-29

## 1. Today's Overview
Pull request activity was high, with 37 PRs updated in the last 24 hours: 16 open and 21 merged or closed. No issues were updated and no releases were published. All but one of the 16 open PRs propose new skill listings; the exception is a dead-link cleanup ([#1879](https://github.com/VoltAgent/claude-code-skills/pull/1879)). Contributor interest looks strong, but the data doesn't show review depth or how many closed PRs were merged.

*Data notes: the PR records point to `VoltAgent/claude-code-skills`, not `VoltAgent/awesome-agent-skills`, so links below follow the records. Only 20 of the 37 PRs were provided.*

## 3. Project Progress
Four of the 21 merged or closed PRs appear in the sample. All were last updated on 12-27, and the data doesn't say whether they were merged or rejected.

| PR | Skill | Category | Purpose |
|---|---|---|---|
| [#1818](https://github.com/VoltAgent/claude-code-skills/pull/1818) | memorax-code | Context Engineering | Saves project decisions and recalls them in later sessions |
| [#1830](https://github.com/VoltAgent/claude-code-skills/pull/1830) | ui-ux-suite | Development and Testing | Finds contrast, focus and layout bugs |
| [#1816](https://github.com/VoltAgent/claude-code-skills/pull/1816) | qrcode-barcode-scanner | Productivity and Collaboration | Reads QR codes and barcodes with a real decoder |
| [#1866](https://github.com/VoltAgent/claude-code-skills/pull/1866) | igotchu | Development and Testing | Runs schema-validated audit checks across 12 domains |

## 4. Community Hot Topics
The PRs can't be ranked by engagement: comment counts are missing (`undefined`), and every listed PR has 0 👍. These themes come from the submissions themselves:

- **Agent infrastructure and operations:**
  - MCP server diagnosis and cost measurement ([#1897](https://github.com/VoltAgent/claude-code-skills/pull/1897))
  - Cloud GPU management ([#1843](https://github.com/VoltAgent/claude-code-skills/pull/1843))
  - Multi-account Claude Code isolation ([#1896](https://github.com/VoltAgent/claude-code-skills/pull/1896))
- **Media generation and creative work:**
  - [#1878](https://github.com/VoltAgent/claude-code-skills/pull/1878) (popnow)
  - [#1871](https://github.com/VoltAgent/claude-code-skills/pull/1871) (SparkRay)
  - [#1892](https://github.com/VoltAgent/claude-code-skills/pull/1892) (skillry)
  - [#1833](https://github.com/VoltAgent/claude-code-skills/pull/1833) (creative-workshop)
- **Domain-specific data and services:**
  - Hong Kong property search ([#1894](https://github.com/VoltAgent/claude-code-skills/pull/1894))
  - Web data ([#1893](https://github.com/VoltAgent/claude-code-skills/pull/1893))
  - Telegram gifts ([#1889](https://github.com/VoltAgent/claude-code-skills/pull/1889))
  - DeFi ([#1861](https://github.com/VoltAgent/claude-code-skills/pull/1861))

The likely underlying need is discoverability: authors want their tools listed where coding-agent users look for them.

## 5. Bugs & Stability
No crashes or regressions were reported.

| Severity | Problem | Fix |
|---|---|---|
| Medium (my assessment) | Six README listings point to repositories that return 404, according to the PR author | [#1879](https://github.com/VoltAgent/claude-code-skills/pull/1879), open |

## 6. Feature Requests & Roadmap Signals
No feature requests appear in this data, and there is no basis for predicting a next release. Submissions suggest the list will keep growing in Specialized Domains and Development and Testing. A recurring automated link check would be a sensible addition, given [#1879](https://github.com/VoltAgent/claude-code-skills/pull/1879) (my suggestion, not a user request).

## 7. User Feedback Summary
There is no direct user feedback on satisfaction. The pain points below are as described by skill authors:

- MCP servers that fail to connect, and unclear context costs ([#1897](https://github.com/VoltAgent/claude-code-skills/pull/1897))
- Project decisions lost between coding sessions ([#1818](https://github.com/VoltAgent/claude-code-skills/pull/1818))
- UI bugs reaching review unmeasured ([#1830](https://github.com/VoltAgent/claude-code-skills/pull/1830))
- Agents guessing barcode values instead of decoding them ([#1816](https://github.com/VoltAgent/claude-code-skills/pull/1816))

## 8. Backlog Watch
Nothing shown is long-stale; the oldest open PRs are under a week old. These deserve attention:

- **Dead links:** [#1879](https://github.com/VoltAgent/claude-code-skills/pull/1879) is a cleanup that directly improves list quality.
- **Oldest open submissions:** [#1833](https://github.com/VoltAgent/claude-code-skills/pull/1833) and [#1843](https://github.com/VoltAgent/claude-code-skills/pull/1843), both created 12-23.
- **Closer security review:**
  - [#1861](https://github.com/VoltAgent/claude-code-skills/pull/1861) involves trading with local transaction signing.
  - [#1896](https://github.com/VoltAgent/claude-code-skills/pull/1896) handles multiple accounts and proxy controls.
- **Unverified adoption:** [#1892](https://github.com/VoltAgent/claude-code-skills/pull/1892) states that independent real-world usage has not been verified.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*