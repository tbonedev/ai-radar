# AI Infrastructure Digest 2026-12-29

> Generated: 2026-12-29 15:35 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Report: 2026-12-29

**Coverage:** this report covers only Dify (application and RAG platform) and LiteLLM (LLM gateway). No inference engine, local runtime or fine-tuning digest was provided, so it can't describe the state of those layers.

## 1. Ecosystem Overview
Today's activity in both projects centers on correctness rather than new capability. The most serious reports involve silent failures: data deleted, filters or score thresholds ignored, budgets not enforced and costs misreported. MCP integration is an active area in both. Neither project released in the last 24 hours.

## 2. Activity Comparison

| Project | Issues cited | PRs cited | Total volume | Release (24h) | Main theme |
|---|---|---|---|---|---|
| **Dify** | 24 | 11 | 450 PRs updated; issue total not reported | None | Retrieval and knowledge-base correctness |
| **LiteLLM** | 24 | 16 | Not reported | None | Cost and budget accuracy, proxy and MCP resilience |

Cited counts are unique linked items in each digest, including older and closed ones. They reflect what was selected for the digest and don't measure project velocity.

## 3. Model Support Race
**Neither project shows newly shipped model or architecture support, so there is no leader today.** LiteLLM has more provider and model work pending.

| Area | Dify | LiteLLM |
|---|---|---|
| New providers | None | [NexRoute](https://github.com/BerriAI/litellm/pull/61170) (open PR); [Maple Proxy](https://github.com/BerriAI/litellm/issues/58962) (request) |
| Model compatibility | [Agent V2 tool-call policy](https://github.com/langgenius/dify/issues/42092) for custom models (request) | [Claude 5.6 history migration fix](https://github.com/BerriAI/litellm/pull/62303) (open; Anthropic direct and Vertex only) |
| Gaps | None reported | [Bedrock task budgets](https://github.com/BerriAI/litellm/issues/62216) return 400; [Grok and Kimi reject forwarded `temperature`](https://github.com/BerriAI/litellm/issues/49366) |
| Deprecations | [`gpt-4o-mini-transcribe` shutdown](https://github.com/langgenius/dify/issues/49791) on 2027-02-26 | None reported |

## 4. Performance Frontier
The data shows **no work on KV cache, inference batching, quantization, distributed serving or kernels**. The optimization effort here is in the serving path around the model.

| Focus | Evidence | Status |
|---|---|---|
| Failover latency | LiteLLM: [40–137 s hangs](https://github.com/BerriAI/litellm/issues/47481) on a stopped backend; reporter measured 0.09 s with the aiohttp transport disabled | Issue |
| Logging and analytics cost | LiteLLM: [one field is about 65% of each SpendLogs row](https://github.com/BerriAI/litellm/issues/41499); [daily totals for spend UI](https://github.com/BerriAI/litellm/pull/57993) | Request; draft PR |
| Concurrency | Dify: [move encoding detection off the gevent hub](https://github.com/langgenius/dify/pull/49878) | Draft PR |
| Memory bounds | Dify: [stream size-capped downloads](https://github.com/langgenius/dify/pull/49895) | Open PR |
| Database connections | Dify: [isolate vector migration sessions](https://github.com/langgenius/dify/pull/48452) | Open PR |

## 5. Layer Positioning

| Layer | Project | Role | Dominant risk today |
|---|---|---|---|
| Application and orchestration | Dify | Workflows, agents, RAG | Wrong retrieval results or lost knowledge-base data |
| Gateway | LiteLLM | Provider abstraction, access control, spend tracking, MCP proxy | Access, budget and billing errors |
| Serving engine | Not covered | | |
| Local runtime | Not covered | | |
| Training and fine-tuning | Not covered | | |

## 6. Trend Signals

**1. Cost data needs independent verification.**
- Dify [reports unknown custom-model costs as zero](https://github.com/langgenius/dify/issues/46594).
- LiteLLM has open fixes for [double charging](https://github.com/BerriAI/litellm/pull/62311) and [$0 charges on broken streams](https://github.com/BerriAI/litellm/pull/56858).
- *Action:* reconcile against provider invoices, and treat zero cost as possibly unknown.

**2. Configured controls may not be applied.**
- LiteLLM: [an empty `models` list grants all models](https://github.com/BerriAI/litellm/issues/21540), and a [DB-stored budget is lost on restart](https://github.com/BerriAI/litellm/issues/36533).
- Dify: [score thresholds](https://github.com/langgenius/dify/issues/49821) and [metadata filtering](https://github.com/langgenius/dify/issues/49798) misbehave in specific setups.
- *Action:* add behavioral tests for limits and filters.

**3. MCP is moving into production concerns.**
- Dify has open OAuth fixes ([resource indicator](https://github.com/langgenius/dify/pull/49769), [metadata discovery](https://github.com/langgenius/dify/pull/49768)).
- LiteLLM has an open PR for [per-tool, per-user and per-team rate limits](https://github.com/BerriAI/litellm/pull/56539).
- *Watch:* authentication, quotas and error semantics.

**4. Provider abstraction is leaky for reasoning and tool calls.**
- LiteLLM reports [dropped reasoning chunks](https://github.com/BerriAI/litellm/issues/48401), [unclamped thinking budgets](https://github.com/BerriAI/litellm/issues/62018) and [PII placeholders left in tool arguments](https://github.com/BerriAI/litellm/issues/31950).
- *Action:* test multi-turn agent flows for each model and provider pair, including model switches mid-conversation.

**5. Auditability is an emerging request.**
- LiteLLM has an open PR for [signed inference receipts](https://github.com/BerriAI/litellm/pull/62326), and there is a request for [attested enclave inference](https://github.com/BerriAI/litellm/issues/58962).
- These are early signals from single items, not yet a trend across projects.

**Priority checks this week**
- **Dify:** verify knowledge filters on [converted chat apps](https://github.com/langgenius/dify/issues/49863), and avoid [concurrent child-chunk edits](https://github.com/langgenius/dify/issues/49875).
- **LiteLLM:** set model access explicitly, test failover, and verify [ARM64 image architecture](https://github.com/BerriAI/litellm/issues/47887) before upgrading.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest: 2026-12-29

## Today's Highlights
Retrieval and knowledge-base correctness dominate today's reports, including a [batch edit that can silently delete child chunks](https://github.com/langgenius/dify/issues/49875) and a [chat app conversion that drops knowledge filters](https://github.com/langgenius/dify/issues/49863). Both already have open fix PRs. There is also a new [proposal for an App Runtime Interface and dedicated App Runner](https://github.com/langgenius/dify/issues/49774), and no release in the last 24 hours.

## New Model & Hardware Support
No new models, backends or quantization formats appear in today's data.

- **Speech-to-text deprecation:** OpenAI shuts down `gpt-4o-mini-transcribe` on **February 26, 2027** ([#49791](https://github.com/langgenius/dify/issues/49791)). [PR #49874](https://github.com/langgenius/dify/pull/49874) moves the web E2E defaults to `gpt-transcribe`.
- **Agent V2 compatibility:** [#42092](https://github.com/langgenius/dify/issues/42092) asks for a clearer policy on custom models that declare tool-call support but face the same name-based baseline as predefined models.

## Performance & Optimization
No benchmarks or throughput figures were reported. The relevant work is still in open PRs:

- **Gevent blocking:** [PR #49878](https://github.com/langgenius/dify/pull/49878) (draft) keeps RAG encoding detection off the gevent hub. It covers only the gevent case, not the native executor path.
- **Download memory:** [PR #49895](https://github.com/langgenius/dify/pull/49895) streams size-capped downloads, including plugin packages, so the size limit actually bounds memory.
- **Database sessions:** The explicit-session refactor ([#45584](https://github.com/langgenius/dify/issues/45584)) continues. [PR #48452](https://github.com/langgenius/dify/pull/48452) isolates vector migration sessions per dataset, addressing early route flushes and held connections.

## Stability & Regressions
Ranked by likely impact. "No fix seen" refers only to the 20 PRs shown, out of 450 updated.

**High: data loss or wrong results**

| Issue | Problem | Fix |
|---|---|---|
| [#49875](https://github.com/langgenius/dify/issues/49875) | A stale batch edit can silently delete current child chunks and their search entries | [PR #49882](https://github.com/langgenius/dify/pull/49882) |
| [#49863](https://github.com/langgenius/dify/issues/49863) | Converting Basic Chat or Completion drops knowledge filters and weighted ranking | [PR #49879](https://github.com/langgenius/dify/pull/49879) |
| [#49888](https://github.com/langgenius/dify/issues/49888) | After switching to an earlier branch, history uses the regenerated answer | Reporter says earlier fix [#39032](https://github.com/langgenius/dify/pull/39032) is still open |
| [#49821](https://github.com/langgenius/dify/issues/49821) | Hybrid image retrieval ignores the score threshold with a text-only reranker | No fix seen |
| [#49842](https://github.com/langgenius/dify/issues/49842) | Missing summary scores can promote negative hits and change Top K | No fix seen |
| [#49798](https://github.com/langgenius/dify/issues/49798) | VikingDB applies metadata filters after `top_k`, returning too few or no results | No fix seen |
| [#49787](https://github.com/langgenius/dify/issues/49787) | ReAct knowledge routing sends the literal `{input}` to completion models | No fix seen |

**Medium: runtime failures and validation gaps**
- **Missing canvas node:** node start or finish events raise `TypeError` ([#49876](https://github.com/langgenius/dify/issues/49876)).
- **Node input handling:** failures on an unknown webhook `transfer_method` ([#49811](https://github.com/langgenius/dify/issues/49811)) and on empty knowledge retrieval variables ([#49808](https://github.com/langgenius/dify/issues/49808)).
- **Conversation variables:** switching a numeric value between integer and float fails ([#49864](https://github.com/langgenius/dify/issues/49864)).
- **Checklist gaps:** MCP required parameters are not validated ([#49866](https://github.com/langgenius/dify/issues/49866)), and Test Run can bypass validation ([#49838](https://github.com/langgenius/dify/issues/49838)).
- **False validation error:** loop break conditions referencing child outputs show "Invalid variable" ([#49884](https://github.com/langgenius/dify/issues/49884); fix in [PR #49885](https://github.com/langgenius/dify/pull/49885)).

**Observability and cost accounting**
- Unknown custom-model costs are reported as zero, overriding Langfuse pricing ([#46594](https://github.com/langgenius/dify/issues/46594), 1.19.0).
- HTTPS trace exports can time out after a failed proxy TLS handshake ([#46987](https://github.com/langgenius/dify/issues/46987)).
- LogStore raises `TypeError` on numeric strings ([#49789](https://github.com/langgenius/dify/issues/49789)) and counts runs outside the requested time range ([#49788](https://github.com/langgenius/dify/issues/49788)).
- Paused runs are missing from the Console status breakdown ([#49790](https://github.com/langgenius/dify/issues/49790)).

**Integration fixes in review**
- **MCP OAuth:** [PR #49769](https://github.com/langgenius/dify/pull/49769) sends the RFC 8707 resource indicator to prevent 401s. [PR #49768](https://github.com/langgenius/dify/pull/49768) probes issuer-path metadata before the host root.
- **File previews:** [PR #44842](https://github.com/langgenius/dify/pull/44842) re-signs expired URLs in workflow run logs.

## What This Means for Application Developers
- **Check converted apps.** If you converted a Basic Chat or Completion app to a workflow, confirm that its knowledge filters and ranking weights survived.
- **Test retrieval settings.** Don't assume score thresholds, Top K or metadata filters behave as configured in the affected setups above.
- **Avoid concurrent child-chunk edits** until [PR #49882](https://github.com/langgenius/dify/pull/49882) lands.
- **Verify cost dashboards.** A zero cost for a custom model may mean the price is unknown rather than free.
- **Plan the transcription switch.** If your deployment uses `gpt-4o-mini-transcribe`, migrate before February 26, 2027.
- **Agent V2 debugging:** the request for tool-call and reasoning-step logs ([#42265](https://github.com/langgenius/dify/issues/42265)) is closed and labeled `no-issue-activity`, so don't count on it being delivered.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest: 2026-12-29

## 1. Today's Highlights
No releases shipped in the last 24h. The main themes are cost and budget accuracy (double charging, unrecorded batch spend, budgets lost on restart) and proxy and MCP resilience. Fixes are open for [double charging on proxy-rejected responses](https://github.com/BerriAI/litellm/pull/62311), [lost config writes under parallel saves](https://github.com/BerriAI/litellm/pull/62288) and [startup failure when an OpenAPI spec host is down](https://github.com/BerriAI/litellm/pull/62284).

## 3. New Model & Hardware Support
Nothing new is shown as merged.

**Providers**
- **NexRoute:** an [open PR](https://github.com/BerriAI/litellm/pull/61170) adds it as an OpenAI-compatible provider, with pricing rows for its catalog.
- **Maple Proxy:** [requested](https://github.com/BerriAI/litellm/issues/58962) as a first-class `maple/<model>` provider for attested, encrypted enclave inference.
- **Request tracker:** new model, provider and endpoint requests are collected in [#18686](https://github.com/BerriAI/litellm/issues/18686).

**Model compatibility**
- **Claude 5.6:** an [open PR](https://github.com/BerriAI/litellm/pull/62303) fixes moving a chat with hosted MCP, web search and function call history from Opus 4.6. It covers Anthropic direct and Vertex AI only; Bedrock is unchanged.
- **Bedrock task budgets:** the `task-budgets-2026-03-13` beta is [dropped on Invoke and Converse](https://github.com/BerriAI/litellm/issues/62216), so `output_config.task_budget` returns 400.

**Hardware**
- **ARM64:** the `linux/arm64` image for `v1.83.14-stable` [contains x86-64 binaries](https://github.com/BerriAI/litellm/issues/47887) and will not start on native ARM Linux.

## 4. Performance & Optimization
No throughput benchmarks or kernel work appear in today's data.

- **Failover latency:** requests to a stopped backend [hang 40–137 s](https://github.com/BerriAI/litellm/issues/47481) on the aiohttp transport. The reporter measured 0.09 s with `DISABLE_AIOHTTP_TRANSPORT=True` and 1.2 s with `AIOHTTP_TTL_DNS_CACHE=0`.
- **SpendLogs size:** `model_map_information` is reported as [about 65% of every row](https://github.com/BerriAI/litellm/issues/41499); the request is to make it optional.
- **Spend UI:** an [open draft PR](https://github.com/BerriAI/litellm/pull/57993) reads per-user team spend from daily totals instead of summing request logs. It is stacked on #61326.
- **Guardrail metrics:** an [open PR](https://github.com/BerriAI/litellm/pull/60257) counts only the latency a during-call guardrail actually adds. This corrects the reported number and does not speed up requests.

## 5. Stability & Regressions
Ordered by my assessment of severity. "Closed" does not confirm a fix, as the data does not show how items were resolved.

**High: security, availability and spend control**
- [#21540](https://github.com/BerriAI/litellm/issues/21540): an empty `models` list grants all models, while an empty MCP server list grants none.
- [#36533](https://github.com/BerriAI/litellm/issues/36533): a DB-stored `litellm_settings.max_budget` is not applied after a proxy restart.
- [#59059](https://github.com/BerriAI/litellm/issues/59059): pass-through managed batches are retired without their cost being recorded.
- [#47481](https://github.com/BerriAI/litellm/issues/47481): the upstream hang described above.
- [#47887](https://github.com/BerriAI/litellm/issues/47887): the broken ARM64 image.
- [#61985](https://github.com/BerriAI/litellm/issues/61985) (closed): a per-key model RPM/TPM limit of `0` was treated as unlimited.

**Medium: correctness**
- [#31950](https://github.com/BerriAI/litellm/issues/31950): Presidio does not restore PII placeholders inside `tool_calls[].function.arguments`.
- [#62018](https://github.com/BerriAI/litellm/issues/62018): client-sent `thinking.budget_tokens` is not clamped, causing 400s on strict upstreams.
- [#49366](https://github.com/BerriAI/litellm/issues/49366): Bedrock Converse sends `temperature` to Grok 4.6/4.7 and Kimi K3, which reject it, even with `drop_params=True`.
- [#48401](https://github.com/BerriAI/litellm/issues/48401): OpenRouter streaming drops chunks that carry only `reasoning_details`, including Claude signatures.
- [#59368](https://github.com/BerriAI/litellm/issues/59368): sync Anthropic streaming logged 10 output tokens where async logged 2702.
- [#62037](https://github.com/BerriAI/litellm/issues/62037): `isdigit()` guards let Unicode superscripts crash `int()`.
- [#62290](https://github.com/BerriAI/litellm/issues/62290): OpenTelemetry cache attributes are missing or inconsistent.

**Recently closed**
- [#54855](https://github.com/BerriAI/litellm/issues/54855): thinking block reordering broke Claude 5.x replay.
- [#47918](https://github.com/BerriAI/litellm/issues/47918): `/v1/responses` returned 500 on valid assistant history.
- [#51404](https://github.com/BerriAI/litellm/issues/51404): failed native Gemini deployments never entered cooldown.
- [#62032](https://github.com/BerriAI/litellm/issues/62032): the SQS logger lost events when sends failed.
- [#59635](https://github.com/BerriAI/litellm/issues/59635): `drop_params` was ignored for Anthropic `effort`.
- [#60797](https://github.com/BerriAI/litellm/issues/60797): Responses WebSocket mishandled key aliases on the first frame.

**Open fix PRs**
- [#62311](https://github.com/BerriAI/litellm/pull/62311): double charging of key, team and user.
- [#56858](https://github.com/BerriAI/litellm/pull/56858): Rust gateway charging $0 for broken or errored `/v1/messages` streams.
- [#62291](https://github.com/BerriAI/litellm/pull/62291): message redaction during content policy fallbacks.
- [#61976](https://github.com/BerriAI/litellm/pull/61976): thread and event loop leak in the sync timeout wrapper.
- [#62329](https://github.com/BerriAI/litellm/pull/62329): malformed URL ports raising a raw `ValueError` instead of an SSRF error.

## 6. What This Means for Application Developers
- **Set model access explicitly.** Do not rely on an empty `models` list to restrict a key or team.
- **Reconcile spend with provider invoices.** This matters most for streaming, pass-through batches and proxy-rejected responses. You currently [cannot tell from logs](https://github.com/BerriAI/litellm/issues/57795) whether a streamed cost used the provider's final usage.
- **Test failover against a stopped backend.** If you self-host backends in containers, consider the DNS TTL or transport workaround above.
- **Check tool arguments if you use PII unmasking.** Agents may receive literal placeholders such as `<PERSON_1…>`.
- **ARM users:** verify image architecture before upgrading or pinning.
- **Upcoming MCP features (all open PRs):**
  - [Per-tool, per-user and per-team rate limits](https://github.com/BerriAI/litellm/pull/56539)
  - [Custom `authorization_servers` per server](https://github.com/BerriAI/litellm/pull/62325)
  - [404 instead of 500 for unknown tools](https://github.com/BerriAI/litellm/pull/62298)
- **Also in progress:** [search tool fallbacks](https://github.com/BerriAI/litellm/pull/62317) and [opt-in signed inference receipts](https://github.com/BerriAI/litellm/pull/62326) for auditing which deployment served a response.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*