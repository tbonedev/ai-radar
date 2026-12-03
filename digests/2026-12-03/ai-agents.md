# MCP Ecosystem Digest 2026-12-03

> Issues: 5 | PRs: 0 | Projects covered: 7 | Generated: 2026-12-03 08:37 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest — 2026-12-03

## 1. Today's Overview
Activity in `modelcontextprotocol/servers` was low over the last 24 hours. Five issues were updated and all five are open. No PRs were updated and there were no new releases. Four of the five issues come from one reporter (MicroMilo). They are detailed, reproducible bug and documentation reports against the `git` and `filesystem` reference servers. Each was also verified against `v2/main` (`002bcceed159`). Nothing was merged or closed, so the day's activity is intake and triage only.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today, and no fixes landed. None of today's issues has a linked fix PR yet.

## 4. Community Hot Topics
Discussion volume is very low:

- [#5636](https://github.com/modelcontextprotocol/servers/issues/5636) `interface-diff` discards the git error when resolving its default base (5 comments, updated 2026-12-02). It is the only issue with real discussion. It is labeled `bug` and `v2`, and concerns the repository's own tooling (`scripts/interface-diff.mjs`, also run in the `local:gate` npm stage). The underlying need is accurate diagnostics in the contributor and CI gate. A bare `try/catch` currently masks the real cause.
- [#5742](https://github.com/modelcontextprotocol/servers/issues/5742) has 1 comment. The other three issues have none, and no issue has any 👍 reactions.

## 5. Bugs & Stability
Ranked by user impact. None of these is a crash or data-loss bug. All are edge-case correctness problems.

1. **[#5742](https://github.com/modelcontextprotocol/servers/issues/5742): `git_reset` fails on a repository with no commits.**
   - It fails with `fatal: Not a valid object name HEAD` on an unborn branch.
   - It affects the PyPI release 2026.11.27 and `v2/main`.
   - It could trip up agents that initialize a repo and then try to reset or unstage.
2. **[#5745](https://github.com/modelcontextprotocol/servers/issues/5745): `git_diff` omits `--` after the target.**
   - It fails with an "ambiguous argument" error when a branch shares a name with a tracked file or directory.
   - A `--` separator is the standard git fix, so the change is probably small.
3. **[#5743](https://github.com/modelcontextprotocol/servers/issues/5743): the filesystem listing tools mislabel symlinks.**
   - `list_directory` and `list_directory_with_sizes` mark valid symlinks to allowed subdirectories as `[FILE]` instead of `[DIR]`.
   - This can mislead agents navigating the tree.
4. **[#5636](https://github.com/modelcontextprotocol/servers/issues/5636): `interface-diff` reports the wrong cause.**
   - It hides the underlying git error when resolving its default base.
   - It is a tooling and diagnostics problem, not a runtime problem.

No fix PRs exist for any of these.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests today. Two signals are worth noting:

- Every issue is tagged with a "Protocol era: Legacy (2025-11-25 or earlier)" field and a `v2/main` verification. The project is clearly running both a legacy line and a v2 line, and reporters are checking both.
- The git-server fixes (`--` separator, unborn-branch handling) are small and well specified. They are the most likely to be fixed quickly in the next release. I'm inferring that from the scope of the fixes. No maintainer has said so.

## 7. User Feedback Summary
- Users are running the reference servers through custom MCP clients over stdio. They install with `uvx`/`pip` or `npx`.
- The pain points are correctness at the edges of git and filesystem semantics: empty repos, ref and path ambiguity, and symlinks.
- [#5746](https://github.com/modelcontextprotocol/servers/issues/5746) shows that tool descriptions matter to LLM clients. `read_text_file` claims it "Handles various text encodings", but the implementation and README say UTF-8 only. A misleading description can cause an agent to pick the wrong tool or assume behavior that doesn't exist. The fix is probably a one-line description change.

## 8. Backlog Watch
- **[#5636](https://github.com/modelcontextprotocol/servers/issues/5636)** was created 2026-11-19. It has 5 comments and has been open about two weeks. It affects the `local:gate` pipeline, so it needs a maintainer decision or a PR.
- The four issues opened on 2026-12-02 and 2026-12-03 (#5742, #5743, #5745, #5746) are brand new and have had little or no maintainer response. They need triage and labeling. Because the reporter has already verified them against `v2/main`, they should be quick to confirm.

**Health assessment:** Today was quiet, with no merges, releases or PR activity. The one active contributor is producing high-quality bug reports, but PR throughput is the open question. Without fix PRs, these issues will accumulate.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report — 2026-12-03

## 1. Ecosystem Overview
The MCP ecosystem has moved from building servers to **distributing and curating them**. Today's digests cover seven projects: the reference servers, two registries (official and Docker), two awesome-lists and two Claude-adjacent catalogs (plugins and skills). Most volume is **submission intake**, not code. There are three signs of this: 183 PRs touched in one day on awesome-mcp-servers, 50 open PRs on the Docker registry and about 15 pending submissions on awesome-claude-code. The common risk across these projects is that **review and merge throughput lags inflow**. The reference code is maintained by a small group. The community feedback that points at real product gaps comes from first-party plugins such as Telegram.

## 2. Activity Comparison

Health scores are my own judgment from today's data, not project-reported figures.

| Project | Issues updated | PRs updated | Release | Health (1–5) | Note |
|---|---|---|---|---|---|
| MCP Servers | 5 (all open) | 0 | None | 3.5 | Quiet, with well-specified bugs and no fix PRs |
| MCP Registry (official) | 1 (closed) | 4 (3 open Dependabot, 1 closed) | None | 4 | Stable maintenance mode |
| Awesome MCP Servers | 0 | 183 (168 open, 15 merged/closed) | None | 3 | Very high inflow, about 8% cleared |
| Docker MCP Registry | 0 | 50 (all open, 0 merged) | None | 3 | Strong intake, zero merges, stale bot PRs |
| Claude Plugins (official) | 13 (9 open Telegram) | 15 (8 bot bumps) | None | 3 | Telegram backlog and a security issue open |
| Awesome Claude Code | 22 (18 open, 4 closed) | 0 | None | 3.5 | Validation automated, review manual |
| Awesome Agent Skills | 0 | 5 (all open) | None | 3.5 | Small queue, all about 1 day old |

No project shipped a release today.

## 3. MCP Servers's Position

**Advantages**
- It is the **canonical reference implementation**. The registries and lists point to it, and it sets the behavior other servers copy.
- Its reporters are rigorous. Four of its five issues are reproducible and were verified against `v2/main`. That is better triage input than the peers get.
- It is the only project in the set that runs a **dual protocol track**, with a legacy line and v2.

**Technical approach differences**
- It is **code**, not curation. Its bugs are semantic edge cases: git on an unborn branch, `--` separators, symlink labeling and misleading tool descriptions (#5746). The other projects mostly deal with metadata, listings and pinned SHAs.
- Its failures are small and mostly low-severity. The Claude Plugins backlog is different: it holds a possible security and privacy flaw (#6535) and message loss.

**Community size**
- It is **small by today's activity**: 5 issues and 0 PRs, against 183 PRs on awesome-mcp-servers. Four of its five issues come from one reporter, which is a single-contributor dependency.
- The weakness is **throughput**. There are no fix PRs, and #5636 has been open about two weeks.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| **Review and merge throughput** | Awesome MCP Servers, Docker Registry, Awesome Claude Code, Agent Skills, MCP Servers | Queues of 168 and 50 open PRs, about 15 pending submissions, zero merges at Docker and no fix PRs at MCP Servers |
| **Remote and hosted MCP endpoints** | Docker Registry, Awesome MCP Servers, Agent Skills | Streamable HTTP and OAuth 2.1 (#8118), "remote endpoint" as a credibility marker, MCP-backed skills (#1554, #1555) |
| **Agent memory and persistence** | Awesome MCP Servers, Awesome Claude Code | Knowledge & Memory is the most crowded category on the first. #3818 and #3699 are examples on the second |
| **Safety and guardrails** | Awesome Claude Code, Awesome MCP Servers, Claude Plugins | Snapshots and command guardrails (#3829, #3827), pre-trade limits (#18364), and the permission-prompt broadcast in #6535 |
| **Supply-chain hygiene and pinning** | Docker Registry, MCP Registry, Claude Plugins | Stale pin PRs (some about 13 months old), the pulumi/cosign/sbom Actions bump (#1946) and the stale `remember` pin (#6963) |
| **Cross-agent portability** | Claude Plugins, Agent Skills | Hooks fail under Codex (#3173), and `npx skills add` is used as a packaging convention |
| **Windows and cross-platform quality** | Claude Plugins, Awesome Claude Code | `remember` hang, `run_eval` failure, and macOS-heavy tooling |

## 5. Differentiation Analysis

- **MCP Servers:** the audience is server authors and client builders. It is code, with correctness as the main concern.
- **MCP Registry (official):** the audience is publishers and consumers. The open problem is **publisher identity**, such as linking `io.github.*` to domain namespaces (#1556).
- **Docker MCP Registry:** the audience is container and enterprise users. It is pin-based and increasingly lists remote servers, some with closed source (meraGEO), which raises trust questions.
- **Awesome MCP Servers:** a broad human-readable discovery list, gated by automated checks (`has-glama`, `valid-name`). It has regional and niche breadth.
- **Claude Plugins:** a first-party marketplace with a partner bump pipeline. User pain centers on Telegram as a remote-control channel.
- **Awesome Claude Code:** a Claude Code-specific list with a template and a validation bot. It covers tooling beyond plugins, such as mods and alternative clients.
- **Awesome Agent Skills:** skills with `SKILL.md` conventions and a 10-word description limit. It is the smallest and most uniform of the seven.

## 6. Community Momentum & Maturity

- **High inflow, bottlenecked review:** Awesome MCP Servers and Docker Registry. The first is clearing about 8% of what it touches. The second merged nothing today.
- **Active, with a first-party backlog:** Claude Plugins. Bot activity is healthy, but human requests are 6–9 months old (#929, #1872).
- **Moderate, validation-automated:** Awesome Claude Code. Intake works, and the maintainer decision is the open step.
- **Stabilizing or quiet:** MCP Registry (Dependabot only) and MCP Servers (low volume with a v2 line in progress).
- **Early and small:** Awesome Agent Skills. Its queue is only about one day old, so no overdue signal yet.

Nothing in this set looks rapidly iterating at the code level today. The growth is in listings.

## 7. Trend Signals

1. **Distribution is now the constraint.** Building servers is easy, and discovery, trust and curation are where the queues form. Developers should plan for several listing channels, and should treat the Official Registry and Glama as baseline.
2. **Remote and OAuth-based servers are becoming the default shape for vendors.** Plan for Streamable HTTP and OAuth 2.1 with PKCE, not only stdio.
3. **Guardrails are a product category.** Rollback, command blocking, order limits and seller vetting all appear. Agents with real authority need these by default.
4. **Tool descriptions are part of the API.** #5746 shows that a wrong claim like "handles various text encodings" can mislead an LLM client, so descriptions should be tested and kept accurate.
5. **Identity and provenance are unsolved.** Duplicate namespaces (#1556), closed-source remote servers and stale pins all point to a need for verifiable publisher identity and pin freshness.
6. **Remote control channels matter.** Telegram demand (reply context, typing indicator, voice) suggests long-running agents are used away from the terminal. Message loss and prompt broadcast (#6535) are trust issues there.
7. **Portability is expected.** Plugins and skills are being used in Codex and other harnesses, so avoid single-vendor hook assumptions.

**Caveats:** Comment counts and reactions were missing for several projects, so ranking is by theme and activity. Closed PRs and issues are not confirmed as merged or accepted. Several forecasts above (fix likelihood, category growth) are inferences, not maintainer statements.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry (Official) Project Digest: 2026-12-03

## 1. Today's Overview
Activity was low and almost entirely automated. One issue was updated (closed) and four PRs were updated. Three of the four PRs are open Dependabot dependency bumps, and the fourth is a closed, superseded Dependabot PR. There were no new releases, no merged feature work and no new bug reports. The project looks stable and quietly maintained. The only human-authored item was a namespace-ownership issue that closed after discussion.

## 2. Releases
No new releases.

## 3. Project Progress
No functional PRs were merged today. The one closed PR is housekeeping:
- [#1921](https://github.com/modelcontextprotocol/registry/pull/1921) (closed, Dependabot): bumped the go-dependencies group (`azkeys`, `huma/v2`). It was opened on 2026-11-25 and closed on 2026-12-03. The data doesn't say why it was closed. It was most likely superseded by [#1948](https://github.com/modelcontextprotocol/registry/pull/1948), which covers the same group plus `cloud.google.com/go/auth`.

## 4. Community Hot Topics
Engagement was thin, and no item has any 👍 reactions.
- **[#1556](https://github.com/modelcontextprotocol/registry/issues/1556), dual-namespace ownership** (2 comments, closed). Author Wolfe-Jam reports that `rust-faf-mcp` is published under two namespaces:
  - `one.faf/rust-faf-mcp`, a verified domain, is at v0.4.2 and current.
  - `io.github.Wolfe-Jam/rust-faf-mcp` is at v0.3.1 and stale.

  The two listings have drifted apart, and the registry has no way to link them as one publisher. The underlying need is a way to link a GitHub-based namespace to a verified-domain namespace. Without one, users can find stale listings, and publishers have to maintain duplicates by hand. The data doesn't say how the issue was resolved.

## 5. Bugs & Stability
No new bugs, crashes or regressions were reported today. #1556 describes a data-consistency problem, not a defect in the code: stale duplicate listings. It is closed.

## 6. Feature Requests & Roadmap Signals
The only signal is #1556's implicit request for publisher identity unification, such as aliasing or linking namespaces, or deprecating and redirecting stale entries. It was closed, so it may have been resolved, declined or folded into other work. The data doesn't say which. It is not a confirmed roadmap item for the next version.

## 7. User Feedback Summary
- Publishers who use both `io.github.*` and domain namespaces face a maintenance burden. They have to publish every version twice, or else one listing goes stale.
- Consumers can't tell which listing is canonical. In this case, v0.3.1 and v0.4.2 of the same crate are both discoverable.
- No satisfaction or dissatisfaction signals appeared beyond this.

## 8. Backlog Watch
- #1556 stayed open for about 3.5 months (2026-08-20 to 2026-12-02) before it was closed. That suggests namespace-identity questions get slow attention.
- The open Dependabot PRs are routine but should be reviewed and merged so dependencies don't fall behind:
  - [#1948](https://github.com/modelcontextprotocol/registry/pull/1948): Go dependencies (`cloud.google.com/go/auth`, `azkeys`, `huma/v2`).
  - [#1947](https://github.com/modelcontextprotocol/registry/pull/1947): deploy Go dependencies (`pulumi-kubernetes/sdk/v4`, `pulumi/sdk/v3`).
  - [#1946](https://github.com/modelcontextprotocol/registry/pull/1946): GitHub Actions (`pulumi/actions` 7.1.0→7.2.0, `cosign-installer`, `sbom-action`). It touches supply-chain tooling, so a maintainer should check it.
- No other long-stale items appear in today's data.

**Project health:** stable, in maintenance mode, with no urgent items.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Digest — 2026-12-03

Repo: [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)

## 1. Today's Overview
The repo is a curated list, so its activity is almost all PR submissions. There were 183 PRs updated in 24h (168 open, 15 merged or closed) and no issues or releases. Submission volume is high. PR numbers have reached about #21563, so the queue is growing faster than it is being cleared. The visible sample shows new listings across Finance, Knowledge & Memory, Browser Automation, Aggregators and OS Automation. Comment counts were not reported (`undefined`) and the 👍 count is 0 on every PR shown. Discussion-based "hot topics" therefore can't be measured, and I rank by activity and theme instead.

## 2. Releases
No new releases.

## 3. Project Progress
Only 15 of the 183 PRs were merged or closed. The sample shows four closed PRs, but the data doesn't say whether they were merged or rejected:
- [#20171](https://github.com/punkpeye/awesome-mcp-servers/pull/20171): Snapstock dividend safety MCP (Finance & Fintech), created 2026-11-20.
- [#21244](https://github.com/punkpeye/awesome-mcp-servers/pull/21244): tanbopiao/jiwei, a pixel particle VFX engine (Gaming).
- [#21287](https://github.com/punkpeye/awesome-mcp-servers/pull/21287): wengu, cross-session memory (Knowledge & Memory).
- [#20947](https://github.com/punkpeye/awesome-mcp-servers/pull/20947): tanbopiao/sop-retrieval-mcp (Knowledge & Memory).

Three of the four closed PRs come from one author, `tanbopiao`. That pattern may point to consolidation of their submissions into [#21446](https://github.com/punkpeye/awesome-mcp-servers/pull/21446), which bundles tanze and pialuo and is still open. This is an inference from the data, not something it states. The throughput is about 8% of the day's touched PRs.

## 4. Community Hot Topics
Comment data is unavailable, so these are the recurring themes in the sample:
- **Knowledge & Memory** is the most crowded category: [#16703](https://github.com/punkpeye/awesome-mcp-servers/pull/16703) (dsh-qianyuan), [#17351](https://github.com/punkpeye/awesome-mcp-servers/pull/17351) (infernoflow), [#21552](https://github.com/punkpeye/awesome-mcp-servers/pull/21552) (Zeusi) and the closed tanbopiao entries. The underlying need is persistent, versioned agent memory that is shared across sessions or through git.
- **Finance & trading:** [#21556](https://github.com/punkpeye/awesome-mcp-servers/pull/21556) (Indian NSE options), [#19412](https://github.com/punkpeye/awesome-mcp-servers/pull/19412) (vet402, x402 seller checks) and [#18364](https://github.com/punkpeye/awesome-mcp-servers/pull/18364) (openpitkit/officer, pre-trade order limits). These show demand for guardrails and pay-per-call (x402) payment patterns for agents.
- **Gateways and aggregators:** [#21560](https://github.com/punkpeye/awesome-mcp-servers/pull/21560) (nia-connectors, 470+ services) and [#19156](https://github.com/punkpeye/awesome-mcp-servers/pull/19156) (AIPages registry).
- **Agent tooling:** [#21563](https://github.com/punkpeye/awesome-mcp-servers/pull/21563) (PlumbCheck, tool-call testing), [#21555](https://github.com/punkpeye/awesome-mcp-servers/pull/21555) (CX Agent OS) and [#21559](https://github.com/punkpeye/awesome-mcp-servers/pull/21559) (Pagefork).
- **Niche and regional:** [#21558](https://github.com/punkpeye/awesome-mcp-servers/pull/21558) (Chinese lottery data) and [#21557](https://github.com/punkpeye/awesome-mcp-servers/pull/21557) (image processing with x402).

## 5. Bugs & Stability
There are no issues and no bug reports. The only quality signal is the automated PR labels, and one PR fails a check:
- [#21562](https://github.com/punkpeye/awesome-mcp-servers/pull/21562) (appport-bridge) and [#16703](https://github.com/punkpeye/awesome-mcp-servers/pull/16703) carry `missing-glama`. The Glama listing or backlink is absent, which blocks acceptance under the repo's contribution rules.
- #21562 also claims alphabetical placement "between `rchurro/kasm-use` and `Dominic-DK/askew-mcp`". Those two names are not in alphabetical order relative to each other, so the placement should be checked.

## 6. Feature Requests & Roadmap Signals
No feature requests were filed, since there are no issues. Signals from the PRs:
- Several submissions emphasize **remote Streamable HTTP endpoints** and listing in the **Official MCP Registry** ([#21557](https://github.com/punkpeye/awesome-mcp-servers/pull/21557), [#21552](https://github.com/punkpeye/awesome-mcp-servers/pull/21552)). Contributors treat both as credibility markers.
- **x402 pay-per-call** appears in two PRs (#21557, #19412). A dedicated payments or x402 category is plausible if the pattern keeps growing.
- Zero-dependency, stdlib-only servers are a recurring selling point (#21558, #21446).

## 7. User Feedback Summary
There are no direct user comments. The submissions suggest that:
- Builders want agent memory that lives with the code or persists across sessions.
- They want safety layers for agents that handle money (order limits, seller vetting).
- They want one gateway in front of many services, to cut per-server configuration.
- Many authors, including Chinese-market projects, now ship their own MCP servers. Contributor demand is global.

Some PRs carry a 🤖🤖🤖 marker in the title ([#16703](https://github.com/punkpeye/awesome-mcp-servers/pull/16703), [#19412](https://github.com/punkpeye/awesome-mcp-servers/pull/19412), [#18364](https://github.com/punkpeye/awesome-mcp-servers/pull/18364), [#21556](https://github.com/punkpeye/awesome-mcp-servers/pull/21556)). It appears to flag agent-assisted submissions, and the data gives no more detail.

## 8. Backlog Watch
Older PRs touched today are still open and need maintainer attention:
- [#16703](https://github.com/punkpeye/awesome-mcp-servers/pull/16703) (opened 2026-10-17, about 7 weeks old, `missing-glama`). It needs either a Glama listing or a closure.
- [#17351](https://github.com/punkpeye/awesome-mcp-servers/pull/17351) (2026-10-23, infernoflow).
- [#18364](https://github.com/punkpeye/awesome-mcp-servers/pull/18364) (2026-11-02, openpitkit/officer).
- [#19156](https://github.com/punkpeye/awesome-mcp-servers/pull/19156) (2026-11-10, AIPages).
- [#19412](https://github.com/punkpeye/awesome-mcp-servers/pull/19412) (2026-11-13, vet402).

Each of these passes the automated checks (`has-glama`, `valid-name`), except #16703. They have been waiting 3 to 7 weeks, so the backlog is the main health concern. With 168 PRs open, the project would benefit from batch merging of check-passing entries or more automation. The risks are contributor drop-off and merge conflicts in the alphabetical lists.

**Health summary:** Inflow is very high and clearance is low. Automated labeling works, but review capacity is the bottleneck.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Digest, 2026-12-03

Source: [docker/mcp-registry](https://github.com/docker/mcp-registry)

## 1. Today's Overview

Activity was PR-only today. No issues were updated, there were no releases, and none of the 50 PRs updated in the last 24h were merged or closed. All 50 are open. They fall into two groups. One is new server submissions: five or more were opened today (#8116–#8122), and the registry's PR numbers are now above 8100. The other is a pile of automated `chore: update pin` PRs from `mcp-registry-bot[bot]`. Intake is healthy, but nothing was merged today, so review throughput looks like the bottleneck. The data shows no comment or reaction counts (comments show as `undefined`, 👍 is 0 on every item), so engagement can't be ranked.

## 2. Releases

No new releases.

## 3. Project Progress

No PRs were merged or closed today, so no features or fixes landed. Today's activity was submissions entering the queue.

## 4. Community Hot Topics

Comment counts are unavailable (`undefined`), so no PR can be ranked by discussion. The new submissions are listed below by theme.

- **Web data and scraping**
  - [#8122 scrapingrabbit-mcp](https://github.com/docker/mcp-registry/pull/8122) is a read-only server for YouTube transcripts and comments, TikTok, Instagram, X, Amazon, Walmart, Google and SEO data. It points to a pinned source commit under MIT.
  - [#8116 SocialSeal](https://github.com/docker/mcp-registry/pull/8116) is a remote server for social and AI-search visibility.
- **AI visibility and GEO**
  - [#8121 meraGEO AI Visibility](https://github.com/docker/mcp-registry/pull/8121) is a remote server whose source code is not public.
- **Finance and business**
  - [#8120 CurrencyCore](https://github.com/docker/mcp-registry/pull/8120) offers ECB rates, FX conversion, PPP pricing and FX analytics.
  - [#8118 Assured Books](https://github.com/docker/mcp-registry/pull/8118) is a remote server for small-business bookkeeping, using OAuth 2.1 with PKCE.
- **Developer and security tools**
  - [#8117 Frame](https://github.com/docker/mcp-registry/pull/8117) is a security scanner that follows attacker data across files in Python, JS/TS, Java and C#.
- **Consumer and vertical**
  - [#8119 Watch Faces](https://github.com/docker/mcp-registry/pull/8119) is a read-only remote server for a catalog of about 2,700 Apple Watch faces.
  - [#5060 Playgama](https://github.com/docker/mcp-registry/pull/5060) is a remote server for developer-cabinet game management. It was opened 2026-09-11 and updated today.

**Underlying needs:**
- **Remote servers:** most new submissions are `type: remote` (streamable-http, OAuth). Vendors increasingly host their own endpoints instead of shipping container images.
- **Agent access to SaaS APIs:** scraping, finance, bookkeeping and marketing analytics are the main areas.

## 5. Bugs & Stability

No issues or bug reports were filed today. The data shows no regressions or crashes.

## 6. Feature Requests & Roadmap Signals

There were no feature requests, since no issues were updated. Indirect signals from the submissions:
- The registry will likely keep absorbing more remote, OAuth-based servers. Some, like meraGEO, have closed-source backends. This may raise trust and review-policy questions about listing servers that can't be inspected.
- The submissions are heavy on data and analytics, and light on infrastructure tooling.

## 7. User Feedback Summary

No user comments are available. Submitter descriptions suggest these motivations:
- Making vendor APIs available to agents with a read-only, low-risk profile (#8122, #8119).
- Standardized auth, using OAuth 2.1 with dynamic client registration (#8118).
- Contributors usually disclose that they built the server themselves (#8122).

## 8. Backlog Watch

Old open PRs need maintainer attention. Several are bot pin updates that have been stale for months:

| PR | Age (created) | Note |
|---|---|---|
| [#523 oxylabs pin](https://github.com/docker/mcp-registry/pull/523) | 2025-11-03 | Oldest in the sample, about 13 months |
| [#788 omi pin](https://github.com/docker/mcp-registry/pull/788) | 2025-11-26 | |
| [#1051 opik pin](https://github.com/docker/mcp-registry/pull/1051) | 2026-02-04 | |
| [#1083 stripe pin](https://github.com/docker/mcp-registry/pull/1083) | 2026-02-07 | |
| [#4094 temporal pin](https://github.com/docker/mcp-registry/pull/4094) | 2026-06-27 | |
| [#4366 render](https://github.com/docker/mcp-registry/pull/4366), [#4368 sonarqube](https://github.com/docker/mcp-registry/pull/4368), [#4369 testkube](https://github.com/docker/mcp-registry/pull/4369), [#4381 mongodb](https://github.com/docker/mcp-registry/pull/4381), [#4510 markitdown](https://github.com/docker/mcp-registry/pull/4510) | July 2026 | |
| [#5291 ref pin](https://github.com/docker/mcp-registry/pull/5291) | 2026-09-29 | |
| [#7735 markdownify pin](https://github.com/docker/mcp-registry/pull/7735) | 2026-11-26 | |
| [#5060 Playgama](https://github.com/docker/mcp-registry/pull/5060) | 2026-09-11 | A human-submitted server, open about 12 weeks |

**Recommendations:**
- Merge or close the stale pin PRs. Automation that re-touches them daily without merging them adds noise and leaves servers pinned to old commits.
- Look at #5060, which is a contributor submission and has waited the longest.

**Health assessment:** inbound interest is strong. Merge throughput is weak today and the backlog is aging.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (Official) Digest — 2026-12-03

## 1. Today's Overview
Activity is moderate and dominated by automation: 8 of 15 updated PRs are `github-actions[bot]` SHA bumps for partner plugins (slack, neon, aiven, posthog, qodo, cloudflare). Human activity is concentrated on the **Telegram plugin**, where 9 of 13 updated issues are open. Many are months old, and a question about whether the plugin is abandoned ([#3280](https://github.com/anthropics/claude-plugins-official/issues/3280)) signals growing community frustration. There were no new releases. One issue closed: a `security-guidance` bug ([#7252](https://github.com/anthropics/claude-plugins-official/issues/7252)). Overall health: the marketplace pipeline is working, but first-party plugin maintenance, Telegram in particular, looks slow.

## 2. Releases
No new releases.

## 3. Project Progress
There is no feature merge activity in this window. The closed PRs are all superseded bot bumps:
- Superseded or closed: [#7157](https://github.com/anthropics/claude-plugins-official/pull/7157) (cloudflare), [#7272](https://github.com/anthropics/claude-plugins-official/pull/7272) and [#6746](https://github.com/anthropics/claude-plugins-official/pull/6746) (slack), [#7269](https://github.com/anthropics/claude-plugins-official/pull/7269) and [#7175](https://github.com/anthropics/claude-plugins-official/pull/7175) (neon), [#7169](https://github.com/anthropics/claude-plugins-official/pull/7169) (posthog), [#6943](https://github.com/anthropics/claude-plugins-official/pull/6943) (qodo-standards), [#7122](https://github.com/anthropics/claude-plugins-official/pull/7122) (qodo). The data doesn't say whether these were merged or closed unmerged.
- Newly opened bumps: slack [#7275](https://github.com/anthropics/claude-plugins-official/pull/7275), neon [#7274](https://github.com/anthropics/claude-plugins-official/pull/7274), aiven [#7273](https://github.com/anthropics/claude-plugins-official/pull/7273), posthog [#7270](https://github.com/anthropics/claude-plugins-official/pull/7270), qodo-standards [#7268](https://github.com/anthropics/claude-plugins-official/pull/7268), qodo [#7267](https://github.com/anthropics/claude-plugins-official/pull/7267).
- Issue [#7252](https://github.com/anthropics/claude-plugins-official/issues/7252) (security-guidance's self-refute pass sees only the first 8,000 characters of the diff, so it wrongly dismisses findings in later files as pre-existing) was closed within a day. That suggests responsive maintenance on this plugin.

## 4. Community Hot Topics
- **Telegram reply/quote context.** [#929](https://github.com/anthropics/claude-plugins-official/issues/929) has 9 👍, the most reactions of any item today, and [#2788](https://github.com/anthropics/claude-plugins-official/issues/2788) has 4 👍 and 7 comments. Claude can't see which message a user is replying to, which breaks conversational context.
- **Telegram interactivity.** [#1872](https://github.com/anthropics/claude-plugins-official/issues/1872) asks for inline keyboard buttons and `callback_query` support. It has 8 comments, the most of any item. Users want structured, button-driven workflows.
- **Plugin abandonment concern.** [#3280](https://github.com/anthropics/claude-plugins-official/issues/3280) asks whether the Telegram plugin is abandoned. The underlying need is a maintainer roadmap or status signal.
- **Cross-agent compatibility.** [#3173](https://github.com/anthropics/claude-plugins-official/issues/3173) reports that `security-guidance` 2.0.6 hooks are incompatible with Codex CLI (7 comments). Plugins are being used outside Claude Code.

## 5. Bugs & Stability
Ranked by severity:
1. **Security / privacy — [#6535](https://github.com/anthropics/claude-plugins-official/issues/6535):** Telegram and Discord permission prompts are broadcast to every paired recipient, not just the owner. This could let non-owners see or act on approval prompts. No fix PR is linked.
2. **Silent message loss — [#5724](https://github.com/anthropics/claude-plugins-official/issues/5724):** Telegram messages with block-level rich content (lists, tables) are silently dropped, with no logging. [PR #7048](https://github.com/anthropics/claude-plugins-official/pull/7048), a draft with nine Telegram fixes for messages that never arrive, may be related. I haven't checked that it covers this issue.
3. **Windows hang — [#6963](https://github.com/anthropics/claude-plugins-official/issues/6963):** The `remember` plugin is pinned to v0.43.1 in the marketplace. That version has a PostToolUse hang of up to 600 s on Windows, fixed upstream in v0.43.2. A pin bump is needed.
4. **Windows eval failure — [#7271](https://github.com/anthropics/claude-plugins-official/issues/7271):** `skill-creator`'s `run_eval` reports 0% trigger rate on Windows, and parallel workers cross-talk. This one is new today and has no comments yet.
5. **Compatibility — [#3173](https://github.com/anthropics/claude-plugins-official/issues/3173):** `security-guidance` hooks don't work with Codex.
6. **Closed:** [#7252](https://github.com/anthropics/claude-plugins-official/issues/7252).

## 6. Feature Requests & Roadmap Signals
All of these are Telegram requests:
- Reply/quote context: [#929](https://github.com/anthropics/claude-plugins-official/issues/929), [#2788](https://github.com/anthropics/claude-plugins-official/issues/2788).
- Emoji reactions: [#1647](https://github.com/anthropics/claude-plugins-official/issues/1647).
- A persistent typing indicator: [#932](https://github.com/anthropics/claude-plugins-official/issues/932).
- Voice notes with Whisper transcription: [#989](https://github.com/anthropics/claude-plugins-official/issues/989).
- Inline keyboards: [#1872](https://github.com/anthropics/claude-plugins-official/issues/1872).

Prediction: Reply context and the typing indicator are small and high-demand, so they are the likeliest to land first, probably through the consolidated [PR #7048](https://github.com/anthropics/claude-plugins-official/pull/7048) if it is merged or split. That is a guess. The PR's title and summary only mention fixes for messages that never arrive. Voice and inline keyboards need more design work.

## 7. User Feedback Summary
- Telegram is the main channel for using Claude Code remotely, and users rely on it for long-running tasks. It drops messages, context and metadata (replies, reactions, rich content), and the typing indicator expires after about 5 seconds.
- Users are frustrated by the lack of response. Several issues are 6–9 months old, and [#3280](https://github.com/anthropics/claude-plugins-official/issues/3280) says so directly.
- Windows users hit hang and evaluation bugs ([#6963](https://github.com/anthropics/claude-plugins-official/issues/6963), [#7271](https://github.com/anthropics/claude-plugins-official/issues/7271)).
- Users are installing marketplace plugins in non-Claude agents such as Codex.

## 8. Backlog Watch
- [#929](https://github.com/anthropics/claude-plugins-official/issues/929): open since 2026-03-23, 9 👍, the most-supported request. It needs a maintainer decision.
- [#1872](https://github.com/anthropics/claude-plugins-official/issues/1872): open since 2026-05-15, with 8 comments.
- [#932](https://github.com/anthropics/claude-plugins-official/issues/932) and [#989](https://github.com/anthropics/claude-plugins-official/issues/989): open since March, 3 👍 each.
- [#6535](https://github.com/anthropics/claude-plugins-official/issues/6535): a security issue, open since 2026-10-12, with no linked fix.
- [#6963](https://github.com/anthropics/claude-plugins-official/issues/6963): the marketplace pin has been stale since 2026-10-31.
- [PR #7048](https://github.com/anthropics/claude-plugins-official/pull/7048): a draft opened 2026-11-09. It says it needs two things from a human and offers to split the fixes into separate PRs, so a maintainer should review it.
- [#3173](https://github.com/anthropics/claude-plugins-official/issues/3173): open since 2026-06-22 with no resolution.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Digest — 2026-12-03

## 1. Today's Overview
Activity today is submission-driven. 22 issues were updated (18 open, 4 closed), and no PRs or releases were recorded. Almost every item is a `resource-submission`. Most carry the `validation-passed` label, so the automated validation step is working. Nothing in the data shows maintainers merging or processing submissions in the last 24 hours. The repository looks healthy as a curation funnel, but the review step appears to be the bottleneck.

## 2. Releases
No new releases.

## 3. Project Progress
- No PRs were updated, merged or closed, so no features or fixes advanced.
- Four issues were closed today. Three were closed automatically with `validation-pending, auto-closed`: [#3822](https://github.com/hesreallyhim/awesome-claude-code/issues/3822) (a duplicate Dot Buddy submission), [#3817](https://github.com/hesreallyhim/awesome-claude-code/issues/3817) (slopless) and [#3809](https://github.com/hesreallyhim/awesome-claude-code/issues/3809) (Lode Integration Check, whose title was still the unedited template placeholder).
- [#3536](https://github.com/hesreallyhim/awesome-claude-code/issues/3536) (assay, Testing) was closed on 12-02 after being open since 11-07. The data doesn't say whether it was accepted.

## 4. Community Hot Topics
Engagement is minimal. Every issue has 0 👍 and at most 1 comment, and the single comment is most likely the validation bot's. No item stands out by discussion, so the useful signal is which categories the submissions fall into:
- **Observability & Monitoring (Session Monitors):** [#3828](https://github.com/hesreallyhim/awesome-claude-code/issues/3828) Dot Buddy (a macOS pixel pet showing session state) and [#3821](https://github.com/hesreallyhim/awesome-claude-code/issues/3821) Dashbar (a SwiftUI menu-bar app). Developers want ambient awareness of long-running sessions.
- **Security and guardrails:** [#3829](https://github.com/hesreallyhim/awesome-claude-code/issues/3829) AgentFuse (APFS copy-on-write snapshots), [#3811](https://github.com/hesreallyhim/awesome-claude-code/issues/3811) Foreman (a local gateway for several coding agents) and [#3827](https://github.com/hesreallyhim/awesome-claude-code/issues/3827) Vestige (command guardrails, audit log and memory). The need is safe autonomy: rollback and blocking destructive commands.
- **Memory & Context Persistence:** [#3818](https://github.com/hesreallyhim/awesome-claude-code/issues/3818) OKF Todo and [#3699](https://github.com/hesreallyhim/awesome-claude-code/issues/3699) MemoraX Work. Both address continuity across sessions.
- **Orchestration and linting:** [#3830](https://github.com/hesreallyhim/awesome-claude-code/issues/3830) claude-task (a dispatcher that sends each backlog task to a fresh worker agent), [#3815](https://github.com/hesreallyhim/awesome-claude-code/issues/3815) AI Guard and [#3812](https://github.com/hesreallyhim/awesome-claude-code/issues/3812) doc-lag.
- **Mods and clients:** [#3819](https://github.com/hesreallyhim/awesome-claude-code/issues/3819) Evidence, [#3816](https://github.com/hesreallyhim/awesome-claude-code/issues/3816) claude-code-cockpit and [#3814](https://github.com/hesreallyhim/awesome-claude-code/issues/3814) BrowserCode, which runs Claude Code client-side in the browser.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported. Process issues are minor:
- [#3822](https://github.com/hesreallyhim/awesome-claude-code/issues/3822) duplicates [#3828](https://github.com/hesreallyhim/awesome-claude-code/issues/3828). The same project was submitted twice, by different accounts.
- [#3809](https://github.com/hesreallyhim/awesome-claude-code/issues/3809) was submitted with the template placeholder title.
- [#3827](https://github.com/hesreallyhim/awesome-claude-code/issues/3827) and [#3824](https://github.com/hesreallyhim/awesome-claude-code/issues/3824) lack the `validation-passed` label. #3827 is free-form and not in the issue template. #3824 has the `[Resource]` title but no validation label yet.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests. The category mix shows what contributors expect from the list:
- Security and sandboxing, observability and memory are the busiest areas, with several submissions each.
- "Mods" and "Alternative Clients" are growing categories, which suggests the ecosystem is moving beyond plugins and skills.
- The free-form submission in #3827 suggests the template isn't always followed. Stricter intake enforcement or clearer guidance could follow.

## 7. User Feedback Summary
- The pain points behind the submissions are destructive commands, losing context between sessions, and not knowing what a session is doing.
- Tooling skews to macOS (Dot Buddy, Dashbar, AgentFuse, DingCode). Linux and Windows coverage is thinner, though OKF Todo (Windows) and DingCode (cross-platform) are exceptions.
- There is no direct feedback on the list itself today.

## 8. Backlog Watch
- [#3699](https://github.com/hesreallyhim/awesome-claude-code/issues/3699) MemoraX Work has been open since 2026-11-28 and passed validation. It was updated today with no comments, so it needs a maintainer decision.
- Roughly 15 `validation-passed` submissions from 12-02 and 12-03 are waiting for maintainer review, including [#3811](https://github.com/hesreallyhim/awesome-claude-code/issues/3811) through [#3830](https://github.com/hesreallyhim/awesome-claude-code/issues/3830). If review is manual and doesn't keep pace, the queue will grow.
- [#3827](https://github.com/hesreallyhim/awesome-claude-code/issues/3827) and [#3824](https://github.com/hesreallyhim/awesome-claude-code/issues/3824) need triage. One is non-template and the other has no validation result.

**Health assessment:** Intake is strong and automated validation works. Maintainer throughput is the one risk, because no PRs or merges appeared in this window.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills Digest, 2026-12-03

## 1. Today's Overview
Project activity is low-to-moderate and driven by contributors. In the last 24 hours there were 5 PRs updated, all open and all created on 2026-12-02. There were no issues, releases, or merged/closed PRs. The project works as a curated list, so this pattern fits. Contributors submit skills, and a maintainer then reviews and merges them. Zero merges today suggests the review queue is growing (see Backlog Watch). Every PR has 0 reactions, and the comment counts weren't reported in the data.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today, so no features or fixes advanced. All five submissions are still waiting for review.

## 4. Community Hot Topics
No item stands out. All five PRs have 0 👍, and comment counts are unavailable. The PRs cluster in a few categories, which shows where contributors are putting effort:

- **Marketing**: two submissions.
  - [#1555](https://github.com/VoltAgent/awesome-agent-skills/pull/1555) `trypostit/trypost` is the official TryPost skill. It lets assistants draft, schedule, and publish social posts and check their performance through a hosted MCP server.
  - [#1554](https://github.com/VoltAgent/awesome-agent-skills/pull/1554) `shyftai/crispy-linkedin` is a pack of 9 skills for LinkedIn. Two work offline and seven use a LinkedIn MCP. It is MIT-licensed and can be installed with `npx skills add`.
- **Development and Testing**: two submissions.
  - [#1553](https://github.com/VoltAgent/awesome-agent-skills/pull/1553) `mostafasudo/worktree-compose` gives each git worktree its own isolated Docker Compose stack. This helps with running parallel coding agents.
  - [#1552](https://github.com/VoltAgent/awesome-agent-skills/pull/1552) `testmu-ai/kane-testing-skills` adds five workflow skills to the existing TestMu AI section. They cover acceptance criteria, tests in the repo's own framework, results taken only from a runner, failure triage, and the testing section of a PR.
- **Context Engineering**: one submission.
  - [#1551](https://github.com/VoltAgent/awesome-agent-skills/pull/1551) `NB-Corp/gpt-with-taste`. Its description is 8 words, within the 10-word limit.

**Underlying needs:**
- Vendors want distribution for MCP-backed skills.
- Developers want ways to isolate parallel agents.
- Teams want testing discipline in agent workflows.

## 5. Bugs & Stability
No bugs, crashes, or regressions were reported today.

## 6. Feature Requests & Roadmap Signals
No issues or explicit feature requests were filed. Indirect signals from the PRs:

- **MCP-connected skills** are common (#1554, #1555). More MCP-backed entries are likely.
- **Agent-driven testing and QA** workflows are growing, as seen in #1552 and #1553.
- **Multi-harness packaging** through `npx skills add` and the `skills.sh` index is becoming a convention (#1551, #1554).

These are predictions based on submission patterns, not maintainer commitments.

## 7. User Feedback Summary
There is no direct feedback today. The PR descriptions show that contributors:

- follow the contribution rules, such as the description length limit and verified links and `SKILL.md` frontmatter,
- value install convenience and cross-tool compatibility,
- mention third-party listings as credibility, such as a ClawHub listing in #1555.

Satisfaction can't be measured because there are no comments or reactions.

## 8. Backlog Watch
All five PRs are about one day old, so none is overdue yet. They are all still open:

- [#1551](https://github.com/VoltAgent/awesome-agent-skills/pull/1551)
- [#1552](https://github.com/VoltAgent/awesome-agent-skills/pull/1552)
- [#1553](https://github.com/VoltAgent/awesome-agent-skills/pull/1553)
- [#1554](https://github.com/VoltAgent/awesome-agent-skills/pull/1554)
- [#1555](https://github.com/VoltAgent/awesome-agent-skills/pull/1555)

The PR numbers are above 1,500, so the project receives many submissions. The data doesn't show how many older PRs are still open. If merges stay at zero, a maintainer should do a batch review before the queue grows further.

**Health assessment:** The contribution inflow is healthy and the project has no known bugs. The main risk is slow merge throughput, which today's data can't confirm.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*