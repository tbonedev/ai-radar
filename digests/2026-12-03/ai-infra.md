# AI Infrastructure Digest 2026-12-03

> Generated: 2026-12-03 08:37 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Comparison — 2026-12-03

**Scope note:** Only two summaries were provided: Dify (an LLM application platform) and LiteLLM (an LLM gateway). No inference engine, local runtime or fine-tuning project was covered today, so those parts of the comparison are marked as gaps. Counts below are the ones named in each digest, not full tracker totals.

## 1. Ecosystem Overview
Today's data covers the application and gateway layers, not the serving layer. LiteLLM is moving its core into Rust (router-core and a native gateway), while Dify is stabilizing its Agent v2 and External Agent runtime. The most serious problems at both projects are about isolation and trust boundaries. Examples are cross-tenant cache leaks in LiteLLM, a permissive Agent Squid egress proxy in Dify, and Cloud moderation rejecting workflow apps. Both projects also have translation or protocol bugs around agents, MCP tools and image or tool-result handling. Neither digest reported benchmark numbers or new-model launches.

## 2. Activity Comparison

| Project | Issues named in digest | PRs named in digest | Release status |
|---|---|---|---|
| Dify | ~14 (4 closed today) | ~16 (several closed with unclear merge status) | No release in 24h; latest tag 1.20.0 |
| LiteLLM | ~30 (about 6 closed) | ~16 | v1.112.1 (mainline) and v1.108.23 (LTS); no changelog in the data |

Counts are my tally of the items each digest names, so they understate true volume. LiteLLM's tracker activity skews toward bug reports, and Dify's toward in-flight External Agent fixes. Dify has no release today. LiteLLM released two versions, but their contents are unknown, so its release activity can't be assessed.

## 3. Model Support Race
No project reported support for a new model or architecture.
- **LiteLLM:** It added a provider (APIMart, [#55971](https://github.com/BerriAI/litellm/pull/55971), open). The bugs it fixed or listed are about mapping existing models, such as Bedrock Llama usage, Mistral finish reasons and Claude 5.x replay.
- **Dify:** It reported nothing on model support. The closest item is the Langfuse zero-cost fix ([#46691](https://github.com/langgenius/dify/pull/46691), open).
- **Who is ahead:** Nobody can be named from this data. The race is normally decided at the engine layer, which is not covered today.

## 4. Performance Frontier
Today's effort is at the gateway and runtime level. KV cache, batching, quantization and kernel work are not covered.
- **Rate limiting in LiteLLM router-core:** itpm/otpm reserve-and-settle ([#55473](https://github.com/BerriAI/litellm/pull/55473), [#55474](https://github.com/BerriAI/litellm/pull/55474), [#55702](https://github.com/BerriAI/litellm/pull/55702)). A streamed response holds its full reservation until the minute ends.
- **Prompt-cache handling:** native breakpoint planning and savings credit ([#55728](https://github.com/BerriAI/litellm/pull/55728), [#54966](https://github.com/BerriAI/litellm/pull/54966)). The latter's live run predates some native features and leaves three edge cases unverified.
- **Event loop:** skipping a partial usage rebuild that costs hundreds of milliseconds on interrupted long streams ([#54820](https://github.com/BerriAI/litellm/pull/54820)).
- **Dify:** database session handling in `ToolManager` ([#47419](https://github.com/langgenius/dify/pull/47419)) and child-agent call delivery semantics ([#47716](https://github.com/langgenius/dify/pull/47716)). Neither reported measurements.

## 5. Layer Positioning

| Layer | Projects today | Notes |
|---|---|---|
| Application / agent platform | Dify | Workflows, External Agent, Cloud and Enterprise editions |
| LLM gateway | LiteLLM | Multi-provider routing, spend tracking, guardrails, with a Rust core in progress |
| Serving engine | Not covered | |
| Local runtime | Not covered | |
| Training / fine-tuning | Not covered | |

Dify and LiteLLM overlap only partly. Dify consumes models, and LiteLLM proxies them. Both carry some spend and observability logic, and Dify's Langfuse cost behavior depends on pricing metadata that gateways like LiteLLM also maintain.

## 6. Trend Signals
- **Isolation is the main risk.** LiteLLM has four open multi-tenant issues ([#29142](https://github.com/BerriAI/litellm/issues/29142), [#54172](https://github.com/BerriAI/litellm/issues/54172), [#41431](https://github.com/BerriAI/litellm/issues/41431), [#55486](https://github.com/BerriAI/litellm/issues/55486)). Dify's Squid proxy has a possible egress gap ([#47651](https://github.com/langgenius/dify/issues/47651)). Audit shared keys, guardrail opt-outs and egress rules.
- **Protocol translation is fragile.** Anthropic/Responses thinking-block replay ([#54855](https://github.com/BerriAI/litellm/issues/54855)), tool-result handling ([#36540](https://github.com/BerriAI/litellm/issues/36540)) and MCP image output ([#47653](https://github.com/langgenius/dify/issues/47653)) all fail in multi-turn agent flows. Test these flows before upgrading.
- **Gateways are moving to Rust.** The work is still in open PRs, so no release carries it yet.
- **Accounting is a quiet failure mode.** Wrong usage, finish reasons and cost metadata (#55758, #51389, #46691) mislead billing and truncation checks without raising errors.
- **FIPS and compliance:** Three competing PRs on the same gap ([#54430](https://github.com/BerriAI/litellm/pull/54430), [#55968](https://github.com/BerriAI/litellm/pull/55968), [#55965](https://github.com/BerriAI/litellm/pull/55965)) suggest enterprise demand. Only one should merge.

**What to watch:** whether the Rust router-core ships with a changelog, whether the Dify and LiteLLM isolation issues get fixes, and the 1.20.0 regressions (#47724, #47653). Both digests leave some merge outcomes unclear, so check upstream before relying on closed items.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest — 2026-12-03

Dify is an LLM app platform, not an inference engine, so the usual kernel, quantization and hardware sections have nothing to report today.

## Today's Highlights
- **No releases in the last 24h.** The newest tag is 1.20.0.
- **External Agent work is the main thread.** Several PRs fix editor and runtime behavior for Agent v2 / External Agent, and a new Agent Squid proxy and runtime appear in the bug reports.
- **Two Cloud and Enterprise regressions need attention.** Platform moderation rejects workflow apps (#47724), and Access Point queries Enterprise endpoints on non-Enterprise editions (#47727, with fix PR #47728).

## Releases & Breaking Changes
None in the last 24h.

- The Jina Reader adaptive crawl endpoints are retired. "Crawl sub-pages" in website sync now fails with a 404 ([#47689](https://github.com/langgenius/dify/issues/47689)). [#47733](https://github.com/langgenius/dify/pull/47733) removes the dead calls and fails fast with an actionable error. Sub-page crawling through Jina stays unavailable after this fix.
- [#47692](https://github.com/langgenius/dify/pull/47692) adds nullable `last_run_at` columns to `apps` and `agents`, so it needs a migration. It is closed in this data, so its merge status is unclear.
- [#47022](https://github.com/langgenius/dify/pull/47022) is still open. It adds Dify App Builder, which generates Workflow and Chatflow drafts from natural language. It is off by default behind `DIFY_BUILDER_ENABLED`.

## New Model & Hardware Support
Nothing today. The closest item is observability: [#46691](https://github.com/langgenius/dify/pull/46691) stops emitting a zero cost for models without pricing. Langfuse treats a supplied zero as authoritative and skips its own configured prices. The PR is still open.

## Performance & Optimization
No benchmarks or numbers were reported. Related work in flight:
- [#47419](https://github.com/langgenius/dify/pull/47419) moves `ToolManager` API provider reads from the global `db.session` to `Session(db.engine)`. It is part of the #45584 refactor, and the PR is waiting on the author.
- [#47716](https://github.com/langgenius/dify/pull/47716) persists child-call admission and delivery for agents. A parent waiting on a child gets distinct actionable, terminal, timeout and parent-closed outcomes, and a sibling's completion no longer satisfies the wait.

## Stability & Regressions
Ranked by severity:

1. **Cloud moderation rejects workflow apps** ([#47724](https://github.com/langgenius/dify/issues/47724), open, 1.20.0). Platform moderation receives the raw JSON body instead of the text. This follows #45987, which enforces moderation for Cloud AI-credit models. No fix PR is linked.
2. **Agent chat crash when an MCP tool returns an image** ([#47653](https://github.com/langgenius/dify/issues/47653), open). The error is `TypeError: Cannot use 'in' operator ... 'transferMethod'`. No fix PR is linked.
3. **Agent custom output disappears inside Loop / Iteration replies** ([#47578](https://github.com/langgenius/dify/issues/47578), open). No fix PR is linked.
4. **Agent runtime `DeleteJob` swallows errors** ([#47652](https://github.com/langgenius/dify/issues/47652), open). `os.RemoveAll` errors are discarded and the call returns `Deleted: true`. The same issue says `docker-compose.middleware.yaml` hardcodes `FORCE_VERIFYING_SIGNATURE: false`.
5. **Agent Squid proxy comment and config mismatch** ([#47651](https://github.com/langgenius/dify/issues/47651), open). The compose comment says the proxy allows only `agent_backend` and Dify API paths. `squid-agent.conf.template` ends with `http_access allow all`. This is a possible SSRF or egress-control gap, so check your deployment.
6. **Access Point calls Enterprise endpoints on Cloud and Community** ([#47727](https://github.com/langgenius/dify/issues/47727)). Fix: [#47728](https://github.com/langgenius/dify/pull/47728).
7. **Jina Reader sub-page crawl returns 404** ([#47689](https://github.com/langgenius/dify/issues/47689)). Fix: [#47733](https://github.com/langgenius/dify/pull/47733).
8. **Closed today:**
   - [#47657](https://github.com/langgenius/dify/issues/47657): OpenAPI job wait returned `running` after a concurrent Chatflow annotation reply had finished.
   - [#47564](https://github.com/langgenius/dify/issues/47564): evaluation CSV import dropped rows after an unclosed quote.
   - [#47527](https://github.com/langgenius/dify/issues/47527): custom tool import failed on Swagger 2.0 with `KeyError 'servers'`.
   - [#47526](https://github.com/langgenius/dify/issues/47526): tool node failed with "value must be a list" when an optional input was in variable mode with no variable selected.

External Agent fixes in flight:
- [#47721](https://github.com/langgenius/dify/pull/47721) scopes Last Run to the current binding.
- [#47719](https://github.com/langgenius/dify/pull/47719) validates output defaults against their declared types.
- [#47717](https://github.com/langgenius/dify/pull/47717) shows deleted external agents as disconnected.
- [#47718](https://github.com/langgenius/dify/pull/47718) shows confirmed cancellation in tests.

CI health: [#47434](https://github.com/langgenius/dify/issues/47434) tracks flaky tests that remove PRs from the merge queue.

## What This Means for Application Developers
- **Cloud users with workflow apps:** expect moderation false positives until #47724 is fixed. Consider a fallback or contact support.
- **Agents that use MCP tools returning images:** this can crash chat on 1.20.0 (#47653). Avoid image outputs or wait for a fix.
- **Self-hosters:** review `squid-agent.conf.template` and the middleware compose file. Set `FORCE_VERIFYING_SIGNATURE` deliberately.
- **Website ingestion through Jina:** drop "Crawl sub-pages", or switch crawlers.
- **Tracing with Langfuse:** the zero-cost fix in #46691 should restore Langfuse's own model pricing once merged.
- **Contributors:** a spec-driven development pilot is under way ([#47602](https://github.com/langgenius/dify/issues/47602), [#47729](https://github.com/langgenius/dify/pull/47729)). Storybook removal ([#47726](https://github.com/langgenius/dify/pull/47726)) and the oxlint changes ([#47731](https://github.com/langgenius/dify/pull/47731)) are closed in this data, so check whether they merged before relying on them.
- **Export logs:** CSV export for app and agent logs ([#46799](https://github.com/langgenius/dify/pull/46799)) is closed in this data. If it merged, it adds a unified operator CLI command.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-03

## 1. Today's Highlights
LiteLLM shipped **v1.112.1** (mainline) and **v1.108.23 (LTS)**. The data gives no release notes beyond the cosign verification boilerplate. On the PR side, work is concentrated on the Rust gateway and router-core: native `/v1/messages` serving, itpm/otpm token reservation and settlement, and prompt-cache breakpoint planning. The issue tracker is dominated by `llm translation` bugs, mostly Bedrock, Anthropic/Responses replay, and finish-reason or usage mapping.

## 2. Releases & Breaking Changes
- **v1.112.1**: The release body in the data is only the cosign verification block. It verifies the image `ghcr.io/berriai/litellm:v1.112.1` against the `BerriAI/project-releaser` workflow identity. No changelog was provided, so I can't list breaking changes.
- **v1.108.23 (LTS)**: The `lts` tag (`ghcr.io/berriai/litellm:lts`) tracks the newest LTS patch. Pin an explicit version if you need reproducible deploys.
- **Pending behavior changes (open PRs, not released):**
  - [PR #55489](https://github.com/BerriAI/litellm/pull/55489) deprecates `ModelRateLimitingCheck`. A hand-constructed instance would warn and enforce nothing.
  - [PR #55462](https://github.com/BerriAI/litellm/pull/55462) runs `enforce_model_rate_limits` in router-core. Each router would then enforce only its own `optional_pre_call_checks`. Before, the check sat on the process-wide `litellm.callbacks`, so every router in the process ran it.

## 3. New Model & Hardware Support
- **New provider:** [PR #55971](https://github.com/BerriAI/litellm/pull/55971) adds APIMart as an OpenAI-compatible provider. It covers chat completions, Responses and Messages, with spend tracking and an Admin UI add-model entry.
- **FIPS builds:** Three competing PRs ([#54430](https://github.com/BerriAI/litellm/pull/54430), [#55968](https://github.com/BerriAI/litellm/pull/55968), [#55965](https://github.com/BerriAI/litellm/pull/55965)) close the same gap. On the FIPS image, Vertex/GCS logins from AWS workload identity have Google's Rust SDK sign requests with RustCrypto, outside the AWS-LC FIPS module. Only one should merge. [PR #55972](https://github.com/BerriAI/litellm/pull/55972) fixes a similar gap in Redis TLS client-key decryption (PBKDF2 and AES), moving it to aws-lc-rs.
- **Feature request:** [Issue #36285](https://github.com/BerriAI/litellm/issues/36285) asked for Vertex AI RAG Engine as a vector store provider. It is closed, and the data doesn't say whether it was resolved or closed as stale.

## 4. Performance & Optimization
- **Router-core rate limiting:**
  - [PR #55473](https://github.com/BerriAI/litellm/pull/55473) reserves and settles itpm/otpm. Caveat: a streamed response holds its whole reservation until the minute ends.
  - [PR #55474](https://github.com/BerriAI/litellm/pull/55474) settles a stream's reservation when the stream ends. Streams without recoverable usage keep their reservations.
  - [PR #55702](https://github.com/BerriAI/litellm/pull/55702) reports an attempt's tokens to router-core as one typed `TokensUsed`.
- **Native gateway:**
  - [PR #55139](https://github.com/BerriAI/litellm/pull/55139) serves `/v1/messages` natively under `encrypted_content_affinity`.
  - [PR #54966](https://github.com/BerriAI/litellm/pull/54966) places `cache_control_injection_points` natively and credits the savings. Its PR text says the recorded live run predates native `tool_config` and the savings marker, and that three edge scenarios are unverified live.
  - [PR #55728](https://github.com/BerriAI/litellm/pull/55728) plans prompt-cache breakpoints per request format and provider rules.
  - [PR #55646](https://github.com/BerriAI/litellm/pull/55646) and [PR #55711](https://github.com/BerriAI/litellm/pull/55711) are refactors that prepare this work.
- **Event loop:** [PR #54820](https://github.com/BerriAI/litellm/pull/54820) skips the partial usage rebuild when token counting is disabled. The rebuild currently costs hundreds of milliseconds on the event loop for interrupted long streams and stalls health checks.
- **Observability:** [Issue #38052](https://github.com/BerriAI/litellm/issues/38052) reports that the OTel v2 metric reader hardcodes a 5s export interval. With cumulative histograms, every series is re-shipped 12 times a minute. The standard `OTEL_METRIC_EXPORT_INTERVAL` env var is ignored.

## 5. Stability & Regressions
Ranked by my judgment of severity. No fix PRs are linked in the data unless noted.

1. **Cross-tenant leaks and isolation (security-adjacent)**
   - [#29142](https://github.com/BerriAI/litellm/issues/29142): a cached `UserAPIKeyAuth` retains per-request `end_user_max_budget` across end users sharing one virtual key. This is the common OpenWebUI pattern.
   - [#54172](https://github.com/BerriAI/litellm/issues/54172): the Bedrock Converse `bedrock_tool_name_mappings` cache is process-global. It rewrites tool names across requests and API keys.
   - [#41431](https://github.com/BerriAI/litellm/issues/41431): key-level `opted_out_global_guardrails` is ignored when the key belongs to a team.
   - [#55486](https://github.com/BerriAI/litellm/issues/55486): DB-stored guardrails go silently inactive after a restart when `store_model_in_db` is unset.
2. **Agentic and tool-call correctness**
   - [#37031](https://github.com/BerriAI/litellm/issues/37031): MCP auto-execute (`require_approval: "never"`) hijacks client-side `tool_use` from Claude Code. Non-MCP tools then fail with "Error executing tool". This has the most comments (11).
   - [#54855](https://github.com/BerriAI/litellm/issues/54855): `/v1/responses` with Anthropic reorders thinking and text blocks on replay. Claude 5.x then rejects the conversation.
   - [#36540](https://github.com/BerriAI/litellm/issues/36540): the `/v1/messages`→Responses transform drops `tool_result` blocks containing `tool_reference`. Claude Code tool search fails with a 500.
   - [#55461](https://github.com/BerriAI/litellm/issues/55461) (closed): Bedrock Converse dropped `null` values from tool schemas.
   - [#38270](https://github.com/BerriAI/litellm/issues/38270) (closed): `/v1/responses` leaked Gemini thought signatures and foreign function-call IDs to other providers.
3. **Accounting and metadata**
   - [#51389](https://github.com/BerriAI/litellm/issues/51389): a shared YAML `model_info` alias contaminates metadata across models and misstates spend.
   - [#51456](https://github.com/BerriAI/litellm/issues/51456) (closed): Bedrock Llama native streaming dropped provider usage.
   - [#34378](https://github.com/BerriAI/litellm/issues/34378) (closed): custom `*_above_32k_tokens` pricing was ignored in cost calculation.
   - [#54595](https://github.com/BerriAI/litellm/issues/54595): a native Messages stream that ends without `message_stop` is recorded as a success.
   - [#55758](https://github.com/BerriAI/litellm/issues/55758): Mistral `model_length` is reported as `stop`, so truncated answers look complete.
4. **Connectivity, config and routing**
   - [#38178](https://github.com/BerriAI/litellm/issues/38178): `ssl_verify` is moved into `extra_body` for OpenAI-compatible providers, so custom CAs are never applied.
   - [#48589](https://github.com/BerriAI/litellm/issues/48589) (closed): sync `Router.completion` leaked a Redis connection per call when a deployment had an rpm/tpm limit.
   - [#51534](https://github.com/BerriAI/litellm/issues/51534): an unprefixed wildcard such as `gemini-*` routes but isn't listed in `/v1/models`.
   - [#33740](https://github.com/BerriAI/litellm/issues/33740): video endpoints can resolve to the wrong deployment when `hidden_params.model_id` is missing.
5. **Lower severity**
   - [#38459](https://github.com/BerriAI/litellm/issues/38459): `token_counter` raises on `input_audio` blocks, so the `/utils/token_counter` endpoint returns a 500.
   - [#55684](https://github.com/BerriAI/litellm/issues/55684): the OTel v1 path writes to an already-ended span.
   - [#54315](https://github.com/BerriAI/litellm/issues/54315): `JSONDecodeError` in the Ollama chat transformation.
   - [#37299](https://github.com/BerriAI/litellm/issues/37299): the Responses bridge emits one choice per output message item, so reasoning text can land in `choices[0]`.
   - [#46429](https://github.com/BerriAI/litellm/pull/46429) (PR): returns 404 for missing tags instead of 500.
   - [#50157](https://github.com/BerriAI/litellm/pull/50157) (PR): fixes `litellm_deployment_state` sticking at 2 after a cooldown.

## 6. What This Means for Application Developers
- **Multi-tenant proxies:** Audit your setup against #29142, #41431 and #55486. Don't rely on key-level guardrail opt-outs for keys that belong to teams. Check that DB guardrails are active after every restart.
- **Claude Code and agentic clients:** Don't mix MCP `require_approval: "never"` with clients that send their own tools (#37031). For Bedrock Converse, expect cross-request tool-name rewrites (#54172).
- **Responses API with Anthropic or Claude 5.x:** Multi-block thinking replay is fragile (#54855), and tool-search results can fail (#36540). Test multi-turn flows before upgrading.
- **Billing and observability:** Verify spend against provider invoices for Bedrock Llama streaming and for shared `model_info` YAML anchors. Don't treat Mistral `stop` as proof of a complete answer (#55758).
- **Upgrades:** Mainline is v1.112.1. Use LTS v1.108.23 if you prioritize stability. The release notes weren't in this data, so read the upstream changelog first. The Rust router-core and gateway work is still in open PRs and has no release behind it yet. Watch the rate-limit enforcement changes (#55462, #55489) if you use `enforce_model_rate_limits`.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*