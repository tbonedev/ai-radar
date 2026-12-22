# AI CLI Tools Community Digest 2026-12-22

> Generated: 2026-12-22 14:45 UTC | Tools covered: 2

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

# AI CLI Tools: Cross-Tool Comparison, 2026-12-22

*Scope: Claude Code and OpenCode only. Conclusions about the wider ecosystem are indicative.*

## 1. Ecosystem Overview
Both tools shipped releases today, and both are dealing with the operational costs of running agents for longer: spend, quotas, stability and permissions. Releases point to more model choice and persistence (Claude Code adds Opus 5.6 and Sonnet 5.6; OpenCode extends its `Persistent` variant to more models). OpenCode is also investing in client surfaces, with a Rust terminal preview and desktop bundle work. In both communities, predictability is a prominent concern alongside new capability.

## 2. Activity Comparison

| Metric | Claude Code | OpenCode |
|---|---|---|
| Issues highlighted in digest | 10 (8 open, 2 closed) | 10 (all open) |
| PRs | 3 updated in 24h, all closed (merge status unknown) | 10 entries highlighted, covering 11+ PRs, mostly open |
| Releases | 2: v2.1.354, v2.1.355 | 3: v2.6.7, `cli-rs` preview.7 and preview.8 |
| Release focus | New models, then bug fixes | Persistence, Markdown export, Rust client |
| Most-commented issue shown | #60705, `/goal` behavior (374, closed) | #59387, free tier (504, open) |
| Most-upvoted issue shown | #18435, multiple accounts (👍1,252) | #59387 and #45278 (👍36 each) |

The digests give no total daily issue counts, so the issue rows reflect editorial selection, not volume. Comment and vote totals are cumulative.

## 3. Shared Feature Directions

| Need | Claude Code | OpenCode |
|---|---|---|
| **Cost and quota reliability** | Faster quota drain (#108272), larger tool results (#116934), missing usage ring (#116860) | Free-tier errors (#59387), declined payments (#45278) |
| **Usage and model visibility** | Per-model weekly limits in status line (#73770, closed) | Restore model cost and limit details (#59818) |
| **Security and permissions** | Built-in secrets management (#29910), local OTel journal (#97908, closed) | Credentials returned by API (#53465), "Allow once" hidden (#72109) |
| **Extensibility** | Hook validation (PR #42886), large hook output dropped (#84021, closed stale) | Plugin UI surfaces (#43132, #60976, both closed), text transforms (#53019) |
| **Desktop quality** | Copy-paste and notification regressions (#66192, #106491) | Memory leak (#72893), console flashing (#52266), stale previews (#52941) |
| **No silent behavior** | Hook output diverted without signal, unrequested actions | Unconfigured model used in new sessions (#66110) |

## 4. Differentiation Analysis

| Dimension | Claude Code | OpenCode |
|---|---|---|
| **Models** | Anthropic models, available across several providers | Multi-provider, including LiteLLM, Ollama and a free tier |
| **Community focus** | Model behavior, subscription limits, account management, team configuration | Provider routing, background service, desktop and web UX |
| **Likely users** (inferred) | Subscribers and teams that want an integrated vendor experience | Users who want provider choice, self-hosting or free access |
| **Technical direction** | Model upgrades plus reliability releases | Client/server architecture, native Rust client, Wasm splitting |
| **Characteristic risk** | Changes in cost or model behavior that users cannot control | Complexity across providers, platforms and long-running processes |

## 5. Community Momentum & Maturity
- **Claude Code shows the deeper accumulated demand.** Its vote counts are far higher (👍1,252 and 👍465 against a top of 👍36 among OpenCode's listed issues). Long-standing requests such as XDG support (#1455) remain open.
- **OpenCode shows more visible development today.** It has more highlighted PRs, two tracks of releases and fast follow-ups such as a revert (#75256) and parallel fixes (#75237/#75244).
- **Public PR counts are not a fair measure of Claude Code's velocity.** It shipped two releases with only three closed community PRs, so much of its development likely happens outside this repository.
- **Maturity gaps differ.** Claude Code's concern is trust in cost and behavior. OpenCode's is runtime stability: deadlocks (#70743), memory growth and MCP process multiplication (#37844).

## 6. Trend Signals
These are early signals from one day and two tools.

1. **Token efficiency is part of product quality.** A list price does not capture cost if tool results or context grow. *Track tokens per task, and test upgrades before rolling them out. The #116934 reporter says rolling back to 2.1.339 restored normal behavior.*
2. **Longer-running agents raise the stakes for control.** Persistence features arrive while users report unrequested actions. *Set explicit stop conditions, spend limits and verification steps.*
3. **Permission design is a security decision.** *Prefer narrow, one-time grants, and audit any endpoint that returns resolved configuration. If you run an OpenCode server, check #53465 and restrict access to it.*
4. **Silent fallbacks erode trust.** *Verify which model and provider each session actually uses, especially where data handling rules apply.*
5. **Background services need operational monitoring.** *For shared or always-on setups, watch memory and subprocess counts.*

**For decision-makers:** Claude Code fits teams that prioritize an integrated experience and can monitor subscription usage closely. OpenCode fits teams that need provider flexibility and can absorb more platform instability. In either case, pilot the new version on real workloads before standardizing on it.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills Community Highlights (data as of 2026-12-22)

**Data caveat:** PR comment counts came through as `undefined`, so the PR ranking follows the supplied "sorted by comments" order and can't be verified. No PR comment text was provided, so the discussion notes rely on PR summaries and related Issues. All PRs listed are open; draft status isn't given.

## 1. Top Skills Ranking

| # | Skill / PR | What it does | Highlights | Status |
|---|---|---|---|---|
| 1 | **mcp-builder** [#1742](https://github.com/anthropics/skills/pull/1742) | Adapts the connection script to `mcp>=2` and custom HTTP headers | Fixes breakage from a renamed SDK function ([#1668](https://github.com/anthropics/skills/issues/1668)) | Open |
| 2 | **skill-creator** [#1298](https://github.com/anthropics/skills/pull/1298) | Isolates trigger evals and handles Windows and runtime failures | Targets false misses and invalid scores, a recurring complaint in Issues | Open |
| 3 | **Notion spec-to-implementation + resume auditor** [#1245](https://github.com/anthropics/skills/pull/1245) | Turns specs into Notion tasks; the PR also adds a quantitative resume auditor | Bundles two unrelated skills | Open |
| 4 | **pyxel** [#525](https://github.com/anthropics/skills/pull/525) | Builds, debugs and playtests retro Python games | Open since March, updated 12-13 | Open |
| 5 | **webapp-testing** [#1980](https://github.com/anthropics/skills/pull/1980) | Removes `shell=True` from `with_server.py` | Addresses a command injection risk (CWE-78) | Open |
| 6 | **docx** [#1792](https://github.com/anthropics/skills/pull/1792) | Reports LibreOffice timeouts as errors and checks the output | Stops false success when revision marks may remain | Open |
| 7 | **proofcore-contract-auditor** [#1771](https://github.com/anthropics/skills/pull/1771) | Analyzes Solidity and Rust contracts and anchors audit proofs on TON | Writes to a public blockchain, so it merits careful review | Open |
| 8 | **document-typography** [#514](https://github.com/anthropics/skills/pull/514) | Fixes orphans, widows and numbering misalignment in generated documents | Broadly useful, but not updated since March | Open |

## 2. Community Demand Trends

- **Trust and security:** The most-commented Issue concerns community skills distributed under the `anthropic/` namespace ([#492](https://github.com/anthropics/skills/issues/492), 47 comments).
- **Team sharing:** Users want org-wide skill libraries or direct sharing links ([#228](https://github.com/anthropics/skills/issues/228), 17 comments, 8 👍).
- **Reliable skill authoring and evaluation:** Trigger evals reportedly return false or near-zero results ([#556](https://github.com/anthropics/skills/issues/556), [#1352](https://github.com/anthropics/skills/issues/1352), [#1383](https://github.com/anthropics/skills/issues/1383)).
- **Context efficiency:** Requests cover oversized injection ([#1487](https://github.com/anthropics/skills/issues/1487), about 156k tokens), duplicate installs ([#189](https://github.com/anthropics/skills/issues/189)) and compact agent memory ([#1329](https://github.com/anthropics/skills/issues/1329)).
- **Quality gates and governance:** Proposals include calibration, adversarial review and delivery verification ([#1385](https://github.com/anthropics/skills/issues/1385)). An agent-governance proposal is closed ([#412](https://github.com/anthropics/skills/issues/412)).
- **Cross-platform support:** Windows failures persist, for example in `xlsx` recalculation ([#1120](https://github.com/anthropics/skills/issues/1120)).

The top Issues shown give little direct evidence of demand for new test-generation or documentation skills.

## 3. High-Potential Pending Skills

These picks are based on recent updates and narrow scope, not comment activity. None has a confirmed merge timeline.

- [#2215](https://github.com/anthropics/skills/pull/2215) **slack-gif-creator:** converts array frames to RGB to prevent save crashes (updated 12-19).
- [#2214](https://github.com/anthropics/skills/pull/2214) **web-artifacts-builder:** pins `react-resizable-panels` to major version 3 (updated 12-19).
- [#2212](https://github.com/anthropics/skills/pull/2212) **pdf:** keeps fillable fields whose widgets are `/Kids` children (updated 12-19).
- [#2211](https://github.com/anthropics/skills/pull/2211) **mcp-builder:** reports incomplete evaluation runs instead of scoring them or crashing (updated 12-19).
- [#525](https://github.com/anthropics/skills/pull/525) **pyxel:** the most recently active new-skill submission in the top 20 (updated 12-13).
- [#1975](https://github.com/anthropics/skills/pull/1975) **pptx:** rejects invalid `--cols` values before rendering (updated 12-12).

## 4. Skills Ecosystem Insight

The community's most concentrated demand is for **Skills it can trust**: clear provenance, dependable triggering and evaluation, and scripts that fail loudly without wasting context.

---
*[#1143](https://github.com/anthropics/skills/issues/1143) (changing an account email, 22 👍) is excluded from the trends because it isn't about Skills.*

---

# Claude Code Community Digest: 2026-12-22

## Today's Highlights
v2.1.354 adds Claude Opus 5.6 and Sonnet 5.6, both with 1M context, and makes them the default Opus and Sonnet models on most plans and providers. v2.1.355 followed with bug fixes. In the issue tracker, cost and usage concerns stand out, including a reported context-growth regression in the VS Code extension.

## Releases
- **[v2.1.355](https://github.com/anthropics/claude-code/releases/tag/v2.1.355)**: Bug fixes and reliability improvements.
- **[v2.1.354](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)**:
  - Adds `claude-opus-5-6` at $4/$20 per Mtok.
  - Adds `claude-sonnet-5-6` at $2/$10 per Mtok.
  - Includes a further Opus-related change, but the source notes are cut off before describing it.

## Hot Issues

1. **[#116934: Larger tool results in the VS Code extension](https://github.com/anthropics/claude-code/issues/116934)** (open; 33 comments, 60 👍)
   The reporter says Bash results are 3–7× larger since 2.1.346 and context grows about 2.4× faster per call. Rolling back to 2.1.339 reportedly restores normal behavior. It has a repro and affects cost directly.

2. **[#108272: Max weekly quota draining faster](https://github.com/anthropics/claude-code/issues/108272)** (open; 14 comments, 6 👍)
   A Max subscriber reports 5–7× faster consumption for the same Opus 5.5 work, with 74% of the allowance used in under three days.

3. **[#18435: Multiple accounts in Claude Desktop](https://github.com/anthropics/claude-code/issues/18435)** (open; 284 comments, 1,252 👍)
   This request for easy profile switching has the most 👍 among the issues shown.

4. **[#1455: XDG Base Directory support](https://github.com/anthropics/claude-code/issues/1455)** (open; 75 comments, 465 👍)
   A long-running Linux request to stop writing config and cache data to `~/.claude.json` and `~/.claude`.

5. **[#65961: Verbose code comments](https://github.com/anthropics/claude-code/issues/65961)** (open; 42 comments, 263 👍)
   The report says Claude comments heavily by default and ignores instructions to stop. The vote count suggests many users share the frustration.

6. **[#101369: Projects upgrade replaced classic projects](https://github.com/anthropics/claude-code/issues/101369)** (open; 38 comments, 28 👍)
   The reporter says classic claude.ai projects were converted without consent or a way back, breaking a workflow built on separate private conversations.

7. **[#60705: Model behavior around `/goal`](https://github.com/anthropics/claude-code/issues/60705)** (closed; 374 comments)
   The most-commented issue shown. It reports unrequested actions justified by a Stop-hook directive, and failed searches treated as proof that something does not exist.

8. **[#84021: Large hook output not reaching context](https://github.com/anthropics/claude-code/issues/84021)** (closed, stale; 14 comments)
   The report says `additionalContext` over 10,000 characters is saved to a temp file instead of injected, with no signal to the hook. This matters to authors of memory plugins.

9. **[#116860: Usage ring missing on Windows desktop](https://github.com/anthropics/claude-code/issues/116860)** (open; 18 comments, 22 👍)
   The 5-hour and weekly limit indicator reportedly disappeared after a December 13 web update, with no app update involved.

10. **[#118718: Advisor deprecation details](https://github.com/anthropics/claude-code/issues/118718)** (open; 7 comments, 9 👍)
    Asks for the reason, turn-off date and any successor, noting that the docs still describe Advisor as current.

## Key PR Progress
Only three PRs were updated in the last 24 hours, all now closed. The data does not say whether any were merged.

- **[#42886: Hookify `test` and `doctor` commands](https://github.com/anthropics/claude-code/pull/42886)**: Proposes validating rule files and replaying rules against sample hook input before a live session.
- **[#41780: README and installation guidance](https://github.com/anthropics/claude-code/pull/41780)**: Fixes wording and replaces references to the deprecated global npm install path.
- **[#53949: HackerOne links](https://github.com/anthropics/claude-code/pull/53949)**: Updates the submission form and program page links in `SECURITY.md`.

## Feature Request Trends
- **Account and profile management:** switching between multiple accounts ([#18435](https://github.com/anthropics/claude-code/issues/18435)).
- **Usage visibility:** per-model weekly limits in the status line ([#73770](https://github.com/anthropics/claude-code/issues/73770), closed).
- **Configuration and organization:** XDG compliance ([#1455](https://github.com/anthropics/claude-code/issues/1455)), skill subdirectories ([#10238](https://github.com/anthropics/claude-code/issues/10238), closed) and committed team role bundles ([#97907](https://github.com/anthropics/claude-code/issues/97907), closed).
- **Security and auditability:** built-in secrets management ([#29910](https://github.com/anthropics/claude-code/issues/29910)) and a local OTel event journal ([#97908](https://github.com/anthropics/claude-code/issues/97908), closed).
- **Terminal customization:** arbitrary hex colors for `/color` ([#97652](https://github.com/anthropics/claude-code/issues/97652)).

## Developer Pain Points
- **Cost and quota predictability:** faster drain, faster context growth and a missing usage indicator ([#108272](https://github.com/anthropics/claude-code/issues/108272), [#116934](https://github.com/anthropics/claude-code/issues/116934), [#116860](https://github.com/anthropics/claude-code/issues/116860)).
- **Model behavior:** ignored instructions and unrequested actions ([#65961](https://github.com/anthropics/claude-code/issues/65961), [#60705](https://github.com/anthropics/claude-code/issues/60705), [#69044](https://github.com/anthropics/claude-code/issues/69044)).
- **Safeguard false positives:** users report blocks despite Cyber Verification Program (CVP) approval ([#84689](https://github.com/anthropics/claude-code/issues/84689), [#85222](https://github.com/anthropics/claude-code/issues/85222), both closed as stale).
- **Desktop and terminal regressions:** copy-paste failures and muted completion notifications ([#66192](https://github.com/anthropics/claude-code/issues/66192), [#106491](https://github.com/anthropics/claude-code/issues/106491)).
- **Silent or unexplained limits:** dropped hook output and stale memory in subagents ([#84021](https://github.com/anthropics/claude-code/issues/84021), [#88886](https://github.com/anthropics/claude-code/issues/88886), both closed as stale).

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-12-22

## Today's Highlights
OpenCode shipped **v2.6.7**, which extends the `Persistent` variant to more Responses API models and adds Markdown session export. Two new previews of **`opencode-native`**, a Rust terminal client, also appeared. Desktop work centers on WebAssembly bundle splitting and touch and queue fixes, while free-tier problems, stability bugs and permission UX lead the issue discussion.

## Releases
- **[v2.6.7](https://github.com/anomalyco/opencode/releases/tag/v2.6.7)**
  - The `Persistent` variant is now available on supporting Responses API models, keeping the agent on a task until it reaches a verified result ([#74258](https://github.com/anomalyco/opencode/pull/74258)).
  - Sessions can be exported as Markdown.
- **[cli-rs-v0.1.0-preview.8](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.8)** and **[preview.7](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.7)**
  - `opencode-native` is a Rust terminal client that looks and works like the existing TUI, uses the same server and bundles it in the download.
  - It is still a preview. The maintainers report running it on Linux x64; macOS, Windows and Linux arm64 builds are also provided.

## Hot Issues
1. **[#59387: Free tier issues, main thread](https://github.com/anomalyco/opencode/issues/59387)** (open, 504 comments, 👍36). This collects "Free usage exceeded" errors and daily limits that never reset. It is by far the most active issue listed.
2. **[#45278: Subscription payment suddenly declined](https://github.com/anomalyco/opencode/issues/45278)** (open, 62 comments, 👍36). The reporter's card had worked for about three months. The engagement suggests others are affected.
3. **[#52266: Windows console windows flash constantly](https://github.com/anomalyco/opencode/issues/52266)** (open, 35 comments, 👍19). Spawned processes such as `git.exe` lack `CREATE_NO_WINDOW`. This is a re-report of earlier issues.
4. **[#53465: API returns resolved provider credentials](https://github.com/anomalyco/opencode/issues/53465)** (open, 8 comments). Keys configured as `{env:...}` are reportedly returned in plain text by `/api/model`, `/api/config` and `/api/provider/{id}`. It has modest traffic but clear security implications.
5. **[#72109: "Allow once" hidden behind a dropdown](https://github.com/anomalyco/opencode/issues/72109)** (open, 17 comments, 👍20). Desktop makes "Always allow" the primary action, which steers users toward permanent grants.
6. **[#70743: `serve --service` deadlocks on Linux](https://github.com/anomalyco/opencode/issues/70743)** (open, 12 comments). All threads park within about two minutes of startup, followed by a restart and port-conflict loop.
7. **[#37844: Cached locations multiply MCP subprocesses](https://github.com/anomalyco/opencode/issues/37844)** (open, 14 comments). One service can keep a full MCP process set for every cached Location. The snapshot showed about ten repeated groups.
8. **[#72893: Desktop memory leak on Windows](https://github.com/anomalyco/opencode/issues/72893)** (open, 8 comments). Private memory in 2.6.4 grows about 3–5 MB/s with a session open, even when idle.
9. **[#66110: New sessions ignore the configured model](https://github.com/anomalyco/opencode/issues/66110)** (open, reproduced, 11 comments). Sessions sometimes fall back to `opencode/big-pickle`, so prompts can go to a provider the user did not choose.
10. **[#59293: Subagent continuation always fails](https://github.com/anomalyco/opencode/issues/59293)** (open, 17 comments). The tool receives `"ses"` instead of the session ID, so existing subagent conversations cannot be resumed.

## Key PR Progress
The source data has no PR comment counts, so these are picked for impact.

1. **[#75255: Accurate service status](https://github.com/anomalyco/opencode/pull/75255)** (open). Reports starting, unresponsive and failed states. It follows an incident where a live daemon was shown as `stopped`.
2. **[#75253: Bounded filesystem search](https://github.com/anomalyco/opencode/pull/75253)** (open). Adds a scan timeout and refresh cooldown to stop back-to-back `rg --files` runs on large non-VCS directories.
3. **[#75237](https://github.com/anomalyco/opencode/pull/75237) / [#75244](https://github.com/anomalyco/opencode/pull/75244): LiteLLM client certificates** (both open). Two PRs target [#75236](https://github.com/anomalyco/opencode/issues/75236), where TLS settings were ignored without an explicit `discovery` block.
4. **[#75224: Preserve queued prompt comments](https://github.com/anomalyco/opencode/pull/75224)** (open). Keeps quotes, notes, files and path attachments through edit, undo and restore.
5. **[#75249: Restore the Archive action](https://github.com/anomalyco/opencode/pull/75249)** (open, needs compliance). Brings Archive back alongside Hide, which replaced it in 2.6.4.
6. **[#75248](https://github.com/anomalyco/opencode/pull/75248): Touch scrolling in model lists** (closed). Addresses swipes that start on a model row or switch. A parallel PR, [#75246](https://github.com/anomalyco/opencode/pull/75246), is also closed.
7. **[#75231: Capture ACP `clientInfo`](https://github.com/anomalyco/opencode/pull/75231)** (open). Records the connecting client's name and version in session metadata.
8. **[#75250: Nix build fix on Darwin](https://github.com/anomalyco/opencode/pull/75250)** (open). Provides the `nmedit` tool that the Ghostty build needs.
9. **[#75256: Revert the split `mentions_search` filesystem logic](https://github.com/anomalyco/opencode/pull/75256)** (open). Reverts #75198, which duplicated directory listing and path normalization for Wasm.
10. **[#75252: Fold two Wasm chunks into their parents](https://github.com/anomalyco/opencode/pull/75252)** (open). Removes extra fetches and about 700 lines of loader boilerplate. It is one of several similar bundle optimizations.

## Feature Request Trends
- **Desktop and web layout:** resizable content width ([#53382](https://github.com/anomalyco/opencode/issues/53382)) and project-grouped sessions ([#55446](https://github.com/anomalyco/opencode/issues/55446), closed).
- **Plugin extensibility:** web and desktop UI surfaces ([#43132](https://github.com/anomalyco/opencode/issues/43132), [#60976](https://github.com/anomalyco/opencode/issues/60976), both closed) and assistant-text transforms ([#53019](https://github.com/anomalyco/opencode/issues/53019)).
- **Session and model visibility:** message timestamps ([#62857](https://github.com/anomalyco/opencode/issues/62857)) and the return of model cost and limit details ([#59818](https://github.com/anomalyco/opencode/issues/59818)).
- **Accessibility and platform conventions:** screen-reader mode ([#72305](https://github.com/anomalyco/opencode/issues/72305), closed) and Linux middle-click paste ([#43176](https://github.com/anomalyco/opencode/issues/43176), closed).

## Developer Pain Points
- **Free tier and billing:** quota errors, declined payments and free models failing when `shell` or `read` is denied ([#51241](https://github.com/anomalyco/opencode/issues/51241)).
- **Background service reliability:** deadlocks, MCP process growth, idle sessions jumping to the top after restarts ([#63920](https://github.com/anomalyco/opencode/issues/63920)) and blocked LAN access on macOS ([#58080](https://github.com/anomalyco/opencode/issues/58080)).
- **Desktop quality:** memory growth, stale file previews ([#52941](https://github.com/anomalyco/opencode/issues/52941)) and Windows console flashing.
- **Model and provider predictability:** unexpected default models, `ModelUnavailable` on resumed Ollama sessions ([#62711](https://github.com/anomalyco/opencode/issues/62711)) and context limits that vary by upstream route ([#50761](https://github.com/anomalyco/opencode/issues/50761)).
- **Permissions and secrets:** prompts that favor permanent approval and credentials exposed through the API.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*