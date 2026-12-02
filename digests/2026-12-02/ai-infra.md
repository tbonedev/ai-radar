# AI Infrastructure Digest 2026-12-02

> Generated: 2026-12-02 03:53 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Report — 2026-12-02

Only two projects reported today: Dify (application platform) and LiteLLM (gateway). No inference engines, local runtimes, or fine-tuning frameworks were in the data. Sections 3–5 cover only what the data supports, and I flag the gaps.

## 1. Ecosystem Overview

The activity is concentrated above the inference layer. Dify's work centers on the Agent v2 node and Graphon 0.9.0 follow-ups. LiteLLM is moving rate limiting into a Rust router-core and is handling provider-level model mapping. Both projects have data-integrity or security problems open today. These include a reported API key theft on LiteLLM ([#55188](https://github.com/BerriAI/litellm/issues/55188)) and cleanup jobs that delete live data in Dify ([#47568](https://github.com/langgenius/dify/issues/47568)). The pattern is that application and gateway layers are growing in features faster than their safety checks.

## 2. Activity Comparison

The digests don't give total issue or PR counts. The table below uses the distinct items each digest cites, so it understates real volume and is only a rough comparison.

| Project | Layer | Issues cited | PRs cited | Release status |
|---|---|---|---|---|
| Dify | App/agent platform | ~28 | ~9 | None in 24h |
| LiteLLM | Gateway | ~22 | ~16 | v1.112.0 (mainline) and v1.108.22 (LTS); changelog truncated |

LiteLLM shipped two releases and carries a larger PR pipeline. Dify shipped nothing, and its bug reports cluster around new features (Agent v2) and cleanup jobs.

## 3. Model Support Race

There is no data from inference engines, so I can't say who leads on new architectures. Among the two:

- **LiteLLM is the only one with model-support work.**
  - Morse as an OpenAI-compatible provider ([#53009](https://github.com/BerriAI/litellm/pull/53009), open).
  - Web-search capability flags for 20 Perplexity agent models ([#55656](https://github.com/BerriAI/litellm/pull/55656), open).
  - `disabled` thinking for Claude 5 models and between-tools thinking for Sonnet 5.5 ([#50562](https://github.com/BerriAI/litellm/pull/50562)).
  - Backport of the `reasoning_effort: none` mapping to the LTS branch ([#55658](https://github.com/BerriAI/litellm/pull/55658)).
- **Dify has no model or hardware support news.** Its closest item is email localization in 25 locales.

Most of LiteLLM's items are open PRs, not shipped features.

## 4. Performance Frontier

None of the cited PRs include benchmark numbers. Kernel, KV-cache, quantization, and batching work isn't visible in today's data. The optimization work is at the orchestration level:

- **Gateway rate limiting (LiteLLM):** reservation and settlement of itpm/otpm in Rust router-core ([#55473](https://github.com/BerriAI/litellm/pull/55473), [#55474](https://github.com/BerriAI/litellm/pull/55474), [#55462](https://github.com/BerriAI/litellm/pull/55462)). A caveat remains: streams the client abandons hold their token reservation until the minute ends.
- **Native `/v1/messages` serving** under `encrypted_content_affinity` ([#55139](https://github.com/BerriAI/litellm/pull/55139)).
- **Moderation latency (Dify):** parallel moderation batches under a shared deadline ([#47591](https://github.com/langgenius/dify/pull/47591)).
- **Frontend and bundle size (Dify):** two web PRs ([#47588](https://github.com/langgenius/dify/pull/47588), [#47589](https://github.com/langgenius/dify/pull/47589)) were closed the same day.
- **Collaborative editing (Dify):** Loro CRDT-based merging ([#47184](https://github.com/langgenius/dify/pull/47184)).

## 5. Layer Positioning

Only two of the four layers are represented today.

| Layer | Representative | Today's focus |
|---|---|---|
| Application / agent platform | Dify | Agent v2, HITL RBAC, workflow collaboration, data cleanup safety |
| Gateway / proxy | LiteLLM | Provider mapping, rate limiting, guardrails, cost tracking |
| Serving engine, local runtime, fine-tuning | Not in today's data | — |

The two projects overlap on tool and MCP integration and on streaming. Both have open streaming bugs: LiteLLM's native Messages stream can end without `message_stop` ([#54595](https://github.com/BerriAI/litellm/issues/54595)), and Dify has a nameless tool-call stream crash ([#47572](https://github.com/langgenius/dify/issues/47572)).

## 6. Trend Signals

1. **Agent runtimes need work on secrets and state.** Dify's Agent v2 has unredacted inline secrets ([#47386](https://github.com/langgenius/dify/issues/47386), closed) and variable-passing bugs. LiteLLM's MCP `require_approval: "never"` breaks clients that send their own tools ([#37031](https://github.com/BerriAI/litellm/issues/37031)).
2. **Reasoning controls are becoming a gateway concern.** LiteLLM is working through how to map `reasoning_effort: none` and `disabled` thinking across providers.
3. **Rate limiting is moving out of Python.** The Rust router-core migration is the main performance signal at the gateway layer.
4. **Cost and guardrail accuracy are open problems.** Provider-reported `usage.cost` is trusted as USD, giving up to 1,000,000× overbilling ([#48398](https://github.com/BerriAI/litellm/issues/48398)). A default-on `llm_as_a_judge` guardrail recurses until OOM ([#55581](https://github.com/BerriAI/litellm/issues/55581)).
5. **Cleanup and retention jobs are risky.** Dify has three open cases of deleting data that is still referenced.

**What developers should do:**
- Rotate provider keys, and don't rely on env-only keys.
- Avoid `default_on` `llm_as_a_judge` and Agent v2 in production chatflows for now.
- Back up conversation variables and uploads before upgrades or scheduled purges.
- Don't use provider-reported cost for budgets.
- Pin LiteLLM `lts` for production, and read the v1.112.0 changelog directly.
- Set socket and keepalive timeouts on Redis broker connections. A dead connection stalled Dify's Celery enqueues for about 16 minutes ([#47507](https://github.com/langgenius/dify/issues/47507)).

**Coverage note:** For a view of the ecosystem as a whole, the next run needs digests from vLLM, SGLang, llama.cpp, Ollama, and Unsloth.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest — 2026-12-02

Dify is an application platform, not an inference engine. Sections 3 and 4 have little to report, and I say so below instead of padding them.

## 1. Today's Highlights

There was no release in the last 24h. The active work is the Graphon 0.9.0 upgrade follow-ups ([#47571](https://github.com/langgenius/dify/issues/47571)) and the new Agent v2 node. Most of the new bugs filed today come from this area, plus data-integrity problems in cleanup jobs and CSV imports. On the web side, hyoban landed several chat-UX and performance PRs, and some were closed the same day.

## 2. Releases & Breaking Changes

No releases today. Two things worth noting:
- A user reports console errors after upgrading to 1.20.0: `Unchecked runtime.lastError: Could not establish connection` ([#47543](https://github.com/langgenius/dify/issues/47543)). This looks like a browser-extension-style message, and it may be harmless noise.
- The Dify Cloud plan changes on **December 14**. [#47581](https://github.com/langgenius/dify/pull/47581) adds a notice to the pricing modal. The related pricing refresh draft is [#47068](https://github.com/langgenius/dify/pull/47068).

## 3. New Model & Hardware Support

Nothing today. Related platform work:
- Built-in emails are now localized across 25 interface locales ([PR #47462](https://github.com/langgenius/dify/pull/47462), [issue #47468](https://github.com/langgenius/dify/issues/47468)). Both are closed.
- RBAC for the new HITL (human-in-the-loop) feature is in review ([#47511](https://github.com/langgenius/dify/pull/47511)).

## 4. Performance & Optimization

None of these PRs include benchmark numbers.
- **Hosted moderation:** [#47591](https://github.com/langgenius/dify/pull/47591) runs moderation batches in parallel under a shared deadline. It is serial by default, and each batch counts against the Redis RPM limit shared by API and worker processes. The aim is to cut the wait before generation starts on large uncached inputs.
- **Chat streaming:** [#47588](https://github.com/langgenius/dify/pull/47588) splits the chat streaming context to avoid re-rendering all historical messages. It was **closed** today.
- **Monaco bundle size:** [#47589](https://github.com/langgenius/dify/pull/47589) lazy-loads Monaco to keep it out of public Chatbot and WebApp bundles. It was **closed** today.
- **RAG overview polling:** [#47057](https://github.com/langgenius/dify/pull/47057) stops polling once snapshots catch up (fixes #46699).
- **Collaborative workflow editing:** [#47184](https://github.com/langgenius/dify/pull/47184) merges edits per field using Loro CRDT containers and gates rooms by graph schema.

## 5. Stability & Regressions

The items are ranked by severity.

**Data loss and integrity**
1. **Log cleanup deletes active Chatflow conversations.** It also deletes their conversation variables ([#47568](https://github.com/langgenius/dify/issues/47568)). No fix PR yet.
2. **KnowledgeFS upgrade cleanup removes uploads that chat attachments still reference** ([#47553](https://github.com/langgenius/dify/issues/47553)). No fix PR yet.
3. **Orphan cleanup drops offloaded node outputs.** Restored workflow runs lose them ([#47550](https://github.com/langgenius/dify/issues/47550)). No fix PR yet.
4. **CSV imports are silently corrupted.**
   - Rows shift into the wrong columns when the first record is wider than the header ([#47560](https://github.com/langgenius/dify/issues/47560)).
   - Rows after an unclosed quote are swallowed in evaluation import ([#47564](https://github.com/langgenius/dify/issues/47564)).

**Security and secrets**
5. **Agent v2 inline secrets are not redacted** from the node's `agent_backend_request` input ([#47386](https://github.com/langgenius/dify/issues/47386)). This one is closed.
6. **Secret resets can restore masked log values** ([#47573](https://github.com/langgenius/dify/issues/47573)).

**Agent and workflow runtime**
7. **Nameless tool-call stream crashes** ([#47572](https://github.com/langgenius/dify/issues/47572)). The issue proposes adopting an upstream fix.
8. **Agent custom output disappears inside Loop and Iteration replies** ([#47578](https://github.com/langgenius/dify/issues/47578)). A fix is open in [PR #47579](https://github.com/langgenius/dify/pull/47579). It is tracked under [#47571](https://github.com/langgenius/dify/issues/47571), which also lists a Loop/Iteration pause-and-resume problem.
9. **The new Agent cannot pass variables in a chatflow** ([#47530](https://github.com/langgenius/dify/issues/47530)).
10. **Tool node fails with "value must be a list"** when an optional input is in variable mode with no variable selected ([#47526](https://github.com/langgenius/dify/issues/47526)).

**Infrastructure and integrations**
11. **Celery enqueue hangs for about 16 minutes** after the Redis broker connection is dropped without being closed ([#47507](https://github.com/langgenius/dify/issues/47507)).
12. **MCP "Forward user identity" fails** with `issue_mcp_token failed (status=400)` ([#47577](https://github.com/langgenius/dify/issues/47577)).
13. **Plugin endpoint list is capped at 100 entries** with no pagination ([#47512](https://github.com/langgenius/dify/issues/47512)).
14. **Custom tool import fails for valid Swagger 2.0 schemas** with `KeyError: 'servers'` ([#47527](https://github.com/langgenius/dify/issues/47527)).
15. **Standalone Knowledge Retrieval tests ignore variables** used in manual metadata filters ([#47562](https://github.com/langgenius/dify/issues/47562)).

**Fixed or closed today**
- The Markdown extractor stripped `#` from heading text, so "# C# SDK" became "C SDK" ([#47510](https://github.com/langgenius/dify/issues/47510)).
- The Agent SDK left synchronous SSE responses open ([#46836](https://github.com/langgenius/dify/issues/46836)).
- Three `difyctl` bugs: it reported a finished workflow as suspended ([#47190](https://github.com/langgenius/dify/issues/47190)), it split multi-line SSE events across stdout lines ([#47481](https://github.com/langgenius/dify/issues/47481)), and it lost escaped and empty property names in validation errors ([#47389](https://github.com/langgenius/dify/issues/47389)).
- A Celery registration bug where dataset tasks dispatched through lazy imports were not registered in the worker ([PR #47585](https://github.com/langgenius/dify/pull/47585)). It was closed today, and I can't tell from the data whether it merged.

**CI health:** [#47434](https://github.com/langgenius/dify/issues/47434) tracks flaky tests that remove PRs from the merge queue.

## 6. What This Means for Application Developers

- **Hold off on Agent v2 in production chatflows.** Variable passing, Loop/Iteration output and tool-call streaming all have open bugs. If you use Agent v2 with the shell enabled, avoid putting secrets in the inline env until the redaction fix is confirmed in your build.
- **Check your cleanup and retention settings.** Workflow log cleanup, KnowledgeFS upgrade cleanup and orphan cleanup can each remove data that is still in use. Back up conversation variables and uploads before upgrades or scheduled purges.
- **Validate CSV imports** for knowledge bases and evaluation sets. Bad input can be dropped or shifted without any error.
- **Plan for broker failures.** A dead Redis connection can stall Celery enqueues for about 16 minutes. Set socket and keepalive timeouts on the broker connection, and add health checks.
- **Check plugin endpoint counts.** If you have more than 100, the UI will not show the rest.
- **If you build on `difyctl` or the Agent SDK,** pull the latest versions. Several SSE and validation bugs were closed today.
- **Cloud users:** the plan change takes effect on December 14. Review the announcement linked from the pricing modal ([#47581](https://github.com/langgenius/dify/pull/47581)).

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-02

## 1. Today's Highlights

Two releases landed: **v1.112.0** (mainline) and **v1.108.22** (LTS patch). Release notes in the data are truncated, so feature detail is thin. The most serious item today is a security report: [#55188](https://github.com/BerriAI/litellm/issues/55188) alleges an Anthropic API key was stolen from the environment of a LiteLLM Proxy 1.94.0 container. It is closed and still under investigation. Separately, [#55581](https://github.com/BerriAI/litellm/issues/55581) reports a default-on `llm_as_a_judge` guardrail that recurses until the proxy is OOM-killed.

## 2. Releases & Breaking Changes

- **v1.112.0**: The excerpt shows only the cosign verification instructions (`ghcr.io/berriai/litellm:v1.112.0`). The changelog was cut off, so I can't list its contents.
- **v1.108.22 (LTS)**: The `lts` image tag (`ghcr.io/berriai/litellm:lts`) tracks the newest LTS patch. Backports are in flight. [PR #55658](https://github.com/BerriAI/litellm/pull/55658) takes the Anthropic `reasoning_effort: none` mapping to `lts/1.108.x`, together with its prerequisite [#50541](https://github.com/BerriAI/litellm/pull/50541).
- **Behavior changes in open PRs, worth watching:**
  - [#54927](https://github.com/BerriAI/litellm/pull/54927) relabels `litellm_deployment_cooled_down` with the resolved model name. The PR rates this "Severe" for alerts that match on the group name.
  - [#55489](https://github.com/BerriAI/litellm/pull/55489) deprecates `ModelRateLimitingCheck`. The supported route becomes `enforce_model_rate_limits` in `router_settings.optional_pre_call_checks`.
  - [#50562](https://github.com/BerriAI/litellm/pull/50562) makes models that can't disable thinking return a clear error on `reasoning_effort: none`, unless unsupported params are dropped.

## 3. New Model & Hardware Support

- [#53009](https://github.com/BerriAI/litellm/pull/53009) (open) adds **Morse** as an OpenAI-compatible provider, including cost-map pricing.
- [#55656](https://github.com/BerriAI/litellm/pull/55656) (open) marks 20 Perplexity agent models, such as GPT-6 Luna and Claude Opus 5.5, as web-search capable. Today these requests get a 400, or the search is silently dropped when `drop_params` is on.
- [#55470](https://github.com/BerriAI/litellm/pull/55470) was closed. The same feature, [#55590](https://github.com/BerriAI/litellm/pull/55590), was also closed and may have merged. It accepts `"*"` in websearch-interception `enabled_providers` and treats an empty list as the Bedrock default.
- [#50562](https://github.com/BerriAI/litellm/pull/50562) adds `disabled` thinking for Claude 5 models and between-tools thinking for Sonnet 5.5.
- [#55498](https://github.com/BerriAI/litellm/issues/55498) (closed) covers OpenRouter image-only models, which were routed to `/chat/completions` instead of `/images`.

## 4. Performance & Optimization

The data has no benchmark numbers. The work in progress is mostly the Rust router-core migration, which moves rate limiting out of Python:

- [#55473](https://github.com/BerriAI/litellm/pull/55473) reserves and settles itpm/otpm in router-core. Its "High" caveat is that a streamed response holds its full token reservation until the minute ends.
- [#55474](https://github.com/BerriAI/litellm/pull/55474) settles the reservation when the stream ends. This addresses the caveat above. Streams the client abandons still hold the reservation until the minute ends.
- [#55462](https://github.com/BerriAI/litellm/pull/55462) runs `enforce_model_rate_limits` in router-core for the Python proxy.
- [#55139](https://github.com/BerriAI/litellm/pull/55139) serves `/v1/messages` natively under `encrypted_content_affinity`.
- [#50157](https://github.com/BerriAI/litellm/pull/50157) fixes `litellm_deployment_state` sticking at 2 after a cooldown.
- [#38322](https://github.com/BerriAI/litellm/issues/38322) (closed) reports unbounded PostgreSQL backend growth from repeated Prisma reconnects during health probes.

## 5. Stability & Regressions

Ranked by severity:

1. **Possible credential theft.** [#55188](https://github.com/BerriAI/litellm/issues/55188) reports an `ANTHROPIC_API_KEY` stolen from a v1.94.0 proxy. The reporter is still investigating, so there is no confirmed cause and no fix PR. Rotate keys and move off old versions.
2. **OOM from guardrail recursion.** [#55581](https://github.com/BerriAI/litellm/issues/55581): a `default_on` `llm_as_a_judge` guardrail re-triggers on its own judge call, and RSS grows about 1 GB/s. One request is enough. No fix PR yet.
3. **Cost overbilling.** [#48398](https://github.com/BerriAI/litellm/issues/48398): a provider-reported `usage.cost` is trusted as USD, giving up to 1,000,000× overbilling. Reported on 1.106.3.
4. **Guardrail opt-out ignored.** [#41431](https://github.com/BerriAI/litellm/issues/41431): key-level `opted_out_global_guardrails` is ignored when the key belongs to a team.
5. **MCP auto-execute hijacks client tools.** [#37031](https://github.com/BerriAI/litellm/issues/37031): `require_approval: "never"` breaks Claude Code's own tools.
6. **Pre-call check miscounts.**
   - [#55522](https://github.com/BerriAI/litellm/issues/55522) counts Gemini thought signatures in `tool_call_id`. Fix: [PR #55659](https://github.com/BerriAI/litellm/pull/55659).
   - [#55572](https://github.com/BerriAI/litellm/issues/55572) overcounts embedding inputs. A 8,192-token input is counted as 8,196–8,307 tokens and rejected.
7. **Routing and streaming.**
   - [#25323](https://github.com/BerriAI/litellm/issues/25323): `least_busy` starves some endpoints down to zero traffic.
   - [#54595](https://github.com/BerriAI/litellm/issues/54595): a native Messages stream that ends without `message_stop` is recorded as a success.
   - [#55035](https://github.com/BerriAI/litellm/issues/55035): non-streaming `/v1/messages` drops provider response headers and reorders `anthropic-beta`.
8. **Context and translation bugs.**
   - [#53716](https://github.com/BerriAI/litellm/issues/53716): `azure_ai` models hit `ContextWindowExceededError` via OpenWebUI.
   - [#37711](https://github.com/BerriAI/litellm/issues/37711): `content: null` is stripped from tool-call assistant messages.
   - [#48568](https://github.com/BerriAI/litellm/issues/48568): `github_copilot` system messages with list-form content aren't flattened.
   - [#54411](https://github.com/BerriAI/litellm/issues/54411): MCP tool search returns a 500.
9. **Minor.**
   - [#55604](https://github.com/BerriAI/litellm/issues/55604): blank lines in banned keyword files create an empty keyword that matches all text.
   - [#39180](https://github.com/BerriAI/litellm/issues/39180): `ValkeySemanticCache` crashes at import with redis-py ≥ 5.
   - [#54947](https://github.com/BerriAI/litellm/pull/54947) (open) fixes DeepInfra rerank cost recording as $0.0.

## 6. What This Means for Application Developers

- **Security:** Treat [#55188](https://github.com/BerriAI/litellm/issues/55188) as a prompt to rotate provider keys. Prefer per-team virtual keys and secret-manager integration over env-only keys, and upgrade off v1.94.x.
- **Guardrails:** Avoid `default_on` `llm_as_a_judge` until [#55581](https://github.com/BerriAI/litellm/issues/55581) is fixed. Don't rely on key-level guardrail opt-outs for team-owned keys ([#41431](https://github.com/BerriAI/litellm/issues/41431)).
- **Cost tracking:** Don't rely on provider-reported `usage.cost` for budgets ([#48398](https://github.com/BerriAI/litellm/issues/48398)). Cross-check against the cost map.
- **Pre-call checks:** `enable_pre_call_checks` can reject valid requests. This affects Gemini tool-calling history and large embedding inputs. Consider disabling it for those routes until the fixes ship.
- **Claude Code and agentic clients:** Don't combine MCP `require_approval: "never"` with clients that send their own tools ([#37031](https://github.com/BerriAI/litellm/issues/37031)). For Anthropic thinking, check [#50562](https://github.com/BerriAI/litellm/pull/50562) before sending `reasoning_effort: none`.
- **Observability:** If you alert on Prometheus cooldown metrics, review [#54927](https://github.com/BerriAI/litellm/pull/54927) and [#50157](https://github.com/BerriAI/litellm/pull/50157) before upgrading. Label semantics are changing.
- **Upgrades:** Production users can pin `lts` (v1.108.22). Check the v1.112.0 changelog directly, because the excerpt here was truncated.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*