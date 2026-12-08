# MCP Ecosystem Digest 2026-12-09

> Issues: 15 | PRs: 6 | Projects covered: 7 | Generated: 2026-12-08 19:16 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Digest, 2026-12-09

## 1. Today's Overview
Activity in the last 24 hours was high but narrow. Almost all of it was one maintainer (cliffhall) driving a planned change to `mcp-server-git`. 6 PRs were updated and all 6 were closed or merged. 15 issues were updated: 8 closed and 7 still open. Issues #5839–#5851 and PRs #5847–#5854 make up a single planned effort, and most of them were filed and closed on the same day. There were no new releases. Outside that effort, three external reports on the filesystem and everything servers came in, and nobody has answered them yet.

## 2. Releases
No new releases.

## 3. Project Progress
All six PRs target `v2` and implement the umbrella issue [#5839](https://github.com/modelcontextprotocol/servers/issues/5839), which moves the git server to a trusted-repository threat model that matches Git's own:

| PR | Change | Closes |
|---|---|---|
| [#5847](https://github.com/modelcontextprotocol/servers/pull/5847) | Documents the model: the repository is trusted, and tool-call arguments are untrusted. Docs only. | [#5840](https://github.com/modelcontextprotocol/servers/issues/5840) |
| [#5849](https://github.com/modelcontextprotocol/servers/pull/5849) | Cut 1: removes the program-execution hardening (`HARDENED_CONFIG`, filter, merge-driver and hook overrides, LFS settings). | [#5842](https://github.com/modelcontextprotocol/servers/issues/5842) |
| [#5850](https://github.com/modelcontextprotocol/servers/pull/5850) | Cut 2: removes the config-write refusals and the post-write re-read. | [#5843](https://github.com/modelcontextprotocol/servers/issues/5843) |
| [#5853](https://github.com/modelcontextprotocol/servers/pull/5853) | Cuts 3 and 4: removes the repository-content confinement (`validate_opened_repo`, submodule, include and index checks). | [#5844](https://github.com/modelcontextprotocol/servers/issues/5844) |
| [#5854](https://github.com/modelcontextprotocol/servers/pull/5854) | Cut 5: keeps `git_merge`, including merge commits, and makes it and `git_checkout` no stricter than Git. | [#5845](https://github.com/modelcontextprotocol/servers/issues/5845) |
| [#5852](https://github.com/modelcontextprotocol/servers/pull/5852) | Adds a transition reply to the `security-advisory` skill for reports filed before the change. | [#5851](https://github.com/modelcontextprotocol/servers/issues/5851) |

The PRs are stacked. The bodies of #5850, #5853 and #5854 each say they sit on the previous cut and will be retargeted to `v2/main` once that cut merges. The digest data doesn't separate merged from closed, so some of these may have been closed as part of the stacking and not merged. Issue [#5841](https://github.com/modelcontextprotocol/servers/issues/5841), which triages the open git security advisories against the new model, was also closed. It is a human-only task.

## 4. Community Hot Topics
Engagement is low everywhere. No item has more than 2 comments, and the only reaction is a single 👍.
- [#5839](https://github.com/modelcontextprotocol/servers/issues/5839) (open umbrella, 1 comment) is the most important item. Its need is to cut maintenance and false-positive security reports by dropping defences against hostile repositories that Git itself doesn't offer.
- [#1106](https://github.com/modelcontextprotocol/servers/issues/1106) (closed as out-of-scope, 2 comments, 1 👍) is a 2025 request to configure a remote MCP server without a local command. It was touched again on 2026-12-08, which suggests users still want remote or no-install setups with Claude Desktop.
- The open follow-ups [#5846](https://github.com/modelcontextprotocol/servers/issues/5846) and [#5848](https://github.com/modelcontextprotocol/servers/issues/5848) each have 1 comment or fewer.

## 5. Bugs & Stability
Ranked by likely user impact. None of these has a linked fix PR.
1. **Data loss: [#5856](https://github.com/modelcontextprotocol/servers/issues/5856), filesystem.** Two concurrent `edit_file` calls on the same file both return success, but one edit is lost. Reproduced on 2.4.2 and on `main`. It has no comments yet.
2. **Data corruption: [#5837](https://github.com/modelcontextprotocol/servers/issues/5837), filesystem.** `edit_file` rewrites every non-UTF-8 byte in the file as U+FFFD, including bytes on untouched lines. The returned diff hides the change. Reproduced on 2.4.2 and on `v2/main`.
3. **Protocol correctness: [#5855](https://github.com/modelcontextprotocol/servers/issues/5855), everything.** The resource-prompt reports invalid argument values with `-32603` (internal error) instead of `-32602` (invalid params). This affects client error handling and is a low-risk fix.
4. **CI flakiness: [#5848](https://github.com/modelcontextprotocol/servers/issues/5848), memory.** The file-lock test "stops refreshing a lock that was broken and re-taken" times out intermittently on Windows CI. It was seen on a docs-only PR, so the cause is unrelated to the change under test.
5. **Test performance: [#5824](https://github.com/modelcontextprotocol/servers/issues/5824), filesystem.** The `search_files` cap test slowed from about 2 s to 13–30 s after #5817 and hit its 30 s timeout on Windows CI. It blocked the v2.7.0 CalVer PR's CI.

## 6. Feature Requests & Roadmap Signals
- The git trusted-repository change is the clearest roadmap signal. [#5846](https://github.com/modelcontextprotocol/servers/issues/5846) is still open. It requires the release notes of the first release that ships cut 1 to say plainly that the hardening was removed. Git uses CalVer, so the version number can't signal a breaking change. The next git release will most likely carry this change.
- The remote-server configuration request in #1106 stays out of scope for this repo.
- A v2.7.0 CalVer release PR is in flight, per #5824. It looks like the vehicle for the next release, and the filesystem test slowdown is a blocker for its CI.

## 7. User Feedback Summary
- Users who write to the filesystem server report that it isn't safe under concurrency or with non-UTF-8 content. Both reports include reproductions against the published npm version (2.4.2). The reporters appear to be integrators building their own clients.
- The everything server is used as a reference implementation. A custom-SDK user expects exact JSON-RPC error codes from it.
- Security reporters have been filing hostile-repository findings against git. The project is answering them with a policy change, not patches.
- There is no explicit satisfaction or dissatisfaction signal in this dataset.

## 8. Backlog Watch
- [#5856](https://github.com/modelcontextprotocol/servers/issues/5856), [#5855](https://github.com/modelcontextprotocol/servers/issues/5855) and [#5837](https://github.com/modelcontextprotocol/servers/issues/5837) have 0–1 comments, no maintainer triage and no fix PR. #5837 and #5856 are data-integrity bugs that should go ahead of the git work.
- [#5824](https://github.com/modelcontextprotocol/servers/issues/5824) (opened 2026-12-05) and [#5848](https://github.com/modelcontextprotocol/servers/issues/5848) are CI problems on Windows. They may keep delaying the v2.7.0 release until someone fixes them.
- The git advisories that [#5841](https://github.com/modelcontextprotocol/servers/issues/5841) triages need human accept, close or reject decisions. The open umbrella [#5839](https://github.com/modelcontextprotocol/servers/issues/5839) and the release-notes task [#5846](https://github.com/modelcontextprotocol/servers/issues/5846) also remain open.

**Project health:** Activity is high, but it comes from a single maintainer working on one planned change. External bug reports are piling up unanswered, and the data-loss bugs in the filesystem server are the main risk.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison: MCP Ecosystem, 2026-12-09

## 1. Ecosystem Overview
The projects in this set are not competing agent frameworks. They are the **supply chain for MCP and agent skills**: a reference implementation (Servers), an official registry, and four curated catalogs or marketplaces (Awesome MCP, Docker MCP Registry, Claude Plugins, Awesome Claude Code, Awesome Agent Skills). The common pattern is a surge in third-party submissions, mostly from vendors listing hosted products. Maintainer review capacity lags intake almost everywhere. Security, Windows reliability and remote or hosted servers come up repeatedly. The ecosystem is moving from "install a local server" to "register a hosted endpoint and publish skills".

## 2. Activity Comparison

Counts are from the 24h windows. Health scores are my own judgment from throughput, unanswered items and risk, not metrics from the data.

| Project | Issues updated | PRs updated | Release | Health |
|---|---|---|---|---|
| MCP Servers | 15 (8 closed, 7 open) | 6 (all closed or merged) | None | 6/10: one maintainer is driving a git rewrite while data-loss bugs sit untriaged |
| MCP Registry | 2 | 1 (open) | None | 7/10: quiet and stable, with small hygiene gaps |
| Awesome MCP Servers | 0 | 216 (197 open, 19 resolved) | None | 5/10: intake far above throughput |
| Docker MCP Registry | 1 | 50 (46 open, 4 closed) | None | 4/10: approvals expire and nothing new was merged |
| Claude Plugins (official) | 2 | 23 (10 closed) | None | 6/10: active, but a known Windows fix is unpinned |
| Awesome Claude Code | 2 | 0 | None | 7/10: very low volume, with a working validation flow |
| Awesome Agent Skills | 0 | 19 (all open) | None | 5/10: no merges, no maintainer feedback |

None of the seven projects shipped a release.

## 3. MCP Servers' Position

**Advantages**
- It is the only project here with real code and a security surface. The others are lists, registries or marketplaces.
- It has the highest issue activity (15 updated issues), and the work is structured: an umbrella issue (#5839) with five stacked PRs.
- Its decisions set the norm for the rest: the trusted-repository threat model for git, and the CalVer release (v2.7.0 in flight).

**Technical approach differences**
- Servers uses code review, CI and package releases (npm 2.4.2).
- The others use metadata review. They rely on label automation (Awesome MCP), manifest edits (Registry, Plugins) or workflow approval (Docker).

**Community size**
- By PR volume it is small (6 PRs) next to Awesome MCP (216), Docker (50) and Plugins (23).
- Its contributor base is narrow and mostly maintainer-led. Only three external reports arrived, and none has been answered.
- Submission traffic is much larger than engineering traffic. The list-type repos are bigger than the reference repo.

**Main weakness:** the filesystem data-loss and corruption bugs (#5856, #5837) have no triage or fix, while maintainer attention is on the git change.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| Security and trust boundaries | Servers, Awesome MCP, Claude Plugins, Awesome Agent Skills, Docker | Git trusted-repo policy; the `security-guidance` plugin has about 10 hardening PRs; security-themed submissions in Awesome MCP; a call for closer review of #1626; Docker flags servers with no auth (#8458) |
| Windows reliability | Servers, Claude Plugins | Windows CI timeouts (#5824, #5848); the `remember` hook hang (#6963); duplicate Python launches and record overwrites in `security-guidance` |
| Remote and hosted servers | Docker, Registry, Servers | Most Docker PRs are `type: remote` with OAuth 2.1; #1106 asks for remote configuration; Registry #1960 shows dead hosted endpoints |
| Submission and review scaling | Awesome MCP, Docker, Awesome Agent Skills, Plugins | 197 open PRs, expiring workflow approvals, 19 unmerged PRs, stale bot PRs |
| Discovery and metadata quality | Registry, Awesome MCP, Docker | Intent-based discovery (#1959); Glama backlinks; duplicate submissions |
| Language and package breadth | Registry | RubyGems support (#1859) |
| Agent-generated contributions | Awesome MCP, Awesome Agent Skills | 🤖 markers and "Generated with Claude" in PR bodies add to the review load |
| Protocol correctness and data integrity | Servers | Wrong JSON-RPC error code (#5855), edit corruption, concurrency |

## 5. Differentiation Analysis

| Project | Role | Target users | Architecture |
|---|---|---|---|
| MCP Servers | Reference implementation | SDK and client builders | Code with CI and a CalVer release |
| MCP Registry | Canonical metadata API | Publishers and subregistries | `GET /v0.1/servers`, per-package-type support, namespaces |
| Awesome MCP Servers | Discovery list | End users and server authors | One README, label automation, Glama gate |
| Docker MCP Registry | Catalog for Docker's MCP offering | Vendors and Docker users | YAML entries, security review, now mostly remote |
| Claude Plugins (official) | Marketplace for Anthropic's own plugins | Claude Code users | `marketplace.json` with pinned SHAs, bot bumps |
| Awesome Claude Code | Curated Claude Code resources | Claude Code users | Issue-based submission, `collaborators_only` PRs |
| Awesome Agent Skills | Skills catalog | Multi-host agent users (Claude Code, Codex, Cursor) | PR-per-skill, a CONTRIBUTING.md criteria check |

Two things set projects apart. Docker and Plugins carry runtime or supply-chain risk because they pin and approve executable artifacts. The pure lists carry quality and spam risk.

## 6. Community Momentum & Maturity

- **Tier 1, high intake, saturated review:** Awesome MCP (216 PRs), Docker (50), Awesome Agent Skills (19, none merged).
- **Tier 2, active and maintainer-led:** MCP Servers (a single planned effort), Claude Plugins (about 10 of 23 PRs from one author).
- **Tier 3, stable or quiet:** MCP Registry and Awesome Claude Code. Low volume, no regressions.
- **Rapidly iterating:** the git server (the five-cut rewrite) and the `security-guidance` plugin.
- **Stabilizing:** the Registry, which is adding package types, not core features.
- **Weak spot:** several items are older than a month. Examples are Awesome MCP #4010 (since April), Plugins #1158 (about 8 months) and Docker PRs from September. No project shows a clear way to clear aged items.

## 7. Trend Signals

1. **Hosted over local.** Docker submissions are almost all remote servers, and the Registry is dealing with dead third-party endpoints. Developers should plan for OAuth 2.1, dynamic client registration and endpoint lifecycle handling.
2. **Security policy is shifting from hardening to a stated threat model.** Servers is dropping defences that Git itself doesn't have, and security plugins are growing. Agent builders should write down what they treat as trusted, and not rely on a tool to defend against every input.
3. **Skills and MCP are bundling.** Skills that ship with an MCP server (Marci, flop-agent-autopilot) are appearing, and skills now target several hosts. Publish across hosts and expect a category for bundles.
4. **Intent-based discovery is wanted.** Registry #1959 and the Awesome MCP catalogs both show demand. The official registry is likely to stay minimal, so this will probably happen in subregistries.
5. **Curation capacity is the bottleneck.** AI-generated submissions raise intake further. Automated validation (labels, `validation-passed`) works, but it doesn't remove the human approval step. Teams should pre-check against listing criteria, and should not count on a quick merge.
6. **Reliability needs cross-platform testing.** Windows is a repeated source of hangs and flaky CI. Test hooks and file locks on Windows before shipping.
7. **Data integrity in tool servers matters.** Silent corruption and lost concurrent edits in the filesystem server are risks for any agent that uses it for writes. Until fixed, add your own file locking and encoding checks.

**Caveat:** the data covers 24 hours, and comment counts are missing for several projects. Merged versus closed is not always distinguishable. The health scores are a judgment, not a measurement.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry (Official) Digest — 2026-12-09

## 1. Today's Overview
Activity is low: 2 issues and 1 PR were updated in the last 24 hours, with no new releases and nothing merged or closed. Both issues were opened on 2026-12-08 and have no comments or reactions yet. The open PR is older (opened 2026-11-14) and was touched again on 2026-12-08. The registry looks stable, with no bug or regression reports. The day's items cover registry hygiene (delisting dead entries), ecosystem growth (a new package type), and discovery design.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today.

One PR is open and was updated:
- [#1859](https://github.com/modelcontextprotocol/registry/pull/1859) **feat: add RubyGems (rubygems.org) as a package registry type** (by koic). It adds the `rubygems` registryType. Ruby MCP servers on rubygems.org can currently only be registered through an OCI image or an MCPB download. The PR follows `docs/contributing/add-package-registry.md` and mirrors existing registry-type implementations. Its update on 2026-12-08 suggests review or revision activity, but the data doesn't show comment counts or review state.

## 4. Community Hot Topics
No item has comments or 👍 reactions, so none is "hot" by engagement. These are the items to watch, by likely impact:
- [#1959](https://github.com/modelcontextprotocol/registry/issues/1959) **Proposal: optional capability-request / discovery-query shape for subregistries** (anhmtk). Agents increasingly ask "what can fulfill this task?" rather than "which servers have X in the name?". The proposal accepts that the official `GET /v0.1/servers?search=` stays a simple name-substring filter, and that the roadmap treats a commercial-grade search engine as out of scope. It suggests an optional extension shape that subregistries could implement. The underlying need is intent-based, agent-driven discovery without turning the core registry into a search product.
- [#1960](https://github.com/modelcontextprotocol/registry/issues/1960) **Request: delete `ai.smithery/kesslerio-attio-mcp-server` and `-beta`** (kesslerio). This is an ownership-and-cleanup request, not a search or feature topic.
- [#1859](https://github.com/modelcontextprotocol/registry/pull/1859) RubyGems support, covered above.

## 5. Bugs & Stability
No crashes or regressions were reported. One item is a data-quality problem:
1. [#1960](https://github.com/modelcontextprotocol/registry/issues/1960) (low-to-medium severity). Two `ai.smithery/*` entries, all versions, point to retired `server.smithery.ai` endpoints. Smithery shut down its MCP Proxy, so the entries are dead and can mislead clients. The author says they own the underlying `kesslerio/attio-mcp-server`. No fix PR exists, and removal needs maintainer action. A second issue is how to handle deletion requests from a repo owner when the entries sit under a third-party namespace (`ai.smithery`).

## 6. Feature Requests & Roadmap Signals
- **RubyGems package type ([#1859](https://github.com/modelcontextprotocol/registry/pull/1859)).** It is a complete, documented PR that follows the contributing guide, so it is the most likely item to ship soon. That depends on maintainer review. This is my judgment, not something the data states.
- **Capability-request / discovery shape ([#1959](https://github.com/modelcontextprotocol/registry/issues/1959)).** It is a proposal framed as an extension. The roadmap treats advanced search as out of scope for the core, so near-term adoption in the official registry is unlikely. It is more likely to be discussed as a subregistry convention.

## 7. User Feedback Summary
- **Publishers** are hit by third-party shutdowns. When an intermediary like Smithery stops hosting, stale entries stay in the registry, and owners have no obvious self-service path to remove them ([#1960](https://github.com/modelcontextprotocol/registry/issues/1960)).
- **Language ecosystems** such as Ruby want first-class publishing without repackaging as OCI or MCPB ([#1859](https://github.com/modelcontextprotocol/registry/pull/1859)).
- **Agent builders** want task-oriented discovery beyond name matching ([#1959](https://github.com/modelcontextprotocol/registry/issues/1959)).

No satisfaction or dissatisfaction signals are visible, since there are no comments or reactions.

## 8. Backlog Watch
- [#1859](https://github.com/modelcontextprotocol/registry/pull/1859) has been open for about 25 days (since 2026-11-14) and needs a maintainer decision. It is a clear scoped feature with documentation to follow.
- [#1960](https://github.com/modelcontextprotocol/registry/issues/1960) needs a maintainer action and a policy decision on deleting entries under the `ai.smithery` namespace. The sooner it is handled, the sooner dead endpoints stop appearing in listings.
- [#1959](https://github.com/modelcontextprotocol/registry/issues/1959) is new. It needs triage on whether it belongs in core, in a subregistry spec, or in a separate repository.

The data covers only a 24-hour window, so the wider backlog can't be assessed from it.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Digest, 2026-12-09

Source: [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers). The data covers the last 24 hours. Comment counts came through as `undefined`, so "hot topics" below are based on recency and theme, not discussion volume.

## 1. Today's Overview
Activity is high and almost all of it is submissions. 216 PRs were updated in 24h (197 open, 19 merged or closed). There were no issues and no releases. This is a curated list, not a software project, so the work is people adding servers, and maintainers reviewing and closing them. Only 19 of 216 PRs (about 9%) were resolved, so the review queue keeps growing. PR numbers have reached #22270.

## 2. Releases
No new releases.

## 3. Project Progress
There was no code to merge, since the repo is a README list. The closed PRs show triage in action:
- [#21221](https://github.com/punkpeye/awesome-mcp-servers/pull/21221) (agent-killswitch, Security) and [#21222](https://github.com/punkpeye/awesome-mcp-servers/pull/21222) (agent-token-forensics, Monitoring) were closed. Both came from the same author and were opened 2026-11-30. The data doesn't give a reason.
- [#17247](https://github.com/punkpeye/awesome-mcp-servers/pull/17247) (ffmpeg-mcp-server, opened 2026-10-22) was closed. The author resubmitted it as [#22266](https://github.com/punkpeye/awesome-mcp-servers/pull/22266). This suggests the earlier PR was closed for a fixable reason, possibly the Glama backlink, which the new PR describes at length.
- [#14780](https://github.com/punkpeye/awesome-mcp-servers/pull/14780) (a wording fix for minia2a) was closed. It carried `duplicate` and `manual-review` labels.

The other 15 closed or merged PRs were not in the top-20 sample, so I can't describe them.

## 4. Community Hot Topics
Comment and reaction counts are unavailable, so none of these are ranked by discussion. These themes show up in today's new PRs:
- **Security and agent safety.** [#22269](https://github.com/punkpeye/awesome-mcp-servers/pull/22269) (PII de-identification), [#22261](https://github.com/punkpeye/awesome-mcp-servers/pull/22261) (verification and audit over x402), [#19640](https://github.com/punkpeye/awesome-mcp-servers/pull/19640) (forensics) and the two closed BlackBadHope PRs. The need is guardrails for autonomous agents.
- **Desktop and OS automation.** [#22262](https://github.com/punkpeye/awesome-mcp-servers/pull/22262) (Mac computer use), [#19885](https://github.com/punkpeye/awesome-mcp-servers/pull/19885) (screenshots, OCR and clipboard) and [#22270](https://github.com/punkpeye/awesome-mcp-servers/pull/22270) (demo-video recording).
- **Pay-per-call and x402 monetization.** [#21153](https://github.com/punkpeye/awesome-mcp-servers/pull/21153) (Nodetrail), [#22264](https://github.com/punkpeye/awesome-mcp-servers/pull/22264) (fetchanything) and #22261.
- **Memory and knowledge.** [#4010](https://github.com/punkpeye/awesome-mcp-servers/pull/4010) (Neural Memory) and [#22263](https://github.com/punkpeye/awesome-mcp-servers/pull/22263) (ANIMA).
- **Vertical niches.** Sports odds ([#22268](https://github.com/punkpeye/awesome-mcp-servers/pull/22268)), equity math ([#22260](https://github.com/punkpeye/awesome-mcp-servers/pull/22260)), marketing ([#22267](https://github.com/punkpeye/awesome-mcp-servers/pull/22267)), productivity ([#22265](https://github.com/punkpeye/awesome-mcp-servers/pull/22265)) and developer UI ([#21897](https://github.com/punkpeye/awesome-mcp-servers/pull/21897)).

## 5. Bugs & Stability
No issues were reported. The one maintenance signal is a merge conflict on [#4010](https://github.com/punkpeye/awesome-mcp-servers/pull/4010). The README is the main file every PR edits, so conflicts are likely to keep happening as alphabetical insertions collide.

## 6. Feature Requests & Roadmap Signals
No feature requests were filed. The PR labels show how the repo is run. Automated checks tag each PR with `has-emoji`, `valid-name`, `has-glama` or `missing-glama`, and there are also `duplicate`, `manual-review` and `merge-conflict` labels. Glama listing and backlink is a de facto requirement. Two of the top 20 PRs, [#22269](https://github.com/punkpeye/awesome-mcp-servers/pull/22269) and [#22263](https://github.com/punkpeye/awesome-mcp-servers/pull/22263), are labeled `missing-glama` and are likely to be blocked until they fix that.

## 7. User Feedback Summary
No direct feedback was posted. Contributors' choices show what they care about:
- They want their server in the list. Several PR bodies spell out Glama backlinks and alphabetical placement in detail, so the contribution rules are well known.
- A number of PRs carry the 🤖🤖🤖 marker, which suggests automated or agent-generated submissions. Examples are #22265, #19640, #17247 and #4010. That adds to the review load.
- Resubmission after closure (#17247 to #22266) shows contributors will work through the process.

## 8. Backlog Watch
- [#4010](https://github.com/punkpeye/awesome-mcp-servers/pull/4010), Neural Memory. It was opened 2026-04-02 and has a merge conflict. It needs the author to rebase or a maintainer decision, and it is the oldest open item in the sample.
- [#19640](https://github.com/punkpeye/awesome-mcp-servers/pull/19640) (opened 2026-11-16), [#19885](https://github.com/punkpeye/awesome-mcp-servers/pull/19885) (2026-11-18) and [#21153](https://github.com/punkpeye/awesome-mcp-servers/pull/21153) (2026-11-29) have been open for 10 to 23 days.
- The 197 open PRs against 19 resolved today is the main health concern. Throughput looks lower than intake.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Digest — 2026-12-09

## 1. Today's Overview
Activity is high but almost entirely submission traffic. 50 PRs were updated in 24h (46 open, 4 merged or closed), against 1 updated issue and 0 releases. Nearly every PR is a new remote MCP server entry (`type: remote`). That points to a shift from containerized servers toward hosted endpoints. Maintainer throughput looks like the bottleneck: the one issue is a request for maintainers to approve stalled workflows, and several PRs from September to November are still open. The data shows no merges of new servers and no bug reports.

## 2. Releases
No new releases.

## 3. Project Progress
The data lists no merged PRs. The 4 merged/closed PRs in the window are closures, and the shown ones are:
- [#5051](https://github.com/docker/mcp-registry/pull/5051) Add SSL Certificate Check remote server — closed, opened 2026-09-10.
- [#8370](https://github.com/docker/mcp-registry/pull/8370) Add Arakhne (remote) — closed, opened 2026-12-07. It looks like a duplicate of [#8456](https://github.com/docker/mcp-registry/pull/8456), which has the same endpoint and was opened the next day by a different author.

I can't tell from the data whether #5051 was merged or rejected. No feature or fix work is visible beyond catalog submissions.

## 4. Community Hot Topics
Comment counts are undefined for all PRs, so there is no engagement signal. Items to note:
- [#8443](https://github.com/docker/mcp-registry/issues/8443): the only issue. It asks maintainers to approve 13 remote MCP submissions after GitHub Actions approval expired, including [#8212](https://github.com/docker/mcp-registry/pull/8212). The need is a predictable review path for first-time contributors, whose workflows require manual maintainer approval and expire.
- Commerce, marketing and growth servers: [#8466](https://github.com/docker/mcp-registry/pull/8466) Homelo, [#8465](https://github.com/docker/mcp-registry/pull/8465) Sherpa, [#8464](https://github.com/docker/mcp-registry/pull/8464) MiyoLink, [#8468](https://github.com/docker/mcp-registry/pull/8468) Markan.
- Data and scraping: [#8463](https://github.com/docker/mcp-registry/pull/8463) ZenRows.
- Crypto and security: [#8445](https://github.com/docker/mcp-registry/pull/8445) Crypto Swap No KYC, [#8467](https://github.com/docker/mcp-registry/pull/8467) NixGuard, [#7921](https://github.com/docker/mcp-registry/pull/7921) Nodetrail.
- Productivity: [#8457](https://github.com/docker/mcp-registry/pull/8457) Septena, [#8459](https://github.com/docker/mcp-registry/pull/8459) ThingWeave, [#8462](https://github.com/docker/mcp-registry/pull/8462) Retenu.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported. The main operational problem is CI and security-review workflow approvals expiring before a maintainer acts ([#8443](https://github.com/docker/mcp-registry/issues/8443)). Per the issue, 12 earlier submissions expired on December 8. No fix PR is visible.

Other risks:
- Duplicate submissions ([#8370](https://github.com/docker/mcp-registry/pull/8370) and [#8456](https://github.com/docker/mcp-registry/pull/8456)).
- Servers with no public repo or no auth, such as [#8458](https://github.com/docker/mcp-registry/pull/8458), which needs no auth to list 30 tools. These need security review.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests. Signals from the submissions:
- Remote servers using Streamable HTTP with OAuth 2.1 and dynamic client registration are now common (for example [#8460](https://github.com/docker/mcp-registry/pull/8460) Stridee, [#8465](https://github.com/docker/mcp-registry/pull/8465) Sherpa, [#8466](https://github.com/docker/mcp-registry/pull/8466) Homelo).
- Several submissions cite the official MCP Registry listing, such as `app.homelo/homelo` and `in.arakhne/mcp`. Cross-registry sync or an automated intake path is a plausible next step.
- Contributors want a way to skip repeated manual workflow approval. This is a prediction from [#8443](https://github.com/docker/mcp-registry/issues/8443), not a stated request.

## 7. User Feedback Summary
- Contributors are frustrated that approvals expire without a maintainer response. [#8443](https://github.com/docker/mcp-registry/issues/8443) says workflows for 12 earlier submissions expired on 2026-12-08.
- The submitters are mostly vendors listing their own hosted products. Few come with a source repo; several say "n/a" or "none". The registry is being used for distribution of hosted services, not self-hosted containers.
- There is no feedback on the registry's quality or on server behavior.

## 8. Backlog Watch
Open PRs that still show activity after weeks:
- [#5103](https://github.com/docker/mcp-registry/pull/5103) Pageree — opened 2026-09-15, about 12 weeks old.
- [#5319](https://github.com/docker/mcp-registry/pull/5319) PixelDojo — opened 2026-09-30.
- [#6089](https://github.com/docker/mcp-registry/pull/6089) Flowmingo — opened 2026-10-25.
- [#7759](https://github.com/docker/mcp-registry/pull/7759) AlertHub — opened 2026-11-26.
- [#7921](https://github.com/docker/mcp-registry/pull/7921) Nodetrail — opened 2026-11-29.
- [#8212](https://github.com/docker/mcp-registry/pull/8212) Katalizator Sukcesu — pending workflow approval, per [#8443](https://github.com/docker/mcp-registry/issues/8443).

Recommended action: batch-approve workflows for pending first-time contributors, and close duplicates. Also consider a longer approval window or an automated pre-check.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (Official) Digest, 2026-12-09

## 1. Today's Overview
Activity is moderate and concentrated. The 2 issues and 23 PRs updated in the last 24h are mostly maintainer-driven. One contributor, `mhegazy`, authored about 10 of the 23 PRs, all hardening the `security-guidance` plugin. There were no new releases. 10 PRs were closed, including several stale automated SHA bumps. Only 2 issues were active, and both are older reports with continuing discussion. Community engagement is low: no PR had visible comments, and no issue had more than 8.

## 2. Releases
No new releases.

## 3. Project Progress
**Closed or merged in the window (10 PRs):**
- **Marketplace housekeeping:**
  - [#7277](https://github.com/anthropics/claude-plugins-official/pull/7277) (closed) proposed a README clarification that the repo hosts Anthropic's own plugins. It pointed to claude.ai/plugins for the full list and claude.ai/directory/manage for submissions.
  - [#7334](https://github.com/anthropics/claude-plugins-official/pull/7334) (open) removes five entries from `marketplace.json`. This suggests pruning is under way.
- **Stale automated bump PRs closed:**
  - [#6866](https://github.com/anthropics/claude-plugins-official/pull/6866) (aws-agents, opened Oct 23)
  - [#6715](https://github.com/anthropics/claude-plugins-official/pull/6715) (aws-agents-for-devsecops, opened Oct 16)
  - [#6552](https://github.com/anthropics/claude-plugins-official/pull/6552) (aws-data-analytics, opened Oct 13)
  - [#7220](https://github.com/anthropics/claude-plugins-official/pull/7220) (figma, opened Nov 25)
  - These were probably closed during the cleanup. The data doesn't say whether they were merged or just closed.
- **`security-guidance` PRs closed on the day they were opened (Dec 7):**
  - [#7325](https://github.com/anthropics/claude-plugins-official/pull/7325): stricter sign-in selection for reviews.
  - [#7328](https://github.com/anthropics/claude-plugins-official/pull/7328): keep a turn's edits when git fails.
  - [#7324](https://github.com/anthropics/claude-plugins-official/pull/7324): skip more repositories with unusual settings.
  - The data doesn't show whether these were merged or abandoned.

## 4. Community Hot Topics
- **[#1158](https://github.com/anthropics/claude-plugins-official/issues/1158) Telegram forum topics support:** 8 comments, the most of any item. It was opened in March 2026 and is still active. The plugin ignores `message_thread_id`, so in forum supergroups it can't route replies to the right topic. Users want to run agents in topic-based Telegram workspaces.
- **[#6963](https://github.com/anthropics/claude-plugins-official/issues/6963) `remember` pinned to an outdated version:** 6 comments and 1 👍. Users want marketplace pins to follow upstream fixes.
- No PR shows comment counts. Review activity is probably in-line or internal.

## 5. Bugs & Stability
Ranked by severity:
1. **[#6963](https://github.com/anthropics/claude-plugins-official/issues/6963), `remember` hangs on Windows.** The marketplace pins v0.43.1. In that version, PostToolUse hooks hang until the 600 s timeout on Windows with Git Bash. Upstream fixed this in v0.43.2 (Oct 18), and v0.44.1 is now the latest. The issue has been open since Oct 31 and no fix PR is visible in the data.
2. **`security-guidance` robustness fixes, all open:**
   - [#7151](https://github.com/anthropics/claude-plugins-official/pull/7151): a non-numeric setting such as `MAX_DIFF_FILES=` raises `ValueError`, and every hook then exits 1.
   - [#7142](https://github.com/anthropics/claude-plugins-official/pull/7142): Python is started twice per hook on Windows.
   - [#7308](https://github.com/anthropics/claude-plugins-official/pull/7308): concurrent reviews on Windows can overwrite rows in `.git/sg-reviewed-shas`.
   - [#7300](https://github.com/anthropics/claude-plugins-official/pull/7300): an interrupted SessionStart hook can delete a working Agent SDK install.
   - [#7320](https://github.com/anthropics/claude-plugins-official/pull/7320): an amended commit whose original review failed gets skipped at push.
   - [#7321](https://github.com/anthropics/claude-plugins-official/pull/7321): SHA-256 repositories cause repeat reviews.
   - [#7323](https://github.com/anthropics/claude-plugins-official/pull/7323): hooks can trigger automatic git maintenance in partial clones.

Windows reliability is a recurring theme in both the issue and the PRs.

## 6. Feature Requests & Roadmap Signals
- **Telegram forum topics** ([#1158](https://github.com/anthropics/claude-plugins-official/issues/1158)): the request is clear and the issue is still being discussed, but it is eight months old. The data shows no linked PR, so a near-term release looks unlikely.
- **`security-guidance` enhancements:**
  - [#7333](https://github.com/anthropics/claude-plugins-official/pull/7333) adds a Claude Approvals policy for the plugin.
  - [#7319](https://github.com/anthropics/claude-plugins-official/pull/7319) excludes files stored encrypted (git-crypt, Ansible Vault, age, PGP) from the turn review.
  - [#7303](https://github.com/anthropics/claude-plugins-official/pull/7303) adds two review checks, for unauthenticated private-bucket streaming routes and for flag injection.
  - These are the most likely items in the next plugin update.
- **Pending SHA bump:** [#7284](https://github.com/anthropics/claude-plugins-official/pull/7284) (planetscale) is open.

## 7. User Feedback Summary
- Windows users have the clearest pain points: hung hooks in `remember` and several `security-guidance` problems (double Python launches, record overwrites).
- Users expect marketplace pins to track upstream fixes. A two-month lag (#6963) is a trust issue.
- Telegram users running forum-style supergroups can't use the plugin properly.
- The data has no explicit satisfaction signals. Reactions are minimal (one 👍 in total).

## 8. Backlog Watch
- **[#6963](https://github.com/anthropics/claude-plugins-official/issues/6963):** a Windows hang with a known upstream fix. It needs a pin bump to v0.44.1 (or at least v0.43.2).
- **[#1158](https://github.com/anthropics/claude-plugins-official/issues/1158):** open about 8 months, with no maintainer resolution visible.
- **Open `security-guidance` PRs:** #7142 and #7151 date from Nov 16–17 and are still unmerged. Another 8 or so were opened Dec 5–7, so review capacity may become a bottleneck.
- **[#7284](https://github.com/anthropics/claude-plugins-official/pull/7284):** an automated bump open since Dec 4.
- **Bot SHA-bump PRs:** the older ones sat for 1–2 months before closing. That suggests the automation produces PRs faster than maintainers act on them.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code — Project Digest (2026-12-09)

## 1. Today's Overview
Activity is very low. Two issues were updated in the last 24h and there were no PRs or releases. One issue is a resource submission that passed validation and is still open (#3604). The other is a closed request about a blocked fork PR (#3471). The repo is a curated list, so the traffic is submissions and housekeeping, not bugs or features. The low volume points to a quiet day. It doesn't show a problem with project health.

## 2. Releases
None. There were no new releases.

## 3. Project Progress
- No PRs were merged or closed today.
- [#3471](https://github.com/hesreallyhim/awesome-claude-code/issues/3471) was closed. It was a request to link the canonical [taskade/awesome-vibe-coding](https://github.com/taskade/awesome-vibe-coding) list (350+ entries, CC BY 4.0). The author could not open a PR because the repo uses `collaborators_only`. The closure was a maintainer triage decision, and the data doesn't say whether the link was added.

## 4. Community Hot Topics
Engagement is minimal. No item has reactions, and only one has a comment.
- [#3604](https://github.com/hesreallyhim/awesome-claude-code/issues/3604) — *ReelStyles Free: video style kits for Claude Code* (1 comment, 0 👍). It is a resource submission in the Creative Media category, with the labels `validation-passed` and `resource-submission`. It shows continued interest in media-creation plugins. The submission template and automated validation appear to be working as intended.
- [#3471](https://github.com/hesreallyhim/awesome-claude-code/issues/3471) — 0 comments. It shows that contributors who are blocked from opening PRs fall back on issues.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported today. No fix PRs are needed.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests. One process signal does appear. #3471 shows a gap for external list maintainers who want cross-linking when PRs are restricted to collaborators. I can't predict a change to the contribution policy from one data point. The existing resource-submission issue flow is the supported path.

## 7. User Feedback Summary
- Contributors follow the issue-based submission flow, and automated validation (`validation-passed`) gives them quick feedback.
- The `collaborators_only` PR policy causes friction for outside contributors with ready branches, as in #3471.
- There are no satisfaction or dissatisfaction signals beyond that, and the sample is too small to generalize.

## 8. Backlog Watch
- [#3604](https://github.com/hesreallyhim/awesome-claude-code/issues/3604) has been open since 2026-11-11, about four weeks. It has passed validation but is awaiting maintainer review or merge into the list. It is the main item that needs maintainer attention.
- The data covers only the last 24h, so I can't judge the wider backlog. A check of older open submissions with `validation-passed` is worth doing, because validated items may be waiting on manual approval.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Project Digest — 2026-12-09

## 1. Today's Overview
Awesome Agent Skills (VoltAgent/awesome-agent-skills) saw a burst of contributor activity in the last 24h. 19 PRs were updated and all 19 are open. There were no issues, no releases and no merges or closures. The project works as a curated list, so almost all traffic is "add a skill" submissions. Activity is high on the intake side. Maintainer throughput looks like the bottleneck, since nothing was merged today.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today, so no listing changes landed. One PR is a maintenance change to an existing entry:
- [#1617](https://github.com/VoltAgent/awesome-agent-skills/pull/1617) repoints the Kane CLI entry in the "Skills by TestMu AI" section to its canonical home (LambdaTest/kane-cli). It also renames the entry from `kanecli-skill` to `kane-cli`. The author says the old copy lacks real-device runs, evidence packs and coverage.

## 4. Community Hot Topics
Comment and reaction counts are 0 or undefined across all PRs, so no item stands out by engagement. Grouping the submissions by theme shows what contributors want listed:

- **Vendor and official skills.** These come from companies that publish skills for their own products.
  - [#1629](https://github.com/VoltAgent/awesome-agent-skills/pull/1629): PostgresAI's official PostgreSQL 17-19 skills, Apache-2.0.
  - [#1612](https://github.com/VoltAgent/awesome-agent-skills/pull/1612): Quicknode `build-web3`.
  - [#1623](https://github.com/VoltAgent/awesome-agent-skills/pull/1623): Marci, paired with a remote MCP server.
  - [#1624](https://github.com/VoltAgent/awesome-agent-skills/pull/1624): IMBA wallet agent.
- **Productivity and document tooling.**
  - [#1627](https://github.com/VoltAgent/awesome-agent-skills/pull/1627): humanpen, which rewrites DOCX/PPTX files.
  - [#1625](https://github.com/VoltAgent/awesome-agent-skills/pull/1625): unraster, image to editable PPTX.
  - [#1622](https://github.com/VoltAgent/awesome-agent-skills/pull/1622): coordinator, a multi-lane workflow that runs one worker and one branch per lane.
  - [#1621](https://github.com/VoltAgent/awesome-agent-skills/pull/1621): tweakidea, which scores startup ideas using parallel subagents.
- **Dev, testing and security.**
  - [#1604](https://github.com/VoltAgent/awesome-agent-skills/pull/1604): 57blocks `ai-security-audit`.
  - [#1614](https://github.com/VoltAgent/awesome-agent-skills/pull/1614): lusor-ai skills for phone agents.
  - [#1613](https://github.com/VoltAgent/awesome-agent-skills/pull/1613): Three.js skills with Mint MCP.
  - [#1611](https://github.com/VoltAgent/awesome-agent-skills/pull/1611): Master Suite.
- **Specialized domains.**
  - [#1619](https://github.com/VoltAgent/awesome-agent-skills/pull/1619): 27 embedded and hardware engineering skills.
  - [#1620](https://github.com/VoltAgent/awesome-agent-skills/pull/1620): n8n automation.
  - [#1618](https://github.com/VoltAgent/awesome-agent-skills/pull/1618): flop-agent-autopilot.
- **Context engineering and other.**
  - [#1628](https://github.com/VoltAgent/awesome-agent-skills/pull/1628): Luci-skills, 17 skills.
  - [#1626](https://github.com/VoltAgent/awesome-agent-skills/pull/1626): Claude Desktop CN toolkit.
  - [#1616](https://github.com/VoltAgent/awesome-agent-skills/pull/1616): ouba-classmate.

**Underlying needs:**
- Vendors treat the list as a distribution channel for their skills.
- Several PRs cite star counts, licenses, install commands (`npx skills add ...`) and multi-host support (Claude Code, Codex, Cursor), which suggests contributors are meeting the CONTRIBUTING.md criteria.

## 5. Bugs & Stability
No issues or bug reports today. Two PRs raise possible content-quality concerns for maintainers:
- [#1617](https://github.com/VoltAgent/awesome-agent-skills/pull/1617) fixes a stale link that points at an outdated copy of a skill.
- [#1626](https://github.com/VoltAgent/awesome-agent-skills/pull/1626) is a security-adjacent toolkit (signature verification, gateway policies). It should get a closer review before it is listed.

## 6. Feature Requests & Roadmap Signals
No feature requests were filed. Indirect signals from the submissions:
- Section demand is skewed to Community Skills → Productivity and Collaboration, Development and Testing, and Specialized Domains.
- Skills that bundle an MCP server, such as Marci and flop-agent-autopilot, are becoming common. The maintainers may want to add a way to flag or categorize them.
- Entries are written to fit CONTRIBUTING.md's short-description rule (for example, a "9-word description"). This implies the rule is enforced or at least well known.

## 7. User Feedback Summary
No direct feedback today because there are no issues or comments. The PR text suggests contributors want visibility for their skills, with affiliation disclosures (#1604, #1613, #1627). They also want listings to point to current, canonical repos (#1617). Some PRs show signs of AI-assisted authoring ("Generated with Claude", "Made with Cursor"). Maintainers may want to check submissions for quality and for promotional or duplicate entries.

## 8. Backlog Watch
- All 19 PRs are open with no comments, so none have had maintainer feedback yet.
- The oldest in this window is [#1604](https://github.com/VoltAgent/awesome-agent-skills/pull/1604), created 2026-12-07 and updated 2026-12-08. The #1605–#1610 range is absent from this data, so those items may be older, already handled, or not updated today.
- PR numbers span #1611–#1629, which is about 19 submissions in roughly two days. If merging doesn't keep pace, the queue will grow.
- Suggested priorities for maintainers:
  - Merge the maintenance fix [#1617](https://github.com/VoltAgent/awesome-agent-skills/pull/1617).
  - Triage the official vendor submissions, starting with [#1629](https://github.com/VoltAgent/awesome-agent-skills/pull/1629).
  - Vet the lower-signal entries and the ones with unverified usage claims.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*