# AI Infrastructure Digest 2026-12-29

> Generated: 2026-12-28 17:28 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Report: 2026-12-29

**Scope:** Dify and LiteLLM only. No inference engine, local runtime or fine-tuning framework is in this input, so conclusions apply to the application and gateway layers, not the whole infrastructure stack.

## 1. Ecosystem Overview

Neither project released in the last 24h, and the sampled activity is mostly about correctness rather than new capability. LiteLLM's focus is spend accounting, router failover and streaming fidelity. Dify's is RAG quality, agent streaming, MCP OAuth and workflow observability. Both have open reports where a system silently does something other than expected, such as widening credential visibility (Dify) or failing to restore masked PII (LiteLLM).

## 2. Activity Comparison

| Project | Updated issues (sampled) | Updated PRs (sampled) | Release | Top reported risk |
|---|---|---|---|---|
| Dify | 34 (30) | 500* (20) | None | "Only me" API key saved as workspace-wide ([#49761](https://github.com/langgenius/dify/issues/49761)) |
| LiteLLM | 59 (30) | 500* (20) | None | p1: streaming Presidio masking never restores PII ([#49638](https://github.com/BerriAI/litellm/issues/49638)) |

\*Both show exactly 500, which is probably a collection cap. Don't use it to compare PR velocity.

LiteLLM had about 1.7× as many updated issues as Dify. That measures activity, not defect rate or project health.

## 3. Model Support Race

The data does not support naming a leader, and it shows no new architecture, backend or quantization support.

| Project | Item | Status |
|---|---|---|
| LiteLLM | Five Perplexity models in the cost map, plus a Cohere price fix and Bedrock image/video flags ([PR #61841](https://github.com/BerriAI/litellm/pull/61841)) | Closed (merge not confirmed) |
| LiteLLM | `github_copilot/grok-4.7` routed to the Responses API ([PR #60621](https://github.com/BerriAI/litellm/pull/60621)) | Open |
| Dify | No new models | N/A |

LiteLLM has more model-facing work, as expected for a gateway. Dify's model-related item concerns retirement: [#49791](https://github.com/langgenius/dify/issues/49791) reports that OpenAI will shut down `gpt-4o-mini-transcribe` on February 26, 2027.

## 4. Performance Frontier

The sampled effort is in request-path overhead and prompt-cache reuse.

| Area | Dify | LiteLLM |
|---|---|---|
| **Prompt / prefix cache** | RFC on whether context compaction hurts cache hits ([#44826](https://github.com/langgenius/dify/issues/44826), unverified) | Reuse cached history when the system prompt changes on Bedrock ([PR #61899](https://github.com/BerriAI/litellm/pull/61899), open) |
| **Request-path overhead** | Publish queries cut from 62 to 5 SELECTs for ten nodes ([PR #48560](https://github.com/langgenius/dify/pull/48560), open) | OAuth token fetched on every Vertex Gemini image request ([#53338](https://github.com/BerriAI/litellm/issues/53338), open) |
| **Payload and scaling** | Saved-message pagination ([#49692](https://github.com/langgenius/dify/issues/49692)); multi-MB icons in list pages ([PR #46706](https://github.com/langgenius/dify/pull/46706)) | Import overhead ([PR #62085](https://github.com/BerriAI/litellm/pull/62085)) |
| **Regressions** | None highlighted | v1.114.1 latency and throughput report ([#59769](https://github.com/BerriAI/litellm/issues/59769), closed; no root cause given) |

The sample contains no work on KV-cache internals, inference batching, quantization, distributed serving or kernels. Those belong mostly to engines, which are not covered here.

## 5. Layer Positioning

| Layer | Project | Role | Typical failure in today's data |
|---|---|---|---|
| Application / orchestration | Dify | Workflows, agents, RAG, plugins | Wrong retrieval results, broken pause/resume, permission scope |
| Gateway | LiteLLM | Provider abstraction, routing, budgets, guardrails | Wrong cost figures, ineffective failover, lost stream fields |
| Serving engine | Not covered | | |
| Local runtime | Not covered | | |
| Training / fine-tuning | Not covered | | |

The two are largely complementary. Dify sits closer to end users and their data, while LiteLLM sits between applications and model providers. Dify is better described as an application platform than as core infrastructure.

## 6. Trend Signals

1. **Reasoning output strains streaming pipelines.** Dify misses think tags split across chunks ([#49090](https://github.com/langgenius/dify/issues/49090)), and LiteLLM drops `reasoning_details`-only chunks ([#48401](https://github.com/BerriAI/litellm/issues/48401)).
   **Action:** test multi-turn reasoning and tool use end to end, with streaming on and off.

2. **Prompt caching is becoming a design constraint.** Both projects have work on what invalidates cached context.
   **Action:** track cache-hit rate and check how compaction or system-prompt changes affect it.

3. **Gateway cost figures need independent checks.** Open LiteLLM reports cover Azure Grok reasoning tokens ([#62012](https://github.com/BerriAI/litellm/issues/62012)), disconnected Bedrock streams ([#56850](https://github.com/BerriAI/litellm/issues/56850)) and sync Anthropic streams ([#59368](https://github.com/BerriAI/litellm/issues/59368)).
   **Action:** reconcile against provider invoices.

4. **Failover needs testing under partial failure.** Open reports describe one bad request cooling down a deployment for everyone ([#61835](https://github.com/BerriAI/litellm/issues/61835)) and request bursts to still-failing deployments ([#60981](https://github.com/BerriAI/litellm/issues/60981)).
   **Action:** inject unsupported requests, rate limits and provider outages in load tests.

5. **Success signals can mislead.** Dify's Node.js SDK can return partial text from a failed workflow as success ([#49006](https://github.com/langgenius/dify/issues/49006)), and URL imports can index error pages ([#49771](https://github.com/langgenius/dify/issues/49771)).
   **Action:** check explicit status and validate ingested content.

**Check first this week**
- **Dify:** confirm the saved scope of any "Only me" keys, and test resuming paused workflows before upgrading.
- **LiteLLM:** where PII restoration matters, use non-streaming until [#49638](https://github.com/BerriAI/litellm/issues/49638) is fixed, and benchmark before moving to v1.114.x.

---
*Based on sampled digest summaries (20 of the updated PRs per project). Issue claims are reports that have not been independently verified, and "open" fixes may change before merging.*

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest: 2026-12-29

## Today's Highlights
No releases landed in the last 24h; activity centers on correctness bugs in RAG, agent streaming, MCP OAuth and workflow observability. The most sensitive new report is [#49761](https://github.com/langgenius/dify/issues/49761): a data source API key set to "Only me" is reportedly saved as workspace-wide. Among open PRs, [#48560](https://github.com/langgenius/dify/pull/48560) reports cutting a ten-node Workflow Agent publication operation from 62 SELECTs to 5.

## New Model & Hardware Support
No new models, backends or quantization formats appear in this data.

## Performance & Optimization

| Item | Status | Detail |
|---|---|---|
| [PR #48560](https://github.com/langgenius/dify/pull/48560): batch Agent queries at publish | Open, waiting for author | 62 → 5 SELECTs to validate and copy bindings for ten roster nodes; shared by Workflows and Snippets |
| [#44826](https://github.com/langgenius/dify/issues/44826): context compaction vs. prefix cache | Open RFC | The title contrasts 10% and 99% hit rates and suggests compaction "might be" the cause; not verified here |
| [#49692](https://github.com/langgenius/dify/issues/49692): saved-message pagination | Open | Every page loads all saved-message IDs, so cost grows with the user's total saved messages |
| [PR #46706](https://github.com/langgenius/dify/pull/46706): dataset icons via file previews | Open | Addresses multi-MB Base64 icons returned in every knowledge-base list page |

## Stability & Regressions
Ranked by assessed impact. "None shown" means no fix PR appears in the sampled data.

**High: access control and data integrity**

| Issue | Problem | Fix PR |
|---|---|---|
| [#49761](https://github.com/langgenius/dify/issues/49761) | "Only me" API key visibility silently becomes workspace-wide | None shown |
| [#38518](https://github.com/langgenius/dify/issues/38518) | Deleting a knowledge base during indexing orphans segments, child chunks and pgvector tables | None shown |
| [#48362](https://github.com/langgenius/dify/issues/48362) | Human-input pauses written by 1.15 fail to resume correctly | [#48492](https://github.com/langgenius/dify/pull/48492) (waiting for author) |
| [PR #48465](https://github.com/langgenius/dify/pull/48465) | Resuming pauses saved with the 1.13 variable pool format | Same PR (waiting for author) |

**Medium: wrong results or failed integrations**

| Issue | Problem | Fix PR |
|---|---|---|
| [#49737](https://github.com/langgenius/dify/issues/49737), [#49736](https://github.com/langgenius/dify/issues/49736) | MCP OAuth omits the `resource` parameter; picks the wrong authorization server when the issuer has a path | None shown |
| [#49787](https://github.com/langgenius/dify/issues/49787) | ReAct knowledge routing sends literal `{input}` to completion models | None shown |
| [#49798](https://github.com/langgenius/dify/issues/49798) | VikingDB filters metadata after `top_k`, returning too few or no results | None shown |
| [#49741](https://github.com/langgenius/dify/issues/49741) | Multiple-mode retrieval discards higher-scoring duplicates | None shown |
| [#49771](https://github.com/langgenius/dify/issues/49771) | URL imports index HTTP error pages as content | None shown |
| [#49090](https://github.com/langgenius/dify/issues/49090) | Think tags split across stream chunks are not recognised | [#49092](https://github.com/langgenius/dify/pull/49092), [#49105](https://github.com/langgenius/dify/pull/49105) (overlapping) |
| [#49083](https://github.com/langgenius/dify/issues/49083) | Malformed or non-object tool arguments in the function-calling runner | [#49084](https://github.com/langgenius/dify/pull/49084) (waiting for author) |
| [PR #48790](https://github.com/langgenius/dify/pull/48790) | Untyped custom tool body properties are sent as `null` | Same PR |
| [#49006](https://github.com/langgenius/dify/issues/49006) | Node.js SDK `toText()` returns partial text from a failed workflow as success | [#49007](https://github.com/langgenius/dify/pull/49007) |
| [#44900](https://github.com/langgenius/dify/issues/44900) | Required File parameters are not enforced on multipart webhooks | [#49228](https://github.com/langgenius/dify/pull/49228) |
| [#49747](https://github.com/langgenius/dify/issues/49747) | Confirmed DSL imports skip plugin dependency caching and leave stale draft variables | None shown |

**Lower: observability and text processing**
- **Run counts:** LogStore raises `TypeError` on numeric strings ([#49789](https://github.com/langgenius/dify/issues/49789)) and counts runs outside the time range ([#49788](https://github.com/langgenius/dify/issues/49788)). Paused runs are missing from the Console status breakdown ([#49790](https://github.com/langgenius/dify/issues/49790)).
- **Chunking and extraction:** The splitter collapses consecutive spaces ([#45257](https://github.com/langgenius/dify/issues/45257)). Open PRs preserve Markdown reference links ([#48994](https://github.com/langgenius/dify/pull/48994)), XLSX URL fragments ([#49063](https://github.com/langgenius/dify/pull/49063)) and legacy XLS hyperlinks ([#49070](https://github.com/langgenius/dify/pull/49070)).
- **Closed today or recently updated:** Schedule Trigger timezone data ([#44571](https://github.com/langgenius/dify/issues/44571)) and CoT "final answer" handling ([#45400](https://github.com/langgenius/dify/issues/45400)) show as closed. The data does not say how they were resolved.

## What This Means for Application Developers
- **Check credential visibility.** If you rely on "Only me" data source keys, verify the saved scope ([#49761](https://github.com/langgenius/dify/issues/49761)).
- **Test upgrades with paused workflows.** Runs paused on older versions may not resume cleanly while [#48492](https://github.com/langgenius/dify/pull/48492) and [#48465](https://github.com/langgenius/dify/pull/48465) remain open.
- **Validate RAG output.** Check imported URLs for error pages, and test filtered retrieval if you use VikingDB.
- **Check SDK failure handling.** Until [#49007](https://github.com/langgenius/dify/pull/49007) merges, don't treat `toText()` output alone as proof of workflow success.
- **Plan for a model shutdown.** [#49791](https://github.com/langgenius/dify/issues/49791) reports that OpenAI will shut down `gpt-4o-mini-transcribe` on February 26, 2027. The issue points to `web-e2e.yml`; check your own app configurations too.
- **Watch architecture and agent features.** Relevant items are the dedicated App Runner proposal ([#49774](https://github.com/langgenius/dify/issues/49774)), variable binding for new Agent node tool parameters ([#49192](https://github.com/langgenius/dify/issues/49192)) and human contacts for `ask_human` ([#42216](https://github.com/langgenius/dify/issues/42216)).

---
*Coverage: based on 30 of 34 updated issues and 20 of 500 updated PRs. PR comment counts were unavailable, so the PR sample may not reflect the most discussed changes.*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest: 2026-12-29

## 1. Today's Highlights
No release shipped in the last 24h. Activity centers on spend-accounting accuracy, router failover and cooldown behavior, and streaming fidelity, especially the loss of `reasoning_details`. The top-priority open bug in the issue sample is a p1 where Presidio PII masking breaks value restoration when `stream=true` ([#49638](https://github.com/BerriAI/litellm/issues/49638)).

## 2. New Model & Hardware Support
No new hardware, backend or quantization work appears in the sampled items.

- **`github_copilot/grok-4.7` (open):** routes to the Responses API, since Copilot rejects it on chat completions ([PR #60621](https://github.com/BerriAI/litellm/pull/60621)).
- **Cost map (closed):** adds five Perplexity models, fixes a Cohere embedding price that was 1,000× too high and marks Bedrock image/video input support ([PR #61841](https://github.com/BerriAI/litellm/pull/61841)).
- **Batch cancel for Mistral and Gemini (open):** [PR #43380](https://github.com/BerriAI/litellm/pull/43380).
- **Per-user Claude Code connections (open):** covers subscription traffic ([PR #61176](https://github.com/BerriAI/litellm/pull/61176)).

## 3. Performance & Optimization
No benchmark figures are given in the sampled summaries.

- **v1.114.1 latency and throughput regression (closed):** reported as severe, with direct backend calls still fast. The summary gives no root cause or fix reference ([#59769](https://github.com/BerriAI/litellm/issues/59769)).
- **Vertex Gemini image routes (open):** every request rebuilds credentials and fetches a new OAuth token ([#53338](https://github.com/BerriAI/litellm/issues/53338)).
- **Import overhead (open):** keeps `filelock` out of `import litellm` so `id()` and `deepcopy` stay fast ([PR #62085](https://github.com/BerriAI/litellm/pull/62085)).
- **Bedrock prompt caching (open):** reuses cached history when the system prompt changes on Runtime Responses ([PR #61899](https://github.com/BerriAI/litellm/pull/61899)).

## 4. Stability & Regressions
Ranked by estimated impact. "No fix PR" means none appears in the sampled PRs.

### High: safety and availability
| Issue | Status | Impact | Fix PR |
|---|---|---|---|
| [#49638](https://github.com/BerriAI/litellm/issues/49638) | Open (p1) | Streaming Presidio masking uses unnumbered tokens, so PII is never restored | No fix PR |
| [#61835](https://github.com/BerriAI/litellm/issues/61835) | Open | One unsupported OpenRouter request cools down the deployment for all callers | No fix PR |
| [#60981](https://github.com/BerriAI/litellm/issues/60981) | Open | Still-failing deployments take a request burst after each cooldown | No fix PR |
| [#60098](https://github.com/BerriAI/litellm/issues/60098) | Open | Model rate-limit check returns 429 instead of failing over to a healthy sibling | No fix PR |
| [#60105](https://github.com/BerriAI/litellm/issues/60105) | Open | Stream fallback retries already-failed targets until `max_fallbacks` | No fix PR |
| [#45785](https://github.com/BerriAI/litellm/issues/45785) | Open | Intermittent Vertex 401s from stale access tokens | No fix PR |

### High: billing and budgets
| Issue | Status | Impact | Fix PR |
|---|---|---|---|
| [#62012](https://github.com/BerriAI/litellm/issues/62012) | Open | Azure Grok cost uses the wrong token accounting for reasoning models | No fix PR |
| [#56850](https://github.com/BerriAI/litellm/issues/56850) | Open | Disconnected Bedrock `/v1/messages` streams are billed on a cache-blind estimate | No fix PR |
| [#59368](https://github.com/BerriAI/litellm/issues/59368) | Open | Sync Anthropic streams log the first output count, not the final one | Possibly related: [PR #59448](https://github.com/BerriAI/litellm/pull/59448) (closed) |
| [#56626](https://github.com/BerriAI/litellm/issues/56626) | Closed | `max_budget_per_session` not charged when requests carry native `metadata` | None listed |

A related open PR, [#62069](https://github.com/BerriAI/litellm/pull/62069), fixes reasoning and cached token counting for OCI.

### Medium: correctness
- **Reasoning data lost in streams:** OpenRouter `reasoning_details`-only chunks are dropped ([#48401](https://github.com/BerriAI/litellm/issues/48401)). Open fixes: [PR #48462](https://github.com/BerriAI/litellm/pull/48462) and [PR #59294](https://github.com/BerriAI/litellm/pull/59294), which address rebuilding messages from chunks.
- **Prompt compression:** a `tool_result` is mistaken for the user's request, which can cut the real one ([#61880](https://github.com/BerriAI/litellm/issues/61880)).
- **Bedrock Mantle:** tool schemas with `maxLength` above 10000 now get 400s after a provider-side limit change ([#55105](https://github.com/BerriAI/litellm/issues/55105)).
- **Scheduler:** releases the whole priority queue at once when no deployment is healthy ([#61470](https://github.com/BerriAI/litellm/issues/61470)).
- **Streaming provider fields:** extras on the final usage chunk are dropped ([#46613](https://github.com/BerriAI/litellm/issues/46613)).

### Log delivery fixes in progress
- SQS: [PR #62087](https://github.com/BerriAI/litellm/pull/62087) keeps logs queued when a send fails.
- Azure Storage: [PR #61391](https://github.com/BerriAI/litellm/pull/61391) does the same for failed uploads.

## 5. What This Means for Application Developers
- **Check spend figures:** reconcile against provider invoices if you use reasoning models, streaming with disconnects, or Azure Grok.
- **Streaming with reasoning models:** if you rebuild messages with `stream_chunk_builder`, signatures or encrypted reasoning can be lost, which affects multi-turn continuity.
- **PII guardrails:** test streaming and non-streaming paths separately. Until [#49638](https://github.com/BerriAI/litellm/issues/49638) is fixed, use non-streaming where restoration matters.
- **Router resilience:** don't assume cooldown and fallback will isolate failures cleanly. Load-test partial outages, especially with OpenRouter or model rate-limit pre-call checks.
- **Upgrades:** benchmark latency before and after moving to v1.114.x, given [#59769](https://github.com/BerriAI/litellm/issues/59769).
- **Bedrock Mantle agents:** cap tool-schema `maxLength` at 10000 or below.

*Coverage: this digest draws on 30 of 59 updated issues and 20 of 500 updated PRs.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*