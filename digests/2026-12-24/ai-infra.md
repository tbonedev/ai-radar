# AI Infrastructure Digest 2026-12-24

> Generated: 2026-12-24 14:36 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Comparison: 2026-12-24

**Scope:** this covers only Dify (agent and workflow application platform) and LiteLLM (LLM gateway). No inference engine, local runtime or fine-tuning digest was provided, so conclusions don't extend to those layers.

## 1. Ecosystem Overview
Today's activity in both projects centers on correctness, security boundaries and operability rather than new models or speed. LiteLLM's most urgent item is an open PR reporting that team and org endpoints expose stored AWS credentials to members, team keys and org readers. Dify's visible work is a web console error-handling cleanup, with open agent-runtime issues around reasoning replay and MCP authentication. Both show failures that can mislead operators, such as load errors displayed as empty states (Dify) and silently dropped spend logs (LiteLLM).

## 2. Activity Comparison

| Project | Issues updated | PRs updated | Release status | Main focus |
|---|---|---|---|---|
| **Dify** | 35 (top 30 reviewed) | 212 (top 20 reviewed) | None in last 24h | Console error states, CI test selection, Agent V2 gaps |
| **LiteLLM** | Not reported | Not reported | [v1.108.35 LTS](https://github.com/BerriAI/litellm/releases/tag/v1.108.35) | Credential exposure, spend accounting, routing, guardrails |

The digests don't support ranking the two by activity volume. LiteLLM's release excerpt has no changelog, so don't assume v1.108.35 fixes any issue listed below.

## 3. Model Support Race
**There is no leader today:** neither digest shows newly landed model or architecture support.

| Item (all LiteLLM) | Status |
|---|---|
| Azure streaming image generation ([#61461](https://github.com/BerriAI/litellm/pull/61461)) | Open PR |
| Vertex AI publisher Responses API for partner models such as Meta Muse and GPT 6.x ([#51074](https://github.com/BerriAI/litellm/issues/51074)) | Requested |
| Bedrock token counting for Fable 5.1/5.2, Opus 5.6, Sonnet 5.6 ([#60296](https://github.com/BerriAI/litellm/issues/60296)) | Issue closed; verify in your version |
| Bedrock `service_tier="ultrafast"` for supported OpenAI models ([#60746](https://github.com/BerriAI/litellm/issues/60746)) | Issue closed; verify in your version |

Dify shows no model support items.

## 4. Performance Frontier
Neither digest shows work on **KV cache, batching, quantization, distributed serving or kernels**. The effort sits in the control plane and tooling:

| Area | Project | Detail | Status |
|---|---|---|---|
| Memory safety | LiteLLM | A 2 KB tool schema can push a worker past 3 GB; the fix rejects expansions over 10 MB ([#60335](https://github.com/BerriAI/litellm/pull/60335)) | Open |
| Request overhead | LiteLLM | Six extra Redis commands on signed-in requests without a virtual key ([#61462](https://github.com/BerriAI/litellm/pull/61462)) | Open |
| Event loop | LiteLLM | Reuse the built stream response in the Responses-to-Chat bridge ([#59646](https://github.com/BerriAI/litellm/pull/59646)) | Open, no benchmarks |
| Native code | LiteLLM | Cost rules moving into a Rust crate ([#61178](https://github.com/BerriAI/litellm/pull/61178)) | Exploratory |
| CI time | Dify | Run only affected API and web tests on PRs ([#49443](https://github.com/langgenius/dify/pull/49443), [#49453](https://github.com/langgenius/dify/pull/49453)) | Open |

## 5. Layer Positioning

| Layer | Covered today | Role | Characteristic risk in this data |
|---|---|---|---|
| Serving engine | No | Token generation on accelerators | Not assessed |
| Local runtime | No | Single-node model execution | Not assessed |
| Gateway | **LiteLLM** | Provider routing, auth, budgets, guardrails | Credential leakage, billing drift, false 429s, cooldown errors |
| Application / agent platform | **Dify** | Workflows, agents, RAG, tools | Reasoning history replay, MCP auth, timeouts, data parsing |
| Training / fine-tuning | No | Model adaptation | Not assessed |

The two are largely complementary. A stack using both would need to test tool calls and reasoning content end to end, since each project has an open issue affecting that path.

## 6. Trend Signals
- **Agent protocol fidelity is a weak point.** Dify replays reasoning as literal `<think>` text, which models imitate, leading to invented tool calls ([#44964](https://github.com/langgenius/dify/issues/44964)). LiteLLM keeps only the last fragment of streamed tool names and IDs ([#44392](https://github.com/BerriAI/litellm/issues/44392)).
- **MCP work has reached authentication and failure handling.** Examples are unresolved dynamic headers ([Dify #47224](https://github.com/langgenius/dify/issues/47224)), hangs after a failed POST writer ([Dify #47962](https://github.com/langgenius/dify/issues/47962)) and multiple service accounts ([LiteLLM #57921](https://github.com/BerriAI/litellm/pull/57921)).
- **Streaming complicates safety controls.** With LiteLLM's custom `apply_guardrail`, chunks can reach clients before the post-call check ([#56527](https://github.com/BerriAI/litellm/issues/56527)).
- **Cost data needs independent verification.** Database outages, disconnected streams and service tiers each appear in spend accounting reports.
- **Governance is becoming finer-grained.** LiteLLM has open proposals for per-tool blocking; Dify proposes hiding some Cloud permission UI while keeping backend enforcement. User-Agent blocking is not a hard security boundary because clients control the header.

### Recommended Actions
1. **Now:** audit who can read LiteLLM team and org endpoints. Consider rotating AWS credentials that may have been exposed. The fix ([#60832](https://github.com/BerriAI/litellm/pull/60832)) is still open and carries caveats marked severe.
2. **Before relying on guardrails:** test them with streaming enabled and review `streaming_buffer_until_moderated` (default `false`).
3. **Before moving to Dify Agent V2:** test per-request MCP authentication.
4. **For agent reliability:** set client-side deadlines and validate reassembled tool calls.
5. **For finance and operations:** reconcile gateway spend against provider invoices.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest: 2026-12-24

## Today's Highlights
No release shipped in the last 24h. Much of the visible activity is a web console cleanup by `lyzno1`, mainly replacing failed loads that look like empty states with explicit errors and retries. For agent builders, the more consequential open items are reasoning text being replayed as literal `<think>` tags ([#44964](https://github.com/langgenius/dify/issues/44964)) and dynamic MCP headers not resolving in Agent V2 ([#47224](https://github.com/langgenius/dify/issues/47224)).

## New Model & Hardware Support
No new models, architectures, backends or quantization formats appear in the items shown.

## Performance & Optimization
No runtime throughput, latency or memory work appears in the items shown. The performance work visible is in CI:

- **API tests** ([PR #49443](https://github.com/langgenius/dify/pull/49443), open): pull requests would run only affected tests, while the merge queue still runs the full suite.
- **Web test planning** ([PR #49453](https://github.com/langgenius/dify/pull/49453), open): selects affected tests from a cached module graph. The planning job takes about 60s when it walks the import graph, of which about 35–43s is `vp test list --changed`.

## Stability & Regressions
Ranked by likely impact, based on issue titles and truncated summaries. The list includes older issues updated in this window.

### Agent, workflow and data correctness
No linked fix PR appears in the top 20 PRs for any of these.

| Rank | Issue | Status | Impact |
|---|---|---|---|
| 1 | [#44964](https://github.com/langgenius/dify/issues/44964) (1.18.0) | Open | Agent App replays reasoning as `<think>` text; models imitate it and hallucinate tool calls |
| 2 | [#47224](https://github.com/langgenius/dify/issues/47224) (1.20.0) | Open | Dynamic MCP HTTP headers unresolved in Agent V2, though they work in the legacy Agent |
| 3 | [#49244](https://github.com/langgenius/dify/issues/49244) | Open | Human Input v2 parses `{{#.*#}}` inside interpolated values; worth checking where values come from users |
| 4 | [#49214](https://github.com/langgenius/dify/issues/49214) | Open | XLSX evaluation datasets use formula text instead of cell results |
| 5 | [#47962](https://github.com/langgenius/dify/issues/47962) | Open | MCP SSE requests keep waiting after the POST writer fails |
| 6 | [#45257](https://github.com/langgenius/dify/issues/45257) (1.18.0) | Open | Recursive text splitter collapses consecutive spaces |
| 7 | [#48902](https://github.com/langgenius/dify/issues/48902) | Open | Agent Python SDK overruns `timeout_seconds` until the next SSE heartbeat |
| 8 | [#49432](https://github.com/langgenius/dify/issues/49432) | Open | MP4 tool output cannot be replayed from run history after the preview URL expires |
| 9 | [#48953](https://github.com/langgenius/dify/issues/48953) | Open | In the `difyctl` skill, one rule causes the rule for having both MCP tools and `difyctl` to be skipped |

[#48401](https://github.com/langgenius/dify/issues/48401) (Agent v2 file output failing nodes over `dify-file-ref` validation mismatches) is closed, but the data does not show how it was resolved.

### Web console
| Issue | Problem | Related PR |
|---|---|---|
| [#49460](https://github.com/langgenius/dify/issues/49460) (open) | Members see install actions that workspace policy refuses | [#49461](https://github.com/langgenius/dify/pull/49461) (open) |
| [#49464](https://github.com/langgenius/dify/issues/49464) (open) | Tool details show another tool's actions after a failed load | [#49466](https://github.com/langgenius/dify/pull/49466) (open) |
| [#49465](https://github.com/langgenius/dify/issues/49465) (open) | Tool and MCP pages look empty on load failure | [#49467](https://github.com/langgenius/dify/pull/49467) (open, stacked on #49466) |
| [#49468](https://github.com/langgenius/dify/issues/49468) (open) | API key dialog keeps the previous session's error and visibility | [#49469](https://github.com/langgenius/dify/pull/49469) (open) |
| [#49472](https://github.com/langgenius/dify/issues/49472) (open) | Plugin lists show failures as empty and repeat requests endlessly | [#49473](https://github.com/langgenius/dify/pull/49473) (open) may partly cover it |
| [#49454](https://github.com/langgenius/dify/issues/49454) (closed) | Model provider page shows failures as empty or credits exhausted | [#49455](https://github.com/langgenius/dify/pull/49455) (closed) |
| [#49456](https://github.com/langgenius/dify/issues/49456) (closed) | Trigger node loses its subscription selector | [#49457](https://github.com/langgenius/dify/pull/49457) (closed) |
| [#49462](https://github.com/langgenius/dify/issues/49462) (closed) | Data source and API extension pages show failures as empty | [#49463](https://github.com/langgenius/dify/pull/49463) (closed) |

The data does not say whether the closed PRs were merged. A smaller open routing bug affects pathname casing on `basePath` prefix collisions ([#49429](https://github.com/langgenius/dify/issues/49429)).

## What This Means for Application Developers
- **Reasoning models in Agent App:** check replayed history for literal `<think>` tags if you see invented tool calls ([#44964](https://github.com/langgenius/dify/issues/44964)).
- **Moving to Agent V2:** test per-request MCP authentication first ([#47224](https://github.com/langgenius/dify/issues/47224)). Binding tool parameters to workflow variables, as the classic Agent node does, is still a feature request ([#49192](https://github.com/langgenius/dify/issues/49192)).
- **Timeouts:** enforce your own client-side deadline around the Agent Python SDK ([#48902](https://github.com/langgenius/dify/issues/48902)) and MCP SSE calls ([#47962](https://github.com/langgenius/dify/issues/47962)).
- **Evaluation and RAG ingestion:** export XLSX formulas as values before evaluating ([#49214](https://github.com/langgenius/dify/issues/49214)). Check chunk output where spacing matters, such as code or aligned text ([#45257](https://github.com/langgenius/dify/issues/45257)).
- **Cloud RBAC:** [PR #49437](https://github.com/langgenius/dify/pull/49437) (closed, merge status not shown) proposes temporarily hiding permission sets and resource access entries in the Cloud UI. It states that backend enforcement stays active.

*Coverage: top 30 of 35 updated issues and top 20 of 212 updated PRs. PR comment counts were missing, so the PR selection may not reflect the most discussed work.*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest: 2026-12-24

## 1. Today's Highlights
- **[v1.108.35 (LTS)](https://github.com/BerriAI/litellm/releases/tag/v1.108.35)** shipped. The release excerpt shows image-tag and signature-verification guidance, but no changelog.
- **An open PR reports credential exposure:** team and org endpoints return stored AWS credentials to members, team keys and org readers ([#60832](https://github.com/BerriAI/litellm/pull/60832)).
- **Spend accounting and routing correctness** are recurring themes, including dropped spend logs, cache-blind billing and cooldown or rate-limit errors.

## 2. Releases & Breaking Changes
- **[v1.108.35 LTS](https://github.com/BerriAI/litellm/releases/tag/v1.108.35)**
  - `ghcr.io/berriai/litellm:lts` always points to the latest LTS patch. Pin a version or digest if you need reproducible deployments.
  - Images can be checked with `cosign verify`; the release notes give the full command.
  - The excerpt lists no breaking changes or migration steps. Check the full notes before upgrading.

## 3. New Model & Hardware Support
No newly landed model support or hardware backend changes are evident in this data. Related work:
- **Azure image streaming (open):** `stream: true` image generation would return events instead of a 500 ([#61461](https://github.com/BerriAI/litellm/pull/61461)).
- **Vertex AI publisher Responses API (requested):** for partner models such as Meta Muse and GPT 6.x ([#51074](https://github.com/BerriAI/litellm/issues/51074)).
- **Bedrock Claude token counting (issue closed):** `count_tokens` returned 404 for Fable 5.1/5.2, Opus 5.6 and Sonnet 5.6 ([#60296](https://github.com/BerriAI/litellm/issues/60296)).
- **Bedrock `service_tier="ultrafast"` (issue closed):** the parameter was dropped or rejected on supported OpenAI models ([#60746](https://github.com/BerriAI/litellm/issues/60746)).

## 4. Performance & Optimization
- **Event-loop blocking (open):** the Responses-to-Chat bridge would reuse the already-built stream response instead of rebuilding it ([#59646](https://github.com/BerriAI/litellm/pull/59646)). No benchmarks given.
- **Redis overhead (open):** signed-in requests without a virtual key incur **six extra Redis commands** since #57988. The fix targets that path ([#61462](https://github.com/BerriAI/litellm/pull/61462)).
- **Schema expansion memory (open):** a **2 KB** Gemini/Vertex tool schema can hang a worker past **3 GB**. The fix rejects expansions over **10 MB** with a 400 ([#60335](https://github.com/BerriAI/litellm/pull/60335)).
- **JSON logging (issue closed):** unchanged strings were repeatedly scanned for secrets ([#40247](https://github.com/BerriAI/litellm/issues/40247)).
- **Rust port (exploratory):** `litellm/cost` pricing rules moving into a Rust crate ([#61178](https://github.com/BerriAI/litellm/pull/61178)).

## 5. Stability & Regressions
Ranked by likely impact. These include older issues updated in the last 24h.

| Severity | Problem | Status / fix |
|---|---|---|
| Critical | Team AWS credentials exposed in API responses | Fix PR open, with caveats marked severe ([#60832](https://github.com/BerriAI/litellm/pull/60832)) |
| High | Custom `apply_guardrail` streams chunks to clients before the post-call check | Issue open ([#56527](https://github.com/BerriAI/litellm/issues/56527)) |
| High | Spend logs silently dropped with `allow_requests_on_db_unavailable`; readiness flaps (reported on v1.108.3) | Issue open, P1 ([#61012](https://github.com/BerriAI/litellm/issues/61012)) |
| High | Content Filter blocks all later requests after one jailbreak detection | Issue open, P1 ([#47248](https://github.com/BerriAI/litellm/issues/47248)) |
| High | Gemini/Vertex tool schema expansion can hang workers | Fix PR open ([#60335](https://github.com/BerriAI/litellm/pull/60335)) |
| High | Cooldown removes the last healthy deployment after load-shedding 503s | Issue open ([#60738](https://github.com/BerriAI/litellm/issues/60738)) |
| High | `NoneType ... __aiter__` and Vertex 429 errors after updating to 1.114.1 | Issue open ([#59922](https://github.com/BerriAI/litellm/issues/59922)) |
| Medium | False 429s from `max_parallel_requests` with two proxies sharing Redis | Issue open ([#60721](https://github.com/BerriAI/litellm/issues/60721)) |
| Medium | Streamed tool-call names and IDs keep only the last fragment | Issue open ([#44392](https://github.com/BerriAI/litellm/issues/44392)) |
| Medium | Cache-blind billing estimate on disconnect (Bedrock Converse `/v1/messages`) | Issue open ([#56850](https://github.com/BerriAI/litellm/issues/56850)) |
| Medium | `artifacts_enabled: false` still lists artifact MCP tools (calls return an error) | Issue open ([#60970](https://github.com/BerriAI/litellm/issues/60970)) |

**Also worth checking**
- **Advisory metadata:** two of the three affected-version ranges in GHSA-mpqq-3cc5-fgh2 reportedly look wrong ([#57510](https://github.com/BerriAI/litellm/issues/57510)). Don't rely on those ranges alone in scanner triage.
- **Closed, but verify your version includes any fix:**
  - Azure Flex billed at Standard rates ([#60742](https://github.com/BerriAI/litellm/issues/60742))
  - A provider 401 masked as a retryable 429 ([#60641](https://github.com/BerriAI/litellm/issues/60641))
  - Vertex Gemini list embeddings returning a single vector ([#38823](https://github.com/BerriAI/litellm/issues/38823))

## 6. What This Means for Application Developers
- **Protect team credentials:** if you store AWS credentials in team `secret_manager_settings`, review who can read team and org endpoints. Consider rotating anything that may have been exposed.
- **Test guardrails with streaming:** with custom `apply_guardrail`, don't assume post-call checks run before users see output. Review `streaming_buffer_until_moderated`, which defaults to `false`.
- **Reconcile spend:** compare gateway spend with provider invoices, especially for disconnected streams, Azure Flex and runs with the database unavailable.
- **Validate agent tool calls:** check reassembled function names and IDs if your provider may fragment them.
- **Claude Code through Copilot:** `safeguards` can cause 400s on `github_copilot/claude-*`. A fix is open ([#57243](https://github.com/BerriAI/litellm/pull/57243)).
- **Coming governance controls (open PRs):**
  - Per-tool blocking by User-Agent ([#59856](https://github.com/BerriAI/litellm/pull/59856))
  - User-ID affix normalization ([#60861](https://github.com/BerriAI/litellm/pull/60861))
  - Multiple MCP service accounts ([#57921](https://github.com/BerriAI/litellm/pull/57921))

  User-Agent is client-controlled, so don't treat per-tool blocking as a hard security boundary.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*