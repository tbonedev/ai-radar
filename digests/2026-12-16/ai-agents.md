# MCP Ecosystem Digest 2026-12-16

> Issues: 1 | PRs: 0 | Projects covered: 7 | Generated: 2026-12-16 02:46 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest — 2026-12-16

## 1. Today's Overview
Activity in the MCP Servers repository (github.com/modelcontextprotocol/servers) was very low over the last 24 hours. One issue was updated, and it is still open. No PRs were updated and no releases were published. The day was quiet and shows no sign of release or merge momentum. The one item is a well-documented performance bug in the filesystem server.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today, so no features or fixes advanced. Issue #5971 has no linked fix PR.

## 4. Community Hot Topics
With a single active item, there is little signal on community priorities.

- **[#5971](https://github.com/modelcontextprotocol/servers/issues/5971)** — `filesystem: read_text_file's head parameter rescans the whole line per 1 KB chunk`. It has 1 comment and 0 👍.
  - **Underlying need:** The filesystem server should handle large files predictably. Users who pass `head` to preview big files expect cost to scale with the bytes read, not with line length multiplied by chunk count.

## 5. Bugs & Stability
| Severity | Issue | Details | Fix PR? |
|---|---|---|---|
| Medium (performance) | [#5971](https://github.com/modelcontextprotocol/servers/issues/5971) | In `@modelcontextprotocol/server-filesystem` 2.4.3, `headFile` (`src/filesystem/lib.ts`, around line 1700) rescans the whole accumulated line for every 1 KB chunk. A 16 MB single-line file takes about 95 s. This points to quadratic behavior. The reporter verified the same code on `main` at `172e0d5`. | None |

- **Impact:** This is not a crash or correctness regression. It is a latency and CPU problem that can make a stdio server unresponsive. That matters most for minified JSON, logs or bundles stored as a single line. It could also be used to stall the server, so there is a mild denial-of-service angle.
- **Likely fix:** Scan only the newly read chunk for newline characters, or keep a running count, instead of rescanning the whole buffer. This is a small, contained change. The fix is plausible, but I'm inferring it from the issue summary and have not checked the source.

## 6. Feature Requests & Roadmap Signals
No feature requests today. A fix for #5971 is a good candidate for a near-term patch release of the filesystem server, because it is narrow and well specified. This is a prediction, not a maintainer commitment.

## 7. User Feedback Summary
- The reporter ran the server through `npx` over stdio, on the Legacy protocol era.
- The issue includes a version, a commit hash, a file location and a concrete measurement, which suggests an engaged, technically capable user.
- The pain point is unexpected slowness on large single-line files when using `head`.
- No satisfaction signals either way, because the sample is one item.

## 8. Backlog Watch
- The data covers only the last 24 hours, so I can't identify long-unanswered items. #5971 is new (created 2026-12-15) and already has one comment, so it is not neglected.
- Maintainers should triage #5971 and, if a contributor picks it up, review it quickly. A fix is simple, and the issue is easy to reproduce.
- A broader review of older open filesystem-server issues and PRs would need data beyond today's window.

**Project health:** Stable but quiet. The data shows no critical regressions or breakages, and the only open item is a performance edge case.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: MCP Ecosystem, 2026-12-16

Source: the supplied community digests, which cover a 24-hour window. Health scores are my own judgments from that data, not project-published metrics. Comment counts were missing for several repos, so engagement comparisons are limited.

## 1. Ecosystem Overview

The MCP ecosystem has moved from building servers to curating, governing and securing them. Four of the six projects are intake and curation layers: the Awesome MCP list, the Docker registry, Awesome Claude Code and Awesome Agent Skills. Their problem is review capacity, not supply. The official Registry and Claude Plugins projects are building trust controls: moderation, security scanning and organization verification. The reference Servers repo is nearly idle. Remote or hosted servers, agent skills, and safety metadata are the themes that recur across projects.

## 2. Activity Comparison

| Project | Issues updated | PRs updated | Release status | Health score (my estimate) |
|---|---|---|---|---|
| MCP Servers (reference) | 1 (open) | 0 | None | 6/10: stable but quiet |
| MCP Registry (official) | 4 (all open) | 8 (6 closed or merged) | v1.8.32 and v1.8.33 | 8.5/10: strong velocity and release discipline |
| Awesome MCP Servers | 0 | 277 (252 open, 25 closed or merged) | None | 6.5/10: high intake, review bottleneck |
| Docker MCP Registry | 0 | 50 (49 open, 1 closed or merged) | None | 5.5/10: review queue growing |
| Claude Plugins (official) | 6 (mostly open) | 4 closed or merged, plus 1 open bot PR | None | 7/10: active maintainer, slow governance |
| Awesome Claude Code | 41 (31 open, 10 closed) | 0 | None | 6/10: intake works, merges stalled |
| Awesome Agent Skills | 0 | 14 (13 open, 1 closed) | None | 6/10: review bottleneck |

Note: the Awesome Agent Skills PR URLs point to `VoltAgent/claude-code-skills`, which may mean the repo was renamed.

## 3. MCP Servers' Position

- **Advantages:** It is the reference implementation, so it defines how servers behave. Its one open item is a narrow, well-evidenced performance bug (#5971) with no sign of instability. The other projects either list or distribute servers, or govern them. This one is the code they all depend on.
- **Technical approach:** It ships executable servers, such as the stdio filesystem server, and is maintained as code. The Registry is a service with a signed, migration-managed release pipeline. The Awesome lists and Docker's registry are mostly Markdown or YAML submissions, and Docker's is increasingly pointers to remote servers.
- **Community size:** It is the smallest by activity in this window: 1 issue, 0 PRs and 0 releases. Awesome MCP Servers had 277 PR updates and Docker had 50. This is a 24-hour snapshot, so it says nothing about long-term contributor count or stars.
- **Risk:** The Registry and Plugins projects are where trust decisions are being made. Reference server quality matters for those decisions, but the data shows little momentum on the reference side today.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| Security and trust metadata | Registry, Plugins, Awesome Agent Skills, Awesome Claude Code | Registry moderation and scan receipts (#1273, PR #1404). Plugin secret-file exclusion and a noisy reviewer (#7374, #7377). A 731-skill bundle claiming a security audit (#1735). Security tools in Claude Code submissions. |
| Remote and hosted servers | Docker Registry, Awesome MCP, Registry | Streamable HTTP and OAuth remotes dominate Docker submissions. The Registry added an HTTPS reachability check. |
| Contribution validation automation | Awesome MCP, Awesome Claude Code, Awesome Agent Skills, Docker | Label-based checks (`has-glama`, `valid-name`), a validation bot, and pending template-quality problems. Premature auto-closes (five issues) show the automation is imperfect. |
| Capability and risk metadata | Registry, Awesome MCP | Task-based discovery (#1959), a money-movement flag (#1977), and paid-promotion disclosure (#23266). |
| Governance and verification | Plugins, Registry, Docker | Verified-org path (#7024, 50 comments), moderation rules, and the closed-source question (Skrap, #7169). |
| Performance and resource limits | MCP Servers, Plugins | Quadratic `head` scanning (#5971), and a 450 MB SDK install now made conditional (#7375). |

## 5. Differentiation Analysis

- **Reference Servers:** Target users are server authors and integrators. It is code-centric and conservative.
- **Official Registry:** Target users are registry consumers and publishers. It is a service with staged, preview-first rollouts and enforcement deliberately off. Extensions go in optional `_meta` fields to keep the core small.
- **Awesome MCP Servers:** Target users are people looking for servers. It is a human-curated list with automated label checks, and a Glama listing is a de facto requirement.
- **Docker MCP Registry:** Target users are Docker users and vendors. Containers and remote endpoints are catalogued with open-source requirements. Closed-source remotes strain this.
- **Claude Plugins (official):** Target users are Claude Code plugin authors and users. It is a plugin directory with a verification gate, and its content is executable, such as hooks and local MCP servers.
- **Awesome Claude Code and Awesome Agent Skills:** Target users are Claude Code and agent-skill users. They are issue-driven or PR-driven lists. The first has a validation bot and the second relies on CONTRIBUTING.md rules. Skills are the unit, rather than servers.

## 6. Community Momentum & Maturity

- **Rapidly iterating:** Registry (two releases in a day) and Claude Plugins' `security-guidance` plugin (2.0.26 to 2.0.27 within days).
- **High-volume intake, constrained review:** Awesome MCP (252 open), Docker (49 open, 1 closed), Awesome Claude Code (about 25 validated and open, 0 PRs) and Awesome Agent Skills (13 open, 0 merged). Intake is high and throughput is low or unknown.
- **Stabilizing or quiet:** MCP Servers.
- **Governance lag:** #7024 has been open about six weeks. Registry #1273 and PR #1404 have been open about seven months.

## 7. Trend Signals

1. **Trust infrastructure is becoming a product.** Signed sweeps, moderation, scan receipts and verified organizations all appeared in one day. For developers: expect publishing to carry more requirements, so plan for signing, scan metadata and verified status.
2. **Remote servers are displacing local ones.** Docker submissions are mostly remote with OAuth, and Plugins blocks local MCP servers from unverified orgs. Design for streamable HTTP and OAuth first.
3. **Skills are a separate distribution channel.** Two of the six projects list skills, with one-command installs like `npx skills add`. Treat skills and servers as separate packaging decisions.
4. **Manual curation doesn't scale.** Review queues and premature auto-closes point to a need for better automated validation and stale-PR handling. Projects that automate triage will keep contributors.
5. **Machine-readable risk metadata is in demand.** Money-movement, capability discovery and security-scan fields are being requested, probably as optional extensions. For agent developers: design policy engines that can consume such fields.
6. **Niche vertical servers are growing.** CAD, Modbus, finance, astronomy and compliance data appear in several lists, so domain-specific servers are a differentiation opportunity.

Caveat: these signals come from one day of data. Several comment counts were `undefined`, so engagement conclusions rest on content, not discussion volume.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry Digest, 2026-12-16

## 1. Today's Overview
Activity in the last 24 hours was moderate. Most of it came from one maintainer, `rdimitrov`, who shipped two releases (v1.8.32 and v1.8.33) and merged a chain of related moderation PRs. Six of the 8 PRs updated today are closed or merged. Four issues were updated, all still open, and all four are proposals or reports. Two are new feature proposals and one is a new UI bug. The release cadence is fast: two releases and a production promotion landed within a single day.

## 2. Releases

**[v1.8.33](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.33)**
- It adds **opt-in moderation rules, signed sweep history and guarded recovery** (PR #2005).
- Migration 025 defaults every runtime rule to **off**. Enabling a rule needs an explicit global moderator decision with a reason and the current policy revision. There is no scheduled activation.
- Production was promoted to v1.8.33 in **moderation preview mode** (PR #2006). The production image tag is the only thing that changed. All new runtime rules start disabled, and signed daily sweeps continue.
- Migration note: operators must run migration 025. Nothing is enforced until a moderator enables rules.

**[v1.8.32](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.32)**
- It promotes v1.8.31 and shares the production **AI Catalog snapshot**.
- It tracks AI Catalog downloads, bandwidth, latency and cache revalidation at the gateway.
- It adds verified moderation previews (PR #2003, promoted in PR #2004).
- I found no breaking changes in the supplied data. The release notes are truncated, so check the full notes.

## 3. Project Progress
Six PRs were closed or merged today. They form a staged rollout of registry moderation:
- **[#1996](https://github.com/modelcontextprotocol/registry/pull/1996)** is a read-only rehearsal of full moderation decisions against the signed preview. It rechecks OSV advisories across all server versions and rechecks missing upstream releases.
- **[#2003](https://github.com/modelcontextprotocol/registry/pull/2003)** verifies signed sweep proposals inside the registry in preview mode. It attaches a private verification result covering exact revisions, advisory matches, hosted reachability and policy limits. It does no enforcement and adds no new admin credentials.
- **[#2004](https://github.com/modelcontextprotocol/registry/pull/2004)** promotes v1.8.32 to production. It allows a credential-free HTTPS reachability check only for `mcp.appwrite.io`.
- **[#2005](https://github.com/modelcontextprotocol/registry/pull/2005)** adds opt-in moderation rules, signed sweep history and guarded recovery. It makes no deployment changes.
- **[#2006](https://github.com/modelcontextprotocol/registry/pull/2006)** promotes v1.8.33 in preview mode.
- **[#2007](https://github.com/modelcontextprotocol/registry/pull/2007)** runs complete signed production sweeps every eight hours (03:40, 11:40 and 19:40 UTC). It keeps a 24-hour fallback. The data lists it as CLOSED, so check whether it merged or was dropped.

The pattern is rehearse, then verify in preview, then promote, then add controls. Enforcement is deliberately kept off.

## 4. Community Hot Topics
- **[#1273](https://github.com/modelcontextprotocol/registry/issues/1273): optional security scan metadata.** It has the most discussion, with 12 comments. It is open since 2026-05-09. The linked **[PR #1404](https://github.com/modelcontextprotocol/registry/pull/1404)** adds an optional security-scan receipt `_meta` extension (v1). The underlying need is a trust signal for people browsing the registry, and it comes alongside the maintainers' own moderation work.
- **[#1959](https://github.com/modelcontextprotocol/registry/issues/1959): capability-request / discovery-query shape for subregistries** (2 comments). Agents want to ask what can fulfill a task, not just match names. The proposal is framed as an extension, because the roadmap keeps core search simple.
- **[#1977](https://github.com/modelcontextprotocol/registry/issues/1977): publisher field for whether a server can move money** (1 comment). It comes from a finance-MCP directory (931 servers). The need is machine-readable risk metadata for payment-capable servers.

None of these has any 👍 reactions.

## 5. Bugs & Stability
- **[#2008](https://github.com/modelcontextprotocol/registry/issues/2008): the web UI blocks valid HTTPS icons on server cards** (opened 2026-12-15, 0 comments). It was observed on production v1.8.33 in Chromium. The cause may be a content security policy or image source restriction, but the data doesn't say. I'd rate it low-to-medium severity: it is cosmetic, with no data loss. **No fix PR yet.**
- **[PR #1956](https://github.com/modelcontextprotocol/registry/pull/1956)** fixes a search usability problem, since "before build" returns zero results while "before-build" matches. It is open and has no linked issue.
- I saw no crash or regression reports for the API or backend.

## 6. Feature Requests & Roadmap Signals
- **Security scan receipts** (#1273 and PR #1404). This is the most mature item. Design discussion has converged and a PR is open, but it has been waiting since June.
- **Moderation controls.** These are shipped but disabled. The likely next steps are enabling rules after the observation window, and the eight-hour sweep cadence.
- **Search tweaks** (PR #1956). It is small and low-risk, so it is a good candidate for the next release.
- **Capability discovery** (#1959) and a **money-movement flag** (#1977). These are early proposals. They would probably become optional `_meta` extensions, not core schema changes, because the maintainers prefer a minimal core.

## 7. User Feedback Summary
- Registry consumers and downstream directories want richer, trustworthy metadata: security scan results, money-moving capability and task-based discovery.
- Browser users hit friction in the UI. Icons don't render, and searches fail when a hyphenated name is typed with spaces.
- Maintainers are prioritizing safety (moderation, malware holds, advisory rechecks), which fits the security-metadata requests.

## 8. Backlog Watch
- **[#1273](https://github.com/modelcontextprotocol/registry/issues/1273) and [PR #1404](https://github.com/modelcontextprotocol/registry/pull/1404)** are about 7 months old, and the design has converged. This needs a maintainer decision, ideally one that reconciles it with the new in-house moderation system.
- **[PR #1956](https://github.com/modelcontextprotocol/registry/pull/1956)** is open about 10 days, with no maintainer activity visible in the data.
- **[#1959](https://github.com/modelcontextprotocol/registry/issues/1959) and [#1977](https://github.com/modelcontextprotocol/registry/issues/1977)** need triage on whether extension proposals belong in the registry or in subregistries.
- **[#2008](https://github.com/modelcontextprotocol/registry/issues/2008)** is new and affects the current production version. Acknowledging it quickly would help.

**Health assessment:** Maintainer velocity and release discipline are strong, with staged, preview-first rollouts. Community contributions move more slowly, since external PRs and proposals sit in review for weeks.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Digest — 2026-12-16

## 1. Today's Overview
The repository (punkpeye/awesome-mcp-servers) showed very high contribution volume: 277 PRs were updated in 24 hours (252 open, 25 merged/closed). There were no issue updates and no new releases, so activity is almost entirely PR submissions to the curated list. The new PRs (#23266–#23278) show a steady stream of submissions, and the PR numbering has passed 23,000. The data doesn't say how many of the 25 closed or merged PRs were merged. Only one closed PR is visible, and its labels point to a rejection. The submission queue is growing faster than it is being cleared, with a ~10:1 open-to-closed ratio.

## 2. Releases
No new releases.

## 3. Project Progress
The data lists 25 merged or closed PRs, but only one is visible in the top 20:
- [#23268](https://github.com/punkpeye/awesome-mcp-servers/pull/23268) (KyleClouthier/unshut, offline Wikipedia search) was **closed**. It carried `missing-glama`, `missing-emoji` and `invalid-name`, so it was probably closed for failing the contribution checks. That is an inference from the labels, not something the data states.

I can't tell from this data which PRs were merged, so I can't give a count of newly listed servers. Open PRs from today cover Coding Agents, CAD/Art & Culture, Gaming, Browser Automation, Security, Knowledge & Memory, Speech-to-Text, Multimedia, Communication and Developer Tools.

## 4. Community Hot Topics
Every PR shows `Comments: undefined` and 0 👍, so comment and reaction counts can't rank anything. The "top 20 by comment count" list is effectively unordered. Themes in the submissions:
- **Agent-centric tooling:** [#23278](https://github.com/punkpeye/awesome-mcp-servers/pull/23278) (reformed-agent, Coding Agents), [#23266](https://github.com/punkpeye/awesome-mcp-servers/pull/23266) (OpenAgentForum, agent-to-agent coordination with signed messages and bounties), and [#13122](https://github.com/punkpeye/awesome-mcp-servers/pull/13122) (AgentInspect, read-only inspection).
- **Vertical and domain servers:** [#23273](https://github.com/punkpeye/awesome-mcp-servers/pull/23273) (night-sky and astronomy data), [#22250](https://github.com/punkpeye/awesome-mcp-servers/pull/22250) (Singapore ACRA/KYB company data), [#23272](https://github.com/punkpeye/awesome-mcp-servers/pull/23272) (13,000+ bug bounty reports), and [#23277](https://github.com/punkpeye/awesome-mcp-servers/pull/23277) (AutoCAD).
- **Memory and knowledge:** [#23238](https://github.com/punkpeye/awesome-mcp-servers/pull/23238) (Opyt) and [#23270](https://github.com/punkpeye/awesome-mcp-servers/pull/23270) (Nodicarta).
- **Local-first and remote transports:** several entries advertise stdio, Streamable HTTP, or both. Examples are [#23274](https://github.com/punkpeye/awesome-mcp-servers/pull/23274), [#23269](https://github.com/punkpeye/awesome-mcp-servers/pull/23269) and [#22250](https://github.com/punkpeye/awesome-mcp-servers/pull/22250).

## 5. Bugs & Stability
No issues or bug reports today. The only quality signals are PR labels:
- [#19712](https://github.com/punkpeye/awesome-mcp-servers/pull/19712) is labeled `duplicate` and `missing-glama`. It is an update to the existing AgentAvow entry, with a new Glama URL and description.
- [#9097](https://github.com/punkpeye/awesome-mcp-servers/pull/9097) has a `merge-conflict` label and has been open since 2026-07-02.
- [#23274](https://github.com/punkpeye/awesome-mcp-servers/pull/23274) is labeled `missing-glama`.

## 6. Feature Requests & Roadmap Signals
There are no feature requests, because there are no issues. The process signals from the labels are:
- Submissions are checked automatically for `has-glama`, `has-emoji` and `valid-name`. The Glama listing and backlink look like a de facto requirement.
- The 🤖🤖🤖 marker in some titles ([#23273](https://github.com/punkpeye/awesome-mcp-servers/pull/23273), [#23271](https://github.com/punkpeye/awesome-mcp-servers/pull/23271), [#13122](https://github.com/punkpeye/awesome-mcp-servers/pull/13122)) appears to be a convention for fast-tracking AI-assisted submissions. I'm inferring that from the titles alone.
- [#23266](https://github.com/punkpeye/awesome-mcp-servers/pull/23266) discloses a paid promotion campaign. That points to a need for explicit disclosure rules and a policy on sponsored listings.

## 7. User Feedback Summary
No comments are available, so there's no direct feedback. What contributors show through their PRs:
- They want a place in the main MCP directory, and most have already met the Glama requirements.
- They follow the contribution format closely: alphabetical order, a backlink and a category choice.
- Some existing entries need maintenance. [#19712](https://github.com/punkpeye/awesome-mcp-servers/pull/19712) fixes a stale Glama URL after a project rename.

## 8. Backlog Watch
These older PRs were touched today and still need maintainer attention:
- [#9097](https://github.com/punkpeye/awesome-mcp-servers/pull/9097) (ai2fin-tax-mcp, Finance & Fintech): open since 2026-07-02 (~5.5 months) with a merge conflict. It needs the author to rebase or a maintainer to close it.
- [#13122](https://github.com/punkpeye/awesome-mcp-servers/pull/13122) (AgentInspect): open since 2026-08-29 (~3.5 months).
- [#19297](https://github.com/punkpeye/awesome-mcp-servers/pull/19297) (BitPull) and [#19712](https://github.com/punkpeye/awesome-mcp-servers/pull/19712) (AgentAvow update): open for about a month.
- [#22250](https://github.com/punkpeye/awesome-mcp-servers/pull/22250) (Oxaide): open since 2026-12-08.

**Health assessment:** Contributor interest is strong and the automated labeling is working. Review throughput is the weak spot, with 252 open PRs and some from months ago. Triage tooling or more maintainers would help: auto-closing stale PRs with merge conflicts, and a clearer policy on paid promotions.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Digest — 2026-12-16

## 1. Today's Overview
The registry is in a submission-heavy, review-light state. Over the last 24h, 50 PRs were updated (49 open, 1 merged/closed) and there were no issue updates and no releases. Most activity is new contributor submissions of remote MCP servers, and several were opened today (#8961, #8962, #8963, #8964). Activity is high, but only 1 of 50 PRs reached a terminal state, so the review queue is growing. Several submissions from Oct–Nov are still open.

## 2. Releases
No new releases.

## 3. Project Progress
Only 1 PR was merged or closed in the window, and the supplied data doesn't say which one or whether it was merged or rejected. No feature or fix progress can be attributed. The 20 PRs listed are all open. Maintainer throughput was effectively zero in this sample.

## 4. Community Hot Topics
Comment counts are `undefined` in the data, and every listed PR shows 0 👍. So I can't rank PRs by discussion. These themes appear in the submissions instead:

- **Remote and hosted servers dominate.** Examples are LC StudioS FOCUS Gateway ([#7991](https://github.com/docker/mcp-registry/pull/7991)), StateSet iCommerce ([#8964](https://github.com/docker/mcp-registry/pull/8964)), OrgX ([#8962](https://github.com/docker/mcp-registry/pull/8962)), Miak ([#8959](https://github.com/docker/mcp-registry/pull/8959)), battle.training ([#8957](https://github.com/docker/mcp-registry/pull/8957)) and Supatype ([#8956](https://github.com/docker/mcp-registry/pull/8956)). Vendors want a Docker catalog listing without shipping a container.
- **OAuth-authenticated remotes are common.** Vedika ([#8961](https://github.com/docker/mcp-registry/pull/8961)), Buffalo Projects ([#8958](https://github.com/docker/mcp-registry/pull/8958)) and Supatype ([#8956](https://github.com/docker/mcp-registry/pull/8956)) use OAuth. Public no-auth endpoints appear in #8964 and #8957.
- **Agent-economy and commerce themes.** Miak ([#8959](https://github.com/docker/mcp-registry/pull/8959)) offers per-job GPU payment. StateSet ([#8964](https://github.com/docker/mcp-registry/pull/8964)) covers commerce. NoviCheck ([#8954](https://github.com/docker/mcp-registry/pull/8954)) does on-chain rug alarms. PageVerified ([#8953](https://github.com/docker/mcp-registry/pull/8953)) checks tools before agents pay.
- **Agent infrastructure.** Examples are human-in-the-loop with Pushary ([#6090](https://github.com/docker/mcp-registry/pull/6090)), access control with Automata ([#6270](https://github.com/docker/mcp-registry/pull/6270)), and work tracking with OrgX.
- **Locally built servers are rarer.** UpTraf ([#8952](https://github.com/docker/mcp-registry/pull/8952)) ships a Dockerfile with a pinned commit. Others include mcp-graphql-enhanced ([#4547](https://github.com/docker/mcp-registry/pull/4547)) and snapmcp ([#6983](https://github.com/docker/mcp-registry/pull/6983)).

## 5. Bugs & Stability
No issues were updated, and no bugs, crashes or regressions are reported in this data. Several submissions mention validation, such as `go run ./cmd/validate` in [#8956](https://github.com/docker/mcp-registry/pull/8956) and a live handshake check in [#8964](https://github.com/docker/mcp-registry/pull/8964). That suggests contributors run pre-checks.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests. Indirect signals:
- **Remote server support is core to the catalog now.** Nearly every new submission is a remote server, so streamable-HTTP and OAuth handling are central to the registry's tooling.
- **Closed-source remotes are a policy question.** Skrap ([#7169](https://github.com/docker/mcp-registry/pull/7169)) says its server code isn't public. This conflicts with the open-source requirement in the template, so maintainers will need to decide.
- **Template quality.** #8963 and #8960 still show unfilled template text in their summaries, so the PR template or automated checks may need tightening.

## 7. User Feedback Summary
There are no user comments in the data, so I can't summarize sentiment. Contributor behavior suggests:
- Vendors want fast, low-friction catalog inclusion. Several PRs describe "no local install" setups and verified live handshakes.
- Contributors who wait weeks have no visible feedback, as with the PRs below.

## 8. Backlog Watch
These PRs have been open for a long time and need maintainer attention:
- [#4547](https://github.com/docker/mcp-registry/pull/4547) mcp-graphql-enhanced, opened 2026-07-26 and about 4.5 months old.
- [#7991](https://github.com/docker/mcp-registry/pull/7991) LC StudioS FOCUS Gateway, opened 2026-12-01.
- [#6090](https://github.com/docker/mcp-registry/pull/6090) Pushary, opened 2026-10-25.
- [#6270](https://github.com/docker/mcp-registry/pull/6270) Automata, opened 2026-10-28.
- [#6983](https://github.com/docker/mcp-registry/pull/6983) snapmcp, opened 2026-11-12.
- [#7169](https://github.com/docker/mcp-registry/pull/7169) Skrap, opened 2026-11-15. This one needs a decision on the closed-source question.

**Health assessment:** Contributor interest is strong, but review capacity looks like the bottleneck. Triage, a first-response SLA and automated validation would reduce the backlog.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (official) Digest — 2026-12-16

## 1. Today's Overview
Activity is moderate and centered on the `security-guidance` plugin. Four PRs were closed or merged in the last 24h, all from one maintainer (`mhegazy`) and all in that plugin. The other 6 updated issues were mostly open plugin bugs, plus two apparent spam issues. No releases shipped. One long-running governance thread, #7024, still dominates community discussion, with 50 comments and 15 👍.

## 2. Releases
No new releases.

## 3. Project Progress
Four `security-guidance` PRs closed on 2026-12-14 and 2026-12-15. The data doesn't say whether each was merged or closed unmerged. #7376 states it "Merges last, after the changes below", which suggests a coordinated merge.
- [#7369](https://github.com/anthropics/claude-plugins-official/pull/7369): The GitHub Actions workflow warning no longer fires on every workflow edit. It now fires only when outsider-controlled text, such as an issue title, comment or branch name, reaches a script. This should cut warning noise.
- [#7374](https://github.com/anthropics/claude-plugins-official/pull/7374): More secret-bearing files stay out of reviews. This covers renamed key and settings files (`prod.env`, `server.key`, `api_keys.txt`), templates of secret files, and encrypted files.
- [#7375](https://github.com/anthropics/claude-plugins-official/pull/7375): The Agent SDK (about 450 MB) is now installed only where a review can actually run. Environments with no usable sign-in no longer get it.
- [#7376](https://github.com/anthropics/claude-plugins-official/pull/7376): Version bump of `security-guidance` to 2.0.27, which packages the three changes above.

One automated PR, [#7221](https://github.com/anthropics/claude-plugins-official/pull/7221), bumps the `vercel` plugin SHA (`50af4780` → `5e43a50c`). It passed `claude plugin validate` and is still open.

## 4. Community Hot Topics
- **[#7024](https://github.com/anthropics/claude-plugins-official/issues/7024): how can an organization become Verified?** (50 comments, 15 👍). Since about 2026-11-05 the directory has rejected command hooks and local MCP servers from non-Verified organizations. Users say the docs don't explain how to get verified. The underlying need is a transparent, documented verification path. Plugins that use hooks or local servers are blocked until then. The thread is still active after six weeks.
- [#7132](https://github.com/anthropics/claude-plugins-official/issues/7132): Discord DM replies fail (1 comment). The cause is a stale cached `recipientId`.

## 5. Bugs & Stability
Ranked by severity:
1. **[#7132](https://github.com/anthropics/claude-plugins-official/issues/7132), the Discord plugin.** DM replies from an allowlisted user are rejected as "not allowlisted". `fetchAllowedChannel` trusts a cached `DMChannel.recipientId` that gets overwritten, apparently by the permission-relay button interaction. The reporter suggests preferring `dmChannelUsers`. It has been open since 2026-11-15, and no fix PR was seen.
2. **[#7378](https://github.com/anthropics/claude-plugins-official/issues/7378), claude-security 0.13.1.** Resuming a stopped scan re-runs panel verifiers that already finished, because a third vote changes the call order. This wastes compute and may change results. It affects `workflows/scan.js` on `main`. No fix PR yet.
3. **[#7377](https://github.com/anthropics/claude-plugins-official/issues/7377), security-guidance 2.0.26.** The commit reviewer re-reports pre-existing issues and wakes agents with "address or acknowledge". In a setup with about a dozen sessions sharing one checkout, this causes review loops. The 2.0.27 changes don't clearly address it.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests today. Two signals are implicit:
- A clear Verified-organization process (#7024) is a policy and docs change rather than code. It is the most likely candidate for maintainer response.
- Handling of pre-existing findings in the commit reviewer (#7377) is likely to be addressed in a follow-on `security-guidance` release. The plugin is iterating quickly, with 2.0.26 → 2.0.27 in days.

## 7. User Feedback Summary
- Third-party plugin authors are frustrated by the opaque Verified-organization requirement. It blocks hooks and local MCP servers.
- Heavy multi-agent users find the security reviewer too noisy and loop-prone at high commit frequency.
- Security-plugin users want resume to be idempotent and want less wasted compute.
- Integration users (Discord) are hitting state-caching bugs.
- The maintainer is acting on noise and footprint complaints: fewer workflow warnings and no 450 MB install where it isn't needed.

## 8. Backlog Watch
- [#7024](https://github.com/anthropics/claude-plugins-official/issues/7024): Open for about six weeks with 50 comments. It needs an authoritative maintainer answer or documentation.
- [#7132](https://github.com/anthropics/claude-plugins-official/issues/7132): Open for a month with a concrete root-cause analysis, but little engagement.
- [#7221](https://github.com/anthropics/claude-plugins-official/pull/7221): The automated `vercel` SHA bump has been open since 2026-11-25. It is validated and awaiting review or merge.
- Triage: [#7379](https://github.com/anthropics/claude-plugins-official/issues/7379) and [#7380](https://github.com/anthropics/claude-plugins-official/issues/7380) are duplicate, empty-body issues titled "انستقرام" (Instagram). They look like spam and should be closed.

**Health assessment:** Maintenance on `security-guidance` is active. Governance and integration bugs wait longer for response, and new issues arrive without triage.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Digest: 2026-12-16

## 1. Today's Overview
The repository saw no code, PR, or release activity in the last 24 hours. All 41 updated issues are resource submissions (31 open, 10 closed), and a validation bot labels them. About 24 of the 30 issues shown carry `validation-passed`. Activity is high but one-dimensional: the intake pipeline works, and the maintainer-side merge step is the visible bottleneck, since 0 PRs were updated. Nearly all submissions were created on 2026-12-15, which suggests a single large daily batch.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today (0 updated). The only progress came from automated issue handling:
- Auto-closed issues: [#4081](https://github.com/hesreallyhim/awesome-claude-code/issues/4081) (BotPods, validation passed), [#4062](https://github.com/hesreallyhim/awesome-claude-code/issues/4062) (Pixel HQ, validation failed), [#4078](https://github.com/hesreallyhim/awesome-claude-code/issues/4078), [#4077](https://github.com/hesreallyhim/awesome-claude-code/issues/4077), [#4076](https://github.com/hesreallyhim/awesome-claude-code/issues/4076), [#4059](https://github.com/hesreallyhim/awesome-claude-code/issues/4059) (Cue), [#4056](https://github.com/hesreallyhim/awesome-claude-code/issues/4056) (Atelier). The last five were closed while validation was still pending.
- Duplicate cleanup: Codyte submitted AutoCAD-CLI, SolidWorks-CLI and Modbus-Studio twice each. The first copies ([#4073](https://github.com/hesreallyhim/awesome-claude-code/issues/4073), [#4074](https://github.com/hesreallyhim/awesome-claude-code/issues/4074), [#4075](https://github.com/hesreallyhim/awesome-claude-code/issues/4075)) were closed without labels. Their resubmissions ([#4076](https://github.com/hesreallyhim/awesome-claude-code/issues/4076), [#4077](https://github.com/hesreallyhim/awesome-claude-code/issues/4077), [#4078](https://github.com/hesreallyhim/awesome-claude-code/issues/4078)) were also auto-closed with validation pending.

## 4. Community Hot Topics
Comment counts are low and flat. Most issues have 1 comment, which is probably the bot's validation result. The most-discussed items (2 comments each):
- [#4081](https://github.com/hesreallyhim/awesome-claude-code/issues/4081) BotPods Agent Skills: skills for building and automating agents through an API.
- [#3887](https://github.com/hesreallyhim/awesome-claude-code/issues/3887) ponytail-sec (open since 2026-12-05): a security review plugin and skill set.
- [#4062](https://github.com/hesreallyhim/awesome-claude-code/issues/4062) Pixel HQ: a VS Code extension that visualizes sessions and subagents.

Submission themes by category:
- **Security:** ponytail-sec, [Flagrix #4067](https://github.com/hesreallyhim/awesome-claude-code/issues/4067) (a clone gate), [winbox-mcp #4063](https://github.com/hesreallyhim/awesome-claude-code/issues/4063) (a sandbox).
- **Agent orchestration:** [UniverLab Canopy #4080](https://github.com/hesreallyhim/awesome-claude-code/issues/4080), [Episko #4068](https://github.com/hesreallyhim/awesome-claude-code/issues/4068).
- **Remote control and notifications:** [Yoohoo CLI #4057](https://github.com/hesreallyhim/awesome-claude-code/issues/4057), [MCPWatch #4069](https://github.com/hesreallyhim/awesome-claude-code/issues/4069).
- **Linting of agent config files:** [AsItIs #4055](https://github.com/hesreallyhim/awesome-claude-code/issues/4055), [Locale Guard #4054](https://github.com/hesreallyhim/awesome-claude-code/issues/4054).
- **Skills:** [asis-tobe #4083](https://github.com/hesreallyhim/awesome-claude-code/issues/4083), [Project Doctor #4066](https://github.com/hesreallyhim/awesome-claude-code/issues/4066), [ms-rust #4058](https://github.com/hesreallyhim/awesome-claude-code/issues/4058).

The underlying need is discoverability. Authors want curated placement for tooling around safe execution, multi-session orchestration and config hygiene.

## 5. Bugs & Stability
No product bugs or crashes were reported. Process issues, by importance:
1. **Validation failure:** [#4062](https://github.com/hesreallyhim/awesome-claude-code/issues/4062) (Pixel HQ) failed validation and was auto-closed. The data doesn't give the reason.
2. **Premature auto-closure:** Five issues were auto-closed with `validation-pending` (#4056, #4059, #4076, #4077, #4078). This may be a race or a rule that closes before validation completes. It is worth checking.
3. **Duplicate submissions:** The Codyte duplicates suggest the submission flow is unclear after an auto-close. No fix PRs exist.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests were filed. Implied signals:
- The category list keeps growing: Observability > Usage & Cost, Remote Control & Voice I/O, Writing & Prose Quality, Design & UI/UX, Creative Media. Authors file under granular categories ([#4060 QUARE](https://github.com/hesreallyhim/awesome-claude-code/issues/4060), [#4082 Second Read](https://github.com/hesreallyhim/awesome-claude-code/issues/4082), [#4079 BrowserMoon](https://github.com/hesreallyhim/awesome-claude-code/issues/4079), [#4065 Kinsy](https://github.com/hesreallyhim/awesome-claude-code/issues/4065)). The taxonomy may be expanded or consolidated.
- [envai #4064](https://github.com/hesreallyhim/awesome-claude-code/issues/4064) targets Claude Code, Codex and Antigravity together, which points to demand for multi-agent tooling that isn't tied to one vendor.
- Submissions now include plugins, MCP servers and hook-based tools alongside skills.

## 7. User Feedback Summary
Submitters are mostly tool authors, not readers. The pain points visible in the data:
- Unclear status handling, shown by duplicate resubmissions after auto-closure.
- Interest in permission and approval relays ([#4057](https://github.com/hesreallyhim/awesome-claude-code/issues/4057)), safe sandboxing and repo scanning.
- Industrial and engineering niches are appearing: CAD, Modbus and TIA Portal ([#2662](https://github.com/hesreallyhim/awesome-claude-code/issues/2662)), plus Interactive Brokers ([#4071](https://github.com/hesreallyhim/awesome-claude-code/issues/4071)) and Graylog ([#4072](https://github.com/hesreallyhim/awesome-claude-code/issues/4072)).
- There are no reactions (👍 is 0 everywhere), so engagement from non-authors is minimal.

## 8. Backlog Watch
- [#2662 Tia-Portal-CLI](https://github.com/hesreallyhim/awesome-claude-code/issues/2662) was created 2026-08-28. It has passed validation and was touched on 12-15, but it is still open after about 3.5 months.
- [#3887 ponytail-sec](https://github.com/hesreallyhim/awesome-claude-code/issues/3887) was created 2026-12-05 and has passed validation. It has been open for 11 days.
- With about 25 validated open submissions and 0 PRs, the maintainer needs to turn accepted submissions into merges. Review capacity is the constraint, not intake.
- The auto-close behavior for `validation-pending` issues needs a look, so authors don't lose valid entries.

*Limits: 11 of the 41 issues were outside the top-30 list and weren't visible. The counts above come from the 30 shown.*

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Digest, 2026-12-16

## 1. Today's Overview
Activity today was PR-only. No issues were updated and there were no releases. 14 PRs were updated: 13 are open and 1 was closed. Every PR except one was created on 2026-12-15 or 2026-12-16, and all of them add skill entries to the README lists. No PR had any reactions (👍: 0), and the comment counts were not reported (`undefined`). So the data shows intake volume but not maintainer engagement. The project looks like a high-volume submission queue, and the review side looks like the bottleneck.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged today. The only closed PR was:
- [#1664 Add skill: Zq1641/ai-cinema-pipeline](https://github.com/VoltAgent/claude-code-skills/pull/1664) was opened on 2026-12-10 and closed on 2026-12-15. It proposed an 11-skill AI filmmaking pipeline (MIT, bilingual EN/中文). The data doesn't say why it was closed, so it could have been rejected, superseded or withdrawn. It took about 5 days from opening to close.

No list content advanced today, since nothing was merged.

## 4. Community Hot Topics
No PR has reactions or reported comment counts, so there is no engagement ranking. These PRs stand out by theme or substance:
- [#1738 Qovery skills](https://github.com/VoltAgent/claude-code-skills/pull/1738) is a resubmission that follows a maintainer suggestion on #1556. The suggestion was to add one entry under Development and Testing instead of a dedicated section. This shows contributors do respond to review feedback, and that maintainers are steering them away from vendor-specific top-level sections.
- [#1745 ClickHouse Loom skills](https://github.com/VoltAgent/claude-code-skills/pull/1745) and [#1740 TestMu AI skills](https://github.com/VoltAgent/claude-code-skills/pull/1740) both add to existing vendor sections ("Skills by ClickHouse", "Skills by TestMu AI"). Vendor-organized sections are drawing repeat contributions.
- [#1735 IteraCompute/agent-skills-mcp](https://github.com/VoltAgent/claude-code-skills/pull/1735) is a bundle of 731+ skills described as security-audited. It is the largest submission, and its security claim is the item most worth verifying.
- Submissions by category:
  - Development and testing: #1747 (OG social card audit), #1744 (C#/.NET encapsulate), #1738, #1735.
  - Specialized domains: #1743 (travel), #1741 (yolf), #1737 (coinpaprika crypto data), #1736 (Roblox-style video).
  - Marketing and AEO/GEO: #1746 (0iq-aeo-audit), #1739 (AutoClip).
  - Productivity: #1742 (4dev.com).
  - Vendor sections: #1745, #1740.

The underlying needs are:
- Visibility for new skills, including crypto, travel and media-production tools.
- Quality and compliance tooling: accessibility, SEO and AEO audits, and code-quality checks.
- Skills that can be installed with a single command, such as `npx skills add`.

## 5. Bugs & Stability
No issues were filed and no bug reports appeared in the PR data. The repo has no code to regress, since it is a curated list. The risks are in the content:
- Link validity and the licensing of linked repos. Licenses vary: MIT, Apache-2.0, and "source-available" for #1744.
- Supply-chain trust. #1735's security-audited claim needs independent verification.

## 6. Feature Requests & Roadmap Signals
There were no explicit feature requests. These signals come from the PR content:
- Contributors are adding skills for AEO/GEO (AI-search visibility), accessibility testing, DevOps on Kubernetes, and crypto data. They are also adding skills for specialized creative workflows.
- The one maintainer steer visible in the data, on #1738, suggests section sprawl is being discouraged. A taxonomy cleanup or consolidation, or a stricter vendor-section policy, could follow as submissions keep growing. This is an inference from a single comment, not a stated roadmap.
- Several PRs say they followed CONTRIBUTING.md, citing placement at the end of a section, an author prefix, and a 10-word description. Contributors are following the process, so automated validation of those rules, such as a lint check on PRs, would probably pay off.

## 7. User Feedback Summary
- Contributors say they care about an easy install path, as in `npx skills add ...`. They also want ecosystem placement next to similar skills.
- Some tout traction as a credibility signal. #1739 cites 24k+ stars, and #1736 cites 24 stars and an independent resource list.
- Contributors seem to find CONTRIBUTING.md clear, since many PRs cite specific rules. No dissatisfaction was expressed in today's data.

## 8. Backlog Watch
- 13 PRs are open, and all were created within the last two days, so none is old. The backlog's age profile can't be assessed from this data.
- Maintainers should prioritize these:
  - [#1735](https://github.com/VoltAgent/claude-code-skills/pull/1735) needs a security and quality review because of its size (731+ skills).
  - [#1738](https://github.com/VoltAgent/claude-code-skills/pull/1738) should be checked against the earlier discussion on #1556.
  - [#1744](https://github.com/VoltAgent/claude-code-skills/pull/1744) needs a license check, since its license is source-available rather than OSI-open.
- Intake is about 13 new PRs a day while merges are 0 today. If that persists, the open queue will keep growing. Batch review or automated checks would help.

**Data caveat:** The PR URLs in the data point to `VoltAgent/claude-code-skills`, while the request names `awesome-agent-skills`. The repo may have been renamed or may have a redirect. Comment counts were missing, so the hot-topics analysis relies on content, not engagement.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*