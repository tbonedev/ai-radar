# AI Infrastructure Digest 2026-12-25

> Generated: 2026-12-25 14:29 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Report: 2026-12-25

**Coverage:** this report covers only Dify (LLM application platform) and LiteLLM (LLM gateway). No inference engine, local runtime or fine-tuning digests were supplied, so it can't describe the serving stack as a whole.

## 1. Ecosystem Overview

Today's activity in both projects centers on operating LLM systems safely, not on new models or raw speed. Both have open security issues involving trust boundaries: a [blocklist bypass in Dify](https://github.com/langgenius/dify/issues/49167) and [credential exfiltration through `api_base` in LiteLLM](https://github.com/BerriAI/litellm/issues/31467). Usage and spend accuracy is a shared weak spot, and each has reports involving upgrades or version changes. Both shipped releases.

## 2. Activity Comparison

| Project | Issues cited in digest | PRs cited in digest | Total PR activity | Releases |
|---|---|---|---|---|
| Dify | 15 (11 open, 4 closed) | 14 | 143 (20 shown to the digest) | [1.21.1](https://github.com/langgenius/dify/releases/tag/1.21.1) |
| LiteLLM | 16 (11 open, 4 closed, 1 unstated) | 8 | Not reported | [v1.115.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.1), [v1.114.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.3) |

Cited counts reflect what each digest selected, including older items updated in the last 24h. They don't measure project velocity.

## 3. Model Support Race

**There is no race in today's data:** neither project reports newly shipped models, architectures or quantization formats, so neither can be called ahead.

LiteLLM has related compatibility work:
- **Kimi K3 on Bedrock:** [#61288](https://github.com/BerriAI/litellm/pull/61288) (closed) targets a dropped `top_p` on non-Converse routes.
- **Claude thinking:** [#61670](https://github.com/BerriAI/litellm/pull/61670) (open) fixes interleaved-thinking regressions.
- **Requested:** [Vertex partner models via the Responses API](https://github.com/BerriAI/litellm/issues/51074) and [deferred, token-based billing for async video](https://github.com/BerriAI/litellm/issues/60568).

## 4. Performance Frontier

Neither digest reports work on KV cache, inference batching, quantization, distributed serving or kernels. The effort is in application and proxy overhead.

| Area | Dify | LiteLLM |
|---|---|---|
| Memory | Celery worker Redis leak fixed in 1.21.1 | [~100 MB/min per pod report](https://github.com/BerriAI/litellm/issues/48678) closed; resolving change not identified |
| Request path | [KnowledgeFS row-lock serialization](https://github.com/langgenius/dify/issues/44503) (open) | [Metadata decoding slowdown](https://github.com/BerriAI/litellm/pull/61318) (PR closed); [OAuth token fetch per Gemini image request](https://github.com/BerriAI/litellm/issues/53338) (open) |
| Routing | Not reported | [Redis latency samples overwritten](https://github.com/BerriAI/litellm/issues/61479) (closed) |
| Frontend | React Compiler cleanup; [13.77 KiB gzipped JS removed](https://github.com/langgenius/dify/pull/49547) (PR closed) | Not reported |

## 5. Layer Positioning

| Layer | Project | Role | Main risk today |
|---|---|---|---|
| Application / agent platform | Dify | Workflows, RAG, agents, MCP | Access control, upgrades, retrieval correctness |
| Gateway | LiteLLM | Provider abstraction, routing, keys, budgets | Credentials, spend accounting, protocol translation |
| Serving engine | Not covered | | |
| Local runtime | Not covered | | |
| Training / fine-tuning | Not covered | | |

## 6. Trend Signals

1. **Coding agents are becoming a build interface.** Dify 1.21.1 adds app building and testing from Claude Code or Codex, and an open PR proposes [Auto DSL 2.0](https://github.com/langgenius/dify/pull/49145). Treat agent-authored changes like code: review, version and test them.
2. **Agent access needs explicit scoping.** Dify added per-agent MCP access selection. LiteLLM's closed reports on [empty scopes](https://github.com/BerriAI/litellm/issues/50627) and [empty model lists](https://github.com/BerriAI/litellm/issues/46951) show why empty-value cases deserve deny-path tests.
3. **Metering is not yet authoritative.** Dify reports [double-counted agent usage](https://github.com/langgenius/dify/issues/49518); LiteLLM reports [dropped](https://github.com/BerriAI/litellm/issues/61012) and [unrecorded](https://github.com/BerriAI/litellm/issues/35525) spend. Reconcile against provider invoices.
4. **HTTP success can hide failure.** Examples include [empty Bedrock web search answers](https://github.com/BerriAI/litellm/issues/61584) and Dify retrieval [ignoring `top_k`](https://github.com/langgenius/dify/issues/49528). Monitor content and result counts, not only status codes.
5. **Long-running calls strain request/response transport.** Dify's MCP calls can [return 504/524 behind proxies](https://github.com/langgenius/dify/issues/43324). LiteLLM may [resend a request the provider already read](https://github.com/BerriAI/litellm/issues/55036). Design tool calls to be idempotent.

**Recommended actions**
- **LiteLLM operators:** restrict client-supplied `api_base`, enable `redact_tokens_in_spend_logs` explicitly, and check that the [log folder backport](https://github.com/BerriAI/litellm/pull/61261) is in your 1.115 target.
- **Dify operators:** back up and stage the 1.21.1 upgrade, given the [`/init` redirect report](https://github.com/langgenius/dify/issues/49546) from 1.11.4. Assess exposure to the open [blocklist bypass](https://github.com/langgenius/dify/issues/49167) and [pre-validation upload](https://github.com/langgenius/dify/issues/49169) issues.
- **Both:** a closed issue or PR doesn't confirm that a fix is in your release.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest: 2026-12-25

## 1. Today's Highlights
- [Dify 1.21.1](https://github.com/langgenius/dify/releases/tag/1.21.1) is out. It adds app building and testing from Claude Code or Codex, per-agent MCP access selection, and a fix for a Redis memory leak in long-running Celery workers.
- One operator reports that an [in-place upgrade from 1.11.4 to 1.21.1](https://github.com/langgenius/dify/issues/49546) leaves the console redirecting to `/init`, even though migration reports success.
- Much of the listed PR activity is web-frontend cleanup around React Compiler. A [dify-agent endpoint blocklist bypass](https://github.com/langgenius/dify/issues/49167) remains open.

## 2. Releases & Breaking Changes
**[v1.21.1](https://github.com/langgenius/dify/releases/tag/1.21.1)** (the release notes available here are truncated, so check the full upgrade guide)
- Build and test apps from Claude Code or Codex.
- Choose what each connected MCP agent can access.
- "Point and Talk" edits the workflow canvas from spoken or typed requests.
- Faster Studio loading and a Celery worker Redis memory leak fix.

**Pending or closed changes to watch** ("closed" does not confirm a merge)
- [#49145](https://github.com/langgenius/dify/pull/49145) (open, marked `feat!`): Auto DSL 2.0, for building and editing whole apps from any coding agent.
- [#49540](https://github.com/langgenius/dify/pull/49540) (closed): removes the `az-AZ`, `fa-IR`, `hi-IN`, `lo-LA`, `sl-SI` and `uk-UA` locales, leaving 19. [#49539](https://github.com/langgenius/dify/pull/49539) says all 25 locales stay, so confirm the final state.
- [#49558](https://github.com/langgenius/dify/pull/49558) (closed): reverts Agent Faces auto-avatar generation in favor of manual icon selection.

## 3. New Model & Hardware Support
None in today's data.

## 4. Performance & Optimization
**Frontend** (all closed; merge status unconfirmed)
- [#49547](https://github.com/langgenius/dify/pull/49547): removes the direct `@floating-ui/react` dependency, cutting gzipped JS by 13.77 KiB.
- [#49552](https://github.com/langgenius/dify/pull/49552): removes 1,886 manual memoizations across 668 files.
- [#49553](https://github.com/langgenius/dify/pull/49553): lets React Compiler compile 49 more functions. [#49554](https://github.com/langgenius/dify/pull/49554), stacked on it, removes another 43 memoization calls.
- [#49539](https://github.com/langgenius/dify/pull/49539): serves translations as static JSON and fails the build on missing strings.
- [#49560](https://github.com/langgenius/dify/pull/49560): adds CI reporting for functions React Compiler stops compiling.

**Backend and operations**
- [#44503](https://github.com/langgenius/dify/issues/44503) (open): KnowledgeFS queries in the same space serialize on a row lock.
- [#44268](https://github.com/langgenius/dify/issues/44268) (open): the encoding detection timeout still waits for the detector to finish.
- [#43603](https://github.com/langgenius/dify/issues/43603) (closed): proposed an optional Redis/Valkey `monitoring` compose profile covering keyspace and Celery queue depth.

## 5. Stability & Regressions
Ranked by my assessment of severity, and covering older issues updated in the last 24h as well as new reports. "No fix PR listed" refers only to the 20 PRs shown out of 143.

| Severity | Item | Status | Fix PR |
|---|---|---|---|
| Critical (security) | [#49167](https://github.com/langgenius/dify/issues/49167): double-percent-encoded paths bypass the difyctl Device OAuth endpoint blocklist | Open | None listed |
| High (security) | [#49170](https://github.com/langgenius/dify/issues/49170): read-only members could invoke live LLM completions | Closed | None listed |
| High (security/quota) | [#49169](https://github.com/langgenius/dify/issues/49169): plugin file parameters trigger upload/download before validation and quota reservation | Open | None listed |
| High (upgrade) | [#49546](https://github.com/langgenius/dify/issues/49546): `/init` redirect loop after 1.11.4 → 1.21.1 | Open | None listed |
| High (availability) | [#43324](https://github.com/langgenius/dify/issues/43324): MCP `tools/call` returns 504/524 behind proxies on long runs | Open | None listed |
| High (sign-in) | [#49193](https://github.com/langgenius/dify/issues/49193): RBAC invites leave accounts hitting 500 errors | Closed | None listed |
| Medium (data) | [#43062](https://github.com/langgenius/dify/issues/43062): cross-workspace DSL import silently drops `dataset_ids` | Open | None listed |
| Medium (usage accounting) | [#49518](https://github.com/langgenius/dify/issues/49518): function-calling agent double counts usage | Open | None listed |
| Medium (retrieval) | [#49528](https://github.com/langgenius/dify/issues/49528): Lindorm full-text search ignores `top_k` | Open | None listed |
| Medium (retrieval) | [#49511](https://github.com/langgenius/dify/issues/49511): OpenSearch full-text search caps at 10 chunks | Closed | None listed |
| Medium (UI) | [#49523](https://github.com/langgenius/dify/issues/49523): standalone Human Input forms wrongly require Paragraph fields | Open | None listed |
| Low to medium (SDK) | [#49536](https://github.com/langgenius/dify/issues/49536): Node.js SDK drops blank lines in some multiline SSE payloads | Open | None listed |

**Open fix PRs for other problems**
- Knowledge base upgrades: [#49286](https://github.com/langgenius/dify/pull/49286) rejects unsupported sources at preflight, and [#49359](https://github.com/langgenius/dify/pull/49359) finishes processing before restoring the disabled state.
- [#48615](https://github.com/langgenius/dify/pull/48615): reopens branched conversations on the newest message.
- [#48495](https://github.com/langgenius/dify/pull/48495): guards against non-string `transfer_method` values.
- [#49549](https://github.com/langgenius/dify/pull/49549): fixes XLSX formula handling in evaluation datasets.

## 6. What This Means for Application Developers
- **Upgrading:** test 1.21.1 on a staging copy first, especially from much older versions such as 1.11.x. Back up the database and check console and `plugin_daemon` behavior, not just migration success.
- **MCP:** for long-running apps behind Cloudflare or other proxies, plan around response timeouts ([#43324](https://github.com/langgenius/dify/issues/43324)). Also review each agent's access using the new 1.21.1 controls.
- **RAG:** if you use OpenSearch or Lindorm full-text search, check the number of chunks actually returned against `top_k`. A closed issue doesn't mean the fix is in your release.
- **Cost tracking:** reconcile token usage from the classic function-calling agent against provider billing ([#49518](https://github.com/langgenius/dify/issues/49518)).
- **Moving apps between workspaces:** after a DSL import, verify that knowledge-retrieval nodes still have their datasets attached.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest: 2026-12-25

## 1. Today's Highlights
LiteLLM shipped **v1.115.1** and **v1.114.3**. Operationally, the main concerns are an open report of [global credential leakage via `api_base` override](https://github.com/BerriAI/litellm/issues/31467) and a [docs mismatch](https://github.com/BerriAI/litellm/issues/61520): spend-log token redaction is reportedly off by default, although documented as on. Open PRs address regressions in [Claude thinking turns](https://github.com/BerriAI/litellm/pull/61670) and [tag-based routing](https://github.com/BerriAI/litellm/pull/61662).

## 2. Releases & Breaking Changes
- **[v1.115.1](https://github.com/BerriAI/litellm/releases/tag/v1.115.1):** the supplied notes are truncated to image verification instructions, so its changes can't be summarized.
- **[v1.114.3](https://github.com/BerriAI/litellm/releases/tag/v1.114.3):** according to the [release PR #61217](https://github.com/BerriAI/litellm/pull/61217):
  - Docker images move to PgBouncer 1.26.2 and a newer Wolfi base.
  - The Admin UI is back in the pip package.
  - Stored models with a provider affinity header or daily reset time can be edited and deleted again.
- **Verification:** both releases provide `cosign verify` instructions for the GHCR images.
- **Upgrade note for 1.115.x:** [#61261](https://github.com/BerriAI/litellm/pull/61261) (closed) backports team and key folders for Azure Data Lake logs. It says moving from 1.112.8/9 to 1.115 otherwise mixes all teams' logs together. Confirm the backport is in your target build.

## 3. New Model & Hardware Support
No newly supported models, backends or quantization formats appear in this data. Related requests and fixes:
- **Vertex AI partner models:** [#51074](https://github.com/BerriAI/litellm/issues/51074) (open) requests support for models served only through the publisher Responses API.
- **Async video generation:** [#60568](https://github.com/BerriAI/litellm/issues/60568) (open) requests token-based billing and deferred cost settlement, for example for Seedance.
- **Kimi K3 on Bedrock:** [#61288](https://github.com/BerriAI/litellm/pull/61288) (closed) targets `top_p` being dropped on non-Converse routes.

## 4. Performance & Optimization
- **Metadata decoding:** [#61318](https://github.com/BerriAI/litellm/pull/61318) (closed) replaces a depth check that made large metadata strings and spend-log headers several times slower to decode after #60424.
- **Memory growth:** [#48678](https://github.com/BerriAI/litellm/issues/48678) (closed) reported about 100 MB/min per pod, roughly doubled CPU and failing liveness after v1.105.1 → v1.106.4. The data doesn't show which change resolved it.
- **Vertex image auth overhead:** [#53338](https://github.com/BerriAI/litellm/issues/53338) (open) reports a new OAuth token fetch on every Gemini image request.
- **Latency-based routing:** [#61479](https://github.com/BerriAI/litellm/issues/61479) (closed) reported workers overwriting each other's Redis latency samples, which would skew routing.

## 5. Stability & Regressions
Ranked by severity. The list covers items updated in the last 24h, not only new reports. "Closed" doesn't confirm a fix was merged.

**Critical: security and auth**
- [#31467](https://github.com/BerriAI/litellm/issues/31467) (open): caller-supplied `api_base` can exfiltrate global provider credentials. No fix PR is listed.
- [#61520](https://github.com/BerriAI/litellm/issues/61520) (open): in v1.115.0, token-shaped secrets in prompts are reportedly stored in clear unless redaction is enabled.
- [#50627](https://github.com/BerriAI/litellm/issues/50627) (closed): an empty ID-JAG scope minted a full proxy credential.
- [#46951](https://github.com/BerriAI/litellm/issues/46951) (closed): keys with an empty `models` list bypassed access-group restrictions.

**High: spend accuracy and availability**
- [#61012](https://github.com/BerriAI/litellm/issues/61012) (open, p1): with `allow_requests_on_db_unavailable`, spend logs are silently dropped and readiness flaps.
- [#35525](https://github.com/BerriAI/litellm/issues/35525) (open): successful responses with no computed cost release budget reservations without recording spend.
- [#61208](https://github.com/BerriAI/litellm/issues/61208) (open): over-reservation on `/v1/systemone` and `/v1/decisions` causes false `budget_exceeded` errors.

**Medium: correctness and routing**
- [#61670](https://github.com/BerriAI/litellm/pull/61670) (open fix): interleaved Claude thinking breaks post-rollback tool follow-ups, web search streams and file search.
- [#61662](https://github.com/BerriAI/litellm/pull/61662) (open fix): hook-modified tags cause 503s or crashes in search and memory embeddings.
- [#60617](https://github.com/BerriAI/litellm/pull/60617) (open fix): list-shaped content from OpenAI-compatible Mistral causes 500s on non-streaming calls.
- [#61584](https://github.com/BerriAI/litellm/issues/61584) (open, new today): Bedrock web search returns an empty "successful" answer at `max_agentic_loops`.
- [#55036](https://github.com/BerriAI/litellm/issues/55036) (open): after a dropped connection, a request the provider already read is resent and then sent to fallback.
- [#46543](https://github.com/BerriAI/litellm/issues/46543) (open): `ollama_chat` streaming replaces tool call IDs.

## 6. What This Means for Application Developers
- **Secure the proxy:** restrict client-supplied `api_base`, and explicitly enable `redact_tokens_in_spend_logs` if you rely on redaction.
- **Don't treat HTTP 200 as success:** check for empty content. Some providers also report quota exhaustion in `stop_reason`, which the router may not count as a failure ([#38535](https://github.com/BerriAI/litellm/issues/38535)).
- **Plan for duplicate execution:** retries after lost connections can repeat billable or side-effecting requests.
- **Reconcile spend independently:** compare LiteLLM totals with provider invoices, especially if you allow requests during database outages.
- **Test before upgrading:** cover thinking plus tool-use turns and rollback, tag routing, and streaming fallbacks ([#61297](https://github.com/BerriAI/litellm/pull/61297)).

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*