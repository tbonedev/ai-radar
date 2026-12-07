# MCP Ecosystem Digest 2026-12-08

> Issues: 4 | PRs: 0 | Projects covered: 7 | Generated: 2026-12-07 20:27 UTC

- [MCP Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Registry (official)](https://github.com/modelcontextprotocol/registry)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [Docker MCP Registry](https://github.com/docker/mcp-registry)
- [Claude Plugins (official)](https://github.com/anthropics/claude-plugins-official)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Agent Skills](https://github.com/VoltAgent/awesome-agent-skills)

---

## MCP Deep Dive

# MCP Servers Project Digest — 2026-12-08

## 1. Today's Overview
Activity in the last 24 hours was light: 4 issues were updated and all 4 are open. No PRs were updated and there were no releases. All four issues were created on 2026-12-07, so this is intake rather than resolution. Three are tagged `v2`, so the v2 line is getting attention. Without PR activity, no fixes are in flight, and the day's throughput is zero merged changes.

## 2. Releases
No new releases. The only version reference is in #5838, which reports running `mcp-server-fetch` 2026.12.5 (release v2.7.0).

## 3. Project Progress
No PRs were merged or closed, and no issues were closed. There was no code progress today. The one forward-looking item is a maintainer-authored issue, #5839, which proposes a security-model change.

## 4. Community Hot Topics
Engagement is minimal: every issue has 0 👍 and at most 1 comment.

- **[#5837](https://github.com/modelcontextprotocol/servers/issues/5837)** (1 comment, the most active): `filesystem` `edit_file` rewrites non-UTF-8 bytes as U+FFFD across the whole file, including untouched lines. The returned diff hides this. The underlying need is lossless handling of legacy-encoded files (Latin-1, Shift-JIS and similar), which agents commonly edit.
- **[#5839](https://github.com/modelcontextprotocol/servers/issues/5839)** (0 comments, filed by maintainer cliffhall): align `mcp-server-git`'s threat model with git's own, which treats repositories as trusted. The proposal removes hardening against hostile repositories. The underlying need is a clearer security boundary and less maintenance burden.
- **[#5838](https://github.com/modelcontextprotocol/servers/issues/5838)** and **[#5836](https://github.com/modelcontextprotocol/servers/issues/5836)** have no comments yet.

## 5. Bugs & Stability
Ranked by severity:

1. **[#5837](https://github.com/modelcontextprotocol/servers/issues/5837)**: `filesystem` `edit_file` silently corrupts data. It affects server 2.4.2 and v2/main (a399368). Every non-UTF-8 byte in the file is replaced, including on lines the user did not edit. The returned diff does not show the damage, so the corruption goes unnoticed. No fix PR exists.
2. **[#5838](https://github.com/modelcontextprotocol/servers/issues/5838)**: `fetch` does not stop the Readability.js subprocess or worker thread when a request is cancelled via `notifications/cancelled`. This is a resource leak that could accumulate under load. It was seen on 2026.12.5 (main e849e7c). No fix PR exists.
3. **[#5836](https://github.com/modelcontextprotocol/servers/issues/5836)**: `memory` `delete_entities` counts a repeated name twice, so it can report "Deleted 2 of 3" when only one entity was removed. This is cosmetic and low severity. It is a sibling of #5655, and the reporter points to the approach in #5711 for `delete_relations`, which suggests a ready pattern for the fix. No fix PR exists yet.

## 6. Feature Requests & Roadmap Signals
- **[#5839](https://github.com/modelcontextprotocol/servers/issues/5839)** is the only enhancement. It is maintainer-originated and labeled `v2`, which makes it the most likely to land. It would simplify the git server by removing defenses that git does not promise. It may bring a breaking change in behavior, so it deserves attention in release notes.
- #5836 can probably be fixed quickly, because #5711 provides precedent.

## 7. User Feedback Summary
- Users want edits that don't silently destroy data (#5837). Misleading output that hides damage is a trust problem.
- Operators who run the servers under cancellation-heavy clients want clean resource teardown (#5838).
- Contributors are polishing edge cases in the `memory` server (#5836). They cite earlier fixes as models, which indicates a healthy contribution culture.
- Reports come from several server types (filesystem, fetch, memory, git), and three target `v2`, so users are testing the v2 line.

## 8. Backlog Watch
The data covers only the last 24 hours, so I can't identify long-unanswered items. These are the ones to triage first:
- [#5837](https://github.com/modelcontextprotocol/servers/issues/5837): silent data corruption, so it should be a priority.
- [#5838](https://github.com/modelcontextprotocol/servers/issues/5838): a resource leak that still has no response.
- [#5839](https://github.com/modelcontextprotocol/servers/issues/5839): needs community and maintainer discussion before work starts.

**Health assessment:** Triage is active, with all issues labeled quickly. Fix throughput was zero today, and the data-integrity bug in #5837 is the most pressing risk.

---

## Cross-Ecosystem Comparison

# MCP Ecosystem Cross-Project Comparison — 2026-12-08

Scope note: the six digests cover MCP infrastructure and curation projects, not full agent runtimes. "Personal AI assistant" activity shows up only indirectly, through the tools these repos distribute. Comment counts are `undefined` for most PR-heavy repos, so I rank by volume and theme. I use the digests' stated 24h figures.

## 1. Ecosystem Overview
The MCP ecosystem is growing at the distribution layer, not the core. Three catalogs (Awesome MCP Servers, Docker MCP Registry, Awesome Agent Skills) take hundreds of submissions a day, while the reference implementations (Servers, Registry) saw only 4 issues and 4 items of activity. The Claude-focused repos (Plugins, Awesome Claude Code) show the same split: intake is high and curation is slow. Skills, plugins and MCP servers are converging as packaging formats, and security and cross-harness portability keep coming up. The main bottleneck is maintainer review capacity, not contributor supply.

## 2. Activity Comparison

| Project | Issues updated | PRs updated | Releases | Health (my score) |
|---|---|---|---|---|
| MCP Servers | 4 (all open) | 0 | None | 6/10: a data-corruption bug is unfixed and no PRs are open |
| MCP Registry | 3 | 1 (open) | None | 6/10: low volume, and issues sit unanswered |
| Awesome MCP Servers | 0 | 231 (216 open, 15 closed/merged) | None | 6/10: strong intake, heavy backlog |
| Docker MCP Registry | 0 | 50 (48 open, 2 closed) | None | 6/10: fast growth, zero visible merges |
| Claude Plugins (official) | 6 | 28 (20 open, 8 closed) | None | 7/10: active, but concentrated in one author and slow on external issues |
| Awesome Claude Code | 22 (20 open, 2 closed) | 0 | None | 6/10: the validation pipeline works, curation is unclear |
| Awesome Agent Skills | 0 | 15 (all open) | None | 6/10: healthy intake, no merges |

Health scores are my own judgment from the digests, not a metric the data provides. No project shipped a release in this window.

## 3. MCP Servers's Position

**Advantages**
- It is the reference implementation, so its fixes and security model set the baseline for the whole ecosystem. #5839 (a maintainer proposal to align `mcp-server-git` with git's trust model) shows that role.
- It is the only repo here that holds actual server code, covering filesystem, fetch, memory and git. The others catalog, register or wrap it.
- The v2 line is under active testing: three of the four issues carry the `v2` label.

**Technical differences**
- It is code-first. Registry handles metadata and namespaces, the Docker registry handles container and remote-server packaging, and the awesome lists handle discovery.
- Its issues concern correctness and resource handling: lossy non-UTF-8 edits (#5837), a leaked Readability subprocess on cancellation (#5838), and a double-counted delete (#5836). Peers' issues concern curation and policy.

**Community size**
- It is the smallest by volume (4 issues, 0 PRs) but the most important per item. Awesome MCP Servers (231 PRs) and Docker MCP Registry (50 PRs) are roughly 12 to 58 times busier by PR count. Low engagement (at most 1 comment, 0 👍) suggests a quiet day, not a small community. The digest has only 24h of data, so I can't compare long-term size.
- Risk: zero fix PRs against a silent-corruption bug (#5837) is the weakest point in the group.

## 4. Shared Technical Focus Areas

| Need | Projects | Specifics |
|---|---|---|
| Security and trust boundaries | Servers, Registry, Plugins, Awesome Claude Code, Awesome Agent Skills, Docker Registry | Git trust model (#5839); post-quantum ML-DSA keys (#1957); `security-guidance` hardening series; secret/PII guards (#3922, #3930); skill scanners (#1607); closed-source entries with no repository (#8132, #8396) |
| Remote and hosted servers | Docker Registry, Awesome MCP Servers, Registry, Awesome Agent Skills | OAuth 2.1 with DCR and PKCE (#8402); streamable HTTP (#22133); hosted MCP for second opinions (#1600) |
| Packaging breadth | Registry, Docker Registry, Awesome Agent Skills | RubyGems (PR #1859); remote entries with no image; skills shipped as plugins or MCP servers |
| Cross-harness portability | Awesome Claude Code, Awesome Agent Skills | SpaceApp with Codex, OpenCode and Gemini CLI; agy-harnessless; skills for Claude Code, Codex and Cursor |
| Lifecycle and resource handling | Servers, Registry | Cancellation cleanup (#5838); post-install and daemon hints (#1340) |
| Windows reliability | Plugins, Awesome Claude Code | `remember` hook hang (#6963); launcher and file-write bugs; Windows split-terminal tools |
| Observability and cost | Awesome Claude Code, Awesome MCP Servers | Session monitors; cost caps for coding agents (#22144) |

## 5. Differentiation Analysis

- **Servers.** Maintainers and server authors; reference code in TypeScript and Python.
- **Registry.** Publishers and clients; a metadata schema, namespaces tied to GitHub identity, and key-based auth.
- **Awesome MCP Servers.** Discoverability; a Markdown list with automated label checks (`has-glama`, `valid-name`).
- **Docker MCP Registry.** Teams that want vetted, runnable entries; container builds plus remote entries with `tools.json` left empty.
- **Claude Plugins (official).** Claude Code users; marketplace-pinned plugins, partner SHA bumps, hook-based security review.
- **Awesome Claude Code.** Claude Code power users; issue-form submissions with bot validation.
- **Awesome Agent Skills.** Cross-agent skill authors; PR-based list with vendor sections.

Gaps in the picture: the Registry's identity is bound to GitHub account names (#1958 shows an orphaned namespace after a rename), while Docker's entries rely on image or remote validation. Neither answers the provenance question for closed-source servers.

## 6. Community Momentum & Maturity

- **Tier 1, high-volume intake:** Awesome MCP Servers (231 PRs), Docker MCP Registry (50 PRs). Growth is rapid, but review lags.
- **Tier 2, steady and mixed:** Awesome Claude Code (22 issues), Claude Plugins (28 PRs, 6 issues). They are iterating fast, with bot-driven or single-author work.
- **Tier 3, moderate:** Awesome Agent Skills (15 PRs, no merges).
- **Tier 4, low-volume core:** MCP Servers and Registry. They are stabilizing, with v2 preparation on the Servers side. Registry has aging threads (#1340 open since June; PR #1859 since November).

Stability caveat: no repo shipped a release, so I can't call any of them rapidly iterating on release cadence alone. A one-day window can't separate a quiet day from a mature project.

## 7. Trend Signals

1. **Curation is the bottleneck.** 216 open PRs on Awesome MCP Servers, 48 on Docker's registry, and 19 validated submissions on Awesome Claude Code all wait for a human. Automated validation exists, but auto-merge doesn't.
2. **Remote-first MCP is becoming the default for vendors.** Docker's PRs are mostly hosted, OAuth-gated servers. Developers should plan for OAuth 2.1 and discovery metadata, not only stdio.
3. **Security moves from guidance to tooling.** Hooks, scanners, secret masking, git trust models and post-quantum keys all appear in one day.
4. **Real user environments are the demand.** Signed-in browsers, mail, calendars and desktops (#22133, #22136, #22138, #22139) matter more than demos.
5. **Silent failure is a trust risk.** #5837 (hidden corruption), #6109 (dropped findings) and #5836 (miscounts) are about output that hides what happened.
6. **Portability beats lock-in.** Skills and plugins increasingly target several harnesses, so avoid Claude-only assumptions.
7. **Marketplace pins go stale.** Fixes ship upstream but pins lag (#6963), so decision-makers should plan for pin-update ownership.

**Implication for agent developers:** build against the reference servers, expect to need provenance checks for third-party entries, and treat remote transport, auth and cancellation handling as first-class concerns.

---

## Peer Project Reports

<details>
<summary><strong>MCP Registry (official)</strong> — <a href="https://github.com/modelcontextprotocol/registry">modelcontextprotocol/registry</a></summary>

# MCP Registry Digest — 2026-12-08

## 1. Today's Overview
Activity on modelcontextprotocol/registry is light: 3 issues and 1 PR were updated in the last 24h, with no new releases and no merged or closed items. Two of the three issues were opened in the last two days (#1957, #1958). Both are namespace and identity topics: key algorithms and orphaned namespaces. The other two items are older threads that were revived: issue #1340 (opened June) and PR #1859 (opened November). Overall activity is low-volume but steady, driven by community requests rather than maintainer merges.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today.

One open PR was updated:
- [PR #1859](https://github.com/modelcontextprotocol/registry/pull/1859) adds RubyGems (rubygems.org) as a package registry type (`registryType: "rubygems"`). It follows `docs/contributing/add-package-registry.md` and mirrors existing registry types. The motivation is that Ruby MCP servers can currently only be registered through an OCI image or an MCPB download. It was opened 2026-11-14 and updated 2026-12-07, so it is still awaiting merge.

## 4. Community Hot Topics
Engagement is thin, with no item over 2 comments and no 👍 reactions.
- [Issue #1340](https://github.com/modelcontextprotocol/registry/issues/1340), with 2 comments, is the most discussed item. It asks for post-install lifecycle hints for servers that double as system services. The example is `mind-map`, which runs either as a stdio subprocess or as a persistent HTTP daemon (`mind-map serve`) with a web UI. The underlying need is a way for server metadata to describe a long-running service mode, such as install, start, and enable-on-boot steps. Today the metadata only models the spawn-per-session case.
- [PR #1859](https://github.com/modelcontextprotocol/registry/pull/1859) shows demand for ecosystem breadth, meaning more native package ecosystems.
- [Issue #1957](https://github.com/modelcontextprotocol/registry/issues/1957) has no comments yet but is notable. It was prompted by the NSA/CISA post-quantum cryptography advisory of 2 December, and asks for ML-DSA keys in DNS/HTTP auth, which currently accept `ed...` keys per the summary.

## 5. Bugs & Stability
No crashes or regressions were reported. One operational problem:
- [Issue #1958](https://github.com/modelcontextprotocol/registry/issues/1958) (medium-low severity) concerns an orphaned namespace. The GitHub account `3356153957` was renamed to `JACOO-17` on 2026-12-06. This left `io.github.3356153957/missionplanner-mcp` unreachable and impossible for the owner to manage. The publisher has already republished under the new namespace and requests deletion of all versions of the old entry. This points to a recurring gap, since GitHub-based namespaces break on account rename. There is no fix PR, and resolution needs a maintainer action.

## 6. Feature Requests & Roadmap Signals
- **Post-install lifecycle hints** ([#1340](https://github.com/modelcontextprotocol/registry/issues/1340)) are a schema extension. It has been open about six months with limited discussion, so a near-term release is unlikely.
- **RubyGems support** ([PR #1859](https://github.com/modelcontextprotocol/registry/pull/1859)) is the most likely to ship next. It is a ready PR that follows a documented contribution path.
- **ML-DSA post-quantum keys** ([#1957](https://github.com/modelcontextprotocol/registry/issues/1957)) is newer and will probably need design discussion first. It is a plausible medium-term item given the security advisory, but it is not expected in the next version.
- **Namespace rename and orphan handling**, implied by [#1958](https://github.com/modelcontextprotocol/registry/issues/1958), is not an explicit request. It may warrant a self-service deletion or migration process.

## 7. User Feedback Summary
- Publishers want the registry to fit their packaging and runtime reality, including Ruby gems and dual-mode stdio/daemon servers.
- Security-conscious users are forward-looking and want cryptographic agility for auth keys.
- Publishers have no self-service way to retire or migrate a namespace after a GitHub account rename, so they must ask maintainers.
- No satisfaction or dissatisfaction signals appear in the data, such as reactions.

## 8. Backlog Watch
- [Issue #1340](https://github.com/modelcontextprotocol/registry/issues/1340) has been open since 2026-06-06 (about 6 months) with no clear maintainer decision. It needs a design call on whether lifecycle hints belong in the schema.
- [PR #1859](https://github.com/modelcontextprotocol/registry/pull/1859) has been open since 2026-11-14 (about 3.5 weeks) and needs review. Its comment count is unavailable in the data.
- [Issue #1958](https://github.com/modelcontextprotocol/registry/issues/1958) and [#1957](https://github.com/modelcontextprotocol/registry/issues/1957) are new, with 0 comments each. #1958 is the easier one to act on quickly, since it is a simple deletion request.

</details>

<details>
<summary><strong>Awesome MCP Servers</strong> — <a href="https://github.com/punkpeye/awesome-mcp-servers">punkpeye/awesome-mcp-servers</a></summary>

# Awesome MCP Servers Digest, 2026-12-08

## 1. Today's Overview
The repository is very active but is only receiving submissions. In the last 24 hours there were 231 PR updates (216 open, 15 merged or closed). There were no issue updates and no new releases. Nearly all traffic is community PRs adding servers to the list. The visible PRs carry the `has-emoji`, `valid-name` and `has-glama` labels, which suggests the contribution checks are automated. The 216 still-open PRs against 15 closed ones show that review and merge are the bottleneck, not submission volume.

## 2. Releases
No new releases.

## 3. Project Progress
Only 15 of the 231 updated PRs were merged or closed, and the data lists just two of them:
- [#22049](https://github.com/punkpeye/awesome-mcp-servers/pull/22049) (CLOSED): godot-dev-mcp, a Godot 4 runtime bridge for the Gaming section. It offers screenshots, GDScript eval, physics queries and input injection. The data doesn't say why it was closed.
- [#19979](https://github.com/punkpeye/awesome-mcp-servers/pull/19979) (CLOSED): johnsusek/SafariPilotMCP, a Safari automation server. It was resubmitted the same day as [#22136](https://github.com/punkpeye/awesome-mcp-servers/pull/22136), probably after a formatting or compliance fix.

I can't tell from the data whether any of the other 13 were merged. The data gives no merge counts.

## 4. Community Hot Topics
The comment counts are all reported as `undefined`, and every PR shows 0 👍. The data can't rank PRs by discussion, so there are no real hot threads. The list shows these themes by volume of new submissions:
- **Developer and coding tooling:** [#22144](https://github.com/punkpeye/awesome-mcp-servers/pull/22144) (lake-meter, cost estimates and caps for coding agents) and [#22132](https://github.com/punkpeye/awesome-mcp-servers/pull/22132) (courtroom, a fact-checking harness for coding agents).
- **Marketing and SEO:** [#22135](https://github.com/punkpeye/awesome-mcp-servers/pull/22135), [#22134](https://github.com/punkpeye/awesome-mcp-servers/pull/22134) and [#22130](https://github.com/punkpeye/awesome-mcp-servers/pull/22130). Two of these come from the same author, pjrpjr.
- **Communication and personal data:** [#22139](https://github.com/punkpeye/awesome-mcp-servers/pull/22139) (IMAP) and [#22138](https://github.com/punkpeye/awesome-mcp-servers/pull/22138) (CalDAV), both from langmail.
- **Security, finance and monitoring:** [#22137](https://github.com/punkpeye/awesome-mcp-servers/pull/22137) (OpenBao), [#22142](https://github.com/punkpeye/awesome-mcp-servers/pull/22142) (Blockscout, official) and [#22140](https://github.com/punkpeye/awesome-mcp-servers/pull/22140) (sitepulse).
- **OS and browser automation:** [#22133](https://github.com/punkpeye/awesome-mcp-servers/pull/22133) (a Windows PC exposed over streamable HTTP) and [#22136](https://github.com/punkpeye/awesome-mcp-servers/pull/22136) (Safari).

These point to demand for agents that can use real user environments, such as signed-in browsers, mailboxes, calendars and desktops. Cost control and verification for coding agents also stands out.

## 5. Bugs & Stability
No issues were reported. Nothing in the PR data points to bugs or regressions in the list itself. The only stability signal is [#16833](https://github.com/punkpeye/awesome-mcp-servers/pull/16833), which carries a `merge-conflict` label.

## 6. Feature Requests & Roadmap Signals
There are no feature-request issues. Indirect signals about what the list's content will be:
- Remote and HTTP-transport servers are appearing next to the dominant stdio ones, as in #22133.
- Entries are becoming more specialized, for example embroidery files ([#22131](https://github.com/punkpeye/awesome-mcp-servers/pull/22131)), video players ([#22129](https://github.com/punkpeye/awesome-mcp-servers/pull/22129)) and game engines.
- The categories most likely to keep growing are Marketing, Communication, Security and Developer Tools.

## 7. User Feedback Summary
The data has no user comments or reactions, so there is no direct feedback. Contributors are following the contribution rules: alphabetical placement, a Glama listing, and a backlink or score badge in their own README. That shows the rules are understood. It also shows how much effort the Glama requirement adds. One PR, [#22135](https://github.com/punkpeye/awesome-mcp-servers/pull/22135), lacks the standard labels, so it may fail the automated checks.

## 8. Backlog Watch
- [#15356](https://github.com/punkpeye/awesome-mcp-servers/pull/15356) (alex09x/kyb, Knowledge & Memory) was opened 2026-09-29 and is still open after more than 2 months.
- [#16833](https://github.com/punkpeye/awesome-mcp-servers/pull/16833) (Proofable, Identity) was opened 2026-10-18 and has a merge conflict. The author needs to rebase it.
- The wider backlog is 216 open PRs, so a bulk triage or an auto-merge for PRs that pass every check would help.

**Health assessment:** Contribution inflow is strong. The merge and closure rate is low compared with the number of open PRs. The project has no recorded issues, so the backlog is the main risk.

</details>

<details>
<summary><strong>Docker MCP Registry</strong> — <a href="https://github.com/docker/mcp-registry">docker/mcp-registry</a></summary>

# Docker MCP Registry Digest — 2026-12-08

## 1. Today's Overview
Activity is high but one-sided. All 50 PRs updated in the last 24h are submissions, and there were 0 issues and 0 releases. Of the 50, 48 are open and 2 are closed, and none were merged in the visible data. Nearly all of them are "Add X MCP server" PRs, and remote (hosted, streamable-http) servers dominate. The registry is growing quickly. The limiting factor looks like maintainer review throughput, not contributor interest.

## 2. Releases
No new releases.

## 3. Project Progress
No merges are visible today. Of the two closed PRs, only one appears in the top 20 shown:
- [#8406](https://github.com/docker/mcp-registry/pull/8406) *Add BuildPDFs remote MCP server* was closed the same day it was opened (2026-12-07). This was most likely withdrawn, resubmitted or rejected by automation. The data doesn't say which.

The registry itself advanced only through new submissions, not through completed reviews.

## 4. Community Hot Topics
Comment counts are reported as `undefined` for every item, so I can't rank by comments or reactions. All 👍 counts are 0. I ranked by theme and age instead.
- **Remote, hosted servers with OAuth or no auth.** Examples are [#8402 Butter](https://github.com/docker/mcp-registry/pull/8402) (OAuth 2.1 with DCR and PKCE), [#8401 Meal Plan Vault](https://github.com/docker/mcp-registry/pull/8401), [#8398 Kanonix](https://github.com/docker/mcp-registry/pull/8398), [#8396 Sndwich](https://github.com/docker/mcp-registry/pull/8396) and [#8410 Tokenomat](https://github.com/docker/mcp-registry/pull/8410). Vendors want catalog distribution without shipping a container. Because `tools.json` is `[]` and tools are discovered dynamically, these entries need a validation path that doesn't rely on built images.
- **Agent infrastructure and developer tooling.** Examples are [#8405 Mizan Brain Hub](https://github.com/docker/mcp-registry/pull/8405) (multi-agent memory hub), [#8395 Longyi Agent Directory](https://github.com/docker/mcp-registry/pull/8395) (A2A agent cards), [#8404 tf-predeploy-firewall](https://github.com/docker/mcp-registry/pull/8404) and [#8408 imap-mcp](https://github.com/docker/mcp-registry/pull/8408).
- **Vertical and regional data services.** Examples are [#8398 Kanonix](https://github.com/docker/mcp-registry/pull/8398) (Algerian law), [#8400 Estreat NDPA](https://github.com/docker/mcp-registry/pull/8400) (Nigerian data-protection law), [#8407 Zardix](https://github.com/docker/mcp-registry/pull/8407) (Pokémon TCG prices) and [#8399 GrooveSheet](https://github.com/docker/mcp-registry/pull/8399).

## 5. Bugs & Stability
No bugs, crashes or regressions were reported, because there are no issues. Two process risks are worth watching:
- [#8132 SproutsData](https://github.com/docker/mcp-registry/pull/8132) and [#8396 Sndwich](https://github.com/docker/mcp-registry/pull/8396) are closed-source SaaS with no public repository. Provenance and auditability are weaker for these than for source-built servers.
- [#7386 searchapi](https://github.com/docker/mcp-registry/pull/7386) discloses a vendor conflict of interest. This is good practice, but reviewers should factor it in.

## 6. Feature Requests & Roadmap Signals
No explicit feature requests were filed. The PR stream suggests these directions:
- **Remote-server support is becoming the default path.** Header-auth and OAuth remote entries such as [#7527 LumiCloud](https://github.com/docker/mcp-registry/pull/7527) follow existing patterns like `short-io` and `close`. Expect continued investment in remote validation and OAuth metadata checks (RFC 9728 and 7591 are cited).
- **Entries without a source repository.** Several submitters say there is none. Policy or template changes for this case are plausible.
- **Local server patterns.** [#5240 Clipwright](https://github.com/docker/mcp-registry/pull/5240) pins to a commit and uses a root Dockerfile. [#8404](https://github.com/docker/mcp-registry/pull/8404) uses a stdlib-only stdio server.

## 7. User Feedback Summary
There is no direct feedback, because there are no comments or issues. The submissions point to these needs:
- Vendors want a low-friction way to list hosted MCP servers, with no auth or standard OAuth.
- Agent and email/social workflow use cases (IMAP, social scheduling, PDF generation) are well represented.
- The undefined comment counts suggest submitters are getting little or no visible reviewer feedback, which may itself be a pain point.

## 8. Backlog Watch
These submissions have been open longest and need maintainer attention:
- [#5240 Clipwright MCP server](https://github.com/docker/mcp-registry/pull/5240) was created 2026-09-25, about 10 weeks ago. It is still open and was updated on 2026-12-07.
- [#7386 searchapi](https://github.com/docker/mcp-registry/pull/7386) was created 2026-11-19, about 3 weeks ago.
- [#7527 LumiCloud](https://github.com/docker/mcp-registry/pull/7527) was created 2026-11-22.
- [#8132 SproutsData](https://github.com/docker/mcp-registry/pull/8132) was created 2026-12-03.

Taken together, these suggest a growing queue, with 48 open PRs in the 24h window alone. Triage automation or a batch-review cadence would help. This digest covers only the top 20 of the 50 PRs, so older backlog items outside this sample may be missing.

</details>

<details>
<summary><strong>Claude Plugins (official)</strong> — <a href="https://github.com/anthropics/claude-plugins-official">anthropics/claude-plugins-official</a></summary>

# Claude Plugins (Official) Digest — 2026-12-08

## 1. Today's Overview
The repo was moderately active over the last 24h: 28 PRs updated (20 open, 8 closed/merged), 6 issues updated, and no new releases. Almost all human activity comes from one author, `mhegazy`, who is pushing a burst of `security-guidance` hardening PRs. The rest is routine automated SHA bumps for partner plugins. Issue quality is mixed: two substantive bug reports and one vague one, plus two empty or off-topic issues that look like spam.

## 2. Releases
None.

## 3. Project Progress
No PR is confirmed merged in the data. The 8 closed PRs fall into two groups:
- **Closed `security-guidance` PRs:** [#7325](https://github.com/anthropics/claude-plugins-official/pull/7325) (stricter sign-in selection), [#7328](https://github.com/anthropics/claude-plugins-official/pull/7328) (keep a turn's edits when git fails) and [#7324](https://github.com/anthropics/claude-plugins-official/pull/7324) (skip repositories with unusual settings). The data doesn't say whether they were merged or abandoned. They were opened and closed the same day, so they may have been merged, or superseded and consolidated.
- **Closed automated bumps:** [#7332](https://github.com/anthropics/claude-plugins-official/pull/7332) (aws-core), [#7331](https://github.com/anthropics/claude-plugins-official/pull/7331) (aws-startup-advisor), [#7266](https://github.com/anthropics/claude-plugins-official/pull/7266) (aws-startup-advisor) and [#6423](https://github.com/anthropics/claude-plugins-official/pull/6423) (aws-core, open since October). Older bumps are likely superseded by newer SHAs, such as `720ff5bd` shared by aws-core and aws-startup-advisor.
- **Closed issue:** [#6109](https://github.com/anthropics/claude-plugins-official/issues/6109), where `code-modernization`'s `harden-scan.js` silently dropped findings when a verifier or finder agent died. It is now closed.

## 4. Community Hot Topics
Comment counts are mostly unavailable for PRs, so ranking is by issue comments and activity.
- [#6963](https://github.com/anthropics/claude-plugins-official/issues/6963) (5 comments, 1 👍): the `remember` plugin is pinned to v0.43.1 and misses the v0.43.2 fix. On Windows, PostToolUse hangs until the 600 s timeout. The underlying need is that marketplace pins should track upstream fixes. The pin has been stale for over a month.
- [#7223](https://github.com/anthropics/claude-plugins-official/issues/7223) (1 comment): every PR scan in the claude-security v0.13.0 GitHub Action fails with HTTP 400 from the sandbox.
- [#7048](https://github.com/anthropics/claude-plugins-official/pull/7048): a draft with eleven Telegram channel fixes for messages that never arrive. The author offers to split it, which signals review friction on a large bundle.
- The `security-guidance` series, [#7319](https://github.com/anthropics/claude-plugins-official/pull/7319), [#7320](https://github.com/anthropics/claude-plugins-official/pull/7320), [#7321](https://github.com/anthropics/claude-plugins-official/pull/7321), [#7323](https://github.com/anthropics/claude-plugins-official/pull/7323), [#7333](https://github.com/anthropics/claude-plugins-official/pull/7333): hardening for encrypted files, amended commits, SHA-256 repositories and git maintenance side effects. #7333 adds a Claude Approvals policy.

## 5. Bugs & Stability
Ranked by severity:
1. **[#7223](https://github.com/anthropics/claude-plugins-official/issues/7223): claude-security Action fails on every PR.** Scans fail about 10 s in with a sandbox HTTP 400, which makes the Action unusable for that reporter. No fix PR is visible.
2. **[#6963](https://github.com/anthropics/claude-plugins-official/issues/6963): `remember` hangs on Windows for 600 s per PostToolUse.** The fix exists upstream, but the marketplace pin hasn't been bumped. No bump PR is visible in this window.
3. **[PR #7151](https://github.com/anthropics/claude-plugins-official/pull/7151) (open):** a non-numeric setting such as `MAX_DIFF_FILES=` raises `ValueError` and makes every hook exit 1. The fix is pending.
4. **Windows `security-guidance` fixes pending:** [#7142](https://github.com/anthropics/claude-plugins-official/pull/7142) (Python started twice per hook) and [#7308](https://github.com/anthropics/claude-plugins-official/pull/7308) (rows lost when reviews end at once). Both have been open for a while.
5. **Other fix PRs:** [#7300](https://github.com/anthropics/claude-plugins-official/pull/7300) (a working Agent SDK install deleted when a build is cut short) and [#7320](https://github.com/anthropics/claude-plugins-official/pull/7320) (an amended commit whose review failed is skipped at push).
6. **[#7329](https://github.com/anthropics/claude-plugins-official/issues/7329):** a vague report that a plugin doesn't handle errors gracefully. It names no plugin and gives no repro detail, so it isn't actionable yet.

## 6. Feature Requests & Roadmap Signals
There are no explicit user feature requests today. The roadmap signals come from maintainers' PRs:
- Broader `security-guidance` coverage: two more review checks ([#7303](https://github.com/anthropics/claude-plugins-official/pull/7303)), encrypted-file handling ([#7319](https://github.com/anthropics/claude-plugins-official/pull/7319)) and an approvals policy ([#7333](https://github.com/anthropics/claude-plugins-official/pull/7333)).
- Continued partner plugin SHA bumps, for example planetscale ([#7284](https://github.com/anthropics/claude-plugins-official/pull/7284)) and databricks ([#7330](https://github.com/anthropics/claude-plugins-official/pull/7330)).
- Telegram reliability fixes ([#7048](https://github.com/anthropics/claude-plugins-official/pull/7048)), likely to land in smaller pieces.

## 7. User Feedback Summary
- **Windows users** hit the most pain: the `remember` hang and the `security-guidance` launcher and file-write problems.
- **CI users** of the claude-security Action report a hard failure, with no workaround in the thread.
- **Stale marketplace pins** are a recurring theme: fixes ship upstream but users don't get them.
- **Error reporting** is a general complaint ([#7329](https://github.com/anthropics/claude-plugins-official/issues/7329)), though it lacks specifics.
- **Spam:** [#7317](https://github.com/anthropics/claude-plugins-official/issues/7317) and [#7316](https://github.com/anthropics/claude-plugins-official/issues/7316) have no content relevant to the project and should be closed and triaged.

## 8. Backlog Watch
- [#6963](https://github.com/anthropics/claude-plugins-official/issues/6963): open since 2026-10-31, with a known fix and a stale pin. It needs a one-line marketplace bump.
- [#7223](https://github.com/anthropics/claude-plugins-official/issues/7223): open since 2026-11-25 with a blocking CI failure and no maintainer response visible.
- [#7142](https://github.com/anthropics/claude-plugins-official/pull/7142) (opened 2026-11-16) and [#7151](https://github.com/anthropics/claude-plugins-official/pull/7151) (opened 2026-11-17): small `security-guidance` fixes still waiting on review.
- [#7048](https://github.com/anthropics/claude-plugins-official/pull/7048): a draft from 2026-11-09 that needs a decision on whether to split it.
- [#7284](https://github.com/anthropics/claude-plugins-official/pull/7284): an automated planetscale bump open since 2026-12-04.
- Spam issues [#7316](https://github.com/anthropics/claude-plugins-official/issues/7316) and [#7317](https://github.com/anthropics/claude-plugins-official/issues/7317) need closing.

**Project health:** Activity is healthy but concentrated in one contributor. Review throughput on non-bot PRs and triage of external issues look like the weak points.

</details>

<details>
<summary><strong>Awesome Claude Code</strong> — <a href="https://github.com/hesreallyhim/awesome-claude-code">hesreallyhim/awesome-claude-code</a></summary>

# Awesome Claude Code Digest: 2026-12-08

## 1. Today's Overview
Awesome Claude Code was active but narrow in the last 24 hours. 22 issues were updated (20 open, 2 closed) and no PRs or releases appeared. Nearly all the traffic is resource submissions: 19 of the 20 open issues carry both `resource-submission` and `validation-passed` labels. Each has one comment, probably from the validation bot. The repo is working as a curated-list intake pipeline, and this window shows no code, bug or discussion activity.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today. The only closures were two issues:
- [#3912](https://github.com/hesreallyhim/awesome-claude-code/issues/3912) `agent-upgrade` was auto-closed. It carries `validation-pending` and `auto-closed`, so it did not pass or finish validation. It restarts running Claude Code sessions onto a newly installed version.
- [#2572](https://github.com/hesreallyhim/awesome-claude-code/issues/2572) is an older "Recommendation: australian-accounting-skills" issue from 2026-08-19. It was closed on 2026-12-06. The same author resubmitted it as [#3910](https://github.com/hesreallyhim/awesome-claude-code/issues/3910) through the formal template, now with 107 skills, up from the nine in the original. That suggests the old free-form recommendation path has been replaced by the structured submission form.

## 4. Community Hot Topics
No issue has more than one comment or any 👍 reactions, so there are no hot threads. The submission categories show where interest is:

- **Security (4):** [#3926 Deoptfuscator](https://github.com/hesreallyhim/awesome-claude-code/issues/3926) (Android deobfuscation MCP), [#3922 Claude Code Security Kit](https://github.com/hesreallyhim/awesome-claude-code/issues/3922) (PreToolUse hooks and permission templates), [#3919 CybeDefend](https://github.com/hesreallyhim/awesome-claude-code/issues/3919) (repo security audit skill), [#3918 57blocks Security Plugin](https://github.com/hesreallyhim/awesome-claude-code/issues/3918). [#3930 Omna](https://github.com/hesreallyhim/awesome-claude-code/issues/3930) is a related secret and PII masking proxy filed under Providers/Runtime.
- **Agent Orchestration (5):** [#3928 Jason Harness](https://github.com/hesreallyhim/awesome-claude-code/issues/3928) (nine-role sales outreach harness), [#3924 Code Conductor](https://github.com/hesreallyhim/awesome-claude-code/issues/3924) (spec-first SDLC), [#3915 SpaceApp](https://github.com/hesreallyhim/awesome-claude-code/issues/3915) (self-hosted multi-agent web app), [#3914 SplitNest](https://github.com/hesreallyhim/awesome-claude-code/issues/3914) (Windows split-terminal sessions), and the closed #3912.
- **Observability (3):** [#3923 Cowait](https://github.com/hesreallyhim/awesome-claude-code/issues/3923), [#3920 Pax Connect](https://github.com/hesreallyhim/awesome-claude-code/issues/3920), [#3921 tashan](https://github.com/hesreallyhim/awesome-claude-code/issues/3921) (CLAUDE.md measurement).
- **Memory & Context (2):** [#3929 ClawCode](https://github.com/hesreallyhim/awesome-claude-code/issues/3929), [#3925 WikiDrive](https://github.com/hesreallyhim/awesome-claude-code/issues/3925).
- **Skills (4):** [#3927 Trakis SEO](https://github.com/hesreallyhim/awesome-claude-code/issues/3927), [#3913 DetectRadar](https://github.com/hesreallyhim/awesome-claude-code/issues/3913), [#3911 Lanes](https://github.com/hesreallyhim/awesome-claude-code/issues/3911), [#3910 Australian Accounting Skills](https://github.com/hesreallyhim/awesome-claude-code/issues/3910).
- **Other:** [#3917 claude-code-anywhere](https://github.com/hesreallyhim/awesome-claude-code/issues/3917) (Infrastructure & DevOps) and [#3916 agy-harnessless](https://github.com/hesreallyhim/awesome-claude-code/issues/3916) (cross-harness bridge).

Underlying needs: guardrails against secret and credential leaks, running and supervising several sessions at once, persistent memory, and cost and usage visibility. Several tools also support other harnesses (SpaceApp with Codex, OpenCode and Gemini CLI; agy-harnessless), so the ecosystem is becoming multi-agent rather than Claude-only.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported. The one process anomaly is #3912, auto-closed in `validation-pending` state. The data doesn't say why, so a maintainer or the submitter should check whether it was a validator problem or a real submission defect. There are no fix PRs.

## 6. Feature Requests & Roadmap Signals
There are no explicit feature requests. Two signals are visible from the data:
- The submission intake appears automated (validation labels, auto-close). Expect continued tuning of that workflow rather than changes to the list itself.
- Category growth: sub-categories such as "Agent Orchestration > SDLC", "Observability & Monitoring > Session Monitors" and "Usage & Cost" are being used. Security and orchestration are the busiest, so they are the likeliest places for list expansion or restructuring.

## 7. User Feedback Summary
Submitters are tool authors, not end users, so the feedback is indirect. The tools they build point to these pain points:
- Safety: leaking secrets, reading credentials, PII sent to model providers.
- Scale: managing parallel sessions, keeping sessions on the current version, splitting work by contract ([#3911](https://github.com/hesreallyhim/awesome-claude-code/issues/3911)).
- Context: persistence across sessions and CLAUDE.md quality and cost.
- Reach: running Claude Code around the clock or remotely ([#3917](https://github.com/hesreallyhim/awesome-claude-code/issues/3917)), and on macOS or Windows desktop apps.

## 8. Backlog Watch
- All 19 `validation-passed` submissions (#3910, #3911, #3913–#3930, excluding closed #3912) are awaiting maintainer action. None has more than one comment, so the maintainers need to merge or curate them. Submissions arrived at roughly 19 in two days, so the queue will grow if curation doesn't keep pace.
- The data has no PRs to show whether any of these are in progress. A maintainer should confirm that validation-passed submissions are converted into list entries.
- [#3912](https://github.com/hesreallyhim/awesome-claude-code/issues/3912) may deserve a look, since an auto-close could discard a valid resource.

**Project health:** high intake and a working automated validation pipeline. Curation throughput, not submission volume, is the main risk, because nothing was merged in this window.

</details>

<details>
<summary><strong>Awesome Agent Skills</strong> — <a href="https://github.com/VoltAgent/awesome-agent-skills">VoltAgent/awesome-agent-skills</a></summary>

# Awesome Agent Skills — Project Digest (2026-12-08)

## 1. Today's Overview
VoltAgent/awesome-agent-skills saw moderate, submission-driven activity in the last 24h: 15 PRs were updated and all 15 are open. There were no issues, no releases, and no merges or closes. Traffic is almost entirely "Add skill" PRs, so intake is healthy. The bottleneck is maintainer review throughput, because nothing was merged today. Most PRs have 0 comments and 0 reactions, so none has received feedback yet.

## 2. Releases
No new releases.

## 3. Project Progress
No PRs were merged or closed today, so no features or fixes advanced. All 15 PRs are waiting for review.

## 4. Community Hot Topics
No PR or issue has any visible comments or reactions (comment counts are undefined in the data, and 👍 is 0 across the board). Instead, the themes below show what contributors are submitting:

- **Security and quality tooling for agent skills**
  - [#1607 axionaut/skillshield](https://github.com/VoltAgent/awesome-agent-skills/pull/1607): a skill scanner with a web UI and a remote MCP server.
  - [#1604 57blocks/security-plugin](https://github.com/VoltAgent/awesome-agent-skills/pull/1604): security skills for Claude Code, Codex and Cursor. The author discloses they are an author of the plugin.
  - [#1603 khasky/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills/pull/1603): 50 skills covering code review, audits, testing and debugging.
- **Cross-agent portability and multi-model workflows**
  - [#1602 CLYEH/agy-harnessless](https://github.com/VoltAgent/awesome-agent-skills/pull/1602): 5 portable skills backed by a zero-dependency CLI.
  - [#1601 441777523/setup-gemini-hub](https://github.com/VoltAgent/awesome-agent-skills/pull/1601): sets up and scans CLI agents on Windows.
  - [#1600 The Big Council](https://github.com/VoltAgent/awesome-agent-skills/pull/1600): a hosted MCP server for blind multi-model second opinions.
  - [#1586 gpt6-prompt-dovahzul](https://github.com/VoltAgent/awesome-agent-skills/pull/1586): a Codex-dialect prompt skill that also targets Claude Code, Grok Build and Antigravity.
- **Vendor and official team skills**
  - [#1598 dailydotdev/daily](https://github.com/VoltAgent/awesome-agent-skills/pull/1598): official daily.dev skills. This is a team section request, and the repo has 20k+ stars.
  - [#1608 Teammates-AI/ai-teammates](https://github.com/VoltAgent/awesome-agent-skills/pull/1608): official Teammates.ai skills.
  - [#1597 Nimbleway/web-router](https://github.com/VoltAgent/awesome-agent-skills/pull/1597): web search and browsing.
  - [#1605 Hithink-Tech-Org/ThsFund-Skill](https://github.com/VoltAgent/awesome-agent-skills/pull/1605): China OTC mutual fund trading.
- **Niche, specialized domains**
  - [#1610 ghibli-stickman-story and one-take-ink-story](https://github.com/VoltAgent/awesome-agent-skills/pull/1610): AI video storytelling.
  - [#1609 JunLin615/optical-design](https://github.com/VoltAgent/awesome-agent-skills/pull/1609): optical engineering.
  - [#1599 FeraTerra/quant-execution-skill](https://github.com/VoltAgent/awesome-agent-skills/pull/1599): quantitative execution.
  - [#1606 LumioGames/LGUI](https://github.com/VoltAgent/awesome-agent-skills/pull/1606): Unity UI/UX, with 185★ and 22 forks.

Contributors want visibility for their skills. The mix of vendor-official and individual submissions shows the list is seen as a distribution channel.

## 5. Bugs & Stability
No bugs, crashes or regressions were reported today. There are no open issues.

## 6. Feature Requests & Roadmap Signals
No issues or explicit feature requests were filed. Indirect signals from the PRs:
- **Team or vendor sections.** #1598 asks for a dedicated section ("after Skills by Cypress"). More vendor-specific sections are likely.
- **Growing categories.** Development and Testing and Specialized Domains receive most submissions and may need subcategories. Examples include a security category (#1604, #1607), finance (#1599, #1605) and media (#1610).
- **Multi-agent compatibility.** Several PRs highlight support for Claude Code, Codex, Cursor and Gemini CLI. Compatibility metadata could become a useful attribute.

## 7. User Feedback Summary
There are no comments, so no direct feedback exists. From the PR descriptions:
- Contributors follow the guidelines: they state licenses (MIT or Apache-2.0), paths and disclosure of authorship (#1604).
- Skills are increasingly packaged as plugins or MCP servers alongside `SKILL.md`, not as standalone files.
- Quality signals are mentioned, such as stars (#1606, #1598) and public repositories.

## 8. Backlog Watch
- All 15 PRs lack maintainer response. The oldest in this batch is [#1586](https://github.com/VoltAgent/awesome-agent-skills/pull/1586), created 2026-12-06 and updated 2026-12-07.
- PR numbers #1597–#1610 are all fresh, so the age of the backlog is short. The data shows nothing about older, long-unanswered items, because only 24h of activity is included.
- Maintainers could batch-review the new submissions, since the PRs are uniform. They should look at two PRs first: [#1598](https://github.com/VoltAgent/awesome-agent-skills/pull/1598), which needs a structural decision on a team section, and [#1607](https://github.com/VoltAgent/awesome-agent-skills/pull/1607), because security scanners warrant extra vetting.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*