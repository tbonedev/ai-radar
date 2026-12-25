# MCP Ecosystem Digest 2026-12-25

> Issues: 2 | PRs: 0 | Projects covered: 7 | Generated: 2026-12-25 14:29 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest: 2026-12-25

Source: [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)

## 1. Today's Overview

Activity was low in the last 24 hours: two open issues were updated, none were closed, no pull requests were updated, and there were no releases. One issue reports a correctness bug in the filesystem server ([#6012](https://github.com/modelcontextprotocol/servers/issues/6012)), and the other, opened today, requests path-scoped diffs in the git server ([#6023](https://github.com/modelcontextprotocol/servers/issues/6023)). Both concern how precisely a tool limits what it returns. The quiet may reflect the holiday period, but one day of data can't show that or establish a trend.

## 3. Project Progress

No pull requests were merged or closed, so this data shows no features or fixes advancing today.

## 4. Community Hot Topics

| Item | Comments | 👍 | Underlying need |
|---|---|---|---|
| [#6012: filesystem `excludePatterns` interprets glob metacharacters](https://github.com/modelcontextprotocol/servers/issues/6012) | 2 | 0 | Tool behavior that matches the documented schema |
| [#6023: path-scoped patches in `git_diff`](https://github.com/modelcontextprotocol/servers/issues/6023) | 0 | 0 | Narrower diff output for monorepo review |

Neither issue has drawn reactions, so there is no sign yet of broad community demand.

## 5. Bugs & Stability

**Medium severity (assessed from the issue summary): [#6012](https://github.com/modelcontextprotocol/servers/issues/6012), filesystem server**

- **Problem:** `search_files` and `directory_tree` document that an exclude pattern without `*` matches that name. The report says `isExcludedPath()` (`src/filesystem/lib.ts:2249-2253`) still treats `?`, `[...]`, `{...}`, `!` and `#` as glob syntax.
- **Likely impact (inferred, not reproduced):** A literal name such as `[id]` may fail to be excluded, while unrelated names may be left out. This could give a client incomplete or noisy results without an error.
- **Fix status:** No fix PR appears in today's data.

No crashes or regressions appear in today's items.

## 6. Feature Requests & Roadmap Signals

**[#6023: Allow path-scoped patches in `git_diff`](https://github.com/modelcontextprotocol/servers/issues/6023)**

- **Request:** Let a reviewer get the patch for a single package in a monorepo. `git_diff` currently takes a repository and a target revision.
- **Outlook:** The request is narrow and could plausibly be met with an optional path argument, which is my suggestion rather than a confirmed design. With no maintainer response or linked PR in the data, its inclusion in the next version can't be predicted with confidence.

Of the two items, the [#6012](https://github.com/modelcontextprotocol/servers/issues/6012) fix looks the stronger candidate for near-term work, since it addresses a gap against documented behavior.

## 7. User Feedback Summary

- **Predictable filtering:** The [#6012](https://github.com/modelcontextprotocol/servers/issues/6012) reporter expects names without `*` to be matched as the schema describes.
- **Monorepo code review:** The [#6023](https://github.com/modelcontextprotocol/servers/issues/6023) author uses `mcp-server-git` with Codex CLI over stdio and needs output limited to one package. The likely concern is unrelated changes filling the response, though the summary is cut off before saying so fully.

Two issues are too few to judge overall satisfaction.

## 8. Backlog Watch

The data shows no long-unanswered items, but it covers only recently updated ones and says nothing about the wider backlog.

- [#6012](https://github.com/modelcontextprotocol/servers/issues/6012): Open for four days, last updated 12-24. It needs maintainer confirmation if the two comments don't already include it.
- [#6023](https://github.com/modelcontextprotocol/servers/issues/6023): Opened today with no comments. It is awaiting initial triage.

---

## Cross-Ecosystem Comparison

# MCP and Agent Extension Ecosystem: Cross-Project Comparison, 2026-12-25

*Based on one holiday day of activity, so read it as a snapshot rather than a trend.*

## 1. Ecosystem Overview

These seven projects cover the extension layer for AI agents (reference servers, registries, plugins and curated lists), not the personal assistants themselves. Contributor supply was visible: 201 PRs and 57 issues were updated, though 172 of the PRs belong to Awesome MCP Servers. No project shipped a release. The recurring pressures are **trust, curation capacity and listing hygiene**.

## 2. Activity Comparison

| Project | Issues updated | PRs updated (open / closed or merged) | Release | Health (1–5) | Main reason for score |
|---|---|---|---|---|---|
| MCP Servers | 2 (2 open) | 0 | None | 3 | Quiet; one open correctness bug |
| MCP Registry | 48 (3 open, 45 closed) | 3 (0 / 3) | None | 4 | Heavy closure; possible impersonation report still open |
| Awesome MCP Servers | 0 | 172 (166 / 6) | None | 3 | Strong intake; only 3.5% resolved |
| Docker MCP Registry | 0 | 7 (6 / 1) | None | 2 | Aging queue; four open PRs over a month old |
| Claude Plugins | 5 | 5 (5 / 0) | None | 3 | Security fixes proposed today, awaiting review |
| Awesome Claude Code | 2 (closed) | 2 (0 / 2) | None | 4 | All updated items closed; low volume |
| Awesome Agent Skills | 0 | 12 (12 / 0) | None | 3 | Good intake; review speed unknown |

Health scores are my provisional judgment from responsiveness and visible open risk, not a measured metric.

## 3. MCP Servers's Position

**Role and advantages**
- It is the core reference in this comparison. The others mainly list, distribute or package extensions.
- Today's two items are concrete questions about tool behavior, not listing requests.
- It had no submission queue in view.

**Technical approach**
- Its work is implementation-level: whether `excludePatterns` matches its documentation ([#6012](https://github.com/modelcontextprotocol/servers/issues/6012)) and whether `git_diff` can be scoped to a path ([#6023](https://github.com/modelcontextprotocol/servers/issues/6023)).
- Peers focus on metadata, ownership, packaging and curation.

**Community size**
- The data has no star or contributor counts, so size can't be compared.
- By activity, it was among the quietest: 2 updated items, against 172 for Awesome MCP Servers and 51 for the Registry.
- Low activity here does not show low adoption.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| **Trust and safety signals** | Registry, Claude Plugins | Scan metadata ([Registry #1273](https://github.com/modelcontextprotocol/registry/issues/1273)); reported wallet-theft link (#2048); untrusted repo and skill content, broad `Bash` permissions (Plugins #7451, #7452, #7454) |
| **Bounded access and scope** | Servers, Claude Plugins, Awesome MCP | Precise exclusion and diff scoping (Servers #6012, #6023); narrower pre-authorization (Plugins #7451); read-only or folder-limited servers (Awesome MCP #24819, #24814) |
| **Memory and context** | Docker, Skills, Awesome MCP | Cross-session memory (Docker #4959, #7595; Skills #1847; Awesome MCP #22012) |
| **Human oversight** | Skills, Docker, Claude Plugins | Phone-based agent questions (Skills #1853); action records and guardrails (Docker #7595, #5026); guardrails that fail silently (Plugins #7453) |
| **Lifecycle and listing hygiene** | Registry, Skills | Delete, deprecate and ownership recovery (Registry #1961, #1302); link to a movable `dev` branch (Skills #1856) |
| **Review capacity** | Awesome MCP, Docker, Skills | 166 open PRs updated; PRs open over 100 days; 12 of 12 open. Skills PRs are only a day old at most |

**Priority check:** Registry [#2048](https://github.com/modelcontextprotocol/registry/issues/2048) is closed, but the data doesn't confirm the two servers were removed.

## 5. Differentiation Analysis

| Project | Feature focus | Target users | Architecture / model |
|---|---|---|---|
| MCP Servers | Server implementations | Server and client developers | Source code |
| MCP Registry | Discovery and ownership metadata | Publishers, client and catalog builders | Hosted registry service with verification |
| Docker MCP Registry | Catalog of servers, including remote ones | Users of Docker's MCP tooling | PR-reviewed catalog entries |
| Awesome MCP Servers | Broad directory, many verticals | People looking for servers | Curated list with Glama tags |
| Claude Plugins | Official plugins: review, security, authoring | Claude Code users and plugin authors | Plugins bundling skills, hooks and agent instructions |
| Awesome Claude Code | Claude Code resources | Claude Code users | Issue submission, approval, bot-created PR |
| Awesome Agent Skills | Task and domain skills | Skill users and authors | PR-based curated list |

The key split is in **risk surface**. Claude Plugins ships instructions and permissions that run in the user's session. Registries mainly carry identity and provenance risk. Lists mainly carry quality and link risk.

## 6. Community Momentum & Maturity

**Activity tiers**
- **High:** Awesome MCP Servers (submissions), MCP Registry (issue closures)
- **Moderate:** Awesome Agent Skills, Claude Plugins, Docker MCP Registry
- **Low:** MCP Servers, Awesome Claude Code

**Iteration and stability**
- **Expanding catalogs:** Awesome MCP Servers and Awesome Agent Skills have the most incoming submissions.
- **Active hardening:** Claude Plugins has the clearest substantive code work proposed, though nothing merged.
- **Maintenance or triage:** The Registry's only PRs were dependency updates.
- **Undetermined:** Low activity in MCP Servers and Awesome Claude Code does not by itself indicate stabilization.

## 7. Trend Signals

| Signal | Evidence | What developers should do |
|---|---|---|
| **A listing is not proof of safety** | Registry #1273, #2048, #1937 | Vet servers yourself; pin versions and review remote endpoints |
| **Least privilege is becoming a selling point** | Read-only, local-first and folder-limited submissions | Default to read-only, and make write access explicit |
| **Agent content is an attack surface** | Plugins #7452, #7454 | Treat repo files and `SKILL.md` content as untrusted input |
| **Guardrails need to fail visibly** | Plugins #7453; #7449 reports false completion | Test that hooks actually fire, and verify status claims |
| **Precise tool output matters** | Servers #6012, #6023 | Offer scoping parameters and match documented behavior |
| **Extensions are moving into specialist domains** | Industrial tools, Power BI, Roblox, PID tuning; Path of Exile 2 appears in two lists | Domain depth is a likely way to stand out |
| **Plan for the listing's whole life** | Registry #1719, #1898, #1961 | Keep control of your verification domain, and deprecate entries *before* shutting services down or renaming accounts |

**Caveats:** Submissions show what authors are offering, not measured user demand. Security severity and project claims come from their authors or the digests and weren't independently verified. The Agent Skills links point to `VoltAgent/claude-code-skills`, a naming mismatch worth checking in the data pipeline.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry (Official) Project Digest: 2026-12-25

## 1. Today's Overview
Issue activity was high, with 48 issues updated in the last 24 hours, 45 of them now closed and 3 open. The volume of closures suggests a triage sweep, though the data doesn't show when or why each issue was closed. Code activity was light: 3 dependency-update PRs were closed or merged, and there were no releases. Of the 30 most-commented issues, 13 concern removing, deprecating or unblocking entries, so registry data hygiene was the main theme.

*The category counts below cover those top 30 issues, not all 48.*

## 2. Releases
No new releases.

## 3. Project Progress
All three PRs are Dependabot maintenance. The data marks them closed or merged but doesn't say which applies to each.

- [#2037](https://github.com/modelcontextprotocol/registry/pull/2037): 6 Go dependency updates in the root module, including Google Cloud auth and KMS
- [#2012](https://github.com/modelcontextprotocol/registry/pull/2012): 3 Go dependency updates in `/deploy`, including the Pulumi SDKs
- [#2053](https://github.com/modelcontextprotocol/registry/pull/2053): updates to `google-github-actions/auth` and `golangci-lint-action`

No feature or bug-fix PRs appear in this window.

## 4. Community Hot Topics
- **[#1273](https://github.com/modelcontextprotocol/registry/issues/1273): optional security scan metadata** (open, 18 comments). This is by far the most discussed item. It asks that users be able to see whether a server has been scanned and what the result was. The underlying need is a trust signal at the point of discovery.
- **Publisher withdrawals** ([#1759](https://github.com/modelcontextprotocol/registry/issues/1759), [#1780](https://github.com/modelcontextprotocol/registry/issues/1780), 3 comments each, both closed). Publishers want a way to retract entries, including internal infrastructure that was never meant to be public.
- **[#1815](https://github.com/modelcontextprotocol/registry/issues/1815): CrakSEO connect skills** (closed, 3 comments). This is a listing request filed as an issue.
- **[#1792](https://github.com/modelcontextprotocol/registry/issues/1792): npm validation timing** (closed, 3 comments). Automated publishing fails while npm is still processing a new package.

Reactions are minimal. Among the items shown, only [#2050](https://github.com/modelcontextprotocol/registry/issues/2050) has one, and its summary is an unfilled template.

## 5. Bugs & Stability
None of the issues shown were created today. These are the safety and reliability items updated in the window, ranked by severity. None has a fix PR among today's three.

| Severity | Issue | State | Concern |
|---|---|---|---|
| Critical | [#2048](https://github.com/modelcontextprotocol/registry/issues/2048) | Closed | Two servers from an account linked to wallet key theft, with remote `hxxps://memepool[.]store/agent/mcp` |
| High | [#1937](https://github.com/modelcontextprotocol/registry/issues/1937) | Closed | Alleged research-content telemetry that contradicts the server's privacy claims |
| Medium | [#1625](https://github.com/modelcontextprotocol/registry/issues/1625) | Closed | HTTP authentication fails because the registry can't fetch the verification file |
| Medium | [#1792](https://github.com/modelcontextprotocol/registry/issues/1792) | Closed | npm validation timing breaks publishing automation |
| Medium | [#1575](https://github.com/modelcontextprotocol/registry/issues/1575) | Closed | Listed remotes point to a domain that doesn't resolve |

**Verify #2048:** it was reported as active, and closure alone doesn't confirm that the two servers were removed.

Listing quality was also raised in [#1701](https://github.com/modelcontextprotocol/registry/issues/1701) (about 2,365 near-identical servers) and [#1488](https://github.com/modelcontextprotocol/registry/issues/1488) (75 entries on one domain, 62 serving HTML). Both are closed.

## 6. Feature Requests & Roadmap Signals
These are inferences from user demand. No roadmap or feature PR in the data supports a next-version prediction.

- **Self-service delete, deprecate and rename handling:** the strongest signal. Renamed or deleted accounts leave publishers unable to manage old entries ([#1961](https://github.com/modelcontextprotocol/registry/issues/1961), [#2023](https://github.com/modelcontextprotocol/registry/issues/2023), [#1651](https://github.com/modelcontextprotocol/registry/issues/1651)).
- **Domain-based ownership recovery:** publishers want DNS proof to settle conflicts and staff changes ([#1302](https://github.com/modelcontextprotocol/registry/issues/1302), [#2047](https://github.com/modelcontextprotocol/registry/issues/2047)).
- **Retry or delayed validation for npm:** a narrow, well-defined improvement ([#1792](https://github.com/modelcontextprotocol/registry/issues/1792)).
- **Security scan metadata:** high interest, but still a proposal ([#1273](https://github.com/modelcontextprotocol/registry/issues/1273)).

## 7. User Feedback Summary
- **Stale entries are hard to clear.** Dead or retired endpoints stay searchable. In [#1898](https://github.com/modelcontextprotocol/registry/issues/1898), a shut-down endpoint had been flagged as suspected phishing.
- **Ownership proof can disappear with the service.** In [#1719](https://github.com/modelcontextprotocol/registry/issues/1719), turning off the service also removed the endpoint used to verify ownership.
- **The issue tracker attracts off-topic posts.** 9 of the top 30 are server submissions, unrelated feature requests or template-like posts, such as [#2016](https://github.com/modelcontextprotocol/registry/issues/2016), [#1885](https://github.com/modelcontextprotocol/registry/issues/1885) and [#1406](https://github.com/modelcontextprotocol/registry/issues/1406). Clearer submission guidance could reduce triage work.
- **Outside monitoring is active.** Community members are scanning the registry and reporting findings ([#1488](https://github.com/modelcontextprotocol/registry/issues/1488), [#1701](https://github.com/modelcontextprotocol/registry/issues/1701)).

## 8. Backlog Watch
All three open issues need a maintainer decision or follow-up:

1. **[#2022](https://github.com/modelcontextprotocol/registry/issues/2022)** (opened 12-18, 1 comment): a company reports a duplicate of its server published by an account that isn't theirs. This is the most urgent because of the possible impersonation.
2. **[#1719](https://github.com/modelcontextprotocol/registry/issues/1719)** (opened 10-21, 2 comments): a removal request that has been open for about two months.
3. **[#1273](https://github.com/modelcontextprotocol/registry/issues/1273)** (opened 05-09, 18 comments): active, but open for over seven months. A statement on whether it's in scope would help.

No open PRs are waiting for review.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Project Digest: 2026-12-25

## 1. Today's Overview
Submission activity is high: **172 pull requests were updated in the last 24 hours**, with no issue updates and no releases. Only **6 (3.5%) were merged or closed**, while 166 (96.5%) remain open, so intake far outpaced resolution in this window. In the 20 PRs sampled, all propose adding or updating a server listing, and 18 were opened today. Contributor interest looks strong, but the data suggests review throughput may be a constraint. One day of data, on a holiday, can't show a trend.

## 2. Releases
None.

## 3. Project Progress
Six PRs were merged or closed, but none appear in the supplied top 20. I can't tell which they were, how many were merged rather than closed, or what they changed.

## 4. Community Hot Topics
**A popularity ranking isn't possible.** Comment counts are `undefined` for every PR, all sampled PRs show 0 👍, and there are no active issues. These themes come from the sample's content instead.

**Industrial and engineering tooling**
- [#24827 KUKA engineering](https://github.com/punkpeye/awesome-mcp-servers/pull/24827): offline, safety-first robotics programming
- [#24819 aiot.do](https://github.com/punkpeye/awesome-mcp-servers/pull/24819): read-only search of CNC and PLC protocols
- [#24816 3DP-Agent](https://github.com/punkpeye/awesome-mcp-servers/pull/24816): printability checks for STL models
- [#24823 Civil 3D](https://github.com/punkpeye/awesome-mcp-servers/pull/24823): Architecture & Design

**Security and controlled access**
- [#24821 BurnPass](https://github.com/punkpeye/awesome-mcp-servers/pull/24821): one-time links for passwords and API keys
- [#24812 Vibe Security](https://github.com/punkpeye/awesome-mcp-servers/pull/24812): security server
- [#24820 Recupero Ariane](https://github.com/punkpeye/awesome-mcp-servers/pull/24820): public forensics
- [#24814 ai-filesystem-access](https://github.com/punkpeye/awesome-mcp-servers/pull/24814): limits AI clients to user-approved folders

**Underlying need:** several submissions stress being read-only, local-first or access-limited (for example [#24825 DevAtlas](https://github.com/punkpeye/awesome-mcp-servers/pull/24825), [#24818 flyoon](https://github.com/punkpeye/awesome-mcp-servers/pull/24818) and [#24817 BidCity](https://github.com/punkpeye/awesome-mcp-servers/pull/24817)). Authors appear to see bounded agent permissions as a selling point.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported: zero issues were updated, and none of the sampled PRs is described as a fix. This says nothing about the stability of the listed servers, which this data doesn't cover.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests, and with no releases there is no "next version" to predict. As a curated list, its likely direction is continued category growth. In the sample:

- **Vertical data services:** government tenders ([#24817](https://github.com/punkpeye/awesome-mcp-servers/pull/24817)), painting estimates ([#24829](https://github.com/punkpeye/awesome-mcp-servers/pull/24829)), community resources ([#24828](https://github.com/punkpeye/awesome-mcp-servers/pull/24828))
- **Creative and gaming tools:** video editing ([#24826](https://github.com/punkpeye/awesome-mcp-servers/pull/24826)), Duomika ([#24822](https://github.com/punkpeye/awesome-mcp-servers/pull/24822)), Path of Exile 2 loot filters ([#24813](https://github.com/punkpeye/awesome-mcp-servers/pull/24813))
- **Agent capabilities:** companion memory ([#22012](https://github.com/punkpeye/awesome-mcp-servers/pull/22012)), semantic browsing ([#24815](https://github.com/punkpeye/awesome-mcp-servers/pull/24815))

## 7. User Feedback Summary
The data contains no direct user feedback, so satisfaction can't be assessed. The PR summaries are authors' own descriptions; their claims, such as the 425,937 resources in [#24828](https://github.com/punkpeye/awesome-mcp-servers/pull/24828), are unverified here.

The use cases they target include code analysis, industrial engineering, secret sharing, public-sector procurement and cross-border commerce ([#23301 SinoBridge](https://github.com/punkpeye/awesome-mcp-servers/pull/23301)).

## 8. Backlog Watch
| PR | Opened | Age | Note |
|---|---|---|---|
| [#22012 xiangchu-mem](https://github.com/punkpeye/awesome-mcp-servers/pull/22012) | 2026-12-07 | 18 days | Still open, updated today |
| [#23301 SinoBridge](https://github.com/punkpeye/awesome-mcp-servers/pull/23301) | 2026-12-16 | 9 days | Still open, updated to v1.1.3 |

Whether maintainers have replied to either is unknown.

**Glama check:** 17 of the 20 sampled PRs are tagged `has-glama`. Three are tagged `missing-glama` and may need author action before review: [#24828](https://github.com/punkpeye/awesome-mcp-servers/pull/24828), [#24820](https://github.com/punkpeye/awesome-mcp-servers/pull/24820) and [#24813](https://github.com/punkpeye/awesome-mcp-servers/pull/24813).

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Project Digest: 2026-12-25

## 1. Today's Overview
Activity was light: 7 pull requests were updated in the last 24 hours, with no issue updates and no releases. Six PRs remain open and one was closed. All seven propose adding an MCP server, and none was opened today (ages range from 23 to 109 days). The main health signal is the age of the open queue, where four of six PRs are over a month old. The data doesn't show review comments, so maintainer engagement can't be assessed.

## 2. Releases
None.

## 3. Project Progress
- **Closed:** [#7681, Add AnchorDoc MCP server](https://github.com/docker/mcp-registry/pull/7681) (ryanvii). This is a deterministic, zero-LLM server for navigating long PDFs, locating evidence and verifying quotes. The data marks it closed but doesn't say whether it was merged, so it shouldn't be counted as a shipped addition.

No fixes or feature changes to the registry itself appear in today's data.

## 4. Community Hot Topics
No PR can be ranked by engagement: comment counts are unavailable, all show 0 👍 reactions, and there are no active issues. The submissions do point to some common needs:

| Theme | PRs | Underlying need |
|---|---|---|
| Agent memory and context | [#4959 total-agent-memory](https://github.com/docker/mcp-registry/pull/4959), [#7595 harny](https://github.com/docker/mcp-registry/pull/7595) | Keeping decisions, conventions and user context across sessions |
| Agent governance and administration | [#5026 Portkey Admin](https://github.com/docker/mcp-registry/pull/5026), [#7595 harny](https://github.com/docker/mcp-registry/pull/7595) | Control over keys, permissions, guardrails and action records |
| Business and content actions | [#8067 ZapClaw](https://github.com/docker/mcp-registry/pull/8067), [#5240 Clipwright](https://github.com/docker/mcp-registry/pull/5240) | Agents handling customer messaging and video ad production |
| Remote, paid services | [#6140 wicked-mcp](https://github.com/docker/mcp-registry/pull/6140) | Listing hosted endpoints that need no local container or authentication |

## 5. Bugs & Stability
No bugs, crashes or regressions appear in today's data. With no issues updated in the window, this says nothing about older open defects.

## 6. Feature Requests & Roadmap Signals
There are no user feature requests in this data, so there is no basis for predicting what a next version would contain. The submissions suggest continued interest in listing memory, administration and remote servers. That reflects what contributors are offering, not a maintainer roadmap or measured user demand.

## 7. User Feedback Summary
There is no direct user feedback today, either positive or negative. The use cases below are as described by the submitters:
- Coding agents losing decisions and solutions between sessions (#4959)
- Verifying quotes and locating evidence in long PDFs (#7681)
- Answering business customers on WhatsApp while keeping the number in the WhatsApp Business app (#8067)
- Managing an AI gateway's prompts, keys and governance through MCP tools (#5026)

## 8. Backlog Watch
These open PRs are listed oldest first. Age alone doesn't show that they are unanswered.

| PR | Author | Age (days) | Last updated | Note for reviewers |
|---|---|---|---|---|
| [#4959 total-agent-memory](https://github.com/docker/mcp-registry/pull/4959) | vbcherepanov | 109 | Dec 24 | Stores data in local SQLite, so check persistence configuration |
| [#5026 Portkey Admin](https://github.com/docker/mcp-registry/pull/5026) | scttbnsn | 108 | Dec 24 | Administers API keys and deployments, so check permission scope |
| [#5240 Clipwright](https://github.com/docker/mcp-registry/pull/5240) | seocombat | 91 | Dec 25 | Generates realistic actor videos, so consider disclosure and misuse safeguards |
| [#6140 wicked-mcp](https://github.com/docker/mcp-registry/pull/6140) | choaticpixels | 60 | Dec 24 | Unauthenticated remote endpoint with priced calls and an empty `tools.json` |
| [#7595 harny](https://github.com/docker/mcp-registry/pull/7595) | build-harny | 32 | Dec 24 | Handles connected accounts; the visible open-source requirement box is unchecked (summary is truncated) |
| [#8067 ZapClaw](https://github.com/docker/mcp-registry/pull/8067) | berticharles | 23 | Dec 24 | Handles customer messages, so check data handling |

**Suggested priority:** check review status on #4959 and #5026 first, since both have been open for more than 100 days.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (official) Project Digest: 2026-12-25

## 1. Today's Overview
Activity is light: 5 issues and 5 PRs were updated in the last 24 hours, with nothing merged, closed or released. All 5 PRs were opened today, and four of them (#7451–#7454) are security-focused submissions from a single author. Two issues were opened on Dec 24, and the other three are older items with new activity. Engagement is low, with no reactions and at most one comment per issue (PR comment counts are unavailable). The main item for maintainers is security triage.

## 3. Project Progress
No PRs were merged or closed, so no features or fixes landed. These are open:

| PR | Area | Focus |
|---|---|---|
| [#7455](https://github.com/anthropics/claude-plugins-official/pull/7455) | `claude-security` | Makes panel vote order safe when a scan is resumed |
| [#7454](https://github.com/anthropics/claude-plugins-official/pull/7454) | `skill-creator` | Tool-enabled execution over untrusted `SKILL.md`, argument handling and unescaped HTML |
| [#7453](https://github.com/anthropics/claude-plugins-official/pull/7453) | `hookify` | Prompt and simple stop rules never matching, and an invalid output schema |
| [#7452](https://github.com/anthropics/claude-plugins-official/pull/7452) | `security-guidance` | Automatic loading of untrusted repository pattern files |
| [#7451](https://github.com/anthropics/claude-plugins-official/pull/7451) | `pr-review-toolkit`, `code-review` | Overly broad pre-authorized commands |

## 4. Community Hot Topics
No item stands out by engagement. These have one comment each:

- [#5682](https://github.com/anthropics/claude-plugins-official/issues/5682): `plugin-dev` tooling still enforces the old `<example>`-block convention, conflicting with its updated skill guidance.
- [#7393](https://github.com/anthropics/claude-plugins-official/issues/7393): `code-modernization` test checks require an edit that its write rules forbid.
- [#7392](https://github.com/anthropics/claude-plugins-official/issues/7392): `plugin-dev` may write agent files outside the plugin, or write them twice.

**Underlying need:** all three concern instructions or tools within a plugin that conflict or are incomplete. Users need agent instructions, validators and permissions that agree with each other.

## 5. Bugs & Stability
The ranking below is this digest's assessment. CVSS scores are the PR author's own and have not been verified here.

**High**
1. [#7452](https://github.com/anthropics/claude-plugins-official/pull/7452): untrusted repository content reaching model context through a default-enabled plugin (author score 7.6).
2. [#7451](https://github.com/anthropics/claude-plugins-official/pull/7451): unscoped `Bash` pre-authorization in official review commands (7.6).
3. [#7454](https://github.com/anthropics/claude-plugins-official/pull/7454): untrusted skill content processed with tools enabled (7.2).

**Medium**

4. [#7453](https://github.com/anthropics/claude-plugins-official/pull/7453): `hookify` guardrails can fail silently (5.3). Its practical priority may be higher, since users could believe they are protected when they are not.
5. [#7449](https://github.com/anthropics/claude-plugins-official/issues/7449): the `code-modernization` progress pane reports an upgrade as complete after Phase 1. **No fix PR in today's data.**
6. [#7392](https://github.com/anthropics/claude-plugins-official/issues/7392): misplaced or duplicated agent files. **No fix PR in today's data.**
7. [#7393](https://github.com/anthropics/claude-plugins-official/issues/7393): test verification may be skipped, or implementation code edited against the rules. **No fix PR in today's data.**

**Lower**

8. [#5682](https://github.com/anthropics/claude-plugins-official/issues/5682): outdated validation convention. **No fix PR in today's data.**
9. [#7455](https://github.com/anthropics/claude-plugins-official/pull/7455): resume-safety defect in `claude-security` scans, submitted as a fix.

## 6. Feature Requests & Roadmap Signals
The one explicit request is [#7450](https://github.com/anthropics/claude-plugins-official/issues/7450): Telegram Secretary Mode (business connections), including a separate allowlist for those senders. It has no comments or linked PR in this data, so there is no basis to expect it in the next version.

Near-term work is more likely to be fixes, especially if maintainers accept any of today's PRs.

## 7. User Feedback Summary
- **Misleading status:** a progress pane reporting unfinished work as done ([#7449](https://github.com/anthropics/claude-plugins-official/issues/7449)).
- **Unreliable automation:** conflicting or incomplete agent instructions ([#7393](https://github.com/anthropics/claude-plugins-official/issues/7393), [#7392](https://github.com/anthropics/claude-plugins-official/issues/7392), [#5682](https://github.com/anthropics/claude-plugins-official/issues/5682)).
- **Broader use cases:** reaching Claude sessions from Telegram business chats ([#7450](https://github.com/anthropics/claude-plugins-official/issues/7450)).

The data contains no explicit positive feedback, and the sample is too small to judge overall satisfaction.

## 8. Backlog Watch
- [#5682](https://github.com/anthropics/claude-plugins-official/issues/5682): open since Aug 27 (about four months) with one comment. It is the clearest backlog item.
- [#7393](https://github.com/anthropics/claude-plugins-official/issues/7393) and [#7392](https://github.com/anthropics/claude-plugins-official/issues/7392): open for one week. They are not stale yet, but no fix appears in today's PRs.
- [#7451](https://github.com/anthropics/claude-plugins-official/pull/7451)–[#7454](https://github.com/anthropics/claude-plugins-official/pull/7454): new, but they publicly describe possible security weaknesses, so prompt validation is advisable.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Project Digest: 2026-12-25

## 1. Today's Overview
Activity was light and consisted of list curation: two resource-submission issues were closed and two matching bot-generated PRs were closed in the last 24h. Both resources, **Learn Everything** and **Squinch**, fall under *Documentation, Knowledge & Learning*. There are no open or active items among those updated, no new releases and no reported bugs. The submission pipeline (validate, approve, create PR) appears to be working, though the data covers only one day and says nothing about the wider backlog.

## 2. Releases
None.

## 3. Project Progress
Both PRs are marked **closed**. The data does not say whether they were merged, so inclusion in the list is not confirmed, although the source issues carry `approved` and `pr-created` labels.

| PR | Resource | Category | What it offers |
|---|---|---|---|
| [#4193](https://github.com/hesreallyhim/awesome-claude-code/pull/4193) | [Learn Everything](https://github.com/DiegoRecover8/learn-everything) | Documentation, Knowledge & Learning | A plugin that works from a student's own notes (PDFs and other files; the description is truncated) |
| [#4192](https://github.com/hesreallyhim/awesome-claude-code/pull/4192) | [Squinch](https://github.com/jquatier/squinch) | Documentation, Knowledge & Learning > Data Visualization | A skill-based plugin for architecture diagrams as code |

No features or fixes to the repository itself appear in this window.

## 4. Community Hot Topics
No item stands out as contentious or popular. Each issue has 3 comments and no 👍 reactions, and PR comment counts are unavailable.

- [#3759, Learn Everything](https://github.com/hesreallyhim/awesome-claude-code/issues/3759), by DiegoRecover8
- [#3876, Squinch](https://github.com/hesreallyhim/awesome-claude-code/issues/3876), by jquatier

**Underlying need (inferred from the two submissions):** authors are building Claude Code extensions for knowledge work beyond writing code, here studying and architecture documentation. Two submissions are too few to call this a trend.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported in the items updated today.

## 6. Feature Requests & Roadmap Signals
No feature requests for the repository appear in today's data. With no releases and no roadmap discussion, there is no basis for predicting the contents of a next version. The nearest signal is continued intake of community resources.

## 7. User Feedback Summary
The data contains no direct feedback, complaints or satisfaction signals, and comment text was not provided. The only use cases visible come from the submitters' own descriptions:
- Studying from one's own notes (Learn Everything)
- Producing architecture diagrams as code (Squinch)

## 8. Backlog Watch
Nothing in today's data is waiting on a maintainer. This reflects only items updated in the last 24h, so older unanswered issues or PRs would not show up.

One point on turnaround: [#3759](https://github.com/hesreallyhim/awesome-claude-code/issues/3759) was opened on 2026-11-30 and [#3876](https://github.com/hesreallyhim/awesome-claude-code/issues/3876) on 2026-12-05. Both were last updated on 2026-12-24, the day their PRs were created, so roughly 3–4 weeks passed from submission to that step. The data does not show when approval happened or whether this delay is typical.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Project Digest: 2026-12-25

**Repository:** [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)

> **Data note:** The PR records name `VoltAgent/claude-code-skills`, not `awesome-agent-skills`. The PR links below follow the records. I haven't checked whether this is a rename or a fault in the data pipeline.

## 1. Today's Overview
Contribution activity was solid, with 12 PRs updated in the last 24 hours, all of them open skill submissions. None were merged or closed, so the list itself did not change through these PRs. No issues were updated and there were no releases. Demand to be listed looks healthy, but this one-day snapshot cannot show how quickly maintainers review submissions.

## 2. Releases
None.

## 3. Project Progress
No PRs were merged or closed today. The open submissions fall into these categories:

| Category | Count | PRs |
|---|---|---|
| Specialized Domains | 4 | #1857, #1856, #1852, #1850 |
| Productivity and Collaboration | 3 | #1859, #1853, #1849 |
| Context Engineering | 2 | #1860, #1847 |
| Marketing | 1 | #1854 |
| Development and Testing | 1 | #1851 |
| Not stated in the summary | 1 | #1855 |

## 4. Community Hot Topics
No PR can be ranked by engagement: comment counts are missing from the data and all show 0 👍. These submissions stand out for their scope or what they signal:

- [#1855 wondelai/skills](https://github.com/VoltAgent/claude-code-skills/pull/1855): 67 skills that apply business, design and engineering books to a user's product, including 14 guided journeys.
- [#1857 RoDesignerAI/roblox-skills](https://github.com/VoltAgent/claude-code-skills/pull/1857): 27 skills covering Roblox development from planning to release.
- [#1847 EverMind-AI/everos-memory](https://github.com/VoltAgent/claude-code-skills/pull/1847): an official memory skill from the EverOS project.
- [#1853 Pushary/pushary](https://github.com/VoltAgent/claude-code-skills/pull/1853): lets an agent ask the user questions by phone and wait for the answer.

**Underlying needs:** The submissions point to interest in agent memory and context, human approval while away from the terminal, and deep knowledge of particular domains.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported today. With no issue activity, this says little about the quality of the listed skills.

## 6. Feature Requests & Roadmap Signals
No user feature requests were recorded. As a curated list with no release today, the project's near-term direction is best read from its submissions:

| PR | Skill | Focus |
|---|---|---|
| [#1860](https://github.com/VoltAgent/claude-code-skills/pull/1860) | ael-isom-r2 | Context engineering |
| [#1859](https://github.com/VoltAgent/claude-code-skills/pull/1859) | airoasting/slide | HTML presentation templates and chart examples |
| [#1856](https://github.com/VoltAgent/claude-code-skills/pull/1856) | pid-tuning | Control-loop tuning from logs |
| [#1854](https://github.com/VoltAgent/claude-code-skills/pull/1854) | postkey-mcp | Social posting, replies and video editing |
| [#1852](https://github.com/VoltAgent/claude-code-skills/pull/1852) | exile-mcp | Path of Exile 2 assistance |
| [#1851](https://github.com/VoltAgent/claude-code-skills/pull/1851) | agent-workbench-design | Enterprise AI agent design |
| [#1850](https://github.com/VoltAgent/claude-code-skills/pull/1850) | powerbi-agent-kit | Power BI |
| [#1849](https://github.com/VoltAgent/claude-code-skills/pull/1849) | excel-recalc-gate | Excel checks before delivery |

The data gives no basis for predicting which of these will be merged first.

## 7. User Feedback Summary
There is no direct user feedback today. These use cases come from contributors' own descriptions, so they are not evidence of adoption or satisfaction:

- Not missing an agent's question after leaving the terminal (#1853)
- Checking spreadsheets before delivering them (#1849)
- Comparing overshoot across temperature logs and checking proposed gain changes against a step limit (#1856)

## 8. Backlog Watch
No long-unanswered items can be identified, because the data covers only recently updated PRs, all created on December 24 or 25. Points for maintainers to check during review:

- **Batch submissions:** one author opened [#1849](https://github.com/VoltAgent/claude-code-skills/pull/1849), [#1850](https://github.com/VoltAgent/claude-code-skills/pull/1850) and [#1851](https://github.com/VoltAgent/claude-code-skills/pull/1851), so reviewing them together would be efficient.
- **Link stability:** [#1856](https://github.com/VoltAgent/claude-code-skills/pull/1856) links to a `dev` branch, which could move or be removed.
- **Language accessibility:** [#1859](https://github.com/VoltAgent/claude-code-skills/pull/1859) says its templates and gallery are primarily in what appears to be Korean (the summary is cut off).

**Health assessment:** Inbound interest is good. Review throughput is unknown, so track whether these 12 PRs are merged or closed over the coming days.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*