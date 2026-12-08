# AI Infrastructure Digest 2026-12-09

> Generated: 2026-12-08 19:16 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Comparison — 2026-12-09

**Scope note:** Only two digests were provided: Dify (application/workflow platform) and LiteLLM (gateway). No serving engines (vLLM, SGLang), local runtimes (llama.cpp, Ollama) or fine-tuning projects (Unsloth) were included. Sections 3–5 therefore say so where the data is missing. I did not infer anything about the missing projects.

## 1. Ecosystem Overview

Both projects were busy today, and most of the work was correctness and cost accuracy rather than new capability. LiteLLM shipped two releases and had about 500 PRs updated. Dify had no release, but it had 122 PRs updated and several RAG bugs with fixes in flight. The shared themes were vector-store and retrieval correctness (Dify), billing and pricing accuracy, guardrail coverage and streaming and error translation (LiteLLM). The layers above the model are maturing, and their main problems are now silent failures and accounting mistakes.

## 2. Activity Comparison

| Project | Layer | Issues updated (24h) | PRs updated (24h) | Release status |
|---|---|---|---|---|
| Dify | App / workflow platform | 16 | 122 (top 20 by comments analyzed) | None |
| LiteLLM | LLM gateway | Not stated in the digest; many open and closed issues cited | 500 | v1.112.3 (main) and v1.108.27 (LTS) |
| vLLM, SGLang, llama.cpp, Ollama, Unsloth | — | Not provided | Not provided | Not provided |

LiteLLM has about 4× Dify's PR volume. LiteLLM's issue count was not given, so I can't compare issue volume.

## 3. Model Support Race

Only LiteLLM shipped model and provider support today.

- **New providers and endpoints:**
  - Inference.net ([#54787](https://github.com/BerriAI/litellm/pull/54787)).
  - Soniox realtime WebSocket ([#57047](https://github.com/BerriAI/litellm/pull/57047)).
  - Hyperbolic host migration, plus 10 model IDs ([#56894](https://github.com/BerriAI/litellm/pull/56894)).
  - Alibaba Model Studio and Tencent TokenHub region-aware pricing ([#57248](https://github.com/BerriAI/litellm/pull/57248)).
- **New model behavior:**
  - Gemini 3+ image `detail: "original"` maps to ultra-high resolution ([#57113](https://github.com/BerriAI/litellm/pull/57113)).
  - 3D generation hardening ([#57246](https://github.com/BerriAI/litellm/pull/57246)).
  - An Amazon Ergo `reasoning_effort` bug on Bedrock Converse was closed ([#55752](https://github.com/BerriAI/litellm/issues/55752)).
- **Dify:** nothing landed. [#48064](https://github.com/BerriAI/litellm/pull/48064) is a custom-model ordering feature, not model support.

**Who is ahead:** LiteLLM leads among the projects provided. Gateways usually add support for a model or provider within days. Day-0 architecture support from engines such as vLLM and SGLang can't be assessed from this data.

## 4. Performance Frontier

There is no KV-cache, batching, quantization, kernel or distributed-serving work in the provided data. Neither digest contained benchmarks. The optimization work that did appear is at the gateway and application layer:

- **Prompt-cache efficiency (Dify):** [#46425](https://github.com/langgenius/dify/issues/46425) says retrieved context is placed before instructions in basic-mode chat. That defeats provider prompt-cache hits. It is an open enhancement request with no fix PR.
- **Query scalability (LiteLLM):** [#55879](https://github.com/BerriAI/litellm/pull/55879) paginates daily activity. The PR description reports a 118-second Global Usage load in an A/B test.
- **Memory footprint (LiteLLM):** [#53120](https://github.com/BerriAI/litellm/issues/53120) measures Vertex Gemini image requests holding about 7–9× the image size per in-flight request.
- **Event-loop blocking (LiteLLM):** [#26193](https://github.com/BerriAI/litellm/issues/26193) (closed) found `tiktoken.encode()` blocking liveness probes.
- **Observability (Dify):** [#46693](https://github.com/langgenius/dify/pull/46693) adds CPython GC metrics through OTel.

## 5. Layer Positioning

| Layer | Project | Today's focus |
|---|---|---|
| Application / RAG / workflow | Dify | Vector-store score thresholds (MyScale, Relyt, ClickZetta), Markdown chunking, Q&A chunk order, workflow-run status finalization, Graphon engine pin |
| Gateway / routing | LiteLLM | Provider breadth, cost maps, guardrails, exception mapping, streaming translation, batch billing |
| Serving engine, local runtime, fine-tuning | Not covered | — |

Dify sits above the gateway layer. Its problems are in retrieval and state, such as dropped results and stuck run records. LiteLLM sits between applications and providers. Its problems are in translation, such as 429s misreported as 503s, tool-call fields lost in streaming, and bytes-versus-string error bodies. The two don't compete. A Dify deployment could use LiteLLM as its model endpoint, so a LiteLLM regression can surface as a Dify problem.

## 6. Trend Signals

1. **Silent failures are the main risk.**
   - Score thresholds can drop every retrieval hit ([#47988](https://github.com/langgenius/dify/issues/47988), [#48019](https://github.com/langgenius/dify/issues/48019)).
   - Workflow runs can stay "running" after completion ([PR #44938](https://github.com/langgenius/dify/pull/44938)).
   - Logprobs can persist after message logging is turned off ([PR #57227](https://github.com/BerriAI/litellm/pull/57227)).
2. **Billing correctness is a top concern at the gateway.** Today's items include duplicate batch billing ([#56838](https://github.com/BerriAI/litellm/issues/56838)), a Vertex batch that was never billed ([PR #56569](https://github.com/BerriAI/litellm/pull/56569)), and region pricing ([#57248](https://github.com/BerriAI/litellm/pull/57248)).
3. **Guardrail coverage lags modality growth.** Model Armor didn't scan image-edit and video prompts ([PR #57225](https://github.com/BerriAI/litellm/pull/57225)). Multimodal and 3D endpoints are arriving faster than policy checks.
4. **Gateways need release tracks.** LiteLLM runs main and LTS lines, and many open bugs come from v1.95–v1.108. Pin deliberately and check the issue's version before upgrading.
5. **Agent features are early.** Dify's Agent V2 items are proposals or unresolved ([#47023](https://github.com/langgenius/dify/issues/48023), [#41377](https://github.com/langgenius/dify/issues/41377)), and the chatflow Agent variable bug is open ([#47530](https://github.com/langgenius/dify/issues/47530)).

**What application and agent developers should do:**
- Don't rely on status codes alone for retry or backoff on streamed Gemini calls until [#57216](https://github.com/BerriAI/litellm/pull/57216) lands.
- Test retrieval with score thresholds disabled on MyScale, Relyt and ClickZetta.
- Verify that streamed tool-call `id` and `function.name` survive the gateway ([#39796](https://github.com/BerriAI/litellm/issues/39796)).
- Reconcile spend rows for polled batches.
- Plan for the `provider_models.position` migration ([#48064](https://github.com/langgenius/dify/pull/48064)) and a gunicorn 26→27 staging check ([#46467](https://github.com/langgenius/dify/pull/46467)) if you track Dify `main`.

**Correction:** In section 5 and section 3 I linked Dify's [#48064](https://github.com/langgenius/dify/pull/48064) once to the LiteLLM repo, and in section 6 I linked Dify's Agent V2 proposal as #47023. The correct number is [#48023](https://github.com/langgenius/dify/issues/48023). Please use the Dify URLs and #48023.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest — 2026-12-09

Source: [langgenius/dify](https://github.com/langgenius/dify). Window: last 24h. There were no new releases, 16 issues updated, and 122 PRs updated (the top 20 by comment count were provided).

## 1. Today's Highlights

There was no release today. Activity centered on RAG and vector-store correctness, with several fresh bug reports that have fix PRs in flight. The bugs cover Markdown ingestion, score thresholds in vector backends, and Q&A chunk ordering. On the platform side, Graphon (the workflow engine) was pinned to a new immutable commit ([PR #48066](https://github.com/langgenius/dify/pull/48066)). A large KnowledgeFS controller refactor also continues ([PR #48014](https://github.com/langgenius/dify/pull/48014)).

## 2. Releases & Breaking Changes

No releases in the last 24h.

Items worth tracking:
- **Graphon pin:** [PR #48066](https://github.com/langgenius/dify/pull/48066) pins Graphon to merge `804a0a5…`. The distribution version stays at `0.9.0`. It includes complete response-filter pause/resume support (graphon#412) and child-reply completion when outer values are missing. If you run from `main`, expect workflow pause/resume behavior to change.
- **Schema change (open PR):** [PR #48064](https://github.com/langgenius/dify/pull/48064) adds a nullable `provider_models.position` column, with a migration. It lets workspace admins order custom models. This is a migration to plan for once it merges.
- **API addition (open PR):** [PR #45322](https://github.com/langgenius/dify/pull/45322) adds an `availability` query parameter (`all`, `available`, `unavailable`) to `GET /console/api/datasets`. The default behavior is unchanged.

## 3. New Model & Hardware Support

Nothing landed today.

- [PR #48064](https://github.com/langgenius/dify/pull/48064) is not new model support. It adds ordering of custom models per model type in provider settings and selectors.
- [Issue #47988](https://github.com/langgenius/dify/issues/47988) and [Issue #48019](https://github.com/langgenius/dify/issues/48019) touch vector backends (MyScale, Relyt, ClickZetta). They are correctness bugs, covered in section 5.

## 4. Performance & Optimization

No benchmark numbers were reported. Related items:
- **Prompt-cache efficiency:** [Issue #46425](https://github.com/langgenius/dify/issues/46425) reports that in basic-mode chat, retrieved knowledge context is rendered before the app's instructions. This prevents provider prompt-cache hits for knowledge-base conversations. It is an enhancement request with no fix PR yet, and it is marked `no-issue-activity`.
- **Agent run cost:** [Issue #48023](https://github.com/langgenius/dify/issues/48023) proposes a minimal harness profile for Agent V2 to make runs cheaper and simpler. It is a proposal only.
- **Observability:** [PR #46693](https://github.com/langgenius/dify/pull/46693) adds standalone CPython GC metrics via OTel. It is useful for diagnosing memory and latency in API workers.
- **Dependency bumps:** Dependabot PRs are open for OpenTelemetry ([#47898](https://github.com/langgenius/dify/pull/47898)), storage ([#47899](https://github.com/langgenius/dify/pull/47899)), database ([#47901](https://github.com/langgenius/dify/pull/47901)), and gunicorn 26→27 ([#46467](https://github.com/langgenius/dify/pull/46467)). The gunicorn major bump deserves a staging check.

## 5. Stability & Regressions

Ranked by impact, most severe first:

1. **Workflow run can stay "running" after completion.** If the final status write fails (failover, pooler restart, statement timeout), the answer reaches the user but the run record is never finalized. Fix PR: [#44938](https://github.com/langgenius/dify/pull/44938), which retries the terminal write. It is open and has been pending since October.
2. **Score-threshold bugs silently drop retrieval results.**
   - [Issue #47988](https://github.com/langgenius/dify/issues/47988): MyScale and Relyt return no score, so any threshold drops every hit. No fix PR was listed.
   - [Issue #48019](https://github.com/langgenius/dify/issues/48019): the ClickZetta SQL filter disagrees with the reported score, so L2 drops relevant chunks. No fix PR was listed.
3. **New Agent can't pass variables in chatflow.** [Issue #47530](https://github.com/langgenius/dify/issues/47530) is a bug report with no fix PR listed.
4. **Markdown import misses headings after list-contained fenced code.** [Issue #48059](https://github.com/langgenius/dify/issues/48059) has a fix in [PR #48063](https://github.com/langgenius/dify/pull/48063).
5. **Q&A chunk mode saves segments in model-completion order, not document order.** [Issue #48028](https://github.com/langgenius/dify/issues/48028) has no fix PR listed.
6. **Jina Reader sub-page crawl returns 404.** [Issue #47689](https://github.com/langgenius/dify/issues/47689) is caused by a hard-coded adaptive crawl endpoint. No fix PR was listed.
7. **Device authorization redirect.** [Issue #48013](https://github.com/langgenius/dify/issues/48013): after password sign-in from `/device`, the user lands on the default page instead of returning to `/device`.
8. **`difyctl install skills` path bug.** [Issue #47996](https://github.com/langgenius/dify/issues/47996) reports that quoted home-relative paths are written under the working directory.
9. **CI flakiness.** [Issue #47434](https://github.com/langgenius/dify/issues/47434) tracks flaky tests that remove PRs from the merge queue.

Cleanup work is also in flight. [Issue #48050](https://github.com/langgenius/dify/issues/48050) is a good-first-issue for duplicate-code detection (`jscpd`), and [PR #48065](https://github.com/langgenius/dify/pull/48065) deduplicates the chatbot response converters.

## 6. What This Means for Application Developers

- **Don't rely on score thresholds with MyScale, Relyt, or ClickZetta.** Until the fixes land, a threshold may return zero results (MyScale and Relyt) or drop relevant chunks (ClickZetta with L2). Test retrieval with the threshold disabled first.
- **Check your Markdown ingestion.** If your docs have fenced code inside list items, headings may be missed ([#48059](https://github.com/langgenius/dify/issues/48059)). Re-index after [#48063](https://github.com/langgenius/dify/pull/48063) ships.
- **Q&A chunk order is not stable.** Don't assume generated Q&A segments follow document order ([#48028](https://github.com/langgenius/dify/issues/48028)).
- **Chatflow agents:** if you use the new Agent node in a chatflow, verify variable passing before shipping ([#47530](https://github.com/langgenius/dify/issues/47530)).
- **Workflow status reliability:** monitor for runs stuck in `running` on databases with failover or pooler restarts. [PR #44938](https://github.com/langgenius/dify/pull/44938) addresses this.
- **Agent roadmap:** open requests in this area are Workspace Skills authoring via the agent CLI ([#41377](https://github.com/langgenius/dify/issues/41377)), carrying workspace data across re-publishes ([#41378](https://github.com/langgenius/dify/issues/41378)), and plugin backwards invocation for knowledge-base operations ([#46637](https://github.com/langgenius/dify/issues/46637)). They are all unresolved, so don't build on them yet.
- **Self-hosters:** watch for the `provider_models.position` migration ([#48064](https://github.com/langgenius/dify/pull/48064)) and the Graphon pin ([#48066](https://github.com/langgenius/dify/pull/48066)) when tracking `main`.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-09

## 1. Today's Highlights
Two releases shipped: **v1.112.3** on the main line and **v1.108.27** on the LTS track. PR activity is heavy (500 PRs updated in 24h). It is mostly cost/pricing corrections, guardrail coverage gaps (Model Armor, logprobs redaction) and streaming/exception-mapping fixes. The most important open bugs involve streamed error bodies arriving as bytes (which misclassifies Gemini 429s as 503s) and duplicate billing of unmanaged batches (closed).

## 2. Releases & Breaking Changes
- **v1.112.3**: main release. The release notes shown only cover the cosign verification step (`ghcr.io/berriai/litellm:v1.112.3`). I can't see the changelog, so check the release page for details.
- **v1.108.27 (LTS)**: the `lts` image tag (`ghcr.io/berriai/litellm:lts`) now points here. Backports continue, for example [PR #56569](https://github.com/BerriAI/litellm/pull/56569) (Vertex batch billing, targeting `lts/1.108.x`).
- **Migration caveat**: [PR #57148](https://github.com/BerriAI/litellm/pull/57148) (MCP passthrough usage attribution) warns that older replicas fail to start when the new grant setting is enabled. If it merges, upgrade all replicas before enabling it.

## 3. New Model & Hardware Support
- **Hyperbolic**: [PR #56894](https://github.com/BerriAI/litellm/pull/56894) moves the default host from the decommissioned `api.hyperbolic.xyz/v1` to `api.hyperbolic.ai/inference/v1` and adds 10 model IDs to the cost map. Without it, requests that don't set `api_base` return 404.
- **Alibaba Model Studio / Tencent TokenHub**: [PR #57248](https://github.com/BerriAI/litellm/pull/57248) bills by endpoint region instead of always using Singapore prices, and adds missing current models.
- **Inference.net**: new provider and cost map rows in [PR #54787](https://github.com/BerriAI/litellm/pull/54787).
- **Soniox**: native realtime WebSocket support with virtual-key auth, budget checks and spend tagging in [PR #57047](https://github.com/BerriAI/litellm/pull/57047).
- **Gemini 3+**: [PR #57113](https://github.com/BerriAI/litellm/pull/57113) maps image `detail: "original"` to ultra-high resolution. Codex and other OpenAI clients send this value.
- **3D generation**: [PR #57246](https://github.com/BerriAI/litellm/pull/57246) hardens the open 3D PR (#57089). It refuses unpriced jobs, counts jobs against deployment RPM, encrypts job IDs and caps downloads.
- **Amazon Ergo (Bedrock Converse)**: [#55752](https://github.com/BerriAI/litellm/issues/55752) (closed) reported that `reasoning_effort` was ignored.

## 4. Performance & Optimization
There are no benchmarks today. Relevant items:
- [PR #55879](https://github.com/BerriAI/litellm/pull/55879) paginates aggregated daily activity by date. Its description says Global Usage took 118 seconds in an A/B test, and the new pagination lets dense date ranges finish where the old request times out.
- [#53120](https://github.com/BerriAI/litellm/issues/53120) (open) measures Vertex Gemini image requests holding about 7–9× the image size in proxy memory per in-flight request on v1.108.0. This is a capacity-planning concern.
- [#26193](https://github.com/BerriAI/litellm/issues/26193) (closed) reported `tiktoken.encode()` on the event loop blocking liveness probes and killing pods.

## 5. Stability & Regressions
Ranked by severity:

1. **Security and data exposure**
   - [#40217](https://github.com/BerriAI/litellm/issues/40217) (open): 401 responses echo the stored key hash, and 403 responses disclose the key's full model allowlist.
   - [#40124](https://github.com/BerriAI/litellm/issues/40124) (open): a cached `UserAPIKeyAuth` leaks `parent_otel_span` across concurrent requests that share a key. This can cross-wire trace IDs when `forward_traceparent_to_llm_provider` is on.
   - Guardrail gaps:
     - [PR #57225](https://github.com/BerriAI/litellm/pull/57225): Model Armor didn't scan prompts on image edit and video requests.
     - [PR #57227](https://github.com/BerriAI/litellm/pull/57227): logprobs were left in logged responses when message logging was off.
2. **Billing correctness**
   - [#56838](https://github.com/BerriAI/litellm/issues/56838) (closed): an unmanaged batch was billed again on every retrieve once the cost poller had billed it.
   - [PR #56569](https://github.com/BerriAI/litellm/pull/56569): a finished Vertex batch retrieved without a model crashed pricing and was never billed.
3. **Error handling and routing**
   - [#57133](https://github.com/BerriAI/litellm/issues/57133) (open): streamed error bodies reach exception mapping as bytes, so a Gemini 503 wrapping a 429 is reported as 503. The fix is [PR #57216](https://github.com/BerriAI/litellm/pull/57216).
   - [#42757](https://github.com/BerriAI/litellm/issues/42757) (open): a failure inside `fetch_stream()` for Gemini/Vertex skips the failure callbacks and the cooldown.
   - [#33032](https://github.com/BerriAI/litellm/issues/33032) (open): `lowest_tpm_rpm` routing excludes a deployment one request before its RPM limit.
   - [PR #57201](https://github.com/BerriAI/litellm/pull/57201): a truthy non-bool `cancel_on_disconnect` value (for example `1` from an env var) didn't stop reading a cut `/v1/responses` stream for up to 10 minutes.
4. **Streaming translation**
   - [#39796](https://github.com/BerriAI/litellm/issues/39796) (open): the re-chunker drops `tool_calls[].id` and `function.name` when upstream sends a full tool call in one delta.
   - [#36262](https://github.com/BerriAI/litellm/issues/36262) (open): Anthropic streaming `tool_use` is lost before internal tool-call chunks on v1.95.0.
   - [#56949](https://github.com/BerriAI/litellm/issues/56949) (open): the Responses→Chat bridge emits a final chunk without `role` when no content was streamed.
5. **Resource leaks**
   - [#46657](https://github.com/BerriAI/litellm/issues/46657) (closed): cancelling an in-flight stdio MCP `tools/call` pins the event loop at 100% CPU and leaks the server process.
   - [PR #57245](https://github.com/BerriAI/litellm/pull/57245): `DockerSandbox` leaks docker subprocesses when cancelled.
6. **Other, mostly closed**
   - [#56821](https://github.com/BerriAI/litellm/issues/56821): `/v1/search` returned 500 `Stream consumed` for form-encoded content types.
   - [#56720](https://github.com/BerriAI/litellm/issues/56720): Fireworks rerank rewrote deployment paths.
   - [#56726](https://github.com/BerriAI/litellm/issues/56726): RunwayML sent invalid `ratio` values.
   - [#56724](https://github.com/BerriAI/litellm/issues/56724): MiniMax TTS auth and rate-limit errors surfaced as 500.
   - [PR #57247](https://github.com/BerriAI/litellm/pull/57247): fixes `MaxBudgetPerSessionHandler` not reading `session_id` and `agent_id` from `litellm_metadata`.
   - [PR #57219](https://github.com/BerriAI/litellm/pull/57219): fixes A2A chat completions timing out at 600s when the native route allows 6000s.

## 6. What This Means for Application Developers
- **Streaming tool calls**: if you proxy to OpenAI-compatible upstreams, check that tool call `id` and `function.name` survive streaming (#39796). The Responses bridge may also omit `delta.role` on empty responses (#56949).
- **Retry and fallback logic**: on streaming calls to Gemini, a quota 429 may be reported as 503 until #57216 lands. Don't rely on status code alone for backoff.
- **Batch billing**: if you use `track_unmanaged_batch_cost`, verify spend rows for polled batches. Duplicate billing was reported (#56838, closed), so confirm which version includes the fix.
- **Privacy and guardrails**: redaction and Model Armor have coverage gaps (#57227, #57225). Don't assume `message logging off` removes logprobs, or that image edit and video prompts are scanned, on current versions.
- **Cost accuracy**: teams on Model Studio, TokenHub or Hyperbolic should watch for #57248 and #56894.
- **Choosing a track**: LTS users get `lts` → v1.108.27. Many reports above come from v1.95–v1.108, so check your version against the issue before upgrading.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*