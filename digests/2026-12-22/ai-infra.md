# AI Infrastructure Digest 2026-12-22

> Generated: 2026-12-21 16:33 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Comparison — 2026-12-22

**Scope note:** Only Dify and LiteLLM digests were provided. No inference engines (vLLM, SGLang, llama.cpp, Ollama) or fine-tuning frameworks (Unsloth) were included. Sections 3–5 are scoped to the data available, and I have marked where conclusions can't be drawn.

## 1. Ecosystem Overview

Today's activity sits in the application and gateway layers, not the engine layer. Neither project shipped a release in the last 24h. LiteLLM is the busier of the two: 49 issues and 359 PRs were updated. Its work centers on MCP gateway behavior, prompt-cache correctness and cost accounting. Dify is working on agent-runtime robustness (reasoning-tag handling, tool-call argument parsing) and two large platform migrations: a Vite SPA frontend and a JSON library swap. In both projects, much of the open work is correctness and packaging fixes rather than new capability. That points to a maturing but fragile integration layer.

## 2. Activity Comparison

| Project | Layer | Issues updated | PRs updated | Release (24h) |
|---|---|---|---|---|
| LiteLLM | Gateway | 49 | 359 | None |
| Dify | App/agent platform | Not stated (about 20 issues named) | Not stated (about 8 named) | None |

- LiteLLM's figures are the window totals. The digest itself covers only the top 30 issues and top 20 PRs by comment count.
- Dify's digest gave no totals. The counts above are only what the digest names, so don't use them for comparison.
- On the numbers available, LiteLLM's PR volume (359) is very high. Many are bot- or Devin-authored fixes.

## 3. Model Support Race

There isn't enough data to rank projects. Neither digest reports a new model or architecture launch.

- **Dify:** nothing reported. It is not an inference backend.
- **LiteLLM:** work is on metadata and parameter handling, not new-model launches.
  - Cost-map updates for fal_ai Seedance 2.6 video (about 3.2–4% higher rates, #60193).
  - Missing audio metadata on Azure `gpt-6.3-astra` entries (#60021).
  - Bedrock Converse still sends `temperature` to Grok 4.6/4.7 and Kimi K3, which reject it, even with `drop_params=True` (#49366).
  - Groq `reasoning_format` support (#49892).
  - Bedrock rerank deployment creation broken since v1.106.2 (#48545).

LiteLLM is the only one tracking new model families, and the lag is visible. Gateway support for newer models still needs per-model parameter filtering. Engine-side leaders (vLLM, SGLang, llama.cpp) can't be assessed from this input.

## 4. Performance Frontier

No engine-level data was provided, so KV cache, batching, quantization, distributed serving and kernel work can't be compared. The effort visible here is at the gateway and platform level:

- **Prompt caching (LiteLLM):** the strongest signal. Vertex Claude `/v1/messages` had about 40% cache misses from body key order (#59899). PR #60189 stops Claude Code's billing block from entering the cached prefix, which forced a fresh cache write on every conversation.
- **Memory:** query-embedding parsing for memory search fell from about 2.6 s to about 1.4 s over 5,000 facts (#60184). Failed proxy calls were holding request bodies alive, about 1 GiB per 16 failed calls with 20 MiB bodies (#52278).
- **Dify:** no benchmarks. The work is refactoring (`session_factory` migration, removing an unused node-execution cache) and a front-end re-render reduction.

## 5. Layer Positioning

| Aspect | LiteLLM | Dify |
|---|---|---|
| Layer | LLM gateway/proxy | Application and agent platform |
| Core job | Route, normalize, meter and govern provider calls | Build and run agent and workflow apps, RAG, triggers |
| Key concerns | Cost accounting, caching, MCP gateway, budgets, redaction | Agent runner robustness, ingestion quality, self-host deployment |
| Upstream dependency | Provider APIs (Vertex, Bedrock, Azure, Groq) | LLM providers, which can sit behind a gateway like LiteLLM |

Dify sits above the gateway layer and consumes models, often through one. Neither project is a serving engine, local runtime or fine-tuning framework. Those layers are absent from today's input.

## 6. Trend Signals

1. **MCP is becoming gateway infrastructure.** LiteLLM has several open MCP issues. They cover `tools/list` latency of 18–50 s (#50065), OpenAPI servers returning 405 (#60188), and `require_approval: "never"` hijacking a client's own tool calls (#37031). Expect more governance work: per-user credentials, tool-loop caps (#60186) and budget enforcement.
2. **Reasoning-model handling is the common weak point.** Dify's `<think>` tag leakage and stream-split bugs (#44964, #49090) and LiteLLM's `reasoning_effort`/`reasoning_format` handling (#49892) show that reasoning outputs break assumptions in agent and gateway code.
3. **Failure signalling is unreliable.** LiteLLM can report provider errors as `finish_reason: stop` (#48721), so router retries never fire. Malformed tool-call arguments crash Dify's runners (#49083, #49091).
4. **Cache and cost correctness is a first-order issue.** Examples are LiteLLM cache-key collisions (#59079), prompt-cache churn, and spend-log redaction leaks (#60137).
5. **Packaging and upgrade risk.** The LiteLLM 1.114.0 wheels reportedly ship without the Admin UI (#59341, P1), and 1.114.1 has reported errors (#59922). Dify's Vite SPA and `meteorjson` changes may require rebuilds.

**What developers should watch**
- Pin gateway versions and smoke-test `/ui` and your Vertex routes after upgrading.
- Do not rely on `finish_reason` alone. Validate tool-call arguments and add retry or guard logic around agent runs.
- Check cache-write token counts on Claude Code via Vertex or Bedrock until #60189 merges.
- Verify spend logs if you need redaction for compliance.
- Add external monitoring for long webhook-triggered Dify workflows (#42539).
- Filter unsupported parameters per model on Bedrock for Grok 4.6/4.7 and Kimi K3.

**Caveat:** this report covers two projects. A full ecosystem comparison needs the engine and fine-tuning digests.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest — 2026-12-22

## 1. Today's Highlights
No release shipped in the last 24h. Activity centers on agent-runtime robustness: several new bug reports cover crashes and stream-parsing errors in the CoT and function-call agent runners. A large frontend migration PR (Next.js/vinext → Vite SPA with React Router v8 and Hono) is open, along with an `orjson` → `meteorjson` swap in the API.

## 2. Releases & Breaking Changes
No releases.

Pending changes that could matter at upgrade time:
- **Web stack migration**: [PR #49098](https://github.com/langgenius/dify/pull/49098) (XXL) removes Next.js, RSC and `vinext`. It moves `web/` to a Vite SPA with React Router v8 (Data Mode) and Hono. If it merges, self-hosters should expect changes to the web build and deploy pipeline.
- **JSON library swap**: [PR #49107](https://github.com/langgenius/dify/pull/49107) removes `flask-orjson` and upstream `orjson` from the API and Agent locks. It replaces them with `meteorjson` (with a compatibility extra) and preserves large integers. Third-party `import orjson` is said to keep working. Related discussion is in #48445.
- **New config flag**: [PR #49108](https://github.com/langgenius/dify/pull/49108) added `FILE_SCAN_ALLOWED_TENANT_IDS`. It allows per-workspace file malware scanning while `FILE_SCAN_ENABLED=false`. The PR is listed as closed, so check whether it merged or was dropped before relying on it.
- **Cookie naming**: [#49096](https://github.com/langgenius/dify/issues/49096) is a request for a configurable cookie name prefix. It affects deployments that share a hostname across ports.

## 3. New Model & Hardware Support
Nothing in today's data. This is not an inference engine, so there are no new backend, quantization or architecture changes.

## 4. Performance & Optimization
No benchmarks or numbers were reported. Related work:
- [PR #49107](https://github.com/langgenius/dify/pull/49107) changes the JSON serialization layer. The summary gives no performance claims, only large-integer correctness.
- [PR #48198](https://github.com/langgenius/dify/pull/48198) continues the migration of `db` call sites to `core.db.session_factory`, tracked in [#45584](https://github.com/langgenius/dify/issues/45584).
- [#49087](https://github.com/langgenius/dify/issues/49087) proposes removing the unused node-execution cache in `SQLAlchemyWorkflowNodeExecutionRepository`.
- [PR #49117](https://github.com/langgenius/dify/pull/49117) (closed) split `SheetStackContext` to cut unnecessary re-renders.

## 5. Stability & Regressions
Ranked by likely impact. No fix PRs were seen for the open items unless noted.

**Agent runtime**
1. [#44964](https://github.com/langgenius/dify/issues/44964) (v1.18.0): the Agent app replays reasoning as literal `<think>` tags. Models then imitate them and hallucinate tool calls. This is a correctness issue and is still open.
2. [#49083](https://github.com/langgenius/dify/issues/49083): `FunctionCallAgentRunner` crashes on whitespace, malformed JSON or non-object tool-call arguments.
3. [#49091](https://github.com/langgenius/dify/issues/49091): `CotAgentRunner` crashes on non-object JSON or malformed string `action_input`.
4. [#49090](https://github.com/langgenius/dify/issues/49090): the workflow agent's `ThinkStreamState` drops or duplicates `</think>` tags when they are split across stream chunks. This likely relates to #44964.
5. [#49101](https://github.com/langgenius/dify/issues/49101): scheduled agent run exceptions are split across multiple log records, which breaks line-oriented log pipelines.

**Workflow and triggers**
- [#42539](https://github.com/langgenius/dify/issues/42539): longer-running webhook-triggered workflows (Agent + LLM chains) fail silently on cold production requests. They succeed when watched through the debug URL. Open since September.

**RAG and ingestion**
- [#49103](https://github.com/langgenius/dify/issues/49103): the text splitter calls `re.split` with an unescaped separator when `keep_separator=False`, which corrupts text.
- [#49072](https://github.com/langgenius/dify/issues/49072): DOCX imports can put stock counts in the price column when a row omits leading cells.
- [#49069](https://github.com/langgenius/dify/issues/49069): legacy XLS imports lose native hyperlinks when the cell shows a label.
- [#49055](https://github.com/langgenius/dify/issues/49055): `ExcelExtractor` loses URL fragments in XLSX hyperlink locations.

**Auth and permissions**
- [#49080](https://github.com/langgenius/dify/issues/49080): Cloud workspace RBAC omits billing permissions because of a `biiling_enabled` typo and a missing catalog query param.

**Fixed or closed today**
- [#49088](https://github.com/langgenius/dify/issues/49088): missing `encoding="utf-8"` in dev scripts (fix in [PR #49089](https://github.com/langgenius/dify/pull/49089)).
- [#48905](https://github.com/langgenius/dify/issues/48905): `difyctl install skills` removed an existing skill and reported success when `SKILL.md` was a symlink.
- [#49100](https://github.com/langgenius/dify/issues/49100): non-functional edit button in the agent log detail panel.
- [#49038](https://github.com/langgenius/dify/issues/49038): misaligned auto-avatar button.

## 6. What This Means for Application Developers
- **Agent apps with reasoning models**: watch for `<think>` tag leakage and hallucinated tool calls ([#44964](https://github.com/langgenius/dify/issues/44964), [#49090](https://github.com/langgenius/dify/issues/49090)). Until these are fixed, validate tool-call outputs and consider turning off reasoning-trace replay where you can.
- **Tool-call arguments**: malformed or non-object arguments from weaker models can crash the runner ([#49083](https://github.com/langgenius/dify/issues/49083), [#49091](https://github.com/langgenius/dify/issues/49091)). Add retry or guard logic around agent invocations.
- **Webhook-triggered workflows**: don't rely on silent success for long chains ([#42539](https://github.com/langgenius/dify/issues/42539)). Add external monitoring or an idempotent callback.
- **Knowledge-base ingestion**: spreadsheet and DOCX imports may lose hyperlinks or shift columns. Spot-check imported chunks, especially tables with merged or omitted cells.
- **Self-hosters**: watch the Vite SPA migration ([#49098](https://github.com/langgenius/dify/pull/49098)) and the JSON library change ([#49107](https://github.com/langgenius/dify/pull/49107)). Both may require rebuilding images or updating custom plugins that import `orjson`.
- **Housekeeping**: contributor activity is largely typing, refactor and dedup work ([#48050](https://github.com/langgenius/dify/issues/48050), the strict-pyrefly test PRs). This has no user-facing impact.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-22

Source: [BerriAI/litellm](https://github.com/BerriAI/litellm). No releases in the last 24h. The window shows 49 issues and 359 PRs updated. This digest covers the top 30 issues and top 20 PRs by comment count.

## 1. Today's Highlights

MCP gateway work dominates. Two open issues cover the legacy subscription listener. [#50065](https://github.com/BerriAI/litellm/issues/50065) reports `tools/list` blocking for 18–50 s. [#60188](https://github.com/BerriAI/litellm/issues/60188) reports that OpenAPI (`spec_path`) servers return 405 and end `list_changed` relaying for the whole session. A fix PR for #60188 is already open: [#60190](https://github.com/BerriAI/litellm/pull/60190). Two packaging and upgrade regressions need attention. The 1.114.0 wheels reportedly ship without the Admin UI ([#59341](https://github.com/BerriAI/litellm/issues/59341)), and 1.114.1 users report `NoneType.__aiter__` and 429 errors on Vertex ([#59922](https://github.com/BerriAI/litellm/issues/59922)). Devin-authored fixes for cost accounting and Anthropic/Vertex/Bedrock prompt-cache behavior continue to land.

## 2. Releases & Breaking Changes

No new release.

Upgrade notes from open issues:
- **1.114.0 (PyPI):** `litellm/proxy/_experimental/out/` is missing from the wheels, so `/ui` returns 404 on pip-based deployments. The API still works. See [#59341](https://github.com/BerriAI/litellm/issues/59341) (P1).
- **1.114.1:** Reports of multiple errors after upgrade. See [#59922](https://github.com/BerriAI/litellm/issues/59922).
- **1.108.0:** An MCP `tools/list` slowdown for clients that send a pre-2026 protocol version. See [#50065](https://github.com/BerriAI/litellm/issues/50065).

## 3. New Model & Hardware Support

- **Cost-map updates:** [#60193](https://github.com/BerriAI/litellm/pull/60193) raises the fal_ai Seedance 2.6 text-to-video and image-to-video rates, about 3.2–4% higher.
- **Metadata to verify:** [#60021](https://github.com/BerriAI/litellm/issues/60021) says the Azure `gpt-6.3-astra` entries lack the audio input metadata that the OpenAI entry has.
- **Bedrock Converse:** [#49366](https://github.com/BerriAI/litellm/issues/49366) reports that `temperature` is still sent to Grok 4.6/4.7 and Kimi K3, which reject it, even with `drop_params=True`.
- **Bedrock rerank:** [#48545](https://github.com/BerriAI/litellm/issues/48545) reports that deployments with `model_id` + `base_model` have not been created since v1.106.2, because `_PricingModelInfo` rejects `mode='rerank'` (P1).
- **Groq:** [#49892](https://github.com/BerriAI/litellm/pull/49892) adds `reasoning_format` support and avoids sending unsupported `reasoning_effort` to DeepSeek R1 models.
- **Vertex AI batches:** [#59648](https://github.com/BerriAI/litellm/issues/59648) is closed. It reported that batches never populated start/end times or request counts.
- **Azure realtime:** [#60017](https://github.com/BerriAI/litellm/issues/60017) reports that `/v1/realtime/transcription_sessions` still builds the deprecated preview URL, which returns 404 on GA.

## 4. Performance & Optimization

- **Memory search:** [#60184](https://github.com/BerriAI/litellm/pull/60184) (closed) parses the query embedding once per search instead of once per stored fact. A search over 5,000 facts dropped from about 2.6 s to about 1.4 s.
- **Vertex Claude prompt cache:** [#59899](https://github.com/BerriAI/litellm/issues/59899) (closed) traced about 40% cache misses on `/v1/messages` to body key order, with `messages` placed before `system`/`tools`. It affected both the Python and Rust transports. [#60189](https://github.com/BerriAI/litellm/pull/60189) is open. Since #59901, Claude Code's billing block has become part of the cached prefix, so every conversation pays a fresh cache write. The PR stops that.
- **Memory retention:** [#52278](https://github.com/BerriAI/litellm/issues/52278) (closed) found that failed proxy calls kept the full request body alive until a full GC. Memory grew by about 1 GiB per 16 failed calls with 20 MiB bodies.
- **Hanging-request alerts:** [#43285](https://github.com/BerriAI/litellm/issues/43285) (closed) covered false positives from mismatched TTLs.

## 5. Stability & Regressions

Ranked by severity:

1. **Packaging (P1):** [#59341](https://github.com/BerriAI/litellm/issues/59341) — the 1.114.0 wheels ship without the Admin UI. No fix PR was noted.
2. **Upgrade errors:** [#59922](https://github.com/BerriAI/litellm/issues/59922) — 1.114.1 gives `AttributeError: 'NoneType' ... '__aiter__'` plus Vertex 429s. It is P2 and unresolved.
3. **MCP latency (P1):** [#50065](https://github.com/BerriAI/litellm/issues/50065) — `tools/list` blocks 18–50 s on the legacy listener (Open WebUI and the Python SDK are affected). It is related to [#60188](https://github.com/BerriAI/litellm/issues/60188), which has fix PR [#60190](https://github.com/BerriAI/litellm/pull/60190).
4. **MCP auto-execute:** [#37031](https://github.com/BerriAI/litellm/issues/37031) — `require_approval: "never"` hijacks the client's own `tool_use` (for example Claude Code's Read/Bash/Edit) and fails with "Error executing tool". It is still open after four months.
5. **Cache correctness:** [#59079](https://github.com/BerriAI/litellm/issues/59079) — response cache keys have no field separators, so different requests can collide on one entry.
6. **Finish reasons:** [#48721](https://github.com/BerriAI/litellm/issues/48721) — `error`, `network_error`, vLLM `abort` and Gemini `MALFORMED_FUNCTION_CALL` are reported as `stop`, so router retries never run.
7. **Redaction leak:** [#60137](https://github.com/BerriAI/litellm/issues/60137) — with message redaction on, `system`, `tools` and `metadata` remain in spend logs.
8. **Responses/websearch:**
   - [#59720](https://github.com/BerriAI/litellm/issues/59720) — forced `tool_choice` breaks `websearch_interception`.
   - [#59640](https://github.com/BerriAI/litellm/issues/59640) (closed) — the bridge loses deferred Anthropic web_search results.
9. **Others:**
   - [#60147](https://github.com/BerriAI/litellm/issues/60147) — MCP `initialize` omits upstream `instructions` until a `tools/list` has run.
   - [#60121](https://github.com/BerriAI/litellm/issues/60121) — `/model_group/info` ignores `custom_llm_provider` when `base_model` is unprefixed.
   - [#48637](https://github.com/BerriAI/litellm/issues/48637) (closed) — a Databricks tool-only response raised `KeyError: content`.
   - [#58729](https://github.com/BerriAI/litellm/issues/58729) (closed) — image generation failed on an empty `input_tokens_details`.

Security and budget fixes in flight:
- [#60179](https://github.com/BerriAI/litellm/pull/60179) — memory embeddings now respect key and team budgets.
- [#60194](https://github.com/BerriAI/litellm/pull/60194) — deleting a user now removes their MCP credentials and evicts caches.
- [#60191](https://github.com/BerriAI/litellm/pull/60191) — fixes repeated first-charge cost on cached faked Azure Responses streams.
- [#60186](https://github.com/BerriAI/litellm/pull/60186) — tells the model when the MCP tool round cap (`max_agentic_loops`) is reached.
- [#60180](https://github.com/BerriAI/litellm/pull/60180) (closed) — fine-tuning job reads by provider id keep the caller's team.
- [#60171](https://github.com/BerriAI/litellm/pull/60171) (closed) — invalid weight/rpm/tpm in `user_config` deployments.
- [#60183](https://github.com/BerriAI/litellm/pull/60183) (closed) — no cost headers on Gemini-format bridged streams before the stream is priced.

## 6. What This Means for Application Developers

- **Pin the version:** if you install via pip, avoid 1.114.0 and verify that `/ui` works after upgrading. Test 1.114.1 against Vertex routes before rolling it out.
- **MCP clients:** legacy-protocol clients such as Open WebUI and the Python `mcp` SDK may see slow `tools/list`. Do not use `spec_path` servers together with the legacy listener until #60190 lands. Avoid `require_approval: "never"` when the client supplies its own tools, as with Claude Code.
- **Claude Code on Vertex/Bedrock:** expect prompt-cache churn until [#60189](https://github.com/BerriAI/litellm/pull/60189) merges. Check cache-write token counts.
- **Do not rely on `finish_reason`** alone to detect failures. Provider errors can be reported as `stop` ([#48721](https://github.com/BerriAI/litellm/issues/48721)), so router retries will not fire.
- **Redaction and caching:** if you need prompt redaction for compliance, check spend logs for leaked `system`/`tools`/`metadata` ([#60137](https://github.com/BerriAI/litellm/issues/60137)). If you use response caching, be aware of the key-collision risk ([#59079](https://github.com/BerriAI/litellm/issues/59079)).
- **Air-gapped proxies:** there is still no supported way to load a local cost map ([#60124](https://github.com/BerriAI/litellm/issues/60124), feature request).
- **Bedrock newer models:** use explicit per-model parameter filtering for Grok 4.6/4.7 and Kimi K3 until #49366 is fixed. `drop_params` does not cover `temperature` for them.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*