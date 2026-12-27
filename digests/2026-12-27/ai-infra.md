# AI Infrastructure Digest 2026-12-27

> Generated: 2026-12-27 14:10 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Report: 2026-12-27

**Scope:** today's input covers only **Dify** (LLM application platform) and **LiteLLM** (LLM gateway). It has no inference engine, local runtime or fine-tuning framework, so it says little about the serving layer.

## 1. Ecosystem Overview

Neither project shipped a release, and the visible work is mostly correctness, security and protocol handling rather than new capability or speed. The most urgent item is LiteLLM [#42172](https://github.com/BerriAI/litellm/issues/42172), an open P1 report that a client's Claude subscription OAuth token is forwarded to a third-party `api_base`. In both projects, several defects fail quietly: missing rows, dropped content, or success reported after a failure. Credential handling is also in question, with that LiteLLM leak report and a new Dify security RFC on per-request LLM credentials.

## 2. Activity Comparison

| Project | Issues | PRs | Release (24h) | Top open risk |
|---|---|---|---|---|
| **Dify** | Total not reported (16 cited in digest) | 53 (20 in data) | None | HITL pause race, silent Oracle insert failure, MCP timeout |
| **LiteLLM** | 29 in data (total not stated) | 500 reported (20 in data) | None | OAuth token forwarding ([#42172](https://github.com/BerriAI/litellm/issues/42172)) |

The counts are not strictly comparable. LiteLLM's round figure of 500 may be a fetch cap, and both PR reviews are samples.

## 3. Model Support Race

**There is no leader today: neither digest shows newly shipped model or architecture support.**

| Project | Shipped | In progress |
|---|---|---|
| **Dify** | None | None reported |
| **LiteLLM** | None shown | Providers: [Agentgates](https://github.com/BerriAI/litellm/pull/50256), [GreenPT](https://github.com/BerriAI/litellm/pull/34697), [OpenCode Console](https://github.com/BerriAI/litellm/pull/61529). Compatibility fix: [GPT-6 Astra with thinking disabled](https://github.com/BerriAI/litellm/pull/42854) |

LiteLLM has more visible integration work, but that reflects its role as a gateway and does not show it winning a race.

## 4. Performance Frontier

No benchmarks or throughput, latency or memory figures were reported.

| Area | Today's evidence |
|---|---|
| KV cache, quantization, kernels | None |
| Batching | Proxy-managed [Fireworks AI batches](https://github.com/BerriAI/litellm/pull/55312) (a feature, with no performance claim) |
| Distributed serving and routing | LiteLLM TPM overshoot under concurrency ([#60826](https://github.com/BerriAI/litellm/issues/60826)) and post-cooldown bursts ([#60981](https://github.com/BerriAI/litellm/issues/60981)) |
| Payload efficiency | Proposed [image trimming before vLLM](https://github.com/BerriAI/litellm/pull/51839) |
| Perceived UI latency | Dify [skeleton loading](https://github.com/langgenius/dify/pull/49647) for Agent V2 |

The capacity problem that stands out is **admission control at the gateway**, not compute efficiency.

## 5. Layer Positioning

| Layer | Project today | Role | Main failure surface |
|---|---|---|---|
| Application / orchestration | Dify | Workflows, RAG, agents, evaluation | State persistence, ingestion, pagination, SDKs |
| Gateway | LiteLLM | Provider abstraction, routing, spend tracking, policy | Protocol translation, credentials, limits |
| Serving engine | No data | Batched GPU inference | Not assessed |
| Local runtime | No data | Single-machine or edge inference | Not assessed |
| Training / fine-tuning | No data | Model adaptation | Not assessed |

The two are complementary: Dify can sit above a gateway, so defects in either layer may reach the same application.

## 6. Trend Signals

These are signals from one day and two projects, not established trends.

1. **Credential boundaries need explicit testing.** Inspect the outbound headers on every non-Anthropic `api_base` that serves OAuth-authenticated clients. Wait for the [Dify RFC](https://github.com/langgenius/dify/issues/49662) before designing around per-request credentials.
2. **Translation fidelity is a gateway risk for agents.** LiteLLM reports cover [dropped tool references](https://github.com/BerriAI/litellm/issues/61828), [compression cutting the user's request](https://github.com/BerriAI/litellm/issues/61880) and [orphaned tool results causing 500s](https://github.com/BerriAI/litellm/issues/46467). Run full agent loops against each backend, not just chat smoke tests.
3. **Success signals can mislead.** Examples include [Oracle inserts](https://github.com/langgenius/dify/issues/43296), [dropped images](https://github.com/BerriAI/litellm/issues/61689) and [failed A2A streams logged as success](https://github.com/BerriAI/litellm/issues/61122). Verify outcomes end to end.
4. **Keep your own resilience controls.** Set client-side deadlines for [MCP over SSE](https://github.com/langgenius/dify/issues/49640), and add concurrency limits and backoff in front of gateway TPM limits.
5. **Test upgrades against your own database setup.** pgbouncer users on LiteLLM 1.114.0+ should check long-range spend queries ([#61803](https://github.com/BerriAI/litellm/issues/61803)). The issue is closed, but the digest does not show how or in which version.

**Priority for decision-makers:** first audit the OAuth passthrough configuration, then check agent tool flows and data completeness. Nothing in today's data calls for a change to model or hardware plans.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest: 2026-12-27

## Today's Highlights
No release shipped in the last 24h, and activity centered on correctness fixes in log pagination, evaluation datasets, RAG ingestion and the Node.js SDK. A proposal for per-request LLM credential overrides is back at design stage: implementation PR [#49634](https://github.com/langgenius/dify/pull/49634) was closed, and a security RFC ([#49662](https://github.com/langgenius/dify/issues/49662)) was opened.

## New Model & Hardware Support
No new models, backends or quantization formats appear in today's data.

## Performance & Optimization
No throughput, latency or memory figures were reported.
- **Agent V2 detail page loading** ([PR #49647](https://github.com/langgenius/dify/pull/49647), open): replaces full-screen spinners with skeletons and targets unnecessary empty chat-history fetches and layout shifts. It is stacked on #49645.

## Stability & Regressions
Ranked by estimated impact. "No fix PR shown" covers only the 20 of 53 PRs in this data.

| Severity | Problem | Fix status |
|---|---|---|
| High | Race between Celery workflow persistence and HITL (human-in-the-loop) pause creation, reported on 1.16.1 ([#40445](https://github.com/langgenius/dify/issues/40445)) | No fix PR shown |
| High | Oracle vector store returns an ID even when the insert fails ([#43296](https://github.com/langgenius/dify/issues/43296)) | [PR #43297](https://github.com/langgenius/dify/pull/43297) open |
| High | Cancelling dify-agent run admission can leave a retained run with no supervisor ([#49655](https://github.com/langgenius/dify/issues/49655)) | No fix PR shown |
| High | MCP SSE client ignores the configured timeout on POSTs (`Timeout(None)`), so requests may hang ([#49640](https://github.com/langgenius/dify/issues/49640)) | No fix PR shown |
| Medium | Logs and runs with identical timestamps go missing when paging ([#49658](https://github.com/langgenius/dify/issues/49658)) | [PR #49659](https://github.com/langgenius/dify/pull/49659) open |
| Medium | XLSX evaluation reads formula text instead of the cell result ([#49214](https://github.com/langgenius/dify/issues/49214)) | [PR #49549](https://github.com/langgenius/dify/pull/49549) open; also rejects uncached formulas |
| Medium | Metadata filter variables don't resolve in standalone Knowledge Retrieval runs ([#47562](https://github.com/langgenius/dify/issues/47562)) | [PR #49649](https://github.com/langgenius/dify/pull/49649) open |
| Medium | Workflows scheduled for the last Friday of the month can't be published ([#49629](https://github.com/langgenius/dify/issues/49629)) | No fix PR shown |
| Medium | List Operator passes validation with a blank extraction index, then fails on non-empty lists ([#49652](https://github.com/langgenius/dify/issues/49652)) | [PR #49656](https://github.com/langgenius/dify/pull/49656) open |
| Low | Node.js SDK emits SSE events for blocks without data ([#49643](https://github.com/langgenius/dify/issues/49643)) | [PR #49653](https://github.com/langgenius/dify/pull/49653) open |
| Low | Node.js SDK rejects chat queries over 10,000 characters client-side ([#49635](https://github.com/langgenius/dify/issues/49635)) | No fix PR shown |
| Low | Web app password reset truncates the return URL ([#49660](https://github.com/langgenius/dify/issues/49660)) | [PR #49661](https://github.com/langgenius/dify/pull/49661) open |
| Low | Rerunning web precompression can leave a stale gzip file ([#49623](https://github.com/langgenius/dify/issues/49623)) | No fix PR shown |

**Other fixes in progress**
- Text and image extraction from nested Word tables ([PR #49651](https://github.com/langgenius/dify/pull/49651))
- Rejecting CSV imports whose first data row is wider than the header ([PR #49650](https://github.com/langgenius/dify/pull/49650))
- Restoring "Add Field" in the JSON Schema visual editor ([PR #48690](https://github.com/langgenius/dify/pull/48690), closed; merge status not shown)

**Maintenance:** refactoring continues on explicit SQLAlchemy sessions ([#45584](https://github.com/langgenius/dify/issues/45584); PRs [#49664](https://github.com/langgenius/dify/pull/49664), [#49665](https://github.com/langgenius/dify/pull/49665)). Test hardening is tracked in [#42147](https://github.com/langgenius/dify/issues/42147).

## What This Means for Application Developers
- **Log and run exports:** until [#49659](https://github.com/langgenius/dify/pull/49659) lands, don't assume paginated results are complete, especially where many records share a timestamp.
- **MCP tools over SSE:** consider enforcing your own deadline around calls, since the configured timeout may not apply to POSTs ([#49640](https://github.com/langgenius/dify/issues/49640)).
- **Evaluation and ingestion:** check XLSX formula columns, nested Word tables and irregular CSVs before trusting scores or retrieval quality.
- **Node.js SDK users:** account for the 10,000-character query limit, and tolerate empty SSE events until [#49653](https://github.com/langgenius/dify/pull/49653) lands.
- **Coming API additions (not merged):**
  - `workflow_id` in `/v1/info` ([PR #49633](https://github.com/langgenius/dify/pull/49633)) would let clients detect the published workflow version.
  - Don't plan around per-request credential overrides yet; follow the [RFC](https://github.com/langgenius/dify/issues/49662).
- **Log deletion:** Console-only deletion of an app's historical logs is under review ([PR #48575](https://github.com/langgenius/dify/pull/48575)).

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest: 2026-12-27

## Today's Highlights
The most urgent item is [#42172](https://github.com/BerriAI/litellm/issues/42172), an open P1 report that a client's Claude subscription OAuth token is sent to a third-party `api_base` instead of the deployment's API key. A P0 spend-analytics regression affecting pgbouncer mode ([#61803](https://github.com/BerriAI/litellm/issues/61803)) was opened and closed on 12-26. No releases shipped, and much of the activity centres on `/v1/messages` translation and routing behaviour.

## Releases & Breaking Changes
No releases in the last 24h. Two open PRs would change behaviour if merged:
- [#61553](https://github.com/BerriAI/litellm/pull/61553) (marked breaking): Gemini and Vertex image sizes outside a model's tiers would only be adjusted when `drop_params` is on.
- [#55049](https://github.com/BerriAI/litellm/pull/55049): agent `static_headers` values would be masked for all callers. Renaming a header while keeping its masked value would return 400.

## New Model & Hardware Support
All items below are proposed or in review. None is shown as merged, and there is no new hardware or quantization work.
- **Providers:** [Agentgates](https://github.com/BerriAI/litellm/pull/50256), [GreenPT](https://github.com/BerriAI/litellm/pull/34697) (chat, embeddings, rerank) and [OpenCode Console](https://github.com/BerriAI/litellm/pull/61529) (with session forwarding).
- **Batches:** [#55312](https://github.com/BerriAI/litellm/pull/55312) runs Fireworks AI batches through the proxy's own batch execution.
- **Sandbox:** [#54706](https://github.com/BerriAI/litellm/pull/54706) adds kosa8 microVMs for `code_interpreter`.
- **Pricing request:** [MartLLM](https://github.com/BerriAI/litellm/issues/61905).

## Performance & Optimization
No benchmarked throughput, latency or memory work appears in this data. Related capacity items:
- [#60826](https://github.com/BerriAI/litellm/issues/60826): `usage-based-routing-v2` counts TPM only at completion, so concurrent requests can exceed a deployment's limit.
- [#60981](https://github.com/BerriAI/litellm/issues/60981): deployments return at full share after cooldown, so a still-failing one takes a burst each cycle.
- [#51839](https://github.com/BerriAI/litellm/pull/51839): proposed callback that trims oversized image payloads before they reach vLLM.

## Stability & Regressions
Ranked by my assessment of impact, not only by repository priority labels.

**Security and policy**
- [#42172](https://github.com/BerriAI/litellm/issues/42172): OAuth token forwarded to a third-party endpoint, reportedly with `forward_llm_provider_auth_headers` on or off. No fix PR among those shown.
- [#58575](https://github.com/BerriAI/litellm/pull/58575) (fix PR, open): a MASK keyword match can stop the content filter before it reaches a BLOCK match, letting the request through.

**High**
- [#61803](https://github.com/BerriAI/litellm/issues/61803): since 1.114.0, daily activity aggregation returns 500 for ranges of 30+ days with prepared statements disabled. Closed; the data does not show how it was resolved.
- [#61835](https://github.com/BerriAI/litellm/issues/61835): one unsupported OpenRouter request cools the deployment down for every caller.
- [#58485](https://github.com/BerriAI/litellm/issues/58485) (P1): the attempted-fallbacks header reports `1` on multi-hop chains; regressed in 1.104.0.

**`/v1/messages` and translation**
- [#61880](https://github.com/BerriAI/litellm/issues/61880): prompt compression mistakes a `tool_result` for the user's request and can cut the real one.
- [#61828](https://github.com/BerriAI/litellm/issues/61828): `tool_reference` results are dropped, so Claude Code's ToolSearch appears empty.
- [#46467](https://github.com/BerriAI/litellm/issues/46467): orphaned `tool_result` messages cause a 500 on Gemini.
- [#61689](https://github.com/BerriAI/litellm/issues/61689): SambaNova silently drops all images if one is unsupported.
- [#60584](https://github.com/BerriAI/litellm/issues/60584): HTTP 413 body-size errors are mapped to `ContextWindowExceededError`.
- Open fix PRs: [#61945](https://github.com/BerriAI/litellm/pull/61945) (PDF tool results), [#42854](https://github.com/BerriAI/litellm/pull/42854) (GPT-6 Astra 400 with thinking disabled), [#57338](https://github.com/BerriAI/litellm/pull/57338) (streamed thinking separators).

**Operations and observability**
- [#28044](https://github.com/BerriAI/litellm/issues/28044): DB-registered `chatgpt` models fail when streaming.
- [#60577](https://github.com/BerriAI/litellm/issues/60577): routes handle `HTTPException` from the failure hook inconsistently.
- [#61122](https://github.com/BerriAI/litellm/issues/61122): failed A2A streams are logged as success.
- [#60152](https://github.com/BerriAI/litellm/issues/60152): a replacement offline cost map is ignored at startup.
- [#57721](https://github.com/BerriAI/litellm/pull/57721) (fix PR): restores missing stream-end logs for legacy callbacks.

## What This Means for Application Developers
- **Audit Anthropic passthrough now.** If clients authenticate with Claude subscription OAuth and any `anthropic/` deployment uses a third-party `api_base`, separate those paths or verify the outbound headers.
- **Test agent loops on non-Anthropic backends.** Tool search, PDF tool results, history truncation and prompt compression all have open problems.
- **Don't treat TPM limits or cooldowns as hard protection.** Add your own concurrency limits and backoff.
- **Check your content filter rules** if MASK and BLOCK categories can match the same text.
- **pgbouncer users on 1.114+:** test long-range activity queries, and confirm which version contains a fix before upgrading to get it.

*Coverage: 29 issues and 20 of the PRs updated in the window (500 reported). PR comment counts were unavailable, so those 20 may not be the most discussed.*

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*