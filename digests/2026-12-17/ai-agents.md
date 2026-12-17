# MCP Ecosystem Digest 2026-12-17

> Issues: 5 | PRs: 0 | Projects covered: 7 | Generated: 2026-12-17 13:57 UTC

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
Activity is low: 5 issues were updated and no PRs or releases landed in the last 24 hours. Four of the five issues are open, and all four are bug reports on the `filesystem` and `git` reference servers (versions 2.4.3 for filesystem). The one closure is a long-running `fetch` server bug. With zero PR activity, none of the open bugs has a fix in flight. The day's theme is robustness and edge-case hardening: file size, symlinks and reserved ref names.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today. The only resolution is issue closure:
- [#3878](https://github.com/modelcontextprotocol/servers/issues/3878) (closed, `bug`, `server-fetch`, `v2`): `mcp-server-fetch` dropped SSR content from streaming/progressive-rendering sites. It was opened 2026-04-08 and closed after about 8 months and 12 comments. The data doesn't say what fixed it, since no PR is listed in the 24h window.

## 4. Community Hot Topics
| Issue | Comments | Topic |
|---|---|---|
| [#3878](https://github.com/modelcontextprotocol/servers/issues/3878) | 12 | `fetch` drops streamed SSR content |
| [#5968](https://github.com/modelcontextprotocol/servers/issues/5968) | 3 | `read_text_file` has no size limit |
| [#5976](https://github.com/modelcontextprotocol/servers/issues/5976) | 3 | `move_file` dereferences symlinks |
| [#5971](https://github.com/modelcontextprotocol/servers/issues/5971) | 2 | `head` rescans per chunk |

None of the issues has any 👍 reactions. #3878 is the most discussed. Modern web apps stream content in phases, and a fetch tool that only reads the initial shell returns empty or partial pages to LLM agents. The filesystem issues point to users running these servers on real-world data, such as large logs and symlinked trees, and not just on small test files.

## 5. Bugs & Stability
Ranked by severity. No fix PRs exist for any of them.

1. **[#5968](https://github.com/modelcontextprotocol/servers/issues/5968): memory blowup in `read_text_file`.** It reads a file of any size whole. A 210 MB log produces a 424 MB response and about 1.8 GB of server RSS. This risks crashing or exhausting the host through a denial of resource. It is the most severe report today.
2. **[#5976](https://github.com/modelcontextprotocol/servers/issues/5976): `move_file` dereferences a symlink source.** `validatePath(..., "move", ...)` passes `refuseLink = false`, so the symlink is resolved with `realpath()`. The target is renamed and the original path is left as a broken symlink. This is a correctness and data-integrity problem, and it is also a path-handling concern for a sandboxed server.
3. **[#5971](https://github.com/modelcontextprotocol/servers/issues/5971): `head` is quadratic on long lines.** `headFile` rescans the whole line for each 1 KB chunk, so a 16 MB single-line file takes 95 s. This is a performance problem that can stall the server.
4. **[#5974](https://github.com/modelcontextprotocol/servers/issues/5974): `git_create_branch` accepts `HEAD`.** It only rejects names starting with `-`, and GitPython writes `refs/heads/HEAD`. The report says this then hijacks `git_checkout` and `git_merge`. It is a validation gap that leads to confusing repository state.

Two of the four filesystem/git bugs (#5968, #5971) concern the same `read_text_file` path. They could probably be fixed together by streaming reads and bounding the size.

## 6. Feature Requests & Roadmap Signals
The issues are filed as bugs, but each implies a likely change:
- Streaming reads and a size cap for `read_text_file` (#5968, #5971). This is the most likely to be fixed soon, because it is concrete and both reports are recent and actively updated.
- Ref-name validation for `git_create_branch`, equivalent to `git check-ref-format --branch` (#5974). This is a small fix.
- A decision on `move_file` symlink semantics: move the link itself, as `mv` does (#5976).

The `v2` labels on #3878 and #5968 suggest ongoing v2 tracking, but nothing here confirms a release timeline.

## 7. User Feedback Summary
- Users expect the reference servers to behave like their Unix and git counterparts (`mv`, `git branch`) and to degrade gracefully on large inputs.
- Reporters give precise reproductions, measurements and code locations, and some verified against a specific `main` commit (`172e0d5`). That points to engaged, technically capable users.
- The main dissatisfaction is that tools lack guardrails, such as size limits and name validation, when they are driven by LLM agents.

## 8. Backlog Watch
- [#3878](https://github.com/modelcontextprotocol/servers/issues/3878) was open for about 8 months before it closed. Slow turnaround on `fetch` bugs may recur.
- No other long-unanswered items appear in this 24h window. The four open issues are 1 to 4 days old. Maintainer triage on #5968 (resource exhaustion) and #5976 (symlink handling) would be the most valuable, since neither has a linked PR.
- With zero PR activity today, review capacity may be a bottleneck. This is an inference from one day of data and not a trend.

---

## Cross-Ecosystem Comparison

# MCP Ecosystem Cross-Project Comparison, 2026-12-17

## 1. Ecosystem Overview
The MCP ecosystem is split between **reference and infrastructure repos** (Servers, Registry) and **distribution and curation layers** (Awesome MCP, Docker MCP Registry, Claude Plugins, Awesome Claude Code, Awesome Agent Skills). Intake is very high across the curation and catalog repos, with hundreds of submission PRs and issues. Review and merge throughput is low in nearly every one. The ecosystem is moving from "build a server" to **trust, validation and moderation**: sweeps, impersonation reports, install-integrity checks and payment-risk metadata. Hosted remote servers (streamable-http, OAuth, x402 payments) are overtaking local stdio servers in new submissions. Skills and plugins that bundle MCP servers are growing as a parallel packaging model.

## 2. Activity Comparison

| Project | Issues updated | PRs updated | Release | Health (my judgment) |
|---|---|---|---|---|
| MCP Servers | 5 (4 open) | 0 | None | Fair. Low activity, no fix PRs for 4 open bugs |
| MCP Registry | 3 | 5 (3 closed or merged) | v1.8.34 | Good. Fast cadence, active maintainers |
| Awesome MCP Servers | 0 | 207 (192 open, 15 closed or merged) | None | Fair. Very high intake, review bottleneck |
| Docker MCP Registry | 0 | 41 (40 open, 1 closed) | None | Fair to weak. 0 merges, some PRs about 5.5 months old |
| Claude Plugins (official) | 5 | 2 (1 open, 1 closed) | None | Fair. Modest volume, long-lived catalog bug (#2032) |
| Awesome Claude Code | 31 (27 open) | 0 | None | Fair. Automated intake works, no merges |
| Awesome Agent Skills | 0 | 19 (all open) | None | Fair. Strong inflow, 0 merges |

Health scores are my qualitative judgment from one day of data. They aren't computed metrics.

## 3. MCP Servers's Position

**Advantages vs peers**
- It is the **reference implementation**. Behavior in `filesystem`, `git` and `fetch` defines what users expect from the protocol, so its bugs affect downstream servers.
- Its issues are high quality. They include reproductions, measurements and code locations, which the submission-driven repos lack.

**Technical approach differences**
- Peers mostly list, host or validate servers. Servers is the only one in this set that ships server code. Its concerns are runtime ones: memory use, symlinks and input validation.
- The Registry's concerns are provenance and moderation, and the curation repos' concerns are discoverability.

**Community size**
- By volume it is the **smallest** of the active repos: 5 issues and 0 PRs, against 207 PRs for Awesome MCP and 41 for Docker.
- Its engagement per item is higher, with up to 12 comments on #3878, but the other repos' comment data is unavailable, so the comparison is partial.

**Weakness:** no PRs updated, no release, and no fix in flight for four open bugs. Its maintenance capacity looks thin compared with the Registry's.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| Trust, moderation and anti-impersonation | Registry, Docker MCP Registry, Awesome MCP | Registry sweeps (#2009–#2011) and impersonation report #2014. Docker reviewers are asked to check single-purpose accounts. Awesome MCP has Glama labels |
| Payment and agent-commerce metadata | Registry, Docker, Awesome MCP | x402 and USDC servers (#9023, #2014, #23475). Registry proposal #1977 for a "can move money" field |
| Remote or hosted servers | Docker, Awesome MCP, Registry | Streamable HTTP with OAuth 2.1 and PKCE. Lists need rules for non-GitHub URLs |
| Install and catalog validation | Claude Plugins, Awesome MCP, Awesome Claude Code | 54 of 203 plugins fail install (#2032). `missing-glama` labels. `validation-passed` and `validation-pending` bot labels |
| Guardrails for agent-driven tools | MCP Servers, Awesome Claude Code, Claude Plugins | Size limits and ref validation (Servers). PreToolUse hooks and sandboxing (ACC). `disable-model-invocation` (Plugins #7387) |
| Multi-agent and multi-platform use | Claude Plugins, Awesome Agent Skills, Awesome Claude Code | Review loops across a dozen sessions (#7377). Skills with Claude, Cursor and Codex manifests (#1768) |
| Cost and usage observability | Awesome Claude Code, Awesome MCP | Usage and quota tools (#4124, #4105). Token-reduction servers (#23489) |

## 5. Differentiation Analysis

- **Feature focus**
  - Servers: runtime correctness.
  - Registry: authoritative metadata and moderation.
  - Awesome MCP and Docker: discovery and distribution.
  - Claude Plugins: official plugins and skills.
  - Awesome Claude Code: Claude Code tooling.
  - Awesome Agent Skills: cross-vendor skills.
- **Target users**
  - Server authors and operators: Servers, Registry.
  - Vendors who want listings: Awesome MCP, Docker.
  - Claude Code end users: Plugins, ACC.
  - Skill authors: Agent Skills.
- **Architecture**
  - Registry: a signed, automated sweep pipeline.
  - Docker: a catalog of images plus remote entries.
  - Awesome repos: Markdown lists with bot validation.
  - Plugins: a pinned-SHA marketplace catalog.
  - Servers: Node and Python reference code.
- **Governance:** Registry and Plugins are official and maintainer-driven. The Awesome lists are community curated and automation-assisted.

## 6. Community Momentum & Maturity

- **Tier 1, high intake and low throughput:** Awesome MCP (207 PRs), Docker MCP Registry (41), Awesome Claude Code (31). Activity is intake-heavy and merges are not visible.
- **Tier 2, rapidly iterating:** MCP Registry. It has a release, maintainer PRs and a staged moderation rollout that is still in preview mode.
- **Tier 3, moderate or slow:** Claude Plugins (small issue flow, quick community PR), Awesome Agent Skills (19 open PRs, 0 merges), MCP Servers (stable but under-maintained today).
- **Stabilizing:** the reference servers, in the sense of edge-case hardening, but with limited maintainer bandwidth.
- **Caveat:** this is a single day's snapshot, and the 24-hour windows differ by repo type. Comment data is missing for several repos.

## 7. Trend Signals

1. **Trust infrastructure is becoming the main work.** Moderation, signed sweeps and impersonation takedowns come before new features. Developers should plan for registry verification and namespace claims.
2. **Agent payments (x402) bring a new risk class.** A machine-readable payment capability field is under discussion. Servers that can move money should declare it, and clients should surface it.
3. **Remote-first MCP.** Hosted streamable-http servers with OAuth are replacing stdio in new listings. Auth flows and dynamic client registration will matter more than packaging.
4. **LLM-driven tools need guardrails.** Size caps, name validation, symlink handling and model-invocation controls all appeared in separate repos. Build limits into tools by default.
5. **Catalog quality needs CI.** Failing installs (27% of the Claude plugin catalog) and unlabeled submissions show that pre-publish validation is needed.
6. **Packaging is converging.** Plugins that bundle MCP servers, skills, hooks and commands are growing, with cross-vendor manifests. Authors should target several agent platforms.
7. **Maintainer capacity limits growth.** Most repos show strong intake and no merges. Teams that rely on these directories should not assume fast listing, and should publish to the official Registry first.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry Digest, 2026-12-17

## 1. Today's Overview
Activity was moderate and driven by maintainers. Five PRs and three issues were updated, and one release shipped (v1.8.34). Three of the five PRs were closed or merged, all from maintainer @rdimitrov, and all concern the moderation and sweep infrastructure. The two open PRs are routine Dependabot bumps. The community side was dominated by trust and safety topics: a finance-capability metadata proposal, an impersonation report, and a UI bug. The project looks healthy, with fast release cadence, though moderation and abuse handling is clearly where the work is going.

## 2. Releases
**v1.8.34** (the release notes shown are truncated). It includes:
- Promote v1.8.33 in moderation preview mode ([#2006](https://github.com/modelcontextprotocol/registry/pull/2006)).
- Complete production registry sweeps now run every eight hours ([#2007](https://github.com/modelcontextprotocol/registry/pull/2007)).
- Isolation of oversized sweep groups, which is probably [#2009](https://github.com/modelcontextprotocol/registry/pull/2009). The note is cut off, so this is inferred.

**Breaking changes and migration:** none are indicated in the available data. Operators should know that sweeps now run more often (every 8 hours) and that oversized groups now need admin approval.

## 3. Project Progress
Closed or merged PRs today:
- [#2009](https://github.com/modelcontextprotocol/registry/pull/2009): Isolates oversized sweep groups for admin approval and batches package rechecks. It counts cleanup proposals per server and package before verification. Groups with more than 20 holds, 100 edits, or a similar threshold need manual approval. This fixes a case where hundreds of versions of one project could exhaust the signed-sweep verification budget and block unrelated decisions.
- [#2010](https://github.com/modelcontextprotocol/registry/pull/2010): Promotes v1.8.34 to production in moderation preview mode. It keeps the 8-hour schedule, signed preview delivery, and disabled enforcement settings.
- [#2011](https://github.com/modelcontextprotocol/registry/pull/2011): Keeps malware and moderation alerts in production. Staging validation against weekly production snapshots could rediscover already-removed entries and send duplicate alerts, so staging now disables the Cloud Monitoring policies labelled `managed_by=registry-malware-monitoring`.

The theme is a staged rollout of automated moderation. Enforcement is still disabled and runs in preview, so the system is being validated before it takes action.

## 4. Community Hot Topics
- [#1977](https://github.com/modelcontextprotocol/registry/issues/1977): Proposal for an optional publisher field saying whether a server can move money. It has 9 comments, the most of the day. The author runs AgentRadar, which maps 931 finance MCP servers. They currently infer payment capability from READMEs and docs. The underlying need is a machine-readable capability or risk declaration for agentic payments, so consumers can filter or warn about high-risk servers.
- [#2008](https://github.com/modelcontextprotocol/registry/issues/2008): The web UI blocks valid HTTPS icons (1 comment).
- [#2014](https://github.com/modelcontextprotocol/registry/issues/2014): Impersonation report (0 comments so far).

## 5. Bugs & Stability
1. **Impersonation and payment risk, [#2014](https://github.com/modelcontextprotocol/registry/issues/2014)** (highest severity, an abuse issue rather than a code bug). The listing `io.github.gewenbo01-debug/tokenmargin-radar` is reported to use the TokenMargin brand and charge x402 payments. The official listing is `dev.tokenmargin/token-margin`. It was filed today and has no response yet. No fix PR exists. The moderation work in #2009–#2011 is related in spirit but isn't a direct fix.
2. **UI regression, [#2008](https://github.com/modelcontextprotocol/registry/issues/2008)** (medium severity, cosmetic). In Chromium on production v1.8.33, valid HTTPS icons on server cards don't render. The report suggests the web UI blocks them, possibly through a CSP or image-source restriction. This is my reading of the title, because the summary is cut off. No fix PR exists.

## 6. Feature Requests & Roadmap Signals
- [#1977](https://github.com/modelcontextprotocol/registry/issues/1977), a "can move money" publisher field, would need a schema change, so it is unlikely to land in the next patch release. It has been discussed for about 6 days and has no maintainer decision visible in the data. A longer-term outcome is more likely, such as a generic capability or risk metadata extension.
- The likely near-term roadmap is moderation. That means moving from preview to enforcement, tuning sweep thresholds, and handling alerts.

## 7. User Feedback Summary
- Consumers and aggregators want structured, trustworthy metadata, such as payment capability, instead of scraping READMEs.
- Publishers are worried about brand impersonation and paid fraudulent clones. This matters more because x402 payments make impersonation directly costly.
- Front-end users expect icons to render correctly.

## 8. Backlog Watch
- [#1977](https://github.com/modelcontextprotocol/registry/issues/1977): Open since 2026-12-11 with 9 comments and no visible maintainer resolution. It needs a decision on whether payment-capability metadata belongs in the schema.
- [#2014](https://github.com/modelcontextprotocol/registry/issues/2014): It's new, but it needs prompt attention because of the live-payment risk. A fast takedown or review would show the moderation pipeline working.
- [#2008](https://github.com/modelcontextprotocol/registry/issues/2008): A small UI regression that a single fix could close.
- Dependabot PRs [#2012](https://github.com/modelcontextprotocol/registry/pull/2012) and [#2013](https://github.com/modelcontextprotocol/registry/pull/2013) are low-risk and can be merged when CI passes.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Digest — 2026-12-17

## 1. Today's Overview
Awesome MCP Servers is a curated list, so activity is almost entirely PR-driven. In the last 24h there were 0 issue updates and 0 releases, against 207 PRs updated (192 open, 15 merged/closed). Almost all of the top PRs are new "add my server" submissions. Several were opened today with PR numbers in the #23475–#23494 range. Intake is high and review/merge throughput is low, so the open queue keeps growing.

## 2. Releases
No new releases.

## 3. Project Progress
Of the 15 PRs merged or closed, the data only shows one by name:
- [#22710](https://github.com/punkpeye/awesome-mcp-servers/pull/22710) (closed): AIE-enginehub/Oryh under Customer Data Platforms. The same author has an open resubmission, [#19778](https://github.com/punkpeye/awesome-mcp-servers/pull/19778), under Workplace & Productivity. The closure looks like a duplicate or category correction. The data doesn't say why it was closed.

I can't tell from the data how many of the 15 were merges and how many were closures, or which entries landed.

## 4. Community Hot Topics
The comment counts are reported as "undefined" and every PR shows 0 👍. That means I can't rank PRs by engagement. The themes below come from the submissions themselves.
- **Developer Tools is the most crowded category.** It includes [#20826 apex-verify](https://github.com/punkpeye/awesome-mcp-servers/pull/20826) (verifies coding-agent changes), [#23494 Super Amplify](https://github.com/punkpeye/awesome-mcp-servers/pull/23494), [#23490 vibeview](https://github.com/punkpeye/awesome-mcp-servers/pull/23490), [#23489 toolblend](https://github.com/punkpeye/awesome-mcp-servers/pull/23489), [#23486 Glide](https://github.com/punkpeye/awesome-mcp-servers/pull/23486) and [#23485 contextpack](https://github.com/punkpeye/awesome-mcp-servers/pull/23485). The underlying needs are agent output verification, token reduction and context packing.
- **Vertical and business servers are growing.** Examples are finance ([#23476 NexaPilot](https://github.com/punkpeye/awesome-mcp-servers/pull/23476)), crypto payments ([#23475 PaidOnChain](https://github.com/punkpeye/awesome-mcp-servers/pull/23475)), e-commerce logistics ([#23187 PackOpt](https://github.com/punkpeye/awesome-mcp-servers/pull/23187)), regulatory data ([#23492 paran-regulatory-mcp](https://github.com/punkpeye/awesome-mcp-servers/pull/23492)) and ERP/CRM ([#19778 Oryh](https://github.com/punkpeye/awesome-mcp-servers/pull/19778)).
- **Remote and hosted MCP endpoints are becoming common.** Examples are [#23494](https://github.com/punkpeye/awesome-mcp-servers/pull/23494), [#23187](https://github.com/punkpeye/awesome-mcp-servers/pull/23187) and [#23483](https://github.com/punkpeye/awesome-mcp-servers/pull/23483), which use Streamable HTTP rather than only stdio.

## 5. Bugs & Stability
No issues were reported, so there are no bugs or regressions to rank. The nearest thing to a quality signal is PR label hygiene. Some PRs carry `missing-glama` ([#23494](https://github.com/punkpeye/awesome-mcp-servers/pull/23494), [#23489](https://github.com/punkpeye/awesome-mcp-servers/pull/23489), [#23485](https://github.com/punkpeye/awesome-mcp-servers/pull/23485), [#23483](https://github.com/punkpeye/awesome-mcp-servers/pull/23483)). [#23483](https://github.com/punkpeye/awesome-mcp-servers/pull/23483) also carries `non-github-url`. Under the repo's automated checks these will likely need fixes before they can be merged.

## 6. Feature Requests & Roadmap Signals
No issues or feature requests were filed. The PR mix suggests what the list may need:
- The category set is under strain. Submitters place servers in Aggregators, Developer Tools and similar categories, and [#22710](https://github.com/punkpeye/awesome-mcp-servers/pull/22710) shows category placement is contested.
- Glama listing is effectively a requirement, with most PRs carrying `has-glama`. The tooling may keep tightening around it.
- Non-GitHub hosted servers, as in [#23483](https://github.com/punkpeye/awesome-mcp-servers/pull/23483), are testing the `non-github-url` rule.

This is an inference from the PR labels. No maintainer has stated a roadmap.

## 7. User Feedback Summary
The data has no comments, so there is no direct feedback. Submitters stress these points:
- Zero-dependency, MIT-licensed servers ([#23488](https://github.com/punkpeye/awesome-mcp-servers/pull/23488), [#23489](https://github.com/punkpeye/awesome-mcp-servers/pull/23489), [#23485](https://github.com/punkpeye/awesome-mcp-servers/pull/23485)).
- Token and cost savings ([#23489](https://github.com/punkpeye/awesome-mcp-servers/pull/23489)).
- Independent quality scores from Glama ([#23486](https://github.com/punkpeye/awesome-mcp-servers/pull/23486)).

The PR bodies are mostly author-written pitches, not user feedback. Satisfaction can't be judged from this data.

## 8. Backlog Watch
These PRs are old but were updated today, so they are still open and waiting for review:
- [#14394](https://github.com/punkpeye/awesome-mcp-servers/pull/14394) przypominamy-mcp (Communication), opened 2026-09-14. This is the oldest, at about 3 months.
- [#19778](https://github.com/punkpeye/awesome-mcp-servers/pull/19778) Oryh, opened 2026-11-17.
- [#20752](https://github.com/punkpeye/awesome-mcp-servers/pull/20752) oathbreaker-mcp (Aggregators), opened 2026-11-25. It adds access to abliterated models, which a maintainer may want to look at for policy.
- [#20826](https://github.com/punkpeye/awesome-mcp-servers/pull/20826) apex-verify, opened 2026-11-26.

**Health assessment:** Community interest is very high, but the review pipeline looks like the bottleneck. 192 open PRs, some more than 3 months old, suggest the maintainers need more review or automation capacity. Auto-triage by label, such as closing PRs that stay `missing-glama`, could cut the queue.

**Data caveat:** This digest covers only the top 20 of 207 PRs. Comment counts were unavailable, so the ranking isn't by engagement.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Digest — 2026-12-17

## 1. Today's Overview
Activity was high but one-sided. 41 PRs were updated in the last 24 hours, 40 of them open and 1 closed. There were no issue updates and no releases. Nearly all of this is new-server intake: contributors are submitting hosted remote MCP servers (streamable-http, OAuth or API-key auth). Many of the newest PRs (#9012–#9023) were opened on 2026-12-16. The data shows no sign of maintainer merges, reviews or comments, so review throughput looks like the bottleneck. Comment counts are reported as "undefined", so engagement can't be measured.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged today. The only closed PR was [#8545 Add KYB MCP server](https://github.com/docker/mcp-registry/pull/8545). It was closed rather than merged, and the data doesn't give a reason. It was a Git-backed "persistent memory for AI agents" server, opened 2026-12-09. No features or fixes advanced.

## 4. Community Hot Topics
Comment and reaction data is unavailable (comments undefined, 👍 0 everywhere), so I ranked by recent update and by theme:
- **Remote and hosted servers are the dominant pattern.** Examples: [#8857 HumanCalls](https://github.com/docker/mcp-registry/pull/8857), [#8979 Skaybase Machine](https://github.com/docker/mcp-registry/pull/8979), [#9012 Klint](https://github.com/docker/mcp-registry/pull/9012), [#8860 Mirra](https://github.com/docker/mcp-registry/pull/8860) and [#9014 B3IQ Platform](https://github.com/docker/mcp-registry/pull/9014). Vendors want catalog distribution without shipping container images.
- **Pay-per-call and agent-commerce servers.** Examples: [#9023 x402-earnings-api](https://github.com/docker/mcp-registry/pull/9023) (x402/USDC), [#9017 Radar Agent Tools](https://github.com/docker/mcp-registry/pull/9017) (1,000+ tools) and [#8704 APIClaw](https://github.com/docker/mcp-registry/pull/8704) (LLM gateway).
- **Finance and data verticals.** Examples: [#9019 PredictionMarketsPicks](https://github.com/docker/mcp-registry/pull/9019), [#9018 StrictScore](https://github.com/docker/mcp-registry/pull/9018), [#9016 American Spend](https://github.com/docker/mcp-registry/pull/9016) and [#6845 Orderly Network](https://github.com/docker/mcp-registry/pull/6845).
- **Search, web and social data.** Examples: [#9020 Ristria](https://github.com/docker/mcp-registry/pull/9020) and [#9022 XCircle](https://github.com/docker/mcp-registry/pull/9022).

The underlying need is a low-friction, trusted path into the Docker catalog for hosted MCP servers, including OAuth and dynamic client registration.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported, because there were no issue updates. Two things are worth watching:
- Several submissions are by new or single-purpose accounts and promote paid services. Examples are [#9021](https://github.com/docker/mcp-registry/pull/9021), which carries a Claude-project attribution marker, and the x402 and API-gateway entries. Reviewers should check security, authentication and the open-source requirement.
- [#6752 fezola-remote](https://github.com/docker/mcp-registry/pull/6752) has a 🤖 title suffix, which suggests automated authorship.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests were filed. The submissions suggest where demand is heading:
- Remote streamable-http servers with OAuth 2.1 and PKCE ([#8857](https://github.com/docker/mcp-registry/pull/8857)).
- Dynamic tool discovery ([#9014](https://github.com/docker/mcp-registry/pull/9014)).
- Listings that link to the Official MCP Registry ([#8979](https://github.com/docker/mcp-registry/pull/8979), [#8704](https://github.com/docker/mcp-registry/pull/8704)).
- Payment-enabled tools using x402 ([#9023](https://github.com/docker/mcp-registry/pull/9023)).

I'd expect the registry to keep accepting remote-server entries. It may need clearer policy on paid and auth-gated servers.

## 7. User Feedback Summary
Contributors are mostly vendors, not end users, so there's no direct feedback on pain points. Their use cases are agent-facing SaaS and data APIs, including email ([#6752](https://github.com/docker/mcp-registry/pull/6752)), SEO and A/B testing ([#8860](https://github.com/docker/mcp-registry/pull/8860)), visa information ([#9021](https://github.com/docker/mcp-registry/pull/9021)) and baby-feeding calculators ([#9015](https://github.com/docker/mcp-registry/pull/9015)). The closed KYB submission and the many pending ones suggest contributors may be waiting on feedback they haven't received.

## 8. Backlog Watch
These PRs have been open the longest and still show updates, so they probably need a maintainer decision:
- [#4231 plori](https://github.com/docker/mcp-registry/pull/4231) — opened 2026-07-04, about 5.5 months old, remote cloud-agent server.
- [#4547 mcp-graphql-enhanced](https://github.com/docker/mcp-registry/pull/4547) — opened 2026-07-26, about 5 months old.
- [#6752 fezola-remote](https://github.com/docker/mcp-registry/pull/6752) — opened 2026-11-07.
- [#6845 Orderly Network](https://github.com/docker/mcp-registry/pull/6845) — opened 2026-11-09, covers a Docker image plus a hosted remote.
- [#8704 APIClaw](https://github.com/docker/mcp-registry/pull/8704), [#8857 HumanCalls](https://github.com/docker/mcp-registry/pull/8857) and [#8860 Mirra](https://github.com/docker/mcp-registry/pull/8860) — opened 2026-12-12 to 2026-12-14.

**Health assessment:** Contributor interest is strong. Review and merge velocity is weak, with 40 open PRs, 0 merges today and old submissions still unresolved. Triage, batch review or automated validation would help.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (Official) Digest — 2026-12-17

## 1. Today's Overview
Activity is light: 5 issues and 2 PRs were updated in the last 24 hours, with no new releases. Three of the five issues were opened in the last two days (#7377, #7385, #7386, #7388), so new reports are still arriving. One PR (#7387) is already open for #7385. The other PR (#7384) was closed. The open items cover three themes: plugin and skill behavior (security-guidance, claude-md-improver), install and documentation reliability (kotlin-lsp, the marketplace catalog), and channel plugin bugs (iMessage). Nothing today looks like a critical outage.

## 2. Releases
No new releases.

## 3. Project Progress
- **Closed today:** [PR #7384](https://github.com/anthropics/claude-plugins-official/pull/7384) (`mcp-server-dev`) updated the CIDR ranges for Anthropic IPs in the abuse-protection documentation and code example. It adds a second connector range taken from the IP address page. It is marked closed, and the data doesn't say whether it was merged or abandoned.
- **In flight:** [PR #7387](https://github.com/anthropics/claude-plugins-official/pull/7387) adds `disable-model-invocation: true` to the `claude-md-improver` skill. It fixes [#7385](https://github.com/anthropics/claude-plugins-official/issues/7385) and was opened the day after that issue. It is a one-line frontmatter change, so it should be quick to review.

## 4. Community Hot Topics
Engagement is low across the board. Comment counts are small and no item has any 👍 reactions.
- [#2032](https://github.com/anthropics/claude-plugins-official/issues/2032) has 3 comments, the most of any item. It reports that 54 of the 203 marketplace plugins fail `codex plugin add` at their pinned SHAs. The reporter says all four failure categories could be caught when the catalog is published. The underlying need is validation in CI before a catalog entry is published, plus compatibility with other CLIs such as codex.
- [#7377](https://github.com/anthropics/claude-plugins-official/issues/7377) has 2 comments. It covers `security-guidance` review loops in multi-agent setups. The underlying need is a reviewer that is aware of what has already been reviewed (baseline or diff-only scope) and doesn't repeatedly wake agents.

## 5. Bugs & Stability
Ranked by apparent severity:
1. **[#7377](https://github.com/anthropics/claude-plugins-official/issues/7377): security-guidance review loops.** In version 2.0.26, the commit reviewer re-reports pre-existing issues on every `git commit` and `git push`. It also wakes agents with "address or acknowledge". With about a dozen sessions sharing one checkout, this causes repeated review loops and wasted effort. There is no fix PR.
2. **[#2032](https://github.com/anthropics/claude-plugins-official/issues/2032): 54 of 203 plugins fail install.** The failures are against the pinned SHAs under `codex` CLI 51.7.0. This is a long-running catalog integrity problem, and it has no fix PR.
3. **[#7386](https://github.com/anthropics/claude-plugins-official/issues/7386): iMessage self-chat not detected.** The `SELF` set misses the owner's own phone number in imessage 0.2.0. It happens in both the desktop app and Claude Code with channels. It is a functional bug limited to one plugin, and there is no fix PR.
4. **[#7388](https://github.com/anthropics/claude-plugins-official/issues/7388): kotlin-lsp install docs.** The README uses the JetBrains tap, and current Homebrew (7.x) refuses to load that tap if it was added before trust was required. New installs work. Existing users hit the problem. It is a documentation fix, and there is no PR yet.

## 6. Feature Requests & Roadmap Signals
- [#7385](https://github.com/anthropics/claude-plugins-official/issues/7385) / [PR #7387](https://github.com/anthropics/claude-plugins-official/pull/7387) ask for `disable-model-invocation: true` on `claude-md-improver`. The skill can edit CLAUDE.md files, and its broad trigger words ("check", "audit", "update", "improve", "fix") invite unintended automatic invocation. This is the most likely item to ship next because the PR already exists and the change is small.
- Possible follow-ups, not yet requested explicitly: catalog validation (from #2032), and a review scope or deduplication setting for security-guidance (from #7377).

## 7. User Feedback Summary
- Heavy multi-agent users, such as many sessions in one checkout, run into plugins that were designed for a single session (#7377).
- Users want side-effecting skills to run only when invoked by a person, not by the model (#7385).
- Install reliability matters, whether it fails at the catalog level (#2032) or through external dependencies like Homebrew taps (#7388).
- Channel plugins are being used on recent macOS and Bun versions, and edge cases in identity handling show up (#7386).
- The tone of the reports is constructive, and most include environment details and specific causes.

## 8. Backlog Watch
- **[#2032](https://github.com/anthropics/claude-plugins-official/issues/2032)** was created on 2026-05-26 and has been open for about 7 months. It has recent activity (updated 2026-12-16) but no visible maintainer resolution. It affects roughly 27% of the catalog (54 of 203 plugins), so it needs maintainer attention.
- **[#7377](https://github.com/anthropics/claude-plugins-official/issues/7377)** is new but has a real productivity impact for multi-agent users. It should be triaged soon.
- **Project health:** Issue volume is modest and community PRs arrive quickly (#7387 within a day of its issue). The main risk is that the catalog quality problem (#2032) has stayed unresolved for a long time.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Digest — 2026-12-17

## 1. Today's Overview
The repository saw no PRs or releases in the last 24h. All activity is resource-submission issues: 31 updated, 27 open and 4 closed. Almost all submissions (about 25) carry `validation-passed`, which suggests the automated intake pipeline is working. Volume is high, with roughly 20 new submissions created on Dec 16–17. Maintainer throughput looks like the bottleneck, since no PRs were merged to turn accepted submissions into list entries.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were updated, merged or closed today, so no list content or tooling changes landed. Four issues closed:
- [#3976](https://github.com/hesreallyhim/awesome-claude-code/issues/3976) agent-crew (Agent Orchestration) was closed after validation passed. It may have been processed, but the data doesn't say.
- [#3404](https://github.com/hesreallyhim/awesome-claude-code/issues/3404) Provared recorder (Security) was closed after validation passed. It was created Nov 1 and updated Dec 16.
- [#4123](https://github.com/hesreallyhim/awesome-claude-code/issues/4123) TechTeamUp Skills was auto-closed with `validation-pending`.
- [#4110](https://github.com/hesreallyhim/awesome-claude-code/issues/4110) Browser Use Permission Layer was auto-closed with `validation-pending`.

## 4. Community Hot Topics
Comment counts are low everywhere, and the top item has only 3 comments. Most issues have a single comment, likely the validation bot's.
- [#436](https://github.com/hesreallyhim/awesome-claude-code/issues/436) Claude Code Plugin Marketplace Template (Tooling, 3 comments) is a nearly year-old submission, created 2026-01-03, that was touched again today. It reflects continued interest in templates for distributing plugins.
- [#4115](https://github.com/hesreallyhim/awesome-claude-code/issues/4115) Tandem Editor (Writing & Prose Quality, 3 comments) is a markdown editor where the user and Claude Code work on the same document. It is the busiest new submission.
- [#2038](https://github.com/hesreallyhim/awesome-claude-code/issues/2038) claude-code-blueprint (CLAUDE.md Files, 2 comments) is a scaffolding and MCP configuration submission from June.

The category mix in new submissions points to these needs:
- **Agent orchestration and status:** [#4114](https://github.com/hesreallyhim/awesome-claude-code/issues/4114) hermy, [#4106](https://github.com/hesreallyhim/awesome-claude-code/issues/4106) DevBeacon, [#4104](https://github.com/hesreallyhim/awesome-claude-code/issues/4104) BoxZ Office, [#4102](https://github.com/hesreallyhim/awesome-claude-code/issues/4102) The AI Panel.
- **Security and sandboxing:** [#4126](https://github.com/hesreallyhim/awesome-claude-code/issues/4126) airgap, [#4108](https://github.com/hesreallyhim/awesome-claude-code/issues/4108) Shrike.
- **Usage and cost observability:** [#4124](https://github.com/hesreallyhim/awesome-claude-code/issues/4124) Claude Code Usage, [#4113](https://github.com/hesreallyhim/awesome-claude-code/issues/4113) Carthagent Voyages, [#4105](https://github.com/hesreallyhim/awesome-claude-code/issues/4105) QuotaView.
- **Design and UI skills:** [#4117](https://github.com/hesreallyhim/awesome-claude-code/issues/4117) genjutsu, [#4116](https://github.com/hesreallyhim/awesome-claude-code/issues/4116) Style Mix, [#4109](https://github.com/hesreallyhim/awesome-claude-code/issues/4109) svg-logo-maker.
- **Alternative clients:** [#4121](https://github.com/hesreallyhim/awesome-claude-code/issues/4121) Cherry Blossom (PCB editor), [#4120](https://github.com/hesreallyhim/awesome-claude-code/issues/4120) ForceLookupAI, [#4111](https://github.com/hesreallyhim/awesome-claude-code/issues/4111) CADground.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported today. The only process issues are the two auto-closed submissions (#4123, #4110), which stayed in `validation-pending`. The data doesn't say why. A likely cause is that they failed automated checks such as the repo link or required fields, but that is a guess. [#4113](https://github.com/hesreallyhim/awesome-claude-code/issues/4113) is also labeled `validation-passed` even though its title lacks the `[Resource]:` prefix, as is [#4104](https://github.com/hesreallyhim/awesome-claude-code/issues/4104). That is a minor template-compliance inconsistency.

## 6. Feature Requests & Roadmap Signals
This repo has no product roadmap, so these are signals about list structure only.
- Categories are getting more specific. Submissions use nested categories such as `Observability & Monitoring > Usage & Cost`, `Observability & Monitoring > Session Monitors` and `Agent Orchestration > SDLC`. The taxonomy may need formal sub-categories.
- Usage and cost monitoring now has several competing entries, so it may be due for its own section.
- Entries in "Alternative Clients" (PCB, CAD, macOS menu bar) look more like domain-specific apps built on Claude Code, which may be a poor fit for that category.
- [#4117](https://github.com/hesreallyhim/awesome-claude-code/issues/4117) proposes "Start Here" as a category, which seems questionable for a single plugin.

## 7. User Feedback Summary
There is no direct user feedback, because the issues are submissions. The submissions do show what contributors are building:
- Contributors are moving from standalone scripts to plugins that bundle MCP servers, skills, hooks and slash commands (#4125, #4118, #4114).
- Quota and usage anxiety is visible in #4124, #4113, #4105 and [#4107](https://github.com/hesreallyhim/awesome-claude-code/issues/4107) Antipode, which lets users donate unused weekly usage.
- Guardrails on agent actions are a recurring theme, through PreToolUse hooks and sandboxed execution (#4108, #4126).
- Multi-model setups are growing, with Claude Code alongside Codex and others (#4102, #4106).

## 8. Backlog Watch
- [#436](https://github.com/hesreallyhim/awesome-claude-code/issues/436) has been open about 11.5 months, since 2026-01-03, despite `validation-passed`. It needs a maintainer decision.
- [#2038](https://github.com/hesreallyhim/awesome-claude-code/issues/2038) has been open about 6 months, since 2026-06-15, with `validation-passed`.
- [#3966](https://github.com/hesreallyhim/awesome-claude-code/issues/3966) OursMeme Agent Skills has been open since Dec 11 and was updated today, with no resolution yet.
- [#4105](https://github.com/hesreallyhim/awesome-claude-code/issues/4105) QuotaView has 0 comments and no validation label, so the validator may not have run on it. It needs a check.
- About 25 open `validation-passed` submissions have no matching PRs, so maintainer review is the main constraint on the project right now.

**Project health:** Intake is strong and automated, but there is no merge activity today. The main risk is backlog growth, not quality.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Digest — 2026-12-17

## 1. Today's Overview
Awesome Agent Skills (VoltAgent) had no issue or release activity in the last 24 hours. All activity came from 19 open PRs, mostly new skill submissions (#1751–#1769). None were merged or closed. The project's PR numbers are close to 1,770, so it still attracts a steady flow of submissions. The risk is a review backlog, since maintainers merged nothing today. Activity is high on submissions and low on merges.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today, so no features or fixes advanced. All 19 PRs remain open. The README list is a curated link collection, so merges are how it grows.

## 4. Community Hot Topics
No PR or issue shows comments or 👍 reactions (all are 0, and comment counts are undefined). The topics below are by submission theme, not by engagement.

- **Marketing and content skills**: five or more PRs.
  - [#1757](https://github.com/VoltAgent/awesome-agent-skills/pull/1757) Harmix/open-stanley, a 17-skill content plugin.
  - [#1753](https://github.com/VoltAgent/awesome-agent-skills/pull/1753) Sequenzy email marketing.
  - [#1752](https://github.com/VoltAgent/awesome-agent-skills/pull/1752) naheel0/dev-skills for dev.to writing.
  - [#1754](https://github.com/VoltAgent/awesome-agent-skills/pull/1754) a count update for saas-marketing-agents (90 → 97 agents).
  - [#1769](https://github.com/VoltAgent/awesome-agent-skills/pull/1769) cold-email-skills.
- **MCP-backed skills**: skills that wrap remote or local MCP servers.
  - [#1768](https://github.com/VoltAgent/awesome-agent-skills/pull/1768) memostem.
  - [#1765](https://github.com/VoltAgent/awesome-agent-skills/pull/1765) fitatu-diary.
  - [#1760](https://github.com/VoltAgent/awesome-agent-skills/pull/1760) yowayow.
  - [#1759](https://github.com/VoltAgent/awesome-agent-skills/pull/1759) Kling AI.
- **Developer tooling and context engineering**:
  - [#1763](https://github.com/VoltAgent/awesome-agent-skills/pull/1763) claude-ready, which generates `CLAUDE.md`, rules and hooks.
  - [#1755](https://github.com/VoltAgent/awesome-agent-skills/pull/1755) jops-for-jenkins.
  - [#1751](https://github.com/VoltAgent/awesome-agent-skills/pull/1751) moordeck, for isolated browser workspaces.
  - [#1764](https://github.com/VoltAgent/awesome-agent-skills/pull/1764) diting, a Rust + V8 web engine.
- **Design and mobile**:
  - [#1767](https://github.com/VoltAgent/awesome-agent-skills/pull/1767) app-store-screenshots.
  - [#1766](https://github.com/VoltAgent/awesome-agent-skills/pull/1766) ios-marketing-capture.
  - [#1761](https://github.com/VoltAgent/awesome-agent-skills/pull/1761) code2image-master.
  - [#1758](https://github.com/VoltAgent/awesome-agent-skills/pull/1758) find-design-skills.
- **Official vendor skills**: [#1762](https://github.com/VoltAgent/awesome-agent-skills/pull/1762) depot/skills adds a new "Skills by Depot" section and links it from the "Official Skills by" table.
- **Compliance and niche domains**: [#1756](https://github.com/VoltAgent/awesome-agent-skills/pull/1756) covers Australian privacy and ADM rules.

The underlying need is visibility. Authors want their skills listed in a well-known directory.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported today. Only one PR is a maintenance fix, [#1754](https://github.com/VoltAgent/awesome-agent-skills/pull/1754), which corrects a stale agent count.

## 6. Feature Requests & Roadmap Signals
There are no feature-request issues. The submissions point to these signals:
- **Structural change**: [#1762](https://github.com/VoltAgent/awesome-agent-skills/pull/1762) adds a new vendor section, which would be one of the few structural edits to the list.
- **Category pressure**: Marketing, Development and Testing, and Specialized Domains are growing fastest. Maintainers may need to split or reorganize them.
- **Submission conventions**: contributors cite the `CONTRIBUTING.md` rules, such as the ≤10-word description and an official repo with `SKILL.md` ([#1759](https://github.com/VoltAgent/awesome-agent-skills/pull/1759), [#1755](https://github.com/VoltAgent/awesome-agent-skills/pull/1755), [#1751](https://github.com/VoltAgent/awesome-agent-skills/pull/1751)). The rules appear to be well understood.

## 7. User Feedback Summary
No direct feedback was posted. From the PR descriptions:
- Contributors are mostly skill authors or maintainers promoting their own work, for example [#1766](https://github.com/VoltAgent/awesome-agent-skills/pull/1766) and [#1767](https://github.com/VoltAgent/awesome-agent-skills/pull/1767).
- Skills increasingly ship across several agent platforms. [#1768](https://github.com/VoltAgent/awesome-agent-skills/pull/1768) includes Claude, Cursor and Codex plugin manifests.
- Many submissions give trust signals such as license, stars and CI ([#1758](https://github.com/VoltAgent/awesome-agent-skills/pull/1758), [#1764](https://github.com/VoltAgent/awesome-agent-skills/pull/1764)).
- No satisfaction or dissatisfaction data is available.

## 8. Backlog Watch
- The 19 open PRs span only two days (Dec 16–17). Their age cannot show how long the wider backlog has waited.
- PR numbers reach #1769, but only open PRs updated in the last 24 hours are shown. The full backlog may be larger.
- Items that need quick maintainer action:
  - [#1754](https://github.com/VoltAgent/awesome-agent-skills/pull/1754): a one-line edit that can be merged immediately.
  - [#1762](https://github.com/VoltAgent/awesome-agent-skills/pull/1762): a structural change that needs a decision.
  - [#1756](https://github.com/VoltAgent/awesome-agent-skills/pull/1756): niche regional compliance content. Maintainers should check its fit and quality.
- Maintainers should vet the submissions for quality and relevance, since there is no discussion or review on any of them.

**Health assessment**: Inbound interest is strong. Review and merge throughput is the weak point, with zero merges and zero comments in the window.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*