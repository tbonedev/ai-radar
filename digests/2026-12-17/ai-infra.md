# AI Infrastructure Digest 2026-12-17

> Generated: 2026-12-16 17:45 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Report, 2026-12-17

**Scope caveat:** Only two digests were provided: **Dify** (LLM app platform) and **LiteLLM** (LLM gateway). No inference-engine, local-runtime or fine-tuning digests (vLLM, SGLang, llama.cpp, Ollama, Unsloth) were supplied. So I can't cover the serving-engine layer, and I haven't inferred anything about it. Where a section would normally rely on that data, I say so.

## 1. Ecosystem Overview

Neither project shipped a release in the last 24h. Both are dealing with the aftermath of recent versions: Dify with 1.21.0 upgrade failures, LiteLLM with spend-accuracy bugs on `main-latest`. The common theme is **cost and secret integrity** in the layers above the model. LiteLLM's work is mostly cost accounting, with a security issue (#42172) in the mix. Dify's most serious findings are secrets in workflows (#48666, #48667). Prompt-cache preservation shows up independently in both projects. The platform layer is moving toward automation interfaces (Dify's `/openapi/v1`, LiteLLM's admin and guardrail features) while still carrying stability debt.

## 2. Activity Comparison

Exact issue and PR totals weren't in the digests. The table uses only what was stated.

| Project | Layer | Issues | PRs | Release status |
|---|---|---|---|---|
| Dify | App platform | Total not reported. About 20 cited, 4 closed. | Total not reported. Contributor test-refactor PRs dominate by volume. Notable open PRs: #48691, #48269, #48684, #48694, #48693. | None in 24h. Fallout from 1.21.0. |
| LiteLLM | Gateway | Total not reported. About 30 cited, several marked p1. | **500 updated**, mostly cost and spend fixes. One breaking-marked PR (#58840). | None in 24h. `main-latest` regressions. A `lts/1.108.x` line exists. |

Both are dominated by fixes and hardening, not features. LiteLLM's PR volume is far higher and more focused. Dify's is spread across test cleanup and a few large XXL API PRs.

## 3. Model Support Race

- **Dify:** No model or hardware changes. Only related items: a closed Aerospike vector-DB request (#46521), and a closed MyScale/Relyt `metadata['score']` fix (#47989) that affects reranking and thresholds.
- **LiteLLM:** The only model-support work today is pricing and parameter plumbing:
  - Volcengine Seedream 5.5 third price tier (#59182). Large images were logged at $0.035 instead of $0.079.
  - Tencent TokenHub `reasoning_effort` low/high/max (#59174).
  - A cost-map reclassification, 56 rows to `mode: decisions` (#59037, closed).
  - Grok 4.5 batch pricing (#57214) and Bedrock flex/priority (#56382). Both LTS backports were closed. Grok batch spend had been recorded at 62.5% of the real rate.
- **Who's ahead:** LiteLLM, because model coverage is its job. No new architectures were added by either project today, and it's mainly pricing and reasoning-effort mapping. No ranking across engines is possible without engine digests.

## 4. Performance Frontier

Neither project does kernels, batching, quantization or distributed serving, and no benchmarks were published. The optimization effort is at the **application and gateway layer**, in three areas:

- **Prompt/prefix cache preservation.** This is the strongest signal. LiteLLM's Headroom guardrail compression was busting the prompt cache, and the PR (#59063) says sessions cost **51–74% more** than with no guardrail. Dify's #44826 reports agent context compaction dropping prefix-cache hit rate to about **10% vs about 99%**. That figure is the reporter's unverified claim.
- **Context and token waste.** Dify #48694 stops re-injecting cached eager knowledge results every turn.
- **Resource and fault isolation.**
  - LiteLLM #58927 cools down only the failing Kubernetes pod.
  - LiteLLM #59100 adds caps and timeouts on cloud-inventory child processes.
  - LiteLLM #57611 frees parallel slots immediately on a late stream error.
  - Dify has an unresolved memory-growth report on ECS (#47827, 15 comments, no fix).
  - Dify #48693 adds log-cleanup filtering to control DB growth.

## 5. Layer Positioning

| Layer | Project | Today's focus |
|---|---|---|
| Application platform (agents, workflows, RAG) | Dify | Sandbox and upgrade stability, secret handling in workflows, MCP schema correctness, OAuth and trigger APIs. |
| Gateway (routing, spend, auth, guardrails) | LiteLLM | Cost accuracy, provider translation bugs, auth and credential handling, retries and cooldowns, admin UI. |
| Serving engine / local runtime / fine-tuning | Not covered | No data supplied. |

The overlap is MCP. Both have MCP correctness bugs (Dify #48649 and #39629, LiteLLM #50065 and #49479). Dify moves toward being an MCP authorization server (#48269), while LiteLLM acts as an MCP proxy.

## 6. Trend Signals

1. **Cost accuracy is now a correctness issue.** About a dozen LiteLLM items cover wrong spend: a stuck Usage page, Bedrock disconnect billing, unrecorded batch costs, Nebius off about 10×, and Grok batch at 62.5%. Teams relying on gateway spend data should reconcile it against provider invoices.
2. **Context optimizers can destroy cache economics.** Compression (Headroom) and compaction (Dify agents) can reduce prefix-cache hits. Measure cache-hit rate and cost per session, not only token count, when enabling them.
3. **Secrets and credential hygiene are the top security concern.** Dify #48666 and #48667 (secrets overwritten and persisted in plaintext), LiteLLM #42172 (client OAuth token sent to a third-party `api_base`), and Dify plugin traffic bypassing SSRF filtering (#48691 open). Restrict egress and don't round-trip masked secrets.
4. **Protocol-translation drift.** Tool params, `anyOf` unions, `max_completion_tokens` and Responses-API tool conversion keep breaking at provider boundaries. Behavior changes like LiteLLM #58840 (breaking) mean agent tool-calling needs regression tests on each upgrade.
5. **Status-code semantics matter for clients.** Dify returns 500 instead of 429 on quota exhaustion (#48646). LiteLLM is converting some 500s to 400s (#59173). Check your retry logic so it doesn't loop on non-retryable errors or fail to back off on rate limits.
6. **Automation surfaces are emerging but unstable.** Dify's `/openapi/v1` trigger and MCP-auth PRs (XXL, open) point toward IaC. Don't build on them yet.

**What to watch:** fixes for Dify #48666 and LiteLLM #58292, #57987 and #42172. Also watch whether either project exposes cache-hit metrics, and whether engine-layer digests (vLLM, SGLang, Ollama) show matching prefix-cache work.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest — 2026-12-17

Dify is an LLM app platform, not an inference engine. Several sections below have little to report, and I say so where that is the case.

## 1. Today's Highlights

- There were no releases in the last 24h. Activity centers on **1.21.0** fallout: upgrade and sandbox failures, and an Agent V2 UI bug.
- **Secret-handling issues in workflows** are the most serious findings today. Secrets are masked on GET but overwrite stored values on POST, and Start-node debugging persists plaintext secrets. A fix PR exists for the second.
- Contributor PRs dominate the volume. Many replace `__new__` and Mock usage in tests, or migrate tasks to `session_factory`.

## 2. Releases & Breaking Changes

No new release.

Upgrade notes from reports against **1.21.0**:
- [#48601](https://github.com/langgenius/dify/issues/48601): After upgrading 1.17.1 → 1.21.0, `local_sandbox` loops in a silent restart if `DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN` is empty. The reporter asks for a fail-fast check. Set this variable explicitly when upgrading.
- [#48683](https://github.com/langgenius/dify/issues/48683): With OpenShell 0.1.3, the sandbox starts but `shellctl` fails to bind `proxy.sock`.
- [#48510](https://github.com/langgenius/dify/issues/48510): On self-hosted Compose, the App access page shows internal `api:5001` URLs for Web App, API and MCP.
- [PR #48691](https://github.com/langgenius/dify/pull/48691) (open): Routes plugin outbound traffic through `ssrf_proxy`. Today `plugin_daemon` bypasses SSRF filtering, so user-supplied URLs passed to plugins are not covered.
- [PR #48269](https://github.com/langgenius/dify/pull/48269) (open, XXL): Moves every MCP server to one OAuth authorization server under `/openapi/v1`. Previously saved knowledge URLs keep working as aliases.
- [PR #48684](https://github.com/langgenius/dify/pull/48684) (open, XXL): Adds trigger provider and subscription CRUD endpoints under `/openapi/v1`, aimed at Terraform and CLI automation.

## 3. New Model & Hardware Support

No model or hardware changes today.

Related items:
- [#46521](https://github.com/langgenius/dify/issues/46521) (closed): Request for Aerospike vector DB support. It was closed with no activity.
- [PR #47989](https://github.com/langgenius/dify/pull/47989) (closed): Would have populated `metadata['score']` for MyScale and Relyt. Without that score, threshold filtering, reranking and cross-dataset merging mishandle hits.
- [#45227](https://github.com/langgenius/dify/issues/45227) (closed): Text queries dropped image candidates before a vision-capable reranker.

## 4. Performance & Optimization

- [#44826](https://github.com/langgenius/dify/issues/44826): Agent context compaction may break the prefix cache. The reporter claims a hit rate of about 10% versus about 99% without compaction. These numbers are the reporter's claim and are unverified here. If they hold, token cost and latency suffer for long-running agents on providers with prefix caching.
- [#47827](https://github.com/langgenius/dify/issues/47827): Memory grows continuously on ECS in v1.18.0. It has 15 comments and no fix is linked.
- [PR #48694](https://github.com/langgenius/dify/pull/48694) (open): Stops re-injecting cached eager knowledge results on every later turn. This avoids redundant context and wasted tokens.
- [PR #48693](https://github.com/langgenius/dify/pull/48693) (open): Adds `WORKFLOW_LOG_CLEANUP_RUN_TYPES` so cleanup can filter by run type. It addresses [#48692](https://github.com/langgenius/dify/issues/48692) and helps control DB growth.

## 5. Stability & Regressions

Ranked by severity.

1. **Secret leakage and overwrite**
   - [#48666](https://github.com/langgenius/dify/issues/48666): `GET .../workflows/draft/environment-variables` now masks secrets. A POST round-trip then overwrites the stored secrets with the masked values. It is a regression from #48657. No fix PR is listed.
   - [#48667](https://github.com/langgenius/dify/issues/48667): Single-step debugging of the Start node persists plaintext secrets into outputs and `workflow_draft_variables`. [PR #48688](https://github.com/langgenius/dify/pull/48688) was closed without merging, so no fix is confirmed.
2. **Upgrade and deployment failures**: [#48601](https://github.com/langgenius/dify/issues/48601), [#48683](https://github.com/langgenius/dify/issues/48683) and [#47827](https://github.com/langgenius/dify/issues/47827), all described above.
3. **API correctness**
   - [#48646](https://github.com/langgenius/dify/issues/48646): Completion endpoints return 500 instead of 429 when the Cloud workspace execution quota is reached. Clients cannot back off correctly.
   - [#48649](https://github.com/langgenius/dify/issues/48649): MCP tool parameters with null-first `anyOf`/`oneOf` are registered as string and stringified on invocation.
   - [#39629](https://github.com/langgenius/dify/issues/39629): MCP providers crash on an unsupported `inputSchema` parameter type.
   - [#48660](https://github.com/langgenius/dify/issues/48660): App Builder reports model invocation failures and policy rejections as "model unavailable".
4. **UI and agent behavior**
   - [#48672](https://github.com/langgenius/dify/issues/48672): The Agent V2 published web app hides thinking text even with `show_thoughts` enabled (1.21.0).
   - [#34801](https://github.com/langgenius/dify/issues/34801): Chat history disappears when switching conversations (regression since v1.13.3).
   - [#48662](https://github.com/langgenius/dify/issues/48662) (closed): The public Web App lost the latest turn when reopening a cached conversation.
5. **CI**: [#47434](https://github.com/langgenius/dify/issues/47434) is a tracking issue for flaky tests that remove PRs from the merge queue.

## 6. What This Means for Application Developers

- **Check upgrade settings before moving to 1.21.0.** Set `DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN` explicitly, and verify the sandbox and OpenShell versions.
- **Be careful with secret environment variables.** Do not round-trip the draft environment-variables API (GET then POST) until #48666 is fixed. Avoid Start-node single-step debugging with real secrets, and rotate any secrets that have already been exposed that way.
- **MCP tools:** Avoid null-first unions and unsupported types in `inputSchema` until #48649 and #39629 are fixed.
- **Rate limiting:** Treat 500s from completion endpoints as possible quota exhaustion on Cloud (#48646).
- **Agent cost:** If you rely on provider prefix caching, watch for the compaction issue in #44826.
- **Self-hosting:** Plugin traffic is not SSRF-filtered today. Restrict egress at the network level until #48691 lands. Also watch the memory growth on ECS (#47827).
- **Automation:** The `/openapi/v1` additions (#48684, #48269) point toward IaC and CLI-driven management. They are still open and not yet stable.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-17

## 1. Today's Highlights
No release shipped in the last 24h. Activity centers on a large batch of fix PRs (500 updated) that mostly target cost and spend accuracy (Headroom CCR billing, Seedream 5.5 pricing, Bedrock/Vertex `count_tokens`), plus a reliability fix for Kubernetes pod cooldowns. Open bugs about timeouts, stuck Usage dashboards and Bedrock disconnect billing keep drawing the most discussion.

## 2. Releases & Breaking Changes
No new releases. One PR is marked breaking:
- [PR #58840](https://github.com/BerriAI/litellm/pull/58840) `fix(openai_like)!`: JSON-defined providers (e.g. Nano-GPT) will keep tool params for chat models missing from the model map. Previously tools were dropped silently. This fixes [#48145](https://github.com/BerriAI/litellm/issues/48145). It's a behavior change for anyone relying on the old stripping.

## 3. New Model & Hardware Support
- [PR #59182](https://github.com/BerriAI/litellm/pull/59182) (duplicate of the closed [#59180](https://github.com/BerriAI/litellm/pull/59180)): adds the third Volcengine Seedream 5.5 price tier. Images above 2048²×1.05² px (e.g. 2560×2560) were logged at $0.035 but should be $0.079.
- [PR #59174](https://github.com/BerriAI/litellm/pull/59174): Tencent TokenHub now receives `reasoning_effort` low, high and max, instead of only a plain "thinking on" switch.
- [PR #59037](https://github.com/BerriAI/litellm/pull/59037) (closed): moves 56 cost-map rows to `mode: decisions` and drops the `evaluation` spelling.
- Backports to `lts/1.108.x` for Bedrock flex/priority prices ([#56382](https://github.com/BerriAI/litellm/pull/56382)) and xAI Grok batch pricing ([#57214](https://github.com/BerriAI/litellm/pull/57214)) were closed. Grok 4.5 batch spend had been recorded at 62.5% of the real rate.

## 4. Performance & Optimization
No benchmark numbers were published. Related work:
- [PR #59063](https://github.com/BerriAI/litellm/pull/59063): the Headroom guardrail now uses Headroom's gateway turn (0.44.0+). The PR says compression was busting the prompt cache and making sessions cost 51–74% more than with no guardrail. It also adds compression for Claude Code.
- [PR #58927](https://github.com/BerriAI/litellm/pull/58927): with Kubernetes pod discovery, only the failing pod is cooled down on a 429 or repeated failures, not the whole deployment. Healthy pods keep getting traffic.
- [PR #59100](https://github.com/BerriAI/litellm/pull/59100): adds resource caps, timeouts and oversized-frame rejection for cloud inventory child processes, so discovery can't exhaust memory, CPU or pipes.
- [PR #57611](https://github.com/BerriAI/litellm/pull/57611): a stream error after the last chunk now reaches the client immediately and frees the key's parallel slot. Before, it waited up to 20 s for the success log (regression from #55346).

## 5. Stability & Regressions
Ranked by severity, with fix PRs noted where one exists.

1. **Cost and spend correctness**
   - [#58292](https://github.com/BerriAI/litellm/issues/58292) (p1): the Usage page has been stuck at Dec 8 since the Dec 9 `main-latest` update. No fix PR is linked.
   - [#57987](https://github.com/BerriAI/litellm/issues/57987): `/v1/messages` to Bedrock keeps generating to `max_tokens` after the client disconnects, and `ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0` has no effect. The full response is billed. See also [#13245](https://github.com/BerriAI/litellm/issues/13245) for non-streaming disconnects. No fix PR is linked.
   - [#59059](https://github.com/BerriAI/litellm/issues/59059): `CheckBatchCost` retires pass-through managed batches without recording cost. No fix PR is linked.
   - [#41782](https://github.com/BerriAI/litellm/issues/41782): Nebius costs are off by about 10× (~$250 shown vs ~$2,500 real).
   - Headroom CCR retrieval bills only the final upstream call. Fixes: [#59170](https://github.com/BerriAI/litellm/pull/59170) and [#59177](https://github.com/BerriAI/litellm/pull/59177) (for #59146).
2. **Security and privacy**
   - [#42172](https://github.com/BerriAI/litellm/issues/42172) (p1): `anthropic/<model>` with a third-party `api_base` receives the client's Claude subscription OAuth token instead of the configured key.
   - [PR #58995](https://github.com/BerriAI/litellm/pull/58995): provider reply bodies no longer appear in errors, proxy logs and failure callbacks when a 2xx reply fails to parse.
   - [#31950](https://github.com/BerriAI/litellm/issues/31950): Presidio `output_parse_pii` doesn't unmask `tool_calls[].function.arguments`.
   - [#42689](https://github.com/BerriAI/litellm/issues/42689) (closed): unknown-key auth failures could write unbounded spend rows.
   - [#41431](https://github.com/BerriAI/litellm/issues/41431) (closed): key-level `opted_out_global_guardrails` was ignored for team keys.
   - [#56320](https://github.com/BerriAI/litellm/issues/56320): the OTel v2 + `langfuse_otel` preset prints full prompts and responses to stdout. Fixes are in review, per the issue.
3. **Availability and latency**
   - [#58751](https://github.com/BerriAI/litellm/issues/58751): frequent `APITimeoutError` (17 comments).
   - [#50434](https://github.com/BerriAI/litellm/issues/50434): intermittent Gemini 503 and `APIConnectionError`.
   - [#50065](https://github.com/BerriAI/litellm/issues/50065) (p1): MCP `tools/list` blocks 18–50 s in v1.108.0 on the legacy subscription listener.
   - [#30139](https://github.com/BerriAI/litellm/issues/30139): the Bedrock passthrough with Claude Code fails after several requests.
4. **Translation bugs**
   - [#53716](https://github.com/BerriAI/litellm/issues/53716): `azure_ai` through OpenWebUI hits `ContextWindowExceededError`.
   - [#48145](https://github.com/BerriAI/litellm/issues/48145): tools dropped for openai-like providers (fix: [#58840](https://github.com/BerriAI/litellm/pull/58840)).
   - [#45378](https://github.com/BerriAI/litellm/issues/45378): Mistral list-chunk content is truncated and `reference` chunks are dropped.
   - [#29854](https://github.com/BerriAI/litellm/issues/29854): Responses API `namespace` tools lose description and parameters on conversion to Gemini.
   - [#26322](https://github.com/BerriAI/litellm/issues/26322): `azure_ai/mistral-large-3` doesn't support `max_completion_tokens`.
   - [#32489](https://github.com/BerriAI/litellm/issues/32489): `use_chat_completions_api` is not honored on `/chat/completions`.
   - [#49479](https://github.com/BerriAI/litellm/issues/49479) (closed): pass-through endpoints stripped the JSON-RPC `id`.
   - [#44535](https://github.com/BerriAI/litellm/issues/44535) (closed): an Anthropic response without `usage` caused a retry and an HTTP 500.
   - Fixes in flight: [#58996](https://github.com/BerriAI/litellm/pull/58996) (Bedrock `count_tokens` 404s), [#58998](https://github.com/BerriAI/litellm/pull/58998) (Vertex `web_search` `count_tokens` 400s), [#59173](https://github.com/BerriAI/litellm/pull/59173) (empty `/v1/messages` now returns 400, not 500), and [#59163](https://github.com/BerriAI/litellm/pull/59163) (guardrail test endpoint returns 200, not 500, when `disable_exception_on_block` is set).
5. **UI and admin**
   - [#33434](https://github.com/BerriAI/litellm/issues/33434): SSO with multiple `app_roles` picks only the first.
   - [#41450](https://github.com/BerriAI/litellm/issues/41450): the Usage page shows the admin's Max Budget for every filtered user.
   - [PR #59171](https://github.com/BerriAI/litellm/pull/59171): the login page honors `UI_LOGO_PATH`.
   - [PR #59142](https://github.com/BerriAI/litellm/pull/59142): `/v1/models` now intersects key and team models, so listed models no longer 403 at call time.

## 6. What This Means for Application Developers
- **Audit spend data.** If you run `main-latest`, don't trust the Usage page right now (#58292). Check spend logs directly. Disconnected Bedrock streams and Headroom CCR flows can also under- or over-bill until the fixes land.
- **Pin versions and watch the breaking change.** #58840 changes tool behavior for openai-like providers on unmapped models. Test agent tool-calling after upgrading.
- **Harden retries and timeouts.** Timeouts and Gemini 503s are recurring. Set explicit `timeout`, `num_retries` and fallbacks. Note that #59173 will turn empty `/v1/messages` 500s into 400s, so clients that retry 5xx won't loop.
- **Review auth when using Claude Code or third-party Anthropic bases.** #42172 shows a possible credential leak. Avoid forwarding client OAuth tokens to untrusted `api_base` hosts until it's resolved.
- **Mind PII and logging.** Presidio output unmasking doesn't cover tool arguments (#31950). Check the OTel stdout exposure (#56320) if you use `langfuse_otel`.
- **Check model access.** After #59142, a key's model list may shrink to match its team's, which is more accurate but may surprise existing clients.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*