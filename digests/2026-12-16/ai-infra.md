# AI Infrastructure Digest 2026-12-16

> Generated: 2026-12-16 02:46 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Report, 2026-12-16

**Scope caveat:** only two digests were supplied, Dify (application and workflow platform) and LiteLLM (LLM gateway). There was no data for inference engines (vLLM, SGLang, llama.cpp), local runtimes (Ollama) or fine-tuning (Unsloth). Sections 3 and 4 therefore say what the data does and doesn't show. I haven't filled the gaps with guesses.

## 1. Ecosystem Overview
Today's activity is about **operating LLM systems in production, not about new capabilities**. Neither project reported benchmarks or a headline model launch. Both are working through correctness, billing accuracy, upgrade safety and protocol translation (MCP, Responses, Messages and Bedrock/Vertex bridges). LiteLLM shipped two patch releases (v1.113.5 and the likely backport v1.112.7), while Dify shipped nothing. The common risk is **silent failure**: a restart loop with no error, disabled TLS verification, overwritten edits, a Usage page that stopped updating, and billing for abandoned streams. MCP is the main integration surface where both projects are investing.

## 2. Activity Comparison
Counts are the distinct items cited in each digest (approximate), not repo-wide totals.

| Project | Issues cited | PRs cited | Release status | Notable signal |
|---|---|---|---|---|
| Dify | ~19 | ~11 | No release in 24h (latest discussed: 1.21.0) | Post-upgrade regressions in self-hosted deployments |
| LiteLLM | ~19 | ~16 | v1.113.5 and v1.112.7 (changelogs truncated) | Billing and cost correctness, plus translation bugs |

- LiteLLM has more fix and feature PRs in flight (~16 vs ~11). Its bugs mostly have a fix attached (PRs #58948, #59012, #58965), though many translation bugs (#48145, #45378, #51230, #44560, #43620) have no linked fix.
- Dify has several high-severity items with **no fix PR listed**: #48601 (restart loop), #48592 (Redis TLS) and #48593 (wrong status code).

## 3. Model Support Race
The data doesn't support a model race ranking, and no project shipped a new-architecture launch today.
- **LiteLLM** is the only one with provider and model-coverage work:
  - PR #58792 adds ZGo, covering 12 DeepSeek, Qwen, Kimi and GLM models. It's open.
  - PR #59012 fixes Bedrock thinking via ARN profiles, so adaptive-only Claude models such as Haiku 5.5 stop returning 400.
  - PR #58965 fixes Gemini/Vertex Omni health checks.
- **Dify** has no model or hardware changes. It only has requests (`difyctl` model deletion, easier LLM swapping in nodes #47454) and a Claude Code/Codex plugin in review (PR #48564).
- **Takeaway:** day-0 model support isn't visible in either project today. The gateway layer is still catching up on how models are *called* (thinking modes, strict tools, reasoning effort), not just on which models exist.

## 4. Performance Frontier
There is no KV cache, batching, quantization, kernel or distributed-serving work in this data. Optimization here is at the **gateway and orchestration layer**:
- **MCP latency:** LiteLLM PR #58948 starts upstream relays concurrently. The reported problem is that `tools/list` blocks for 18–50 s (#50065) and clients with 10–15 s timeouts see no tools. No numbers were published.
- **Routing overhead and dispatch:** PR #58942 replaces the `completion()` if/elif chain with a route table. It intends no behavior change, with one exception: model names containing `clarifai`.
- **Resilience:** Dify PR #47797 retries a provider 429 before the first chunk. LiteLLM PR #58765 keeps fractional seconds in `Retry-After`.
- **Wasted compute:** LiteLLM #57987 reports that Bedrock streams keep generating to `max_tokens` after the client disconnects. This is a cost and capacity issue, and the disable setting has no effect.

## 5. Layer Positioning
| Layer | Project | What today's data shows |
|---|---|---|
| Gateway / routing | LiteLLM | Provider translation, spend tracking, guardrails (Presidio), MCP and A2A proxying, key management |
| Application / orchestration | Dify | Workflow editor, Agent V2 delegation, RAG, Chatflow, self-hosted deployment, MCP server exposure |
| Serving engine, local runtime, fine-tuning | Not covered | No data supplied |

The two are complementary, and Dify can sit above a gateway like LiteLLM. They share failure modes: both proxy MCP, both track token usage, and both have usage-accounting bugs (LiteLLM #58292 and #48398, Dify #42921).

## 6. Trend Signals
1. **Cost observability is the weak point.** LiteLLM has four open or recent billing items (#48398 at up to 1,000,000× overbilling, #58292, #41782, #57987). Dify's workflow-as-tool usage reports zero price (#42921). Reconcile against provider invoices.
2. **MCP is becoming core infrastructure and is fragile.**
   - Dify: a crash on unsupported `inputSchema` types (#39629) and an OAuth consolidation under `/openapi/v1` (PR #48269).
   - LiteLLM: slow `tools/list` (#50065) and a `pass_through_endpoints` bug that stripped JSON-RPC `id` (#49479, closed).
3. **Protocol bridges lose fidelity.** Anthropic, Responses, Mistral and vLLM translation each drop fields: `strict`, tools, reasoning items, content chunks and `effort`. Test round trips for the features you depend on.
4. **Security defaults need auditing.** Dify's `REDIS_SSL_CERT_REQS` typo silently disables TLS verification (#48592), and LiteLLM's provider reply bodies can leak into logs (PR #58995). Presidio unmasking misses tool-call arguments (#31950).
5. **Upgrade hygiene matters.** Dify 1.21.0 has a silent restart loop when `DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN` is empty. LiteLLM users on `main-latest` hit regressions, and the v1.113.5 and v1.112.7 notes are truncated in the data.

**What developers should watch:**
- Pin image tags and verify signatures with `cosign`.
- Don't rely on HTTP status codes alone for rate limiting. Dify returns 400 instead of 429 in some cases (#48593).
- Set tight `max_tokens` on Bedrock streams.
- Avoid concurrent edits to the same Dify workflow, and recheck prompts after a 409 or reconnect.
- Track whether #58948 (LiteLLM MCP concurrency), Dify PR #48631 (MCP fallback) and PR #48462 (paused Chatflow answer) merge.

**Recommended follow-up:** rerun this comparison with vLLM, SGLang, llama.cpp, Ollama and Unsloth digests to cover model support and performance properly.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest — 2026-12-16

## 1. Today's Highlights
No release shipped in the last 24h. Activity centered on self-hosted deployment regressions after upgrading to 1.21.0, such as the silent `local_sandbox` restart loop and internal `api:5001` URLs, plus workflow-editor data-loss bugs. Several open PRs target MCP robustness and Agent V2 delegation. A broad test-hygiene effort (#47479, #45585, #36288) also generated many small PRs.

## 2. Releases & Breaking Changes
No releases. Migration notes from today's issues:
- **1.17.1 → 1.21.0 upgrade:** an empty `DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN` leaves `local_sandbox` in a silent restart loop. The reporter asks for fail-fast validation. ([#48601](https://github.com/langgenius/dify/issues/48601))
- **Redis TLS:** a typo in `REDIS_SSL_CERT_REQS` silently disables certificate verification, and `queue_monitor_task` passes `CERT_NONE` to redis-py. Check your TLS settings. ([#48592](https://github.com/langgenius/dify/issues/48592))
- **Enterprise:** new `flask backfill-account-normalized-email` command fills `accounts.normalized_email` for rows created by Enterprise. ([PR #48634](https://github.com/langgenius/dify/pull/48634))
- **MCP OAuth (in progress):** a single OAuth authorization server under `/openapi/v1` would serve all Dify MCP servers, with the existing knowledge URLs kept as aliases. ([PR #48269](https://github.com/langgenius/dify/pull/48269))

## 3. New Model & Hardware Support
No model or hardware changes today. Related items:
- A new Dify plugin for Claude Code and Codex is in review. ([PR #48564](https://github.com/langgenius/dify/pull/48564))
- A request for `difyctl` to delete a model and its credentials under a provider. ([#45219](https://github.com/langgenius/dify/issues/45219))
- A request to swap the LLM used in workflow nodes more conveniently. ([#47454](https://github.com/langgenius/dify/issues/47454))

## 4. Performance & Optimization
No benchmarks or numbers were reported today. Related items:
- Rate-limit resilience: Agent and Agent V2 nodes would retry a provider 429 before the first chunk instead of failing the node. ([PR #47797](https://github.com/langgenius/dify/pull/47797))
- Observability: a proposal for OpenTelemetry spans around MCP tool-call stages was closed as inactive. ([#45559](https://github.com/langgenius/dify/issues/45559))
- Telemetry policy: a proposal for app-level pre-persist and pre-trace hooks to filter or redact payloads. ([#48380](https://github.com/langgenius/dify/issues/48380))
- Duplication cleanup via `jscpd`. ([#48050](https://github.com/langgenius/dify/issues/48050))

## 5. Stability & Regressions
Ranked by severity.

1. **Silent overwrite in the workflow editor:** after a 409, one member's saved change is overwritten without warning. ([#48598](https://github.com/langgenius/dify/issues/48598)) A related issue, prompt edits disappearing when collaboration reconnects, was closed. ([#48584](https://github.com/langgenius/dify/issues/48584)) Earlier, LLM node prompts were lost after continuous edits, also closed. ([#45992](https://github.com/langgenius/dify/issues/45992))
2. **Security posture:** the `REDIS_SSL_CERT_REQS` typo disables cert verification. ([#48592](https://github.com/langgenius/dify/issues/48592)) No fix PR was listed.
3. **Upgrade failure:** the `local_sandbox` restart loop. ([#48601](https://github.com/langgenius/dify/issues/48601)) No fix PR was listed.
4. **Paused Chatflow answer not saved:** a blocking Chatflow can return a partial answer that is missing from the saved message. Fix: [PR #48462](https://github.com/langgenius/dify/pull/48462).
5. **Wrong status code:** the Service API returns 400 `invalid_param` instead of 429 when the concurrency limit is hit. ([#48593](https://github.com/langgenius/dify/issues/48593)) No fix PR was listed.
6. **MCP tool crash:** providers crash when `inputSchema` has an unsupported parameter type. ([#39629](https://github.com/langgenius/dify/issues/39629)) Fix: [PR #48631](https://github.com/langgenius/dify/pull/48631), which falls back to string.
7. **Self-hosted URLs:** the app access page shows internal `api:5001` URLs for Web App, API and MCP. ([#48510](https://github.com/langgenius/dify/issues/48510))
8. **Workflow-as-tool usage:** parent `metadata.usage` keeps only `total_tokens`, so the token breakdown and price are 0. ([#42921](https://github.com/langgenius/dify/issues/42921))
9. **RAG:** disabling and re-enabling a document marks all its chunks as Edited. ([#48608](https://github.com/langgenius/dify/issues/48608)) A separate PR makes full-doc parent mode return no chunks when zero documents are extracted. ([PR #45273](https://github.com/langgenius/dify/pull/45273))
10. **Web app chat:** it reopens on the newest branch and hides the latest messages. ([#48602](https://github.com/langgenius/dify/issues/48602)) Agent knowledge selection also throws when `crypto.randomUUID` is unavailable, in a 1.20 backport. ([#48579](https://github.com/langgenius/dify/issues/48579))
11. **Token refresh retry:** the retry reuses the same rejected Promise. ([#43303](https://github.com/langgenius/dify/issues/43303)) This issue is closed.
12. **Upload references:** a tool parameter named `transfer_method` is mistaken for an upload reference. Fix: [PR #48499](https://github.com/langgenius/dify/pull/48499).
13. **CLI streaming:** `difyctl --stream` can exit 0 after a stdout write failure, and it can still emit buffered SSE events after cancellation. Fixes: [PR #48562](https://github.com/langgenius/dify/pull/48562) and [PR #47404](https://github.com/langgenius/dify/pull/47404).
14. **CI:** flaky tests keep removing PRs from the merge queue. ([#47434](https://github.com/langgenius/dify/issues/47434))

## 6. What This Means for Application Developers
- **Upgrading self-hosted deployments:** set `DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN` before moving to 1.21.0, and verify `REDIS_SSL_CERT_REQS` spelling.
- **Client rate limiting:** don't rely on the Service API status code alone. Today it can return 400 `invalid_param` for concurrency limits, so inspect the error body or code. ([#48593](https://github.com/langgenius/dify/issues/48593))
- **Workflow-as-tool cost tracking:** don't trust parent-level token and price metadata until [#42921](https://github.com/langgenius/dify/issues/42921) is fixed.
- **Blocking Chatflow with human input or pauses:** the saved message may differ from the returned answer until [PR #48462](https://github.com/langgenius/dify/pull/48462) lands.
- **MCP integrations:** tools with exotic parameter types may break provider loading until [PR #48631](https://github.com/langgenius/dify/pull/48631) merges. Plan for the OAuth consolidation under `/openapi/v1` ([PR #48269](https://github.com/langgenius/dify/pull/48269)).
- **Collaborative editing:** avoid concurrent edits to the same workflow. Re-check prompts after a reconnect or a 409.
- **Agent V2:** parent/child delegation persistence is in flight ([PR #47716](https://github.com/langgenius/dify/pull/47716)). Expect behavior changes around waiting on child agents.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-16

## 1. Today's Highlights
Two patch releases shipped: v1.113.5 on the main line and v1.112.7, likely a backport. The release notes in the data were truncated, so I can't list their contents. Activity today centers on provider-translation fixes, mostly Vertex AI, Bedrock, and the Responses and Messages bridges. MCP gateway latency and a Usage dashboard that stopped updating are the most serious open reports.

## 2. Releases & Breaking Changes
- **v1.113.5** and **v1.112.7** (BerriAI/litellm releases). The only visible content is the cosign verification block for `ghcr.io/berriai/litellm:<tag>`, signed by `BerriAI/project-releaser`. Changelogs and breaking changes were cut off, so read the full notes before upgrading.
- Pin images by tag and verify the signature in CI. One user on `main-latest` hit the Usage-page regression in #58292 (see §5).
- **Backports:** PR #55297 brings the Vertex/Gemini caching fixes to the `lts/1.108.x` line. That line is still maintained.

## 3. New Model & Hardware Support
- **ZGo provider:** PR #58792 (BerriAI/litellm PR #58792) adds an OpenAI-compatible gateway as a JSON-configured `openai_like` provider, following the nano-gpt pattern. It covers 12 DeepSeek, Qwen, Kimi and GLM models with USD pricing. It's open and not merged.
- **Bedrock application inference profiles:** PR #59012 picks the thinking shape from the model behind the ARN. Today, Claude models that accept only adaptive thinking (Haiku 5.5 is the example given) return 400 when thinking is requested through an ARN profile.
- **Gemini/Vertex Omni:** PR #58965 makes health checks use the Interactions API for interactions-only models. Today every Omni deployment reads unhealthy even though traffic works.
- **Community requests:** the "I WISH LITELLM HAD" thread, #18686, is still active (24 comments).

## 4. Performance & Optimization
- **MCP gateway:** PR #58948 starts upstream subscription relays concurrently. Before, one key reaching many MCP servers connected to each one in sequence, so clients with 10–15 s timeouts saw no tools. It targets the same symptom as #50065, where `tools/list` blocks 18–50 s on v1.108.0. No benchmark numbers were published.
- **Routing:** PR #58942 (marked `[stampbot-approved]`) replaces the `completion()` if/elif chain with an ordered route table. Routing is intended to be unchanged, except for model names containing `clarifai`. This is the first in a refactor series, so watch for subtle dispatch changes.
- **Retries:** PR #58765 keeps fractional seconds in HTTP-date `Retry-After` delays. Without it, retries can fire almost a second early.
- **Cost of abandoned streams:** #57987 reports that `/v1/messages` to Bedrock keeps generating to `max_tokens` after the client disconnects, and `ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0` has no effect.

## 5. Stability & Regressions
Ranked by severity.

1. **Cost and billing correctness**
   - #48398 (p1): provider-reported `usage.cost` is trusted as USD, which the reporter says causes up to 1,000,000× overbilling. It is still open.
   - #58292 (p1): the Usage page has been stuck at Dec 8 since a Dec 9 `main-latest` update. Logs show costs, but they don't reach the page. No fix PR is linked.
   - #41782: Nebius cost is off by about 10× (~$250 shown against ~$2,500 actual).
   - #57987: billing for Bedrock streams that continue after the client disconnects (see §4).
   - #57611: the prompt of a refused bridged `/v1/messages` stream is billed again, and other stream errors can wait up to 20 s. This is a regression from #55346, and the fix is open.
2. **Security and data exposure**
   - #42689: an unauthenticated client can create unbounded spend-log rows with distinct bearer tokens. It was closed on 12-16.
   - #31950 and #31959: the Presidio `output_parse_pii` option doesn't restore tool-call arguments, and it numbers placeholders inconsistently across messages. Both are open.
   - PR #58995: provider reply bodies leak into errors, logs and callbacks when a 2xx reply fails to parse. The fix is open.
   - PR #58763 adds a lint check that rejects real emails, phone numbers and keys in API examples.
3. **Gateway and protocol bugs**
   - #50065 (p1, MCP): `tools/list` blocks for a long time (see §4). PR #58948 is related.
   - #49479 (closed): `pass_through_endpoints` stripped the `id` field from JSON-RPC bodies, which broke JSON-RPC 2.0.
   - #44531: A2A `GetTask` to 1.0-only upstream agents is downgraded to 0.3 and returns HTTP 500.
   - #58751: frequent `APITimeoutError`, which the reporter says has persisted since about v1.110.
   - PR #59004: `/key/regenerate` returns 500 when `soft_budget` or `new_master_key` is sent.
   - PR #58923: a mid-stream provider 4xx on the Responses API is surfaced as 500.
   - PR #58865: `extra_headers` in image generation are also sent in the JSON body, which OpenAI rejects with 400.
   - PR #58548: image generation errors go through the shared error handler.
4. **Translation correctness**
   - #48145 (p1): JSON-defined openai-like providers drop tools when the model isn't in the catalog.
   - #45378: Mistral content returned as chunks is truncated to the last `text` chunk, and `reference` chunks are dropped.
   - #51230: `function.strict: true` is dropped when sending to Anthropic.
   - #44560: `output_config.effort` isn't mapped to `reasoning_effort` for `hosted_vllm` via `/v1/messages`.
   - #43620: the Responses bridge keeps only the last reasoning item when `stream=False`.
   - #33384: `ssl_verify` is ignored for `hosted_vllm` audio transcription.
   - PR #58831: speech requests to OpenAI-compatible backends silently lose provider-specific fields.
   - PR #58950: `x-litellm-model-api-base` is wrong on Vertex.
   - PR #55411: web video links break the Gemini cache.

Fixes for most of these are open PRs and none are confirmed merged. Several of the bugs above (#48145, #45378, #51230, #44560, #43620) have no linked fix in the data.

## 6. What This Means for Application Developers
- **Monitor spend independently.** Don't rely on the Usage page alone (#58292) or on provider-reported cost (#48398, #41782). Cross-check against provider invoices.
- **Streaming on Bedrock `/v1/messages`:** assume a client disconnect may not stop generation (#57987). Set a tight `max_tokens` to cap the cost.
- **Tool use:** check that `tools` and `strict` survive translation for custom or Anthropic-bound providers (#48145, #51230). For Mistral citations, read all content chunks (#45378).
- **MCP via the gateway:** if clients time out on `tools/list` (#50065), reduce the number of upstream servers per key until #58948 ships.
- **PII guardrails:** don't assume Presidio unmasking covers tool-call arguments (#31950).
- **Bedrock thinking via ARN profiles:** set the base model explicitly until #59012 lands.
- **Upgrade discipline:** avoid `main-latest` in production. Read the full v1.113.5 and v1.112.7 notes first, and verify signatures with `cosign`.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*