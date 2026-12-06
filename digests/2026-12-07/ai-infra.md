# AI Infrastructure Digest 2026-12-07

> Generated: 2026-12-06 16:06 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Report: 2026-12-07

**Scope note:** Only Dify and LiteLLM digests were supplied. No data for inference engines (vLLM, SGLang), local runtimes (Ollama, llama.cpp) or fine-tuning frameworks (Unsloth) was included. Those layers are marked as not covered rather than inferred. Counts below are the items cited in each digest, not repository totals.

## 1. Ecosystem Overview
Today's activity sat in the application and gateway layers, not in model serving. Both projects are dealing with the cost of running agent workloads in production: rate limits, secret handling, streaming safety and prompt-cache behavior. LiteLLM is absorbing new providers quickly (StepFun, Modelry, OpenRouter Batches) while reporting a measurable throughput regression. Dify is spending effort on architectural refactors and retrieval correctness. Neither project had a stable release of note today. Reliability, security and cost accounting are now the main work, ahead of new features.

## 2. Activity Comparison

| Project | Issues cited | PRs cited | Release status |
|---|---|---|---|
| Dify | 11 (plus tracking issue #39993) | 8 (1 closed) | None in the last 24h |
| LiteLLM | 19 (4 closed) | 10 (2 closed) | `v1.114.0-dev.2` pre-release and `v1.108.26` LTS patch. Both have truncated notes, so no breaking changes are confirmed. |

- **Open fixes:** LiteLLM has open fix PRs for MCP stdio cancellation, duplicate `/v1/models` entries and a budget-test failure. Dify has fix PRs for Huawei Cloud CSS filtering and frontend pagination.
- **Unfixed items:** Neither digest lists a fix for the Dify secret leak (#47861), the Dify Agent 429 handling (#47788), the LiteLLM throughput regression (#56532) or LiteLLM spend-data loss (#34805, #35531).

## 3. Model Support Race
- **LiteLLM is clearly ahead on provider and model coverage:**
  - It adds StepFun with `stepfun/step-5`, including five `reasoning_effort` levels ([PR #56666](https://github.com/BerriAI/litellm/pull/56666)).
  - It adds Modelry, serving `deepseek-chat` and `deepseek-reasoner` ([PR #56674](https://github.com/BerriAI/litellm/pull/56674)).
  - OpenRouter Batches/Files ([PR #54910](https://github.com/BerriAI/litellm/pull/54910)) is open.
  - Sarvam STT/TTS ([#52452](https://github.com/BerriAI/litellm/issues/52452)) is a feature request.
  - DashScope Wan video has an async-status bug ([#56426](https://github.com/BerriAI/litellm/issues/56426)).
- **Dify landed no new model or hardware support.** It sits above inference backends. Its closest items are vector-store backends (Huawei Cloud CSS, Vastbase, ClickZetta).
- **Engines (vLLM, SGLang, llama.cpp):** Not covered, so the race for new architectures can't be assessed.
- **Takeaway:** Gateway-layer support increasingly means OpenAI-compatible JSON configuration, so a new provider costs little to add. Model-specific parameters such as reasoning-effort levels are where the differences remain.

## 4. Performance Frontier
- **Gateway overhead is the one quantified item.** Between LiteLLM v1.110.3 and v1.112.1, on a single worker at 60 req/s against a mock upstream with a fixed 1 s response:

  | Metric | v1.110.3 | v1.112.1 |
  |---|---|---|
  | Median latency | 1.01 s | 1.68 s |
  | Proxy overhead | ~0.01 s | ~0.67 s |

  At 30 req/s the two versions match, which points to a saturation or concurrency cliff ([#56532](https://github.com/BerriAI/litellm/issues/56532)).
- **Prompt caching** is the main optimization area at the gateway:
  - Vertex Claude cache reads were worse than Bedrock ([#56268](https://github.com/BerriAI/litellm/issues/56268), closed).
  - `/v1/messages` ordered `messages` before `system` and `tools`, causing cache misses in tool loops ([#50070](https://github.com/BerriAI/litellm/issues/50070), closed).
- **Smaller items:**
  - LiteLLM is moving blocking PyAudio I/O off the event loop ([PR #43712](https://github.com/BerriAI/litellm/pull/43712)).
  - Dify has an N+1 query pattern in console logs, with four feedback-count queries per row ([#47881](https://github.com/langgenius/dify/issues/47881)).
  - Dify's OpenSearch client has a hard-coded 10 s timeout that cold k-NN searches exceed ([#46750](https://github.com/langgenius/dify/issues/46750)).
  - Dify proposes CPython GC metrics through OTel ([#46732](https://github.com/langgenius/dify/issues/46732)).
- **Not covered:** KV cache, batching, quantization, distributed serving and kernels. No engine data was supplied, so no conclusions are drawn about them.

## 5. Layer Positioning

| Layer | Project | Role and today's signal |
|---|---|---|
| Application / workflow platform | Dify | Agent nodes, RAG pipelines, vector stores. Its failures are about state, filtering and secrets, for example the Agent child-call state fix ([PR #47716](https://github.com/langgenius/dify/pull/47716)) and the CSS filter bypass. |
| LLM gateway / proxy | LiteLLM | Provider translation, spend tracking, guardrails, MCP. Its failures are about translation fidelity, accounting and proxy throughput. |
| Serving engine, local runtime, fine-tuning | Not covered | No data supplied. |

- **A gap between the layers:** Dify delegates rate-limit handling and retries to whatever sits below it, and LiteLLM can provide that. Dify's Agent nodes fail on a 429 with no retry ([#47788](https://github.com/langgenius/dify/issues/47788)), so pairing the two is a sensible pattern. That only works if the gateway itself is stable.
- **The gateway is not yet a reliable accounting source.** LiteLLM's spend buffers are lost on shutdown or DB failure, so teams shouldn't treat it as the sole billing record.

## 6. Trend Signals
1. **Guardrails on streaming are an open design problem.** Two LiteLLM PRs ([#56627](https://github.com/BerriAI/litellm/pull/56627), [#50489](https://github.com/BerriAI/litellm/pull/50489)) address output leaking before moderation. Holding output until it is checked costs time to first token.
2. **Secrets in observability pipelines are a growing risk.** Dify's secret query is exported to OTel unredacted ([#47861](https://github.com/langgenius/dify/issues/47861)). Any team exporting traces should audit what its collector stores.
3. **Agent loops expose weak spots.** Missing 429 retries, cancelled MCP stdio calls that pin the CPU ([#46657](https://github.com/BerriAI/litellm/issues/46657)), and sibling-call state bugs all show up under agent workloads.
4. **Structured-output validation is the application's job for now.** Dify accepts truncated JSON at the token limit ([#47878](https://github.com/langgenius/dify/issues/47878)).
5. **Vendor pricing policy affects routing.** Mistral's 2026-12-01 change bills non-Vibe harnesses at 10x ([#56342](https://github.com/BerriAI/litellm/issues/56342)), which the gateway layer has to absorb.

**What to watch:**
- Pin LiteLLM to the LTS tag, and benchmark before moving past v1.110.3 under high single-worker concurrency.
- Add retry and backoff around Dify Agent nodes.
- Validate structured output downstream.
- Reconcile spend against provider billing.
- Track the fix PRs: [#56678](https://github.com/BerriAI/litellm/pull/56678) (MCP), [#56675](https://github.com/BerriAI/litellm/pull/56675) (`/v1/models`) and [#47888](https://github.com/langgenius/dify/pull/47888) (CSS filtering).
- Request vLLM, SGLang, Ollama and Unsloth digests to complete the serving and training view.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest: 2026-12-07

## 1. Today's Highlights
There were no releases in the last 24h. Activity centered on backend architecture refactors, flaky-CI cleanup in the web frontend, and a batch of bugs in retrieval and agent paths. The most operationally relevant reports are Agent nodes failing on provider 429s with no retry ([#47788](https://github.com/langgenius/dify/issues/47788)), structured output accepting truncated JSON ([#47878](https://github.com/langgenius/dify/issues/47878)), and a secret query leaking unredacted into OTel ([#47861](https://github.com/langgenius/dify/issues/47861)).

## 2. Releases & Breaking Changes
No releases today.

Two items are worth tracking for migration:
- **Backend architecture standard (#39993).** GareArc has two open refactors that replace existing services rather than wrap them: the knowledge pipeline DSL import/export ([PR #47834](https://github.com/langgenius/dify/pull/47834)) and the website crawl endpoints ([PR #47798](https://github.com/langgenius/dify/pull/47798)). The crawl PR replaces `WebsiteService`, so anyone patching or importing it internally should expect breakage.
- **Docker/config proposals, not merged.** These are Caddy as an alternative reverse proxy ([#46728](https://github.com/langgenius/dify/issues/46728)), the Rasket mail provider via `MAIL_TYPE=rasket` ([#46856](https://github.com/langgenius/dify/issues/46856)), and a configurable OpenSearch client timeout ([#46750](https://github.com/langgenius/dify/issues/46750)).

## 3. New Model & Hardware Support
Nothing landed today. Dify is an application platform that sits on top of inference backends, so this section is mostly not applicable. The closest items are vector-store backends:
- Huawei Cloud CSS retrieval is being fixed ([#47887](https://github.com/langgenius/dify/issues/47887) / [PR #47888](https://github.com/langgenius/dify/pull/47888)).
- Test hygiene on the Vastbase and ClickZetta backends ([PR #47880](https://github.com/langgenius/dify/pull/47880), [PR #47891](https://github.com/langgenius/dify/pull/47891)).

## 4. Performance & Optimization
No benchmark numbers were reported. In-progress items:
- **N+1 query pattern.** Console conversation logs issue four feedback-count queries per row ([#47881](https://github.com/langgenius/dify/issues/47881)). It's an open refactor request with no fix PR yet.
- **OpenSearch cold k-NN.** Searches hit a hard-coded `read timeout=10` on cold k-NN graphs, so the client timeout should be configurable ([#46750](https://github.com/langgenius/dify/issues/46750)).
- **Frontend pagination.** The infinite-scroll sentinel fix uses the latest intersection record instead of the first ([PR #47890](https://github.com/langgenius/dify/pull/47890)). A related PR replaced ahooks `useInfiniteScroll` in four lists, whose `reloadDeps` re-triggered `fetchNextPage` ([PR #47869](https://github.com/langgenius/dify/pull/47869), closed).
- **Observability.** A proposal adds standalone CPython GC metrics through the existing OTel collection ([#46732](https://github.com/langgenius/dify/issues/46732)).

## 5. Stability & Regressions
Ranked by severity:

1. **Secret leakage:** a knowledge-retrieval query bound to a `SecretSegment` is persisted in `NodeRunResult.inputs` and exported to OTel unredacted. It appears to follow from #45356 allowing secret segments as query sources. No fix PR was listed. ([#47861](https://github.com/langgenius/dify/issues/47861))
2. **Filter bypass:** Huawei Cloud CSS vector and full-text search ignore `document_ids_filter`, so metadata-filtered retrieval can return chunks from documents outside the selected set. Fix PR: [#47888](https://github.com/langgenius/dify/pull/47888). ([#47887](https://github.com/langgenius/dify/issues/47887))
3. **No retry on 429:** Agent and Agent V2 nodes fail on provider 429 with no retry or backoff. It has 5 comments and no linked fix. ([#47788](https://github.com/langgenius/dify/issues/47788))
4. **Truncated structured output:** the LLM node's structured output accepts JSON that was cut off at the output token limit. ([#47878](https://github.com/langgenius/dify/issues/47878))
5. **Diagnosability:** Service API quota and rate-limit errors are harder to diagnose than the console equivalents. ([#47873](https://github.com/langgenius/dify/issues/47873))
6. **CI flakiness:** the merge-queue tracking issue ([#47434](https://github.com/langgenius/dify/issues/47434)) records that #47889 was removed because the evaluation workflow picker timed out waiting for page two. Fix PR: [#47890](https://github.com/langgenius/dify/pull/47890).
7. **Agent child-call state (in progress):** [PR #47716](https://github.com/langgenius/dify/pull/47716) persists Composer delegation and child calls. It fixes a case where a sibling's completion could wrongly satisfy a parent Agent's wait.

## 6. What This Means for Application Developers
- **Add your own retry/backoff around Agent nodes.** Until #47788 is resolved, a provider 429 fails the node outright. Put rate-limit handling at the gateway layer (for example LiteLLM), or in workflow-level retry.
- **Validate structured output downstream.** Don't trust the LLM node's JSON when output may hit the token limit. Raise `max_tokens` or add a parse or validate step ([#47878](https://github.com/langgenius/dify/issues/47878)).
- **Avoid secret variables as knowledge-retrieval queries** if you export traces to OTel, until #47861 is fixed. Also check what your collector stores.
- **Don't rely on document-scoped filtering on Huawei Cloud CSS** until [#47888](https://github.com/langgenius/dify/pull/47888) merges. For multi-tenant or permissioned corpora, this could expose out-of-scope chunks.
- **Self-hosters on OpenSearch** should expect timeouts on cold indices and warm them up. The client timeout isn't configurable yet.
- **Plan for internal API changes** if you've patched `WebsiteService` or the RAG pipeline DSL import/export. Both are being rewritten as domain slices.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-07

## 1. Today's Highlights
Two releases shipped: `v1.114.0-dev.2` (pre-release) and `v1.108.26` (LTS patch). Most issue activity was on Claude/Vertex prompt-cache behavior, proxy `/v1/models` duplication, and a reported throughput regression between v1.110.3 and v1.112.1. A large unsolicited Rust-rewrite PR was opened and closed the same day.

## 2. Releases & Breaking Changes
- **v1.114.0-dev.2**: dev pre-release. The release notes in the data are truncated, so no change list is available. Images are cosign-signed (`ghcr.io/berriai/litellm:v1.114.0-dev.2`).
- **v1.108.26 (LTS)**: the `lts` tag (`ghcr.io/berriai/litellm:lts`) now points to this patch. Details are truncated, so no breaking changes are confirmed.
- No migration notes can be derived from the supplied data.

## 3. New Model & Hardware Support
- **StepFun provider and `stepfun/step-5`**: adds per-token pricing, context limits, and five `reasoning_effort` levels (low through max), via the JSON-configured OpenAI-compatible path. [PR #56666](https://github.com/BerriAI/litellm/pull/56666)
- **Modelry provider**: serves `deepseek-chat` and `deepseek-reasoner` through an OpenAI-compatible endpoint. [PR #56674](https://github.com/BerriAI/litellm/pull/56674)
- **OpenRouter Batches/Files API support**: open PR. [PR #54910](https://github.com/BerriAI/litellm/pull/54910)
- **Sarvam AI STT (Saaras) and TTS (Bulbul)**: feature request. [#52452](https://github.com/BerriAI/litellm/issues/52452)
- **DashScope Wan 2.7/3.0 video**: async task status retrieval fails because of the `X-DashScope-Async` header. [#56426](https://github.com/BerriAI/litellm/issues/56426)
- **Model lifecycle management** (successor models, deprecation headers): proposal. [#41668](https://github.com/BerriAI/litellm/issues/41668)

## 4. Performance & Optimization
- **Throughput regression, v1.110.3 → v1.112.1** ([#56532](https://github.com/BerriAI/litellm/issues/56532)): on one worker against a mock upstream with a fixed 1 s response, median latency at 60 req/s rose from 1.01 s to 1.68 s. Proxy overhead went from about 0.01 s to about 0.67 s. At 30 req/s the two versions match. No fix PR is listed.
- **Prompt-cache efficiency on Vertex Claude**:
  - [#56268](https://github.com/BerriAI/litellm/issues/56268) reports worse cache reads on `vertex_ai/` than on `bedrock/converse/`. It is closed.
  - [#50070](https://github.com/BerriAI/litellm/issues/50070) reports that `/v1/messages` sends `messages` before `system` and `tools`, causing cache misses on tool-loop rounds. It is closed.
- **vLLM per-request metrics**: they are dropped in streaming Chat Completions. Closed. [#56372](https://github.com/BerriAI/litellm/issues/56372)
- **Prompt compression**: single-line messages are not truncated. [#56003](https://github.com/BerriAI/litellm/issues/56003)
- **Audio streaming**: a PR moves blocking PyAudio reads and writes off the event loop. [PR #43712](https://github.com/BerriAI/litellm/pull/43712)

## 5. Stability & Regressions
Ranked by severity:
1. **MCP stdio cancellation pins the event loop at 100% CPU and leaks the server process.** A fix PR is open. [#46657](https://github.com/BerriAI/litellm/issues/46657), [PR #56678](https://github.com/BerriAI/litellm/pull/56678)
2. **Spend tracking loses data.** In-memory spend buffers are dropped on shutdown ([#34805](https://github.com/BerriAI/litellm/issues/34805)). The main spend queue also loses batches when DB writes fail ([#35531](https://github.com/BerriAI/litellm/issues/35531)). No fix PRs are listed.
3. **Guardrail streaming leaks.** Two open PRs target this: [PR #56627](https://github.com/BerriAI/litellm/pull/56627) holds streamed output until `apply_guardrail` moderates it, and [PR #50489](https://github.com/BerriAI/litellm/pull/50489) fixes redacted buffered stream content being released unredacted.
4. **Throughput regression** (see Section 4). [#56532](https://github.com/BerriAI/litellm/issues/56532)
5. **`/v1/models` returns duplicate entries** when deployments share a `model_name`. A fix PR is open. [#56669](https://github.com/BerriAI/litellm/issues/56669), [PR #56675](https://github.com/BerriAI/litellm/pull/56675)
6. **Provider translation bugs:**
   - `nvidia_nim` forwards `thinking_blocks` on `/v1/messages` replay and NVIDIA returns 422. [#56500](https://github.com/BerriAI/litellm/issues/56500)
   - Codestral FIM streaming drops the usage Mistral returns. [#56514](https://github.com/BerriAI/litellm/issues/56514)
   - Mistral pass-through is affected by the policy change on 2026-12-01 that bills non-Vibe harnesses at 10x. Closed. [#56342](https://github.com/BerriAI/litellm/issues/56342)
7. **Other open items:**
   - `POST /config/reload` returns 404. [#30772](https://github.com/BerriAI/litellm/issues/30772)
   - The Request Logs date filter treats local times as UTC. [#39979](https://github.com/BerriAI/litellm/issues/39979)
   - Two Headroom guardrails reject each other's `headroom_retrieve` calls. [#53728](https://github.com/BerriAI/litellm/issues/53728)
   - Models added via `/model/new` never reach a gateway-only process. [#39547](https://github.com/BerriAI/litellm/issues/39547)
8. **Test and CI:** the budget integration test has failed on scheduled main runs since budgets gained a `scopes` relation. A fix PR is open. [PR #56676](https://github.com/BerriAI/litellm/pull/56676)
9. **Rate-limit window rollover** left stale TPM counters. The PR is closed. [PR #41838](https://github.com/BerriAI/litellm/pull/41838)

## 6. What This Means for Application Developers
- **Pin production to the LTS tag or a stable version.** Treat `v1.114.0-dev.2` as non-production. If you are between v1.110.3 and v1.112.1 and run high-concurrency single-worker setups, benchmark before upgrading, or scale workers.
- **Don't rely on in-memory spend accounting for hard budgets.** Shutdowns and DB write failures can lose spend data. Reconcile against provider billing.
- **Streamed-output guardrails** are being tightened. Expect buffered streaming (higher time to first token) to become the default if [PR #56627](https://github.com/BerriAI/litellm/pull/56627) merges.
- **Claude Code and agent users:** check cache-read metrics on Vertex versus Bedrock. Expect `/v1/messages` fixes for `thinking_blocks` replay on NVIDIA NIM.
- **MCP stdio users:** avoid cancelling in-flight stdio tool calls until [PR #56678](https://github.com/BerriAI/litellm/pull/56678) lands.
- **Model-list consumers:** deduplicate `/v1/models` results client-side if you load-balance deployments under one `model_name`.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*