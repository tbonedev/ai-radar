# AI Infrastructure Digest 2026-12-22

> Generated: 2026-12-22 14:45 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Report: 2026-12-22

**Scope:** this covers two projects, Dify (application platform) and LiteLLM (LLM gateway). No inference engine, local runtime or fine-tuning framework digest was provided, so conclusions apply to the gateway and application layers only.

## 1. Ecosystem Overview

Today's activity in both projects centers on the control plane (authorization, cost control, overhead and latency) more than on new model capability. Neither shipped a release in the last 24h. Both have open security reports concerning access boundaries: workspace roles in Dify, and credential forwarding and MCP tool scoping in LiteLLM. These are reporter claims that the digests do not verify.

## 2. Activity Comparison

| Project | Issues cited in digest* | PRs updated (24h) | PRs shown in source list | Release |
|---|---|---|---|---|
| **Dify** | 14 | 198 | 20 | None |
| **LiteLLM** | 21 | 500** | 20 | None |

\* Includes older and closed issues. Total issue counts were not reported.
\*\* A round figure that may be a collection cap, so treat it as a possible lower bound.

PR volume measures updates, not merges or delivered work. "No fix seen" covers only the 20 PRs shown for each project.

## 3. Model Support Race

**Neither project has confirmed new model, architecture, backend or quantization support today, so there is no leader to call.**

| Project | Model-related activity | Status |
|---|---|---|
| **LiteLLM** | Admin UI Auto Router recognizes Databricks Unity Gateway IDs such as `databricks/system.ai.claude-opus-5-6` ([#60557](https://github.com/BerriAI/litellm/pull/60557)) | PR closed; merge not confirmed |
| **LiteLLM** | Bedrock `count_tokens` reportedly returns 404 for Claude Fable 5.1, Fable 5.2, Opus 5.6 and Sonnet 5.6 ([#60296](https://github.com/BerriAI/litellm/issues/60296)) | Open gap |
| **Dify** | None listed | n/a |

LiteLLM's Bedrock report points to a practical risk: a model can be callable while its auxiliary features lag because cost-map metadata is incomplete.

## 4. Performance Frontier

The digests show **no work on KV cache, inference batching, quantization, distributed serving or kernels**. The effort and the complaints are elsewhere:

| Area | Evidence | State |
|---|---|---|
| **Gateway CPU** | LiteLLM per-request CPU up 46% from v1.105.1 to v1.114.1, with stubbed upstreams ([#59919](https://github.com/BerriAI/litellm/issues/59919)) | P1 report |
| **MCP latency and memory** | `tools/list` blocks 18–50 s for some clients on v1.108.0 ([#50065](https://github.com/BerriAI/litellm/issues/50065)); sessions retain deep config copies ([#60553](https://github.com/BerriAI/litellm/issues/60553)) | Reported |
| **Plugin validation overhead** | Dify throughput 26 → 3.4 req/s with the provider cache disabled and seven plugins ([#46322](https://github.com/langgenius/dify/issues/46322)) | Closed; resolution not shown |
| **Rust migration** | LiteLLM Decisions calls would default to the Rust route ([#60538](https://github.com/BerriAI/litellm/pull/60538), [#60539](https://github.com/BerriAI/litellm/pull/60539)) | Open; no benchmarks cited |
| **Log analytics** | LiteLLM Logs page reads moving to ClickHouse behind a setting ([#55514](https://github.com/BerriAI/litellm/pull/55514)) | Open |
| **Web and CI speed** | Dify route preloading, code splitting, image builds and test sharding ([#49201](https://github.com/langgenius/dify/pull/49201), [#49205](https://github.com/langgenius/dify/pull/49205)) | PRs closed |
| **Observability accuracy** | Missing histogram buckets can inflate LiteLLM's overhead P95 by up to about 4x ([#54682](https://github.com/BerriAI/litellm/issues/54682)) | Reported |

## 5. Layer Positioning

| Layer | Project | Primary concern today | Failure mode that matters |
|---|---|---|---|
| Serving engine | Not covered | n/a | n/a |
| Local runtime | Not covered | n/a | n/a |
| **Gateway** | LiteLLM | Routing, protocol translation, spend tracking, MCP brokering | Leaked credentials, wrong spend, unenforced budgets |
| **Application/orchestration platform** | Dify | Workflows, agents, RAG, plugins, console | Permission gaps, unexpected side effects, retrieval quality |
| Training/fine-tuning | Not covered | n/a | n/a |

The two are largely complementary. LiteLLM governs model and tool traffic, while Dify governs how applications and teams use it. Running both does not by itself close access-control gaps in either.

## 6. Trend Signals

**1. Authorization is a weak point as agent surfaces grow.**
Dify has reports of missing RBAC checks and read-only members triggering live LLM calls ([#49164](https://github.com/langgenius/dify/issues/49164), [#49170](https://github.com/langgenius/dify/issues/49170)). LiteLLM has a report that deleting a key's only MCP toolset widens its access ([#48167](https://github.com/BerriAI/litellm/issues/48167)).
*Watch:* test deny paths, including what happens after a permission object is deleted.

**2. Cost controls need independent verification.**
LiteLLM reports cover unenforced `max_budget`, $0.00 spend from zeroed relay usage, and unrecorded batch costs ([#26672](https://github.com/BerriAI/litellm/issues/26672), [#60554](https://github.com/BerriAI/litellm/issues/60554), [#59059](https://github.com/BerriAI/litellm/issues/59059)).
*Watch:* reconcile against provider bills and set provider-side spend limits.

**3. MCP is becoming operational infrastructure.**
LiteLLM is expanding its hosted catalog (13 → 34 entries, [#59910](https://github.com/BerriAI/litellm/pull/59910), open) while latency, session memory and auth behavior are still being reported or fixed.
*Watch:* load-test with your actual MCP clients, not only chat completions.

**4. Translation and structured-output fidelity affect agent reliability.**
Examples include dropped `tool_result.is_error` ([#44979](https://github.com/BerriAI/litellm/issues/44979)) and Dify's JSON repair producing misleading schema errors ([#49119](https://github.com/langgenius/dify/issues/49119)).
*Watch:* validate tool results and streamed JSON in your own code.

**5. Agents are starting to build applications.**
Dify's Auto DSL 2.0 ([#49145](https://github.com/langgenius/dify/pull/49145)) is an open, breaking proposal to let coding agents build and edit whole apps.
*Watch:* what it breaks and how to migrate; the digest does not say.

### Recommended actions
1. **LiteLLM with third-party `api_base`:** check now what credential goes upstream ([#42172](https://github.com/BerriAI/litellm/issues/42172)).
2. **Before upgrading LiteLLM:** benchmark CPU per request and MCP latency against your current version.
3. **Dify multi-user workspaces:** review membership, and do not treat read-only roles as a strict boundary for now.
4. **Dify Hybrid Search:** confirm your saved weights are applied ([#48141](https://github.com/langgenius/dify/issues/48141); fix [#48142](https://github.com/langgenius/dify/pull/48142) is open).

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest: 2026-12-22

## 1. Today's Highlights
Several access-control and input-handling bugs were reported against console and `dify-agent` endpoints, and no fix for them appears among the 20 PRs listed (of 198 updated). Much of the listed PR activity is web load-time and CI/image-build work. A breaking-change proposal, Auto DSL 2.0 ([#49145](https://github.com/langgenius/dify/pull/49145)), is open.

## 2. Releases & Breaking Changes
No releases in the last 24h.

- **Proposed breaking change (open):** [#49145](https://github.com/langgenius/dify/pull/49145), `feat!: Auto DSL 2.0`, would let coding agents build and edit whole Dify apps. The excerpt does not say what breaks or how to migrate.

## 3. New Model & Hardware Support
Nothing in the listed items adds models, architectures, backends or quantization formats.

## 4. Performance & Optimization
"Closed" below does not confirm that a PR was merged.

**Runtime**
- [#46322](https://github.com/langgenius/dify/issues/46322) (issue, closed): with the plugin model providers cache disabled, every run re-validated the tenant's full provider listing. The title cites **26 → 3.4 requests/s** with seven provider plugins. The excerpt does not show how it was resolved.

**Web load time**
- [#49201](https://github.com/langgenius/dify/pull/49201) (closed): starts page data with the boot requests and preloads route code on intent.
- [#49203](https://github.com/langgenius/dify/pull/49203) (closed): requests the `/apps` and `/agents` lists in route loaders.
- [#49207](https://github.com/langgenius/dify/pull/49207) (closed): splits code across the six agent detail routes and preloads the console locale bundle.

**Build and CI**
- [#49204](https://github.com/langgenius/dify/pull/49204) (closed): speeds up agent and web image builds, partly by removing a recursive `chown` that duplicated the virtualenv into another layer.
- [#49205](https://github.com/langgenius/dify/pull/49205) (closed): splits the 535–619s API controller test job into three shards.

## 5. Stability & Regressions
Ranked by apparent severity. Security items are reporter claims, not verified here.

| Severity | Item | Problem | Fix PR in listed set |
|---|---|---|---|
| High (security) | [#49164](https://github.com/langgenius/dify/issues/49164) | Missing workspace role/RBAC checks on API-Based Extensions, Workspace Customization, Website Crawl and Agent Composer endpoints | None seen |
| High (security) | [#49167](https://github.com/langgenius/dify/issues/49167) | Double-percent-encoded path bypasses the difyctl Device OAuth endpoint blocklist | None seen |
| High (security/cost) | [#49170](https://github.com/langgenius/dify/issues/49170) | `DifyBuilderAgentPingApi` lets read-only members invoke live LLM completions | None seen |
| High | [#49169](https://github.com/langgenius/dify/issues/49169) | Plugin tool file parameters trigger upload/download side effects before validation and quota reservation | None seen |
| High (Cloud) | [#49193](https://github.com/langgenius/dify/issues/49193) | RBAC invite can leave uninitialized accounts stuck with a 500 at console sign-in | None seen |
| Medium | [#48141](https://github.com/langgenius/dify/issues/48141) | Saved Hybrid Search weights not honored | [#48142](https://github.com/langgenius/dify/pull/48142) (open) |
| Medium | [#49119](https://github.com/langgenius/dify/issues/49119) | `json_repair` turns a stray quote into extra keys, causing a misleading schema error | None seen |
| Medium | [#49157](https://github.com/langgenius/dify/issues/49157) | Inconsistent handling of Agent context attachment files | None seen |
| Low | [#49159](https://github.com/langgenius/dify/issues/49159) | `SKILL.md` saved as UTF-8 with BOM is rejected | None seen |
| Low | [#48852](https://github.com/langgenius/dify/issues/48852) | Builder chat may reply in a language other than the session locale | None seen |
| Low | [#48954](https://github.com/langgenius/dify/issues/48954) | difyctl skill asks for tests that the server refuses | None seen |

**Other fixes in flight**
- [#49194](https://github.com/langgenius/dify/pull/49194) (open): detaches workflow run streams on leaving the editor, so late events no longer hit a cleared canvas.
- [#49200](https://github.com/langgenius/dify/pull/49200) (open): backports [#49095](https://github.com/langgenius/dify/pull/49095) to `lts/1.17.x`, returning bound images for summary-only retrieval hits.

## 6. What This Means for Application Developers
- **Review who has workspace access.** Until [#49164](https://github.com/langgenius/dify/issues/49164) and [#49170](https://github.com/langgenius/dify/issues/49170) are resolved, don't rely on read-only roles as a strict boundary.
- **Check retrieval quality if you tune Hybrid Search.** Your saved weights may not be applied ([#48142](https://github.com/langgenius/dify/pull/48142)).
- **Validate structured output defensively.** An "Additional properties" error may really be malformed model JSON ([#49119](https://github.com/langgenius/dify/issues/49119)).
- **Save `SKILL.md` without a BOM** to avoid the upload rejection ([#49159](https://github.com/langgenius/dify/issues/49159)).
- **Keep the provider cache enabled** if you run many model provider plugins ([#46322](https://github.com/langgenius/dify/issues/46322)).
- **Watch these proposals:**
  - Workspace-level active request limits ([#43201](https://github.com/langgenius/dify/pull/43201))
  - Hierarchical multi-select tool parameters ([#43042](https://github.com/langgenius/dify/pull/43042))
  - Variable binding for tool parameters in the new Agent node ([#49192](https://github.com/langgenius/dify/issues/49192))
  - An optional Redis/Celery monitoring compose profile ([#43603](https://github.com/langgenius/dify/issues/43603))

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest: 2026-12-22

## Today's Highlights
No releases landed in the last 24h. The most urgent open reports are security and governance problems: a client's Claude OAuth token reportedly reaching third-party `api_base` endpoints, a deleted MCP toolset widening a key's tool access, and budget limits not being enforced. MCP gateway work is heavy, and a new measurement shows proxy CPU per request up 46% between v1.105.1 and v1.114.1.

## New Model & Hardware Support
- **Bedrock token counting gap:** `/v1/messages/count_tokens` reportedly returns 404 for Claude Fable 5.1, Fable 5.2, Opus 5.6 and Sonnet 5.6 because their cost-map rows lack `token_count_model`. [#60296](https://github.com/BerriAI/litellm/issues/60296)
- **Databricks Unity Gateway:** a PR (now closed) makes Auto Router setup in the Admin UI recognize IDs such as `databricks/system.ai.claude-opus-5-6`. [#60557](https://github.com/BerriAI/litellm/pull/60557)
- **MCP catalog:** an open PR adds 21 hosted servers, taking vendor-hosted entries from 13 to 34. [#59910](https://github.com/BerriAI/litellm/pull/59910)

## Performance & Optimization
- **Proxy CPU regression (P1):** per-request CPU rose 46% from v1.105.1 to v1.114.1, measured across 8 images with the same config and load and stubbed upstreams. [#59919](https://github.com/BerriAI/litellm/issues/59919)
- **MCP `tools/list` latency (P1):** v1.108.0 blocks for 18–50 s for pre-2026 protocol clients that send `notifications/initialized`, including the Python `mcp` SDK used by Open WebUI. [#50065](https://github.com/BerriAI/litellm/issues/50065)
- **MCP session memory:** each open `/mcp` session holds deep copies of all server configs until it closes or idles out (30 min, up to 100 sessions per caller). [#60553](https://github.com/BerriAI/litellm/issues/60553)
- **Misleading overhead P95:** no latency buckets between 0.1 s and 0.5 s can inflate `histogram_quantile` by up to about 4x. [#54682](https://github.com/BerriAI/litellm/issues/54682)
- **Budget reset overhead:** resets still read and invalidate end users whose spend is 0. [#41084](https://github.com/BerriAI/litellm/issues/41084)
- **Rust migration (open PRs):** Decisions calls would run through the Rust route by default in the SDK and proxy, with `LITELLM_RUST=0` to opt out. No benchmarks are cited in the summaries. [#60538](https://github.com/BerriAI/litellm/pull/60538), [#60539](https://github.com/BerriAI/litellm/pull/60539)
- **Spend logs on ClickHouse (open):** part 3 of a stack that moves Logs page reads to ClickHouse behind a setting. [#55514](https://github.com/BerriAI/litellm/pull/55514)

## Stability & Regressions
Ranked by likely impact. The list includes older issues updated in the last 24h. "No fix seen" means none appears among the 20 PRs shown, out of 500 updated.

**Critical: security and cost control**

| Issue | Problem | Fix status |
|---|---|---|
| [#42172](https://github.com/BerriAI/litellm/issues/42172) (P1) | `anthropic/` deployments with a third-party `api_base` receive the client's Claude subscription OAuth token instead of the configured key | No fix seen |
| [#48167](https://github.com/BerriAI/litellm/issues/48167) (P1) | Deleting a key's only MCP toolset lets it call every tool on the server | No fix seen |
| [#26672](https://github.com/BerriAI/litellm/issues/26672) | Key and user `max_budget` not enforced (reported on v1.82.3) | No fix seen |

**High: spend accuracy and correctness**
- Spurious `input_tokens: 0` / `output_tokens: 0` from upstream relays overwrite valid counts, so spend is logged as $0.00. [#60554](https://github.com/BerriAI/litellm/issues/60554)
- Cost is never recorded for pass-through managed batches. [#59059](https://github.com/BerriAI/litellm/issues/59059)
- Errors after upgrading to 1.114.1: `NoneType` has no `__aiter__`, plus Vertex 429s. [#59922](https://github.com/BerriAI/litellm/issues/59922)
- `tool_result.is_error` is dropped in Anthropic → OpenAI translation. [#44979](https://github.com/BerriAI/litellm/issues/44979)
- An MCP gateway refresh grant returns 200 when the upstream credential is missing or revoked, causing an endless 401 loop. [#59504](https://github.com/BerriAI/litellm/issues/59504)

**Medium: routing and API behavior**
- A callback refusal puts a deployment that was never contacted into cooldown. [#60454](https://github.com/BerriAI/litellm/issues/60454)
- `fallback_on_unsupported_params=false` is ignored after the first failover. [#56026](https://github.com/BerriAI/litellm/issues/56026)
- Numeric multipart fields on transcription requests cause HTTP 500s. [#60446](https://github.com/BerriAI/litellm/issues/60446)
- End users from `user_header_name` are not created as customers on shared keys. [#41417](https://github.com/BerriAI/litellm/issues/41417)
- `/v1/files` pre-call hooks never see the target model. [#57106](https://github.com/BerriAI/litellm/issues/57106)

**Closed issues** (the data does not show whether each was fixed)
- Truncated OpenAI/Azure streams reported as successful: [#40260](https://github.com/BerriAI/litellm/issues/40260)
- `strict: true` dropped on Anthropic tools: [#51230](https://github.com/BerriAI/litellm/issues/51230)

**Open fix PRs**
- HTTP 413 body-size errors misreported as context-window errors: [#60588](https://github.com/BerriAI/litellm/pull/60588)
- Migration that fails at startup on PostgreSQL 10: [#60587](https://github.com/BerriAI/litellm/pull/60587)
- LangSmith ignoring constructor credentials and re-sending batches: [#60407](https://github.com/BerriAI/litellm/pull/60407)
- Guardrails mixing tool calls across streamed choices: [#46860](https://github.com/BerriAI/litellm/pull/46860)
- Rust gateway not applying scheduled price changes: [#60586](https://github.com/BerriAI/litellm/pull/60586)

## What This Means for Application Developers
- **Check credential forwarding now.** If you route `anthropic/` models to third-party endpoints and clients authenticate with Claude subscriptions, test what is actually sent upstream. The report says toggling `forward_llm_provider_auth_headers` does not help ([#42172](https://github.com/BerriAI/litellm/issues/42172)).
- **Don't rely on a single control.** Audit keys that reference deleted MCP toolsets, and reconcile spend against provider bills, especially with relays or pass-through batches.
- **Benchmark before upgrading.** Compare CPU per request and MCP latency with your current version before moving to 1.108.0 or later.
- **Handle agent-loop edge cases yourself.** On the Anthropic-to-OpenAI path, put tool failure in the result text as well as `is_error`. Validate streamed JSON before trusting a `stop` finish reason.
- **Watch MCP auth behavior.** PRs aim to return HTTP 401 instead of a 200 `isError` result when a forwarded token is rejected on `tools/call`, so clients can re-authenticate. All three are closed: [#59344](https://github.com/BerriAI/litellm/pull/59344), [#59246](https://github.com/BerriAI/litellm/pull/59246), [#60546](https://github.com/BerriAI/litellm/pull/60546). Confirm which one merged before depending on it.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*