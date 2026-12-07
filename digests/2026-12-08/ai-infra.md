# AI Infrastructure Digest 2026-12-08

> Generated: 2026-12-07 20:27 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Report, 2026-12-08

**Scope:** The input covers only **Dify** (LLM app platform) and **LiteLLM** (LLM gateway). It has no digests for inference engines (vLLM, SGLang, llama.cpp, Ollama) or fine-tuning projects (Unsloth). Sections 3 and 4 are therefore thin, and I haven't filled the gaps with outside claims.

## 1. Ecosystem Overview

Today's activity sits at the application and gateway layers, not the serving-kernel layer. Neither project shipped a release in 24 hours. Most of the work is correctness hardening: provider-parameter fidelity, cost-map accuracy, key and prefix isolation, and MCP reliability. MCP is a shared pain point, with hang and cancellation bugs in both projects. Pricing rows are changing quickly, with new GLM, Fal, Runway and Friendli entries on LiteLLM. Operators need to treat silent behaviour drift, such as dropped parameters, mis-billed images and ignored key prefixes, as the main risk.

## 2. Activity Comparison

The digests give no totals. These counts are the unique issues and PRs cited in each digest, so they measure what each digest highlights, not full volume.

| Project | Issues cited | PRs cited | Release (24h) | Breaking-flagged |
|---|---|---|---|---|
| Dify | 19 | 13 | None | None flagged (Redis prefix fix #47987 is a likely behaviour change) |
| LiteLLM | 26 | 17 | None | 3 PRs (#56912, #56927, #56555) |

- **Fix coverage:** Dify pairs most headline bugs with an open fix PR. LiteLLM has more unresolved long-tail issues, including #26672 (22 comments) and many items from 2025 and early 2026.
- **Open versus closed:** Several items are closed or stale in the data, so don't read the counts as open backlog.

## 3. Model Support Race

The data can't rank these two against each other, because their roles differ.

- **LiteLLM is clearly ahead on model breadth.**
  - It adds GLM 5.4 on Bedrock (#56836) and Fal Happy Wan video rows with a 50% promo rate (#56951).
  - It adds OVHcloud Qwen3-Embedding-8B (#56914).
  - It adds two OpenAI-compatible providers, Kado (#56226) and BlockRun (#53695).
  - Requests are open for Sarvam AI STT/TTS (#52452) and a native DeepSeek V4 Flash Responses API (#35648).
- **Dify shipped no new model support.** Its model-adjacent work is vector-DB breadth: Aerospike (#46521) and pluggable out-of-tree retrieval methods (#46530). Its stop-reason mapping for Anthropic models is wrong (#47896).
- **No architecture or hardware news:** The data has nothing on new model architectures or accelerators.

## 4. Performance Frontier

The data has nothing on KV cache, batching, quantization, distributed serving or kernels. The visible effort is in the gateway and application layers.

- **Proxy throughput (LiteLLM):** #56532 reports median latency of 1.68 s on v1.112.1 against 1.01 s on v1.110.3. The test uses a mock upstream fixed at 1.0 s, one worker and 60 req/s. At 30 req/s the versions match, which suggests a saturation or queueing regression. There is no fix PR yet.
- **Regex complexity (Dify):** #47979 reports seconds to minutes spent in the URL/email cleaner. #47980 makes email removal linear-time. The data gives no benchmarks.
- **Connection holding (Dify):** PRs #46355 and #46374 release DB sessions before slow retrieval and LLM calls. The tests, #46381 and #46413, are still open.
- **Memory growth (Dify):** #47827 reports growth on ECS with v1.18.0. There is no root cause yet.
- **Streaming (LiteLLM):** #38926 (closed, stale) reports tool-call arguments arriving in one burst at the end of the stream.

## 5. Layer Positioning

| Layer | Dify | LiteLLM |
|---|---|---|
| Role | Application and workflow platform: RAG, agents, MCP, evaluation | Provider-abstraction gateway and proxy |
| What it owns | Knowledge ingestion, vector backends, workflow nodes, Redis/DB state | Provider translation, cost map, budgets, auth, routing, MCP gateway |
| Typical failure | Corrupted or empty retrieval (#47925, #47988), state isolation (#47986) | Dropped parameters, mis-billing, budget bypass (#26672), header leak (#32202) |
| Model dependency | Consumes models through providers | Normalizes dozens of providers |

- **Neither project is a serving engine, local runtime or training framework.**
- **Overlap:** Both host MCP and agent surfaces, and both have problems there.
- **Dependency direction:** Dify typically sits above a gateway like LiteLLM. A gateway bug such as a dropped `reasoning_effort` or a wrong cost can pass through to Dify-built apps.

## 6. Trend Signals

1. **Parameter fidelity is the main gateway quality gap.** LiteLLM has silent drops or malformed payloads for Mistral, OVHcloud, DeepInfra, Groq, Perplexity and Bedrock. The Mistral TTS fix is flagged breaking because behaviour will change once the dropped options are sent.
2. **Cost correctness is now a release-level concern.** Runway images were billed at a flat $0.05, a Vertex batch was recorded at no cost, and image settings were missing from cache keys. All three fixes are in flight.
3. **MCP is maturing slowly.** Both projects report hangs, cancellation leaks or auth gaps: LiteLLM #46657, #46664 and #52235, and Dify #47962.
4. **Isolation and security hygiene:** Dify's Redis prefix gaps (#47986) and tenant key rotation proposal (#47965) match LiteLLM's budget bypass and header forwarding issues. Multi-tenant controls are weaker than the docs imply.
5. **Gateway-level governance is growing.** LiteLLM PR #56927 binds stored Responses to the user, team and upstream collection. PR #56555 delegates team MCP, Skills Hub and A2A access to Moyai.

**What to watch**
- **Budgets:** Don't rely on `max_budget` alone for hard caps (#26672). Add provider-side limits or alerts.
- **Upgrades:** Load-test near saturation before moving LiteLLM from v1.110.x to v1.112.x. Reconcile spend reports after cost-map changes.
- **Pass-through configs:** Audit `forward_headers: true` for leaked `Authorization` headers.
- **Dify retrieval:** Avoid score thresholds on MyScale and Relyt (#47988). Avoid the URL/email cleaner on CJK content (#47925) and on untrusted long input (#47979).
- **Dify Redis:** Expect key migration or a cache cold-start once #47987 merges.
- **MCP clients:** Use client-side timeouts on SSE (#47962). Don't cancel stdio calls on production proxies until PR #56916 lands.
- **Data gap:** Add vLLM, SGLang, llama.cpp, Ollama and Unsloth digests before drawing conclusions on model support and performance.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest — 2026-12-08

## 1. Today's Highlights
No release shipped in the last 24h. Activity centered on bug reports in the RAG/knowledge pipeline (text cleaner, MyScale/Relyt scoring), Redis key-prefix isolation, and MCP SSE error handling. Each of these already has a fix PR open. On the web side, a large `ahooks` removal and lint-suppression burn-down landed (these PRs show as closed in the data).

## 2. Releases & Breaking Changes
No releases. Watch items:
- **Redis key prefix**: [#47986](https://github.com/langgenius/dify/issues/47986) reports that `RedisClientWrapper` ignores `REDIS_KEY_PREFIX` for `pipeline()`, `mget`, `scan_iter`, collection commands and binary keys. The fix, [#47987](https://github.com/langgenius/dify/pull/47987) (size:XL), prefixes these at the wrapper boundary. Deployments that share one Redis across environments and rely on the prefix should review it. Once it merges, keys written by those paths will move under the prefix, so plan for a possible migration or cache cold-start.
- **Frontend dependency removal**: [#47953](https://github.com/langgenius/dify/pull/47953) and [#47954](https://github.com/langgenius/dify/pull/47954) remove `ahooks` entirely, and [#47973](https://github.com/langgenius/dify/pull/47973) exports a new `@langgenius/dify-ui/use-timeout` subpath. These are internal to the web package. The data lists them as closed, so I can't tell from it whether they merged.

## 3. New Model & Hardware Support
Nothing landed. Related items:
- [#46521](https://github.com/langgenius/dify/issues/46521): request to add Aerospike as a vector DB.
- [#46530](https://github.com/langgenius/dify/issues/46530): request to let out-of-tree vector backends declare their retrieval methods.
- [#47880](https://github.com/langgenius/dify/pull/47880): test cleanup for the Vastbase vector backend, with no functional change.

## 4. Performance & Optimization
- [#47979](https://github.com/langgenius/dify/issues/47979): the "Delete all URLs and email addresses" cleaner takes seconds to minutes on long runs of letters, digits, dots or dashes. This is a regex backtracking problem. The fix is [#47980](https://github.com/langgenius/dify/pull/47980), which makes email removal linear-time. The data gives no benchmark numbers.
- Database connection handling in retrieval: [#46355](https://github.com/langgenius/dify/pull/46355) (release the retriever thread's DB connection before knowledge retrieval) and [#46374](https://github.com/langgenius/dify/pull/46374) (end the retrieval API's read transaction before retrieval) are both closed. Test PRs [#46381](https://github.com/langgenius/dify/pull/46381) and [#46413](https://github.com/langgenius/dify/pull/46413) are still open. The goal of this work is to avoid holding DB sessions during slow retrieval or LLM calls.
- [#47827](https://github.com/langgenius/dify/issues/47827): memory usage keeps growing in an ECS deployment on v1.18.0 (11 comments). There is no root cause or fix PR yet.

## 5. Stability & Regressions
Ranked by likely impact:
1. **Memory growth on ECS, v1.18.0**: [#47827](https://github.com/langgenius/dify/issues/47827). Open, no fix PR.
2. **Redis prefix bypass**: [#47986](https://github.com/langgenius/dify/issues/47986). It can cause cross-environment key collisions. Fix PR: [#47987](https://github.com/langgenius/dify/pull/47987).
3. **MCP SSE requests hang after the POST writer fails**: [#47962](https://github.com/langgenius/dify/issues/47962). Fix PR: [#47983](https://github.com/langgenius/dify/pull/47983), which propagates write failures to waiting requests.
4. **MyScale and Relyt return no score**: [#47988](https://github.com/langgenius/dify/issues/47988). Any score threshold drops every hit, so retrieval returns nothing. No fix PR yet.
5. **Direct Reply node in Loop/Iteration**: [#42547](https://github.com/langgenius/dify/issues/42547). It errors, stops after the first iteration and breaks streaming. It is long-standing and open.
6. **Text cleaner bugs**: [#47925](https://github.com/langgenius/dify/issues/47925) deletes CJK text that follows a URL, which can silently corrupt indexed content. [#47979](https://github.com/langgenius/dify/issues/47979) is the performance issue above.
7. **Evaluation judgment**: [#47941](https://github.com/langgenius/dify/issues/47941) fails with `EVAL_JUDGMENT_FAILED` when an integer metric is compared with a decimal threshold.
8. **dify-agent stop reasons**: [#47896](https://github.com/langgenius/dify/issues/47896) maps Anthropic `end_turn`, `max_tokens` and `refusal` to finish reason "error".
9. **Metadata filter prompt**: [#47894](https://github.com/langgenius/dify/issues/47894). The few-shot example answer is invalid JSON because of a trailing comma.
10. **UI and CI**:
    - [#47918](https://github.com/langgenius/dify/issues/47918): the Knowledge Pipeline minimap covers the Submit button (closed).
    - [#47915](https://github.com/langgenius/dify/issues/47915): E2E failure where the Agent v2 output editor never opens (closed).
    - [#47434](https://github.com/langgenius/dify/issues/47434): tracker for flaky tests that remove PRs from the merge queue.

Other maintenance:
- [#45748](https://github.com/langgenius/dify/pull/45748): don't abort plugin upgrades when marketplace telemetry fails.
- [#46434](https://github.com/langgenius/dify/pull/46434): Agent monitoring "Active Users" over-counts returning users.

## 6. What This Means for Application Developers
- **Redis**: if you set `REDIS_KEY_PREFIX` for multi-tenant or shared-Redis isolation, don't assume full coverage until #47987 merges.
- **Vector search**: if you use MyScale or Relyt, don't set a score threshold for now. Today it filters out every result (#47988).
- **Knowledge ingestion**: avoid the "remove all URLs and email addresses" cleaning option on CJK content (#47925) and on untrusted long inputs (#47979) until the fixes land.
- **MCP over SSE**: add client-side timeouts, because requests can hang when the POST writer fails (#47962).
- **Agent v2**: the open feature requests are persisting large MCP JSON results to sandbox files ([#46581](https://github.com/langgenius/dify/issues/46581)) and skill management APIs ([#46587](https://github.com/langgenius/dify/issues/46587)). Neither is available yet, so large tool outputs still go through context.
- **Longer term**: [#47965](https://github.com/langgenius/dify/issues/47965) proposes versioned tenant secret key storage for key rotation. [#47602](https://github.com/langgenius/dify/issues/47602) pilots spec-driven development with executable acceptance scenarios.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-08

## 1. Today's Highlights
No new releases in the last 24h. Activity is dominated by a wave of provider-parameter fixes (Perplexity, Mistral, OVHcloud, Groq, DeepInfra). A reported proxy throughput regression (v1.110.3 → v1.112.1) and several MCP stdio/toolset problems are the main stability items. Pricing and cost-map accuracy also got attention, with new Fal, Bedrock and Runway rows.

## 2. Releases & Breaking Changes
- No releases in the last 24h.
- Breaking-flagged PRs (`!`) in flight:
  - [PR #56912](https://github.com/BerriAI/litellm/pull/56912): Mistral TTS now sends documented options (expressiveness, phoneme hints, prompt cache key, watermarking). Previously these were silently dropped, so output and behaviour will change.
  - [PR #56927](https://github.com/BerriAI/litellm/pull/56927): Gateway binds stored Responses on shared aliases to the hosted user, team and upstream collection. Follow-up requests are now checked against that record.
  - [PR #56555](https://github.com/BerriAI/litellm/pull/56555): Gateway delegates team MCP, Skills Hub and A2A access to Moyai.

## 3. New Model & Hardware Support
- [PR #56836](https://github.com/BerriAI/litellm/pull/56836): Adds GLM 5.4 on Bedrock and repoints the Bedrock GLM latest alias to it. Also covers Fal, Friendli, DeepSeek and Perplexity cost rows, and dates the retiring Friendli GLM 5.2 and DeepSeek V4 Flash rows.
- [PR #56951](https://github.com/BerriAI/litellm/pull/56951): Adds Fal Happy Wan Prime video rows and applies the 50% Happy Wan promotional rate.
- [PR #56914](https://github.com/BerriAI/litellm/pull/56914): OVHcloud `Qwen3-Embedding-8B` is added to the cost map, and `dimensions` is now forwarded. This fixes [#56709](https://github.com/BerriAI/litellm/issues/56709).
- New providers: [Kado, PR #56226](https://github.com/BerriAI/litellm/pull/56226) and [BlockRun, PR #53695](https://github.com/BerriAI/litellm/pull/53695), both OpenAI-compatible.
- Requested: [native Sarvam AI STT/TTS (Saaras/Bulbul), #52452](https://github.com/BerriAI/litellm/issues/52452) and [native DeepSeek V4 Flash Responses API, #35648](https://github.com/BerriAI/litellm/issues/35648).
- [PR #56948](https://github.com/BerriAI/litellm/pull/56948): The Databricks Amazon Ergo 1.0 row was closed.

## 4. Performance & Optimization
- [#56532](https://github.com/BerriAI/litellm/issues/56532) (open): Proxy throughput regression. With a mock upstream that takes exactly 1.0 s, one worker and 60 req/s, median latency rose from 1.01 s on v1.110.3 to 1.68 s on v1.112.1. At 30 req/s the two versions match, which points to a saturation or queueing change. No fix PR yet.
- [#38926](https://github.com/BerriAI/litellm/issues/38926) (closed, stale): With `stream_options.include_usage=true`, tool-call arguments arrive as one burst at the end of the stream.
- [#56953](https://github.com/BerriAI/litellm/pull/56953): Test-only change that drains queued logs before the stream TTFT test counts successes.

## 5. Stability & Regressions
Ranked by severity:
1. **Budget enforcement bypass** ([#26672](https://github.com/BerriAI/litellm/issues/26672), open, 22 comments): On v1.82.3, key and user `max_budget` are not enforced once spend exceeds the limit. This is the most-discussed open issue. No fix PR was visible in today's data.
2. **MCP stdio cancellation** ([#46657](https://github.com/BerriAI/litellm/issues/46657)): Cancelling a handler during an in-flight stdio `tools/call` pins the event loop at 100% CPU and leaks the server process. A fix is open in [PR #56916](https://github.com/BerriAI/litellm/pull/56916).
3. **Header forwarding / key leak** ([#32202](https://github.com/BerriAI/litellm/issues/32202), closed): `pass_through_endpoints` with `forward_headers: true` forwards the proxy `Authorization` upstream, contrary to the docs.
4. **MCP auth and hangs**:
   - [#46664](https://github.com/BerriAI/litellm/issues/46664): BYOK and static-auth MCP `tools/list` rejects per-request `x-mcp-{alias}-authorization` credentials.
   - [#52235](https://github.com/BerriAI/litellm/issues/52235): The MCP Toolset endpoint hangs on `tools/list` after a successful init (1.109.1).
5. **`/v1/search` crash** ([#56821](https://github.com/BerriAI/litellm/issues/56821)): Returns 500 `Stream consumed` when the Content-Type is form-encoded.
6. **Billing and caching correctness**:
   - [#56850](https://github.com/BerriAI/litellm/issues/56850): A client disconnect on `/v1/messages` through the Bedrock Converse adapter bills a cache-blind estimate.
   - [PR #56946](https://github.com/BerriAI/litellm/pull/56946): Runway `gen4_image` was billed at $0.05 for every image, undercounting 1080p images by $0.03.
   - [PR #56887](https://github.com/BerriAI/litellm/pull/56887): Image settings were missing from cache keys, so a 2K request could be served a cached 1K image.
   - [PR #56923](https://github.com/BerriAI/litellm/pull/56923): Vertex batch retrieval by raw job id recorded no cost.
7. **Provider parameter bugs**:
   - Bedrock Converse drops `reasoning_effort` for non-Anthropic models such as Qwen3 ([#34105](https://github.com/BerriAI/litellm/issues/34105)).
   - Mistral transcription sends Python reprs ([#56733](https://github.com/BerriAI/litellm/issues/56733)).
   - Mistral TTS drops documented fields ([#56735](https://github.com/BerriAI/litellm/issues/56735), fix in PR #56912).
   - OVHcloud transcription drops `diarize` ([#56740](https://github.com/BerriAI/litellm/issues/56740)).
   - DeepInfra rejects `seed` and `logprobs` ([#56702](https://github.com/BerriAI/litellm/issues/56702)).
   - MiniMax TTS auth and rate-limit errors surface as 500 ([#56724](https://github.com/BerriAI/litellm/issues/56724)).
   - Stability sd3.5-medium and large-turbo render and bill as sd3.5-large ([#56717](https://github.com/BerriAI/litellm/issues/56717)).
   - Perplexity `base64_binary` embeddings come back as garbage ([#56713](https://github.com/BerriAI/litellm/issues/56713)). The fix in [PR #56904](https://github.com/BerriAI/litellm/pull/56904) is closed. Related: [PR #56889](https://github.com/BerriAI/litellm/pull/56889) stops forwarding `encoding_format=float`.
   - Groq `timestamp_granularities` is not forwarded ([PR #56907](https://github.com/BerriAI/litellm/pull/56907)).
8. **Observability and Responses API**:
   - [#36361](https://github.com/BerriAI/litellm/issues/36361): Langfuse OTEL drops output for streaming Responses calls.
   - [#40120](https://github.com/BerriAI/litellm/issues/40120): Container ownership is skipped on streaming `/v1/responses`.
   - [#35879](https://github.com/BerriAI/litellm/issues/35879): The Responses bridge does not fire for wildcard deployments.
   - [#40068](https://github.com/BerriAI/litellm/issues/40068): The Headroom guardrail leaves `stream_options` in the request, causing a DeepSeek 400.
   - [#44188](https://github.com/BerriAI/litellm/issues/44188) (closed): `websearch_interception` drops `allowed_domains` and `blocked_domains`.
9. **UI**: [#28164](https://github.com/BerriAI/litellm/issues/28164): Virtual key model aliases cannot be edited after creation.

## 6. What This Means for Application Developers
- **Budgets:** Do not rely on `max_budget` alone for hard spend caps, especially on older versions like v1.82.x. Add upstream provider limits or alerting as a backstop.
- **Upgrades:** If you run near saturation, load-test before moving from v1.110.x to v1.112.x ([#56532](https://github.com/BerriAI/litellm/issues/56532)).
- **MCP:** Avoid cancelling stdio tool calls on production proxies until [PR #56916](https://github.com/BerriAI/litellm/pull/56916) lands. For per-request MCP credentials, check the BYOK behaviour in [#46664](https://github.com/BerriAI/litellm/issues/46664).
- **Pass-through endpoints:** Audit `forward_headers: true` configs so the proxy `Authorization` header is not forwarded upstream ([#32202](https://github.com/BerriAI/litellm/issues/32202)).
- **Silent parameter drops:** Several providers (Mistral, OVHcloud, DeepInfra, Groq) ignore or reject documented parameters today. Verify the outgoing payload and expect behaviour to change when the fixes merge, especially the breaking Mistral TTS change.
- **Cost tracking:** Cost-map corrections are landing for Runway, Fal, Bedrock and others. Reconcile spend reports after upgrading. Cache keys will also change for image requests ([PR #56887](https://github.com/BerriAI/litellm/pull/56887)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*