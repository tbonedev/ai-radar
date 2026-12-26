# AI Infrastructure Digest 2026-12-26

> Generated: 2026-12-26 13:56 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Report: 2026-12-26

**Coverage:** today's input covers only Dify (application platform) and LiteLLM (LLM gateway). It includes no inference engine, local runtime or fine-tuning framework, so conclusions apply to the upper layers of the stack.

## 1. Ecosystem Overview

Neither project released in the last 24h, and both digests are dominated by correctness work. The common risk is **silent failure**: operations that lose data, ignore settings or misreport usage without an obvious error. LiteLLM's pressure points are protocol translation, spend accounting and guardrails; Dify's are Agent behaviour, RAG ingestion and retrieval, and background tasks. No performance benchmarks or new backends appear.

## 2. Activity Comparison

| Project | Issues cited in digest | PRs cited in digest | PRs updated (sample shown) | Release |
|---|---|---|---|---|
| **Dify** | 13 | 12 | 91 (20) | None |
| **LiteLLM** | 21 | 19 | 500 (20) | None |

- Total issue counts were not provided. "Cited" counts reflect digest selection, not project volume.
- LiteLLM's 500 is a round number that may be a fetch cap, so don't treat the ratio to Dify as exact. Its PR comment counts were also unavailable.

## 3. Model Support Race

**No model or architecture support shipped in a release today.** Only LiteLLM shows model-related activity, and it is cost-map and provider metadata:

| Item | Scope | State |
|---|---|---|
| [#61730](https://github.com/BerriAI/litellm/pull/61730) | Audit of EmpirioLabs, Oathbreaker, Lyceum, OCI, Mistral | Open |
| [#61793](https://github.com/BerriAI/litellm/pull/61793) | Lyceum GLM-5.4 | Closed, apparently folded into #61730 |
| [#61804](https://github.com/BerriAI/litellm/pull/61804) | Oathbreaker DeepSeek V4.1 Flash context window raised to 1,048,576 | Closed, apparently folded into #61730 |
| [#61817](https://github.com/BerriAI/litellm/pull/61817) | EmpirioLabs models | Closed, apparently folded into #61730 |

Dify reports nothing. With one active project and no engine data, there is no meaningful leader to name.

## 4. Performance Frontier

**There is no data on KV cache, inference batching, quantization, distributed serving or kernels.** The related work is at the database and control-plane level:

- **Batch accounting:** LiteLLM [#29337](https://github.com/BerriAI/litellm/pull/29337) says only the first 100 daily-spend transactions per flush were processed and the rest dropped. It is closed with merge status unknown.
- **Database behaviour:** LiteLLM has 30+ day spend reports failing behind PgBouncer ([fix open](https://github.com/BerriAI/litellm/pull/61815)). Dify reports [slow, wasted full-text scans](https://github.com/langgenius/dify/issues/49564) during knowledge base deletion.
- **Maintainability:** LiteLLM is unifying its pass-through request path, and Dify is migrating to `session_factory`. Neither digest reports a speed gain from these.

## 5. Layer Positioning

| Layer | Project | Today's focus | Typical failure impact |
|---|---|---|---|
| Application / orchestration | Dify | Agents, RAG, workflows | Wrong or incomplete answers, stalled workflows |
| Gateway | LiteLLM | API translation, spend, routing, guardrails | Billing errors, policy bypass, duplicate calls |
| Serving engine | Not covered | No data | No data |
| Local runtime | Not covered | No data | No data |
| Training / fine-tuning | Not covered | No data | No data |

## 6. Trend Signals

These are signals from one day and two projects, not established industry trends.

1. **Successful status does not mean correct behaviour.**
   - LiteLLM: streamed Cohere pass-through calls [logged at $0](https://github.com/BerriAI/litellm/pull/61816), and SambaNova [images silently dropped](https://github.com/BerriAI/litellm/issues/61689).
   - Dify: [`top_k` ignored](https://github.com/langgenius/dify/issues/49576), and [CRLF lines dropped](https://github.com/langgenius/dify/issues/49581) from Agent shell output.
   - **Action:** assert on outputs, result counts and token usage, not only HTTP status.
2. **Guardrails need per-path testing.** LiteLLM's content filter [missed streamed `/v1/responses`](https://github.com/BerriAI/litellm/issues/61673). The issue is closed, but the fix PR isn't shown, so verify it in your build.
3. **Protocol translation is a compatibility risk.** Several LiteLLM PRs on thinking and web search carry upgrade or rollback caveats. **Action:** test both directions and keep mixed-version windows short.
4. **Agent reliability is still maturing.** Dify has open problems in retrieval, file context and tool output. **Action:** check [human-input timeouts on PostgreSQL](https://github.com/langgenius/dify/issues/48456), where no fix appears in the sample.
5. **Retries and fallbacks need application-level safeguards.** LiteLLM may [execute a request more than once](https://github.com/BerriAI/litellm/issues/55036), and some quota failures arrive as HTTP 200 and [don't trigger fallback](https://github.com/BerriAI/litellm/issues/38535). **Action:** make side effects idempotent and check `stop_reason`.

**Priority for decision-makers:** reconcile gateway spend against provider invoices, verify streaming guardrails, and audit RAG ingestion completeness. To compare model support and performance, add engine sources such as vLLM, SGLang, llama.cpp and Ollama to this run.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest: 2026-12-26

## Today's Highlights
No release shipped in the last 24h. Activity centres on correctness bugs in Agent behaviour, RAG retrieval and ingestion, and background tasks. The most pressing is a human-input timeout task that reportedly [fails on every run on PostgreSQL](https://github.com/langgenius/dify/issues/48456). Several other bugs already have open fix PRs, including [OneDrive pagination](https://github.com/langgenius/dify/pull/49574) and [stale file context in classic Agents](https://github.com/langgenius/dify/pull/49619).

## New Model & Hardware Support
Nothing in today's data.

## Performance & Optimization
- **Knowledge base deletion:** [#49564](https://github.com/langgenius/dify/issues/49564) reports slow full-text scans whose results are discarded in workspaces with more than 256 conversations. No timings are given, and no fix PR appears in the sample.
- **DB session refactors:** these migrate code to `session_factory` as maintainability work, with no performance claims.
  - [#49509](https://github.com/langgenius/dify/pull/49509): provider update on message creation (waiting for author)
  - [#49583](https://github.com/langgenius/dify/pull/49583): `ToolLabelManager` (waiting for author)

## Stability & Regressions
Ranking is by likely impact, based on issue and PR summaries. "No fix seen" means none appears among the 20 PRs shown, out of 91 updated.

| Severity | Problem | Fix status |
|---|---|---|
| High | [#48456](https://github.com/langgenius/dify/issues/48456): `human_input_form_timeout.check_and_resume` fails on PostgreSQL (`character varying = uuid`); 4 👍 | No fix seen |
| High | [#38518](https://github.com/langgenius/dify/issues/38518): deleting a knowledge base during indexing orphans segments, child chunks and pgvector tables | No fix seen |
| High | [#49581](https://github.com/langgenius/dify/issues/49581): Agent shell output drops every CRLF-terminated line | No fix seen |
| High | [#49576](https://github.com/langgenius/dify/issues/49576): Agent v2 `knowledge_base_search` ignores `top_k` (8 configured, 2 returned) on 1.21.0 | No fix seen |
| High | [#49571](https://github.com/langgenius/dify/issues/49571): knowledge pipeline skips OneDrive files after an empty page | [PR #49574](https://github.com/langgenius/dify/pull/49574) open |
| Medium | Classic Agent can answer from an earlier upload instead of the latest one | [PR #49619](https://github.com/langgenius/dify/pull/49619) open |
| Medium | Concurrent inserts can record one node execution twice | [PR #48930](https://github.com/langgenius/dify/pull/48930) open |
| Medium | Chunk cleanup strips Markdown markers, `$` in `$100` and the dot in `.NET` | [PR #48928](https://github.com/langgenius/dify/pull/48928) open |
| Medium | Zero-norm vectors produce `NaN` in weighted rerank | [PR #49266](https://github.com/langgenius/dify/pull/49266) open |
| Medium | Tablestore full-text search can raise `KeyError: 'score'` on zero BM25 scores | [PR #49542](https://github.com/langgenius/dify/pull/49542) open |
| Medium | [#49565](https://github.com/langgenius/dify/issues/49565): web app OAuth returns to `http://` when TLS terminates in front of the bundled Nginx | No fix seen |
| Low | [#49569](https://github.com/langgenius/dify/issues/49569): legacy XLS extraction adds `.0` to integer IDs | No fix seen |
| Low | cURL import in HTTP Request nodes can alter or drop query values | [PR #48929](https://github.com/langgenius/dify/pull/48929) open |
| Low | Agent monitoring "Active Users" counts returning users repeatedly | [PR #46434](https://github.com/langgenius/dify/pull/46434) open |

**Engineering health:**
- [#49551](https://github.com/langgenius/dify/issues/49551): two import-linter contracts are broken but reported as kept, because 56 folders lack `__init__.py`.
- [#47434](https://github.com/langgenius/dify/issues/47434): tracks flaky tests that remove PRs from the merge queue.

## What This Means for Application Developers
- **Human-in-the-loop on PostgreSQL:** check your logs for the [timeout task error](https://github.com/langgenius/dify/issues/48456), and don't rely on form timeouts to resume workflows until it's resolved.
- **Agent v2 retrieval:** verify how many results you [actually get back](https://github.com/langgenius/dify/issues/49576) before tuning prompts or `top_k`.
- **Knowledge bases:** let indexing finish [before deleting](https://github.com/langgenius/dify/issues/38518). For OneDrive sources, [check that all files were ingested](https://github.com/langgenius/dify/issues/49571).
- **In progress:**
  - [Console deletion of historical app logs](https://github.com/langgenius/dify/pull/48575) for workspace owners
  - [`reset_on_change` for tool parameters](https://github.com/langgenius/dify/pull/43040)
- **Requested, not committed:**
  - [Agent V2 execution logs](https://github.com/langgenius/dify/issues/42265)
  - [Secret environment variables for model provider credentials](https://github.com/langgenius/dify/issues/42450)
  - [Opt-in upgrades for existing Agent App conversations](https://github.com/langgenius/dify/issues/48724)

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest: 2026-12-26

## 1. Today's Highlights
No releases landed in the last 24h. The main themes are correctness in Anthropic/Responses API translation, spend accounting on pass-through routes, and a new regression where 30+ day spend reports return 500 behind PgBouncer, which already has a fix PR open. A P1 report that the content filter guardrail did not scan streamed `/v1/responses` output is now closed.

## 2. Releases & Breaking Changes
No new releases. These open PRs carry compatibility caveats and are held for maintainer sign-off:

- [#61682](https://github.com/BerriAI/litellm/pull/61682): keeps Claude conversations working after a rollback to an older LiteLLM. In mixed-version fleets, a Bedrock Converse request that previously got an answer would now get a 400.
- [#61624](https://github.com/BerriAI/litellm/pull/61624): returns the thinking binding-mismatch 400 when another LiteLLM proxy relays it. Some requests that got a fallback answer would now fail.
- [#61775](https://github.com/BerriAI/litellm/pull/61775): web search interception fix. One caveat can turn a 200 into a provider 4xx for some providers.
- [#61746](https://github.com/BerriAI/litellm/pull/61746): keeps older streamed Claude chats with an unrun web search working after upgrade. Also held pending a live Vertex AI run.

## 3. New Model & Hardware Support
The changes are cost-map and provider metadata only; there are no new backends or quantization formats.

- [#61730](https://github.com/BerriAI/litellm/pull/61730) (open): rolling audit covering EmpirioLabs, Oathbreaker, Lyceum, OCI and Mistral, including cached-token billing for EmpirioLabs.
- These related PRs are closed, and their changes appear to be covered by #61730:
  - [#61793](https://github.com/BerriAI/litellm/pull/61793): Lyceum GLM-5.4
  - [#61804](https://github.com/BerriAI/litellm/pull/61804): Oathbreaker DeepSeek V4.1 Flash context window, 524,288 → 1,048,576
  - [#61817](https://github.com/BerriAI/litellm/pull/61817): EmpirioLabs models
- [#61554](https://github.com/BerriAI/litellm/pull/61554) (open): fixes for google-genai clients on `/v1beta/decisions`, covering untyped image type detection and choice confidence.

## 4. Performance & Optimization
No throughput or latency benchmarks appear in today's data. The related operational work is:

- [#60943](https://github.com/BerriAI/litellm/pull/60943) (open): keeps agent reads responding while the history migration waits on a slow query. It needs a migrations code-owner approval.
- [#29337](https://github.com/BerriAI/litellm/pull/29337) (closed; merge status not shown): batched daily spend processing. The PR says only the first 100 transactions per flush were processed and the rest silently dropped. **Verify this in your version if you have high key or model cardinality.**
- Pass-through refactor series: [#61810](https://github.com/BerriAI/litellm/pull/61810), [#61811](https://github.com/BerriAI/litellm/pull/61811), [#61818](https://github.com/BerriAI/litellm/pull/61818) and [#61822](https://github.com/BerriAI/litellm/pull/61822) unify how requests are built, checked, sent and priced.

## 5. Stability & Regressions

| Severity | Item | Status / Fix |
|---|---|---|
| Critical | [#61673](https://github.com/BerriAI/litellm/issues/61673): content filter skips streamed `/v1/responses`, leaking blocked words and PII while logging `success` | Closed (fix PR not shown) |
| High | [#61803](https://github.com/BerriAI/litellm/issues/61803): `/user/daily/activity/aggregated` returns 500 for 30+ days in PgBouncer mode, since 1.114.0 | Open; fix in [#61815](https://github.com/BerriAI/litellm/pull/61815) |
| High | Streamed Cohere v2 pass-through calls logged with 0 tokens and $0, bypassing budgets | Fix open: [#61816](https://github.com/BerriAI/litellm/pull/61816) |
| High | [#55036](https://github.com/BerriAI/litellm/issues/55036): connection lost after the provider read the request leads to two retries, then fallback (duplicate execution risk) | Open |
| Medium | [#41385](https://github.com/BerriAI/litellm/issues/41385): `/v1/responses` fallback to a chat-completions-only deployment fails with a masked `AuthenticationError` | Open |
| Medium | [#61694](https://github.com/BerriAI/litellm/issues/61694): `acompletion(stream=True, complete_response=True)` raises `MidStreamFallbackError` | Open |
| Medium | [#61689](https://github.com/BerriAI/litellm/issues/61689): `sambanova` silently drops all images if one is unaccepted | Open |
| Medium | Claude `/v1/responses` web search follow-ups returning 400 after #61246 | [#61813](https://github.com/BerriAI/litellm/pull/61813) closed (merge status not shown) |
| Medium | [#61524](https://github.com/BerriAI/litellm/issues/61524): `block_code_execution` rewrites `\n`, breaking JSON | Closed |
| Low | [#33967](https://github.com/BerriAI/litellm/issues/33967): `custom_openai` drops `prompt_tokens_details` (cached tokens) | Open |
| Low | [#61790](https://github.com/BerriAI/litellm/issues/61790): OTel `finish_reasons` sent as a JSON string, not `string[]` | Open |
| Low | [#37278](https://github.com/BerriAI/litellm/pull/37278): `AttributeError` on shutdown in Redis cluster mode skips cleanup and flushes | Fix PR open |

Also closed today:
- [#61565](https://github.com/BerriAI/litellm/issues/61565): text segments merged across reasoning in Responses streams
- [#61595](https://github.com/BerriAI/litellm/issues/61595): `TextCompletionResponse(stream=True)` discards choices
- [#45796](https://github.com/BerriAI/litellm/issues/45796): empty tool-call messages in OTel
- [#61599](https://github.com/BerriAI/litellm/issues/61599): `/key/delete` reports nonexistent keys as deleted
- [#61693](https://github.com/BerriAI/litellm/issues/61693): team admin budget edits not saved

## 6. What This Means for Application Developers
- **Guardrails:** test streaming and non-streaming paths separately on each endpoint you use. Confirm the [#61673](https://github.com/BerriAI/litellm/issues/61673) fix is in your build before relying on post-call filtering for `/v1/responses`.
- **Spend tracking:** reconcile proxy spend against provider invoices, especially for pass-through routes.
- **Retries:** make side-effecting requests safe to repeat, given [#55036](https://github.com/BerriAI/litellm/issues/55036).
- **Quota exhaustion:** some providers report it as HTTP 200 with a failure `stop_reason`, so fallbacks don't engage ([#38535](https://github.com/BerriAI/litellm/issues/38535)). Check `stop_reason` in your application for now. Proactive quota-aware routing has also been requested in [#61602](https://github.com/BerriAI/litellm/issues/61602) and [#34734](https://github.com/BerriAI/litellm/issues/34734).
- **Upgrades:** if you keep long Claude conversations with thinking or web search, test both upgrade and rollback, and avoid prolonged mixed-version fleets.
- **Feature requests to watch:**
  - [#46692](https://github.com/BerriAI/litellm/issues/46692): opt out of MCP tool-name prefixes
  - [#61415](https://github.com/BerriAI/litellm/issues/61415): unused-budget rollover
  - [#60995](https://github.com/BerriAI/litellm/issues/60995): OCSF security events
  - [#61418](https://github.com/BerriAI/litellm/issues/61418): skill discovery for `llm_api_routes` keys

*Data note: PR comment counts were unavailable, so the 20 PRs sampled from 500 may not be the most discussed.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*