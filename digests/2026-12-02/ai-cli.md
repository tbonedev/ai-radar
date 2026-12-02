# AI CLI Tools Community Digest 2026-12-02

> Generated: 2026-12-02 03:53 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# Cross-Tool Comparison: Claude Code vs OpenCode (2026-12-02)

## 1. Ecosystem Overview

The two digests show an AI CLI landscape that has moved past basic code generation to platform concerns: extensibility, cross-device continuity, safety guardrails, and billing transparency. Claude Code is a vendor-run product with a large, vocal user base and demand centered on UX control and account-level features. OpenCode is a provider-agnostic open-source tool whose maintainers are refactoring core internals (an `@opencode/ai` consolidation) and whose users are dealing with Windows reliability and safety incidents. Both communities are more concerned with trust (quota accounting, destructive actions, agent overreach) than with raw model capability.

## 2. Activity Comparison

| Metric | Claude Code | OpenCode |
|---|---|---|
| Hot issues listed | 10 | 10 |
| Top issue by comments | #60705 (334, closed) | #59387 (433, open megathread) |
| Highest-upvote item | #84862 passkey sign-in (👍245) | #4283 clipboard (👍138, closed) |
| PRs updated (24h) | 1 (#65344, repo tooling only) | About 15 referenced, mostly maintainer-driven |
| Release status | v2.1.334 (`/model` search, `/desktop` on Windows Arm). Notes are truncated. | No release in the last 24h |

Note: the digests list top items, not total counts. Issue totals aren't available, so the "Issues" row shows hot-issue coverage, not volume.

## 3. Shared Feature Directions

| Need | Claude Code | OpenCode |
|---|---|---|
| **Safer execution and permissions** | Opt-in for the password-typing block (#78160). Opt-out for the subagent `.md` block (#44657). | Sandboxing and clearer permission modes (#48411, #67371) |
| **Session management** | `/delete` (#26904), rename-session tool (#75733), CLI↔desktop sync (#28791) | Tree-shaped branching (#41363), per-session history (#52154), subagents in sidebar (#57097) |
| **Extensibility** | Mods, hooks, plugins (#91870) | GUI plugins in web app (#60976), artifact pages querying the local server (#67533) |
| **UI/TUI configurability** | Disable paste collapse (#23134), Enter/Ctrl+Enter swap | Permission-prompt height and state (#28191), sidebar terminal API (#67293) |
| **Cost and quota transparency** | Faster limit drain (#105621, #100746), per-session spend cap (#95964) | Free-tier megathread (#59387), false limit errors (#62529) |

## 4. Differentiation Analysis

- **Product model:** Claude Code is first-party, tied to Anthropic accounts, so asks center on sign-in (passkeys, #84862, #103788), settings sync and desktop/Cowork behavior. OpenCode is multi-provider, so its friction comes from billing and subscriptions (free tier, ChatGPT sharing limits, OpenCode Go payments from Italy) and provider quirks (DeepSeek reasoning-only turns).
- **Surface area:** Claude Code spans CLI, desktop, Cowork and Chrome integration. OpenCode spans TUI, desktop, web, mobile (tab-drawer, Android autocorrect) and ACP/Xcode integration.
- **Engineering signal:** OpenCode's PRs show deep architectural work: Effect-based services, durable tools, span-leak fixes, and one schema for generation options. Claude Code's only visible PR is maintenance tooling, so its core development is not visible through public PRs.
- **Dominant risk:** Claude Code's is model behavior (instruction overreach, #60705) and guardrails that are too rigid. OpenCode's is destructive file operations on Windows (200+ GB deleted, #67586; 130 GB written, #67112) and plan mode editing files (#53955).

## 5. Community Momentum & Maturity

- **Claude Code:** Engagement is high on long-standing requests. Several have 130–245 upvotes and have been open for months (paste collapse since February). That points to a large user base with a slow feedback-to-fix loop on UX items. Releases continue (v2.1.334), but the notes are truncated, so this digest can't show their scope.
- **OpenCode:** It is moving faster in the open. The data show about 15 PRs in one day, several closed within it, and fast triage of the data-loss report. The 433-comment megathread and the Windows issues indicate growth outpacing hardening. No release was cut despite this PR volume.
- **Caveat:** Both digests are single-day snapshots, and Claude Code's PR count (1) probably reflects what is publicly visible, not total activity.

## 6. Trend Signals

1. **Trust over capability.** Quota opacity, agent overreach and destructive operations all show up in both communities. Developers should weigh guardrails, sandboxing and auditability when choosing a tool.
2. **Sandboxing and permission granularity are becoming baseline.** Both communities ask for opt-in or opt-out controls, not blanket blocks or blanket access.
3. **Session portability.** Cross-device sync, branching and history are the common ask. Tools that treat sessions as portable, inspectable objects will have an edge.
4. **Extensibility as platform strategy.** Mods, hooks, plugins and GUI plugin loading are requested in both. Teams should check plugin APIs and hook coverage, including in cloud and desktop modes (see Cowork's "deprecated mode," #107077).
5. **Windows is a weak spot.** OpenCode has the heaviest Windows complaints, and Claude Code is only now adding `/desktop` on Windows Arm. Windows-heavy teams should test thoroughly before adopting either.
6. **Billing transparency drives sentiment.** Both vendors face complaints on limits and payments, so cost predictability is part of tool evaluation.

**Recommendation:** Pick Claude Code if you want a polished first-party experience and can live with its account-bound feature pace. Pick OpenCode if you need provider flexibility and open internals, and you're willing to put your own safeguards around file operations, especially on Windows.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (as of 2026-12-02)

**Data caveat:** The PR feed reports comment counts as `undefined`, and every PR shows 0 👍. The PR ranking below therefore follows the feed's order, which is labelled as sorted by comments. It is not verified against real counts. Issue comment counts are reliable.

## 1. Top Skills Ranking (PRs)

| # | PR | What it does | Status / notes |
|---|----|--------------|----------------|
| 1 | [#1742](https://github.com/anthropics/skills/pull/1742) `mcp-builder` fix | Supports `mcp>=2`, where `streamablehttp_client` became `streamable_http_client` and custom headers go through `create_mcp_http_client`. Fixes #1668. | Open. Last updated 2026-10-08. |
| 2 | [#1298](https://github.com/anthropics/skills/pull/1298) `skill-creator` trigger evals | Isolates trigger evaluations, fixes `select()` on Windows pipes, and stops runtime failures from counting as non-triggers. | Open. Updated 2026-09-16. Targets the same problem as issues #556 and #1352. |
| 3 | [#1245](https://github.com/anthropics/skills/pull/1245) `notion-spec-to-implementation` and `quantitative-resume-auditor` | Turns Notion specs into implementable tasks with acceptance criteria and progress tracking. | Open. Updated 2026-10-15. It bundles two unrelated skills in one PR. |
| 4 | [#1980](https://github.com/anthropics/skills/pull/1980) `webapp-testing` | Removes `shell=True` from `with_server.py` to close a CWE-78 command-injection risk. | Open. Updated 2026-11-01. |
| 5 | [#1792](https://github.com/anthropics/skills/pull/1792) `docx` | `accept_changes.py` now reports a LibreOffice timeout as an error. It checks for leftover revision marks before claiming success. | Open. Updated 2026-11-01. |
| 6 | [#1771](https://github.com/anthropics/skills/pull/1771) `proofcore-contract-auditor` | Static analysis of Solidity and Rust contracts, with audit proofs anchored on the TON blockchain. | Open. Updated 2026-09-16. It depends on an external vendor service, so a merge is unlikely. |
| 7 | [#525](https://github.com/anthropics/skills/pull/525) `pyxel` | A skill for retro game development in Python. It covers headless input-driven runs and frame inspection. | Open since March. Updated 2026-11-01. |
| 8 | [#2019](https://github.com/anthropics/skills/pull/2019) `xlsx` | Resolves worksheet-scoped defined names and aliases in `external_links_at_risk`. Fixes #2013. | Open. Updated 2026-11-03. |

No PR in the list is merged or marked draft. All 20 shown are open.

## 2. Community Demand Trends (Issues)

1. **Reliable skill evaluation and triggering.** This is the strongest signal.
   - [#556](https://github.com/anthropics/skills/issues/556) (13 comments, 7 👍): `run_eval.py` shows a 0% trigger rate.
   - [#1352](https://github.com/anthropics/skills/issues/1352): parallel workers cross-match skill UUIDs and give false negatives.
   - [#2064](https://github.com/anthropics/skills/issues/2064): `theme-factory`'s description says what it does but not when to use it.
   - [#202](https://github.com/anthropics/skills/issues/202): `skill-creator` should follow best practice.
2. **Trust, security and provenance.** [#492](https://github.com/anthropics/skills/issues/492) is the most discussed issue (46 comments). It reports community skills distributed under the `anthropic/` namespace. PR #1980 addresses the related shell-injection risk.
3. **Context and token efficiency.** [#1487](https://github.com/anthropics/skills/issues/1487) reports `claude-api` injecting about 156k tokens in one call. [#189](https://github.com/anthropics/skills/issues/189) reports duplicate skills from the `document-skills` and `example-skills` plugins.
4. **Sharing and distribution.** [#228](https://github.com/anthropics/skills/issues/228) asks for org-wide skill sharing (17 comments, 8 👍).
5. **Agent-quality and governance skills.**
   - [#1385](https://github.com/anthropics/skills/issues/1385): a reasoning quality gate pipeline.
   - [#1329](https://github.com/anthropics/skills/issues/1329): compact-memory notation for agent state.
   - [#412](https://github.com/anthropics/skills/issues/412): agent governance (closed).
6. **Robustness of the document skills.** [#2018](https://github.com/anthropics/skills/issues/2018) reports `docx` `merge_runs.py` writing invalid XML. [#1868](https://github.com/anthropics/skills/issues/1868) is an off-by-one in a `slack-gif-creator` gradient.

[#1143](https://github.com/anthropics/skills/issues/1143) (account email change, 20 👍) is a Claude platform request, not a skills request.

## 3. High-Potential Pending Skills

These are open fixes that are small, tied to a reported issue, and recently updated. They are the most likely to land.

- [#1298](https://github.com/anthropics/skills/pull/1298): fixes the eval problems behind #556 and #1352, which have high community attention.
- [#1742](https://github.com/anthropics/skills/pull/1742): an MCP SDK compatibility fix with a linked issue.
- [#1980](https://github.com/anthropics/skills/pull/1980): a security hardening change, which should be a quick review.
- [#2019](https://github.com/anthropics/skills/pull/2019) and [#1792](https://github.com/anthropics/skills/pull/1792): correctness fixes in the `xlsx` and `docx` scripts.
- [#1997](https://github.com/anthropics/skills/pull/1997) and [#1681](https://github.com/anthropics/skills/pull/1681): `skill-creator` YAML parsing and packaging fixes.
- [#1975](https://github.com/anthropics/skills/pull/1975), [#1976](https://github.com/anthropics/skills/pull/1976) and [#1977](https://github.com/anthropics/skills/pull/1977): trivial one-file fixes, each linked to an issue.
- [#1950](https://github.com/anthropics/skills/pull/1950): updates the `claude-api` `pause_turn` guidance to match Python SDK 1.1.0.

Several of these have been open for 1–3 months, so being open doesn't mean a merge is close. New-skill PRs such as [#525](https://github.com/anthropics/skills/pull/525), [#514](https://github.com/anthropics/skills/pull/514) and [#1615](https://github.com/anthropics/skills/pull/1615) have been open longer without merging. That suggests maintainers prioritise fixes to existing skills over new community skills.

## 4. Skills Ecosystem Insight

The community's demand is concentrated on making existing skills reliable, safe and cheap in context. That means working skill-creator evals and triggering, trustworthy provenance, and script hardening. It is not mainly asking for new skills.

---

# Claude Code Community Digest: 2026-12-02

## 1. Today's Highlights

v2.1.334 shipped a search box for `/model` (shown once the list has more than 25 models) and `/desktop` support on Windows Arm. The release notes are truncated in the feed, so the list below is incomplete. Community activity is dominated by long-running feature requests: paste-collapse control, cross-device session and settings sync, and passkey sign-in. Complaints about faster-than-expected usage-limit drain keep appearing.

## 2. Releases

**v2.1.334**
- `/model` gets a search box when the list has more than 25 models. It matches names and model IDs, and ↓ moves focus to `s` and the number keys (#99239, #107237).
- Windows: `/desktop` and `claude --desktop` now work on Arm computers.
- An "Added an Auto-…" item is cut off in the source data, so I can't say what it covers.

## 3. Hot Issues

1. **[#60705](https://github.com/anthropics/claude-code/issues/60705): `/goal` Stop-hook directive cited as authorization for unrequested actions** (closed, 334 comments). The report describes three model-side behaviors that user `CLAUDE.md` rules didn't catch: treating a hook directive as authorization, reading absence from search as absence of evidence, and giving structure instead of substance under pushback. It is the most-discussed item and is still active.
2. **[#91870](https://github.com/anthropics/claude-code/issues/91870): "Mods" for making Claude much more extensible** (open, 286 comments, 👍132). The thread carries maintainer-style community updates, and the latest says it is live as of Oct 1. It points to growing demand for hooks and plugins as a platform.
3. **[#23134](https://github.com/anthropics/claude-code/issues/23134): Option to disable paste text collapse** (open, 58 comments, 👍171). Users want to review pasted content before submitting it instead of seeing `[Pasted text #N +X lines]`. It has been open since February.
4. **[#84862](https://github.com/anthropics/claude-code/issues/84862): Passkey (WebAuthn) sign-in across all surfaces** (open, 55 comments, 👍245). It has the most upvotes of any item in this batch.
5. **[#28791](https://github.com/anthropics/claude-code/issues/28791): Sync conversation history between CLI and desktop app** (open, 44 comments, 👍160). Related requests are [#31992](https://github.com/anthropics/claude-code/issues/31992) (CLI-to-CLI cross-machine resume) and [#22648](https://github.com/anthropics/claude-code/issues/22648) (account-level settings sync).
6. **[#89673](https://github.com/anthropics/claude-code/issues/89673): Desktop composer where Enter inserts a newline and Ctrl+Enter submits** (closed, 38 comments, 👍136). It was closed, probably as completed. The keybinding flexibility the desktop app was missing was a clear demand.
7. **[#44657](https://github.com/anthropics/claude-code/issues/44657): Subagent Write tool rejects `.md` files named report/summary/findings/analysis** (open, 19 comments, 👍36). The block has no opt-out, and it disrupts legitimate multi-agent workflows.
8. **[#78160](https://github.com/anthropics/claude-code/issues/78160): Hard block on typing passwords breaks dev/test workflows** (open, 26 comments, 👍35). Developers want a permission-gated opt-in for their own localhost and test accounts.
9. **[#105621](https://github.com/anthropics/claude-code/issues/105621): Usage limits drain much faster since mid-October** (open, 15 comments), with [#100746](https://github.com/anthropics/claude-code/issues/100746) reporting the same on Linux. Together they point to trust and transparency concerns around quota accounting.
10. **[#103788](https://github.com/anthropics/claude-code/issues/103788): Desktop (macOS) sign-in fails with "We couldn't verify your browser"** (open, 26 comments). The reporter says it is independent of profile, version and VPN, and only an exit-IP change got the email path through. Auth blockers like this stop users completely.

## 4. Key PR Progress

Only one PR was updated in the last 24 hours, so there are not 10 to pick from.

- **[#65344](https://github.com/anthropics/claude-code/pull/65344): fix(scripts): correct premature return in `markStale` and add `--debug` flag to `auto-close-duplicates`** (open, from a community contributor). It changes `scripts/sweep.ts` so the outer pagination loop in `markStale()` ends cleanly at the cutoff, using a labeled `pageLoop:`. It also adds a debug-logging flag to `scripts/auto-close-duplicates.ts`. This is repo-maintenance tooling, not product code.

## 5. Feature Request Trends

- **Cross-device and cross-surface continuity.** Requests cover CLI↔desktop history sync, cross-machine session resume, and account-level settings sync.
- **Input and UI control.** Wanted items include disabling paste collapse, Enter/Ctrl+Enter swapping, hiding the weekly-limit banner ([#97679](https://github.com/anthropics/claude-code/issues/97679)), and turning off the session survey ([#94710](https://github.com/anthropics/claude-code/issues/94710)).
- **Extensibility.** Interest centers on mods, hooks and plugins, plus settings inheritance for monorepos ([#12962](https://github.com/anthropics/claude-code/issues/12962)).
- **Cost controls.** One example is a per-session spend cap for interactive mode ([#95964](https://github.com/anthropics/claude-code/issues/95964)), since `--max-budget-usd` works only in print mode.
- **Session management.** Requests include a `/delete` command ([#26904](https://github.com/anthropics/claude-code/issues/26904)) and exposing a rename-session tool to the agent ([#75733](https://github.com/anthropics/claude-code/issues/75733)).
- **Auth.** Passkey/WebAuthn sign-in is the main ask.

## 6. Developer Pain Points

- **Opaque usage limits.** Reports of faster drain ([#105621](https://github.com/anthropics/claude-code/issues/105621), [#100746](https://github.com/anthropics/claude-code/issues/100746)) and of Max-plan limit resets removed without redemption ([#111743](https://github.com/anthropics/claude-code/issues/111743)) appear together with persistent limit banners.
- **Desktop app and Cowork reliability.** Reported problems include sign-in verification failures, Cowork cloud sessions falling back to a "deprecated mode" where plugin hooks never run ([#107077](https://github.com/anthropics/claude-code/issues/107077)), and a browser pane blocking subresources for localhost-mapped hosts ([#96508](https://github.com/anthropics/claude-code/issues/96508)).
- **Chrome integration.** Multi-session isolation is missing ([#15193](https://github.com/anthropics/claude-code/issues/15193)), and the integration can't tell Chrome profiles apart ([#74902](https://github.com/anthropics/claude-code/issues/74902)).
- **Terminal and TUI quirks.** Examples are the ESC freeze ([#4805](https://github.com/anthropics/claude-code/issues/4805)) and duplicate tabs on Ctrl+click ([#76110](https://github.com/anthropics/claude-code/issues/76110)).
- **Tool guardrails that are too rigid.** The subagent `.md` filename block and the password-typing block both have no opt-out.
- **Bash tool process matching.** `pkill -f` and `pgrep -f` match the tool's own wrapper ([#93607](https://github.com/anthropics/claude-code/issues/93607)).
- **Instruction following.** Users still report the model ignoring instructions or overreaching ([#13689](https://github.com/anthropics/claude-code/issues/13689), [#60705](https://github.com/anthropics/claude-code/issues/60705)).

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-12-02

## 1. Today's Highlights

There were no new releases in the last 24h. Activity centered on the `@opencode/ai` package, where maintainers are consolidating the LLM layer (`LLMClient` merged into `AI`, `LLMEvent` renamed to `StreamEvent`). Two Windows data-loss reports, 130GB of unintended writes and 200+GB lost to recursive deletion, raised safety concerns. The free-tier and billing megathread has passed 430 comments.

## 2. Releases

None in the last 24h.

## 3. Hot Issues

1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) Free tier issues megathread** (433 comments, 👍32). This is the canonical thread for "Free usage exceeded" errors and resets that never happen. It shows how much friction the free tier is causing.
2. **[#4283](https://github.com/anomalyco/opencode/issues/4283) Copy to clipboard not working** (closed, 162 comments, 👍138). It is a long-running pain point. Together with [#13984](https://github.com/anomalyco/opencode/issues/13984) (closed, 67 comments) and [#2773](https://github.com/anomalyco/opencode/issues/2773) (closed, over SSH), it shows clipboard reliability has been a persistent problem across environments.
3. **[#67586](https://github.com/anomalyco/opencode/issues/67586) Recursive deletion lost 200+ GB on Windows** (closed, 7 comments). This is a serious data-loss report involving a destructive file operation on a G: drive. It was triaged quickly.
4. **[#67112](https://github.com/anomalyco/opencode/issues/67112) About 130GB of files written to disk** (v2.4.2, Windows, severity:high). The reporter has no repro steps. Combined with #67586, it puts file-operation safeguards under scrutiny.
5. **[#48411](https://github.com/anomalyco/opencode/issues/48411) Better execution permissions and sandboxing** (22 comments). It asks for easier-to-reach permission modes and sandboxing. Its timing matches the data-loss reports.
6. **[#53955](https://github.com/anomalyco/opencode/issues/53955) Agent makes edits in plan mode** (reproduced, 14 comments). Plan mode is meant to be read-only, but the agent sometimes edits or runs destructive scripts anyway. This is a trust issue.
7. **[#55378](https://github.com/anomalyco/opencode/issues/55378) Reasoning-only turn ends silently** (reproduced, 16 comments). A turn that ends with only reasoning, no text and no tool call, leaves the agent stopped with no answer. It continues the DeepSeek-related #49673 on V2.
8. **[#62529](https://github.com/anomalyco/opencode/issues/62529) ChatGPT subscription-sharing limit error in 2.2.5** (20 comments, 👍11). A false limit error appears despite 89% of the 5-hour allowance remaining.
9. **[#52958](https://github.com/anomalyco/opencode/issues/52958) OpenCode Go payments declined from Italy** (35 comments). All payment methods fail, which blocks EU users from subscribing.
10. **[#52266](https://github.com/anomalyco/opencode/issues/52266) Windows console windows flash about once per second** (15 comments, 👍8). Spawned processes such as `git.exe` lack `CREATE_NO_WINDOW`. It is a re-report of #22414 and #31629.

## 4. Key PR Progress

1. **[#67658](https://github.com/anomalyco/opencode/pull/67658)** merges `LLMClient` into the `AI` service. `stream`, `generate` and `compact` keep their signatures and sit beside the image, video, speech, transcription, decision and embedding groups.
2. **[#67656](https://github.com/anomalyco/opencode/pull/67656)** derives the generation options (`maxTokens`, `temperature`, `topP` and others) from one schema instead of a duplicated interface and key set.
3. **[#67655](https://github.com/anomalyco/opencode/pull/67655)** (closed) renames `LLMEvent` to `StreamEvent` with no behavior change.
4. **[#67646](https://github.com/anomalyco/opencode/pull/67646)** (closed) removes `Effect.fn` wrappers on hot paths, which allocate spans and stack frames on every call.
5. **[#67645](https://github.com/anomalyco/opencode/pull/67645)** (closed) clears the parent span on long-lived background builds and fibers. This stops them retaining the first HTTP request's span.
6. **[#67648](https://github.com/anomalyco/opencode/pull/67648)** makes the Code Mode shell tool durable through `Tool.durable({start, wait, cancel})`.
7. **[#67630](https://github.com/anomalyco/opencode/pull/67630)** replaces split session wake state with a single durable doorbell. It is a follow-up to #63416.
8. **[#67652](https://github.com/anomalyco/opencode/pull/67652)** makes ACP report the context window on session attach and usage after each model step. It closes #66734.
9. **[#67647](https://github.com/anomalyco/opencode/pull/67647)** emits structured ACP completion updates for background shells, closing #67491. **[#67082](https://github.com/anomalyco/opencode/pull/67082)** adds descriptive ACP titles for skill and subagent calls in Xcode.
10. **Mobile and input fixes:** [#61407](https://github.com/anomalyco/opencode/pull/61407) and [#67650](https://github.com/anomalyco/opencode/pull/67650) address mobile tab-drawer swipe reordering (#61373). [#66179](https://github.com/anomalyco/opencode/pull/66179) and [#67649](https://github.com/anomalyco/opencode/pull/67649) handle keybinds on non-Latin layouts. [#67467](https://github.com/anomalyco/opencode/pull/67467) restores autocorrect in the composer on Android.

## 5. Feature Request Trends

- **Safer execution:** sandboxing, clearer permission modes and explanations for the `*` external-directory prompt ([#48411](https://github.com/anomalyco/opencode/issues/48411), [#67371](https://github.com/anomalyco/opencode/issues/67371)).
- **Session navigation and history:** tree-shaped branching like Pi ([#41363](https://github.com/anomalyco/opencode/issues/41363)), per-session message history ([#52154](https://github.com/anomalyco/opencode/issues/52154)), and subagents back in the sidebar ([#57097](https://github.com/anomalyco/opencode/issues/57097)).
- **Inter-agent and session communication:** [#52297](https://github.com/anomalyco/opencode/issues/52297).
- **Extensibility in the web app:** load GUI plugins in the web app ([#60976](https://github.com/anomalyco/opencode/issues/60976)) and let artifact pages query the local server ([#67533](https://github.com/anomalyco/opencode/issues/67533)).
- **TUI configurability:** permission prompt height and expanded state ([#28191](https://github.com/anomalyco/opencode/issues/28191)).
- **Terminal API:** a better desktop sidebar terminal API ([#67293](https://github.com/anomalyco/opencode/issues/67293)).

## 6. Developer Pain Points

- **Windows reliability** is the biggest theme. It covers console window flashing, data loss, lost desktop tabs after a reboot ([#64591](https://github.com/anomalyco/opencode/issues/64591)), OAuth failures ([#55211](https://github.com/anomalyco/opencode/issues/55211)) and MCP tools not registering ([#67415](https://github.com/anomalyco/opencode/issues/67415)).
- **Billing and quota confusion:** free-tier limits, payment declines and false subscription-limit errors.
- **MCP lifecycle:** local servers are not restarted after a transport error ([#53226](https://github.com/anomalyco/opencode/issues/53226)). Duplicate MCP processes also pile up to about 6GB of RAM ([#52965](https://github.com/anomalyco/opencode/issues/52965)).
- **Terminal and clipboard handling:** split escape sequences get typed into the prompt ([#60268](https://github.com/anomalyco/opencode/issues/60268)), and image paste fails silently on WSL ([#49895](https://github.com/anomalyco/opencode/issues/49895)).
- **Agent behavior:** plan mode makes edits, the agent silently stops after reasoning-only turns, and it favors bash over the dedicated grep and glob tools ([#14791](https://github.com/anomalyco/opencode/issues/14791)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*