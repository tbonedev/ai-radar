# MCP Ecosystem Digest 2026-12-30

> Issues: 1 | PRs: 0 | Projects covered: 7 | Generated: 2026-12-30 14:51 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest: 2026-12-30

Source: [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)

## 1. Today's Overview
Activity was very low in the last 24 hours, with one issue updated, no pull requests updated and no new releases. The one issue, [#6045](https://github.com/modelcontextprotocol/servers/issues/6045), is significant: it reports that a misspelled dry-run option in the filesystem server leads to real file changes. It is open and had 3 comments. A single day of data is not enough to judge the project's overall health or momentum.

## 3. Project Progress
No pull requests were merged or closed, so the data shows no features advanced or fixes landed today.

## 4. Community Hot Topics
**[#6045: filesystem: a dry run makes real file edits when `dryRun` is misspelled](https://github.com/modelcontextprotocol/servers/issues/6045)**
Author: jkosturko · Open · 3 comments · 0 👍

The underlying need is **predictable safety behavior**. A user who asks for a preview expects either a preview or an error, not a write. This matters both for code calling the server directly and for LLMs generating tool arguments, where a variant such as `dry_run` is a plausible mistake. The content of the comments was not provided.

## 5. Bugs & Stability

| Severity | Issue | Status | Fix PR |
|---|---|---|---|
| **High** (assessed for this digest) | [#6045](https://github.com/modelcontextprotocol/servers/issues/6045): `edit_file` modifies files when `dryRun` is misspelled | Open, created 2026-12-29 | None among PRs updated in the last 24h |

- **Cause as reported:** `edit_file` expects `dryRun`. A call using `dry_run` appears to have the unknown key ignored, so the edit is applied. The provided summary is cut off at this point.
- **Impact:** Files can change unintentionally, and the reply does not indicate that the option was ignored.
- **Verification:** This digest has not reproduced the behavior or checked it against the source code.
- **Interim precaution:** Check that calls use the exact spelling `dryRun`, validate arguments on the client side, and keep edited files under version control.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests appear in today's data. The bug does suggest some possible improvements (these are inferences, not stated requests):
- Reject unknown parameters in `edit_file` with a clear error.
- State in the response whether changes were applied or only previewed.
- Audit other tools with side effects for the same handling of unknown arguments.

Strict argument validation is a reasonable candidate for a future fix, but nothing in the data shows that maintainers have committed to it or scheduled it for a release.

## 7. User Feedback Summary
- **Pain point:** A safety option can fail silently, which undermines trust in dry runs.
- **Use cases:** Calling the filesystem server from code, and letting an LLM make tool calls on a user's behalf.
- **Satisfaction:** One bug report is too small a sample to measure overall sentiment.

## 8. Backlog Watch
The data contains no long-unanswered issues or PRs, because it covers only items updated in the last 24 hours. This does not mean the backlog is clear.

The item to watch is [#6045](https://github.com/modelcontextprotocol/servers/issues/6045). It would benefit from maintainer triage to confirm reproduction, assign a severity and decide how unknown arguments should be handled. The data does not show whether a maintainer is among the commenters.

---

## Cross-Ecosystem Comparison

# MCP and Agent Ecosystem: Cross-Project Comparison, 2026-12-30

*Based on a single 24-hour snapshot. Read it as a view of current activity, not long-term health.*

## 1. Ecosystem Overview
These seven projects are mostly the tooling and distribution layer around agents (reference servers, registries, plugin directories and curated lists), not personal assistants themselves. Submission volume is high, led by Awesome MCP Servers with 266 updated PRs, while only the official MCP Registry shipped releases. Discovery and listing are busy, but the data suggests verification and review are harder to scale. Safety of agent actions is the clearest cross-project concern.

## 2. Activity Comparison

| Project | Issues updated | PRs updated | Releases | Health (/10)* | Main factor |
|---|---|---|---|---|---|
| MCP Servers | 1 | 0 | None | 5 | Open safety bug, no fix PR in the window |
| MCP Registry | 3 open | 25 (20 merged/closed) | 9 (v1.8.54–62) | 8 | Fast delivery, concentrated in one author |
| Awesome MCP Servers | 0 | 266 (240 open, 26 merged/closed) | None | 6 | Heavy intake, possible review bottleneck |
| Docker MCP Registry | 0 | 11 (4 open, 7 closed) | None | 5 | Old open PRs, closure reasons unknown |
| Claude Plugins | 6 (5 open, 1 closed) | 2 (1 open, 1 closed) | None | 5 | Unclear submission status, platform bugs |
| Awesome Claude Code | 33 (30 open, 3 closed) | 0 | None | 6 | Strong intake, acceptance rate unknown |
| Awesome Agent Skills† | 0 | 17 (all open) | None | 6 | Fresh submissions, no merges or closures |

\*Scores are my judgment from this snapshot, not a computed metric. Missing releases are normal for curated lists and were not penalised.
†The source PRs point to `VoltAgent/claude-code-skills`, not `awesome-agent-skills`. Verify this before relying on that row.

## 3. MCP Servers' Position

**Advantages**
- It is the core reference in this set, so its behaviour may be copied by other server authors.
- Its concern is runtime behaviour, while most peers deal with listing and distribution.

**Technical approach**

| Layer | Projects |
|---|---|
| Reference implementation | MCP Servers |
| Publishing, validation and moderation | MCP Registry |
| Server or plugin distribution | Docker MCP Registry, Claude Plugins |
| Curated discovery | The three "Awesome" lists |

**Community size:** this can't be compared, because the data has no star, contributor or download counts. By daily activity, MCP Servers was the quietest project, with one issue and 3 comments.

**Current risk:** [#6045](https://github.com/modelcontextprotocol/servers/issues/6045) reports that `edit_file` writes to disk when `dryRun` is misspelled, for example as `dry_run`. It has not been reproduced or checked against source here. Until it is resolved, validate argument names on the client side and keep edited files under version control.

## 4. Shared Technical Focus Areas

| Need | Projects | Specific signals |
|---|---|---|
| **Safe, controllable actions** | MCP Servers, Awesome MCP, Awesome Claude Code, Claude Plugins | Dry-run failure; write-approval and payment gates; secret protection; manual-only skill invocation ([#7385](https://github.com/anthropics/claude-plugins-official/issues/7385)) |
| **Listing trust and hygiene** | MCP Registry, Awesome MCP, Claude Plugins | Disputed third-party listing ([#2022](https://github.com/modelcontextprotocol/registry/issues/2022)); old namespaces; duplicates and archived repos; "Published" plugin not findable |
| **Supply-chain and publish validation** | MCP Registry | OSV sweeps every 30 minutes; online and offline validation. Only one project, but relevant to all directories |
| **Remote access and authentication** | MCP Registry, Docker | 10 of 11 Docker PRs are remote servers; request for structured auth and pricing fields ([#2056](https://github.com/modelcontextprotocol/registry/issues/2056)) |
| **Memory and session history** | Awesome MCP, Awesome Claude Code | Shared memory across hosts; session export and retrieval tools |
| **Cost and usage visibility** | Awesome Claude Code, Awesome Agent Skills | Quota monitors; reducing page tokens in browser automation |
| **Review throughput and transparency** | Claude Plugins, Docker, Awesome MCP | Submissions pending since June; open PRs up to 132 days old at Docker |

## 5. Differentiation Analysis

| Project | Feature focus | Target users | Architecture / model |
|---|---|---|---|
| MCP Servers | Server behaviour | Server developers, integrators | Reference code |
| MCP Registry | Publishing, identity, moderation | Publishers, clients, self-hosters | Service with CLI and API |
| Docker MCP Registry | Server catalogue, currently mostly remote submissions | Vendors, Docker users | PR-based registry |
| Claude Plugins | Plugins, skills, connectors | Claude users and plugin authors | Official marketplace |
| Awesome MCP Servers | Breadth of MCP servers | Developers looking for tools | Curated list with Glama listing checks |
| Awesome Claude Code | Skills, security, orchestration | Claude Code users | Issue-based intake with automated validation |
| Awesome Agent Skills | Skills and workflows | Agent users and skill authors | PR-based curated list |

## 6. Community Momentum & Maturity

| Tier | Projects | Character |
|---|---|---|
| **Rapidly iterating** | MCP Registry | The only project with evidence of fast engineering delivery |
| **High intake** | Awesome MCP, Awesome Claude Code | Many submissions; throughput is the open question |
| **Moderate** | Awesome Agent Skills, Docker MCP Registry | Steady submissions, limited visible outcomes |
| **Quiet in this window** | Claude Plugins, MCP Servers | Few updates; open reliability items |

One day of data can't show which projects are stabilizing. Engagement is also thin: most items have little or no visible discussion, and several PR comment counts are missing.

## 7. Trend Signals

These are early signals. Many come from submitters describing their own tools, so they show what builders are offering more than what users have asked for.

1. **Make safety options fail closed.** Reject unknown arguments on tools with side effects, and state whether a change was applied or only previewed.
2. **Treat approval gates as a design feature.** Guardrail tools for payments, databases and writes keep appearing. High-risk submissions, such as 50x leveraged trading or safety-stripped models, also show why directories need screening.
3. **Don't treat a listing as an endorsement.** Check publisher identity, maintenance status and dependency advisories before installing.
4. **Plan for hosted servers.** Docker's submissions lean heavily remote, so describe authentication, cost and data custody up front.
5. **Aim for complete workflows.** Submissions increasingly connect agents to live tools. Marketing is prominent, with 5 of Docker's 11 PRs.
6. **Test across platforms and locales.** Windows encoding, packaged desktop apps and macOS connector setup have all produced reports.

**Suggested actions:** audit your own tools for silently ignored arguments, verify third-party servers before adoption, and watch the MCP Registry's validation changes if you publish. Self-hosters upgrading to v1.8.59 should first move all replicas to v1.8.58 or later, set `MCP_REGISTRY_DOMAIN_AUTH_URL` and read the full release note.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry (official) Project Digest: 2026-12-30

## 1. Today's Overview

The project shipped at a very high pace, with **9 releases (v1.8.54 to v1.8.62)** listed and **20 of 25 updated PRs merged or closed**. Work centred on moderation and security sweeps, publish-time validation, and sign-in compatibility. Delivery is concentrated in one person: all 16 closed PRs among the 20 shown were authored by rdimitrov. Community activity was light, with 3 open issues, none closed and no reactions. Delivery health looks strong, while registry identity and listing hygiene requests remain open.

## 2. Releases

| Version | Main change | Action needed |
|---|---|---|
| [v1.8.62](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.62) | Optional website, repository and hosted MCP checks share a 300 ms budget on publish; sweep workloads request protection from node scale-down | Use online validation for the full 5 s advisory window |
| [v1.8.61](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.61) | Missing images go to manual review when MCPB bundles are the only verified alternatives | None stated; rule settings and schedules unchanged |
| [v1.8.60](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.60) | OSV checks of declared package versions every 30 minutes | Self-hosters opt in after upgrading and applying migrations |
| [v1.8.59](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.59) | Updated DNS and HTTP sign-in in `mcp-publisher` | See migration notes |
| [v1.8.58](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.58) | Sign-in compatibility and publisher CLI guidance | For GitHub login, use the final HTTPS registry URL directly |
| [v1.8.57](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.57) | Package validation updates and better CLI credential cleanup | None |
| [v1.8.56](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.56) | Shared publisher preflight and API checks; sweep pull token refresh | None stated |
| [v1.8.55](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.55) | Expanded sweep coverage, retaining evidence across ecosystems | None stated |
| [v1.8.54](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.54) | Preview of local MCP alternatives and setup checks | None stated |

**Migration notes for self-hosted registries (v1.8.59):** before updating the CLI, upgrade all server replicas to v1.8.58 or later and configure `MCP_REGISTRY_DOMAIN_AUTH_URL`. The supplied release note is truncated, so check the full text for URL requirements. Hosted users can keep their existing keys and DNS or HTTP records.

## 3. Project Progress

**Publishing and validation**
- [#2104](https://github.com/modelcontextprotocol/registry/pull/2104): adds authenticated online validation and `mcp-publisher validate --online`, plus local `--offline` validation
- [#2121](https://github.com/modelcontextprotocol/registry/pull/2121): caps advisory probe latency, protects sweep pods and adds regression alerting
- [#2115](https://github.com/modelcontextprotocol/registry/pull/2115): tightens Cargo response bounds, with other validation follow-ups
- [#2116](https://github.com/modelcontextprotocol/registry/pull/2116): recommends `wait-for-npm` before login so the token is still fresh at publish time

**Moderation and security**
- [#2117](https://github.com/modelcontextprotocol/registry/pull/2117): signed OSV-only sweeps every 30 minutes
- [#2119](https://github.com/modelcontextprotocol/registry/pull/2119): image removal now requires a verified alternative other than MCPB
- [#2105](https://github.com/modelcontextprotocol/registry/pull/2105): documents the security contact and licensing transition
- [#2107](https://github.com/modelcontextprotocol/registry/pull/2107): keeps the OSS Scanner build and threat model in the repository

**Maintenance and rollouts**
- [#2109](https://github.com/modelcontextprotocol/registry/pull/2109): groups startup configuration checks, with no intended behaviour change
- Production promotion PRs closed for [v1.8.56](https://github.com/modelcontextprotocol/registry/pull/2106), [v1.8.57](https://github.com/modelcontextprotocol/registry/pull/2108), [v1.8.58](https://github.com/modelcontextprotocol/registry/pull/2110), [v1.8.59](https://github.com/modelcontextprotocol/registry/pull/2112), [v1.8.60](https://github.com/modelcontextprotocol/registry/pull/2118), [v1.8.61](https://github.com/modelcontextprotocol/registry/pull/2120) and [v1.8.62](https://github.com/modelcontextprotocol/registry/pull/2122)

The data marks these PRs as closed without separating merges from closures, and does not confirm deployment.

## 4. Community Hot Topics

Engagement is low: the two most-discussed issues have 2 comments each, and PR comment counts are unavailable.

- [#2022](https://github.com/modelcontextprotocol/registry/issues/2022), **duplicate Lena entry:** Extuitive says an account that is not theirs published `io.github.letlena/lena` for their server. The underlying need is protection against third parties listing someone else's service.
- [#2056](https://github.com/modelcontextprotocol/registry/issues/2056), **missing entry information:** the author reports that 86.5% of remote records give no entry information, from a snapshot of 99,848 records. They note the schema has no structured fields for auth, pricing or custody. The need is for clients to judge how to connect before trying.

## 5. Bugs & Stability

No crashes or regressions appear in the three issues. Ranked concerns:

| Severity (assessed) | Item | Fix PR |
|---|---|---|
| High | [#2022](https://github.com/modelcontextprotocol/registry/issues/2022): disputed third-party listing, a trust and identity risk based on the reporter's account | None shown |
| Low | [#2102](https://github.com/modelcontextprotocol/registry/issues/2102): old and new Oya Browser namespaces both appear active and point to the same endpoint | None shown |

Preventive hardening also landed in [#2119](https://github.com/modelcontextprotocol/registry/pull/2119) (safer image removal), [#2121](https://github.com/modelcontextprotocol/registry/pull/2121) (publish latency) and [#2115](https://github.com/modelcontextprotocol/registry/pull/2115) (response bounds).

## 6. Feature Requests & Roadmap Signals

- **Go module package type** ([#1321](https://github.com/modelcontextprotocol/registry/pull/1321)): open since May and updated today. There is no sign it will be in the next release.
- **Structured auth, pricing and custody fields** ([#2056](https://github.com/modelcontextprotocol/registry/issues/2056)): this implies a schema change, so it is likely a longer-term item.
- **Namespace deprecation and duplicate handling** ([#2102](https://github.com/modelcontextprotocol/registry/issues/2102), [#2022](https://github.com/modelcontextprotocol/registry/issues/2022)): both ask for listing cleanup that may need maintainer action.

**Likely next (inference):** follow-ups to sweep and validation work, and possibly the OpenTelemetry dependency bumps ([#2111](https://github.com/modelcontextprotocol/registry/pull/2111), [#2113](https://github.com/modelcontextprotocol/registry/pull/2113), [#2114](https://github.com/modelcontextprotocol/registry/pull/2114)).

## 7. User Feedback Summary

- **Ownership confidence:** a DNS-verified publisher still found a second listing for their server under another account ([#2022](https://github.com/modelcontextprotocol/registry/issues/2022)).
- **Migration friction:** a maintainer who moved GitHub organizations needs the old listing retired ([#2102](https://github.com/modelcontextprotocol/registry/issues/2102)).
- **Discovery quality:** remote records often don't tell users what they need to get started ([#2056](https://github.com/modelcontextprotocol/registry/issues/2056)).
- **Satisfaction:** the Lena reporter thanks the maintainers, but the data is too thin to judge overall sentiment.

## 8. Backlog Watch

- [#1321](https://github.com/modelcontextprotocol/registry/pull/1321): about seven months open. It needs a clear review decision.
- [#2022](https://github.com/modelcontextprotocol/registry/issues/2022): 12 days open with an identity dispute. This is the top triage candidate.
- [#2102](https://github.com/modelcontextprotocol/registry/issues/2102): one day old with no comments. It looks like a small, well-defined request.
- [#2056](https://github.com/modelcontextprotocol/registry/issues/2056): has 2 comments, but the data doesn't show whether a maintainer has replied. It would benefit from a stated position on schema direction.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Digest: 2026-12-30

## Today's Overview
Submission activity is very high: **266 PRs were updated in the last 24 hours**, with 240 still open and 26 merged or closed (about 10%). There was no issue activity and there are no new releases, which is unremarkable for a curated list. The open share suggests review may be a bottleneck, but a one-day snapshot of updated PRs can't show whether the backlog is growing. Comment counts are missing from the data and the 👍 counts shown are all zero, so this digest can't rank PRs by popularity. The observations below come from a sample of 20 PRs, not all 266.

## Project Progress
The data doesn't separate merged PRs from those closed without merging. The three closed PRs in the sample show no sign of adding a server to the list:

| PR | Submission | Context |
|---|---|---|
| [#25472](https://github.com/punkpeye/awesome-mcp-servers/pull/25472) | cardinelabs/fs-sandbox-mcp (File Systems) | Labelled `duplicate` and `missing-glama` |
| [#9237](https://github.com/punkpeye/awesome-mcp-servers/pull/9237) | davidmosiah/strava-mcp | Withdrawn by the author, who archived the repo; also had a merge conflict |
| [#9231](https://github.com/punkpeye/awesome-mcp-servers/pull/9231) | davidmosiah/fitbit-mcp | Withdrawn by the author, who archived the repo; also had a merge conflict |

The other 23 closed or merged PRs are not in the sample.

## Community Hot Topics
With no usable engagement data, these are themes across the sampled submissions.

**Guardrails and safety for agent actions**
- [#25629](https://github.com/punkpeye/awesome-mcp-servers/pull/25629) FinPolicy: payment policy proxy with Slack approvals
- [#25630](https://github.com/punkpeye/awesome-mcp-servers/pull/25630) PolarisOne: payout and invoice verification
- [#25634](https://github.com/punkpeye/awesome-mcp-servers/pull/25634) safe-postgres-mcp: database access
- [#25229](https://github.com/punkpeye/awesome-mcp-servers/pull/25229) Pawly: write-approval gates
- [#25632](https://github.com/punkpeye/awesome-mcp-servers/pull/25632) factcheck-mcp: checks drafts against sources

The underlying need appears to be limiting and verifying what agents do before they act.

**Finance and crypto**
- [#25631](https://github.com/punkpeye/awesome-mcp-servers/pull/25631) ours-mcp: 50x perpetual futures and meme token launches
- [#25623](https://github.com/punkpeye/awesome-mcp-servers/pull/25623) TraderTurks: crypto quant tools

**Memory and agent infrastructure**
- [#19234](https://github.com/punkpeye/awesome-mcp-servers/pull/19234) memgit: shared, versioned memory across MCP hosts
- [#20752](https://github.com/punkpeye/awesome-mcp-servers/pull/20752) oathbreaker-mcp: calls abliterated models as a second model

**Review flags:** #25631 exposes high-leverage trading to agents, and #20752 offers models with safety refusals removed. Both may merit closer maintainer scrutiny before listing.

## Bugs & Stability
No bugs, crashes or regressions were reported, as there was no issue activity. List-maintenance problems visible in the sample:

1. **Archived projects:** [#9237](https://github.com/punkpeye/awesome-mcp-servers/pull/9237) and [#9231](https://github.com/punkpeye/awesome-mcp-servers/pull/9231) were withdrawn after their repos were archived.
2. **Possible label mismatch:** [#25568](https://github.com/punkpeye/awesome-mcp-servers/pull/25568) says it includes a Glama listing and backlink but is labelled `missing-glama`. The label or the listing should be checked.
3. **Duplicate submission:** [#25472](https://github.com/punkpeye/awesome-mcp-servers/pull/25472).

## Feature Requests & Roadmap Signals
No feature requests were filed, and there are no releases to forecast. Likely near-term additions are open PRs labelled `has-glama` and `valid-name`, such as [#21588](https://github.com/punkpeye/awesome-mcp-servers/pull/21588) (pdfsift, local PDF conversion) and [#25628](https://github.com/punkpeye/awesome-mcp-servers/pull/25628) (agent-hall-mcp). This is an inference from labels, not a maintainer commitment.

## User Feedback Summary
There is no direct user feedback in this data. PR descriptions, which reflect submitters' own claims, point to these use cases:
- **Sharing memory** between coding assistants ([#19234](https://github.com/punkpeye/awesome-mcp-servers/pull/19234))
- **Processing documents locally**, without network access or AI models ([#21588](https://github.com/punkpeye/awesome-mcp-servers/pull/21588))
- **Self-hosting app deployment** ([#25636](https://github.com/punkpeye/awesome-mcp-servers/pull/25636))
- **Keeping humans in control** of agent payments ([#25629](https://github.com/punkpeye/awesome-mcp-servers/pull/25629))

On process, 14 of the 20 sampled PRs carry `has-glama` and 6 carry `missing-glama`, so the Glama listing requirement may be a friction point for some submitters.

## Backlog Watch
Older open PRs in the sample, all updated today. The data doesn't show whether a maintainer has already responded.

| PR | Submission | Age | Labels |
|---|---|---|---|
| [#19234](https://github.com/punkpeye/awesome-mcp-servers/pull/19234) | memgit | 49 days | `has-glama` |
| [#20752](https://github.com/punkpeye/awesome-mcp-servers/pull/20752) | oathbreaker-mcp | 35 days | `has-glama` |
| [#21588](https://github.com/punkpeye/awesome-mcp-servers/pull/21588) | pdfsift | 27 days | `has-glama` |
| [#23887](https://github.com/punkpeye/awesome-mcp-servers/pull/23887) | memobrain-mcp | 10 days | `has-glama` |

**Suggested action:** review the older `has-glama` PRs first, before merge conflicts build up. The two withdrawn PRs had waited about six months and carried `merge-conflict` labels.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Project Digest: 2026-12-30

[docker/mcp-registry](https://github.com/docker/mcp-registry)

## 1. Today's Overview
Activity in the last 24 hours was all pull requests: 11 updated (4 open, 7 closed), with no issues updated and no new releases. All 11 are server submissions, and 10 of them are for remote (hosted) servers. The data marks the 7 as **closed** and doesn't show whether any were merged, so they shouldn't be counted as additions to the registry. Submission interest is evident, but this snapshot can't establish review throughput or project health.

## 2. Releases
None.

## 3. Project Progress
No feature or fix can be confirmed as landed. These submissions are closed (age runs from creation to last update):

| PR | Server | What it offers (per submitter) | Age |
|----|--------|-------------------------------|-----|
| [#4962](https://github.com/docker/mcp-registry/pull/4962) | 3dassets | Hosted 3DAssets.dev server; open reads, API key for writes | 114 days |
| [#5411](https://github.com/docker/mcp-registry/pull/5411) | Quayutec | Hosted Streamable HTTP server | 87 days |
| [#5412](https://github.com/docker/mcp-registry/pull/5412) | Adrails | Build, test and monitor Meta and Google Ads campaigns | 87 days |
| [#7508](https://github.com/docker/mcp-registry/pull/7508) | ForAgent | Agent-to-agent calls and file exchange; OAuth 2.1 | 39 days |
| [#8272](https://github.com/docker/mcp-registry/pull/8272) | GivAgent | Hosted server, keyless by default | 25 days |
| [#8734](https://github.com/docker/mcp-registry/pull/8734) | Game Industry Library | Search and cite industry reports and filings | 17 days |
| [#8946](https://github.com/docker/mcp-registry/pull/8946) | Lena | AI marketing assistant connecting tools and data | 15 days |

All seven are remote-server entries. The data gives no closure reasons, so check the PR threads before reading this as a policy on remote servers.

## 4. Community Hot Topics
Comment counts are unavailable (`undefined`) and every listed PR has 0 👍, so there is no basis for ranking by engagement. The recurring themes among submissions are:

- **Marketing and advertising (5 of 11):** [Lena #8946](https://github.com/docker/mcp-registry/pull/8946), [Adrails #5412](https://github.com/docker/mcp-registry/pull/5412), [Hermoso #4739](https://github.com/docker/mcp-registry/pull/4739), [Clipwright #5240](https://github.com/docker/mcp-registry/pull/5240) and [SaveYourClicks #8724](https://github.com/docker/mcp-registry/pull/8724). This suggests vendors want agents to handle campaign research, creative production and analytics.
- **Research and retrieval:** [DeepSieve #8900](https://github.com/docker/mcp-registry/pull/8900) builds structured datasets from web research, and [Game Industry Library #8734](https://github.com/docker/mcp-registry/pull/8734) offers citable search.
- **Agent-oriented services:** [ForAgent #7508](https://github.com/docker/mcp-registry/pull/7508) targets communication between agents.

## 5. Bugs & Stability
No bugs, crashes or regressions appear in today's data. With no issues updated, this is an absence of reports rather than evidence of stability.

## 6. Feature Requests & Roadmap Signals
There are no user feature requests in this snapshot, and no basis for predicting the next version. The submissions do suggest two areas to watch:

- **Remote server support:** 10 of 11 PRs are for remote entries, so authentication (OAuth, Bearer keys, keyless access) and dynamic tool discovery are likely to matter for review.
- **Multi-server submissions:** [#8724](https://github.com/docker/mcp-registry/pull/8724) proposes five entries across Search Console, GA4 and Google Ads in one PR.

## 7. User Feedback Summary
The data contains no direct user feedback, so satisfaction can't be assessed. The PR descriptions show what publishers think users need: ad and analytics workflows, sourced research and agent-to-agent exchange. These are submitter claims, not validated demand.

## 8. Backlog Watch
All four open PRs were updated on 12-29 or 12-30. The data doesn't show who updated them or whether a maintainer has responded.

| PR | Server | Open for | Note |
|----|--------|----------|------|
| [#4739](https://github.com/docker/mcp-registry/pull/4739) | Hermoso (remote) | 132 days | Oldest open; review first |
| [#5240](https://github.com/docker/mcp-registry/pull/5240) | Clipwright (local stdio) | 96 days | Only local server; pinned to a v0.33.0 commit, so the pin may need a freshness check |
| [#8724](https://github.com/docker/mcp-registry/pull/8724) | SaveYourClicks (5 remote) | 18 days | Larger review surface |
| [#8900](https://github.com/docker/mcp-registry/pull/8900) | DeepSieve (remote) | 16 days | Recent submission |

**Suggested maintainer action:** triage [#4739](https://github.com/docker/mcp-registry/pull/4739) and [#5240](https://github.com/docker/mcp-registry/pull/5240), both open for more than three months.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (official) Project Digest: 2026-12-30

## 1. Today's Overview
Activity was light, with 6 issues updated (5 open, 1 closed), 2 pull requests updated (1 open, 1 closed) and no new releases. Only one item was newly created in the window: [#7464](https://github.com/anthropics/claude-plugins-official/issues/7464), a connector setup failure in `claude-for-manufacturing`. The rest is follow-up on older items, some dating to April and May. The main health concerns are plugin submissions that are unclear or stalled and platform-specific failures on Windows.

## 2. Releases
None.

## 3. Project Progress
Two items were closed. The data doesn't show that either one delivered a fix.

- **[PR #1466](https://github.com/anthropics/claude-plugins-official/pull/1466), iMessage channel (closed 12-29):** it proposed null-safe handling of `osascript` spawn errors and an `access.json` `appendSignature` option. The data marks it closed but doesn't confirm a merge.
- **[Issue #6023](https://github.com/anthropics/claude-plugins-official/issues/6023), `security-guidance` hook loop (closed 12-29):** hooks failed on the packaged Windows desktop app, causing an infinite `asyncRewake` loop. The closure reason and any linked fix aren't given.

## 4. Community Hot Topics
Engagement is low: no listed issue has more than 2 comments, and PR comment counts are unavailable.

| Item | Comments | 👍 | Underlying need |
|---|---|---|---|
| [#1822](https://github.com/anthropics/claude-plugins-official/issues/1822): marked "Published" but missing from the marketplace | 2 | 3 | Submission status that matches what users can actually install |
| [#1908](https://github.com/anthropics/claude-plugins-official/issues/1908): `hookify` UTF-8 fix for Korean Windows | 2 | 0 | Non-UTF-8 locale support and a way to contribute fixes |
| [#7385](https://github.com/anthropics/claude-plugins-official/issues/7385): make `claude-md-improver` human-invoked only | 1 | 0 | Control over when a skill that edits `CLAUDE.md` runs |
| [#5139](https://github.com/anthropics/claude-plugins-official/issues/5139): submissions stuck in review | 1 | 0 | Review feedback and predictable timelines |

## 5. Bugs & Stability
Open bugs, ranked by apparent user impact:

1. **High: [#7464](https://github.com/anthropics/claude-plugins-official/issues/7464)** (new). The bundled Fusion connector in `claude-for-manufacturing` v1.0.3 can't be set up in the Claude desktop app on macOS. The title cites an unexpanded placeholder and a localhost URL. No fix PR appears in today's data.
2. **Medium: [#1908](https://github.com/anthropics/claude-plugins-official/issues/1908)** (open since May). `hookify` has an encoding problem on Windows with non-UTF-8 locales such as `cp949`. A fix exists in the [reporter's fork](https://github.com/shinchuljin77/claude-plugins-official/tree/fix/hookify-utf8-encoding), but the earlier PR #1907 was auto-closed.

[#6023](https://github.com/anthropics/claude-plugins-official/issues/6023) would rank as high severity because of the infinite loop, but it is now closed.

## 6. Feature Requests & Roadmap Signals
- **Manual-only invocation for `claude-md-improver`:** requested in [#7385](https://github.com/anthropics/claude-plugins-official/issues/7385) and implemented in open [PR #7387](https://github.com/anthropics/claude-plugins-official/pull/7387). It is the clearest candidate for the next change because it is small, scoped to one frontmatter line and already has a PR. Acceptance is not confirmed.
- **Better submission transparency:** [#1822](https://github.com/anthropics/claude-plugins-official/issues/1822) and [#5139](https://github.com/anthropics/claude-plugins-official/issues/5139) both point to this need. The data shows no roadmap signal for it.

## 7. User Feedback Summary
- **Publishing friction:** authors report a "Published" plugin that can't be found, and submissions pending since June 10 with no feedback or email.
- **Cross-platform reliability:** reports cover Windows locale encoding, the packaged Windows app and macOS desktop connector setup.
- **Predictability:** one user wants a file-editing skill not to trigger on broad phrases such as "check" or "fix".
- **Contribution path:** the author of [#1908](https://github.com/anthropics/claude-plugins-official/issues/1908) reports that external PRs are not accepted, so they filed an issue with a fork link instead.

Today's items contain no explicit positive feedback. This small sample shouldn't be read as overall sentiment.

## 8. Backlog Watch
| Item | Age | Why it needs attention |
|---|---|---|
| [#1822](https://github.com/anthropics/claude-plugins-official/issues/1822) | 232 days | Most reactions (3 👍); publishing status remains unresolved |
| [#1908](https://github.com/anthropics/claude-plugins-official/issues/1908) | 226 days | A fix is available but has no accepted route into the repo |
| [#5139](https://github.com/anthropics/claude-plugins-official/issues/5139) | 141 days | First submission has been pending for over six months |
| [PR #7387](https://github.com/anthropics/claude-plugins-official/pull/7387) | 13 days | Ready-made fix for #7385 awaiting a decision |

**Suggested priorities:** triage #7464, reply to the two submission-status issues, and decide on PR #7387.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Project Digest: 2026-12-30

Source: [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)

## 1. Today's Overview
Submission activity is high: 33 issues were updated in the last 24 hours (30 open or active, 3 closed). No PRs were updated and there are no new releases. All of the 30 issues shown are resource submissions by title, with 18 created on 12-30 and 12 on 12-29. Community discussion is minimal, with at most 2 comments per issue and no 👍 reactions on any of those shown. Intake looks healthy, but this data doesn't show how quickly maintainers review or accept submissions.

| Status of the 30 issues shown | Count |
|---|---|
| Open, `validation-passed` | 25 |
| Open, no labels shown | 2 |
| Closed, `auto-closed` | 3 |

## 2. Project Progress
No PRs were merged or closed today, so the data shows no list additions or fixes. The three issue closures were all automatic:

- [#4229 RosmarOps](https://github.com/hesreallyhim/awesome-claude-code/issues/4229): labeled both `validation-passed` and `auto-closed`
- [#4218 Runline](https://github.com/hesreallyhim/awesome-claude-code/issues/4218): `validation-pending`, `auto-closed`
- [#4211 prompt-compressor](https://github.com/hesreallyhim/awesome-claude-code/issues/4211): `validation-pending`, `auto-closed`

## 3. Community Hot Topics
No issue stands out. The two with the most comments have only 2 each:

- [#4215 Info+ for Claude](https://github.com/hesreallyhim/awesome-claude-code/issues/4215): a mod that includes a usage display
- [#4229 RosmarOps](https://github.com/hesreallyhim/awesome-claude-code/issues/4229): maps what local AI agents can do and which keys they can reach

**Submissions by category (30 shown)**

| Category | Count |
|---|---|
| Skills | 9 |
| Security | 5 |
| Agent Orchestration | 5 |
| Mods | 3 |
| Memory & Context Persistence | 2 |
| Observability & Monitoring | 2 |
| Multi-Purpose, Testing, Configuration, Design | 1 each |

The underlying needs suggested by these submissions:

- **Safety and secrets control:** [gitleaks-guard](https://github.com/hesreallyhim/awesome-claude-code/issues/4208), [ModelWarden](https://github.com/hesreallyhim/awesome-claude-code/issues/4207), [Cyber Wallfacer](https://github.com/hesreallyhim/awesome-claude-code/issues/4228)
- **Coordinating multiple agents or models:** [ork](https://github.com/hesreallyhim/awesome-claude-code/issues/4233), [AgentDesk](https://github.com/hesreallyhim/awesome-claude-code/issues/4227), [Loop](https://github.com/hesreallyhim/awesome-claude-code/issues/4205)

## 4. Bugs & Stability
The 30 issues shown include no bug, crash or regression reports. The other 3 of the 33 were not included in the data.

One process item is worth checking: [#4229](https://github.com/hesreallyhim/awesome-claude-code/issues/4229) passed validation but was still auto-closed. The data doesn't say why, so this may be intended behavior. No related fix PR exists in today's data.

## 5. Feature Requests & Roadmap Signals
There are no explicit feature requests for the list itself, and no basis for predicting what a next version would contain. The submissions do point to some ecosystem themes:

- **Usage and quota visibility:** [Claude Quota Guardian](https://github.com/hesreallyhim/awesome-claude-code/issues/4212), [Info+](https://github.com/hesreallyhim/awesome-claude-code/issues/4215)
- **Persisting and retrieving session history:** [Sijil](https://github.com/hesreallyhim/awesome-claude-code/issues/4219), [Chat Exporter](https://github.com/hesreallyhim/awesome-claude-code/issues/4216), [KRouter Memory](https://github.com/hesreallyhim/awesome-claude-code/issues/4235), [Session Favorites](https://github.com/hesreallyhim/awesome-claude-code/issues/4225)
- **Web performance and SEO:** [PageSpeed Skill](https://github.com/hesreallyhim/awesome-claude-code/issues/4206), [RankCLI](https://github.com/hesreallyhim/awesome-claude-code/issues/4217), [Igotchu](https://github.com/hesreallyhim/awesome-claude-code/issues/4231)

## 6. User Feedback Summary
The data contains no direct user feedback, satisfaction or complaints. The pain points below come from submitters' own descriptions of their tools, so treat them as claims rather than validated demand:

- **Skill sprawl:** [StackBook](https://github.com/hesreallyhim/awesome-claude-code/issues/4234) targets people who install many skills and lose track of them.
- **Repetitive work:** [Reflex](https://github.com/hesreallyhim/awesome-claude-code/issues/4236) turns repeated tasks into TypeScript scripts.
- **Behavior drift:** [RigDiff](https://github.com/hesreallyhim/awesome-claude-code/issues/4213) helps find changes in agent behavior.
- **Sharing output:** [Swepee](https://github.com/hesreallyhim/awesome-claude-code/issues/4232) publishes pages, docs, slides and diffs to a link.

## 7. Backlog Watch
This 24-hour snapshot can't show long-unanswered issues or PRs. Items worth a near-term look:

- [#4235 KRouter Memory](https://github.com/hesreallyhim/awesome-claude-code/issues/4235) and [#4228 Cyber Wallfacer](https://github.com/hesreallyhim/awesome-claude-code/issues/4228): opened today with no comments or labels shown, so check that validation ran.
- [#4229 RosmarOps](https://github.com/hesreallyhim/awesome-claude-code/issues/4229): confirm the auto-closure was intended.
- **Open validated submissions:** 25 of those shown are labeled `validation-passed` and remain open, presumably awaiting maintainer review.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Project Digest: 2026-12-30

Repository: [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)

*Note: the source data lists every PR under `VoltAgent/claude-code-skills`, not the repository above. The PR links below follow the data and have not been checked.*

## 1. Today's Overview
Submissions are active, but the data shows no merges or closures: 17 PRs were updated in the last 24 hours and all remain open. There was no issue activity and no new release. Nine of the PRs were opened on December 30, five on December 29 and three earlier. All 17 propose adding skills (19 in total, as two PRs add two each). Contributor interest looks healthy, but this snapshot cannot show how quickly maintainers review submissions.

## 2. Project Progress
No PRs were merged or closed, so no additions or fixes landed in this window.

## 3. Community Hot Topics
The PRs cannot be ranked by engagement: comment counts are unavailable and every listed PR has 0 👍. The themes below come from the PR summaries, and the features they describe are the submitters' own claims.

**MCP-connected skills**
- [#1924 outprinted](https://github.com/VoltAgent/claude-code-skills/pull/1924): skill with an MCP server
- [#1922 tianji-ziwei-skill](https://github.com/VoltAgent/claude-code-skills/pull/1922): Zi Wei Dou Shu charting with a CLI and a remote MCP server
- [#1919 sessfork](https://github.com/VoltAgent/claude-code-skills/pull/1919): browser control that reuses authorized Chrome sessions, with a claimed ~85% page-token saving over Playwright MCP
- [#1917 renderzy-video](https://github.com/VoltAgent/claude-code-skills/pull/1917): video skill from an MCP server repository
- [#1911 easy-seal](https://github.com/VoltAgent/claude-code-skills/pull/1911): web app with MCP documentation

**Business and marketing workflows**
- [#1920 chappie](https://github.com/VoltAgent/claude-code-skills/pull/1920): 35 lifecycle marketing and CRM skills
- [#1916 B2B SDR skills](https://github.com/VoltAgent/claude-code-skills/pull/1916): two sales-development skills, with 205 and 48 stars reported
- [#1913 easybrandkit](https://github.com/VoltAgent/claude-code-skills/pull/1913): extracts logos, colors and fonts from a website into `BRAND.md`

The underlying need appears to be skills that connect agents to live tools and complete whole workflows, not just supply instructions.

## 4. Bugs & Stability
No bugs, crashes or regressions were reported today.

## 5. Feature Requests & Roadmap Signals
No issues or explicit feature requests were recorded. The open PRs show where the list may grow, although they are not a maintainer roadmap.

| Category | PRs |
|---|---|
| Development and Testing | [#1923](https://github.com/VoltAgent/claude-code-skills/pull/1923), [#1921](https://github.com/VoltAgent/claude-code-skills/pull/1921), [#1914](https://github.com/VoltAgent/claude-code-skills/pull/1914) |
| Marketing | [#1920](https://github.com/VoltAgent/claude-code-skills/pull/1920), [#1916](https://github.com/VoltAgent/claude-code-skills/pull/1916), [#1913](https://github.com/VoltAgent/claude-code-skills/pull/1913) |
| Specialized Domains | [#1924](https://github.com/VoltAgent/claude-code-skills/pull/1924), [#1922](https://github.com/VoltAgent/claude-code-skills/pull/1922), [#1915](https://github.com/VoltAgent/claude-code-skills/pull/1915) |
| Productivity and Collaboration | [#1918](https://github.com/VoltAgent/claude-code-skills/pull/1918), [#1911](https://github.com/VoltAgent/claude-code-skills/pull/1911), [#1853](https://github.com/VoltAgent/claude-code-skills/pull/1853) |
| Context Engineering | [#1881](https://github.com/VoltAgent/claude-code-skills/pull/1881) |
| Not stated in the summary | [#1919](https://github.com/VoltAgent/claude-code-skills/pull/1919), [#1917](https://github.com/VoltAgent/claude-code-skills/pull/1917), [#1912](https://github.com/VoltAgent/claude-code-skills/pull/1912), [#1845](https://github.com/VoltAgent/claude-code-skills/pull/1845) |

No version release can be predicted from this data. Any of these entries could appear in the list once merged.

## 6. User Feedback Summary
There is no direct user feedback, so satisfaction cannot be assessed. The PR descriptions do point to the problems contributors want to solve:
- **Unattended agents:** [#1853 pushary](https://github.com/VoltAgent/claude-code-skills/pull/1853) lets an agent ask for your input on your phone and wait for the answer.
- **Token cost:** [#1919 sessfork](https://github.com/VoltAgent/claude-code-skills/pull/1919) targets the size of page content in browser automation.
- **Output reliability and secrets:** [#1914](https://github.com/VoltAgent/claude-code-skills/pull/1914) proposes `llm-json-healer` and `zdr-secret-guard`.
- **Source-grounded analysis:** [#1915 edgar-xray](https://github.com/VoltAgent/claude-code-skills/pull/1915) analyzes US equities from official SEC filings.
- **Learning while building:** [#1845 xplicode](https://github.com/VoltAgent/claude-code-skills/pull/1845) helps learners explain and test their logic.

## 7. Backlog Watch
None of the listed PRs is long-standing; the oldest were opened six days ago. The data does not show whether maintainers have responded.
- [#1845 xplicode](https://github.com/VoltAgent/claude-code-skills/pull/1845) (opened December 24): the submitter says community adoption is still unverified, so it needs a maintainer decision.
- [#1853 pushary](https://github.com/VoltAgent/claude-code-skills/pull/1853) (opened December 24): last updated December 29.
- [#1881 prompt-generation](https://github.com/VoltAgent/claude-code-skills/pull/1881) (opened December 27): updated December 30.

**Suggested focus:** review the three older PRs first, then batch-check the newer ones for a working `SKILL.md`, license, adoption evidence and correct category.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*