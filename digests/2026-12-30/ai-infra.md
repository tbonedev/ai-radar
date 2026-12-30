# AI Infrastructure Digest 2026-12-30

> Generated: 2026-12-30 14:51 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Report: 2026-12-30

**Scope:** This report covers only **Dify** (application platform) and **LiteLLM** (gateway). No serving engine, local runtime or fine-tuning framework digests were provided, so conclusions about "the ecosystem" are limited to these two layers.

## 1. Ecosystem Overview
Today's activity in both projects is mostly about hardening: security, memory bounds and correctness at integration boundaries. LiteLLM shipped three releases, while Dify shipped none and has open fixes for OAuth account linking and knowledge-base template injection. Neither digest shows confirmed new model support or throughput benchmarks. The main operational risks are exposed credentials or accounts, unbounded memory use, and failures that don't surface clearly.

## 2. Activity Comparison

| Project | Updated issues (24h) | Updated PRs (24h) | Releases (24h) | Review coverage |
|---|---|---|---|---|
| **Dify** | 14 | 121 | None | All issues, 20 PRs |
| **LiteLLM** | 63 | 500 | v1.117.0-rc.1, v1.116.0, v1.108.36 LTS | 30 issues, 20 PRs |

These counts include older items that were updated, so they don't measure new problems. LiteLLM's round figure of 500 PRs may be a collection cap; I have not verified it.

## 3. Model Support Race
Neither project can be confirmed to have **shipped** new model or architecture support today. LiteLLM's release note excerpts are truncated.

| Area | LiteLLM status | Dify |
|---|---|---|
| Gemini Live context compression and events | Open [#61596](https://github.com/BerriAI/litellm/pull/61596) | None seen |
| Gemini image model catalog fields (Rust) | Open [#62591](https://github.com/BerriAI/litellm/pull/62591) | None seen |
| Bedrock Claude computer and browser toolsets | Open [#61724](https://github.com/BerriAI/litellm/pull/61724) | None seen |
| `gpt-4o-transcribe` shutdown (Feb 26, 2027) | Migration issue open [#62072](https://github.com/BerriAI/litellm/issues/62072) | Not mentioned |

**Ahead:** LiteLLM, on visible work in progress only.

## 4. Performance Frontier
Nothing reviewed addresses KV cache, batching, quantization, distributed serving or kernels. The effort is in control-plane efficiency:

| Theme | Dify | LiteLLM |
|---|---|---|
| **Memory bounds** | Plugin download limit ([#49895](https://github.com/langgenius/dify/pull/49895), open) | Usage page at 10+ GB ([#62360](https://github.com/BerriAI/litellm/issues/62360), open); Datadog retry queue cap ([#62588](https://github.com/BerriAI/litellm/pull/62588), open) |
| **Query cost** | Workflow Logs reads every row for the app ([#46283](https://github.com/langgenius/dify/issues/46283), closed; fix not confirmed) | Unlimited distinct-tag loading (same #62360) |
| **Caching** | None seen | Embedding cache corruption ([#62589](https://github.com/BerriAI/litellm/pull/62589)); Bedrock 1h cache TTL downgraded to 5m ([#61025](https://github.com/BerriAI/litellm/pull/61025)), both open |
| **Failover latency** | None seen | 5–6 s of failed attempts ([#40405](https://github.com/BerriAI/litellm/issues/40405), closed as stale) |

## 5. Layer Positioning

| Layer | Project | Role | Typical failure today |
|---|---|---|---|
| Application / orchestration | Dify | Workflows, RAG, agents, plugins | Identity, content injection, collaborative editing, ingestion |
| Gateway | LiteLLM | Provider routing, budgets, guardrails, telemetry | Provider translation, cooldowns, spend accounting, streaming semantics |
| Serving engine | Not covered | | |
| Local runtime | Not covered | | |
| Training / fine-tuning | Not covered | | |

The two are complementary more than competing: Dify's risks center on who can access and alter application data, while LiteLLM's center on whether shared traffic is routed, billed and reported correctly.

## 6. Trend Signals

**1. Trust boundaries need attention.** Dify has open fixes for unverified OAuth email linking ([#49897](https://github.com/langgenius/dify/pull/49897)) and retrieved text resolving workflow variables ([#49896](https://github.com/langgenius/dify/pull/49896)). LiteLLM has an open PR to mask caller-supplied credentials sent to logging callbacks ([#62575](https://github.com/BerriAI/litellm/pull/62575)).
*Action:* treat retrieved content as untrusted input, and check what your logging callbacks receive.

**2. Silent misbehavior is a recurring risk.** A Dify "Only me" key is saved as workspace-wide ([#49761](https://github.com/langgenius/dify/issues/49761)). LiteLLM drops Bedrock AgentCore search filters ([#62343](https://github.com/BerriAI/litellm/issues/62343)) and skips SDK fallbacks on streamed Gemini calls ([#62581](https://github.com/BerriAI/litellm/issues/62581)).
*Action:* assert on effective settings and outputs, not only on success codes.

**3. Streaming and agent protocols remain fragile.** Examples include contradictory terminal events ([#61380](https://github.com/BerriAI/litellm/issues/61380)), replaced tool call IDs ([#46543](https://github.com/BerriAI/litellm/issues/46543)) and Dify's UI stuck on "Thinking" after a successful run ([#49921](https://github.com/langgenius/dify/issues/49921)).
*Action:* test streaming and tool loops end to end for each provider.

**4. Shared routing can spread failures.** One unsupported OpenRouter request can cool down a deployment for every caller ([#61835](https://github.com/BerriAI/litellm/issues/61835), no fix PR shown).
*Action:* isolate capability-sensitive traffic in separate deployments.

### Priorities for decision-makers
1. **Now:** audit Dify data source key visibility and assess OAuth and RAG exposure.
2. **Now:** limit LiteLLM request tag cardinality.
3. **Before upgrading:** read the full LiteLLM release notes, and track the possibly breaking video listing change ([#54374](https://github.com/BerriAI/litellm/pull/54374), open).
4. **Before February 26, 2027:** migrate off `gpt-4o-transcribe`.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest: 2026-12-30

## Today's Highlights
No release shipped in the last 24h. The most consequential activity is a set of open security-related fixes: unverified OAuth email linking ([#49897](https://github.com/langgenius/dify/pull/49897)) and knowledge-base text being resolved as workflow variables in chat prompts ([#49896](https://github.com/langgenius/dify/pull/49896)). There is also a `pypdf` CVE upgrade with an LTS backport ([#49929](https://github.com/langgenius/dify/pull/49929)), and new reports of Agent V2 output not displaying and a credential visibility setting being silently dropped.

*Coverage: all 14 updated issues, but only 20 of 121 updated PRs.*

## New Model & Hardware Support
No new models, architectures, backends or quantization formats appear in the items reviewed.

## Performance & Optimization
No benchmarks or throughput and latency figures were reported.

- **Download memory bound (open):** [#49895](https://github.com/langgenius/dify/pull/49895) streams downloads in `download_with_size_limit`, so that `PLUGIN_MAX_PACKAGE_SIZE` actually limits memory use for plugin packages.
- **Workflow Logs query cost (issue closed):** [#46283](https://github.com/langgenius/dify/issues/46283) reports that each page view reads every log row for the app, because no `workflow_app_logs` index includes `created_at`. The data doesn't show whether a fix was merged.

## Stability & Regressions
Ranked by my assessment of severity. "No fix seen" means none appears among the 20 PRs reviewed.

| Severity | Problem | Fix status |
|---|---|---|
| Critical | GitHub OAuth can accept an unverified primary email, and accounts are matched and linked by email. The PR cites a second affected path. | Open: [#49897](https://github.com/langgenius/dify/pull/49897) |
| High | Retrieved document content can be interpreted as template syntax and resolve workflow variables | Open: [#49896](https://github.com/langgenius/dify/pull/49896) |
| High | `pypdf` vulnerability (CVE-2026-150312), upgrade from 6.21.4 to 7.2.0 | Main: [#49928](https://github.com/langgenius/dify/pull/49928), cited as the source commit. LTS 1.17.x backport [#49929](https://github.com/langgenius/dify/pull/49929) is closed; merge status not shown |
| High | Data source API key set to "Only me" is saved as **workspace-wide** ([#49761](https://github.com/langgenius/dify/issues/49761)) | No fix seen |
| High | Workflow editor silently overwrites another member's saved change after a 409 ([#48598](https://github.com/langgenius/dify/issues/48598)) | No fix seen |
| Medium | Agent V2 web app intermittently shows only "Thinking" despite a successful run with output ([#49921](https://github.com/langgenius/dify/issues/49921)) | Open: [#49927](https://github.com/langgenius/dify/pull/49927) |
| Medium | `MarkdownExtractor` corrupts headings containing `#` and angle-bracket code during RAG ingestion ([#49922](https://github.com/langgenius/dify/issues/49922)) | No fix seen |
| Medium | Custom tool body properties with no `type` are sent as JSON `null` | Open: [#48790](https://github.com/langgenius/dify/pull/48790) |
| Medium | Fresh Docker Compose install hits a sandbox startup error because the bind mount hides `python-requirements.txt` ([#49935](https://github.com/langgenius/dify/issues/49935)) | Open: [#49937](https://github.com/langgenius/dify/pull/49937) |
| Low | Blocking Service API responses lose `time_to_first_token` and `time_to_generate` | Open: [#49939](https://github.com/langgenius/dify/pull/49939) |
| Low | Plugin endpoint list stops at 100 entries | Open: [#49938](https://github.com/langgenius/dify/pull/49938) |

- **Trace exports:** [#46987](https://github.com/langgenius/dify/issues/46987), HTTPS export timeouts after a proxy TLS handshake failure (traced to httpcore 1.0.9), is now closed.
- **Image hardening:** [#49934](https://github.com/langgenius/dify/pull/49934) (open) updates pip and removes npm from the web and API runtime images, addressing [#49933](https://github.com/langgenius/dify/issues/49933).

## What This Means for Application Developers
- **Audit credentials:** check the visibility of any data source API key you intended to keep private ([#49761](https://github.com/langgenius/dify/issues/49761)).
- **Review OAuth and RAG exposure:** until [#49897](https://github.com/langgenius/dify/pull/49897) and [#49896](https://github.com/langgenius/dify/pull/49896) land, consider whether OAuth sign-in and untrusted knowledge-base content are acceptable risks in your deployment.
- **Check your LTS build:** on 1.17.x, confirm which `pypdf` version your lockfiles and images actually contain.
- **Coordinate workflow editing:** avoid concurrent edits to the same workflow ([#48598](https://github.com/langgenius/dify/issues/48598)).
- **Verify Agent V2 results:** an empty-looking UI may not mean the run failed, so check the run record before retrying ([#49921](https://github.com/langgenius/dify/issues/49921)).
- **Inspect ingested Markdown:** spot-check chunks from code-heavy documents ([#49922](https://github.com/langgenius/dify/issues/49922)).
- **Watch upcoming interfaces:**
  - [#49835](https://github.com/langgenius/dify/pull/49835) (open, XXL) introduces an app runtime interface, part of #49774.
  - The proposal to extend the `openapi` group for Infrastructure as Code is closed ([#42075](https://github.com/langgenius/dify/issues/42075)), so don't plan around it without confirming its outcome.
- **Open question on streaming:** whether Chatflow can stream token by token through a Code node is raised in [#49911](https://github.com/langgenius/dify/issues/49911). The data includes no answer.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest: 2026-12-30

## 1. Today's Highlights
Three releases landed in the last 24h: **v1.117.0-rc.1**, **v1.116.0** and the **v1.108.36 LTS** patch. The most operationally pressing open report is a [Usage page memory blow-up](https://github.com/BerriAI/litellm/issues/62360) (10+ GB with many distinct request tags). The PRs shown lean toward proxy hardening, Bedrock fixes and OpenTelemetry accuracy.

## 2. Releases & Breaking Changes
| Release | Channel | Notes |
|---|---|---|
| [v1.117.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.117.0-rc.1) | Release candidate | Image can be verified with `cosign` |
| [v1.116.0](https://github.com/BerriAI/litellm/releases/tag/v1.116.0) | Release | Docker image signature can be verified |
| [v1.108.36](https://github.com/BerriAI/litellm/releases/tag/v1.108.36) | LTS | The `ghcr.io/berriai/litellm:lts` tag tracks the latest LTS patch |

- The release note excerpts are truncated, so breaking changes and migration steps can't be assessed. Check the full notes before upgrading.
- **Pending, possibly breaking:** [#54374](https://github.com/BerriAI/litellm/pull/54374) (open, marked `fix(proxy)!`) changes video listing to use the caller's deployment key and URL for the provider.

## 3. New Model & Hardware Support
No new hardware backends or quantization formats appear in this data.

- **Gemini Live:** [#61596](https://github.com/BerriAI/litellm/pull/61596) (open) adds context window compression on `/v1/realtime` and forwards `goAway` and `toolCallCancellation`. Compression allows sessions longer than 15 minutes (audio) or 2 minutes (audio and video).
- **Gemini image models:** [#62591](https://github.com/BerriAI/litellm/pull/62591) (open) teaches the Rust model catalog the aspect ratio, image size tier and pixel size fields.
- **Bedrock Claude:** [#61724](https://github.com/BerriAI/litellm/pull/61724) (open) runs computer and browser toolsets on `/v1/messages` through Converse.
- **Deprecation:** OpenAI shuts down `gpt-4o-transcribe` on **February 26, 2027**. [#62072](https://github.com/BerriAI/litellm/issues/62072) (open) flags LiteLLM code that may still use it; the recommended replacement is `gpt-transcribe`.

## 4. Performance & Optimization
- **Usage page memory (open, p1):** [#62360](https://github.com/BerriAI/litellm/issues/62360) reports that four endpoints load every distinct tag without a limit. It was measured on v1.115.1 with 1M tags over 30 days.
- **Datadog logger memory:** [#62588](https://github.com/BerriAI/litellm/pull/62588) (open) caps the retry queue at 50,000 entries per worker, dropping the oldest during long outages.
- **Failover latency:** [#40405](https://github.com/BerriAI/litellm/issues/40405) (closed, stale) described 5–6 s of failed attempts per request when a single-deployment primary is down and never cooled down.
- **Guardrail metrics:** [#60257](https://github.com/BerriAI/litellm/pull/60257) (open) corrects "latency added" for `during_call` guardrails. This changes the reported number, not actual latency.

## 5. Stability & Regressions
These are items updated in the last 24h, not all newly reported. They are ranked by my judgment of impact. None is explicitly identified as a regression.

**High: availability and spend**
- [#62360](https://github.com/BerriAI/litellm/issues/62360): Usage page can push a pod past its memory limit. No fix PR shown.
- [#61835](https://github.com/BerriAI/litellm/issues/61835): One unsupported OpenRouter request (404) cools the deployment down **for every caller**. Open, no fix PR shown.
- [#27735](https://github.com/BerriAI/litellm/issues/27735): `BudgetExceededError` uses stale spend while `/key/info` shows the key under budget. Open, no fix PR shown.

**Medium: correctness**
- [#62581](https://github.com/BerriAI/litellm/issues/62581): Streamed Gemini calls never use SDK `fallbacks`.
- [#61380](https://github.com/BerriAI/litellm/issues/61380): Responses API streams can emit a second, contradicting terminal event, so truncated output also appears completed.
- [#61880](https://github.com/BerriAI/litellm/issues/61880): Prompt compression treats a `tool_result` as the user's request and can cut the real one.
- [#62343](https://github.com/BerriAI/litellm/issues/62343): Bedrock AgentCore search silently drops domain, date and location filters.
- [#36172](https://github.com/BerriAI/litellm/issues/36172): Usage tab merges public model groups that share an underlying model.
- [#60584](https://github.com/BerriAI/litellm/issues/60584): HTTP 413 body-size errors are mapped to `ContextWindowExceededError`.
- [#46543](https://github.com/BerriAI/litellm/issues/46543): `ollama_chat` streaming replaces tool call IDs with random UUIDs.
- [#33384](https://github.com/BerriAI/litellm/issues/33384): `hosted_vllm` audio transcription ignores `ssl_verify`.

**Fix PRs in progress (all open)**
- [#61458](https://github.com/BerriAI/litellm/pull/61458): a numeric `model_info.description` causes `/v1/models` 500s.
- [#62589](https://github.com/BerriAI/litellm/pull/62589): mutating embedding inputs or vectors can corrupt later cached results.
- [#62575](https://github.com/BerriAI/litellm/pull/62575): masks caller-supplied provider credentials in the request copy sent to logging callbacks.
- [#46860](https://github.com/BerriAI/litellm/pull/46860): guardrails mix tool calls across streamed choices.
- [#61025](https://github.com/BerriAI/litellm/pull/61025): keeps declared Bedrock cache TTLs instead of downgrading 1h to 5m.
- [#62585](https://github.com/BerriAI/litellm/pull/62585): timeout limits for bridged `generateContent` calls.
- [#62586](https://github.com/BerriAI/litellm/pull/62586): server root path in artifact links.
- [#62418](https://github.com/BerriAI/litellm/pull/62418): preserves the provider error class in OTel v2.

**Recently closed issues** include Gemini streaming exception mapping ([#43014](https://github.com/BerriAI/litellm/issues/43014), [#57133](https://github.com/BerriAI/litellm/issues/57133)), tool-call deltas after `finish_reason` ([#56865](https://github.com/BerriAI/litellm/issues/56865)) and MCP calls losing responses on SIGTERM ([#62295](https://github.com/BerriAI/litellm/issues/62295)). The data doesn't show which release, if any, contains a fix.

## 6. What This Means for Application Developers
- **Agent builders:** If you use prompt compression with tool loops on `/v1/messages`, test it or disable it until [#61880](https://github.com/BerriAI/litellm/issues/61880) is resolved.
- **Streaming clients:** Treat the first terminal Responses event as final. Don't rely on SDK `fallbacks` for streamed Gemini calls; handle errors on the first chunk yourself.
- **OpenRouter users:** A request with unsupported tools or parameters can disrupt other callers. Consider separate deployments for capability-sensitive traffic.
- **Operators:** Limit distinct request tag cardinality (avoid per-request IDs as tags) while [#62360](https://github.com/BerriAI/litellm/issues/62360) is open.
- **Transcription users:** Plan the move from `gpt-4o-transcribe` before February 26, 2027.

*Coverage: this digest draws on the top 30 of 63 updated issues and 20 of 500 updated PRs. PR comment counts were unavailable.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*