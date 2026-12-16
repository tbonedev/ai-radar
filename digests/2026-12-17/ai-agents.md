# MCP Ecosystem Digest 2026-12-17

> Issues: 6 | PRs: 0 | Projects covered: 7 | Generated: 2026-12-16 17:45 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest — 2026-12-17

## 1. Today's Overview
Activity is low-to-moderate and concentrated in a single stream. Six issues were updated in the last 24h (5 open, 1 closed), with no PRs and no releases. Five of the six issues were filed on 2026-12-16 by one reporter (MicroMilo). They are detailed bug reports against the `filesystem` and `git` reference servers, which looks like a systematic audit. With zero PR activity, none of these bugs currently has a fix in flight. The one closed issue is a security follow-up on filesystem path handling.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed in the last 24h.

The one closure is Issue [#5260](https://github.com/modelcontextprotocol/servers/issues/5260) (`filesystem: close the parent-directory swap on Windows`), opened by cliffhall on 2026-10-25 and closed on 2026-12-16. It is a follow-up to advisory GHSA-53mr-w429-c597 (#5257). The earlier fix (#5237, `@modelcontextprotocol/server-filesystem` 2.0.1) closed the parent-directory swap race on Linux and macOS only. Closing it suggests the Windows gap has been addressed. The data doesn't say which change resolved it, so check the linked commit or PR.

## 4. Community Hot Topics
Discussion volume is small:
- [#5260](https://github.com/modelcontextprotocol/servers/issues/5260) has 5 comments, the most of the batch. It is a security hardening issue marked `bug`, `server-filesystem` and `v2`. The need is cross-platform parity for TOCTOU/symlink-swap protections.
- [#5976](https://github.com/modelcontextprotocol/servers/issues/5976) has 2 comments. `move_file` dereferences a symlink source. It is the only new report with any engagement.
- The other four issues (#5975, #5974, #5973, #5972) have no comments or reactions yet. No issue has any 👍.

The shared theme is that the reference servers' behavior diverges from the native semantics of the tools they wrap (`git`, POSIX file operations), and that tool annotations such as `destructiveHint: false` can be inaccurate.

## 5. Bugs & Stability
Ranked by my estimate of severity. No issue has a linked fix PR.

1. **[#5972](https://github.com/modelcontextprotocol/servers/issues/5972) git_checkout silently discards uncommitted edits.** If a tracked file is named `<hex>-dirty`, the name is treated as a pathspec. The tool reports a branch switch but overwrites local changes. This is data loss. It also contradicts the tool's `destructiveHint: false`. The trigger is niche.
2. **[#5976](https://github.com/modelcontextprotocol/servers/issues/5976) move_file dereferences a symlink source.** The target is renamed and the source path is left as a broken symlink. This can affect files outside the intended link location. It also sits in the same symlink-handling area as the security work in #5260. Whether it escapes the allowed directories isn't clear from the summary.
3. **[#5974](https://github.com/modelcontextprotocol/servers/issues/5974) git_create_branch accepts the reserved name `HEAD`.** This creates `refs/heads/HEAD` and hijacks later `git_checkout` and `git_merge` calls. It is a validation gap in how the tool delegates to GitPython.
4. **[#5973](https://github.com/modelcontextprotocol/servers/issues/5973) git_reset leaves MERGE_HEAD/CHERRY_PICK_HEAD intact.** A later `git_commit` with nothing staged records an unintended merge commit. It is a correctness and history-integrity problem.
5. **[#5975](https://github.com/modelcontextprotocol/servers/issues/5975) edit_file reindentLine multiplies space indentation.** This happens when `oldText` mixes a tab and spaces. It corrupts file formatting, not data. It is lower severity but easy to hit.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests today. All items are defect reports. Likely near-term work is:
- A hardening pass on the `git` server: ref-name validation and parity with native `git reset` and `git checkout`.
- Symlink semantics in `filesystem`. Maintainers already tag related work `v2`, so these fixes may be bundled there.

These are my inferences. No maintainer has committed to a schedule.

## 7. User Feedback Summary
The feedback comes from one reporter doing detailed, reproducible analysis, not from broad end-user input. The pain points:
- Tools whose behavior differs from the `git` or filesystem commands they appear to wrap.
- Safety annotations (`destructiveHint: false`) that don't match actual behavior. This matters because agents rely on them.
- Edge-case input handling (reserved ref names, odd filenames, mixed indentation) that can produce silent, incorrect results.

Nothing in today's data shows user satisfaction or dissatisfaction beyond these reports.

## 8. Backlog Watch
- **Maintainer triage is needed on the five open issues from 2026-12-16** ([#5972](https://github.com/modelcontextprotocol/servers/issues/5972), [#5973](https://github.com/modelcontextprotocol/servers/issues/5973), [#5974](https://github.com/modelcontextprotocol/servers/issues/5974), [#5975](https://github.com/modelcontextprotocol/servers/issues/5975), [#5976](https://github.com/modelcontextprotocol/servers/issues/5976)). They are only a day old, but #5972 (data loss) merits early attention. Four of the five have no maintainer response.
- **#5260 took about 7 weeks to close** (2026-10-25 to 2026-12-16). Security follow-ups on filesystem path handling should stay a priority, and #5976 is closely related.
- The data covers only 24h, so I can't assess older stale issues or PRs. This digest doesn't cover them.

**Health assessment:** Maintenance is steady and the reports are high quality. The open concern is zero PR throughput in the window against five new, unaddressed bugs.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: MCP and Claude Ecosystem, 2026-12-17

Data caveat: comment counts are `undefined` for the three curated-list and registry repos, so engagement can't be ranked there. Health scores are my own 1–10 estimates from the digests, not measured values.

## 1. Ecosystem Overview
The seven projects cover the MCP and Claude-extension supply chain. They split into reference code (MCP Servers), registries and catalogs (MCP Registry, Docker MCP Registry), curated lists (Awesome MCP Servers, Awesome Claude Code, Awesome Agent Skills), and a first-party plugin directory (Claude Plugins). Submission intake is very high: 208 PRs touched in one day on Awesome MCP Servers and 50 on Docker MCP Registry. Maintainer review and merge throughput is the common bottleneck. Trust, safety and moderation are the dominant engineering themes, covering malware sweeps, security scans, destructive-action hints and Verified-org policy. Remote, hosted and paid servers are displacing local-only ones.

## 2. Activity Comparison

| Project | Issues updated | PRs updated | Release | Health (est.) | Note |
|---|---|---|---|---|---|
| MCP Servers | 6 (5 open) | 0 | None | 6/10 | 5 new bugs, no fix PRs |
| MCP Registry | 3 | 5 (3 closed same day) | v1.8.34 | 9/10 | v1.8.33 and v1.8.34 about a day apart |
| Awesome MCP Servers | 0 | 208 (196 open) | None | 6/10 | About 6% closed or merged |
| Docker MCP Registry | 0 | 50 (47 open) | None | 6/10 | Review is the bottleneck |
| Claude Plugins (official) | 7 | 6 (5 closed) | None (2.0.27 bump pending) | 7.5/10 | 2 spam issues, #7024 unresolved |
| Awesome Claude Code | 36 (28 open) | 0 | None | 6.5/10 | About 25 submissions in 2 days, no merges visible |
| Awesome Agent Skills | 0 | 8 (all open) | None | 6/10 | No maintainer comments |

## 3. MCP Servers' Position
**Advantages**
- It is the reference implementation, so its behavior sets expectations for every downstream server.
- It has high-quality, reproducible bug reports: 5 detailed ones from one reporter in a day.
- Security follow-up is active. #5260 (Windows parent-directory swap, GHSA-53mr-w429-c597) closed after about 7 weeks.

**Technical approach**
- It is a code-bearing project (`filesystem`, `git`). The registries and lists catalog servers and do not run them.
- Its bugs are semantic mismatches with native tools: `git_reset` leaves MERGE_HEAD, `move_file` follows symlinks, and `git_checkout` discards edits. The Registry's problems are operational (sweep budgets, duplicate alerts).

**Community size**
- It is small by 24h activity: 6 issues and 0 PRs, against 208 PRs on Awesome MCP Servers and 50 on Docker MCP Registry. That is expected, because it is a maintained reference and not an intake surface.
- Weakness: no PR throughput against 5 open bugs, including one with data loss (#5972, which contradicts `destructiveHint: false`).
- Registry maintainers shipped a fix (#2009) within hours of its problem. MCP Servers has no comparable fix velocity today.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| Trust and safety metadata | MCP Servers, MCP Registry, Awesome MCP Servers, Claude Plugins | Accurate `destructiveHint` (#5972). Security-scan receipts (#1273/#1404). A money-movement flag (#1977). Malware sweeps (#2009–#2011). Verified-org rules (#7024). Security-themed submissions (stackguard, isMalicious, Certi4). |
| Filesystem and symlink safety | MCP Servers, Awesome MCP Servers | TOCTOU and symlink semantics (#5260, #5976). Zero-egress, read-only and local-only defaults in submissions. |
| Automated validation and gating | Registry, Awesome MCP Servers, Awesome Claude Code, Docker | Label checks (`missing-glama`, `validation-passed`), tools.json and dynamic discovery checks. Possible false negatives on the Glama backlink. |
| Remote, hosted and OAuth servers | Docker, Awesome MCP Servers, Registry | Streamable-HTTP entries, OAuth and Bearer auth, pay-per-call pricing, the `non-github-url` label. |
| Agent orchestration, memory and observability | Awesome Claude Code, Agent Skills, Docker, Awesome MCP Servers | Multi-session coordination, session monitors, persistent memory (ClickHouse Loom, AIPCS, Cairnmind). |
| Multi-agent workflow noise | Claude Plugins | Reviewer loops (#7377) with a dozen sessions on one checkout. |

## 5. Differentiation Analysis

| Project | Focus | Target users | Architecture |
|---|---|---|---|
| MCP Servers | Reference server code | Server implementers, agent hosts | Code (TypeScript and Python/GitPython) |
| MCP Registry | Official publishing and discovery | Publishers, catalog consumers | Hosted service with moderation sweeps every 8h, `_meta` extensions |
| Docker MCP Registry | Container and remote catalog | Docker Desktop users, vendors | YAML and PR-based submission, mix of images and remote entries |
| Awesome MCP Servers | Broad curated list | Everyone, including crypto and finance | README list with bot-labelled PRs, Glama backlink required |
| Claude Plugins | First-party plugin directory | Plugin authors, security-conscious teams | Plugins with versioned releases, Verified-org gating |
| Awesome Claude Code | Claude Code resources | Claude Code power users | Issue-based submission with a validation bot |
| Awesome Agent Skills | SKILL.md skills | Skill authors and vendors | PR-based list with CONTRIBUTING rules |

Awesome Agent Skills may still redirect from the legacy name `claude-code-skills`. The PR URLs in its data point there.

## 6. Community Momentum & Maturity
- **Rapid intake (high volume, low merge visibility):** Awesome MCP Servers (208 PRs), Docker MCP Registry (50), Awesome Claude Code (36 issues).
- **Rapidly iterating (maintainer-driven):** MCP Registry (two releases in about a day) and Claude Plugins (`security-guidance` has a 2.0.27 bump pending).
- **Stabilizing or under-resourced:** MCP Servers (reference code, 0 PRs against 5 open bugs) and Awesome Agent Skills (8 PRs open with no maintainer comments).
- **Aging backlog:** Registry PR #1404 (about 5.5 months), Claude Plugins #7024 (about 6 weeks, 50 comments), and Docker PR #4547 (about 5 months). The 24h windows can't show full backlog size.

## 7. Trend Signals
1. **Trust metadata is becoming infrastructure.** Scan receipts, money-movement flags, Verified-org gating and malware sweeps point the same way. Agent developers should expect registries to expose machine-readable risk signals, and should not rely on README claims.
2. **Tool annotations can't be trusted yet.** `destructiveHint: false` on `git_checkout` is wrong in at least one case (#5972). Agent hosts should apply their own confirmation policy and not rely on server hints.
3. **Remote and commercial servers are growing.** OAuth, pay-per-call and escrow entries dominate recent submissions. That brings key management, pricing metadata and endpoint durability concerns (for example the `workers.dev` endpoint in #9005).
4. **Multi-agent operation is the main pain.** Review loops, session coordination and memory tools show up in Claude Plugins, Awesome Claude Code and the skills list. Dedup and baseline-aware tooling will matter.
5. **Provider-neutral use is emerging.** A DeepSeek quickstart and multi-model panels appear in Awesome Claude Code (#4085, #4102).
6. **Curation capacity is the scaling limit.** Volume is growing faster than review in every list-style repo. Automated gating is helping (many `validation-passed` labels), but it needs tuning for false negatives.

**Recommendation:** Prefer registry-backed servers with scan metadata where available. Treat reference-server annotations as advisory, and watch #5972, #5976 and #1404 for fixes.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry (Official) Digest — 2026-12-17

## 1. Today's Overview
The registry saw moderate, maintainer-driven activity in the last 24h: 3 issues and 5 PRs updated, plus one new release (v1.8.34). Three PRs (#2009, #2010, #2011) were all opened and closed on 2026-12-16 by @rdimitrov. They are part of a fast-moving effort on malware and moderation sweeps. Community activity centers on two long-running proposals about registry metadata (security scans and money-movement flags) and one new UI bug. Project health looks good: release cadence is fast, with v1.8.33 and v1.8.34 landing within about a day. Community PRs are slower to get review.

## 2. Releases
**[v1.8.34](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.34)**. The release notes are truncated in the data, so this covers only what is visible:
- Promotes registry v1.8.33 in moderation preview mode (PR #2006).
- Runs complete production registry sweeps every eight hours (PR #2007).
- Isolates oversized sweep groups (the notes are cut off here, but this matches PR #2009).

No breaking changes or migration notes appear in the visible text. Operators should note the new eight-hour sweep schedule. Moderation is still in *preview* mode with enforcement disabled (see PR #2010).

## 3. Project Progress
All three closed PRs are from @rdimitrov and focus on moderation and sweep infrastructure:
- **[#2009](https://github.com/modelcontextprotocol/registry/pull/2009): Isolate oversized sweep groups for admin approval and batch package rechecks.** Hundreds of versions of one project could exhaust the signed sweep verification budget and block unrelated decisions. Cleanup proposals are now counted per server and package. Groups over 20 holds, 100 edits or 10 (the rest is truncated) need manual approval.
- **[#2010](https://github.com/modelcontextprotocol/registry/pull/2010): Promote v1.8.34 in moderation preview mode.** The only config change is the production image tag. The eight-hour schedule, signed preview delivery and disabled enforcement settings stay as they were.
- **[#2011](https://github.com/modelcontextprotocol/registry/pull/2011): Keep hosted registry malware and moderation alerts in production.** Staging validates against weekly production snapshots. It can rediscover entries that production already removed, which sends duplicate alerts to the same operators. The staging command now disables Cloud Monitoring policies labelled `managed_by=registry-malware-monitoring`.

Taken together, these show the registry is hardening its automated malware and moderation pipeline, and a fix PR (#2009) shipped within hours of the problem.

## 4. Community Hot Topics
- **[#1273](https://github.com/modelcontextprotocol/registry/issues/1273): optional security scan metadata field** (15 comments, open since 2026-05-09). It is the most discussed item. The need is for users to see whether a server has been scanned by community tools, and with what result. The design has converged on a narrow v1, and PR [#1404](https://github.com/modelcontextprotocol/registry/pull/1404) implements it as an optional `_meta` "security-scan receipt" extension.
- **[#1977](https://github.com/modelcontextprotocol/registry/issues/1977): publisher field for whether a server can move money** (9 comments). The author runs AgentRadar, a map of 931 finance MCP servers. They currently infer this capability from READMEs and docs. The underlying need is a machine-readable trust and risk signal for payment-capable servers.

Both threads ask for structured trust and safety metadata in registry records. This fits the maintainers' own focus on moderation.

## 5. Bugs & Stability
1. **[#2008](https://github.com/modelcontextprotocol/registry/issues/2008): web UI blocks valid HTTPS icons on server cards** (open, 0 comments). It was seen on production v1.8.33 in Chromium. The impact is cosmetic and affects the UI only. No fix PR is linked yet.
2. The duplicate alerts fixed in #2011 and the sweep-budget exhaustion fixed in #2009 were operational problems. Both are resolved.

No crashes or API regressions were reported.

## 6. Feature Requests & Roadmap Signals
- **Security-scan receipt (#1273 / #1404):** most likely to ship next. It has a converged design, an implementation PR, and an optional, low-risk shape. It was last updated 2026-12-15.
- **Money-movement publisher field (#1977):** still at the proposal stage. It is newer and has had less design convergence. It could follow the same `_meta` extension pattern as #1404.
- **Search with spaces for hyphenated names ([#1956](https://github.com/modelcontextprotocol/registry/pull/1956)):** a small UX fix with a clear scope. It could land soon if someone reviews it.

## 7. User Feedback Summary
- Visitors expect to type the words shown on a server card and find it. For example, "before build" returns zero results, but "before-build" works (#1956).
- Icons that should render are blocked in the UI (#2008).
- Ecosystem tooling authors want structured trust signals instead of scraping docs (#1273, #1977).
- Registry operators want fewer duplicate alerts and more predictable sweeps (#2009, #2011).

## 8. Backlog Watch
- **[PR #1404](https://github.com/modelcontextprotocol/registry/pull/1404)** has been open since 2026-06-29, about 5.5 months. It resolves a well-discussed issue and needs a maintainer decision.
- **[Issue #1273](https://github.com/modelcontextprotocol/registry/issues/1273)** has been open since 2026-05-09 with no resolution. Closing it depends on #1404.
- **[PR #1956](https://github.com/modelcontextprotocol/registry/pull/1956)** is an external contribution open since 2026-12-06. It is small and needs review.
- **[Issue #2008](https://github.com/modelcontextprotocol/registry/issues/2008)** is new, so it needs triage.

**Health summary:** the maintainer team ships quickly on moderation infrastructure. Community-driven metadata proposals and UI fixes are where review latency shows.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Digest, 2026-12-17

Source: [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers). The data lists the 20 PRs with the most comments. Every PR shows `Comments: undefined`, so that ranking carries no signal. All figures below come from the supplied data.

## 1. Today's Overview
The repo is a curated list, so activity is almost all PR submissions. In the last 24h, 208 PRs were updated: 196 open and 12 merged or closed. No issues were updated and there were no releases. Submission volume is high. PR numbers run from about #23349 to #23376 within a single day. Maintainer throughput looks low next to intake, with about 6% of updated PRs closed or merged. Several of the closures are author-driven resubmissions, not merges.

## 2. Releases
No new releases.

## 3. Project Progress
The listing shows only 12 merged or closed PRs, and the data doesn't say how many of them merged. Two closures are visible, and both look like resubmissions:
- [#23359](https://github.com/punkpeye/awesome-mcp-servers/pull/23359) (Cairnmind) was closed for `missing-glama, missing-emoji, invalid-name`. It was replaced by [#23375](https://github.com/punkpeye/awesome-mcp-servers/pull/23375), which carries `has-emoji, valid-name, has-glama`.
- [#17538](https://github.com/punkpeye/awesome-mcp-servers/pull/17538) (storefront-checks, opened 2026-10-25) was closed and replaced by [#23376](https://github.com/punkpeye/awesome-mcp-servers/pull/23376). The old PR was based on an outdated copy of the list.

The pattern is that authors fix automated label failures or stale branches by opening a new PR.

## 4. Community Hot Topics
Comment and reaction counts are missing (`undefined`, 👍 0 everywhere), so I can't rank by engagement. The submissions fall into these themes:
- **Developer and agent tooling:** [#23352](https://github.com/punkpeye/awesome-mcp-servers/pull/23352) oc-pilot, an evidence gate for AI-generated diffs. [#23360](https://github.com/punkpeye/awesome-mcp-servers/pull/23360) BrowserPod, which lets an agent drive the user's real browser through pairing codes and scoped permissions.
- **Security and trust:** [#23349](https://github.com/punkpeye/awesome-mcp-servers/pull/23349) stackguard, a zero-egress MCP linter. [#23216](https://github.com/punkpeye/awesome-mcp-servers/pull/23216) quiet-terminal, which uses prompt-injection canaries. [#15390](https://github.com/punkpeye/awesome-mcp-servers/pull/15390) isMalicious. [#23373](https://github.com/punkpeye/awesome-mcp-servers/pull/23373) Certi4 attestations.
- **Memory and knowledge:** [#23375](https://github.com/punkpeye/awesome-mcp-servers/pull/23375) Cairnmind. [#23374](https://github.com/punkpeye/awesome-mcp-servers/pull/23374) ReMynd, which indexes screen and call history.
- **Finance and crypto:** [#23368](https://github.com/punkpeye/awesome-mcp-servers/pull/23368) Exit Reality (Solana). [#23372](https://github.com/punkpeye/awesome-mcp-servers/pull/23372) cardprocessorguide. [#23369](https://github.com/punkpeye/awesome-mcp-servers/pull/23369) AgentHire, with USDC escrow.
- **Local and personal data:** [#23371](https://github.com/punkpeye/awesome-mcp-servers/pull/23371) wxkit (WeChat). [#23366](https://github.com/punkpeye/awesome-mcp-servers/pull/23366) iMessage MCP.

The need underneath these is safe agent access to local data, plus payments and trust controls for agents. Read-only defaults, local-only operation and kill switches show up repeatedly.

## 5. Bugs & Stability
No issues were reported and the data shows no bugs, crashes or regressions. The only quality signals are the automated label failures:
- `missing-glama` appears on [#23373](https://github.com/punkpeye/awesome-mcp-servers/pull/23373), [#23367](https://github.com/punkpeye/awesome-mcp-servers/pull/23367) and [#23366](https://github.com/punkpeye/awesome-mcp-servers/pull/23366).
- `non-github-url` appears on #23373.

These are contributor-compliance problems, not defects in the project. Several authors say the Glama backlink exists in their own README, so the checker may be failing to detect it. That is a possibility, not something the data confirms.

## 6. Feature Requests & Roadmap Signals
No feature requests were filed. Two signals can be read from the PRs:
- Submissions are concentrated in categories such as Security, Finance & Fintech, Knowledge & Memory, and Agreements & Coordination. Newer categories like Agreements & Coordination are already drawing entries.
- Entries need a Glama listing and backlink, an emoji and a valid name. The `non-github-url` label on #23373 suggests remote or registry-hosted servers are testing the rules.

I can't predict a next version, because this is a list and has no release cycle.

## 7. User Feedback Summary
There is no direct user feedback, since no issues or comments were supplied. Contributors seem to value inclusion in the list. Some of them rework PRs repeatedly to satisfy the labeling rules. Typical use cases are agents controlling browsers, reading messages, querying memory, and making payments.

## 8. Backlog Watch
Old PRs are still being touched and have no recorded resolution:
- [#15390](https://github.com/punkpeye/awesome-mcp-servers/pull/15390) isMalicious, opened 2026-09-30, still open. It passes all labels.
- [#16813](https://github.com/punkpeye/awesome-mcp-servers/pull/16813) Dev-Project-Coordinator, opened 2026-10-18, still open. It passes all labels.
- [#17538](https://github.com/punkpeye/awesome-mcp-servers/pull/17538) sat open for about 2 months before it was closed and resubmitted.

Both open PRs have passed the automated checks and have waited 2 to 2.5 months, which suggests maintainer review capacity is the bottleneck. With 196 open PRs updated in a day, the backlog is likely large. The data doesn't give the total.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Digest — 2026-12-17

## 1. Today's Overview
Activity is high but concentrated in one area. There were 50 PRs updated in 24 hours (47 open, 3 merged/closed). There were 0 issue updates and 0 releases. Nearly all of the visible traffic is new-server submissions, mostly **remote streamable-HTTP** entries. Maintainer-side activity is thin: only 3 PRs were merged or closed, so the open queue grew by roughly 40 or more. The registry is healthy as a contribution funnel, but review throughput looks like the bottleneck.

Note: the data lists the comment count as "undefined" for every PR. The "top 20 by comment count" ordering therefore carries no signal, and discussion levels can't be judged.

## 2. Releases
None.

## 3. Project Progress
Only 3 PRs were merged or closed today, and none of them are in the 20 items provided. I can't say which servers were accepted or rejected. Overall throughput is low next to about 14 fresh submissions on 2026-12-16 alone.

## 4. Community Hot Topics
No PR has a measurable comment or 👍 count (all 0 or undefined), so there are no discussion hot spots. The themes in the submissions are:

- **Remote and hosted servers are now the dominant pattern.** Examples:
  - [#9018 StrictScore](https://github.com/docker/mcp-registry/pull/9018) (crypto fundamentals)
  - [#9017 Radar Agent Tools](https://github.com/docker/mcp-registry/pull/9017) (1,000+ pay-per-call data tools)
  - [#9014 B3IQ Platform](https://github.com/docker/mcp-registry/pull/9014) (sandbox, browser, routines)
  - [#9013 0x Cloud](https://github.com/docker/mcp-registry/pull/9013) (agent-purchased VPS)
  - [#9007 AiSDR](https://github.com/docker/mcp-registry/pull/9007) (OAuth)
  - [#9012 Klint](https://github.com/docker/mcp-registry/pull/9012) (OAuth)
- **Agent-economy and commerce tooling.** Examples:
  - [#9010 Timotheia](https://github.com/docker/mcp-registry/pull/9010) (escrow and settlement)
  - [#9009 Sendaro/Nordtally](https://github.com/docker/mcp-registry/pull/9009) (email sending with human approval)
  - [#9016 American Spend](https://github.com/docker/mcp-registry/pull/9016) (spending data)
- **Agent memory and sandboxes.** Examples:
  - [#4661 AIPCS](https://github.com/docker/mcp-registry/pull/4661) (persistent memory)
  - [#8338 Heaven](https://github.com/docker/mcp-registry/pull/8338) (Linux VM sandboxes)
  - [#9008 battle.training](https://github.com/docker/mcp-registry/pull/9008) (coding-agent arena)
- **Niche and vertical servers.** Examples:
  - [#9015 Milk & Minutes](https://github.com/docker/mcp-registry/pull/9015) (baby-feeding calculators)
  - [#9006 Bongoponji](https://github.com/docker/mcp-registry/pull/9006) (Bengali calendar)
  - [#7125 Cuecaps](https://github.com/docker/mcp-registry/pull/7125) (video captions)
  - [#9005 ATLAS](https://github.com/docker/mcp-registry/pull/9005) (data-QA tools)

## 5. Bugs & Stability
No issues were filed and no bug or regression reports appear in the PR data. There is nothing to rank. Possible validation risks in submissions, not confirmed bugs:
- Several PRs use `tools.json` with `[]` and dynamic discovery (for example [#9011](https://github.com/docker/mcp-registry/pull/9011) and [#9007](https://github.com/docker/mcp-registry/pull/9007)). These depend on the endpoint staying reachable during review.
- [#9009](https://github.com/docker/mcp-registry/pull/9009) bundles two servers in one PR and its body shows literal `\n` escapes. It may need a split or cleanup.
- [#9005](https://github.com/docker/mcp-registry/pull/9005) points to a `workers.dev` endpoint, which may raise questions about durability and ownership.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests. The submissions imply a few signals:
- **First-class remote server support.** The volume of remote entries, including OAuth ones with `provider:` fields, suggests this path should stay smooth and well documented.
- **Dynamic tool discovery** (`dynamic.tools: true`) is widely used, so expect validation tooling to be tuned for it.
- **Paid and pay-per-call servers** ([#9017](https://github.com/docker/mcp-registry/pull/9017), [#9009](https://github.com/docker/mcp-registry/pull/9009) with its Pro plan requirement) may prompt a metadata or labeling convention for pricing and authentication requirements. This is a prediction, not a stated request.

## 7. User Feedback Summary
There are no comments to draw direct feedback from. The submissions show what contributors want:
- A fast path to catalog listing for hosted services without Docker-built images.
- Support for OAuth and Bearer authentication, as in [#9014](https://github.com/docker/mcp-registry/pull/9014) and [#9007](https://github.com/docker/mcp-registry/pull/9007).
- Visibility in the Docker catalog for their agent-facing products. Many entries are commercial, so some contributors are using the catalog for distribution.

## 8. Backlog Watch
Older open PRs that were touched on 2026-12-16 and need maintainer attention:
- [#4547 mcp-graphql-enhanced](https://github.com/docker/mcp-registry/pull/4547) — opened 2026-07-26, about 5 months old.
- [#4661 AIPCS v0.2.5](https://github.com/docker/mcp-registry/pull/4661) — opened 2026-08-09, a Docker-built local server for agent memory.
- [#7125 Cuecaps](https://github.com/docker/mcp-registry/pull/7125) — opened 2026-11-14.
- [#8338 Heaven](https://github.com/docker/mcp-registry/pull/8338) — opened 2026-12-06.
- [#8860 Mirra](https://github.com/docker/mcp-registry/pull/8860) — opened 2026-12-14.
- [#8955 Vaneform](https://github.com/docker/mcp-registry/pull/8955) — opened 2026-12-15.

With 47 open PRs touched in a single day, a triage pass or automated validation could help keep the queue from growing. Prioritizing the oldest items would stop stale submissions from piling up.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (Official) Project Digest, 2026-12-17

## 1. Today's Overview
Activity is moderate and centered on the `security-guidance` plugin. 6 PRs and 7 issues were updated in the last 24 hours, and there were no releases. 5 of the 6 PRs were closed, and 4 of those 5 are `security-guidance` changes from maintainer mhegazy. Two of the 7 issues are empty spam posts, and one is an outreach notice from a third-party tool. The substantive threads are the Verified-organization policy question (#7024, 50 comments) and a review-loop bug in `security-guidance` that has a tracking PR open.

## 2. Releases
No new releases. PR #7376 bumps `security-guidance` to 2.0.27, but it shows as closed. I can't tell from the data whether it merged or was folded into another change. Its description says it "merges last, after the changes below", so a 2.0.27 release may follow.

## 3. Project Progress
Closed or merged PRs, all from the last two days:
- [#7369](https://github.com/anthropics/claude-plugins-official/pull/7369): the GitHub Actions workflow warning now fires only when attacker-controllable text, such as an issue title, comment or branch name, reaches a script. Before, it fired on every workflow edit.
- [#7374](https://github.com/anthropics/claude-plugins-official/pull/7374): reviews now exclude more renamed or encrypted secret files (`prod.env`, `server.key`, `api_keys.txt`) and templates of secret files.
- [#7375](https://github.com/anthropics/claude-plugins-official/pull/7375): the roughly 450 MB Agent SDK is no longer installed on first session where no review can run because the plugin has no sign-in to use.
- [#7376](https://github.com/anthropics/claude-plugins-official/pull/7376): version bump to 2.0.27 in `plugin.json` and the marketplace entry.
- [#7384](https://github.com/anthropics/claude-plugins-official/pull/7384): `mcp-server-dev` has a second connector CIDR range from the Anthropic IP address page, in both the abuse-protection docs and the code example.

The theme is less noise, fewer false alarms and a lighter install, all in `security-guidance`.

## 4. Community Hot Topics
- **[#7024](https://github.com/anthropics/claude-plugins-official/issues/7024), how an organization becomes Verified (50 comments, 15 👍).** Since about 2026-11-05 the directory has rejected command hooks and local MCP servers from non-Verified organizations. Users say the documented pre-submission checklist doesn't explain how to get Verified. They need a clear path and criteria. The issue has been open about six weeks and is still active.
- **[#7377](https://github.com/anthropics/claude-plugins-official/issues/7377), commit reviewer review loops (2 comments).** In multi-agent setups, the reviewer re-reports pre-existing findings and wakes agents with "address or acknowledge". Maintainers responded within a day with [#7382](https://github.com/anthropics/claude-plugins-official/pull/7382), which adds counters for repeated findings and findings outside the changed code. The PR measures the problem and doesn't fix it yet.

## 5. Bugs & Stability
Ranked by severity:
1. **[#7377](https://github.com/anthropics/claude-plugins-official/issues/7377), `security-guidance` 2.0.26.** Repeated findings cause agent loops and wasted work in setups with about a dozen sessions on one checkout. Instrumentation PR #7382 is open, and there is no behavioral fix yet.
2. **[#7378](https://github.com/anthropics/claude-plugins-official/issues/7378), `claude-security` 0.13.1.** Resuming a stopped scan re-runs panel verifiers that had already finished, because a third vote changes the call order. This wastes cost and time. No fix PR yet.
3. **[#7383](https://github.com/anthropics/claude-plugins-official/issues/7383), `skill-creator` `run_eval.py`.** The first-tool-call early return gives wrong results, and removing it (as #1357 suggests) isn't enough: it causes false positives and runs real tools. It affects eval reliability. No fix PR yet.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests. Two signals stand out:
- A clearer Verified-organization process or documentation (#7024). This is a policy and documentation gap more than a code change.
- Better dedup and baseline-awareness in commit reviews (#7377). I expect #7382's metrics to lead to a fix, probably in a 2.0.x `security-guidance` release.

## 7. User Feedback Summary
- Plugin authors are blocked by the Verified policy and find the rules opaque (#7024).
- Heavy multi-agent users find the security reviewer noisy and loop-prone (#7377).
- Power users hit resumption and eval-correctness issues in `claude-security` and `skill-creator`. These are detailed reports, which suggests an engaged technical user base.
- [#7381](https://github.com/anthropics/claude-plugins-official/issues/7381) is a third-party notice from skillprint, which plans to publish a scan of the repo's skill footprint. It's a reputational heads-up and needs no code change.
- [#7379](https://github.com/anthropics/claude-plugins-official/issues/7379) and [#7380](https://github.com/anthropics/claude-plugins-official/issues/7380) are empty, off-topic duplicates titled "انستقرام" (Instagram). They look like spam and should be closed.

## 8. Backlog Watch
- **[#7024](https://github.com/anthropics/claude-plugins-official/issues/7024)** is the most important item. It's about six weeks old, has 50 comments and 15 👍, and the data shows no maintainer resolution. It needs an authoritative answer or documented criteria.
- **#1357 and #3172** are referenced by #7383 as earlier reports of the `run_eval.py` problem. I haven't checked their status, but the new issue suggests the underlying bug is still unresolved.
- **[#7382](https://github.com/anthropics/claude-plugins-official/pull/7382)** is the only open PR and needs review. It's instrumentation for #7377 and doesn't resolve it.
- Housekeeping: close the duplicate spam issues #7379 and #7380, and decide how to respond to #7381.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code — Project Digest, 2026-12-17

## 1. Today's Overview
Activity today was high in volume but narrow in kind. Of 36 issues updated in the last 24h, 28 are open and 8 are closed. Almost all are resource submissions to the curated list. There were no PRs, no releases and no code changes. The repo currently works as a submission intake queue, and curation throughput (merging accepted entries) was not visible in this window. A burst of about 25 submissions arrived on 2026-12-15 and 2026-12-16. Most already carry the `validation-passed` label.

## 2. Releases
No new releases.

## 3. Project Progress
- **PRs:** 0 updated, 0 merged or closed. No list content changed today according to the data.
- **Closed issues (8):** these are intake cleanup, not shipped work.
  - Auto-closed duplicates and pending-validation entries from author Codyte: [#4073](https://github.com/hesreallyhim/awesome-claude-code/issues/4073) AutoCAD-CLI, [#4074](https://github.com/hesreallyhim/awesome-claude-code/issues/4074) SolidWorks-CLI, [#4075](https://github.com/hesreallyhim/awesome-claude-code/issues/4075) Modbus-Studio. Their `validation-pending` and `auto-closed` twins are [#4076](https://github.com/hesreallyhim/awesome-claude-code/issues/4076), [#4077](https://github.com/hesreallyhim/awesome-claude-code/issues/4077) and [#4078](https://github.com/hesreallyhim/awesome-claude-code/issues/4078). The author appears to have resubmitted after the first set was closed.
  - [#4081](https://github.com/hesreallyhim/awesome-claude-code/issues/4081) BotPods Agent Skills: closed with `validation-passed` and `auto-closed`.
  - [#4096](https://github.com/hesreallyhim/awesome-claude-code/issues/4096) Data Broker Removal: closed while `validation-pending`.

## 4. Community Hot Topics
Every item has exactly 1 comment (except [#4081](https://github.com/hesreallyhim/awesome-claude-code/issues/4081), which has 2). Reactions are 0 across the board, so there is no real discussion signal. The comment is most likely the automated validation bot's. The more useful signal is the **category mix** of the open submissions:

| Category | Examples |
|---|---|
| Agent Orchestration (6) | [#4104](https://github.com/hesreallyhim/awesome-claude-code/issues/4104) BoxZ Office, [#4102](https://github.com/hesreallyhim/awesome-claude-code/issues/4102) The AI Panel, [#4098](https://github.com/hesreallyhim/awesome-claude-code/issues/4098) hubd, [#4094](https://github.com/hesreallyhim/awesome-claude-code/issues/4094) Taskdesk, [#4080](https://github.com/hesreallyhim/awesome-claude-code/issues/4080) UniverLab Canopy |
| Skills (5 open) | [#4090](https://github.com/hesreallyhim/awesome-claude-code/issues/4090), [#4087](https://github.com/hesreallyhim/awesome-claude-code/issues/4087), [#4086](https://github.com/hesreallyhim/awesome-claude-code/issues/4086), [#4083](https://github.com/hesreallyhim/awesome-claude-code/issues/4083), [#2662](https://github.com/hesreallyhim/awesome-claude-code/issues/2662) |
| Providers, Runtime & Integration Infrastructure | [#4101](https://github.com/hesreallyhim/awesome-claude-code/issues/4101) AdLoop, [#4085](https://github.com/hesreallyhim/awesome-claude-code/issues/4085) DeepSeek V4.1 Flash quickstart, [#4084](https://github.com/hesreallyhim/awesome-claude-code/issues/4084) Diting |
| Observability & Monitoring | [#4097](https://github.com/hesreallyhim/awesome-claude-code/issues/4097) TraceMetis (Tencent), [#4091](https://github.com/hesreallyhim/awesome-claude-code/issues/4091) Drishya |
| Other | Memory ([#4092](https://github.com/hesreallyhim/awesome-claude-code/issues/4092)), Design/UI ([#4099](https://github.com/hesreallyhim/awesome-claude-code/issues/4099), [#4079](https://github.com/hesreallyhim/awesome-claude-code/issues/4079)), Docs ([#4093](https://github.com/hesreallyhim/awesome-claude-code/issues/4093)), Alternative Clients ([#4089](https://github.com/hesreallyhim/awesome-claude-code/issues/4089)), Infra/DevOps ([#4072](https://github.com/hesreallyhim/awesome-claude-code/issues/4072)), Writing ([#4082](https://github.com/hesreallyhim/awesome-claude-code/issues/4082)) |

**Underlying needs:**
- Multi-agent and multi-session coordination: shared journals, task queues, graph-based sessions and multi-model teams.
- Visibility into agent sessions: session monitors and goal and evidence tracing.
- Session management: resuming sessions and editing CLAUDE.md or SKILL.md files.
- Non-Anthropic backends: the DeepSeek quickstart and the multi-model panel show interest in running Claude Code with other providers.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported. The only operational friction is in the submission workflow:
- Duplicate submissions by Codyte ([#4073](https://github.com/hesreallyhim/awesome-claude-code/issues/4073)–[#4078](https://github.com/hesreallyhim/awesome-claude-code/issues/4078)) suggest authors don't understand the auto-close and validation flow.
- [#4096](https://github.com/hesreallyhim/awesome-claude-code/issues/4096) closed while still `validation-pending`. The data doesn't say whether this was an author error or a validator problem.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests. Indirect signals:
- The category list keeps growing. "Observability & Monitoring > Session Monitors" and "Writing & Prose Quality" now draw entries. They may deserve more visible sections if volume continues.
- Items such as [#2662](https://github.com/hesreallyhim/awesome-claude-code/issues/2662) Tia-Portal-CLI and the other Codyte CLIs point to demand for industrial and CAD tooling. That is a niche, but it is consistent across several submissions.
- No release or roadmap is expected. Next steps are likely batch triage and merging of validated entries.

## 7. User Feedback Summary
Submitters are mostly independent developers. A few are organizations: Tencent ([#4097](https://github.com/hesreallyhim/awesome-claude-code/issues/4097)), BotPods, and UniverLab. Their projects tend to be plugins, MCP servers and skills built around Claude Code. Common use cases are orchestration, monitoring, and domain-specific CLI automation (ads, CAD, PLC, Modbus). There is no direct feedback about the list or its process, either positive or negative. The high rate of `validation-passed` labels suggests the automated checks are working for well-formed submissions.

## 8. Backlog Watch
- [#2662](https://github.com/hesreallyhim/awesome-claude-code/issues/2662) Tia-Portal-CLI: created 2026-08-28, still open and `validation-passed`, updated 2026-12-15. It is the oldest item in this window, at roughly 3.5 months. It needs a maintainer decision.
- About 24 open `validation-passed` submissions (#4072–#4104) are waiting for maintainer review. If merging doesn't keep up with the 2-day burst of about 25 submissions, the queue will grow.
- The 6 Codyte duplicates ([#4073](https://github.com/hesreallyhim/awesome-claude-code/issues/4073)–[#4078](https://github.com/hesreallyhim/awesome-claude-code/issues/4078)) could use a short note pointing to the canonical entries.

**Health assessment:** Community interest is strong and the intake automation is working. There is no visible merge activity in this window, so maintainer throughput is the main risk.

**Data caveat:** 36 issues were updated, but only 30 were shown, so about 6 low-comment items are missing from this analysis.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Digest — 2026-12-17

Source: VoltAgent/awesome-agent-skills (the PR URLs in the data point to `VoltAgent/claude-code-skills`, which looks like a legacy or redirected repo name).

## 1. Today's Overview
Activity was moderate and consisted only of contributions. No issues were updated, there were no releases, and none of the 8 updated PRs (#1745–#1752) were merged or closed. All 8 are open and were created on 2026-12-15 or 2026-12-16, so the repository is still taking in new submissions at a steady pace of about 4 a day. The PR numbering has passed 1750, which shows sustained community interest. The open PRs also carry 0 reactions and no recorded comments, so no maintainer has engaged yet. The main health signal is that review throughput is lagging behind submission volume.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today, so nothing advanced. The 8 open submissions are all "Add skill" list additions:

| PR | Skill | Target section |
|---|---|---|
| #1752 | naheel0/dev-skills (9 dev.to writing skills) | Community → Marketing |
| #1751 | moordeck/skills (isolated Chromium workspaces) | Development and Testing |
| #1750 | samuhs/mad-science (16 data-science skills) | Community skills |
| #1749 | testmu-ai/embody (real device control over MCP) | Skills by TestMu AI |
| #1748 | DannylydST/sorftime-seller-agent | Community → Specialized Domains |
| #1747 | RaphaelAI-OpenLab/og-social-card-audit | Community → Development and Testing |
| #1746 | mmweb3/0iq-aeo-audit | Community, near AI search visibility skills |
| #1745 | clickhouse/loom-memory and loom-code | Skills by ClickHouse |

## 4. Community Hot Topics
No PR has comments or reactions (👍 is 0 on all, and the comment counts are undefined). The topics below are therefore thematic clusters, not engagement-based rankings:
- **AI search visibility and marketing**: [#1746](https://github.com/VoltAgent/claude-code-skills/pull/1746) (AEO/GEO audit), [#1747](https://github.com/VoltAgent/claude-code-skills/pull/1747) (OG social card audit) and [#1752](https://github.com/VoltAgent/claude-code-skills/pull/1752) (dev.to content workflow). These suggest demand for skills that help content rank and get cited by AI.
- **Agents operating real environments**: [#1749](https://github.com/VoltAgent/claude-code-skills/pull/1749) (leasing phones and desktops over MCP) and [#1751](https://github.com/VoltAgent/claude-code-skills/pull/1751) (isolated browser workspaces). These point to a need for sandboxed, verifiable computer use.
- **Agent memory**: [#1745](https://github.com/VoltAgent/claude-code-skills/pull/1745) (ClickHouse Loom) shows vendors shipping skills for cross-session memory.
- **Data science rigor**: [#1750](https://github.com/VoltAgent/claude-code-skills/pull/1750).
- **Vertical e-commerce**: [#1748](https://github.com/VoltAgent/claude-code-skills/pull/1748).

## 5. Bugs & Stability
No bugs, crashes or regressions were reported, and there were no issues. As a repository of curated links, it has little runtime stability risk. The practical risks are link rot and list-format violations, such as placement at the end of a category, as CONTRIBUTING requires.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests were filed. Indirect signals:
- Vendor-specific sections, such as ClickHouse and TestMu AI, are growing, so more first-party sections are likely.
- Categories such as Marketing, Specialized Domains and AI search visibility are drawing submissions. Maintainers may eventually need to split or reorganize them.
- Contributors cite verification points such as MIT licensing, working `SKILL.md` files and published releases. This suggests the quality bar for acceptance is well understood.

## 7. User Feedback Summary
No direct user feedback exists, because there are no comments or issues. The submissions do suggest the following:
- Contributors prefer MIT-licensed, runnable skills with documentation and examples.
- Skills now come from both vendors and individual authors.
- Skills are spreading into non-coding areas, including marketing, e-commerce and data science.

## 8. Backlog Watch
Only 8 PRs updated in 24 hours, so this view is limited. No older items surfaced, but the data doesn't show the full backlog.
- All 8 open PRs (#1745–#1752) have had no maintainer comments, so they need triage. [#1745](https://github.com/VoltAgent/claude-code-skills/pull/1745) and [#1746](https://github.com/VoltAgent/claude-code-skills/pull/1746) are the oldest, from 2026-12-15.
- Maintainers should check that each entry follows the CONTRIBUTING rules, such as placement and description length.
- Check whether older PRs below #1745 are still unreviewed. They are outside this 24-hour window but are the likelier long-standing risk.

**Health assessment**: Contributor interest is high and the content quality looks good. Maintainer responsiveness is the weak point, with no visible reviews or merges in this window.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*