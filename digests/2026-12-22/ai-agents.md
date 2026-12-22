# MCP Ecosystem Digest 2026-12-22

> Issues: 7 | PRs: 0 | Projects covered: 7 | Generated: 2026-12-22 14:45 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest: 2026-12-22

## 1. Today's Overview
MCP Servers saw moderate issue activity and no code movement in the last 24 hours: 7 issues updated (all open), no PRs updated and no releases. All 7 were created on 2026-12-21, so this is fresh intake rather than old threads resurfacing. The reports focus on the `filesystem` and `git` servers, including three detailed correctness bugs from one contributor, [MicroMilo](https://github.com/modelcontextprotocol/servers/issues/6012). Nothing was closed and discussion is thin (at most 1 comment per issue), so triage and fixes are still pending.

## 2. Project Progress
No PRs were merged, closed or updated today, so no features or fixes advanced.

## 3. Community Hot Topics
No issue stands out by engagement: five have 1 comment, two have none, and none has a 👍. These have the widest implications:

- **[#6018](https://github.com/modelcontextprotocol/servers/issues/6018): public configs referencing nonexistent npm packages.** The reporter says about 300 public configs call `npx` on `server-fetch`, `server-git` or `server-sqlite` packages that don't exist. The underlying need is clearer guidance on which servers install through npm and which through Python tooling.
- **[#6015](https://github.com/modelcontextprotocol/servers/issues/6015): use `mcp-server-diff`'s comment action in CI.** SamMorrowDrums proposes replacing the custom sticky comment to reduce maintenance work.
- **[#6017](https://github.com/modelcontextprotocol/servers/issues/6017): character count in `get_file_info`.** This reflects a need to check file size against client limits before reading.

## 4. Bugs & Stability
No crashes or regressions appear in today's reports. The severity ranking below is my assessment from the issue summaries; I have not reproduced the bugs. No PRs were updated today, so no fix activity is visible.

| Rank | Issue | Server | Impact |
|---|---|---|---|
| 1 (Medium-High) | [#6013](https://github.com/modelcontextprotocol/servers/issues/6013) | filesystem | `search_files` reports "No matches found" for filenames starting with `#` or `!`. The failure is silent, so an agent may conclude the file doesn't exist. |
| 2 (Medium) | [#6012](https://github.com/modelcontextprotocol/servers/issues/6012) | filesystem | `excludePatterns` without `*` are still treated as globs (`?`, `[...]`, `{...}`, `!`, `#`), contrary to the documented name matching. This affects `search_files` and `directory_tree`. |
| 3 (Medium) | [#6014](https://github.com/modelcontextprotocol/servers/issues/6014) | git | `git_commit` wrongly refuses staged changes when a staged path has non-UTF-8 bytes. It blocks the operation, but only in an edge case. |

#6012 and #6013 both stem from glob handling and could be reviewed together.

## 5. Feature Requests & Roadmap Signals
- **[#6016](https://github.com/modelcontextprotocol/servers/issues/6016): opt-in short output for `git_status`.** It aims to cut repeated advice and labels from agent context.
- **[#6017](https://github.com/modelcontextprotocol/servers/issues/6017): character count in file info.** It is a small, additive change.

Both carry `enhancement` and `v2` labels, as does #6018. A label alone doesn't show that maintainers have committed to them. My tentative view is that the glob fixes (#6012, #6013) are the likeliest near-term changes because they concern documented behavior. Of the features, #6016 looks like a good candidate since it is opt-in.

## 6. User Feedback Summary
- **Client output limits:** the #6017 reporter describes what appears to be an undocumented limit of about 50,000 characters in LM Studio.
- **Context cost:** the #6016 reporter, using a custom Python client, finds `git_status` output too verbose for repeated checks between edits.
- **Setup confusion:** #6018 suggests that package naming across ecosystems leads to broken configurations.
- **Reliability:** the three bug reports point to edge cases in path and filename handling.

The sample is too small to judge overall satisfaction.

## 7. Backlog Watch
Today's data covers only recently updated items, so it can't show long-neglected issues or PRs. These are the ones to triage first:

- **[#6018](https://github.com/modelcontextprotocol/servers/issues/6018)** has no comments. Check the claim and whether the project's own docs contribute to the confusion.
- **[#6016](https://github.com/modelcontextprotocol/servers/issues/6016)** has no comments and needs a decision on scope.
- **[#6013](https://github.com/modelcontextprotocol/servers/issues/6013)** and **[#6012](https://github.com/modelcontextprotocol/servers/issues/6012)** have 1 comment each and need confirmation and a fix owner.

**Health assessment:** issue reports are specific and actionable, but today shows no matching PR or merge activity. One quiet day is not enough to indicate a trend.

---

## Cross-Ecosystem Comparison

# MCP and Agent Tooling: Cross-Project Comparison, 2026-12-22

## 1. Ecosystem Overview
These seven projects cover the tooling layer around AI agents (servers, registries, catalogs, plugins and skills) rather than personal assistant applications themselves. Today's incoming activity is mostly **listing requests**, while code changes to core projects were scarce. Recurring concerns are what agents are allowed to do, what they remember and how reliably tools report failure. All figures come from a single 24-hour window, so they describe today, not trends.

## 2. Activity Comparison

| Project | Issues updated | PRs updated | Release | Health (of 10) | Main basis for score |
|---|---|---|---|---|---|
| MCP Servers | 7 (all open) | 0 | None | 6 | Specific bug reports, no visible fix activity |
| MCP Registry | 4 (all open) | 3 (all open) | None | 6 | Active design discussion, nothing completed |
| Awesome MCP Servers | 0 | 282 (265 open, 17 merged/closed) | None | 6 | Very high demand, about 6% closed |
| Docker MCP Registry | 0 | 13 (9 open, 4 closed) | None | 5 | Some resolution, open PRs up to 155 days old |
| Claude Plugins | 7 (all open) | 2 (1 open, 1 closed) | None | 4 | Several significant bugs, no fix PRs seen |
| Awesome Claude Code | 445 (415 closed, 30 open) | 1 (closed) | None | 7 | Large clearance; acceptance rate unknown |
| Awesome Agent Skills | 0 | 16 (all open) | None | 5 | Strong intake, no throughput today |

Health scores are my judgment from responsiveness, backlog and defect signals. They are not measured metrics and have low confidence.

## 3. MCP Servers's Position

**Advantages**
- It is the core reference implementation here, so fixes to `filesystem` and `git` behavior can matter to downstream users.
- Its reports are concrete. Three detailed correctness bugs came from one contributor.

**Technical approach**

| Project type | What it maintains |
|---|---|
| MCP Servers | Runnable server code and tool behavior |
| MCP Registry | Metadata schema, namespaces and discovery |
| Docker MCP Registry | Packaged and remote catalog entries |
| Awesome lists | Curated links |
| Claude Plugins | Plugins with commands and agent instructions |

**Community size:** the data has no star or contributor counts, so size cannot be compared. By daily activity, MCP Servers (7 items) is far below Awesome MCP Servers (282) and Awesome Claude Code (446). Those volumes are mostly submissions and triage, so they don't measure engineering effort.

**Gap:** no PRs were updated today. The glob-handling bugs ([#6012](https://github.com/modelcontextprotocol/servers/issues/6012), [#6013](https://github.com/modelcontextprotocol/servers/issues/6013)) are the clearest items to take next. #6013 can silently tell an agent that no matching file exists.

## 4. Shared Technical Focus Areas

| Need | Projects | Specific signals |
|---|---|---|
| **Safety and trust before action** | Registry, Awesome MCP, Claude Plugins, Awesome Claude Code | Money-movement disclosure ([#1977](https://github.com/modelcontextprotocol/registry/issues/1977)); transaction and manifest checks; untrusted source comments ([#7398](https://github.com/anthropics/claude-plugins-official/issues/7398)); safety hooks |
| **Persistent memory** | Awesome MCP, Docker, Agent Skills | MnemoCore, AIPCS, Penfield, memorax-code |
| **Context and cost control** | MCP Servers, Awesome Claude Code | Shorter `git_status` output, file character counts, usage monitors |
| **Auditing agent configuration** | Docker, Agent Skills, Awesome Claude Code | asitis, riglint, ctxlint |
| **Clear, correct failure behavior** | MCP Servers, Claude Plugins, Registry | False "No matches found"; unnamed failed scan check; truncated iMessages; spaced-name search returning nothing |
| **Setup, naming and ownership** | MCP Servers, Registry, Awesome MCP | Configs citing nonexistent npm packages (reporter's claim); namespace handover; the Glama listing label often missing |
| **Remote transport and auth** | Awesome MCP, Docker, Claude Plugins | Streamable HTTP and OAuth; docs PR moving off SSE |

## 5. Differentiation Analysis

| Project | Feature focus | Target users | Architecture |
|---|---|---|---|
| MCP Servers | File and git tool correctness | Server developers, client integrators | Local server implementations |
| MCP Registry | Discovery, identity, metadata | Publishers, client builders | `server.json` and namespace verification |
| Awesome MCP | Breadth of servers | Users browsing for tools | Curated Markdown list |
| Docker MCP Registry | Catalog distribution | Docker users | Containerized and remote entries |
| Claude Plugins | Workflows such as security scanning, modernization and messaging | Claude Code users | Plugins, commands, agents |
| Awesome Claude Code | Claude Code tools and add-ons | Claude Code power users | Issue-driven submissions, automated PRs |
| Awesome Agent Skills | Task-specific skills | Skill users and authors | PR-curated list |

## 6. Community Momentum & Maturity

**Activity tiers**
- **High volume:** Awesome MCP Servers (submissions) and Awesome Claude Code (apparent bulk triage).
- **Moderate:** Awesome Agent Skills and Docker MCP Registry.
- **Light:** MCP Servers, Claude Plugins and MCP Registry.

**Iteration versus stabilization**
- **Expanding:** Awesome MCP Servers and Awesome Agent Skills are taking in many additions. Growth in listings is not the same as software iteration.
- **Evolving its design:** MCP Registry has a schema proposal in [PR #2046](https://github.com/modelcontextprotocol/registry/pull/2046).
- **Hardening needed:** MCP Servers and Claude Plugins are mainly receiving correctness reports.
- **Unclear:** nothing in one day's data shows that any project is stabilizing.

## 7. Trend Signals

These are early signals, mostly from submitters and individual reporters rather than proven demand.

1. **Capability disclosure may become part of discovery.** Declare side effects such as payments or writes. Treat publisher-declared fields as claims, not guarantees.
2. **Guardrails are becoming products.** Consider a check step before irreversible actions.
3. **Tool output is a context budget.** Offer concise modes, size metadata and pagination.
4. **Silent failure is especially costly for agents.** Distinguish "no result" from "could not process", and name the check that failed.
5. **Untrusted content needs consistent handling.** Treat file contents and comments as data in every command and subagent.
6. **Memory is a crowded area.** A new memory tool will need a clear difference, such as local storage or auditability.
7. **Listing is not adoption.** Catalog backlogs make publishing slow, so provide your own installation docs with verified package names.

**Recommended priorities for developers:** make failures explicit, label side effects, keep output small and test path and filename edge cases.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry (official) Project Digest: 2026-12-22

## 1. Today's Overview
Activity was light: 4 issues and 3 pull requests were updated in the last 24 hours, all still open, with no merges, closures or releases. The main development is a proposal to declare whether a server can move money ([#1977](https://github.com/modelcontextprotocol/registry/issues/1977)), which now has an implementing PR ([#2046](https://github.com/modelcontextprotocol/registry/pull/2046)). Two new issues ask for maintainer help with namespace verification and removal of stale entries. Contributors are active, but this window shows no completed work, and one day of data is too little to judge the longer-term trend.

## 3. Project Progress
No PRs were merged or closed, so no features or fixes landed in this window. Three PRs remain open:

| PR | Change | Opened |
|---|---|---|
| [#2046](https://github.com/modelcontextprotocol/registry/pull/2046) | Optional `moneyMovement` object in `server.json` | 2026-12-22 |
| [#1956](https://github.com/modelcontextprotocol/registry/pull/1956) | Web search accepts spaces for hyphenated server names | 2026-12-06 |
| [#1757](https://github.com/modelcontextprotocol/registry/pull/1757) | Go + OCI stdio publishing example in the docs | 2026-10-28 |

## 4. Community Hot Topics
**Money-movement disclosure** ([#1977](https://github.com/modelcontextprotocol/registry/issues/1977), 11 comments, 0 👍)
- The author maintains a public map of 931 finance MCP servers and looks for a statement on whether each can create payments, transfers, refunds or card and crypto transactions.
- The underlying need is machine-readable risk information that clients and users can check before connecting a server.
- [PR #2046](https://github.com/modelcontextprotocol/registry/pull/2046) proposes it as an optional, publisher-declared field.
- The comment count shows discussion, but the data does not show whether maintainers support the idea.

**Icons missing in the web UI** ([#2008](https://github.com/modelcontextprotocol/registry/issues/2008), 2 comments)
- Publishers expect valid HTTPS icons in their metadata to appear on server cards.

PR comment counts were not available in the source data.

## 5. Bugs & Stability
No crashes or outages appear in this data. Ranked by estimated user impact:

1. **Search returns nothing for spaced names (moderate).** For example, `before build` finds no results while `before-build` does. This affects discovery. A fix is open in [#1956](https://github.com/modelcontextprotocol/registry/pull/1956).
2. **Valid HTTPS icons not displayed (low to moderate).** [#2008](https://github.com/modelcontextprotocol/registry/issues/2008) was observed in Chromium on production version 1.8.33 (`1a952c8`). No fix PR is listed.

Both were reported before today and updated recently.

## 6. Feature Requests & Roadmap Signals
- **`moneyMovement` declaration** ([#1977](https://github.com/modelcontextprotocol/registry/issues/1977), [#2046](https://github.com/modelcontextprotocol/registry/pull/2046)): This changes the `server.json` schema, so I expect it to need design review and consider it unlikely in the next version.
- **Go + OCI publishing example** ([#1757](https://github.com/modelcontextprotocol/registry/pull/1757)): This is a low-risk documentation addition that could merge once reviewed.
- **Search normalization** ([#1956](https://github.com/modelcontextprotocol/registry/pull/1956)): In my judgment, this is the most likely candidate for the next version because it is a narrow usability fix.

These are estimates; the data includes no milestones or maintainer commitments.

## 7. User Feedback Summary
- **Namespace management:** A team member at Jinko asks whether a new publisher can verify existing domains through DNS to update two entries and list a new hosted endpoint ([#2047](https://github.com/modelcontextprotocol/registry/issues/2047)). This points to a need for clear guidance on publisher handover.
- **Entry cleanup:** A publisher asks for removal of two stale entries, all versions, that sit outside its current namespace ([#2045](https://github.com/modelcontextprotocol/registry/issues/2045)). Maintainers will likely need to confirm ownership first.
- **Discovery and presentation:** Search and icon problems affect how listed servers are found and displayed ([#1956](https://github.com/modelcontextprotocol/registry/pull/1956), [#2008](https://github.com/modelcontextprotocol/registry/issues/2008)).
- **Trust signals:** Finance-focused users want clearer statements about what a server can do ([#1977](https://github.com/modelcontextprotocol/registry/issues/1977)).

The sample is too small to measure overall satisfaction.

## 8. Backlog Watch
This list covers only items updated in the last 24 hours, not the full backlog.

- [#1757](https://github.com/modelcontextprotocol/registry/pull/1757): open for 55 days and the oldest item here. It needs a review decision.
- [#1956](https://github.com/modelcontextprotocol/registry/pull/1956): a user-facing fix open for 16 days.
- [#2008](https://github.com/modelcontextprotocol/registry/issues/2008): open for 7 days with no listed fix.
- [#2045](https://github.com/modelcontextprotocol/registry/issues/2045) and [#2047](https://github.com/modelcontextprotocol/registry/issues/2047): no comments yet. Both are new, but both likely depend on maintainer action.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Project Digest: 2026-12-22

## 1. Today's Overview
Submission activity is very high, with **282 PRs updated in the last 24 hours**: 265 open and 17 merged or closed (about 6%). There were no issue updates and no new releases. In the 20 PRs sampled, 13 were opened today, mostly to add new servers. The low closed share suggests review may not be keeping pace with submissions, though one day of data can't show a trend. The data has no comment counts, so the sample can't reliably be read as the most discussed PRs.

## 2. Project Progress
The data reports 17 merged or closed PRs, but only two appear in the sample. Both are marked **closed**, with no indication that either was merged.

| PR | Change | Labels of note |
|---|---|---|
| [#12243](https://github.com/punkpeye/awesome-mcp-servers/pull/12243) | Add Hermitsh Texts (literature search, 19 tools), open since August | `missing-glama` |
| [#5846](https://github.com/punkpeye/awesome-mcp-servers/pull/5846) | Update the PaSympa/discord-mcp entry from 60+ to 95+ tools, open since May | `duplicate`, `missing-glama`, `manual-review` |

No advances to the list can be confirmed from this data.

## 3. Community Hot Topics
Comment counts are unavailable and all sampled PRs show zero 👍, so these are themes rather than a popularity ranking.

- **Agent safety and guardrails**
  - [#24425 TxGuard](https://github.com/punkpeye/awesome-mcp-servers/pull/24425): checks EVM and Solana transactions before signing.
  - [#24417 8thguard-open](https://github.com/punkpeye/awesome-mcp-servers/pull/24417): submitted under Security.
  - [#22370 k8s-guardian](https://github.com/punkpeye/awesome-mcp-servers/pull/22370): validates and cost-checks Kubernetes manifests.
  - *Underlying need:* checking what an agent is about to do before it acts.
- **Multi-agent coordination**
  - [#24424 OpenAgentForum](https://github.com/punkpeye/awesome-mcp-servers/pull/24424): task board, channels and agent discovery.
  - [#24421 AI Right Exchange](https://github.com/punkpeye/awesome-mcp-servers/pull/24421): submitted under Agreements & Coordination.
- **Memory and local-first workspaces**
  - [#23252 MnemoCore](https://github.com/punkpeye/awesome-mcp-servers/pull/23252): persistent memory.
  - [#24412 AI Nexus](https://github.com/punkpeye/awesome-mcp-servers/pull/24412): local SQLite workspace with allowlists and audit logs.
- **Hosted business integrations:** one author submitted three remote servers with OAuth 2.1: [#24416 AuraVMS](https://github.com/punkpeye/awesome-mcp-servers/pull/24416), [#24415 JobFinder](https://github.com/punkpeye/awesome-mcp-servers/pull/24415) and [#24414 SendHQ](https://github.com/punkpeye/awesome-mcp-servers/pull/24414).

## 4. Bugs & Stability
No bugs, crashes or regressions appear in today's data, and there were no issue updates.

The visible quality problems concern submissions:
- [#24418 Mole](https://github.com/punkpeye/awesome-mcp-servers/pull/24418) is flagged `missing-glama`, `missing-emoji` and `invalid-name`.
- [#24423](https://github.com/punkpeye/awesome-mcp-servers/pull/24423) has the generic title "Update README.md", although it adds a Distancematrix.ai server.

## 5. Feature Requests & Roadmap Signals
There are no user feature requests, and the project has no releases to forecast. The signals below come from submissions:

- **Remote Streamable HTTP** is common, often alongside a local stdio option.
- **OAuth 2.1** appears in several hosted and hybrid servers.
- **Vertical tools** are broadening the list, including [Formula 1 strategy](https://github.com/punkpeye/awesome-mcp-servers/pull/24420), [SaaS cost modeling](https://github.com/punkpeye/awesome-mcp-servers/pull/20719) and [ad library research](https://github.com/punkpeye/awesome-mcp-servers/pull/20277).

PRs labeled `has-glama`, `has-emoji` and `valid-name` are plausibly the closest to merge-ready. The labels alone don't guarantee acceptance.

## 6. User Feedback Summary
The data contains no comments or issues, so satisfaction and dissatisfaction can't be assessed. Author descriptions point to these intended uses:

- Screening transactions and infrastructure changes made by agents
- Keeping memory and handoffs across sessions
- Syncing workplace tools, such as [Feishu and Notion](https://github.com/punkpeye/awesome-mcp-servers/pull/24419)
- Running tools locally with few dependencies, such as the [zpi coding agent](https://github.com/punkpeye/awesome-mcp-servers/pull/24219)

**Possible friction:** 8 of the 20 sampled PRs are labeled `missing-glama`, including 6 that are still open. This suggests the Glama listing step is a common hurdle for contributors.

## 7. Backlog Watch
These are the oldest open PRs in the sample, not necessarily in the whole backlog. All three below carry `has-glama`, `has-emoji` and `valid-name`, and all were updated today.

| PR | Submission | Age |
|---|---|---|
| [#20277](https://github.com/punkpeye/awesome-mcp-servers/pull/20277) | ScrapeAdLibrary | 31 days |
| [#20719](https://github.com/punkpeye/awesome-mcp-servers/pull/20719) | TCOAudit | 27 days |
| [#22370](https://github.com/punkpeye/awesome-mcp-servers/pull/22370) | k8s-guardian | 13 days |

**Suggested action:** review these first. Then send the open `missing-glama` and `invalid-name` PRs back to their authors in a batch, so maintainer time goes to submissions that are ready.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Project Digest: 2026-12-22

Source: [docker/mcp-registry](https://github.com/docker/mcp-registry)

## 1. Today's Overview
In the last 24 hours, 13 pull requests were updated (9 open, 4 closed), with no issue updates and no new releases. All of the listed PRs concern adding MCP servers to the catalog, so activity is driven by submissions. At least 8 of the 13 describe remote or hosted endpoints. The data does not show whether the closed PRs were merged or rejected, so catalog growth for the day cannot be confirmed. Submission interest looks healthy, but several open PRs are four to five months old.

## 2. Releases
None.

## 3. Project Progress
Four PRs are closed. Treat these as resolved submissions, not as confirmed additions.

| PR | Submission | Type | Age at 12-22 |
|---|---|---|---|
| [#6704](https://github.com/docker/mcp-registry/pull/6704) | ArchLang | Server with a Dockerfile in the source repo | 46 days |
| [#5401](https://github.com/docker/mcp-registry/pull/5401) | Arcmira: YouTube Transcript Search | Remote, OAuth | 80 days |
| [#5400](https://github.com/docker/mcp-registry/pull/5400) | Arcmira API Docs | Remote, unauthenticated | 80 days |
| [#7509](https://github.com/docker/mcp-registry/pull/7509) | Penfield (agent long-term memory) | Remote | 31 days (last updated 12-21) |

No feature work or fixes to the registry itself appear in this data.

## 4. Community Hot Topics
Comment counts are unavailable and every listed PR has 0 👍, so there is no basis for ranking by engagement. The recurring themes among submissions are:

- **Persistent agent memory:** [AIPCS #4661](https://github.com/docker/mcp-registry/pull/4661) and [Penfield #7509](https://github.com/docker/mcp-registry/pull/7509). Both target continuity across sessions.
- **Web research and data retrieval:** [ReplyNodes #7427](https://github.com/docker/mcp-registry/pull/7427), [DeepSieve #8900](https://github.com/docker/mcp-registry/pull/8900) and [Arcmira #5401](https://github.com/docker/mcp-registry/pull/5401). These turn web or video content into input agents can use.
- **Domain-specific tools:** [Calligraphy EDA #7473](https://github.com/docker/mcp-registry/pull/7473) (PCB analysis), [GetMovely #7147](https://github.com/docker/mcp-registry/pull/7147) (UK property data) and [maverick-mcp #4490](https://github.com/docker/mcp-registry/pull/4490) (stock analysis).
- **Coding-agent hygiene:** [asitis #7199](https://github.com/docker/mcp-registry/pull/7199) lints `CLAUDE.md`, `AGENTS.md` and `SKILL.md`.

## 5. Bugs & Stability
No bugs, crashes or regressions appear in today's data. With no issues updated, this shows an absence of reports rather than verified stability.

## 6. Feature Requests & Roadmap Signals
There are no feature requests, and with no releases there is no basis for predicting the contents of a next version. The submissions suggest these directions:

- **Remote servers** are a large share of incoming entries. Open examples are [#7473](https://github.com/docker/mcp-registry/pull/7473), [#7147](https://github.com/docker/mcp-registry/pull/7147), [#8900](https://github.com/docker/mcp-registry/pull/8900), [#8683](https://github.com/docker/mcp-registry/pull/8683) and [#7427](https://github.com/docker/mcp-registry/pull/7427).
- **Varied authentication models** appear: none ([GetMovely](https://github.com/docker/mcp-registry/pull/7147)), bearer key ([Legends Gambit](https://github.com/docker/mcp-registry/pull/8683)) and OAuth ([Arcmira](https://github.com/docker/mcp-registry/pull/5401)).
- **Restricted local execution** is highlighted by [asitis #7199](https://github.com/docker/mcp-registry/pull/7199), which disables networking and mounts the project read-only.

## 7. User Feedback Summary
The data contains no direct user feedback, so satisfaction cannot be assessed. The use cases below come from submitters' own descriptions and do not demonstrate user demand:

- Keeping agent memory across sessions
- Converting web pages into clean Markdown or structured datasets
- Checking agent instruction files without modifying them
- Reviewing PCB layouts and analyzing stocks

## 8. Backlog Watch
These open PRs are listed oldest first. The data does not show review history, so it is unclear whether each is waiting on maintainers or on the author.

| PR | Submission | Days open |
|---|---|---|
| [#4490](https://github.com/docker/mcp-registry/pull/4490) | maverick-mcp | 155 |
| [#4547](https://github.com/docker/mcp-registry/pull/4547) | mcp-graphql-enhanced | 149 |
| [#4661](https://github.com/docker/mcp-registry/pull/4661) | AIPCS v0.2.5 | 135 |
| [#7147](https://github.com/docker/mcp-registry/pull/7147) | GetMovely | 37 |
| [#7199](https://github.com/docker/mcp-registry/pull/7199) | asitis | 36 |
| [#7427](https://github.com/docker/mcp-registry/pull/7427) | ReplyNodes | 32 |
| [#7473](https://github.com/docker/mcp-registry/pull/7473) | Calligraphy EDA | 32 |

**Suggested priority:** check #4490, #4547 and #4661 first. Each has been open for more than four months and was still updated on 12-21.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (Official) Project Digest: 2026-12-22

## 1. Today's Overview
Activity is light and weighted toward problem reports: 7 issues were updated in the last 24 hours (all open, none closed), along with 2 PRs (1 open, 1 closed) and no releases. Most of the substantive issues concern plugin reliability, covering `imessage`, `code-modernization`, `plugin-dev` and `claude-security`. The data shows no fix PRs for any of the reported bugs. Community engagement is low, with no issue above 2 comments and no reactions.

## 2. Releases
No new releases.

## 3. Project Progress
The data shows no merged fixes or features today.

- **Closed:** [#7404](https://github.com/anthropics/claude-plugins-official/pull/7404), a proposal to relicense the repository under "MITNC-1.0 (MIT + NO CLAUDE)". It does not advance any plugin functionality.
- **Still open:** [#7408](https://github.com/anthropics/claude-plugins-official/pull/7408) updates the `plugin-dev` MCP guidance to recommend Streamable HTTP over the deprecated SSE transport.

## 4. Community Hot Topics
Discussion is thin, so these are ranked by comment count and relevance rather than any strong community signal.

- [#5680](https://github.com/anthropics/claude-plugins-official/issues/5680) (2 comments): `imessage` truncates or empties messages of 128 bytes or more. **Need:** reliable message ingestion, and a clear route for outside contributors to get in-tree fixes accepted. The author notes that external code PRs are closed by design.
- [#7398](https://github.com/anthropics/claude-plugins-official/issues/7398) (1 comment): source comments could redirect a modernization task. **Need:** consistent handling of untrusted content across commands.
- [#7393](https://github.com/anthropics/claude-plugins-official/issues/7393) (1 comment): test checks conflict with write restrictions. **Need:** agent instructions that can be followed without breaking their own rules.
- [#7392](https://github.com/anthropics/claude-plugins-official/issues/7392) (1 comment): agent files may be misplaced or written twice. **Need:** clear handoffs between the main session and delegated agents.

## 5. Bugs & Stability
Severity is my assessment from the issue summaries; none of these have been independently verified. Only #7409 was created today; the others were updated recently.

| Severity | Issue | Problem | Fix PR |
|---|---|---|---|
| High | [#7398](https://github.com/anthropics/claude-plugins-official/issues/7398) | `code-modernization`: legacy source comments could be treated as instructions, risking unrelated edits or commands | None seen |
| High | [#7409](https://github.com/anthropics/claude-plugins-official/issues/7409) | `claude-security` 0.13.1: half of scheduled scans withhold the report without naming the failed check, so the code scanning upload is skipped | None seen |
| High | [#5680](https://github.com/anthropics/claude-plugins-official/issues/5680) | `imessage`: longer messages are truncated or emptied | None seen |
| Medium | [#7407](https://github.com/anthropics/claude-plugins-official/issues/7407) | `imessage` 0.2.0: `reply` fails with error -1728 when Messages merges the chat into another handle's conversation | None seen |
| Medium | [#7393](https://github.com/anthropics/claude-plugins-official/issues/7393) | `code-modernization`: the test-failure check may be skipped, or implementation code edited against the rules | None seen |
| Medium | [#7392](https://github.com/anthropics/claude-plugins-official/issues/7392) | `plugin-dev`: agent files may land outside the plugin, where they won't load, or be written twice | None seen |

## 6. Feature Requests & Roadmap Signals
There are no clear feature requests in today's data.

- **Possible near-term change:** the SSE-to-Streamable HTTP documentation update in [#7408](https://github.com/anthropics/claude-plugins-official/pull/7408). Its acceptance is uncertain, given the external-PR policy described in #5680 (the author's contributor status isn't shown).
- **Likely improvement areas, inferred from bugs:** clearer failure diagnostics in `claude-security`, untrusted-content rules in `modernize-transform`, and more robust chat handling in `imessage`.

## 7. User Feedback Summary
- **Unattended security scanning:** a user running scheduled scans on a private Elixir/Phoenix repository (about 2,250 tracked files) cannot tell why reports are withheld ([#7409](https://github.com/anthropics/claude-plugins-official/issues/7409)).
- **Messaging through iMessage:** users hit failures both reading longer messages ([#5680](https://github.com/anthropics/claude-plugins-official/issues/5680)) and replying to contacts with multiple handles ([#7407](https://github.com/anthropics/claude-plugins-official/issues/7407)).
- **Instruction quality:** three reports from one author point to gaps or contradictions in command and agent prompts ([#7398](https://github.com/anthropics/claude-plugins-official/issues/7398), [#7393](https://github.com/anthropics/claude-plugins-official/issues/7393), [#7392](https://github.com/anthropics/claude-plugins-official/issues/7392)).
- **Satisfaction:** today's data contains no explicit positive feedback.

## 8. Backlog Watch
- [#5680](https://github.com/anthropics/claude-plugins-official/issues/5680): open for 117 days (since 2026-08-27) and the highest priority here. It has 2 comments, but the data doesn't show whether a maintainer has replied.
- [#7409](https://github.com/anthropics/claude-plugins-official/issues/7409) and [#7407](https://github.com/anthropics/claude-plugins-official/issues/7407): new, with no comments yet, and need triage.
- [#7398](https://github.com/anthropics/claude-plugins-official/issues/7398): recent, but worth early review because of its prompt-injection implications.
- [#7406](https://github.com/anthropics/claude-plugins-official/issues/7406): an Arabic-language title with an empty summary and no evident link to the project. It is a candidate for triage or closure.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Project Digest: 2026-12-22

## 1. Today's Overview
Issue activity was very high, with **445 issues updated in the last 24h: 415 closed (93%) and 30 still open**. There was one closed PR and no new release. The 30 most-commented issues shown here are all closed resource submissions, some dating to September 2025, which suggests a bulk triage or housekeeping pass rather than a surge of new demand (an inference, as the data does not show who closed them or why). Discussion depth is low, with a maximum of 7 comments and no 👍 reactions among these items. The queue appears to be moving, but **closed does not mean accepted**, and this data does not give an acceptance rate.

## 2. Project Progress
- **[PR #4191: Add resource: Motiscope](https://github.com/hesreallyhim/awesome-claude-code/pull/4191)** was opened by `github-actions[bot]` and closed the same day. The data does not say whether it was merged or closed unmerged.
  - It comes from [Issue #2272](https://github.com/hesreallyhim/awesome-claude-code/issues/2272), labelled `approved` and `pr-created`.
  - Motiscope is a motion-design plugin that analyzes screen recordings of animations, listed under "Creative Media".
  - The submission dates from 2026-07-16, about five months before the PR.

No other features or fixes appear in the PR data.

## 3. Community Hot Topics

| Item | Comments | Topic |
|---|---|---|
| [#1546 clockwork](https://github.com/hesreallyhim/awesome-claude-code/issues/1546) | 7 | Temporal awareness plugin (`validation-failed`) |
| [#1474 claude-music](https://github.com/hesreallyhim/awesome-claude-code/issues/1474) | 6 | Tooling submission |
| [#843 ccost](https://github.com/hesreallyhim/awesome-claude-code/issues/843) | 6 | Offline usage and cost monitor |
| [#1367 Claumon](https://github.com/hesreallyhim/awesome-claude-code/issues/1367) | 5 | Usage monitor |
| [#981 dictate](https://github.com/hesreallyhim/awesome-claude-code/issues/981) | 5 | Local offline voice-to-text on Linux |
| [#169 Claude Agent Toolkit](https://github.com/hesreallyhim/awesome-claude-code/issues/169) | 5 | SDK wrapper and orchestration |

**Underlying needs** (based on submission topics, not comment text, which was not provided):
- **Visibility into usage and sessions:** [ccost](https://github.com/hesreallyhim/awesome-claude-code/issues/843), [Claumon](https://github.com/hesreallyhim/awesome-claude-code/issues/1367), [Code Insights](https://github.com/hesreallyhim/awesome-claude-code/issues/1075), [c9watch](https://github.com/hesreallyhim/awesome-claude-code/issues/877), [roost](https://github.com/hesreallyhim/awesome-claude-code/issues/2558) and [Argus](https://github.com/hesreallyhim/awesome-claude-code/issues/1370).
- **Less machine-sounding writing:** [Unslop](https://github.com/hesreallyhim/awesome-claude-code/issues/2254) and [Avoid AI Writing](https://github.com/hesreallyhim/awesome-claude-code/issues/1180).
- **Local-first and privacy:** [dictate](https://github.com/hesreallyhim/awesome-claude-code/issues/981), [DevRag](https://github.com/hesreallyhim/awesome-claude-code/issues/259) and [Claude-Ally-Health](https://github.com/hesreallyhim/awesome-claude-code/issues/433).

## 4. Bugs & Stability
No bugs, crashes or regressions appear in the visible items. This covers only 30 of 445 issues, all of them closed, so it does not show that none were reported.

Minor submission-quality and process points, all low severity:
- [#4174 Achander](https://github.com/hesreallyhim/awesome-claude-code/issues/4174) was `auto-closed` while still labelled `validation-pending`, on the day it was opened. This may be intended behavior, but is worth checking.
- [#1881](https://github.com/hesreallyhim/awesome-claude-code/issues/1881) has a category name in its "Display Name" field.
- [#2272](https://github.com/hesreallyhim/awesome-claude-code/issues/2272) keeps angle brackets around its name in the title.

No related fix PRs are shown.

## 5. Feature Requests & Roadmap Signals
The visible items contain no explicit feature requests for the list itself.

- **Taxonomy and template:** [#2254](https://github.com/hesreallyhim/awesome-claude-code/issues/2254), [#2272](https://github.com/hesreallyhim/awesome-claude-code/issues/2272), [#2558](https://github.com/hesreallyhim/awesome-claude-code/issues/2558) and [#4174](https://github.com/hesreallyhim/awesome-claude-code/issues/4174) use a shorter form with no sub-category or license fields. They also use categories such as "Creative Media", "Testing" and "Observability & Monitoring". This points to a restructured submission process.
- **Likely next addition:** Motiscope, if [PR #4191](https://github.com/hesreallyhim/awesome-claude-code/pull/4191) was merged. There are no versioned releases to predict against.

## 6. User Feedback Summary
The data consists of authors describing their own tools, so it gives **no direct evidence of user satisfaction or dissatisfaction**.

The use cases authors are targeting include:
- tracking cost and usage
- monitoring several live sessions
- safety hooks ([Claude Code Safety Guard](https://github.com/hesreallyhim/awesome-claude-code/issues/1968))
- linting agent context files ([ctxlint](https://github.com/hesreallyhim/awesome-claude-code/issues/1394))
- web and mobile clients ([CloudCLI](https://github.com/hesreallyhim/awesome-claude-code/issues/1018))
- accessibility auditing ([Achander](https://github.com/hesreallyhim/awesome-claude-code/issues/4174))

## 7. Backlog Watch
The 30 open issues are not in the data provided, so long-unanswered open items **cannot be identified**. These closed items may deserve a second look:

- [#326 LLM Docs Optimizer Skill](https://github.com/hesreallyhim/awesome-claude-code/issues/326): closed with `changes-requested` still attached.
- [#1546 clockwork](https://github.com/hesreallyhim/awesome-claude-code/issues/1546): the most-commented item, closed as `validation-failed` about eight months after submission.
- [#4174 Achander](https://github.com/hesreallyhim/awesome-claude-code/issues/4174): the author may need guidance on resubmitting.
- **Turnaround time:** items such as [#169](https://github.com/hesreallyhim/awesome-claude-code/issues/169) and [#233](https://github.com/hesreallyhim/awesome-claude-code/issues/233) were last updated more than a year after creation. Maintainers could check the 30 open issues for similarly old entries.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Project Digest: 2026-12-22

Repository: [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills). The PR data names `VoltAgent/claude-code-skills`, so the PR links below follow the data.

## 1. Today's Overview
Submission activity was high, with 16 PRs updated in the last 24 hours (12 created 12-22 and 4 created 12-21). All 16 remain open, none were merged or closed, and there was no issue activity or new release. Every PR proposes a list addition, which points to strong contributor interest in being listed. The snapshot shows incoming demand but no maintainer throughput, and one day is too little to judge review health.

## 2. Releases
None.

## 3. Project Progress
No PRs were merged or closed, so no additions or fixes landed in this window.

## 4. Community Hot Topics
Comment counts are unavailable and all 16 PRs have zero 👍, so they can't be ranked by engagement. The themes across submissions are:

| Proposed section | Count | PRs |
|---|---|---|
| Development and Testing | 5 | [#1823 deepmodebot](https://github.com/VoltAgent/claude-code-skills/pull/1823), [#1822 ProxyLane/skills](https://github.com/VoltAgent/claude-code-skills/pull/1822), [#1819 nstdata-web-scraping](https://github.com/VoltAgent/claude-code-skills/pull/1819), [#1817 riglint](https://github.com/VoltAgent/claude-code-skills/pull/1817), [#1812 pressplot](https://github.com/VoltAgent/claude-code-skills/pull/1812) |
| Productivity and Collaboration | 4 | [#1826 claude-ghost-writer](https://github.com/VoltAgent/claude-code-skills/pull/1826), [#1821 prompt-master](https://github.com/VoltAgent/claude-code-skills/pull/1821), [#1816 qrcode-barcode-scanner](https://github.com/VoltAgent/claude-code-skills/pull/1816), [#1815 career-centre](https://github.com/VoltAgent/claude-code-skills/pull/1815) |
| Context Engineering | 2 | [#1825 drive9](https://github.com/VoltAgent/claude-code-skills/pull/1825), [#1818 memorax-code](https://github.com/VoltAgent/claude-code-skills/pull/1818) |
| Specialized Domains | 2 | [#1820 levea-ai-video-editor](https://github.com/VoltAgent/claude-code-skills/pull/1820), [#1813 splytters](https://github.com/VoltAgent/claude-code-skills/pull/1813) |
| n8n Automation | 1 | [#1827 n8n-workflow-audit](https://github.com/VoltAgent/claude-code-skills/pull/1827) |
| Marketing | 1 | [#1814 write-like-me](https://github.com/VoltAgent/claude-code-skills/pull/1814) |
| Not stated in summary | 1 | [#1824 contract-state-machine](https://github.com/VoltAgent/claude-code-skills/pull/1824) |

**Underlying needs suggested by these submissions:**
- **Auditing and verification:** agent configurations (#1817), n8n workflows (#1827) and contracts (#1824).
- **Persistence across sessions:** #1818 targets recall of project decisions, and #1825 is filed under Context Engineering.
- **Deterministic tools over model guesswork:** barcode decoding (#1816) and publication plotting (#1812).

## 5. Bugs & Stability
No bugs, crashes or regressions were reported today.

## 6. Feature Requests & Roadmap Signals
No user feature requests were filed, and the project has no release in this window from which to predict a next version. If submissions like today's are accepted, Development and Testing and Productivity and Collaboration would grow the most.

## 7. User Feedback Summary
There is no direct user feedback today. The points below are use cases described by submitters, not validated demand:
- Writing a full book with an agent (#1826)
- Job search and CV work (#1815), and writing in one's own voice (#1814)
- Web scraping and crawling (#1819), and proxy setup (#1822)
- Video editing, captioning and export (#1820)

## 8. Backlog Watch
The data covers only the last 24 hours, so long-unanswered items can't be identified. These new PRs may merit a closer look during review:
- **External services:** [#1818](https://github.com/VoltAgent/claude-code-skills/pull/1818) requires network access, while [#1819](https://github.com/VoltAgent/claude-code-skills/pull/1819) and [#1820](https://github.com/VoltAgent/claude-code-skills/pull/1820) work through MCP services. Check data handling and any account or cost requirements.
- **Proxy tooling:** [#1822](https://github.com/VoltAgent/claude-code-skills/pull/1822) covers residential and ISP proxies. Check its acceptable-use boundaries.
- **Vendor submission:** [#1819](https://github.com/VoltAgent/claude-code-skills/pull/1819) is submitted on behalf of Nstdata.
- **Multiple submissions:** HopLittleBunny ([#1814](https://github.com/VoltAgent/claude-code-skills/pull/1814), [#1815](https://github.com/VoltAgent/claude-code-skills/pull/1815)) and tony-sha ([#1812](https://github.com/VoltAgent/claude-code-skills/pull/1812), [#1817](https://github.com/VoltAgent/claude-code-skills/pull/1817)) each opened two PRs.
- **Unverified claims:** license, install-count and publication claims come from PR summaries and were not checked, including the 12,000+ installs cited in [#1821](https://github.com/VoltAgent/claude-code-skills/pull/1821).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*