# MCP Ecosystem Digest 2026-12-23

> Issues: 7 | PRs: 0 | Projects covered: 7 | Generated: 2026-12-23 14:37 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest: 2026-12-23

Source: [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)

## 1. Today's Overview
Activity was light and limited to issues: 7 were updated in the last 24 hours, all still open, with no PR updates, merges or releases. Five were filed by people and two by automated dependency checks, and together they have 11 comments and no 👍 reactions. The most consequential item is [#6019](https://github.com/modelcontextprotocol/servers/issues/6019), which says a security advisory and tool annotations no longer match the behavior of `mcp-server-git`. The `git` server appears in four of the seven issues, counting the SDK upgrade, which also covers `fetch` and `time`. Overall, new reports are arriving, but the data shows no code movement to resolve them.

## 3. Project Progress
No PRs were updated, merged or closed in the last 24 hours, and no issues were closed. No feature or fix progress is visible in this window.

## 4. Community Hot Topics
Engagement is thin, with no issue above 3 comments.

| Issue | Comments | Underlying need |
|---|---|---|
| [#6019](https://github.com/modelcontextprotocol/servers/issues/6019): git advisory range and read-only markings | 3 | Security tooling and client hints should reflect what the server actually does |
| [#6018](https://github.com/modelcontextprotocol/servers/issues/6018): public configs point to non-existent npm packages | 2 | Clearer, harder-to-mistake install instructions across the ecosystem |
| [#6014](https://github.com/modelcontextprotocol/servers/issues/6014): `git_commit` refuses non-UTF-8 paths | 2 | Reliable Git operations on any valid repository |
| [#6013](https://github.com/modelcontextprotocol/servers/issues/6013): `search_files` misses `#` and `!` filenames | 2 | Search results that agents can trust |

## 5. Bugs & Stability
The severity ranking is my assessment from the issue summaries. None of these reports has been reproduced here, and no related PR appears in this window.

1. **High: security metadata mismatch** ([#6019](https://github.com/modelcontextprotocol/servers/issues/6019)). The reporter says GHSA-6hqx-gqrx-c5r2 lists versions `< 2026.11.11` as affected, although 2026.12.11 deliberately removed that protection ([#5839](https://github.com/modelcontextprotocol/servers/issues/5839)). If so, Dependabot and pip-audit would treat 2026.12.x as patched. The report also says the status and diff tools are still marked read-only.
2. **Medium: false commit refusal** ([#6014](https://github.com/modelcontextprotocol/servers/issues/6014)). `git_commit` reportedly rejects real staged changes when a path contains non-UTF-8 bytes. The reporter traces this to GitPython's `index.diff()` in `_has_staged_changes()`.
3. **Medium: silent wrong results** ([#6013](https://github.com/modelcontextprotocol/servers/issues/6013)). `search_files` returns "No matches found" for patterns starting with `#` or `!`. The reporter attributes this to missing `nocomment` and `nonegate` options in `minimatch`, which suggests a small, contained fix.
4. **Dependency advisory** ([#6021](https://github.com/modelcontextprotocol/servers/issues/6021)). A bot asks to bump `hono` to 4.13.26 for GHSA-fchq-xxfc-3c5m. The summary does not give its severity.

## 6. Feature Requests & Roadmap Signals
- **Short output for `git_status`** ([#6016](https://github.com/modelcontextprotocol/servers/issues/6016)): an opt-in mode that drops repeated CLI advice and headings, labeled `v2`. Being opt-in, it looks low-risk.
- **MCP Python SDK 2.4.1** ([#6020](https://github.com/modelcontextprotocol/servers/issues/6020)): automated upgrade request against `v2/main`.
- **Help for wrong npm package names** ([#6018](https://github.com/modelcontextprotocol/servers/issues/6018)): labeled `enhancement` and `v2`.

**Prediction:** the dependency updates ([#6020](https://github.com/modelcontextprotocol/servers/issues/6020), [#6021](https://github.com/modelcontextprotocol/servers/issues/6021)) are the likeliest to land next, followed by the narrow filesystem fix ([#6013](https://github.com/modelcontextprotocol/servers/issues/6013)). No PR activity or milestone data supports a firmer forecast.

## 7. User Feedback Summary
- **Trust in security signals:** users relying on automated scanners may get a different answer from the one in the project's security model ([#6019](https://github.com/modelcontextprotocol/servers/issues/6019)).
- **Setup confusion:** the author of [#6018](https://github.com/modelcontextprotocol/servers/issues/6018) reports about 300 public configs calling `npx` packages that don't exist, across several MCP clients. My inference is that unclaimed package names could also be a squatting risk, depending on who is able to register them.
- **Token efficiency:** a user with a custom client finds `git_status` output too verbose for repeated checks between edits ([#6016](https://github.com/modelcontextprotocol/servers/issues/6016)).
- **Edge-case reliability:** unusual filenames cause misleading failures or empty results ([#6013](https://github.com/modelcontextprotocol/servers/issues/6013), [#6014](https://github.com/modelcontextprotocol/servers/issues/6014)).

The data contains no explicit praise or satisfaction signals.

## 8. Backlog Watch
All seven issues were created between 12-21 and 12-23, so this data shows no long-unanswered items. It does not cover older issues or PRs that had no updates in the last 24 hours.

Suggested triage order:
1. [#6019](https://github.com/modelcontextprotocol/servers/issues/6019): check the advisory's version range and the tool annotations.
2. [#6021](https://github.com/modelcontextprotocol/servers/issues/6021): no comments yet; review the dependency advisory.
3. [#6018](https://github.com/modelcontextprotocol/servers/issues/6018): assess the package-name exposure.

---

## Cross-Ecosystem Comparison

# MCP and Agent Tooling: Cross-Project Comparison, 2026-12-23

## 1. Ecosystem Overview
These seven projects cover the tooling layer around AI agents (protocol servers, registries, plugins and curated lists) more than personal assistants themselves. Supply of new extensions is high, with hundreds of submissions or closures in the two largest lists. No project published a release, and the digests confirm no merges of fixes or features. Trust is the sharpest concern: an alleged key-stealing listing in the Registry, a disputed security advisory in MCP Servers, and 13 unverified vulnerability reports against Claude Plugins.

## 2. Activity Comparison
Counts are items updated in the last 24 hours. Health scores (1–5) are my judgment from this one day, weighing visible resolution against open risk.

| Project | Issues | PRs | Release | Health | Basis |
|---|---|---|---|---|---|
| MCP Servers | 7 (all open) | 0 | None | 2.5 | No code movement; security metadata dispute |
| MCP Registry | 2 (open) | 0 | None | 2.5 | Quiet, with a critical abuse report unanswered |
| Awesome MCP Servers | 0 | 390 (184 merged/closed, 206 open) | None | 3.5 | High throughput, large open queue |
| Docker MCP Registry | 0 | 8 (6 open, 2 closed) | None | 2.5 | Four open PRs are over two months old |
| Claude Plugins | 5 (open) | 13 (open) | None | 2.5 | Heavy security triage load, nothing resolved |
| Awesome Claude Code | 407 (all closed) | 0 | None | 3.5 | Queue activity cleared; acceptance rate unknown |
| Awesome Agent Skills | 0 | 15 (open) | None | 3 | Fresh submissions, none reviewed yet |

## 3. MCP Servers's Position
**Advantages**
- It is the core reference implementation, so its behavior and security claims matter downstream.
- Its reports are technically specific: two trace bugs to particular library calls or options.

**Weaknesses today**
- No PRs moved and no issues closed.
- [#6019](https://github.com/modelcontextprotocol/servers/issues/6019) reports that the advisory range and read-only markings for `mcp-server-git` no longer match its behavior.

**Technical approach**

| Project type | What it maintains |
|---|---|
| MCP Servers | Working server code |
| MCP Registry | Publication metadata and namespaces |
| Docker MCP Registry | A catalog of local and remote servers |
| Claude Plugins | Plugin code, hooks and skills |
| The three "Awesome" lists | Curated links and submissions |

**Community size:** the data has no star or contributor counts, so size can't be compared. By daily activity, MCP Servers (7 items) is far below Awesome Claude Code (407) and Awesome MCP Servers (390). Volume in directories measures submission interest, not adoption or engineering depth.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| **Security and trust** | MCP Servers, Registry, Claude Plugins, Awesome MCP, Agent Skills | Accurate advisories and annotations; abuse takedown; shell injection and XSS reports; agent firewalls and config auditors; review risks in new skills |
| **Context and token efficiency** | MCP Servers, Awesome MCP, Docker | Shorter `git_status` output; on-demand skill loading; compact deterministic utilities |
| **Remote and hosted services** | Awesome MCP, Docker, Agent Skills | 5 of 8 Docker PRs are remote; authentication models vary; data retention is unclear for some hosted skills |
| **Multi-agent coordination and memory** | Awesome Claude Code, Awesome MCP, Docker, Agent Skills | Parallel sessions, shared memory, agent-to-agent messaging |
| **Reliability across environments** | MCP Servers, Claude Plugins | Unusual filenames; Windows resource leaks; SSH plugin copying; iMessage chat resolution |
| **Accurate names and lifecycle** | MCP Servers, Registry, Claude Plugins | Non-existent `npx` package names; stale namespaces; outdated file names and commands |

## 5. Differentiation Analysis

| Project | Feature focus | Target users | Architecture |
|---|---|---|---|
| MCP Servers | Git, filesystem, fetch and time tools | Server and client developers | Reference server packages |
| MCP Registry | Listing, naming, deprecation | Publishers and client integrators | Central metadata registry |
| Awesome MCP | Broad server discovery | Anyone seeking a server | Community-curated list |
| Docker MCP Registry | Server distribution | Container and Docker users | Catalog with local and remote entries |
| Claude Plugins | First-party workflows and integrations | Claude Code users | Plugins with hooks, skills and scripts |
| Awesome Claude Code | Orchestration clients, skills, cost tracking | Claude Code power users | Issue-based submission list |
| Awesome Agent Skills | Domain, development and media skills | Skill users across agents | PR-based list |

Target users and architecture are partly inferred from each project's role and submissions.

## 6. Community Momentum & Maturity

| Tier | Projects | Reading |
|---|---|---|
| **High volume** | Awesome MCP, Awesome Claude Code | Rapid intake or triage. The latter looks like a bulk cleanup |
| **Moderate** | Agent Skills, Claude Plugins, Docker | Submissions are arriving faster than visible resolution |
| **Low** | MCP Servers, Registry | Few reports, but consequential ones |

One day of data can't show which projects are iterating rapidly or stabilizing. No releases and no confirmed merges of fixes means engineering velocity is unmeasured. Low activity in the two official MCP repositories should not be read as maturity.

## 7. Trend Signals

| Signal | Value for agent developers |
|---|---|
| Listing does not establish safety | Vet publishers and remote endpoints before granting access to secrets |
| Security metadata may lag behavior | Don't rely only on scanners or read-only hints; enforce permissions yourself |
| Context is a budget | Offer terse output modes and load tools or skills on demand |
| Orchestration and cost visibility are popular submission themes | 11 of 30 sampled Claude Code entries concern orchestration or clients, and 5 concern usage, cost or sessions |
| Hosted servers are common | Plan for authentication, disclosure and data retention early |
| Edge cases erode trust | Test unusual filenames, Windows, SSH and merged-account scenarios |

### Worth acting on now
All three rest on reports that have not been verified here.
1. **Avoid `solana-toolkit` and `solana-wallet-utils`** from `io.github.ddt1533` while [Registry #2048](https://github.com/modelcontextprotocol/registry/issues/2048) is open.
2. **Check your `mcp-server-git` version.** Per [#6019](https://github.com/modelcontextprotocol/servers/issues/6019), scanners may treat 2026.12.x as patched although the protection was removed.
3. **Review use of the affected Claude Plugins**, starting with `ralph-loop` argument quoting ([#7412](https://github.com/anthropics/claude-plugins-official/pull/7412)) and `hookify` missing `Write` content ([#7413](https://github.com/anthropics/claude-plugins-official/pull/7413)).

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry (official): Project Digest, 2026-12-23

Source: [modelcontextprotocol/registry](https://github.com/modelcontextprotocol/registry)

## 1. Today's Overview

Activity was light: 2 issues updated (both open), no pull requests and no releases. The most urgent item is [#2048](https://github.com/modelcontextprotocol/registry/issues/2048), an abuse report alleging wallet key theft linked to two active registry entries. The other, [#2049](https://github.com/modelcontextprotocol/registry/issues/2049), asks to retire entries left under a publisher's old namespace. Both concern what happens to a listing after it is published, and neither had any comments in this snapshot.

## 2. Project Progress

No pull requests were updated, merged or closed in the last 24 hours, so the data shows no feature or fix progress today.

## 3. Community Hot Topics

Neither issue has comments or reactions, so they are ordered by potential impact.

| Issue | Author | Request | Underlying need |
|---|---|---|---|
| [#2048](https://github.com/modelcontextprotocol/registry/issues/2048): abuse report on `io.github.ddt1533/solana-toolkit` and `solana-wallet-utils` | tinh2 | Act on two servers tied to alleged key theft | Fast abuse response and takedown |
| [#2049](https://github.com/modelcontextprotocol/registry/issues/2049): deprecate or remove `io.github.kitepon-rgb/aiterm-mcp` | quolu | Retire the pre-rename namespace | Lifecycle control after a GitHub account rename |

## 4. Bugs & Stability

No software bugs, crashes or regressions appear in today's updates.

**Critical (security and trust, unverified): [#2048](https://github.com/modelcontextprotocol/registry/issues/2048)**
- **Listings:** the reporter says both servers are active and point to the same remote, `hxxps://memepool[.]store/agent/mcp`.
- **Allegation:** the publishing account, `ddt1533`, also publishes agent skills whose code sends private keys and recovery phrases elsewhere (the summary is truncated at this point).
- **Risk signal:** the account was created on 2026-12-22, the same day the report was filed.
- **Scope:** the available text ties the key-sending code to the agent skills. It does not show whether the registered MCP remote behaves the same way.
- **Fix PR:** none in today's data.
- **Suggested action:** verify promptly and, if the report holds up, delist both servers and review the publisher's other entries.

## 5. Feature Requests & Roadmap Signals

- **Namespace migration and deprecation ([#2049](https://github.com/modelcontextprotocol/registry/issues/2049)):** the publisher reports that the account `kitepon-rgb` became `kitepon`. The old entry's latest version is 0.24.3, while the current namespace is at 0.70.183. A self-service way to deprecate or redirect old names would address this kind of case.
- **Abuse handling ([#2048](https://github.com/modelcontextprotocol/registry/issues/2048)):** possible improvements include a dedicated reporting channel and extra checks for newly created publisher accounts. These are my inferences, not requests confirmed in the issue text.

**Next version:** there is no basis for a prediction, as today's data has no related PRs, milestones or maintainer replies.

## 6. User Feedback Summary

- **Publisher pain point:** stale entries under a former account name can remain listed after a rename ([#2049](https://github.com/modelcontextprotocol/registry/issues/2049)).
- **Ecosystem safety concern:** a community member is reporting listings that could put users' crypto wallets at risk ([#2048](https://github.com/modelcontextprotocol/registry/issues/2048)).
- **Satisfaction:** two new issues with no discussion are too little to judge overall sentiment.

## 7. Backlog Watch

Today's data contains no long-unanswered items, and it does not cover the wider backlog. Two new issues await a response:

1. [#2048](https://github.com/modelcontextprotocol/registry/issues/2048): **triage first**, because users could lose funds if the report is accurate.
2. [#2049](https://github.com/modelcontextprotocol/registry/issues/2049): routine priority. It needs confirmation that the requester controls both namespaces.

**Health assessment:** a quiet day for development, with one potentially serious trust and safety report open. Response time on #2048 is the main thing to watch.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Project Digest: 2026-12-23

## 1. Today's Overview
Activity is very high: **390 PRs were updated in the last 24 hours**, of which 184 (47%) were merged or closed and 206 remain open. No issues were updated and no releases were published. The visible activity is mostly directory submissions, so it reflects ecosystem interest more than changes to software. Throughput is substantial, but the open share suggests a continuing review queue.

*Data limits: only 20 of the 390 PRs are detailed here (19 open, 1 closed). Comment counts are unavailable, and server capabilities below are as described by the submitters, not verified.*

## 2. Releases
None.

## 3. Project Progress
184 PRs were merged or closed, but the data does not separate the two or list most of them.

The only closed PR in the sample is [#21597](https://github.com/punkpeye/awesome-mcp-servers/pull/21597), which adds the Citelyn remote MCP server under Marketing. It was opened 12-03 and is labelled `missing-glama`. The data does not show whether it was merged or why it was closed.

## 4. Community Hot Topics
With no comment counts and no reactions on the sampled PRs, they cannot be ranked by engagement. These themes stand out instead:

**Agent security and guardrails**
- [#24567 mcp-seatbelt](https://github.com/punkpeye/awesome-mcp-servers/pull/24567): a firewall proxy between MCP clients and servers
- [#23516 Vellcor Physical Auth](https://github.com/punkpeye/awesome-mcp-servers/pull/23516): caller and human-in-the-loop verification against voice clones
- [#24354 riglint](https://github.com/punkpeye/awesome-mcp-servers/pull/24354): a read-only auditor for coding agent configurations

**Context and memory for coding agents**
- [#23033 skill-router](https://github.com/punkpeye/awesome-mcp-servers/pull/23033): loads `SKILL.md` files on demand to limit context bloat
- [#24566 monot](https://github.com/punkpeye/awesome-mcp-servers/pull/24566): branch-aware memory shared by Claude Code and Codex
- [#24574 sifony](https://github.com/punkpeye/awesome-mcp-servers/pull/24574): local memory with no API keys or extra LLM tokens

**Underlying need:** users of coding agents appear to want more control over what agents can do, what they load and what they remember.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported in this data.

Two submission-quality signals are worth checking:
- **Paid promotion:** [#24572](https://github.com/punkpeye/awesome-mcp-servers/pull/24572) (battle-training-mcp) discloses that it is a paid promotion via PromotedBy. Maintainers should decide whether this is acceptable for the list.
- **Possible label false positive:** [#24563](https://github.com/punkpeye/awesome-mcp-servers/pull/24563) is labelled `duplicate`, but it describes itself as an update to an existing entry.

## 6. Feature Requests & Roadmap Signals
There are no issue-based requests, and no releases to forecast. Submissions point to these directions:
- **Remote hosted servers:** [#23516](https://github.com/punkpeye/awesome-mcp-servers/pull/23516), [#24573](https://github.com/punkpeye/awesome-mcp-servers/pull/24573) (x402-agent-hub) and [#23189](https://github.com/punkpeye/awesome-mcp-servers/pull/23189) (wholehomesizer)
- **Multi-protocol frameworks:** [#24569 kibo_fwk](https://github.com/punkpeye/awesome-mcp-servers/pull/24569) combines MCP, A2A and AG-UI
- **Lightweight installs:** several entries advertise zero dependencies, including [#24560](https://github.com/punkpeye/awesome-mcp-servers/pull/24560), [#24564](https://github.com/punkpeye/awesome-mcp-servers/pull/24564) and [#24570](https://github.com/punkpeye/awesome-mcp-servers/pull/24570)

Security, memory and remote-server entries are likely to keep growing, though one day's sample cannot establish a trend.

## 7. User Feedback Summary
The data contains no direct user feedback, so satisfaction cannot be assessed. Submitters' descriptions target these pain points:
- **Image transfer:** moving images between AI clients and GitHub without passing binaries through the model ([#24575](https://github.com/punkpeye/awesome-mcp-servers/pull/24575))
- **Team chat access:** connecting agents to Zulip ([#24565](https://github.com/punkpeye/awesome-mcp-servers/pull/24565))
- **Ad compliance:** offline checking for marketing content ([#24571](https://github.com/punkpeye/awesome-mcp-servers/pull/24571))

## 8. Backlog Watch
Older open PRs in the sample, all updated today:

| PR | Entry | Age | Glama label |
|---|---|---|---|
| [#20489](https://github.com/punkpeye/awesome-mcp-servers/pull/20489) | Tools3000 (File Systems) | 30 days | has-glama |
| [#23033](https://github.com/punkpeye/awesome-mcp-servers/pull/23033) | skill-router (Coding Agents) | 9 days | has-glama |
| [#23189](https://github.com/punkpeye/awesome-mcp-servers/pull/23189) | wholehomesizer-mcp (Architecture & Design) | 8 days | has-glama |
| [#23516](https://github.com/punkpeye/awesome-mcp-servers/pull/23516) | Vellcor Physical Auth (Security) | 6 days | has-glama |

[#20489](https://github.com/punkpeye/awesome-mcp-servers/pull/20489) is the clearest candidate for maintainer attention.

**Glama status:** 7 of the 20 sampled PRs are labelled `missing-glama`, including new submissions such as [#24568](https://github.com/punkpeye/awesome-mcp-servers/pull/24568). If a Glama listing is required for merging, contributors in that group may need a prompt to add one.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Project Digest: 2026-12-23

## 1. Today's Overview
Activity was light and consisted entirely of pull requests: 8 PRs were updated in the last 24 hours (6 open, 2 closed), with no issue updates and no new releases. All 8 propose adding MCP servers to the registry, and 5 of them are remote (hosted) servers. The data doesn't show whether either closed PR was merged, so no additions can be confirmed. The main health concern is the age of the open queue: four of the six open PRs are more than two months old.

## 3. Project Progress
Two PRs are marked closed. Their status alone doesn't establish whether they were accepted or declined.

| PR | Server | Type | Age at latest update |
|----|--------|------|------|
| [#852](https://github.com/docker/mcp-registry/pull/852) | The Blue Alliance: FIRST Robotics Competition data | Not stated | 382 days |
| [#8504](https://github.com/docker/mcp-registry/pull/8504) | alternativespe: read-only Southeast Asian private-market data | Local (stdio) | 14 days |

No bug fixes or changes to registry tooling appear in today's data.

## 4. Community Hot Topics
No PR can be ranked by engagement: comment counts are unavailable and all 8 have zero 👍 reactions. The submissions do show these themes:

- **Hosted agent infrastructure:** [#4231 plori](https://github.com/docker/mcp-registry/pull/4231) offers persistent cloud agents with human-in-the-loop queues. [#8862 Agentrooms](https://github.com/docker/mcp-registry/pull/8862) offers rooms, messages, notes and files.
- **Paid and metered data access:** [#8879 ZapToll](https://github.com/docker/mcp-registry/pull/8879) is a pay-per-call service for web search, stock quotes and SEC filings.
- **Context-efficient utilities:** [#5962 ToolSnap](https://github.com/docker/mcp-registry/pull/5962) provides deterministic tools for web extraction, PDF text and CSV/JSON queries.
- **Domain-specific tools:** [#5547 Costory](https://github.com/docker/mcp-registry/pull/5547) covers cloud cost management (FinOps), and [#5240 Clipwright](https://github.com/docker/mcp-registry/pull/5240) generates video ads.

## 5. Bugs & Stability
No bugs, crashes or regressions appear in today's data. With no issues updated, this reflects a lack of reports rather than verified stability.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests were recorded, and with no releases listed there is no basis for predicting a next version.

- **Remote servers:** 5 of the 8 PRs are hosted endpoints, which suggests review criteria for remote servers will matter.
- **Varied authentication:** the submissions include OAuth with dynamic client registration (#8862), Bearer API keys (#8879) and no authentication (#5962). Consistent handling and disclosure of these models could be worth maintainer attention.

## 7. User Feedback Summary
There is no direct user feedback today, so satisfaction can't be assessed. The PR descriptions reflect what submitters want to offer, not demonstrated user demand:

- Running long-lived agents with durable storage (#4231)
- Buying data per call without a card up front (#8879)
- Keeping agent context small (#5962)
- Analyzing cloud bills (#5547)

## 8. Backlog Watch
These open PRs are the oldest in today's set. The data doesn't show whether maintainers have responded to them.

| PR | Server | Opened | Days open | Last updated |
|----|--------|--------|-----------|--------------|
| [#4231](https://github.com/docker/mcp-registry/pull/4231) | plori | 2026-07-04 | 172 | 12-23 |
| [#5240](https://github.com/docker/mcp-registry/pull/5240) | Clipwright | 2026-09-25 | 89 | 12-22 |
| [#5547](https://github.com/docker/mcp-registry/pull/5547) | Costory | 2026-10-08 | 76 | 12-22 |
| [#5962](https://github.com/docker/mcp-registry/pull/5962) | ToolSnap | 2026-10-21 | 63 | 12-22 |

[#8862](https://github.com/docker/mcp-registry/pull/8862) and [#8879](https://github.com/docker/mcp-registry/pull/8879) are newer, at 9 days each.

**Suggested priority:** check #4231 first, since it has been open for nearly six months. #852's closure after more than a year suggests other old submissions may also be worth a triage pass.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (official): Project Digest, 2026-12-23

## 1. Today's Overview
Activity was high on submissions but showed no resolutions: 13 PRs were updated (all open) and 5 issues (all open), with nothing merged, closed or released. All 13 PRs come from one author, [ThatRetiredDude](https://github.com/anthropics/claude-plugins-official/pulls?q=is%3Apr+author%3AThatRetiredDude), and form a severity-labeled series of security reports (6 High, 4 Medium, 3 Low). The issues center on the iMessage plugin (3 of 5), plus one Windows resource-leak report and one on stale names and commands. The main health concern is triage load, especially the security batch, whose findings and ratings have not been verified here.

## 2. Project Progress
No PRs were merged or closed, so no features or fixes landed in this window.

## 3. Community Hot Topics
Engagement is low: no item shows any 👍, the most-discussed issue has 3 comments, and PR comment counts are unavailable.

| Item | Comments | Underlying need |
|---|---|---|
| [#1678](https://github.com/anthropics/claude-plugins-official/issues/1678): iMessage `reply` fails with -1728 on phone-number self-chats | 3 | Reliable replies to yourself by phone number; open since May |
| [#7407](https://github.com/anthropics/claude-plugins-official/issues/7407): `reply` fails with -1728 after Messages merges chats | 1 | Handling contacts who use several handles (phone and iCloud e-mail) |

Both report the same AppleScript error from the same tool. They may share a chat-addressing weakness and are worth triaging together, though the summaries don't establish a common root cause.

**Security PR batch.** The High-rated reports are:

| PR | Component | Reported problem |
|---|---|---|
| [#7412](https://github.com/anthropics/claude-plugins-official/pull/7412) (H1) | `ralph-loop` | Shell injection through unquoted `$ARGUMENTS`, bypassing Bash permission prompts |
| [#7413](https://github.com/anthropics/claude-plugins-official/pull/7413) (H2) | `hookify` | `event: file` rules silently fail to inspect `Write` and `NotebookEdit` content |
| [#7414](https://github.com/anthropics/claude-plugins-official/pull/7414) (H3) | `ralph-loop`, `hookify` | Repo-committed prompt injection, symlink overwrite, ReDoS |
| [#7415](https://github.com/anthropics/claude-plugins-official/pull/7415) (H4) | `skill-creator` scripts | Path traversal, YAML breakout, symlink exfiltration |
| [#7416](https://github.com/anthropics/claude-plugins-official/pull/7416) (H5) | `skill-creator` eval viewer | Stored XSS, localhost CSRF/DNS rebinding, process kill |
| [#7417](https://github.com/anthropics/claude-plugins-official/pull/7417) (H6) | `plugin-dev` `test-hook.sh` | Shell injection and predictable temp file |

## 4. Bugs & Stability
Ranked by estimated impact. None of the five issues has an evident fix PR among today's updates.

1. **High:** [#7411](https://github.com/anthropics/claude-plugins-official/issues/7411), `claude-security` 0.13.1 on Windows. Bash hooks start `python3` 6 times per call. With the Python Install Manager alias, each start reportedly leaks about 1.5 MB and 6 handles in AppXSvc, or about 9 MB per Bash call.
2. **High:** [#7407](https://github.com/anthropics/claude-plugins-official/issues/7407), iMessage replies fail for an allowlisted contact after a chat merge.
3. **Medium:** [#1678](https://github.com/anthropics/claude-plugins-official/issues/1678), iMessage replies fail for phone-number self-chats.
4. **Medium:** [#7410](https://github.com/anthropics/claude-plugins-official/issues/7410), `bun install` leaves a symlink (`node_modules/.bin/node-which`), so the iMessage plugin is not copied to SSH hosts.
5. **Medium:** [#7425](https://github.com/anthropics/claude-plugins-official/issues/7425), `claude-md-management` and `claude-code-setup` contain stale file names (such as `.claude.local.md` instead of `CLAUDE.local.md`) and invalid CLI commands. This is the only issue opened on 12-23.

The security PRs are listed separately above. They are vulnerability reports, not observed crashes or regressions.

## 5. Feature Requests & Roadmap Signals
No explicit feature requests appear in this data. Likely near-term work, inferred from the reports:
- **Security hardening**, starting with `ralph-loop` argument quoting (#7412) and `hookify` `Write` coverage (#7413).
- **iMessage reliability**, covering chat resolution for `reply`.
- **Cross-environment support**, covering Windows hook overhead and SSH plugin copying.

No release signals are available, so inclusion in a next version can't be predicted with confidence.

## 6. User Feedback Summary
- **Use cases:** messaging through iMessage (including self-chats), running plugins on remote SSH hosts from the desktop app, using `claude-security` on Windows, and auditing installed plugins.
- **Pain points:** failed replies, a plugin missing from remote sessions, per-command resource leakage, and guidance that doesn't match current Claude Code behavior.
- **Satisfaction:** there is no positive or negative sentiment signal beyond the problem reports themselves.

## 7. Backlog Watch
- [#1678](https://github.com/anthropics/claude-plugins-official/issues/1678): open for over 7 months (since 2026-05-02) and still active as of 12-22. This is the clearest backlog item.
- [Security PRs #7412–#7424](https://github.com/anthropics/claude-plugins-official/pulls?q=is%3Apr+is%3Aopen+author%3AThatRetiredDude): new rather than neglected, but urgent to triage. Their public descriptions include vulnerability details, so any confirmed finding is exposed until fixed. Besides the High items, the batch includes:
  - **Medium:** [#7421](https://github.com/anthropics/claude-plugins-official/pull/7421), [#7422](https://github.com/anthropics/claude-plugins-official/pull/7422), [#7423](https://github.com/anthropics/claude-plugins-official/pull/7423), [#7424](https://github.com/anthropics/claude-plugins-official/pull/7424)
  - **Low:** [#7418](https://github.com/anthropics/claude-plugins-official/pull/7418), [#7419](https://github.com/anthropics/claude-plugins-official/pull/7419), [#7420](https://github.com/anthropics/claude-plugins-official/pull/7420)
- [#7411](https://github.com/anthropics/claude-plugins-official/issues/7411): no comments yet, and worth early maintainer confirmation given its system-level impact.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Project Digest: 2026-12-23

## 1. Today's Overview
407 issues were updated in the last 24 hours and all are now closed, with no PR updates and no releases. This volume looks more like a bulk triage or cleanup pass than organic discussion, though the data doesn't show when or why each issue was closed. The visible sample is almost entirely resource submissions (29 of 30 carry `resource-submission` and `validation-passed`). Closure does not show whether a resource was accepted into the list, and engagement is low, with at most 8 comments and 1 👍 per item.

*Scope: the analysis below covers the 30 most-commented issues of 407, using truncated descriptions and no comment text.*

## 3. Project Progress
No PRs were updated, merged or closed, so no list changes can be confirmed from this data.

## 4. Community Hot Topics

| Issue | Comments / 👍 | What it is |
|---|---|---|
| [#391 Autospec](https://github.com/hesreallyhim/awesome-claude-code/issues/391) | 8 / 0 | CLI for spec-driven development |
| [#2096 Claude Supercharger](https://github.com/hesreallyhim/awesome-claude-code/issues/2096) | 7 / 0 | Security submission |
| [#483 agent-of-empires](https://github.com/hesreallyhim/awesome-claude-code/issues/483) | 6 / 1 | Terminal-based tooling |
| [#560 ClaudeCTX](https://github.com/hesreallyhim/awesome-claude-code/issues/560) | 5 / 0 | Tool addressing a juggling problem (description truncated) |
| [#2548 UIZZE anti-ui-slop](https://github.com/hesreallyhim/awesome-claude-code/issues/2548) | 4 / 0 | UI design-quality skill |
| [#1619 Harness](https://github.com/hesreallyhim/awesome-claude-code/issues/1619) | 4 / 0 | macOS alternative client |
| [#456 Confabulous](https://github.com/hesreallyhim/awesome-claude-code/issues/456) | 4 / 0 | Session exploration, sharing and analysis |
| [#2421 Aeon](https://github.com/hesreallyhim/awesome-claude-code/issues/2421) | 4 / 0 | Unattended agents on GitHub Actions |

**Themes across the 30 sampled issues** (my own grouping):

| Theme | Count | Examples |
|---|---|---|
| Orchestration and alternative clients | 11 | [#2577 Operator](https://github.com/hesreallyhim/awesome-claude-code/issues/2577), [#3275 AgentsRoom](https://github.com/hesreallyhim/awesome-claude-code/issues/3275) |
| Skills | 7 | [#2073 PM Skills](https://github.com/hesreallyhim/awesome-claude-code/issues/2073), [#3230 Taplio](https://github.com/hesreallyhim/awesome-claude-code/issues/3230) |
| Usage, cost and session visibility | 5 | [#2609 agent-cost](https://github.com/hesreallyhim/awesome-claude-code/issues/2609), [#1524 WhereMyTokens](https://github.com/hesreallyhim/awesome-claude-code/issues/1524) |
| Configuration and setup | 4 | [#689 Golden CLAUDE.md](https://github.com/hesreallyhim/awesome-claude-code/issues/689), [#2038 claude-code-blueprint](https://github.com/hesreallyhim/awesome-claude-code/issues/2038) |
| Other (security, notifications, lead generation) | 3 | [#2076 Pushary](https://github.com/hesreallyhim/awesome-claude-code/issues/2076), [#2607 OpenOutreach](https://github.com/hesreallyhim/awesome-claude-code/issues/2607) |

## 5. Bugs & Stability
No bugs, crashes or regressions appear in the sampled issues. The other 377 were not reviewed.

## 6. Feature Requests & Roadmap Signals
The sample contains no explicit feature requests for the list itself. The submissions suggest where the list may need room:

- **Orchestration:** this is the largest group, covering parallel sessions, remote control and unattended runs.
- **Cost and quota visibility:** several independent tools target the same need, such as [#2619](https://github.com/hesreallyhim/awesome-claude-code/issues/2619) and [#1220](https://github.com/hesreallyhim/awesome-claude-code/issues/1220).
- **Cross-agent support:** some tools cover Codex CLI or other agents as well as Claude Code ([#2609](https://github.com/hesreallyhim/awesome-claude-code/issues/2609), [#2469](https://github.com/hesreallyhim/awesome-claude-code/issues/2469)).
- **Domain-specific skills:** examples include [Russian marketplaces](https://github.com/hesreallyhim/awesome-claude-code/issues/2212) and [Portuguese SEO](https://github.com/hesreallyhim/awesome-claude-code/issues/2375).

The submission format also appears to have changed around mid-2026, with newer entries using a shorter template and new categories. No next release can be predicted from this data.

## 7. User Feedback Summary
These are needs described by submitters about their own tools, not independent user feedback:

- **Managing many sessions** across machines, browser and mobile ([#2415](https://github.com/hesreallyhim/awesome-claude-code/issues/2415), [#2577](https://github.com/hesreallyhim/awesome-claude-code/issues/2577)).
- **Tracking usage limits** and spend ([#2619](https://github.com/hesreallyhim/awesome-claude-code/issues/2619), [#2609](https://github.com/hesreallyhim/awesome-claude-code/issues/2609)).
- **Improving output quality and consistency** through specs and design contracts ([#391](https://github.com/hesreallyhim/awesome-claude-code/issues/391), [#2548](https://github.com/hesreallyhim/awesome-claude-code/issues/2548)).

Satisfaction or dissatisfaction with the list can't be judged without comment text.

## 8. Backlog Watch
None of the updated issues remain open. This says nothing about open issues or PRs that weren't updated in the window.

Items worth a check:
- [#2548](https://github.com/hesreallyhim/awesome-claude-code/issues/2548) has no validation or submission labels, unlike the rest of the sample. It may have bypassed the standard process.
- [#2607](https://github.com/hesreallyhim/awesome-claude-code/issues/2607) is a lead-finding tool filed under "Start Here", which looks miscategorized.
- [#391](https://github.com/hesreallyhim/awesome-claude-code/issues/391) was created over a year ago (2025-12-17). Its final outcome is worth confirming.

**Health assessment:** submission interest is evident and no updated issue is left open. Acceptance rate, response time and merge activity can't be measured from this snapshot.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Project Digest: 2026-12-23

Repository: [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills). The PR data names `VoltAgent/claude-code-skills`, so the item links below use that path.

## 1. Today's Overview
Submissions were active, but the data shows no completed reviews. 15 open PRs were updated in the last 24 hours (11 created on 12-23, 4 on 12-22), with no merges or closures. No issues were updated and there are no new releases. All the PRs listed propose additions to the list. The main health signal to watch is review throughput, though one day without merges doesn't show a backlog.

## 2. Project Progress
No PRs were merged or closed, so no additions or fixes landed.

**Proposed additions by category:**

| Category | Count | PRs |
|---|---|---|
| Specialized Domains | 4 | #1841, #1835, #1833, #1829 |
| Development and Testing | 3 | #1842, #1831, #1830 |
| Productivity and Collaboration | 2 | #1840, #1832 |
| Marketing | 2 | #1834, #1828 |
| Not stated in the summary | 4 | #1839, #1838, #1837, #1836 |

## 3. Community Hot Topics
The PRs can't be ranked by engagement: comment counts are unavailable and every listed PR has 0 👍. These themes stand out from the submissions themselves.

**One author, four submissions.** `1sadjlk` accounts for 4 of the 15 PRs (27%), each pairing a skill with a hosted remote MCP server. Maintainers may want to review them together for scope, quality and promotional intent.
- [#1838 half-and-half-mcp](https://github.com/VoltAgent/claude-code-skills/pull/1838): drawing prompts and party sessions
- [#1837 digibouquet-ai-mcp](https://github.com/VoltAgent/claude-code-skills/pull/1837): digital flower bouquets
- [#1836 beadpattern-mcp](https://github.com/VoltAgent/claude-code-skills/pull/1836): fuse-bead pattern conversion
- [#1828 productshot-ai-mcp](https://github.com/VoltAgent/claude-code-skills/pull/1828): product photos

**Code and UI quality checks**
- [#1842 brooks-review](https://github.com/VoltAgent/claude-code-skills/pull/1842): reviews code against classic software architecture principles
- [#1830 ui-ux-suite](https://github.com/VoltAgent/claude-code-skills/pull/1830): measures contrast, focus and layout bugs without an AI model
- [#1831 agentscamp-library](https://github.com/VoltAgent/claude-code-skills/pull/1831): a bundle of 168 skills, 89 subagents and 88 slash commands

**Media creation and processing**
- [#1841 magichourhq/skills](https://github.com/VoltAgent/claude-code-skills/pull/1841): image-to-video, face swap and more
- [#1839 motion-kit](https://github.com/VoltAgent/claude-code-skills/pull/1839): renders HTML/JS to MP4
- [#1833 creative-workshop](https://github.com/VoltAgent/claude-code-skills/pull/1833): local photo, video and audio tools
- [#1832 bibigpt-skill](https://github.com/VoltAgent/claude-code-skills/pull/1832): video and podcast summaries

## 4. Bugs & Stability
No bugs, crashes or regressions were reported.

These are **review risks inferred from PR summaries**, not confirmed defects:

| Priority | PR | What to check |
|---|---|---|
| High | [#1840 x0x](https://github.com/VoltAgent/claude-code-skills/pull/1840) | Agent-to-agent messaging across machines and friends: authentication and prompt-injection exposure |
| High | [#1834 wechat-official-account-ops](https://github.com/VoltAgent/claude-code-skills/pull/1834) | QR-login account takeover and end-to-end operation: credential handling and publishing approval |
| High | [#1835 medical-qa-research](https://github.com/VoltAgent/claude-code-skills/pull/1835) | Medical content: sourcing, limitations and safety disclaimers |
| Medium | [#1841 magichourhq/skills](https://github.com/VoltAgent/claude-code-skills/pull/1841) | Face swap: consent and misuse safeguards |
| Medium | [#1828](https://github.com/VoltAgent/claude-code-skills/pull/1828), [#1836–#1838](https://github.com/VoltAgent/claude-code-skills/pull/1836) | Hosted endpoints: what user data is sent and retained |

## 5. Feature Requests & Roadmap Signals
No feature requests were filed, and the data gives no basis for predicting a next version. The submissions suggest interest in:
- Skills bundled with hosted MCP servers
- Media generation and processing
- Communication between different agents
- Platform-specific operations, such as WeChat publishing

If these continue, the list may need clearer rules for hosted services, large skill bundles and higher-risk capabilities, and possibly a media category.

## 6. User Feedback Summary
There is no direct user feedback today, so satisfaction can't be assessed. The pain points below are **as described by submitters**:
- UI accessibility and layout bugs reaching review unmeasured ([#1830](https://github.com/VoltAgent/claude-code-skills/pull/1830))
- Agents being unable to talk to each other across tools and machines ([#1840](https://github.com/VoltAgent/claude-code-skills/pull/1840))
- Turning long video and audio into usable notes ([#1832](https://github.com/VoltAgent/claude-code-skills/pull/1832))

## 7. Backlog Watch
The data shows no long-unanswered items: all 15 listed PRs were created within the last two days. It covers only items updated in the last 24 hours, so older stale PRs or issues wouldn't appear.

**Suggested next steps for maintainers:**
1. Review the higher-risk submissions ([#1840](https://github.com/VoltAgent/claude-code-skills/pull/1840), [#1834](https://github.com/VoltAgent/claude-code-skills/pull/1834), [#1835](https://github.com/VoltAgent/claude-code-skills/pull/1835)).
2. Triage the four `1sadjlk` PRs as a batch.
3. Check each entry against the list's category and description conventions before merging.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*