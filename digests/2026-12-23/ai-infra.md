# AI Infrastructure Digest 2026-12-23

> Generated: 2026-12-23 14:37 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Report: 2026-12-23

**Scope:** This covers Dify (LLM application platform) and LiteLLM (LLM gateway) only. No inference engine, local runtime or fine-tuning project was provided, so this is not a view of the whole ecosystem.

## 1. Ecosystem Overview

Today's activity in both projects leans toward correctness, security and operability rather than new models or speed. MCP integration is a shared source of defects, from argument typing and hangs in Dify to session memory and tool-execution behavior in LiteLLM. Both also report access or isolation problems that matter in multi-user deployments. LiteLLM shipped three releases; Dify shipped none, and its PR sample is mostly test consolidation.

## 2. Activity Comparison

| Metric | Dify | LiteLLM |
|---|---|---|
| Total issues updated | Not provided | Not provided |
| Issues cited in digest | 17 | 18 |
| Total PRs updated | 185 (20 sampled) | Not provided |
| PRs cited in digest | 6 | 9 |
| Releases (24h) | None | `v1.116.0-rc.1`, `v1.115.0`, `v1.108.34` (LTS) |
| Leading risk | Read-only members can invoke live completions ([#49170](https://github.com/langgenius/dify/issues/49170)) | +46% proxy CPU per request ([#59919](https://github.com/BerriAI/litellm/issues/59919)); secret exposure ([PR #60832](https://github.com/BerriAI/litellm/pull/60832)) |

Cited counts reflect what each digest selected and include older items. They do not measure project velocity.

## 3. Model Support Race

**The data confirms no newly shipped model or architecture support in either project.** LiteLLM's release excerpts are truncated, so its releases may contain changes not visible here.

| Area | LiteLLM status | Dify |
|---|---|---|
| SageMaker JumpStart embeddings | Open ([PR #60290](https://github.com/BerriAI/litellm/pull/60290)) | No activity shown |
| Bedrock sampling-parameter metadata | Open, not yet consumed ([PR #60815](https://github.com/BerriAI/litellm/pull/60815)) | No activity shown |
| Bedrock token counting for Claude Fable 5.1/5.2, Opus 5.6, Sonnet 5.6 | Returns 404 ([#60296](https://github.com/BerriAI/litellm/issues/60296)) | No activity shown |
| Bedrock `service_tier="ultrafast"` for supported OpenAI models | Dropped or rejected ([#60746](https://github.com/BerriAI/litellm/issues/60746)) | No activity shown |
| Batch image generation and edits | Requested ([#60583](https://github.com/BerriAI/litellm/issues/60583)) | No activity shown |

LiteLLM shows more provider-facing activity, as expected for a gateway. That does not establish a lead in shipped support.

## 4. Performance Frontier

Neither digest shows work on **KV cache, inference batching, quantization, distributed serving or kernels**. The performance items concern overhead around the model call:

| Theme | Item | State |
|---|---|---|
| Gateway CPU | +46% per request, v1.105.1 to v1.114.1, stubbed upstreams ([#59919](https://github.com/BerriAI/litellm/issues/59919)) | LiteLLM, open, p1 |
| MCP memory | Server configs deep-copied per open session ([#60553](https://github.com/BerriAI/litellm/issues/60553)) | LiteLLM, open |
| MCP latency | 18–50 s `tools/list` blocking ([#50065](https://github.com/BerriAI/litellm/issues/50065)) | LiteLLM, closed |
| Graceful drain | One call drains only one gunicorn worker ([#52775](https://github.com/BerriAI/litellm/issues/52775)) | LiteLLM, requested |
| UI navigation | Removes a wait of up to 1 s ([PR #49336](https://github.com/langgenius/dify/pull/49336)) | Dify, closed, merge status unknown |
| Database reads | Workflow log views scan all of an app's rows ([#46283](https://github.com/langgenius/dify/issues/46283)) | Dify, no fix in sample |

## 5. Layer Positioning

| Layer | Project here | Primary concerns today |
|---|---|---|
| Application and orchestration platform | Dify | MCP tool schemas, RBAC, RAG quality, database migrations |
| Gateway | LiteLLM | Provider translation, spend and rate limits, tenant isolation, routing fallback, proxy overhead |
| Serving engine | Not covered | No data |
| Local runtime | Not covered | No data |
| Training and fine-tuning | Not covered | No data |

The two can be complementary, with Dify building applications and LiteLLM brokering model access. In such a stack, check permissions, timeouts and tool schemas at both layers. The digests do not report on the two running together.

## 6. Trend Signals

These are signals from one day and two projects, not established industry trends.

1. **MCP reliability needs explicit testing.** Dify reports stringified nested arguments ([#49329](https://github.com/langgenius/dify/issues/49329)) and indefinite hangs ([#49338](https://github.com/langgenius/dify/issues/49338)). LiteLLM reports MCP auto-execute taking over client-side tools ([#37031](https://github.com/BerriAI/litellm/issues/37031)).
   - **Action:** Test nested and nullable schemas and mixed tool sets, and enforce timeouts.
2. **Access control affects both cost and secrets.** Dify has a path to unauthorized model spend. LiteLLM has unmasked AWS credentials and a cross-request tool-name cache ([#54172](https://github.com/BerriAI/litellm/issues/54172)).
   - **Action:** Audit read-only roles and rotate any exposed credentials.
3. **Gateway accounting needs independent reconciliation.** LiteLLM reports $0 spend logs, Azure Flex billed at double the rate in logs, and false 429s across replicas.
   - **Action:** Compare spend logs with provider invoices and load-test limits with the production replica count.
4. **Protocol translation remains fragile.** Open items cover interleaved-thinking signatures, silently dropped `tools` and ignored service tiers.
   - **Action:** Run contract tests against each provider and model you use.
5. **Upgrades need gates.**
   - **LiteLLM:** Benchmark CPU per request before upgrading.
   - **Dify:** On MySQL 5.7 or OceanBase, test the 1.21.0 migration on a copy first ([#49216](https://github.com/langgenius/dify/issues/49216)). After plugin auto-upgrades, smoke-test model calls ([#49254](https://github.com/langgenius/dify/issues/49254)).

**Watch next:** resolution of [#59919](https://github.com/BerriAI/litellm/issues/59919) and [#49170](https://github.com/langgenius/dify/issues/49170), and whether [PR #60832](https://github.com/BerriAI/litellm/pull/60832), [PR #49343](https://github.com/langgenius/dify/pull/49343) or [PR #49347](https://github.com/langgenius/dify/pull/49347) merge.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest: 2026-12-23

## Today's Highlights
MCP interoperability is the main technical theme. Pydantic-model tool arguments are being flattened to strings ([#49329](https://github.com/langgenius/dify/issues/49329), with two open fix PRs), and a separate report says StreamableHTTP requests can hang indefinitely ([#49338](https://github.com/langgenius/dify/issues/49338)). Operators should also check a reported permission gap that lets read-only members run live LLM calls ([#49170](https://github.com/langgenius/dify/issues/49170)) and a 1.21.0 migration failure on MySQL 5.7/OceanBase ([#49216](https://github.com/langgenius/dify/issues/49216)). No releases shipped in the last 24h.

## New Model & Hardware Support
The sampled data shows no new models, backends or quantization formats.

## Performance & Optimization
- **Studio and Agents page load:** [PR #49336](https://github.com/langgenius/dify/pull/49336) (closed; merge status not shown) stops in-app navigation to `/apps` and `/agents` waiting up to 1s for list data. Full page loads still hold the startup screen for up to 3s.
- **Workflow Logs query cost:** [#46283](https://github.com/langgenius/dify/issues/46283) reports that each page view reads every log row for the app, because no `workflow_app_logs` index includes `created_at`. No fix PR appears in the sample.

**Engineering health**
- 15 of the 20 sampled PRs are test-only consolidations under `api/` by hyoban. Several replace mock-heavy tests with stricter checks, for example [#49341](https://github.com/langgenius/dify/pull/49341) (plugin installer/runtime, 3,311 → 2,097 lines).
- [PR #49351](https://github.com/langgenius/dify/pull/49351) raises the E2E Sandbox worker deadline from 15s to 45s, part of the merge-queue flakiness tracker [#47434](https://github.com/langgenius/dify/issues/47434).

## Stability & Regressions
Ranked by likely impact, based on issue titles and summaries. This includes older issues updated today.

| Severity | Issue | Impact | Fix PR in sample |
|---|---|---|---|
| Critical (security) | [#49170](https://github.com/langgenius/dify/issues/49170) | `DifyBuilderAgentPingApi` lacks edit-permission and RBAC checks, so read-only members can invoke live completions | None |
| High (upgrade blocker) | [#49216](https://github.com/langgenius/dify/issues/49216) | 1.21.0 migration fails on OceanBase/MySQL 5.7 (JSON column default) | None |
| High | [#49254](https://github.com/langgenius/dify/issues/49254) | Provider plugin auto-upgrade can re-cache the old version and break model calls | None |
| High | [#49338](https://github.com/langgenius/dify/issues/49338) | MCP requests hang if the SSE stream closes before a JSON-RPC reply | None |
| High | [#49329](https://github.com/langgenius/dify/issues/49329) | MCP `$ref`/`$defs` arguments become plain strings | [#49343](https://github.com/langgenius/dify/pull/49343), [#49347](https://github.com/langgenius/dify/pull/49347) (both open) |
| High | [#49193](https://github.com/langgenius/dify/issues/49193) | RBAC invites leave uninitialized accounts with a 500 on console sign-in | None |
| Medium | [#48649](https://github.com/langgenius/dify/issues/48649) | MCP null-first `anyOf`/`oneOf` parameters are stringified | None |
| Medium | [#49265](https://github.com/langgenius/dify/issues/49265) | Zero-norm vectors yield NaN in weighted rerank and bypass `score_threshold` | None |
| Medium | [#48839](https://github.com/langgenius/dify/issues/48839) | Economy index finds no keywords in Arabic, Russian, Greek or accented Latin text | None |
| Medium | [#44900](https://github.com/langgenius/dify/issues/44900) | Required File parameter not enforced on multipart webhooks (reported on 1.18.0) | None |
| Medium | [#49244](https://github.com/langgenius/dify/issues/49244) | Human Input v2 parses `{{#.*#}}` inside interpolated variable values | None |
| Medium | [#49214](https://github.com/langgenius/dify/issues/49214), [#49213](https://github.com/langgenius/dify/issues/49213) | XLSX evaluation uses formula text instead of results; unreadable files return 500 | None |

Also open: white-label deployments briefly show Dify branding in the browser tab ([PR #49345](https://github.com/langgenius/dify/pull/49345)), and the Arabic console locale has translation and RTL problems ([#49289](https://github.com/langgenius/dify/issues/49289)).

## What This Means for Application Developers
- **MCP tools:** If you use FastMCP or the MCP Python SDK, check the registered parameter types for nested models and nullable unions. Until a fix lands, flat, primitive arguments are a likely workaround. Put your own timeouts on the MCP server side too.
- **Upgrades:** On MySQL 5.7 or OceanBase, hold off on 1.21.0 or test the migration on a copy first. After provider plugin auto-upgrades, run a smoke test on model calls.
- **Access control:** Until [#49170](https://github.com/langgenius/dify/issues/49170) is resolved, don't assume read-only members cannot incur model spend.
- **RAG:** Test retrieval on non-English corpora before using the economy index, and don't rely on `score_threshold` alone if zero vectors are possible.
- **Debugging quotas:** Service API quota and rate-limit errors are reportedly harder to diagnose than console errors ([#47873](https://github.com/langgenius/dify/issues/47873)), so log full response details in your client.

*Coverage: 20 of 185 updated PRs were provided, and comment counts were unavailable, so this may not reflect the most-discussed PRs.*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest: 2026-12-23

## 1. Today's Highlights
Three releases landed: `v1.116.0-rc.1`, `v1.115.0` and the LTS patch `v1.108.34`. The main operational concern is a reported **46% rise in proxy CPU per request** between v1.105.1 and v1.114.1 ([#59919](https://github.com/BerriAI/litellm/issues/59919)). Open fixes and reports also cover secret exposure, cross-team limit checks and tool-name rewriting across requests.

## 2. Releases & Breaking Changes
| Release | Channel |
|---|---|
| [v1.116.0-rc.1](https://github.com/BerriAI/litellm/releases/tag/v1.116.0-rc.1) | Release candidate |
| [v1.115.0](https://github.com/BerriAI/litellm/releases/tag/v1.115.0) | Release |
| [v1.108.34](https://github.com/BerriAI/litellm/releases/tag/v1.108.34) | LTS, with the `lts` image tag tracking the latest LTS release |

- The available release-note excerpts are truncated and mostly cover `cosign` image verification, so breaking changes can't be ruled out.
- **Packaging:** PyPI wheels for 1.114.0 were reported to ship without the Admin UI, making `/ui` return 404. The issue is closed ([#59341](https://github.com/BerriAI/litellm/issues/59341)), but the data doesn't name the fixed version.

## 3. New Model & Hardware Support
No new hardware backends or quantization formats appear in this data. These provider and model changes are all open:

- **SageMaker JumpStart embeddings:** an opt-in `sagemaker/jumpstart/` route for sentence-similarity endpoints ([PR #60290](https://github.com/BerriAI/litellm/pull/60290)).
- **Bedrock sampling parameters:** a cost-map field type for models that reject `temperature`/`top_p` on Converse. Nothing reads it yet ([PR #60815](https://github.com/BerriAI/litellm/pull/60815)).
- **Bedrock token counting:** `count_tokens` returns 404 for Claude Fable 5.1/5.2, Opus 5.6 and Sonnet 5.6 ([#60296](https://github.com/BerriAI/litellm/issues/60296)).
- **Bedrock `service_tier="ultrafast"`:** dropped or rejected for supported OpenAI models ([#60746](https://github.com/BerriAI/litellm/issues/60746)).
- **Batch images:** a request to support image generation and edits in LiteLLM-executed batches ([#60583](https://github.com/BerriAI/litellm/issues/60583)).

## 4. Performance & Optimization
- **CPU regression:** +46% per request from v1.105.1 to v1.114.1, measured across 8 images with stubbed upstreams ([#59919](https://github.com/BerriAI/litellm/issues/59919), open, p1).
- **MCP memory:** each open `/mcp` session holds deep copies of all server configs until it closes or idles out after 30 minutes ([#60553](https://github.com/BerriAI/litellm/issues/60553), open).
- **MCP latency:** `tools/list` blocking for 18–50 s on v1.108.0 is now closed ([#50065](https://github.com/BerriAI/litellm/issues/50065)).
- **Graceful drain:** a request to broadcast `/health/drain` to all gunicorn workers, since one call currently drains only one ([#52775](https://github.com/BerriAI/litellm/issues/52775)).

## 5. Stability & Regressions
Ranked by my assessment of severity. Several items are older reports that were updated recently. "No fix PR shown" refers only to the PRs in this data.

**Security and isolation**
1. Team secret-manager AWS credentials returned unmasked to members, team keys and org readers. Fix open: [PR #60832](https://github.com/BerriAI/litellm/pull/60832).
2. A process-global Bedrock Converse cache rewrites tool names across requests and API keys ([#54172](https://github.com/BerriAI/litellm/issues/54172)). No fix PR shown.
3. Model limits checked against other teams' same-named deployments. Fix open: [PR #60996](https://github.com/BerriAI/litellm/pull/60996).
4. `set_verbose=True` prints API keys and raw control characters to stdout ([#34705](https://github.com/BerriAI/litellm/issues/34705)). No fix PR shown.
5. Prompts echoed in provider errors reach logging integrations despite message logging being off. Fix open: [PR #59902](https://github.com/BerriAI/litellm/pull/59902).

**Broken requests**
- Tools dropped by default for JSON-defined OpenAI-like providers whose model isn't in the catalog ([#48145](https://github.com/BerriAI/litellm/issues/48145), p1).
- MCP auto-execute takes over client-side `tool_use`, breaking non-MCP tools in agents such as Claude Code ([#37031](https://github.com/BerriAI/litellm/issues/37031)).
- The content filter keeps blocking later requests after one jailbreak detection ([#47248](https://github.com/BerriAI/litellm/issues/47248), p1).
- `mistral-medium-3-5` raises `TypeError` after longer tool results ([#46209](https://github.com/BerriAI/litellm/issues/46209)).
- Claude interleaved thinking causes invalid-signature 400s on tool follow-ups. Fix open: [PR #60994](https://github.com/BerriAI/litellm/pull/60994). A related fix covers LiteLLM-rewritten histories: [PR #60807](https://github.com/BerriAI/litellm/pull/60807).

**Spend and rate limits**
- False 429s from `max_parallel_requests` with two replicas sharing Redis ([#60721](https://github.com/BerriAI/litellm/issues/60721)).
- Spurious zero token fields overwrite valid usage, logging $0 spend ([#60554](https://github.com/BerriAI/litellm/issues/60554)).
- Azure Flex requests billed in logs at Standard rates, double the published Flex input and output price ([#60742](https://github.com/BerriAI/litellm/issues/60742)).

**Routing resilience (fixes open)**
- Fallback state lost when a stream fails before any text ([PR #60426](https://github.com/BerriAI/litellm/pull/60426)).
- Error-rate cooldown can remove the last working deployment ([PR #60993](https://github.com/BerriAI/litellm/pull/60993)).

## 6. What This Means for Application Developers
- **Before upgrading:** load-test CPU per request against your current version, especially if you sized on v1.105.x.
- **Agent builders:** avoid combining `require_approval: "never"` MCP tools with client-side tools in one request until [#37031](https://github.com/BerriAI/litellm/issues/37031) is resolved. For custom OpenAI-like providers, confirm that `tools` actually reach the upstream.
- **Multi-tenant operators:** review who can read team and organization endpoints, and consider rotating exposed secret-manager credentials. Keep `set_verbose` off in production.
- **Cost tracking:** reconcile spend logs with provider invoices, particularly for Azure Flex and relay-backed providers.
- **LTS users:** [#55067](https://github.com/BerriAI/litellm/issues/55067), placeholder text injected into tool-call-only turns on 1.108, is closed. Verify the behavior on v1.108.34, since the release excerpt doesn't confirm the backport.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*