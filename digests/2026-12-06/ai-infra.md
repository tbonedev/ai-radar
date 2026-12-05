# AI Infrastructure Digest 2026-12-06

> Generated: 2026-12-05 16:03 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Report, 2026-12-06

**Scope note:** Only two digests were supplied: Dify (an LLM application platform) and LiteLLM (an LLM gateway). There was no data for inference engines (vLLM, SGLang, llama.cpp), local runtimes (Ollama) or fine-tuning frameworks (Unsloth). Sections 3–5 therefore cover the application and gateway layers only, and I don't infer anything about the missing projects.

## 1. Ecosystem Overview
Today's activity sat in the layers above the inference engine. Both projects spent the day on correctness, billing accuracy and access control, not on new model or kernel features. LiteLLM's work centered on Claude-family translation across Vertex, Bedrock and Anthropic-native paths. Dify's centered on an RBAC migration that may over-grant access, plus a large backend refactor. The shared theme is operational trust: cost attribution, permissions and faithful output. Neither project reported benchmarks.

## 2. Activity Comparison

| Project | Layer | Issues (24h) | PRs (24h) | Release status |
|---|---|---|---|---|
| Dify | App platform | 7 | 33 (top 20 by comments shown) | No release |
| LiteLLM | Gateway | 67 | 500 | v1.113.0-rc.2, v1.112.2 patch, v1.108.25 LTS. Notes are only cosign verification steps. |

LiteLLM's volume is about 10x Dify's on issues and 15x on PRs. Its release cadence is multi-track: an RC, a patch and an LTS line with active backports. Dify shipped nothing, and its PR flow is dominated by refactors tracked under #39993 and #45584.

## 3. Model Support Race
Neither project shipped new model support today, and the data doesn't show an inference-engine race.
- **LiteLLM** is ahead on breadth, mostly through open PRs:
  - New providers: Gradium STT (#55856), QuickRouter (#55951), Yoob STT/TTS (#54997) and FlexAI (#35770).
  - Test coverage: #56492 extends the Claude Code E2E matrix to Claude 5.5 and Fable 5.2.
  - Requests: Cloudflare image generation (#55828, closed) and DashScope Wan 2.7/3.0 video (#56426, open and blocked by a header bug).
- **Dify** is not a model-support project. Its relevant items are open feature PRs, including a browser-use agent layer (#47396) and HITL date/datetime fields (#47348).

LiteLLM is the only one of the two tracking new model families, and the Claude family is its main focus.

## 4. Performance Frontier
No benchmark numbers appeared in either digest. The optimization effort is at the cost and cache level, not in kernels or batching.
- **Prompt caching:** LiteLLM #56493 reorders Vertex Claude `/v1/messages` payloads so `messages` follow `system` and `tools`. The PR says cache misses hit about half of follow-up turns. Issue #56268 reports worse cache reads on Vertex than on Bedrock.
- **Pricing and billing:** #56486 moves token pricing onto a dedicated `TokenRoute` with a Rust step. #56433 fixes Bedrock batch cost, which was being billed at $0.
- **Session and connection handling:** Dify's `@with_session` refactors (#47852, #47789) may reduce overhead. Dify issue #47827 reports memory growth on v1.18.0 with no root cause yet.
- **Not present today:** KV cache, quantization, distributed serving and kernel work. Those would come from the engine layer, which isn't in this data.

## 5. Layer Positioning

| Layer | Project | Today's focus |
|---|---|---|
| Gateway / routing | LiteLLM | Provider translation, streaming through fallbacks, cost accounting, parameter handling (`thinking=False`, `drop_params`) |
| Application / orchestration | Dify | RBAC and workspace permissions, knowledge-base indexing (Korean), MCP and custom tools, HITL workflows |
| Serving engine, local runtime, fine-tuning | Not covered | No data |

The two sit adjacent in the stack. Dify consumes model endpoints, and LiteLLM is a typical component beneath it. LiteLLM's bugs, such as dropped `thinking=False` and wrong `finish_reason`, can surface as Dify-level behavior. Both also touch MCP, from different angles. LiteLLM has a tool-search 500 (#54411). Dify had an MCP output-format bug (#46303, closed).

## 6. Trend Signals
1. **Cost correctness is a first-class defect class.**
   - Stream fallbacks recorded $0 cost (#43947).
   - Bedrock batches were billed at $0 (#56433).
   - Claude subscription OAuth requests are recorded at $0 (#52901).
   - Reasoning tokens are billed despite `thinking=False` (#56468).
2. **Silent failures are the highest-risk bugs.**
   - Mistral truncation was reported as `stop` (#55758).
   - Parallel Gemini-to-Anthropic tool calls are dropped (#53345).
   - Korean keyword extraction returns nothing (#47841).
3. **Access control is lagging adoption.** Dify's RBAC migration may open existing apps and datasets to all members (#47856), with fix PRs #47858 and #47857.
4. **Claude-format translation is the busiest compatibility surface.** It spans Vertex, Bedrock, Azure Foundry and the Gemini format, with the parameters, caching and streaming differences between them.

**What application developers should watch:**
- Audit Dify RBAC visibility after migrating, and hold off if your datasets are sensitive.
- Don't trust `thinking=False` on Claude through LiteLLM until #56468 lands.
- Reconcile spend dashboards against provider invoices, especially after fallbacks and for externally created Bedrock batches.
- Check `finish_reason` handling and parallel tool-call behavior in your own code.
- Read the full changelog before moving to v1.113.0-rc.2, since no notes were published in this data.

For a full infrastructure view, the engine, runtime and fine-tuning digests are needed.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest — 2026-12-06

Repo: [langgenius/dify](https://github.com/langgenius/dify). The data covers 7 issues and 33 PRs (top 20 by comment count shown) from the last 24h.

## 1. Today's Highlights

There was no release in the window. Activity centered on RBAC and workspace-membership defaults, where a migration appears to over-grant access, and on a wave of backend architecture refactors tracked under #39993 and #45584. Smaller correctness fixes landed for Korean keyword extraction, Excel chart sheets and skill export.

## 2. Releases & Breaking Changes

No releases in the last 24h.

**Possible breaking behavior (RBAC migration):** [#47856](https://github.com/langgenius/dify/issues/47856) reports that the RBAC whitelist migrations switch on "Automatically include workspace members". This opens existing apps and datasets to every workspace member. Two PRs address it:
- [#47858](https://github.com/langgenius/dify/pull/47858) keeps automatic inclusion off in the migrations and adds a repair command for already-migrated deployments.
- [#47857](https://github.com/langgenius/dify/pull/47857) makes the access policy for auto-included members configurable. It fixes [#47855](https://github.com/langgenius/dify/issues/47855).

Operators upgrading across the RBAC migration should audit app and dataset visibility afterward.

## 3. New Model & Hardware Support

Nothing landed here. Dify is an application platform, not an inference engine. The nearest items are:
- [#47396](https://github.com/langgenius/dify/pull/47396) (XXL, open since 11-27) adds an opt-in browser layer for agent apps. A single `browse_web` tool drives a real Chrome browser through browser-use, covering page navigation, form filling, screenshots and data extraction.
- [#47348](https://github.com/langgenius/dify/pull/47348) (XXL) adds `date` and `datetime` field types to Human Input (HITL) forms in both the v1 and v2 pipelines.
- [#44493](https://github.com/langgenius/dify/pull/44493) adds a default option for HITL Select fields.

## 4. Performance & Optimization

No performance PRs with benchmark numbers appeared in this data. The only related item is a possible resource problem:
- [#47827](https://github.com/langgenius/dify/issues/47827): memory usage keeps growing in an ECS deployment on v1.18.0. There are 2 comments and no fix PR in this data. The issue shows no root cause, so treat it as a possible leak and watch it.

Refactors that may reduce session and connection handling overhead:
- [#47789](https://github.com/langgenius/dify/pull/47789) (closed) and [#47852](https://github.com/langgenius/dify/pull/47852) move console handlers to request-scoped `@with_session`, as part of [#45584](https://github.com/langgenius/dify/issues/45584).

## 5. Stability & Regressions

Ranked by severity:

1. **Access-control over-grant** ([#47856](https://github.com/langgenius/dify/issues/47856)): the RBAC migration opens existing resources to all members. Fix PR: [#47858](https://github.com/langgenius/dify/pull/47858).
2. **Memory growth on v1.18.0** ([#47827](https://github.com/langgenius/dify/issues/47827)): ECS deployment. No fix PR.
3. **Custom tool multipart bug** ([#47847](https://github.com/langgenius/dify/issues/47847)): a `multipart/form-data` body is sent without form-encoded files and without a boundary, so servers can't parse it. No fix PR.
4. **Korean economy-mode retrieval** ([#47841](https://github.com/langgenius/dify/issues/47841)): jieba splits Hangul into single syllables, and TF-IDF drops them, so no keywords are extracted. Fix PR: [#47845](https://github.com/langgenius/dify/pull/47845), which adds Hangul bigram extraction.
5. **MCP tool output** ([#46303](https://github.com/langgenius/dify/issues/46303), closed): arrays with non-object items came back as a Python repr instead of JSON in 1.19.0.
6. **Excel import abort** ([#47193](https://github.com/langgenius/dify/pull/47193)): a standalone chart sheet aborts the whole XLSX knowledge import. The PR skips `Chartsheet` objects.
7. **Stale skill export** ([#47851](https://github.com/langgenius/dify/pull/47851)): export downloads the previously saved `SKILL.md` because of the 1s debounce. The PR flushes the pending draft first.
8. **Expired file preview URLs** ([#44842](https://github.com/langgenius/dify/pull/44842)): the PR re-signs expired URLs when serving workflow run logs. It is waiting on the author.

Other tracking items:
- [#47571](https://github.com/langgenius/dify/issues/47571) tracks leftover issues from the Graphon 0.9.0 upgrade. These include Loop/Iteration replies that can't be paused and resumed reliably.
- [#47843](https://github.com/langgenius/dify/pull/47843) fixes the pyrefly type errors reported in #47752.

## 6. What This Means for Application Developers

- **Audit permissions after the RBAC migration.** Check which apps and datasets are visible to all members. Hold off on the migration, or plan to run the repair command from #47858, if you have sensitive datasets.
- **Korean knowledge bases:** economy-mode keyword indexing is effectively broken for Hangul until #47845 merges. Use high-quality (embedding) indexing in the meantime.
- **Custom tools with multipart bodies:** expect failures against strict servers until #47847 is fixed. Use a JSON or urlencoded body if the API allows it.
- **MCP integrations:** if you saw Python-repr output from MCP tools on 1.19.0, #46303 is closed, so check whether your version includes the fix.
- **Long-running ECS or container deployments on 1.18.x:** monitor memory and set restart or limit policies until #47827 is diagnosed.
- **Upcoming features:** browser-use agents (#47396) and HITL date and default-select fields (#47348, #44493) are worth tracking, but all are still open.
- **Internal refactors** (the #39993 repository and use-case isolation work, such as [#47860](https://github.com/langgenius/dify/pull/47860), [#47854](https://github.com/langgenius/dify/pull/47854), [#47834](https://github.com/langgenius/dify/pull/47834), [#47849](https://github.com/langgenius/dify/pull/47849) and [#47780](https://github.com/langgenius/dify/pull/47780)) shouldn't change public APIs. Self-hosters with forks or plugins that touch internals should expect merge friction.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-06

## 1. Today's Highlights
LiteLLM cut v1.113.0-rc.2, a v1.112.2 patch and an LTS patch (v1.108.25). The day's activity centered on Anthropic and Claude-family translation fixes. Vertex Claude prompt-cache misses, SSE streaming through fallbacks, and `thinking=False` handling all have open fix PRs. Issue and PR volume stayed high: 67 issues and 500 PRs were updated in 24h.

## 2. Releases & Breaking Changes
- **v1.113.0-rc.2**: release candidate. The notes provided contain only the cosign verification step, so no changelog details are available. Verify with `cosign verify ... ghcr.io/berriai/litellm:v1.113.0-rc.2`.
- **v1.112.2**: patch release. Notes are likewise limited to the verification instructions.
- **v1.108.25 (LTS)**: the `lts` image tag now points here. Backports continue on `lts/1.108.x`, for example [PR #54275](https://github.com/BerriAI/litellm/pull/54275) (billing for refused `/v1/messages` streams) and [PR #56323](https://github.com/BerriAI/litellm/pull/56323) (Vertex 403 matching).
- **Behavior change to watch**: Claude subscription OAuth requests are recorded at $0 when the seat allowance covers them (#52901, in 1.112.1). [Issue #56051](https://github.com/BerriAI/litellm/issues/56051) asked for an opt-out to keep API-equivalent cost. It was closed on 12-04.

## 3. New Model & Hardware Support
- **Providers in review (open PRs)**:
  - Gradium speech-to-text, billed on Gradium's own metered seconds: [PR #55856](https://github.com/BerriAI/litellm/pull/55856).
  - QuickRouter, OpenAI-compatible: [PR #55951](https://github.com/BerriAI/litellm/pull/55951).
  - Yoob STT/TTS: [PR #54997](https://github.com/BerriAI/litellm/pull/54997).
  - FlexAI, OpenAI-compatible: [PR #35770](https://github.com/BerriAI/litellm/pull/35770).
- **Requests**:
  - Cloudflare Workers AI image generation (Flux, Leonardo) through `/v1/images/generations`: [#55828](https://github.com/BerriAI/litellm/issues/55828), closed.
  - DashScope Wan 2.7/3.0 video generation: [#56426](https://github.com/BerriAI/litellm/issues/56426) (see section 5).
- **E2E coverage**: [PR #56492](https://github.com/BerriAI/litellm/pull/56492) broadens the Claude Code test matrix to Claude 5.5 and Fable 5.2. It covers long prompts on five routes, tool search on Azure Foundry and Vertex, and Vertex token counting.
- **Pricing**: [PR #27782](https://github.com/BerriAI/litellm/pull/27782) (glm-5.1) was closed.

## 4. Performance & Optimization
No benchmark numbers were reported today. Cost and cache efficiency work:
- **Vertex Claude prompt cache**: [PR #56493](https://github.com/BerriAI/litellm/pull/56493) sends `messages` after `system` and `tools` on `/v1/messages`. The PR says the cache missed on about half of follow-up turns. It addresses [#50070](https://github.com/BerriAI/litellm/issues/50070). [#56268](https://github.com/BerriAI/litellm/issues/56268) reports worse cache reads on `vertex_ai/` than on `bedrock/converse/` under Claude Code traffic. Whether #56493 fully covers that report is not stated.
- **Pricing refactor**: [PR #56486](https://github.com/BerriAI/litellm/pull/56486) prices token calls on their own `TokenRoute`. It includes a Rust pricing step.
- **Bedrock batch cost**: [PR #56433](https://github.com/BerriAI/litellm/pull/56433) prices a raw batch GET with the job's own model instead of billing $0.

## 5. Stability & Regressions
Ranked by apparent impact:
1. **Cost and billing errors**
   - After a streaming fallback, every chunk's `response_cost` is 0.0 ([#43947](https://github.com/BerriAI/litellm/issues/43947), closed).
   - Bedrock batches created outside LiteLLM were billed at $0 (fix: [#56433](https://github.com/BerriAI/litellm/pull/56433)).
2. **Silent truncation and wrong output**
   - Mistral `finish_reason: "model_length"` is reported as `stop`, so truncated answers look complete ([#55758](https://github.com/BerriAI/litellm/issues/55758), closed).
   - Gemini `generateContent` to Anthropic drops parallel calls to the same function and duplicates `tool_result` ids ([#53345](https://github.com/BerriAI/litellm/issues/53345), open).
   - Bedrock Claude 5 `json_schema` without thinking returns empty `content_filtered` replies ([#47687](https://github.com/BerriAI/litellm/issues/47687), closed).
   - vLLM per-request metrics are dropped in streaming ([#56372](https://github.com/BerriAI/litellm/issues/56372), open).
3. **Streaming and routing**
   - `/v1/messages` never streams when the provider sends `event:name` with no space and retries or fallbacks are configured ([#56484](https://github.com/BerriAI/litellm/issues/56484)). Fix: [PR #56487](https://github.com/BerriAI/litellm/pull/56487).
   - lowest-latency routing treats `tpm=0` or `rpm=0` as unlimited ([#39744](https://github.com/BerriAI/litellm/issues/39744), open, stale).
4. **Parameter and request handling**
   - `thinking=False` is dropped on Claude models that think by default, so reasoning tokens are still billed. Fix: [PR #56468](https://github.com/BerriAI/litellm/pull/56468).
   - Bedrock Mantle and Responses forward `temperature` despite `drop_params`, causing a 400 ([#53959](https://github.com/BerriAI/litellm/issues/53959), open).
   - Bedrock Responses retrieve, cancel and delete are rejected by the SDK ([#55897](https://github.com/BerriAI/litellm/issues/55897), closed).
   - Empty AWS credential env vars are treated as set, causing a 403 ([PR #55527](https://github.com/BerriAI/litellm/pull/55527)).
   - `token_counter` counts Gemini thought signatures in `tool_call_id`, so `enable_pre_call_checks` can reject valid requests ([#55522](https://github.com/BerriAI/litellm/issues/55522), closed).
5. **Observability and callbacks**
   - Message redaction replaces `DecisionsResponse` with a dict ([#55987](https://github.com/BerriAI/litellm/issues/55987), closed).
   - OpenTelemetry `set_attributes` calls `.get()` on responses that lack it ([#48719](https://github.com/BerriAI/litellm/issues/48719), open).
6. **Provider and integration issues**
   - Mistral pass-through can't use the Vibe allowance after Mistral's 12-01 policy change ([#56342](https://github.com/BerriAI/litellm/issues/56342), open).
   - DashScope async task status fails for Wan 2.7/3.0 because of an incorrect `X-DashScope-Async` header ([#56426](https://github.com/BerriAI/litellm/issues/56426), open).
   - MCP tool search returns a 500 ([#54411](https://github.com/BerriAI/litellm/issues/54411), open; the reporter is unsure whether it is a bug or a config error).
7. **Housekeeping**
   - The community PR review backlog is questioned in [#39911](https://github.com/BerriAI/litellm/issues/39911).

## 6. What This Means for Application Developers
- **Claude on Vertex**: expect better prompt-cache hit rates once [#56493](https://github.com/BerriAI/litellm/pull/56493) ships. Until then, compare cache read and write tokens against Bedrock if cost matters.
- **Claude with `thinking=False`**: don't assume it disables reasoning on Opus 5 or Haiku 5.5 until [#56468](https://github.com/BerriAI/litellm/pull/56468) lands. You may be billed for reasoning tokens.
- **Gemini-format clients routed to Anthropic**: avoid parallel calls to the same function for now ([#53345](https://github.com/BerriAI/litellm/issues/53345)).
- **Mistral**: check `finish_reason` handling. Truncation was masked as `stop` ([#55758](https://github.com/BerriAI/litellm/issues/55758)). Also factor in the 10x billing for non-Vibe harnesses ([#56342](https://github.com/BerriAI/litellm/issues/56342)).
- **Streaming with fallbacks**: for providers that emit `event:name`, streaming through `/v1/messages` may arrive all at once until [#56487](https://github.com/BerriAI/litellm/pull/56487) merges.
- **Cost dashboards**: audit spend after mid-stream fallbacks and for Bedrock batches created outside LiteLLM. Both could show $0 or undercount.
- **Upgrading**: v1.113.0-rc.2 has no published notes in this data, so read the full changelog before moving off v1.112.x. LTS users on 1.108.x continue to get backports.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*