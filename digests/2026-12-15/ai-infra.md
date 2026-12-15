# AI Infrastructure Digest 2026-12-15

> Generated: 2026-12-15 03:07 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Report, 2026-12-15

**Scope note:** Only two digests were supplied: Dify (an LLM application platform) and LiteLLM (an LLM gateway). There was no input for inference engines (vLLM, SGLang, llama.cpp), local runtimes (Ollama) or fine-tuning (Unsloth). Sections 3 and 4 are therefore thin, and I have not filled the gaps with outside claims. Counts below are items cited in the digests, not raw repository totals.

## 1. Ecosystem Overview

Neither project shipped a release in the last 24 hours. Today's work was about the control plane around models, not the models themselves: auth, budgets, session routing, observability and workflow state. Both projects have open correctness problems in accounting and persistence. In LiteLLM the problems are budget and spend integrity. In Dify they are workflow pause and resume state. Gateway and app-platform layers are carrying more production-critical logic, such as MCP session handling, human-in-the-loop (HITL) workflows and billing. That logic is not yet as reliable as the model-serving layer beneath it.

## 2. Activity Comparison

| Project | Layer | Issues cited | PRs cited | Release (24h) | Notable open risk |
|---|---|---|---|---|---|
| Dify | LLM app platform | ~21 | ~18 | None | HITL timeout resume fails on PostgreSQL (#48456) |
| LiteLLM | LLM gateway/proxy | ~28 | ~17 | None | P1: JSON-defined providers drop `tools` (#48145) |

- **LiteLLM** closed about 13 issues today, mostly older ones. Examples are Langfuse tags breaking retries, streaming tool-call IDs dropped by the re-chunker, `num_retries` reset to `None`, and several spend and budget bugs.
- **Dify** closed a smaller set, including the public web app passport fix with three backports.
- **LiteLLM** has a 6-PR MCP session-affinity series open. **Dify**'s largest open PR is the XXL metered AI Credits billing change (#48447).

## 3. Model Support Race

No project shipped a new model or architecture today, so there is no leader.

- **LiteLLM** added a named `infer/<model>:<route>` provider (PR #52488) and fixed Fal Mirelo SFX billing (PR #58515). Billing now uses duration × samples, where before it charged one sample, or $0 if no duration was sent.
- **LiteLLM** has gaps for self-hosted backends. Image and video routes cannot serve OpenAI-compatible backends such as SGLang Diffusion and vLLM-Omni (#36493). Qwen3-TTS on vLLM fails because `voice` is mandatory and custom parameters are stripped (#20078).
- **Dify** has no model support changes. Its integration work is Weaviate multi-tenancy (#47494) and a Claude Code/Codex plugin (#48564).

The gap list shows that new-model support in gateways depends on how fast they adapt to non-standard OpenAI-compatible surfaces. This matters most for audio and diffusion backends.

## 4. Performance Frontier

There were no benchmarks and no work on KV cache, batching, quantization or kernels. The optimization effort that did appear was at the gateway and application layer:

- **MCP latency (LiteLLM):** PR #58702 stops ordinary tool calls from probing unrelated servers. One call on a fast server took about 10s because a different server was being initialized. PR #58722 releases abandoned paginated-listing sessions.
- **Distributed coherence (LiteLLM):** the open session-affinity series (#52948, #57824–#57828) lets page 2 of a tool listing reuse the session that served page 1 across workers. It uses a Redis lease coordinator and sealed cursors.
- **Memory (Dify):** `AppQueueManager._q` grows without bound after an SSE disconnect (#48433), and no fix PR exists. The duplicated graph JSON per workflow run (#47158) is closed.
- **Observability:** LiteLLM's OTel v2 can copy allowlisted `spend_logs_metadata` onto server spans (PR #58693). Dify is aligning its OpenTelemetry SDKs (#48522).

## 5. Layer Positioning

| Aspect | Dify | LiteLLM |
|---|---|---|
| Layer | Application and workflow platform: agents, knowledge retrieval, HITL, plugins | Gateway and proxy: routing, budgets, spend, guardrails, MCP gateway |
| Model dependency | Consumes models through providers | Abstracts many providers behind one API |
| State that matters | Workflow pause/resume, vector stores, queues | Spend counters, budget windows, session leases |
| Today's failure mode | Persistence and type errors (UUID vs varchar, file refs) | Accounting drift and provider-config regressions |
| Monetization hooks | Dify Cloud AI Credits ledger (#48447) | Per-key, per-team and per-tag budgets |

Neither project is an inference engine, a local runtime or a fine-tuning framework. Both sit above serving engines. They depend on those engines' compatibility and are not accountable for their throughput.

## 6. Trend Signals

1. **MCP is becoming gateway infrastructure.** LiteLLM is building multi-worker session affinity, per-profile auth and `prompts/get`/`resources/read` error handling. Dify is shipping agent plugins. Expect MCP servers to be treated like routable backends with leases and scoped credentials.
2. **Spend control is a reliability problem.** LiteLLM has several open budget bugs: per-session caps can be bypassed by concurrent requests (#34732), multi-window resets leave stale cache (#36941), and tag counters are not reseeded (#35538). Dify is adding metered billing. Hard cost limits need external enforcement for now.
3. **Agentic workflows expose state-management bugs.** Pause/resume persistence (#48539), HITL timeouts (#48456) and streaming queue growth (#48433) are all stateful-runtime defects.
4. **Auth proxies are a common deployment pattern.** Dify's passport fix, for a Bearer header added by oauth2-proxy, and LiteLLM's MCP OAuth scope issue with n8n both come from enterprise integration.
5. **Dependency and security debt is accumulating.** Dify has an EOL `mysql:8.0` image, unmaintained `bleach` and an open OTel/Logfire bump. LiteLLM is backporting fixes to `stable/1.100.x` and `stable/1.99.x`.

**What to watch**
- **LiteLLM custom providers:** verify that tools reach the upstream (#48145). The digest's workaround is to declare the model as `openai/` with the endpoint URL.
- **Dify HITL on PostgreSQL:** don't rely on automatic timeout resume until #48456 is fixed.
- **Dify streaming clients:** handle disconnects defensively and monitor worker memory.
- **Dify Code nodes:** round or cast Knowledge Retrieval scores before passing them in (#48487).
- **MCP deployments behind multiple workers:** wait for the session-affinity series to merge before relying on pagination.
- **Pinned deployments:** apply the relevant LTS or stable backports.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest — 2026-12-15

Note: Dify is an LLM application platform, not an inference engine. Sections 3 and 4 are mostly empty for this reason.

## 1. Today's Highlights
No release shipped in the last 24h. Activity centered on the Agent App's knowledge retrieval, with a new issue and an opt-in PR already open for it. A set of public web app passport backports to the LTS and enterprise branches also closed (#48565, #48569, #48570, #48572). Several bug reports also came in around workflow pause persistence, vector-store config validation and the code sandbox.

## 2. Releases & Breaking Changes
No new releases.
- [#48502](https://github.com/langgenius/dify/issues/48502) (closed): the v1.21.0 release notes list an outdated Alembic head and migration count. Check the actual migration state before upgrading, not the notes.
- [#48396](https://github.com/langgenius/dify/issues/48396): `docker-compose` pins the EOL `mysql:8.0` for the optional `db_mysql` profile, and the `bleach` dependency is unmaintained.
- [#48522](https://github.com/langgenius/dify/pull/48522) (open): aligns the API and Agent OpenTelemetry SDKs on 1.45.2 and instrumentation 0.66b2. The Agent needs Logfire 5.2.0, and the API evaluation group moves to langchain-openai 1.1.14 and OpenAI SDK 2.26.0. Treat it as a dependency-bump risk for custom builds.

## 3. New Model & Hardware Support
No new model or hardware support. Related integration work:
- [#47494](https://github.com/langgenius/dify/pull/47494) (open): opt-in Weaviate multi-tenancy, compression and advanced index options. It is a rebased resubmission of #38215.
- [#48564](https://github.com/langgenius/dify/pull/48564) (open): a Dify plugin for Claude Code and Codex.
- [#48447](https://github.com/langgenius/dify/pull/48447) (open, XXL): metered Dify Cloud AI Credits billing with a ledger UI. It unifies all hosted LLM entry points, with 6-decimal balances.

## 4. Performance & Optimization
No benchmark numbers were reported. Items related to resource use:
- [#48433](https://github.com/langgenius/dify/issues/48433): `AppQueueManager._q` grows without bound after an SSE client disconnect or slow reads. This is a memory-growth risk on streaming endpoints. No fix PR is visible.
- [#47158](https://github.com/langgenius/dify/issues/47158) (closed): every published workflow run duplicated the identical graph JSON, which amplified storage.
- [#46135](https://github.com/langgenius/dify/issues/46135) (closed): request to expose queue wait time for streaming workflow runs. It was closed under `no-issue-activity`, not implemented.

## 5. Stability & Regressions
Ranked by severity:
1. [#48456](https://github.com/langgenius/dify/issues/48456): `human_input_form_timeout.check_and_resume` fails on every run on PostgreSQL with `operator does not exist: character varying = uuid`. Timed-out human-input (HITL) forms are not resumed. No fix PR is visible.
2. [#48539](https://github.com/langgenius/dify/issues/48539): workflow pause persistence fails with `UploadFileReferenceNotFoundError` when runtime state holds a tool-file `dify-file-ref`.
3. [#48433](https://github.com/langgenius/dify/issues/48433): the unbounded queue growth described above.
4. [#48487](https://github.com/langgenius/dify/issues/48487): the Code node fails with "has too high precision" when it receives Knowledge Retrieval results with small child-chunk scores. It affects v1.21.0 and 1.20.0.
5. [#48512](https://github.com/langgenius/dify/issues/48512): `CodeExecutor.execute_code` raises an uncaught `AttributeError` when the sandbox returns non-dict JSON.
6. [#48545](https://github.com/langgenius/dify/issues/48545): `IrisVectorConfig` compares pool bounds as strings, which inverts validation and can raise `TypeError`. Fix PR: [#48568](https://github.com/langgenius/dify/pull/48568).
7. [#48533](https://github.com/langgenius/dify/issues/48533): MCP publishing returns HTTP 500 for descriptions over 255 characters.
8. [#40729](https://github.com/langgenius/dify/issues/40729): variables passed into the new Agent node are capped at 2000 characters.
9. [#44498](https://github.com/langgenius/dify/issues/44498): DOCX table cells with manual line breaks still split Markdown tables during extraction.
10. [#48494](https://github.com/langgenius/dify/issues/48494): the Logs conversation panel previews images only, not video, audio or PDF. Related work: [#48538](https://github.com/langgenius/dify/pull/48538) unifies the Logs page across app types.
11. [#48558](https://github.com/langgenius/dify/issues/48558): `difyctl --stream` exits successfully even when the stdout write fails with ENOSPC.

Fixed or closed:
- [#48477](https://github.com/langgenius/dify/issues/48477): Agent runs could load workspace Skills from the wrong configuration after republishing.
- Public web app passport fix: [#48565](https://github.com/langgenius/dify/pull/48565) plus backports [#48569](https://github.com/langgenius/dify/pull/48569), [#48570](https://github.com/langgenius/dify/pull/48570) and [#48572](https://github.com/langgenius/dify/pull/48572). An `Authorization: Bearer` header not issued by Dify, such as one added by oauth2-proxy, no longer blocks "anyone"-access web apps.
- [#48556](https://github.com/langgenius/dify/pull/48556): `difyctl` logins on the same machine no longer log each other out.

Open fix PRs worth watching:
- [#46986](https://github.com/langgenius/dify/pull/46986): persists the Build cleanup dispatch after retirement.
- [#48571](https://github.com/langgenius/dify/pull/48571): shows Iteration and Loop child logs in Last Run.
- [#46219](https://github.com/langgenius/dify/pull/46219): persists plugin blob outputs and renders attachments in chat and logs.
- [#48159](https://github.com/langgenius/dify/pull/48159): reports the correct dataset access under RBAC.
- [#48160](https://github.com/langgenius/dify/pull/48160): explains old-DSL import warnings and rejects node-test inputs the node does not read.

## 6. What This Means for Application Developers
- **Agent knowledge retrieval:** [#48503](https://github.com/langgenius/dify/issues/48503) reports no signal for repeated results across differently worded searches. [#48567](https://github.com/langgenius/dify/pull/48567) adds an opt-in `signal_repeated_results` flag, default false, that reports new passages. All searches still run. [#48513](https://github.com/langgenius/dify/issues/48513) reports that the observation formatter drops image references from knowledge results.
- **HITL workflows on PostgreSQL:** be careful with human-input timeouts until [#48456](https://github.com/langgenius/dify/issues/48456) is fixed. Don't rely on automatic resume. [#47511](https://github.com/langgenius/dify/pull/47511) adds RBAC to the new HITL.
- **Streaming clients:** handle disconnects defensively and monitor worker memory ([#48433](https://github.com/langgenius/dify/issues/48433)).
- **Code nodes and knowledge retrieval:** cast or round the score values before passing them to Code nodes ([#48487](https://github.com/langgenius/dify/issues/48487)).
- **Enterprise users behind an auth proxy:** apply the backport for your LTS line (1.13.x, 1.17.x or e-1.21.0).
- **Maintenance:** [#43035](https://github.com/langgenius/dify/issues/43035) tracks pending dependency upgrades. Several contributor-friendly refactors are also open, including [#45584](https://github.com/langgenius/dify/issues/45584) (use the SQLAlchemy engine) and [#47479](https://github.com/langgenius/dify/issues/47479) (remove `__new__` usage).

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-15

## 1. Today's Highlights
No release shipped in the last 24h. Activity centers on a large MCP gateway series that fixes paginated tool listing across multiple workers, a cluster of spend and budget accounting bugs, and a regression where JSON-defined OpenAI-like providers lose tools (P1).

## 2. Releases & Breaking Changes
No new releases in the last 24h.

Backport note: [#42668](https://github.com/BerriAI/litellm/pull/42668) and [#42669](https://github.com/BerriAI/litellm/pull/42669) cherry-pick the remaining "Jev" classifier, guardrail, budget and dashboard follow-ups onto `stable/1.100.x` and `stable/1.99.x`. Check these if you run a pinned stable line.

## 3. New Model & Hardware Support
- **Infer (Flow7) provider:** [PR #52488](https://github.com/BerriAI/litellm/pull/52488) adds a named `infer/<model>:<route>` provider that reaches Infer's chat completions, Responses and Messages endpoints. It replaces the generic `openai/` prefix.
- **Fal Mirelo SFX billing:** [PR #58515](https://github.com/BerriAI/litellm/pull/58515) fixes spend logging for Fal's Mirelo SFX video-to-video model. It previously billed one sample regardless of count, and $0 when no duration was sent. It now bills duration × samples and falls back to Fal's default duration.
- **Community requests:** the central provider and model wishlist, [#18686](https://github.com/BerriAI/litellm/issues/18686), is still active with 25 comments.
- **Self-hosted media backends:** [#36493](https://github.com/BerriAI/litellm/issues/36493) lists four spec and extensibility gaps that stop image and video routes from serving OpenAI-compatible backends like SGLang Diffusion and vLLM-Omni.
- **TTS on vLLM:** [#20078](https://github.com/BerriAI/litellm/issues/20078) reports `/v1/audio/speech` failing for Qwen3-TTS because `voice` is mandatory and custom parameters are stripped.

## 4. Performance & Optimization
No benchmark numbers were reported today. Related work:
- [PR #58702](https://github.com/BerriAI/litellm/pull/58702): ordinary MCP tool calls skip unrelated instruction probes. A call on a fast MCP server took about 10s because a different server was being initialized to fetch its instructions. It also shortens abandoned paginated-listing holds.
- [PR #58722](https://github.com/BerriAI/litellm/pull/58722): releases abandoned listing sessions after the retry window without consuming cursor slots.
- MCP session-affinity series, which is all open: [#52948](https://github.com/BerriAI/litellm/pull/52948) (retention tracker), [#57824](https://github.com/BerriAI/litellm/pull/57824) (session state and capture hook), [#57825](https://github.com/BerriAI/litellm/pull/57825) (leases), [#57826](https://github.com/BerriAI/litellm/pull/57826) (client lifecycle), [#57827](https://github.com/BerriAI/litellm/pull/57827) (Redis lease coordinator and JWT scoping) and [#57828](https://github.com/BerriAI/litellm/pull/57828) (sealed cursors). Together they let page 2 of a tool listing reuse the session that served page 1, even on a different worker.
- [PR #58693](https://github.com/BerriAI/litellm/pull/58693): OTel v2 can copy allowlisted `spend_logs_metadata` keys onto the server span, including values written by guardrails.
- [PR #54601](https://github.com/BerriAI/litellm/pull/54601): Responses `mock_response` now honors `stream=True` and `mock_delay`.

## 5. Stability & Regressions
Ranked by severity.

**High: correctness and spend integrity**
1. [#48145](https://github.com/BerriAI/litellm/issues/48145) (P1, open): JSON-defined openai-like providers drop `tools` when the model isn't in the catalog. It reproduces on 1.106 but not on 1.81. No fix PR was listed.
2. [#34732](https://github.com/BerriAI/litellm/issues/34732) (open): concurrent requests can bypass `max_budget_per_session`, because in-flight calls hold no capacity.
3. [#36941](https://github.com/BerriAI/litellm/issues/36941) (open): after a multi-window budget reset commits, a failed cache update leaves stale spend in the cache, which can wrongly block or admit requests.
4. [#35538](https://github.com/BerriAI/litellm/issues/35538) (open): tag and model-access-group spend counters aren't reseeded from the database.
5. [#13245](https://github.com/BerriAI/litellm/issues/13245) (open): spend is under-tracked when a client disconnects during a non-streaming Bedrock call.
6. [#33272](https://github.com/BerriAI/litellm/issues/33272) (closed): `litellm.num_retries` was permanently set to `None` after any `completion()` exception.
7. [#37102](https://github.com/BerriAI/litellm/issues/37102) (closed): the proxy silently understated token counts when Bedrock CountTokens doesn't support the model.

**Medium**
- [#33021](https://github.com/BerriAI/litellm/issues/33021) (open): componentized startup ignores the YAML pool timeout and backend pool limit.
- [#33032](https://github.com/BerriAI/litellm/issues/33032) (open): `lowest_tpm_rpm` excludes a deployment one request before its rpm limit.
- [#34281](https://github.com/BerriAI/litellm/issues/34281) (open): health checks fail hard on hosts that are only online ad hoc.
- [#36172](https://github.com/BerriAI/litellm/issues/36172) (open): the Usage tab merges model groups that share an underlying model.
- [#40979](https://github.com/BerriAI/litellm/issues/40979) (open): `User-Agent` tag lookup is case-sensitive.
- Closed today:
  - [#38927](https://github.com/BerriAI/litellm/issues/38927): the `langfuse_tags` header broke router retry and fallback.
  - [#39796](https://github.com/BerriAI/litellm/issues/39796): the streaming re-chunker dropped tool-call `id` and `name`.
  - [#37452](https://github.com/BerriAI/litellm/issues/37452): Responses `reasoning.summary` crashed `ollama_chat`.
  - [#28706](https://github.com/BerriAI/litellm/issues/28706): whitespace-only system messages were not dropped for Anthropic.
  - [#30079](https://github.com/BerriAI/litellm/issues/30079): `/metrics` returned empty data after a 307 redirect on 1.88.0.
  - [#26233](https://github.com/BerriAI/litellm/issues/26233): Redis env vars were ignored when `cache_params` had any key.
  - [#26239](https://github.com/BerriAI/litellm/issues/26239): team-key spend also incremented personal user spend.
  - [#37261](https://github.com/BerriAI/litellm/issues/37261): `budget_reset_at` was set about 57 years out without Redis.
  - [#33328](https://github.com/BerriAI/litellm/issues/33328): Replicate runtime was converted as if seconds were milliseconds.
  - [#34728](https://github.com/BerriAI/litellm/issues/34728): Responses TPM accounting reconciled usage as zero.

**MCP and UI**
- [#57882](https://github.com/BerriAI/litellm/issues/57882) (closed): MCP OAuth with n8n failed when all advertised scopes were requested. Restricting scopes was the workaround.
- [PR #58403](https://github.com/BerriAI/litellm/pull/58403): a key pinned to a removed MCP profile now fails instead of silently using the server's default account.
- [PR #58154](https://github.com/BerriAI/litellm/pull/58154): auth-profile token failures are reported on `prompts/get` and `resources/read`.
- [PR #58721](https://github.com/BerriAI/litellm/pull/58721): fixes a Logs page crash when guardrail match details are redacted.
- [#33194](https://github.com/BerriAI/litellm/issues/33194) (closed): non-admins couldn't assign a budget to personal keys.
- [#26473](https://github.com/BerriAI/litellm/issues/26473) (closed): the router settings UI crashed on dict-based fallbacks.

## 6. What This Means for Application Developers
- **Custom providers:** if you define OpenAI-like providers in JSON for models outside the catalog, verify that tools reach the upstream ([#48145](https://github.com/BerriAI/litellm/issues/48145)). Until it's fixed, declaring the model as `openai/` with the endpoint URL avoids the problem.
- **Hard budget caps:** per-session caps, tag counters and multi-window resets can currently overshoot or go stale ([#34732](https://github.com/BerriAI/litellm/issues/34732), [#36941](https://github.com/BerriAI/litellm/issues/36941), [#35538](https://github.com/BerriAI/litellm/issues/35538)). Add an external guard if you enforce hard limits.
- **Bedrock cost and token accuracy:** expect undercounts on client disconnects ([#13245](https://github.com/BerriAI/litellm/issues/13245)). Token counts were also understated for models that CountTokens doesn't support ([#37102](https://github.com/BerriAI/litellm/issues/37102), now closed).
- **Router and retry correctness:** several fixes closed today touch retries, fallbacks, Langfuse tags and streaming tool calls. If you hit these, upgrade once they appear in a release.
- **MCP gateway users:** the paginated-listing session work should fix servers that reject page 2 behind multi-worker deployments. It is not merged yet. Per-profile auth is also tightening, so a key pinned to a removed profile will now fail instead of falling back.
- **Codex CLI and Ollama:** the Responses `reasoning.summary` crash with `ollama_chat` is closed ([#37452](https://github.com/BerriAI/litellm/issues/37452)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*