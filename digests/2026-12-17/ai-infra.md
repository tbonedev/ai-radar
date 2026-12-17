# AI Infrastructure Digest 2026-12-17

> Generated: 2026-12-17 13:57 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Report, 2026-12-17

**Coverage note:** Today's input has digests for only two projects, **Dify** (application and workflow platform) and **LiteLLM** (LLM gateway). There are no digests for vLLM, SGLang, llama.cpp, Ollama or Unsloth. Sections 3 and 4 therefore can't rank serving engines or kernels, and I haven't inferred anything for the missing projects.

## 1. Ecosystem Overview
Activity in the gateway and application layers today is mostly about correctness, not new capability. The main work items are cost accounting, credential handling, request translation fidelity and observability. LiteLLM shipped five releases across four lines (one RC, one stable minor, three patches) and has a P1 memory-growth report on v1.113.x. Dify shipped nothing, and its fixes cluster around secrets, retrieval and MCP file handling. Both projects are absorbing the complexity of agent tooling (MCP, Claude Code, Skills). Several of the problems reported today are silent, such as ignored weights, dropped tool-schema fields, and $0 cost entries.

## 2. Activity Comparison
Counts are the issues and PRs referenced in each digest. They are not repository totals.

| Project | Layer | Issues referenced | PRs referenced | Release status |
|---|---|---|---|---|
| Dify | App/workflow platform | ~19 | ~12 | No release in the last 24h. LTS 1.17.x backports are in flight (#48268 closed, #48745 open). |
| LiteLLM | LLM gateway/proxy | ~20 | ~14 | Five releases: v1.115.0-rc.1, v1.114.0 (stable), v1.113.6, v1.112.8, and LTS v1.108.32. Images are cosign-signed. |

- **Dify** has fast fix turnaround. #48748 (OAuth rate-limit key) was filed and fixed the same day. Three of the top-ranked regressions have no fix PR yet.
- **LiteLLM** carries many long-lived open issues (#26886, #8328, #35691), so its backlog is older. Its releases are frequent and span several maintenance lines.

## 3. Model Support Race
Only gateway-level model metadata is visible today. No new architecture or model-engine support appears in either digest.

- **LiteLLM** leads on this data. Its open and closed PRs cover several model-metadata updates:
  - #59413 is a cost-map audit covering GPT-6.3 Astra (video input), Crusoe pricing and context windows, and Cohere Parse 5.1 OCR (5.0 deprecated).
  - #59415 adds five Novita models. Missing rows make calls log at $0 and keep budgets from triggering.
  - #59418 adds Gemini transcription `segments`.
- **Dify** reports no model or hardware changes. Its related work is feature-level: ZIP Skill import (#48744), an optional wolfxl `.xlsx` reader (#44848), and an Aerospike vector DB request that was closed (#46521).
- **Gap:** LiteLLM's cost-map PRs are still open, so support for these models isn't confirmed shipped. Neither digest shows support for new architectures such as MoE or multimodal serving.

## 4. Performance Frontier
Nothing in today's data covers KV cache, batching, quantization or kernels, because those live in the engines we have no digests for. The activity that is present sits at the proxy and application layers:

- **Memory:** LiteLLM #58546 (P1) reports a leak of roughly 28–72 KiB of anonymous RSS per request on v1.113.1. It persists after earlier leaks (#58092, #58206) were neutralized, and no fix PR is linked.
- **Streaming:** LiteLLM #59408 fixes usage reporting for sync streaming. #58800 would have streamed Presidio PII chunks incrementally. It was closed unmerged, so full-stream buffering remains.
- **Routing:** LiteLLM #46923 reports that the router's context-window pre-check rejects requests that the `headroom` guardrail could have compressed to fit.
- **Database load:** Dify #48749 reports repeated file-reference scans over workflow-run history during bulk document deletion. It has no measurements and no fix PR. #48692 asks for finer workflow-log cleanup.
- **Polling:** Dify #46907 fixes a MetaDefender polling loop.

Optimization effort here is about leak control, DB hygiene and streaming accuracy, not throughput engineering.

## 5. Layer Positioning
| Layer | Project | Today's focus |
|---|---|---|
| Serving engine / local runtime | Not covered today | n/a |
| Gateway | **LiteLLM** | Provider-translation fidelity (tool-schema fields, `ssl_verify`, `safeguards`), cost map, spend accuracy, auth (#53785), OTel. |
| Application / workflow | **Dify** | Workflow secrets, knowledge-base retrieval, MCP tools and files, CLI (difyctl), sandbox. |
| Training / fine-tuning | Not covered today | n/a |

The two projects meet at MCP and agent tooling. LiteLLM adds regex allow/deny lists for MCP tools (#50628) and per-request server URLs (#50629). Dify has MCP file-name and image-handling bugs (#48725, #47653).

## 6. Trend Signals
1. **Cost accounting is a reliability problem.** LiteLLM has at least five cost-correctness items open or recently closed (#59059, #56850, #35691, #59185, #41782), and new providers need cost-map rows to be metered. Treat spend data as unverified for new or niche models, batches and disconnected streams.
2. **Silent degradation is more common than crashes.** Examples are Dify Weighted Score being ignored across multiple knowledge bases (#48718), no vectors built after a knowledge-base upgrade (#48697), and LiteLLM dropping `strict`, `const` and `parallel_tool_calls` (#51230, #41913). Add output validation and end-to-end checks.
3. **Secrets and credentials are a risk area.** Dify's masked-secret round-trip can overwrite stored values (#48666). LiteLLM's PR #59336 would start resolving `os.environ/` in UI-stored credentials and is labeled breaking. LiteLLM #56320 reports prompts printed to stdout by the `langfuse_otel` preset.
4. **Agent and coding-tool compatibility is now a gateway concern.** Claude Code through Copilot-backed Claude fails on `safeguards` (#57184), and LiteLLM is adding a configurable marketplace name (#59417).
5. **Release cadence differs.** LiteLLM runs several parallel lines plus an LTS tag. Dify runs LTS backports with no release today.

**What developers should do:**
- Pin LiteLLM to v1.114.0 or the LTS tag. Use v1.115.0-rc.1 in staging only. If you run v1.113.x, monitor per-worker memory and recycle workers until #58546 is fixed.
- On Dify, don't POST masked env-var values back (#48666). Re-index documents after switching a knowledge base to High Quality (#48697).
- Validate tool-call arguments and MCP file outputs downstream, and reconcile spend against provider invoices.
- Review stored credentials containing `os.environ/` before #59336 lands.
- Set explicit `timeout` and `num_retries` values to diagnose LiteLLM timeouts (#58751).
- Get digests for the serving-engine and fine-tuning projects before drawing conclusions about the performance or model-support race.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest — 2026-12-17

## 1. Today's Highlights
No release shipped in the last 24h. Activity centers on bug reports and fixes in the API and workflow layers. They cover OAuth device-flow rate limiting, secret env-var masking on round-trip, and MCP file handling. Several fix PRs landed the same day the bug was filed, including #48748 for the OAuth rate-limit key collision.

## 2. Releases & Breaking Changes
No new releases. Items to watch:
- **Secret env-var masking regression** ([#48666](https://github.com/langgenius/dify/issues/48666)): After #48657, `GET .../workflows/draft/environment-variables` masks `secret` values. A POST round-trip of the masked payload can overwrite the stored secrets. Clients that read-modify-write the draft env vars should avoid posting masked values back.
- **LTS 1.17.x backports**: [#48268](https://github.com/langgenius/dify/pull/48268) (tracing service accounts bound to the app workspace) is closed. [#48745](https://github.com/langgenius/dify/pull/48745) (conversation variable updates across Iteration rounds) is open.

## 3. New Model & Hardware Support
No model or hardware changes today. Related feature work:
- [#48744](https://github.com/langgenius/dify/pull/48744): OpenAPI support for importing a ZIP Skill package into a draft.
- [#46521](https://github.com/langgenius/dify/issues/46521): The request for an Aerospike vector DB was closed with no activity.
- [#44848](https://github.com/langgenius/dify/issues/44848): An optional wolfxl `.xlsx` reader for `ExcelExtractor` is still open.

## 4. Performance & Optimization
- [#48749](https://github.com/langgenius/dify/issues/48749): Deleting several knowledge documents triggers repeated file-reference scans over serialized workflow-run history, one scan per document cleanup. This is a DB-load issue, and no fix PR is linked yet. The issue gives no measurements.
- [#48692](https://github.com/langgenius/dify/issues/48692): Workflow log cleanup is all-or-nothing. The request is to filter by run type, or to keep run rows and delete only node executions.
- [#46907](https://github.com/langgenius/dify/pull/46907): Fixes a MetaDefender polling loop. With `wait_for_result=False`, the scan still polled in a loop on a single attempt.
- [#45584](https://github.com/langgenius/dify/issues/45584): A good-first-issue refactor to use the SQLAlchemy engine. [#48721](https://github.com/langgenius/dify/pull/48721) and [#48722](https://github.com/langgenius/dify/pull/48722) are splits of #48578. They inject `session_maker` and `retry` into app cleanup tasks.

## 5. Stability & Regressions
Ranked by severity:
1. **Secret overwrite** ([#48666](https://github.com/langgenius/dify/issues/48666)): Masked secrets can overwrite stored values. This can cause silent credential loss. No fix PR is linked.
2. **Retrieval correctness** ([#48718](https://github.com/langgenius/dify/issues/48718)): The Knowledge Retrieval node ignores Weighted Score weights when it queries more than one knowledge base. No fix PR is linked.
3. **Knowledge pipeline** ([#48697](https://github.com/langgenius/dify/issues/48697)): Switching a published knowledge base from Economical to High Quality never builds vectors for existing documents. No fix PR is linked.
4. **OAuth device flow** ([#48747](https://github.com/langgenius/dify/issues/48747)): Lookup and login-start share one Redis rate-limit key, so lookups can block device login. Fix PR: [#48748](https://github.com/langgenius/dify/pull/48748).
5. **MCP tools and agents**:
   - [#47653](https://github.com/langgenius/dify/issues/47653): Agent chat crashes with a `TypeError` when an MCP tool returns an image. The issue is closed. [#48729](https://github.com/langgenius/dify/pull/48729) preserved legacy Agent tool attachments, but it is also closed, so the fix route is unclear.
   - [#48725](https://github.com/langgenius/dify/issues/48725): MCP-returned files lose their names and get a random hex name.
   - [#48415](https://github.com/langgenius/dify/pull/48415): Validates `tool_file` references before the final output is returned.
6. **App Builder errors** ([#48660](https://github.com/langgenius/dify/issues/48660)): Model invocation failures and policy rejections are all reported as "model unavailable". Fix PR: [#48669](https://github.com/langgenius/dify/pull/48669).
7. **difyctl**:
   - [#48730](https://github.com/langgenius/dify/issues/48730): The HTTP status and exit code are lost when an error response can't be decoded.
   - [#48735](https://github.com/langgenius/dify/issues/48735): A retried operation renders with the stale catalog response kind.
8. **Sandbox** ([#48683](https://github.com/langgenius/dify/issues/48683)): On 1.21.0, OpenShell 0.1.3 starts, but shellctl fails to bind `proxy.sock`. The issue is closed.
9. **Other**:
   - [#48702](https://github.com/langgenius/dify/issues/48702): The Studio card label is outdated. The fix [#48703](https://github.com/langgenius/dify/pull/48703) is closed.
   - [#48101](https://github.com/langgenius/dify/pull/48101): Reports a failed avatar crop.
   - [#47434](https://github.com/langgenius/dify/issues/47434): Tracks flaky tests that remove PRs from the merge queue.

## 6. What This Means for Application Developers
- **Env-var secrets:** Don't round-trip masked values from the draft env-var GET into a POST until #48666 is resolved. Re-supply secrets explicitly.
- **Multi-KB retrieval:** If you use several knowledge bases with Weighted Score, expect the weights to be ignored (#48718). Use rerank-model mode as a workaround.
- **Knowledge base upgrades:** Re-index existing documents after you switch to High Quality (#48697).
- **MCP tools returning files:** Expect lost filenames (#48725) and possible image-handling edge cases (#47653). Validate outputs downstream.
- **Cleanup and retention:** Bulk document deletion can put load on the DB (#48749). Run large deletions off-peak.
- **Automation:**
  - difyctl error handling is unreliable for undecodable errors (#48730), so don't rely on its exit codes in scripts.
  - ZIP Skill import via OpenAPI (#48744) is in review.
  - [#48724](https://github.com/langgenius/dify/issues/48724) requests that published Agent Apps can opt in to upgrading existing conversations.
  - [#48364](https://github.com/langgenius/dify/issues/47364), which asked for an auto-sync option for "Workflow as Tool", was closed without implementation.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-17

## 1. Today's Highlights
LiteLLM shipped a burst of releases across several lines: v1.115.0-rc.1, v1.114.0, v1.113.6, v1.112.8 and the LTS patch v1.108.32. Open work centers on cost-map accuracy (Crusoe, Novita, GPT-6.3 Astra), Anthropic and OpenAI translation gaps, and a P1 memory-growth report on v1.113.1. A breaking-labeled PR would make `os.environ/` references in UI-stored credentials resolve at call time.

## 2. Releases & Breaking Changes
- **v1.115.0-rc.1** is the next minor in release-candidate form. The notes in the data are truncated, so I can't list its changes.
- **v1.114.0** is the current stable minor.
- **v1.113.6, v1.112.8, v1.108.32 (LTS)** are patch releases on older lines. The `lts` image tag points to the newest LTS patch.
- All images are signed. Verify them with `cosign verify` against the `BerriAI/project-releaser` release workflow identity (`ghcr.io/berriai/litellm:<tag>`).
- **Possible breaking change (open PR):** [#59336](https://github.com/BerriAI/litellm/pull/59336) `feat(proxy)!` resolves `os.environ/<NAME>` in credentials saved through the UI or `/credentials`. Today the literal reference text is sent to the provider. Check any stored credentials that contain this string before upgrading.
- **Possible behavior change (open PR):** [#59419](https://github.com/BerriAI/litellm/pull/59419) makes `user_alias` unique and usable for login. It also adds SSO/SCIM collision suffixing.

## 3. New Model & Hardware Support
- [#59413](https://github.com/BerriAI/litellm/pull/59413) is a rolling cost-map audit. It marks GPT-6.3 Astra as accepting video input, refreshes Crusoe pricing and context windows, deprecates Cohere Parse 5.0 in favor of 5.1, and adds a Parse 5.1 OCR row. [#59361](https://github.com/BerriAI/litellm/pull/59361) (closed) made the same GPT-6.3 Astra change, and [#59203](https://github.com/BerriAI/litellm/pull/59203) (closed) was an earlier Crusoe refresh. The overlap suggests the changes were folded into #59413.
- [#59415](https://github.com/BerriAI/litellm/pull/59415) updates the Novita qwen-mt-plus price and adds five Novita models. Without those rows, calls to them log at $0 and budgets never trigger.
- [#59418](https://github.com/BerriAI/litellm/pull/59418) adds OpenAI-style `segments` to Gemini transcription for `verbose_json` and segment timestamps.
- [#59417](https://github.com/BerriAI/litellm/pull/59417) adds a configurable Claude Code marketplace name through `claude_code_marketplace_name`.
- [#50628](https://github.com/BerriAI/litellm/pull/50628) and [#50629](https://github.com/BerriAI/litellm/pull/50629) are MCP features. They add regex allow/deny lists for tools and a per-request server URL taken from a header.

## 4. Performance & Optimization
- [#58546](https://github.com/BerriAI/litellm/issues/58546) (P1, open) reports that v1.113.1 workers still leak about 28–72 KiB of anonymous RSS per request. This persists after the reporter neutralized the earlier leaks #58092 and #58206. It is the main performance concern today.
- [#59408](https://github.com/BerriAI/litellm/pull/59408) fixes sync streaming so logged usage reflects the final total, not an earlier usage update.
- [#58800](https://github.com/BerriAI/litellm/pull/58800) (closed) would have streamed Presidio `output_parse_pii` chunks incrementally rather than buffering the whole stream. It was closed without merging, so the buffering remains.
- [#46923](https://github.com/BerriAI/litellm/issues/46923) reports that the router's context-window pre-check rejects requests the `headroom` guardrail could have compressed to fit.
- [#57343](https://github.com/BerriAI/litellm/issues/57343) (closed) reports that `litellm_overhead_latency_metric` should exclude guardrail time. That is what the docs say it does.

## 5. Stability & Regressions
Ranked by severity:
1. [#58546](https://github.com/BerriAI/litellm/issues/58546) (P1, open): proxy memory leak, described above. No fix PR is referenced.
2. [#58751](https://github.com/BerriAI/litellm/issues/58751) (open, 18 comments): frequent `litellm.Timeout` / `APITimeoutError`, reported since about v1.110.
3. [#26886](https://github.com/BerriAI/litellm/issues/26886) (open, stale, 20 comments, 12 👍): the Prisma query engine crashes and reconnection fails, causing periodic proxy instability.
4. Cost and billing correctness:
   - [#59059](https://github.com/BerriAI/litellm/issues/59059): `CheckBatchCost` retires pass-through managed batches without recording their cost.
   - [#56850](https://github.com/BerriAI/litellm/issues/56850): a client disconnect on `/v1/messages` through the Bedrock Converse adapter bills a cache-blind estimate.
   - [#35691](https://github.com/BerriAI/litellm/issues/35691): spend logs show $0 for custom models missing from the cost map.
   - [#59185](https://github.com/BerriAI/litellm/issues/59185) (closed): deployment custom pricing is ignored when `model_info.id` equals the model name.
   - [#41782](https://github.com/BerriAI/litellm/issues/41782) (closed): Nebius costs were off by about 10×.
5. Translation fidelity:
   - [#51230](https://github.com/BerriAI/litellm/issues/51230) and [#41913](https://github.com/BerriAI/litellm/issues/41913): `strict`, `const`, `parallel_tool_calls` and the developer role are dropped when requests are translated to Anthropic or Gemini.
   - [#57184](https://github.com/BerriAI/litellm/issues/57184): Claude Code auto mode on `github_copilot/` Claude models fails with a 400 because the proxy forwards `safeguards`.
   - [#38178](https://github.com/BerriAI/litellm/issues/38178): `ssl_verify` is moved into `extra_body` for OpenAI-compatible providers, so custom CA certificates are never applied.
   - [#45457](https://github.com/BerriAI/litellm/issues/45457) (closed): a Vertex stream dropped before its first chunk is never retried.
6. Security and authorization: [#53785](https://github.com/BerriAI/litellm/pull/53785) (open) fixes a gap where a key restricted to an image model can name another model in `svg.model`. The proxy doesn't check that field, so the provider runs the other model on the deployment credentials.
7. Observability:
   - [#58874](https://github.com/BerriAI/litellm/issues/58874) (closed): OTel v2 emits OpenAI-shaped messages instead of the GenAI semconv parts schema.
   - [#56320](https://github.com/BerriAI/litellm/issues/56320): the OTel v2 `langfuse_otel` preset prints full prompts and responses to stdout by default. This is a data-exposure risk, and fix PR #51331 is in review.
   - [#43992](https://github.com/BerriAI/litellm/issues/43992): cache token counts are not exported as span attributes.
8. [#27955](https://github.com/BerriAI/litellm/issues/27955) (closed): `max_parallel_requests` counters leak when clients cancel streams.
9. [#8328](https://github.com/BerriAI/litellm/issues/8328): key aliases are unique across all users.

## 6. What This Means for Application Developers
- **Pinning:** Use v1.114.0 for stable or the LTS tag for conservative deployments. Try v1.115.0-rc.1 in staging only. If you run v1.113.x, watch memory per worker and consider periodic worker recycling until #58546 is resolved.
- **Cost accounting:** Don't rely on spend data for new or niche models (Novita, Crusoe, Nebius, custom deployments), batches, or disconnected streams. Check them against provider invoices, and set explicit pricing in `model_info` where you can.
- **Tool schemas:** Don't rely on `strict: true`, `const` or `parallel_tool_calls` surviving translation to Anthropic or Gemini. Validate tool arguments on your side.
- **Claude Code through LiteLLM:** Copilot-backed Claude models reject the `safeguards` field (#57184), so skip auto mode there. The marketplace name will become configurable (#59417).
- **Observability and privacy:** If you use OTel v2 with `langfuse_otel`, set the exporter explicitly. Otherwise prompts and responses can end up in the proxy's stdout logs.
- **Credentials:** If #59336 lands, review UI-stored credentials that contain `os.environ/` text, since they will start resolving.
- **Timeouts:** For #58751, set explicit `timeout` and `num_retries` values and check whether the cause is upstream or in the proxy before you escalate.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*