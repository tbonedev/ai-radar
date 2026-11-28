# AI Infrastructure Digest 2026-11-28

> Generated: 2026-11-28 15:56 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Comparison — 2026-11-28

**Scope note:** Only two projects were provided: Dify (application and agent platform) and LiteLLM (gateway). No inference engine, local runtime or fine-tuning digest was supplied. Sections 3–5 are limited to what these two reports support. Neither digest gave exact issue or PR counts, so the table below uses what each one states.

## 1. Ecosystem Overview
Today's activity sits in the layers above model serving: the gateway (LiteLLM) and the application and agent platform (Dify). Neither shipped a new model or a performance feature. The work is correctness, security and multi-tenant hardening. Agent infrastructure is the common thread. Dify is working on Agent v2, MCP and plugin-daemon fixes. LiteLLM is working on MCP OAuth, A2A 1.0 agent cards and team and member budget controls. Secret handling, spend accounting and tenant isolation are the dominant bug classes. Neither digest reported throughput or latency numbers.

## 2. Activity Comparison

| Project | Layer | Issues (as reported) | PRs (as reported) | Release status |
|---|---|---|---|---|
| Dify | App/agent platform | About 8 items discussed (e.g. #47386, #47409, #47410, #47403, #46861), plus 2 closed frontend issues | About 15 items discussed (e.g. #47411, #47412, #47413, #46862, #39473), including 1 closed (#47406) | No release in the last 24h |
| LiteLLM | Gateway/proxy | About 18 items discussed, ranging from new to stale | About 10 items discussed (e.g. #52541, #54976, #54945, #54948); the digest saw only the top 20 of 400 PRs by comment count | v1.108.20 (LTS) shipped; main line is at 1.111.x, and 1.111.0 has a startup regression |

These figures count items named in the digests. They are not totals. LiteLLM's own figure of 400 PRs in 24h is the only true volume number, and it comes with a sampling caveat.

## 3. Model Support Race
There is no clear leader. Neither project shipped new model or architecture support today.

- **LiteLLM** has the more model-facing work, and it is metadata and accounting work:
  - Mistral retirement dates for nine models ([#54976](https://github.com/BerriAI/litellm/pull/54976), open).
  - Rust gateway support for the model IDs Claude Code lists ([#54974](https://github.com/BerriAI/litellm/pull/54974), open).
  - Cost-map gaps for Azure AI Decision-1.1 Data Zone pricing ([#53787](https://github.com/BerriAI/litellm/issues/53787)) and for Vertex deprecation dates ([#54436](https://github.com/BerriAI/litellm/issues/54436)).
- **Dify** has one capability item, [#39478](https://github.com/langgenius/dify/pull/39478). It replaces a blanket vision gate with per-file-type feature checks, so models like qwen-long can receive documents.

Takeaway: the gap is in the quality of capability and price metadata. The gateway and platform layers have to keep that data accurate for every provider model.

## 4. Performance Frontier
There is no KV cache, batching, quantization, kernel or distributed-serving work in these two digests. The effort that does exist is about resource efficiency around inference:

- **Connection and session handling (Dify):** [#45896](https://github.com/langgenius/dify/pull/45896) releases the DB session before the external moderation call, so a connection isn't held during network I/O. [#45584](https://github.com/langgenius/dify/issues/45584) and [#47402](https://github.com/langgenius/dify/pull/47402) move code onto an injected session maker.
- **Connection timeouts (Dify):** [#39321](https://github.com/langgenius/dify/pull/39321) fixes the MCP fallback order, so a hang no longer lasts the default 300 s `sse_read_timeout`.
- **Observability (LiteLLM):** [#54756](https://github.com/BerriAI/litellm/pull/54756) adds Prometheus gauges for team member budgets. [#53040](https://github.com/BerriAI/litellm/issues/53040) asks for per-attempt routing outcomes, since a fallback success returns 200 and hides the primary's failure.
- **Async logging (LiteLLM):** [#36548](https://github.com/BerriAI/litellm/issues/36548) reports that `LoggingWorker` drops its queue when the event loop changes. This is open and stale.

For engine-level optimization trends, refer to the serving-engine digests, which weren't part of this input.

## 5. Layer Positioning

| Layer | Project | Today's focus |
|---|---|---|
| Application and agent platform | Dify | Agent v2 runtime, chatflow state, RAG retrieval and moderation, plugin daemon, `difyctl` |
| Gateway/proxy | LiteLLM | Routing, spend tracking, budgets, auth, provider translation, MCP and A2A |
| Serving engine, local runtime, fine-tuning | Not covered | No data supplied |

How the two relate:
- Dify consumes models. It cares about what a model can accept (files, vision) and how the platform behaves around it (moderation, retrieval thresholds).
- LiteLLM normalizes providers. It cares about what a call costs, who may make it and where it is routed.
- The two overlap on agent protocols. Both are working on MCP, and LiteLLM is also working on A2A.

## 6. Trend Signals
1. **Multi-tenancy and security are the main risk.**
   - Dify: secrets in the Agent v2 `agent_backend_request` input are not redacted ([#47386](https://github.com/langgenius/dify/issues/47386)).
   - LiteLLM: the process-global Bedrock tool-name mapping rewrites tool names across keys ([#54172](https://github.com/BerriAI/litellm/issues/54172)), and unauthenticated bearers write rows into spend tables ([#42689](https://github.com/BerriAI/litellm/issues/42689)).
2. **MCP and agent protocols are still unstable.** Dify's MCP fallback and Agent v2 setup friction, and LiteLLM's MCP OAuth issuer handling (RFC 9207, [#49857](https://github.com/BerriAI/litellm/issues/49857)) and A2A 1.0 card format ([#54448](https://github.com/BerriAI/litellm/issues/54448)), show interop is still being worked out.
3. **Cost governance is being built out.** LiteLLM is adding team and member budget controls and metrics. Pricing and deprecation metadata are still incomplete.
4. **Schema and state migrations carry risk.** Dify's partial-index migration ([#39473](https://github.com/langgenius/dify/pull/39473)) and chatflow variable rename ([#47410](https://github.com/langgenius/dify/issues/47410)) show it for platform data. LiteLLM's prisma 0.15 break ([#54951](https://github.com/BerriAI/litellm/issues/54951)) shows it for dependencies.
5. **Breaking changes are coming to pass-through.** [#52541](https://github.com/BerriAI/litellm/pull/52541) will require `use_in_pass_through` on deployments.

**What application developers should do:**
- Pin prisma below 0.15 or use the LTS tag for LiteLLM, and don't adopt 1.111.0 for DB-backed installs.
- Keep plaintext secrets out of Dify Agent v2 env values until #47386 is fixed.
- Don't rename a published Dify conversation variable on a live chatflow. Add a new one instead.
- Audit `use_in_pass_through` before #52541 lands.
- Treat Vertex deprecation alerts and Azure Data Zone costs in LiteLLM as advisory.
- Send one input per call for Vertex Gemini embeddings ([#38823](https://github.com/BerriAI/litellm/issues/38823)).
- Test MCP and A2A integrations against strict clients before relying on them.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest — 2026-11-28

Dify isn't an inference engine. It's an LLM app and agent platform that sits above the serving layer. The notes below read the items from that angle.

## 1. Today's Highlights
There were no releases in the last 24 hours. Activity is bug triage plus fix PRs for four user-facing defects. Two are in the agent and chatflow runtime: output moderation in agent apps, and conversation-variable rename. The other two are plugin-daemon error handling and hybrid retrieval threshold filtering. The `difyctl` CLI and the `#45584` session and engine refactor are also moving.

## 2. Releases & Breaking Changes
No releases today.

- The `agent_v2` node needs a separate Agent backend service. In a standard Docker Compose self-host, `AGENT_BACKEND_BASE_URL` is unset, so the node fails with a generic `base_url is required…` error. [PR #39878](https://github.com/langgenius/dify/pull/39878) adds configuration guidance to that error message. It is still open.
- [PR #39473](https://github.com/langgenius/dify/pull/39473) is open and carries the `lgtm` label. It replaces the `STORED GENERATED` column `roster_unique_name` on `agents` with a partial unique index. The generated column breaks on PostgreSQL with `wal_level=logical`, with the error `Replica identity must not contain unpublished generated columns`. It is a schema migration, so check it before upgrading if you run logical replication.

## 3. New Model & Hardware Support
Nothing landed today. These items are related:
- [PR #39478](https://github.com/langgenius/dify/pull/39478) is open. Today the agent runner gates uploaded files on `ModelFeature.VISION`. That silently drops documents for models that don't declare vision, such as qwen-long. The PR switches to a per-file-type model feature check.
- [PR #39321](https://github.com/langgenius/dify/pull/39321) is open. It fixes the MCP client fallback order. It tries streamable-http first and catches httpx timeouts, so a streamable-http server no longer hangs for the default 300 s `sse_read_timeout`.

## 4. Performance & Optimization
- [Issue #45584](https://github.com/langgenius/dify/issues/45584) is a good-first-issue refactor to use an injected SQLAlchemy engine/session maker. It has 21 comments. Related PRs:
  - [PR #45896](https://github.com/langgenius/dify/pull/45896) (XL, waiting for author) releases the DB session before decrypting the moderation extension's API key and making the external HTTP call. This stops a DB connection being held during network I/O, which helps pool pressure under load.
  - [PR #47402](https://github.com/langgenius/dify/pull/47402) (waiting for author) moves `WorkflowToolProviderController.get_tools()` off the global `db.engine` and onto an injected session maker.
- [Issue #45583](https://github.com/langgenius/dify/issues/45583) tracks dependency injection in the current Flask app.
- [PR #46799](https://github.com/langgenius/dify/pull/46799) (XXL) adds CSV export of conversation logs for Chatflow, Chatbot and legacy Agent apps. It supports date-range, user and account filters, and uses the existing paid-plan entitlement on Cloud.
- Frontend: [PR #47414](https://github.com/langgenius/dify/pull/47414) hardens the Coachmark component's API, accessibility and geometry performance. [Issue #42945](https://github.com/langgenius/dify/issues/42945) (i18n build analysis cost) and [Issue #42940](https://github.com/langgenius/dify/issues/42940) (Vite DevTools in the Vinext workflow) were closed.

No throughput or latency numbers were reported.

## 5. Stability & Regressions
Ranked by severity:

1. **Secret leakage, Agent v2.** [Issue #47386](https://github.com/langgenius/dify/issues/47386) reports that inline secret values in the agent env aren't redacted from the node's `agent_backend_request` input. They are visible in run logs and inputs. It was reported against `main` on a Docker self-host. No fix PR yet.
2. **Chatflow conversation variable rename.** [Issue #47410](https://github.com/langgenius/dify/issues/47410): renaming a conversation variable breaks every existing conversation. Fix: [PR #47413](https://github.com/langgenius/dify/pull/47413), which reconciles existing rows against the published definition.
3. **Hybrid search returns zero results.** [PR #47411](https://github.com/langgenius/dify/pull/47411) fixes a bug from #47357. With `score_threshold` enabled, hybrid search drops unscored full-text documents. Since #35233 the early embedding threshold is skipped, so those documents have no score. Vector and full-text search still return hits.
4. **Agent moderation.** [Issue #47409](https://github.com/langgenius/dify/issues/47409): agent apps with output moderation show the answer twice and never replace a flagged answer. Fix: [PR #47412](https://github.com/langgenius/dify/pull/47412).
5. **Plugin daemon errors masked.** [Issue #46861](https://github.com/langgenius/dify/issues/46861): daemon failures come back as `invalid_param` instead of the real error. Fix: [PR #46862](https://github.com/langgenius/dify/pull/46862).
6. **`difyctl` CLI.** These are lower severity:
   - [Issue #47403](https://github.com/langgenius/dify/issues/47403): buffered SSE events are still emitted after Ctrl+C. No fix PR is listed.
   - [PR #47194](https://github.com/langgenius/dify/pull/47194) fixes stale pending-form state after a human-input pause.
   - [PR #47391](https://github.com/langgenius/dify/pull/47391) rejects multipart file-map keys that can't be represented.
   - [PR #47390](https://github.com/langgenius/dify/pull/47390) decodes JSON Pointer validation locations.
7. **UI and i18n.** [PR #43241](https://github.com/langgenius/dify/pull/43241) fixes `0` being rejected in required number inputs. [PR #41810](https://github.com/langgenius/dify/pull/41810) resets cleared optional file tool inputs. [PR #47415](https://github.com/langgenius/dify/pull/47415) keeps HTTP header literals untranslated in the ja-JP locale.

Test and CI hygiene: [PR #46366](https://github.com/langgenius/dify/pull/46366) is open. [PR #47406](https://github.com/langgenius/dify/pull/47406) was closed. Both move test files into strict pyrefly. [Issue #47417](https://github.com/langgenius/dify/issues/47417) aligns `api/AGENTS.md` and `make test` with the root resource guardrail.

## 6. What This Means for Application Developers
- **Secrets in Agent v2:** until [#47386](https://github.com/langgenius/dify/issues/47386) is fixed, don't put plaintext secrets in the agent env of a self-hosted workflow. Use proper secret or credential mechanisms, and restrict who can view run logs.
- **Chatflow:** don't rename a conversation variable in a published chatflow that has live conversations until [#47413](https://github.com/langgenius/dify/pull/47413) lands. Add a new variable instead.
- **Moderation with agents:** expect duplicated answers and no replacement of flagged output until [#47412](https://github.com/langgenius/dify/pull/47412) merges.
- **RAG:** if Retrieval Testing returns nothing in hybrid mode with a score threshold, try vector or full-text mode, or lower the threshold, while [#47411](https://github.com/langgenius/dify/pull/47411) is pending.
- **Self-hosting Agent v2:** set `AGENT_BACKEND_BASE_URL` and run the Agent backend service. The stock Compose stack doesn't include it. Check the PostgreSQL `wal_level` before the migration in [#39473](https://github.com/langgenius/dify/pull/39473).
- **MCP:** if the server URL doesn't end in `/mcp` or `/sse`, connections can hang for up to 300 s. [#39321](https://github.com/langgenius/dify/pull/39321) addresses this.
- **Plugins and CLI:** plugin daemon failures may show up as `invalid_param` until [#46862](https://github.com/langgenius/dify/pull/46862) merges. In CI scripts using `difyctl`, don't rely on clean cancellation of streamed output ([#47403](https://github.com/langgenius/dify/issues/47403)).

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-11-28

## 1. Today's Highlights
LiteLLM shipped **v1.108.20 (LTS)** while the main line is already at 1.111.x. A fresh regression there breaks proxy startup with a DB on prisma 0.15. Most of the day's activity is on proxy hardening: spend-log pollution from unauthenticated keys, MCP OAuth issuer handling, A2A 1.0 agent cards, and team and member budget controls. The data set is 400 PRs in 24h, and I only saw the top 20 by comment count.

## 2. Releases & Breaking Changes
- **v1.108.20 (LTS)**: The `lts` image tag (`ghcr.io/berriai/litellm:lts`) now points to this patch. The release notes in the data are truncated and don't list a changelog, so check the upstream release page before upgrading. Releases are cosign-verifiable.
- **Breaking-change PR (open)**: [#52541](https://github.com/BerriAI/litellm/pull/52541) `fix(proxy)!` makes pass-through requests fail for models whose deployments leave `use_in_pass_through` off. Today the proxy forwards these calls using caller-supplied or environment fallback credentials. If you rely on pass-through for models without that flag, add it before this lands.
- **Backport request**: [#54951](https://github.com/BerriAI/litellm/issues/54951) asks for [#54416](https://github.com/BerriAI/litellm/pull/54416) to be backported to 1.111.x (see Stability).

## 3. New Model & Hardware Support
- [#54976](https://github.com/BerriAI/litellm/pull/54976) (open) adds Mistral retirement dates, successors and a source URL for nine models. It changes no prices, limits or capability flags. The data is surfaced through the deprecations endpoint.
- [#54974](https://github.com/BerriAI/litellm/pull/54974) (open) lets the Rust gateway read back the model IDs Claude Code lists natively. Configs with wildcard routes keep these IDs on the Python path.
- Cost-map gaps:
  - [#53787](https://github.com/BerriAI/litellm/issues/53787): `azure_ai/Microsoft-Decision-1.1` has only the Global Standard rate, with no US or EU Data Zone prices. Spend is understated for Data Zone deployments.
  - [#54436](https://github.com/BerriAI/litellm/issues/54436): `vertex_ai` Claude rows store "not sooner than" floors as `deprecation_date`. The daily deprecation alert is wrong for `vertex_ai/claude-sonnet-5`, which it says retires on 2026-12-24.
- [#38823](https://github.com/BerriAI/litellm/issues/38823): `vertex_ai` Gemini embeddings with list input return a single vector but bill for all inputs.
- [#54889](https://github.com/BerriAI/litellm/issues/54889): Responses Hosted Shell does not translate unified file IDs in `environment.file_ids`, so OpenAI rejects them.

## 4. Performance & Optimization
No throughput or latency numbers were reported today. Related observability and control work:
- [#54756](https://github.com/BerriAI/litellm/pull/54756) (open) adds Prometheus gauges for team member budgets: remaining, limit and reset time.
- [#53040](https://github.com/BerriAI/litellm/issues/53040) (open) requests Prometheus outcomes for routed deployment attempts. Today a fallback success returns 200 and the primary's failure is hard to see.
- [#36548](https://github.com/BerriAI/litellm/issues/36548) (open, stale): `LoggingWorker` drops its queue and worker task when the event loop changes. This affects multi-loop thread pools.
- [#23005](https://github.com/BerriAI/litellm/issues/23005) (closed, stale): UI slowness on 1.82.x.

## 5. Stability & Regressions
Ranked by severity:
1. **Proxy fails to start with a DB on 1.111.0** ([#54951](https://github.com/BerriAI/litellm/issues/54951)). prisma 0.15 has no `prisma.builder`. The fix is [#54416](https://github.com/BerriAI/litellm/pull/54416), and a backport is requested. Until then, pin prisma below 0.15.
2. **Unauthenticated spend-row growth** ([#42689](https://github.com/BerriAI/litellm/issues/42689), closed). Each distinct bad bearer wrote rows to the spend tables. The fix is [#48357](https://github.com/BerriAI/litellm/pull/48357), which omits unrecognized keys from spend records. It is closed, so confirm its merge status. A related bug is [#35789](https://github.com/BerriAI/litellm/issues/35789), where expired UI session tokens log 401s as failed LLM requests.
3. **Bedrock Converse** ([#54172](https://github.com/BerriAI/litellm/issues/54172)). The process-global `bedrock_tool_name_mappings` rewrites tool names across requests and API keys. This is a cross-tenant correctness risk. No fix PR is visible.
4. **MCP OAuth** ([#49857](https://github.com/BerriAI/litellm/issues/49857)). The `dcr_bridge` relay breaks RFC 9207 because the issuer is the gateway's but the redirect comes from the upstream AS. The fix is [#54945](https://github.com/BerriAI/litellm/pull/54945), which is open.
5. **Team default key duration** ([#54893](https://github.com/BerriAI/litellm/issues/54893)). Clearing it saves `""` and breaks member key creation. The fix is [#54970](https://github.com/BerriAI/litellm/pull/54970), which is open.
6. **A2A 1.0 agent card** ([#54448](https://github.com/BerriAI/litellm/issues/54448)). It still uses the flat 0.3 `securitySchemes`, so strict parsers reject it. The fix is [#54948](https://github.com/BerriAI/litellm/pull/54948), which is open.
7. Smaller items:
   - [#54763](https://github.com/BerriAI/litellm/issues/54763): `validate_environment` and `supports_response_schema` trigger the OAuth device login for `chatgpt/` and `github_copilot/`.
   - [#45883](https://github.com/BerriAI/litellm/issues/45883): `per_user_oauth` Copilot models in responses mode fail.
   - [#38799](https://github.com/BerriAI/litellm/issues/38799): Bedrock Converse rejects the tool `custom` field.
   - [#38718](https://github.com/BerriAI/litellm/issues/38718): `cache_control_injection_points` lands as a stray top-level field.
   - [#54683](https://github.com/BerriAI/litellm/issues/54683): proxy-only 401/429 errors log `default-message-value` and drop the caller's input.
   - [#28071](https://github.com/BerriAI/litellm/issues/28071): `token_counter` raises on `video_url` blocks.
   - [#44274](https://github.com/BerriAI/litellm/issues/44274): OTLP span events are dropped before ClickHouse storage.
   - [#52728](https://github.com/BerriAI/litellm/pull/52728): an unknown file-API provider raises an uncaught `ValueError` instead of returning a 400. This fix is open.

## 6. What This Means for Application Developers
- **Upgrades**: Hold off on 1.111.0 for DB-backed pip installs, or pin prisma below 0.15. The LTS tag is a safer base if you can't track the main line.
- **Multi-tenant Bedrock**: Be careful with tool names across keys until [#54172](https://github.com/BerriAI/litellm/issues/54172) is fixed.
- **Budgets**: Expect changes to team-member budget enforcement and observability ([#54756](https://github.com/BerriAI/litellm/pull/54756), [#54975](https://github.com/BerriAI/litellm/pull/54975)). Avoid clearing a team's default key duration in the UI for now.
- **Pass-through**: Audit `use_in_pass_through` settings before [#52541](https://github.com/BerriAI/litellm/pull/52541) lands.
- **Cost accounting**: Don't rely on Data Zone prices for Azure AI Foundry Decision-1.1 ([#53787](https://github.com/BerriAI/litellm/issues/53787)). Treat Vertex deprecation alerts as advisory ([#54436](https://github.com/BerriAI/litellm/issues/54436)).
- **Embeddings**: Don't batch list inputs to Vertex Gemini embeddings through LiteLLM. Send one input per call until [#38823](https://github.com/BerriAI/litellm/issues/38823) is resolved.
- **Agents/MCP**: MCP OAuth relay and A2A 1.0 interop fixes are in flight. Test against strict clients before depending on them.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*