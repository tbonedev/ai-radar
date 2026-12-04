# AI Infrastructure Digest 2026-12-04

> Generated: 2026-12-04 15:37 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Comparison — 2026-12-04

**Scope note:** Only two projects were supplied today: Dify (application platform) and LiteLLM (gateway). No inference engines (vLLM, SGLang, llama.cpp, Ollama) or fine-tuning frameworks (Unsloth) were included. Sections 3 to 5 are limited to what these two reports show. I don't infer anything about the missing projects.

## 1. Ecosystem Overview
Both projects sit above the model-serving layer, and both spent today on reliability rather than features. Rate limits, credential fallback, stream termination, cost accounting and authorization scoping all came up. Dify's main items are LLM-call resilience: 429 retries for Agent nodes and BYOK fallback when hosted credits run out. LiteLLM's main items are a startup break on 1.111.x with prisma 0.15, authorization gaps, and billing errors. Dependency CVEs surfaced in both: transformers (GHSA-x9r9-c232-4q39) at Dify and protobuf 5.29.6 (CVE-2025-4565) at LiteLLM. The common pattern is that application and gateway layers are now handling the failure modes of unreliable upstream providers.

## 2. Activity Comparison

| Project | Layer | Releases (24h) | Issues / PRs | Notes |
|---|---|---|---|---|
| Dify | App/workflow platform | None | Roughly 20 issues and 12 PRs referenced | Includes 2 LTS backport PRs (#47828, #47829). 5 issues closed today. |
| LiteLLM | LLM gateway | 2: v1.114.0-dev.1 (dev) and v1.108.24 (LTS patch) | Roughly 30 issues and 12 PRs referenced | 7 closed issues referenced. Release notes were truncated. |

The issue and PR counts are tallies of the items cited in the digests. They are not totals from the GitHub API, so treat them as approximate. LiteLLM has more release activity and more open correctness and security items. Dify's activity is mostly bug fixes plus engineering-hygiene work (CI flakiness, DB matrix, spec-driven pilot).

## 3. Model Support Race
Neither project is a model runtime, so there are no architecture or kernel launches to compare.
- **LiteLLM leads on catalog breadth:**
  - GitHub Copilot Gemini context raised to 1,048,576 tokens (#56278, open).
  - Vertex `deepseek-v4.1-flash-1017-maas` cost row merged (#55747), but it shipped with a bad `max_output_tokens` value (#55999, closed).
  - Gradium STT backported to LTS (#56189).
  - WaveSpeed image and video generation (#37627, open) and a Cloudflare Workers AI image request (#55828).
- **Dify:** no model or hardware items today.

LiteLLM's new-model rows are metadata, and today's data shows they can break requests. Treat them as unverified until you test them.

## 4. Performance Frontier
There are no KV-cache, batching, quantization, distributed-serving or kernel items in this data. Today's optimization work is at the platform level:
- **Per-call overhead (LiteLLM):** provider-set lookup saves about 34 µs (7%) per `completion()` call (#54146). Partial and GIN indexes target control-plane hot paths (#56280), with a caveat on btree key size.
- **Telemetry volume (LiteLLM):** the OTel exporter interval was hardcoded at 5 s, which re-sent every cumulative series 12 times a minute (#38052, closed).
- **Database access (Dify):** the N+1 on segment-list signing is closed (#45252), and the move off the global `db.session` continues (#45584).
- **Infrastructure stalls:** Celery Redis broker hang of about 16 minutes, now bounded by `CELERY_BROKER_SOCKET_TIMEOUT` (#47507).
- **Open latency report:** 45–55 s TTFT through LiteLLM against under 5 s direct for one model (#55154). This is a single report and the cause is unconfirmed.

## 5. Layer Positioning
- **Dify (workflow/application layer):** builds agents, RAG pipelines and workflows. It owns conversation state, knowledge ingestion, queues (Celery) and log retention. Its risks are state and data integrity, such as workflow log cleanup deleting active Chatflow conversations (#47568).
- **LiteLLM (gateway layer):** normalizes provider APIs and handles routing, fallbacks, spend tracking, auth scoping and MCP/A2A. Its risks are translation fidelity, billing accuracy and authorization boundaries.
- **Overlap:** both implement retry, credential and rate-limit handling. Dify's Agent nodes have no 429 backoff yet (#47788), and LiteLLM is a natural place to add it. Running Dify behind LiteLLM is a plausible split, but neither digest tests that combination.
- **Not covered today:** serving engines, local runtimes and fine-tuning frameworks.

## 6. Trend Signals
1. **Resilience is moving up the stack.** Retry on 429, credential fallback and stream-completion semantics are the top items in both projects.
2. **Treat stream termination as a correctness signal.** LiteLLM records a Messages stream that ends without `message_stop` as a success (#54595). A fallback failure can return 200 with an SSE error (#38610, closed).
3. **Authorization and cost are the gateway's weak points.** A2A scoping bypass (#38996), team model access at `/key/generate` (#38629), double-billed cache reads (#40006) and shared-deployment-id mispricing (#55720) all affect spend control.
4. **Supply-chain pins create CVE exposure.** Transitive dependencies (graphon to transformers, grpcio-status to protobuf) block upgrades.
5. **LTS lines are active.** Both projects are backporting (Dify 1.13.x and 1.17.x; LiteLLM 1.108.x). Production deployments should pin to an LTS line and check backport status before upgrading.

**What application developers should do:**
- Add your own 429 and fallback handling until Dify #47831 and #47840 merge.
- Avoid LiteLLM 1.111.x pip installs with a DB, or pin `prisma<0.15`.
- Verify stream completion events instead of trusting HTTP 200.
- Reconcile spend if you use YAML anchors, `custom_cost_per_token` with Anthropic caching, or the new Vertex DeepSeek rows.
- Test per-agent and per-team scoping explicitly.
- Set `CELERY_BROKER_SOCKET_TIMEOUT` on self-hosted Dify.
- Review Chatflow log-retention settings and watch ECS memory on Dify 1.18.0.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest — 2026-12-04

Repo: langgenius/dify

## 1. Today's Highlights
No release shipped in the last 24h. Activity centers on LLM-call resilience: hosted-credit fallback to BYOK credentials is bypassed on the polling path ([#47256](https://github.com/langgenius/dify/issues/47256), fix [#47840](https://github.com/langgenius/dify/pull/47840)), and Agent nodes don't retry on provider 429 ([#47788](https://github.com/langgenius/dify/issues/47788), fix [#47831](https://github.com/langgenius/dify/pull/47831)). The Celery Redis broker hang is also fixed and backported to LTS branches.

## 2. Releases & Breaking Changes
No new releases. Config and ops changes to note:
- **New opt-in `CELERY_BROKER_SOCKET_TIMEOUT`** for Redis and Sentinel brokers. It is unset by default, so there is no behavior change. It was merged in [#47509](https://github.com/langgenius/dify/pull/47509) for [#47507](https://github.com/langgenius/dify/issues/47507) and backported to `lts/1.17.x` ([#47829](https://github.com/langgenius/dify/pull/47829)) and `lts/1.13.x` ([#47828](https://github.com/langgenius/dify/pull/47828)). The backport PRs report four config tests passing and no live fault injection.
- **Dependency advisory:** `api/uv.lock` pinned `transformers 5.10.1`, which is affected by GHSA-x9r9-c232-4q39 (CVE-2026-80047, high). The issue was closed ([#47771](https://github.com/langgenius/dify/issues/47771)). The pin came in through `graphon`.

## 3. New Model & Hardware Support
Nothing today. Dify is an application platform, not an inference engine, so there are no new model, backend or quantization items in this window.

## 4. Performance & Optimization
- **N+1 on the segment list:** content file links were signed with one query per segment ([#45252](https://github.com/langgenius/dify/issues/45252), closed). No numbers were given in the data.
- **Celery broker hang:** enqueueing hung for about 16 minutes after a Redis connection dropped without closing. The new socket timeout bounds this ([#47507](https://github.com/langgenius/dify/issues/47507), closed).
- **Memory growth:** memory climbs continuously on ECS with v1.18.0 ([#47827](https://github.com/langgenius/dify/issues/47827)). It is new and unanalyzed, with no fix yet.
- **Ongoing refactor:** moving reads off the global `db.session` onto `Session(db.engine)` ([#45584](https://github.com/langgenius/dify/issues/45584)). One related PR is [#47419](https://github.com/langgenius/dify/pull/47419), which is waiting on the author.

## 5. Stability & Regressions
Ranked by severity:
1. **Workflow log cleanup deletes active Chatflow conversations and their conversation variables.** This is data loss. No fix PR is listed. [#47568](https://github.com/langgenius/dify/issues/47568)
2. **Hosted-credit exhaustion bypasses the custom-credential fallback** in `DifyPreparedPollingLLM`. Workflow LLM nodes fail even when BYOK credentials exist. Fix: [#47840](https://github.com/langgenius/dify/pull/47840). Issue: [#47256](https://github.com/langgenius/dify/issues/47256).
3. **Agent / Agent V2 nodes fail on provider 429 with no retry or backoff.** Fix: [#47831](https://github.com/langgenius/dify/pull/47831), which retries before the first stream chunk. Issue: [#47788](https://github.com/langgenius/dify/issues/47788).
4. **Memory growth on ECS (v1.18.0).** No fix yet. [#47827](https://github.com/langgenius/dify/issues/47827)
5. **Python Code node fails to start a thread with sandbox 0.2.15** and no custom syscall list. [#47499](https://github.com/langgenius/dify/issues/47499)
6. **`CotAgentOutputParser` stalls streaming and drops actions** after non-JSON code fences or stray braces. Fix: [#47833](https://github.com/langgenius/dify/pull/47833). Issue: [#47832](https://github.com/langgenius/dify/issues/47832).
7. **Variable Assigner v2 can read a skipped branch** with no publish warning. [#47791](https://github.com/langgenius/dify/issues/47791)
8. **RAG and API correctness:**
   - Number metadata filters match nothing when the value comes from an app variable. [#47825](https://github.com/langgenius/dify/issues/47825)
   - Service API `create-by-text` returns 400 when `indexing_technique` is omitted. [#47813](https://github.com/langgenius/dify/issues/47813)
9. **Jina Reader sub-page crawl hits a hard-coded endpoint that returns 404.** [#47689](https://github.com/langgenius/dify/issues/47689). Related PRs: anonymous imports in [#47837](https://github.com/langgenius/dify/pull/47837) and better crawl errors in [#47835](https://github.com/langgenius/dify/pull/47835).
10. **Closed today:**
    - Nameless tool-call stream crashes ([#47572](https://github.com/langgenius/dify/issues/47572)).
    - Secret resets restoring masked log values ([#47573](https://github.com/langgenius/dify/issues/47573)).
    - Live tracing showing only one iteration round ([#47748](https://github.com/langgenius/dify/issues/47748)).
    - Code node output type destroyed during editing ([#40126](https://github.com/langgenius/dify/issues/40126)).
    - HITL v2 logs omitting IM rejection codes ([#46952](https://github.com/langgenius/dify/issues/46952)).

Engineering hygiene:
- CI flakiness is tracked in [#47434](https://github.com/langgenius/dify/issues/47434).
- A DB compatibility matrix (PostgreSQL 15–18, MySQL 8.0/8.4) is proposed in [#47817](https://github.com/langgenius/dify/pull/47817).
- A spec-driven development pilot is under way in [#47602](https://github.com/langgenius/dify/issues/47602), with the first spec in [#47786](https://github.com/langgenius/dify/pull/47786).
- A `__new__` cleanup is in [#47479](https://github.com/langgenius/dify/issues/47479), with a related test PR in [#47836](https://github.com/langgenius/dify/pull/47836).

## 6. What This Means for Application Developers
- **Add your own 429 handling.** Until [#47831](https://github.com/langgenius/dify/pull/47831) lands, Agent nodes won't back off on provider rate limits. Use provider-side quotas or an upstream gateway with retries.
- **Don't rely on BYOK fallback when hosted credits run out.** The polling LLM path can fail instead of falling back until [#47840](https://github.com/langgenius/dify/pull/47840) merges.
- **Check log-retention settings if you use Chatflow with conversation variables.** Cleanup may delete active conversations ([#47568](https://github.com/langgenius/dify/issues/47568)).
- **Self-hosters should set `CELERY_BROKER_SOCKET_TIMEOUT`** on Redis or Sentinel brokers, especially where failovers are common. It is available on the LTS 1.13 and 1.17 backport PRs.
- **Check agent output and knowledge pipelines for the bugs above.** ReAct-style agents that emit code fences may stall until [#47833](https://github.com/langgenius/dify/pull/47833) lands. Number metadata filters fed from app variables return nothing, and API ingestion needs an explicit `indexing_technique`.
- **Watch memory on ECS with v1.18.0** until [#47827](https://github.com/langgenius/dify/issues/47827) is triaged.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-04

## 1. Today's Highlights
Two releases landed: the dev build v1.114.0-dev.1 and an LTS patch, v1.108.24. LTS backports are active (spend-log handling and Gradium speech-to-text). The most urgent open problem is a startup failure on 1.111.x when the proxy uses a DB with prisma 0.15. A protobuf CVE in the published images is also being tracked.

## 2. Releases & Breaking Changes
- **v1.114.0-dev.1** (dev pre-release). The release notes were truncated in the data, so I can't list changes. Images are cosign-signed, so verify before deploying. Don't use it in production.
- **v1.108.24 (LTS)**: the `lts` image tag points to the latest LTS patch. Pull `ghcr.io/berriai/litellm:lts` to follow it. Notes are truncated, but open backport PRs suggest the LTS line is still getting selective fixes:
  - [#56037](https://github.com/BerriAI/litellm/pull/56037): honor `disable_spend_logs` from DB config and on Redis replay (backport of #54526).
  - [#56189](https://github.com/BerriAI/litellm/pull/56189): Gradium speech-to-text backport (#55856).
- **Migration note:** [#54951](https://github.com/BerriAI/litellm/issues/54951) reports that pip-installed 1.111.0 fails with a DB configured, because prisma 0.15.0 has no `prisma.builder`. The reporter asks for a backport of #54416 to 1.111.x. Until then, pin `prisma<0.15`.

## 3. New Model & Hardware Support
- [#56278](https://github.com/BerriAI/litellm/pull/56278) (open): raises `max_input_tokens` for `github_copilot/gemini-*` models from 200k to 1,048,576 (fixes #55476).
- [#55747](https://github.com/BerriAI/litellm/pull/55747) (merged 2026-12-02): added the Vertex AI `deepseek-v4.1-flash-1017-maas` cost-map row. It has a bug (see Stability).
- [#37627](https://github.com/BerriAI/litellm/pull/37627) (open): WaveSpeed AI image and video generation, with submit-then-poll.
- [#55828](https://github.com/BerriAI/litellm/issues/55828) (feature request): Cloudflare Workers AI image generation (Flux, Leonardo) via `/v1/images/generations`.
- [#56189](https://github.com/BerriAI/litellm/pull/56189): Gradium STT on the LTS line.

## 4. Performance & Optimization
- [#54146](https://github.com/BerriAI/litellm/pull/54146): `completion()` checks provider membership against `LlmProvidersSet` instead of building a list on every call. The PR reports about 34 µs (7%) less CPU per call.
- [#56280](https://github.com/BerriAI/litellm/pull/56280): adds partial and GIN indexes for control-plane hot paths. Caveat: a btree index on `key_alias` can fail to build if existing aliases exceed PostgreSQL's 2704-byte entry limit.
- [#38052](https://github.com/BerriAI/litellm/issues/38052) (closed): the OTel v2 metric reader hardcoded a 5 s export interval. With cumulative histograms, every series was re-sent 12 times a minute.
- [#43661](https://github.com/BerriAI/litellm/pull/43661): removes noisy auto-router baseline log errors on every `/v1/messages` request.

## 5. Stability & Regressions
Ranked by severity:
1. **Proxy won't start (1.111.x + DB + prisma 0.15)**: [#54951](https://github.com/BerriAI/litellm/issues/54951). A fix exists as #54416 but isn't backported.
2. **Security and authorization:**
   - [#38996](https://github.com/BerriAI/litellm/issues/38996): `a2a/{agent}` on chat completions bypasses `object_permission.agents` scoping.
   - [#38629](https://github.com/BerriAI/litellm/issues/38629): team model access isn't enforced at `/key/generate`.
   - [#29142](https://github.com/BerriAI/litellm/issues/29142) (closed): cross-end-user budget leak through a cached `UserAPIKeyAuth`.
   - [#55854](https://github.com/BerriAI/litellm/issues/55854): published images ship protobuf 5.29.6 (CVE-2025-4565). The grpcio-status and google-generativeai pins block the upgrade.
   - [#30727](https://github.com/BerriAI/litellm/issues/30727): Lakera v1 `category_thresholds` silently disables blocking for categories it doesn't name.
3. **MCP OAuth:**
   - [#49857](https://github.com/BerriAI/litellm/issues/49857): the `dcr_bridge` relay breaks RFC 9207 (issuer mismatch).
   - [#56276](https://github.com/BerriAI/litellm/issues/56276): an expired refresh token returns 502, so clients retry forever. Fix PR: [#56277](https://github.com/BerriAI/litellm/pull/56277).
   - [#54497](https://github.com/BerriAI/litellm/pull/54497): servers with NULL `updated_at` are rebuilt on every 30 s reload.
4. **Streaming and translation correctness:**
   - [#27670](https://github.com/BerriAI/litellm/issues/27670): `TypeError` on `async for` when a delta carries a `reasoning` field.
   - [#54595](https://github.com/BerriAI/litellm/issues/54595): a native Messages stream ending without `message_stop` is recorded as a success.
   - [#38610](https://github.com/BerriAI/litellm/issues/38610) (closed): `/v1/messages` stream returns 200 with an SSE error when the fallback also fails.
   - [#38178](https://github.com/BerriAI/litellm/issues/38178): `ssl_verify` is moved to `extra_body`, so custom CAs are never applied.
   - [#39627](https://github.com/BerriAI/litellm/issues/39627): the Bedrock Converse thinking budget can exceed `max_tokens`, causing 400s.
   - [#39719](https://github.com/BerriAI/litellm/issues/39719): `service_tier` is dropped for Azure gpt-4.1/4o.
   - [#39724](https://github.com/BerriAI/litellm/issues/39724): the `ollama/` provider replaces the chat template with an Alpaca-style prompt. Use `ollama_chat/` instead.
5. **Cost and billing:**
   - [#40006](https://github.com/BerriAI/litellm/issues/40006): `custom_cost_per_token` bills Anthropic cache-read tokens twice.
   - [#55720](https://github.com/BerriAI/litellm/pull/55720): shared YAML anchors give models the same deployment id, which causes mispricing. Fix pending.
   - [#55999](https://github.com/BerriAI/litellm/issues/55999) (closed): Vertex deepseek cost-map rows set `max_output_tokens` to the full context window, so capped requests return 400.
   - [#49369](https://github.com/BerriAI/litellm/issues/49369) (closed): SDK stream `response_cost` stays at 0.0.
6. **Other:**
   - [#55154](https://github.com/BerriAI/litellm/issues/55154): TTFT of 45–55 s for Inkling-2-Mini through LiteLLM, against under 5 s direct.
   - [#43696](https://github.com/BerriAI/litellm/pull/43696): the router can send OpenAI tool-calling requests to Anthropic deployments.
   - [#55919](https://github.com/BerriAI/litellm/issues/55919) (closed): the Responses API refused `reasoning.effort` once a Router registered the model.

## 6. What This Means for Application Developers
- **Pinning:** avoid 1.111.x pip installs with a DB until the prisma fix is backported. Pin `prisma<0.15`, or use the LTS line (1.108.24) for stability.
- **Security posture:** if you rely on per-agent or per-team scoping, test A2A-via-chat-completions and `/key/generate` explicitly. Scan images for the protobuf CVE until upstream resolves it.
- **Cost accuracy:** reconcile spend if you use YAML anchors in model info, `custom_cost_per_token` with Anthropic caching, or the new Vertex DeepSeek rows. Don't set `max_output_tokens` from the cost map for those rows.
- **Streaming:** don't treat a closed stream as success unless you saw `message_stop`. Configure fallbacks with the `/v1/messages` stream error behavior in mind.
- **MCP OAuth clients:** expect token-refresh handling to change (`invalid_grant` instead of 502) once #56277 merges.
- **Ollama:** prefer `ollama_chat/` so the model's own chat template is used.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*