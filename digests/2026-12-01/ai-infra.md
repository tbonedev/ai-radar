# AI Infrastructure Digest 2026-12-01

> Generated: 2026-11-30 19:54 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Comparison, 2026-12-01

**Scope note:** Only two digests were supplied: Dify (an application and workflow platform) and LiteLLM (an LLM gateway). No inference-engine, local-runtime or fine-tuning digests (vLLM, SGLang, llama.cpp, Ollama, Unsloth) were included. Sections 3 and 4 therefore cover only what these two projects report, and I have not filled the gaps with outside knowledge.

## 1. Ecosystem Overview

Neither project shipped a release in the last 24h. Activity went to correctness fixes, not new capabilities. At the gateway layer, LiteLLM's work centers on provider-compatibility drift: Cohere v2 tool and thinking handling, Claude prompt-cache placement, and Gemini reasoning leaks. At the application layer, Dify's is on RAG ingestion integrity (markdown image corruption, chunk stripping) and workflow-state bugs. Cost and billing accuracy is a recurring concern in LiteLLM: prompt-cache cost, interrupted-stream billing, spend counters, and a closed unauthenticated spend-row growth issue. Both projects also run branch maintenance alongside mainline work: LiteLLM backports to `lts/1.108.x` and `stable/1.111.x`, and Dify has CI-hygiene and typing PRs.

## 2. Activity Comparison

Neither digest gives total issue counts, so the table uses only figures stated in or countable from the digests.

| Project | Issues | PRs | Release status |
|---|---|---|---|
| Dify | Not reported. About 17 individually cited, 4 of them closed. | Not reported. About 6 cited, including 2 competing fixes for #47491. | None in 24h. Users are on 1.17.1 and 1.18.0. |
| LiteLLM | Not reported. About 17 individually cited, 7 of them closed (#53787, #55103, #54436, #42689, #38121 and similar). | 498 updated, many of them backports. About 15 cited. | None in 24h. v1.111.2 is pending a revert, #55250. |

Both digests have more open fix PRs than merged work, so most of the activity is still in review.

## 3. Model Support Race

This section is thin because neither project is an inference engine.

- **LiteLLM is the only project with model-support news.** Cohere v2 now returns thinking content and reasoning-token counts (#55255, #55256). Cost-map gaps were closed for Azure AI (Microsoft-Decision-1.1 Data Zone pricing), Mistral Large 4 (cache-input pricing) and Vertex Claude (false deprecation dates). Two OpenAI-compatible providers are open as PRs: NEAR AI Cloud (#37583) and Bee by HEOSSI (#38042).
- **Dify landed no new models, backends or quantization formats.** The only related item is a request for easier per-node LLM swapping (#47454).
- **Who is ahead:** LiteLLM, because breadth of provider and model coverage is its core function. I can't make an architecture-level comparison, such as MoE, long-context or multimodal support, from these digests.

## 4. Performance Frontier

Neither digest reports benchmark numbers. The optimization work that is visible sits at the gateway and application layers, not in kernels, KV cache, batching, quantization or distributed serving.

- **Prompt-cache cost (LiteLLM):** #55228 and its LTS backport #55236 place the cache point at `index: -1` for bridged tool results. Codex and other `/v1/responses` clients reaching Claude then stop paying full price for earlier tool output on every turn. This is the clearest cost win in the set.
- **Routing (LiteLLM):** #54998 lets latency-routed sessions fall back to other deployments when a pinned one hits its TPM/RPM limit. Cross-worker accounting is deferred.
- **Billing accuracy (LiteLLM):** #54542 bills full provider-reported usage on interrupted streams.
- **Unexplained latency (LiteLLM):** #55154 reports 45–55 s TTFT for Inkling-2-Mini (Q8_K_XL) through the gateway, against under 5 s direct to the backend. No diagnosis yet, so this is the one item that could point to gateway overhead.
- **Concurrency (Dify):** #47184 does per-field merging with Loro CRDTs for collaborative editing. #47419 moves ToolManager to a scoped `Session(db.engine)`. #44896, a shared Redis lock for segment creation, was closed.

## 5. Layer Positioning

| Layer | Project | What today's activity shows |
|---|---|---|
| Application and workflow platform | Dify | Its failures are data-pipeline and state bugs: the KB cleaner, chunking, annotation import, iteration variables. It consumes models and doesn't serve them. |
| LLM gateway | LiteLLM | Its failures are protocol translation and accounting bugs: Cohere 422s, header passthrough, streamed tool-call arguments, spend counters. |
| Serving engine, local runtime, training/fine-tuning | None in this set | Not covered. |

Dify sits one layer above LiteLLM. A Dify deployment may route through a gateway like LiteLLM, so provider-compatibility and billing bugs in the gateway can show up as application-level symptoms. The digests don't confirm that any given deployment does this.

## 6. Trend Signals

1. **Cache-aware cost engineering is moving into gateways.** The cache-point placement fix for Claude shows that where the cache marker goes in bridged requests now has a measurable cost effect. Teams using Responses-API clients through a gateway should check their cache hit rates.
2. **Protocol translation is the main source of gateway bugs.** The open LiteLLM issues are mostly about one API shape mapped onto another: `/v1/messages` to Responses, Gemini reasoning into `output_text`, and per-tool `strict` into Cohere's `strict_tools`. Test your actual client and provider pairs, not just the gateway's compatibility claims.
3. **Spend integrity is a security and finance concern.** #42689 (unauthenticated spend-row growth, closed) and the open counter-reseeding issue #35538 mean budgets and spend logs shouldn't be treated as authoritative yet. Confirm that your version includes the #42689 fix.
4. **Packaging and startup are fragile on stable branches.** The Prisma 0.15 and Python 3.10 revert (#55250) and the admin UI no longer being committed (#55249) both affect deployment. Source-checkout users will need a UI build step.
5. **RAG preprocessing silently degrades retrieval.** Dify's URL-removal cleaner and `remove_leading_symbols` can corrupt chunks without raising errors. Inspect chunk output before trusting retrieval quality.
6. **Real-time collaboration is arriving in workflow tools.** Loro CRDT editing in Dify (#47184) is the early signal. Expect concurrency and merge semantics to become an operational topic.

**What agent and application developers should watch**

- **Cohere:** the fixes #55254 and #55257 for function-tool 422s.
- **Dify RAG:** the choice between fix PRs #47492 and #47493. Until one merges, consider leaving "Remove all URLs and email addresses" off.
- **Dify workflows:** don't rely on conversation variables set inside iterations (#43312). Pass values through iteration outputs.
- **Streaming clients:** test tool-call streaming with `include_usage` (#38926), and don't parse `difyctl --stream` line by line (#47481).
- **Header-dependent clients:** don't rely on `request-id` or `anthropic-beta` passing through non-streaming `/v1/messages` (#55035).

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest — 2026-12-01

Dify is a workflow and application platform rather than an inference engine, so the performance and hardware sections are mostly empty this period.

## 1. Today's Highlights

No release shipped in the last 24h. Activity was dominated by RAG ingestion correctness: the knowledge-base cleaner corrupts clickable markdown images, and two competing fix PRs were opened within hours of the report. Annotation CSV import and OpenSearch annotation deletion have bugs too. A large collaborative-editing PR (Loro CRDT) is also in flight.

## 2. Releases & Breaking Changes

None in the last 24h. Issues tagged 1.17.1 and 1.18.0 show current user-facing versions. #45355 tracks a dependency upgrade to Graphon 0.9.0 that adapts runtime contracts, so a runtime-contract change may reach a later release ([#45355](https://github.com/langgenius/dify/issues/45355)).

## 3. New Model & Hardware Support

No new models, backends or quantization formats landed.

- Enhancement request: make it easier to swap the LLM used in each workflow or chatflow node ([#47454](https://github.com/langgenius/dify/issues/47454)).
- The OpenSearch vector-store bug in section 5 is the only backend-specific item.

## 4. Performance & Optimization

No numbers were reported. Related work in progress:

- [#47419](https://github.com/langgenius/dify/pull/47419): ToolManager reads API tool providers through `Session(db.engine)` instead of the global `db.session`. This is part of the #45584 refactor.
- [#44896](https://github.com/langgenius/dify/pull/44896), now closed: it would have shared the segment-creation Redis lock between single and batch creation, to prevent concurrent writes to the same document.
- [#47184](https://github.com/langgenius/dify/pull/47184): collaboration edits merge per field, using Loro mergeable containers, with rooms gated by graph schema. Concurrent edits to different fields, reorders, inserts and deletes can then merge.

## 5. Stability & Regressions

Ranked by likely severity:

1. **Conversation variables set inside an iteration don't persist to the main flow.** This is a data-correctness bug in workflows (labels: cloud, 1.17.1). It has 6 comments and no fix PR was visible. [#43312](https://github.com/langgenius/dify/issues/43312)
2. **Knowledge-base cleaner corrupts `[![alt](img)](link)` when "Remove all URLs and email addresses" is on.** Two fix PRs are open: [#47493](https://github.com/langgenius/dify/pull/47493) and [#47492](https://github.com/langgenius/dify/pull/47492). Issue: [#47491](https://github.com/langgenius/dify/issues/47491).
   - #47493 protects images before links, preserves alt text and restores placeholders in reverse order.
   - #47492 is a smaller change that lets the link text contain nested brackets.
   - Maintainers need to pick one.
3. **1.18.0: indexing strips leading markdown or code syntax from chunks** via `remove_leading_symbols`. This can degrade retrieval quality. [#45526](https://github.com/langgenius/dify/issues/45526)
4. **OpenSearch `delete_by_metadata_field` never deletes**, so edited or deleted annotations stay in the index. [#47014](https://github.com/langgenius/dify/issues/47014)
5. **Annotation CSV import drops valid rows, or rejects files within the limit, when some rows have an empty question or answer.** Fix: [#47490](https://github.com/langgenius/dify/pull/47490), which counts only valid rows against the limit. Issue: [#47488](https://github.com/langgenius/dify/issues/47488).
6. **Plugin provider lists report daemon failures as invalid input.** This misleads debugging. [#46861](https://github.com/langgenius/dify/issues/46861)
7. **Agent-chat resends the answer at message end under output moderation.** This is a duplicate-output bug. Fix: [#47412](https://github.com/langgenius/dify/pull/47412). Issue: #47409.
8. **Smaller bugs:**
   - Code-node default error handling omits boolean outputs, which should default to `false` and `[]` ([#43300](https://github.com/langgenius/dify/issues/43300)).
   - Oversized workflow run time ranges pass validation but fail in threshold calculation ([#43247](https://github.com/langgenius/dify/issues/43247)).
   - Pagination reports 3 rows but returns 5 ([#47485](https://github.com/langgenius/dify/issues/47485)).
   - `difyctl --stream` splits one multi-line SSE event across stdout lines ([#47481](https://github.com/langgenius/dify/issues/47481)).
   - Required Number inputs reject `0` in workflow Test Run; fix in [#43241](https://github.com/langgenius/dify/pull/43241).

**Closed in this window**
- [#45724](https://github.com/langgenius/dify/issues/45724): external knowledge base with a NULL `retrieval_model` silently returned empty results.
- [#45638](https://github.com/langgenius/dify/issues/45638): a non-numeric metadata value caused a 500 for the whole knowledge base.
- [#43830](https://github.com/langgenius/dify/issues/43830): snippet-inserted nodes got hyphenated IDs that broke variable substitution.
- [#42292](https://github.com/langgenius/dify/issues/42292): image retrieval in the knowledge base retrieval node was broken.

## 6. What This Means for Application Developers

- **RAG pipelines:** If your documents contain clickable images or code blocks, check chunk output on 1.18.0. Consider leaving "Remove all URLs and email addresses" off until #47492 or #47493 merges.
- **Workflows:** Don't rely on conversation variables written inside iterations being visible downstream (#43312). Pass values through iteration outputs instead.
- **Annotations:** Bulk CSV imports with blank cells may drop rows, and stale annotations can linger on OpenSearch. Validate CSVs before importing.
- **Automation and CLI:** Don't parse `difyctl --stream` output line by line for multi-line SSE events (#47481).
- **Maintenance:** Heavy strict-pyrefly test-typing PRs (MindOfqc, many in `waiting-for-author`) and flaky-test tracking ([#47434](https://github.com/langgenius/dify/issues/47434)) are CI hygiene only, with no runtime impact. The `__new__` cleanup in #47479 is a good first issue.
- **Upcoming:** Real-time multi-user workflow editing (#47184), plugin permission migration to application services ([#46794](https://github.com/langgenius/dify/pull/46794)) and localized built-in emails ([#47468](https://github.com/langgenius/dify/issues/47468)) are all in the pipeline.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-01

## 1. Today's Highlights
No new release in the last 24h. Activity centers on a cluster of Cohere v2 fixes (tools, thinking content, reasoning tokens) and Responses-API prompt-cache fixes for Claude. A security-flavored issue about unauthenticated spend-row growth was closed. A stable-branch revert for Prisma/Python 3.10 startup is also in flight. Of 498 PRs updated, many are backports to `lts/1.108.x` and `stable/1.111.x`.

## 2. Releases & Breaking Changes
No releases today. Items to watch:
- **Stable 1.111.x revert (v1.111.2):** [PR #55250](https://github.com/BerriAI/litellm/pull/55250) reverts #50850 so a pip-installed proxy with a database starts again on Prisma 0.15 and Python 3.10. The trade-off is that the rare engine port race fixed by #50850 returns. It is the smaller alternative to backporting #54416.
- **Admin UI packaging:** [PR #55249](https://github.com/BerriAI/litellm/pull/55249) stops committing the built admin UI export. After it lands, running the proxy from a git checkout won't serve `/ui` until you run `litellm/ui/litellm-dashboard/build_ui.sh` or set `LITELLM_UI_PATH`. The PR's caveats also mention PyPI packaging, but the excerpt is cut off, so check the PR.

## 3. New Model & Hardware Support
- **Cohere v2 thinking/reasoning:** [PR #55255](https://github.com/BerriAI/litellm/pull/55255) and its twin [#55256](https://github.com/BerriAI/litellm/pull/55256) return Cohere's thinking content and reasoning-token counts. They also fix the 422 Cohere returned when a conversation containing thinking or tool calls was sent back.
- **Cost-map gaps:**
  - [#53787](https://github.com/BerriAI/litellm/issues/53787) (closed): `azure_ai/Microsoft-Decision-1.1` was missing US and EU Data Zone prices, so Global rates understated spend.
  - [#55103](https://github.com/BerriAI/litellm/issues/55103) (closed): Mistral Large 4 cache-input pricing was missing (about 10% of normal input cost).
  - [#54436](https://github.com/BerriAI/litellm/issues/54436) (closed): `vertex_ai` Claude rows stored "not sooner than" floors as `deprecation_date`, which produced false deprecation alerts.
- **New providers (open PRs):** [NEAR AI Cloud #37583](https://github.com/BerriAI/litellm/pull/37583) and [Bee by HEOSSI #38042](https://github.com/BerriAI/litellm/pull/38042), both OpenAI-compatible.
- **Feature request:** [#43670](https://github.com/BerriAI/litellm/issues/43670) asks for a `--providers` flag to load an OpenAI-like `providers.json` at startup.

## 4. Performance & Optimization
No benchmarks with concrete numbers today.
- **Prompt-cache cost:** [#55228](https://github.com/BerriAI/litellm/pull/55228), with the LTS backport [#55236](https://github.com/BerriAI/litellm/pull/55236), places the cache point at `index: -1` for bridged tool results. Codex and other `/v1/responses` clients reaching Claude no longer pay full price for earlier tool output on every turn.
- **Router:** [#54998](https://github.com/BerriAI/litellm/pull/54998) lets latency-routed sessions fall back to other deployments when a pinned one hits its TPM/RPM limit. Cross-worker usage accounting is deferred to a follow-up.
- **Billing accuracy:** [#54542](https://github.com/BerriAI/litellm/pull/54542) bills the full provider-reported usage on interrupted `/chat/completions` streams. Today only the tokens sent before the disconnect are counted.
- **Latency report:** [#55154](https://github.com/BerriAI/litellm/issues/55154) reports 45–55 s TTFT for Inkling-2-Mini (Q8_K_XL) through LiteLLM, against under 5 s when the same prompt goes directly to the backend's chat UI. The report has no diagnosis yet.

## 5. Stability & Regressions
Ranked by severity:
1. **Unauthenticated DB growth:** [#42689](https://github.com/BerriAI/litellm/issues/42689) (closed). A client with no valid key could create one spend row per distinct bearer token across `LiteLLM_SpendLogs`, `LiteLLM_DailyUserSpend` and `LiteLLM_DailyTeamSpend`. Check that your version includes the fix.
2. **Startup regression:** [#55250](https://github.com/BerriAI/litellm/pull/55250) (see above). [#38121](https://github.com/BerriAI/litellm/issues/38121) (closed) covers an initial Prisma failure that ignored `allow_requests_on_db_unavailable`, returned 401 and never recovered.
3. **Cohere v2 tools return 422:** every `/v1/responses` request with a function tool fails, as does any chat or `/v1/messages` request that sets per-tool `strict`. Fixes: [#55254](https://github.com/BerriAI/litellm/pull/55254) (main) and [#55257](https://github.com/BerriAI/litellm/pull/55257) (LTS), which send `strict_tools` instead.
4. **Spend-counter correctness:** [#35538](https://github.com/BerriAI/litellm/issues/35538) (open). Tag and model-access-group counters aren't reseeded from durable spend, so cached values can be wrong in either direction. No fix PR is listed.
5. **Gateway correctness bugs (open, no linked fix PR):**
   - [#47951](https://github.com/BerriAI/litellm/issues/47951): `/v1/completions` with `response_format` returns 500.
   - [#55035](https://github.com/BerriAI/litellm/issues/55035): non-streaming `/v1/messages` drops the provider's response headers (`request-id` and similar) and reorders `anthropic-beta`.
   - [#38926](https://github.com/BerriAI/litellm/issues/38926): `stream_options.include_usage=true` collapses streamed tool-call arguments into an end-of-stream burst.
   - [#36929](https://github.com/BerriAI/litellm/issues/36929): Gemini reasoning leaks into `output_text` on `/responses` and breaks strict `json_schema`.
   - [#36540](https://github.com/BerriAI/litellm/issues/36540): the `/v1/messages` → Responses transform drops `tool_result` blocks containing `tool_reference`, which breaks Claude Code tool search.
   - [#46470](https://github.com/BerriAI/litellm/issues/46470): `gemini-4-argon` is marked `supports_prompt_caching: true` in the model map.
6. **MCP:** [#55171](https://github.com/BerriAI/litellm/issues/55171). The elicitation relay fails on Streamable HTTP endpoints even though the client advertised support.
7. **Other:**
   - [#53716](https://github.com/BerriAI/litellm/issues/53716): `azure_ai` models hit a context-window error via OpenWebUI.
   - [#29583](https://github.com/BerriAI/litellm/issues/29583): OpenTelemetry field-type conflict in OpenSearch after 1.87.0.
   - [#20727](https://github.com/BerriAI/litellm/issues/20727): Vertex pass-through regression between 1.81.0 and 1.81.3, using default fallbacks wrongly.
   - [#50702](https://github.com/BerriAI/litellm/pull/50702): fixes Vertex and AWS settings being lost when `additional_drop_params` names them.
   - [#55227](https://github.com/BerriAI/litellm/pull/55227): fixes the SDK leaking an internal value into requests that use fallbacks or `model_list` together with a tool choice, which caused provider 400s.

## 6. What This Means for Application Developers
- **Cohere users:** upgrade once #55254 (or its LTS backport #55257) ships. Until then, function tools and `strict` fail with 422.
- **Claude through `/v1/responses` (Codex and similar):** #55228 should cut token spend noticeably by restoring caching of tool output.
- **Spend tracking:** don't fully trust budgets and spend logs for interrupted streams (#54542) or tag-based budgets (#35538) yet.
- **Proxy operators:**
  - Pin to a release that includes the fix for #42689 and rate-limit unauthenticated traffic at the edge.
  - Pip-installed proxies with a database on stable 1.111.x should wait for v1.111.2.
  - Source-checkout users should plan to build the UI once #55249 lands.
- **Header-dependent clients:** don't rely on upstream `request-id` or `anthropic-beta` passing through non-streaming `/v1/messages` (#55035).
- **Streaming UX and structured output:** test tool-call streaming with `include_usage` (#38926) and Gemini `json_schema` with reasoning (#36929) before shipping.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*