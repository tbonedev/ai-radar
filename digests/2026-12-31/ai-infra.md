# AI Infrastructure Digest 2026-12-31

> Generated: 2026-12-31 15:01 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Comparison: 2026-12-31

**Scope:** This covers only Dify and LiteLLM. No serving engine, local runtime or fine-tuning digest was provided, so engine-level conclusions can't be drawn. Both digests sample their activity.

## 1. Ecosystem Overview
Today's activity in these two projects is about hardening, not expansion: security boundaries, correctness, memory bounds and accounting accuracy. Neither released anything, and neither reported a new model architecture, compute backend or quantization format. Both have open fixes for trust problems, such as unverified identities, injected template variables, client-controlled provider targets and secrets in logs. The most urgent operational risks are LiteLLM's P0 prompt-caching regression and Dify's OAuth email-verification flaw.

## 2. Activity Comparison

| Project | Issues updated | PRs updated | Release (24h) | Top open risk |
|---|---|---|---|---|
| **Dify** | 20 covered (total not stated) | 500 (20 reviewed) | None | [#49970](https://github.com/langgenius/dify/issues/49970): OAuth trusts unverified emails (fix open) |
| **LiteLLM** | 49 (top 30 reviewed) | 500 (20 reviewed) | None | [#62572](https://github.com/BerriAI/litellm/issues/62572): prompt-caching regression (no fix among reviewed PRs) |

The identical PR figure of 500 may be a fetch limit, so don't use it to compare velocity.

## 3. Model Support Race
**There is no leader today:** neither digest shows newly shipped model or architecture support.

| Project | Related activity | Status |
|---|---|---|
| LiteLLM | Catalog reader learns `gemini_supports_text_only_output` ([#62860](https://github.com/BerriAI/litellm/pull/62860)) | Open |
| LiteLLM | Neosantara provider ([#29646](https://github.com/BerriAI/litellm/pull/29646)) | Closed, merge not shown |
| LiteLLM | Maple Proxy provider ([#58962](https://github.com/BerriAI/litellm/issues/58962)); custom-provider model discovery ([#20064](https://github.com/BerriAI/litellm/issues/20064)) | Requests |
| Dify | None | n/a |

LiteLLM shows more provider-coverage activity, which is expected of a gateway and isn't evidence of a lead.

## 4. Performance Frontier
The data shows no work on batching, quantization, distributed inference or kernels, and no before-and-after benchmarks. The effort is in the application and proxy path.

| Area | Dify | LiteLLM |
|---|---|---|
| **Memory bounds** | Stream downloads so the size limit holds ([#49895](https://github.com/langgenius/dify/pull/49895), open) | Unbounded tag loading can use 10+ GB ([#62360](https://github.com/BerriAI/litellm/issues/62360), open) |
| **Streaming efficiency** | No performance item | Less copying per delta ([#62861](https://github.com/BerriAI/litellm/pull/62861)); faster release of parallel slots on stream errors ([#57611](https://github.com/BerriAI/litellm/pull/57611)), both open |
| **Prompt / KV cache** | No item (context overflow is tracked in [#49944](https://github.com/langgenius/dify/issues/49944)) | Caching broken on bridged `/v1/messages` traffic ([#62572](https://github.com/BerriAI/litellm/issues/62572)) |
| **Database / state** | Session cleanup refactors ([#49744](https://github.com/langgenius/dify/pull/49744), [#49956](https://github.com/langgenius/dify/pull/49956)) | Concurrent config saves overwriting each other ([#62667](https://github.com/BerriAI/litellm/pull/62667)) |

The cache item concerns preserving upstream prompt-cache hits, not engine KV-cache management.

## 5. Layer Positioning

| Layer | Project here | Owns | Typical failures today |
|---|---|---|---|
| Serving engine | Not covered | Batching, KV cache, kernels | n/a |
| Local runtime | Not covered (Ollama appears only as a LiteLLM upstream) | On-device execution | n/a |
| **Gateway** | **LiteLLM** | Routing, API translation, quotas, spend, guardrails | Cache loss in translation, false 429s, missed fallbacks, spend drift |
| **Application / orchestration** | **Dify** | Workflows, RAG, agents, user auth | Variable injection from documents, wrong loop outputs, ingestion corruption |
| Training / fine-tuning | Not covered | Model adaptation | n/a |

The two are largely complementary. A stack can run Dify on top of LiteLLM, in which case it inherits both sets of risks.

## 6. Trend Signals

1. **Untrusted input is crossing into control surfaces.** Examples are retrieved chunks resolving as variables ([Dify #49969](https://github.com/langgenius/dify/issues/49969)), client-supplied OCI targets ([LiteLLM #62768](https://github.com/BerriAI/litellm/pull/62768)) and prompts bypassing guardrails through alternate fields ([#62788](https://github.com/BerriAI/litellm/pull/62788)).
   **Watch:** treat RAG content and pass-through parameters as hostile.

2. **Success status can hide wrong results.** Duplicated Dify loops can report success while returning `None` or `0` ([#49966](https://github.com/langgenius/dify/issues/49966)). LiteLLM can silently drop search filters ([#62343](https://github.com/BerriAI/litellm/issues/62343)).
   **Watch:** assert on outputs, not only on status codes.

3. **API translation affects cost and reliability.** Bridging between protocols touches caching ([#62572](https://github.com/BerriAI/litellm/issues/62572)), thinking budgets ([#62018](https://github.com/BerriAI/litellm/issues/62018)) and Gemini stream failure handling ([#42757](https://github.com/BerriAI/litellm/issues/42757)).
   **Watch:** test cache hit rate and failover for each client, gateway and backend combination before upgrading.

4. **Gateway spend figures need reconciliation.** Open LiteLLM issues cover disconnected streams, log retention, Ollama cache reads and Codestral estimates.
   **Watch:** check chargeback data against provider invoices.

5. **Tool execution is spreading across layers.** LiteLLM proposes auto-attaching and executing MCP tools at the proxy ([#62862](https://github.com/BerriAI/litellm/pull/62862)). Dify has MCP result and Agent v2 execution changes in flight.
   **Watch:** decide which layer owns tool permissions, execution and audit.

### Recommended Actions
| Priority | Action |
|---|---|
| 1 | Dify OAuth users: track [PR #49897](https://github.com/langgenius/dify/pull/49897) and review account-linking exposure |
| 2 | Before adopting LiteLLM `1.108.x` for bridged Claude Code traffic, measure cache hit rates |
| 3 | Dify with untrusted documents: track [PR #49896](https://github.com/langgenius/dify/pull/49896) |
| 4 | Check Docker env sync logs for the Dify sandbox token and rotate it if exposed ([#49949](https://github.com/langgenius/dify/issues/49949)) |
| 5 | Restrict Usage page access on memory-limited LiteLLM pods with many request tags |

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest: 2026-12-31

## Today's Highlights
- Three security-relevant reports were filed today with open fix PRs: [unverified OAuth emails](https://github.com/langgenius/dify/issues/49970), [variable resolution inside retrieved RAG context](https://github.com/langgenius/dify/issues/49969) and an [ineffective download size limit](https://github.com/langgenius/dify/issues/49968).
- [Duplicated Iteration/Loop blocks](https://github.com/langgenius/dify/issues/49966) can report success while returning `None` or `0`. A [fix](https://github.com/langgenius/dify/pull/49967) is open.
- There were no releases in the last 24h.

*Coverage: 20 issues and 20 of 500 updated PRs. PR comment counts are missing, and merge status is not given for closed PRs.*

## New Model & Hardware Support
No new models, architectures, compute backends or quantization formats appear in this data.

## Performance & Optimization
No benchmarks or throughput and latency figures were reported.

- **Download memory bounds (open):** [PR #49895](https://github.com/langgenius/dify/pull/49895) streams downloads, including plugin packages, so the size limit actually caps memory use.
- **Database session cleanup (open, maintainability):** work under [#45584](https://github.com/langgenius/dify/issues/45584) continues in [PR #49744](https://github.com/langgenius/dify/pull/49744) (agent runner) and [PR #49956](https://github.com/langgenius/dify/pull/49956) (archived run deletion).

## Stability & Regressions
Severity ranking is an assessment based on the issue and PR summaries. "Open" fixes are not yet merged.

| Severity | Problem | Fix status |
|---|---|---|
| Critical (security) | [#49970](https://github.com/langgenius/dify/issues/49970): OAuth login trusts unverified emails, which are used to match and link accounts | Open: [PR #49897](https://github.com/langgenius/dify/pull/49897) |
| High (security) | [#49969](https://github.com/langgenius/dify/issues/49969): `{{#...#}}` in retrieved chunks resolves as workflow variables in chat prompts | Open: [PR #49896](https://github.com/langgenius/dify/pull/49896) |
| High (security) | [#49949](https://github.com/langgenius/dify/issues/49949): Docker env sync prints the sandbox auth token in plain text | No fix PR in data |
| High (resources) | [#49968](https://github.com/langgenius/dify/issues/49968): whole response is buffered despite the size limit | Open: [PR #49895](https://github.com/langgenius/dify/pull/49895) |
| High (correctness) | [#49966](https://github.com/langgenius/dify/issues/49966): copied Iteration/Loop blocks read from the originals | Open: [PR #49967](https://github.com/langgenius/dify/pull/49967) |
| High (upgrade) | [#49546](https://github.com/langgenius/dify/issues/49546): redirect loop to `/init` after upgrading 1.11.4 → 1.21.1 | Issue closed; resolution not shown |
| Medium | [#49944](https://github.com/langgenius/dify/issues/49944): long follow-ups can push prompts past the context window | No fix PR in data |
| Medium | [#49922](https://github.com/langgenius/dify/issues/49922): Markdown ingestion corrupts `#` headings and angle-bracket code | Open: [PR #49923](https://github.com/langgenius/dify/pull/49923) |
| Medium | [#49952](https://github.com/langgenius/dify/issues/49952): HTML extractor merges adjacent block elements | No fix PR in data |
| Medium | [#49888](https://github.com/langgenius/dify/issues/49888): switching back to an earlier branch still uses the regenerated answer as history | Issue closed; the earlier fix, [PR #39032](https://github.com/langgenius/dify/pull/39032), was reported still open |
| Medium | [#49962](https://github.com/langgenius/dify/issues/49962): OpenShell readiness check fails on a transient HTTP 412 | Open: [PR #49965](https://github.com/langgenius/dify/pull/49965) |
| Medium | [#49960](https://github.com/langgenius/dify/issues/49960): Point and Talk can't iterate over multi-file Document Extractor output | Open: [PR #49961](https://github.com/langgenius/dify/pull/49961) |
| Low–Medium | [#38980](https://github.com/langgenius/dify/issues/38980): node, iteration and loop "finished" trace updates silently dropped in chat streaming | No fix PR in data |

**Other open fixes**
- [PR #48492](https://github.com/langgenius/dify/pull/48492): resumes human-input pauses written by Dify 1.15.
- [PR #49959](https://github.com/langgenius/dify/pull/49959): keeps `form_version` and `node_execution_id` in blocking pause reasons.
- [PR #49958](https://github.com/langgenius/dify/pull/49958): stops MCP resource links being lost from tool observations.
- [PR #43246](https://github.com/langgenius/dify/pull/43246): persists the agent caller before node execution.

## What This Means for Application Developers
- **Check your auth and RAG exposure.** If you use OAuth sign-in, track [PR #49897](https://github.com/langgenius/dify/pull/49897). If your knowledge base ingests untrusted documents, track [PR #49896](https://github.com/langgenius/dify/pull/49896).
- **Protect secrets in logs.** Review CI and deployment logs from Docker env sync for the sandbox token, and rotate it if it was exposed.
- **Test copied loops.** Check the outputs of duplicated Iteration/Loop blocks, not just their run status.
- **Inspect ingested chunks.** Markdown and HTML sources with code or block-level markup may be altered. Plan to re-ingest affected documents once fixes land.
- **Verify Agent v2 changes before relying on them.** These PRs are closed, but the data doesn't show whether they merged:
  - [Retry on failure](https://github.com/langgenius/dify/pull/48537)
  - [Full JSON passing of earlier node outputs](https://github.com/langgenius/dify/pull/48541), which addresses truncation at 2,000 characters
  - [Non-blocking shell commands](https://github.com/langgenius/dify/pull/48639)
- **Watch upcoming interfaces.** [PR #49835](https://github.com/langgenius/dify/pull/49835) introduces an app runtime interface, and [#49957](https://github.com/langgenius/dify/issues/49957) requests Redis as a vector store backend.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest: 2026-12-31

*Source: [BerriAI/litellm](https://github.com/BerriAI/litellm). This covers the top 30 of 49 updated issues and 20 of 500 updated PRs, ranked by comment count. PR comment counts were unavailable, and the text is based on truncated summaries.*

## 1. Today's Highlights
- A **P0 prompt-caching regression** ([#62572](https://github.com/BerriAI/litellm/issues/62572)) is reported on the `1.108.x` LTS line. It affects Claude Code traffic bridged from `/v1/messages` to OpenAI-compatible upstreams.
- A **P1 memory problem** ([#62360](https://github.com/BerriAI/litellm/issues/62360)) means opening the Usage page can consume 10+ GB when there are many distinct request tags.
- Several open PRs tighten proxy boundaries: OCI target overrides, guardrail bypasses on image and video routes, batch file ownership checks and secret leakage into logs.

## 2. Releases & Breaking Changes
No releases in the last 24h. These **open** PRs would change behavior if merged:
- [#62768](https://github.com/BerriAI/litellm/pull/62768) (marked breaking): client-supplied OCI region, compartment, serving mode and endpoint ID are rejected unless an admin opts in.
- [#62788](https://github.com/BerriAI/litellm/pull/62788): prompt text sent outside `prompt` on image edits and video requests (`prompt[]`, `messages`, or either inside `extra_body`) is refused or dropped, with a logged 400 for affected fields.
- [#62660](https://github.com/BerriAI/litellm/pull/62660): moderation requests start honoring configured timeouts, so slow calls that used to succeed may now fail.
- [#62812](https://github.com/BerriAI/litellm/pull/62812): LiteLLM-run batch rows that reference files the key can't read fail with 403.

## 3. New Model & Hardware Support
No new hardware backends or quantization formats appear in this data.
- [#62860](https://github.com/BerriAI/litellm/pull/62860) (open): the model catalog reader learns `gemini_supports_text_only_output`, a prerequisite for cost map changes in [#62661](https://github.com/BerriAI/litellm/pull/62661).
- [#29646](https://github.com/BerriAI/litellm/pull/29646) (closed, merge status not shown): Neosantara as an OpenAI-compatible provider.
- [#58962](https://github.com/BerriAI/litellm/issues/58962) (request): Maple Proxy as a first-class `maple/<model>` provider.
- [#20064](https://github.com/BerriAI/litellm/issues/20064) (request, 13 👍): model discovery for custom providers with wildcard routing.

## 4. Performance & Optimization
- [#62861](https://github.com/BerriAI/litellm/pull/62861) (open): stops copying accumulated text and tool arguments on every Responses stream delta, reducing CPU growth on long streams. The summary gives no benchmarks.
- [#57611](https://github.com/BerriAI/litellm/pull/57611) (open): stream errors after the last chunk reach the client and free the parallel slot at once, instead of waiting up to 20 s for the success log.
- [#62360](https://github.com/BerriAI/litellm/issues/62360): four endpoints load every distinct tag without a limit. It was measured on v1.115.1 with 1,000,000 tags over 30 days.

## 5. Stability & Regressions
No fix PR for the open issues below appears among the 20 PRs shown. That doesn't rule one out among the rest.

**Open issues, ranked by severity**

| Rank | Issue | Impact |
|---|---|---|
| P0 | [#62572](https://github.com/BerriAI/litellm/issues/62572) | The billing header block is always stripped, breaking prompt caching; no setting disables this |
| P1 | [#62360](https://github.com/BerriAI/litellm/issues/62360) | Usage page can push a pod past its memory limit |
| High | [#60721](https://github.com/BerriAI/litellm/issues/60721) | False 429s on `max_parallel_requests` when replicas share Redis |
| High | [#42757](https://github.com/BerriAI/litellm/issues/42757) | Gemini/Vertex deferred stream failures skip failure callbacks and cooldown |
| Medium | [#62018](https://github.com/BerriAI/litellm/issues/62018) | Unclamped `thinking.budget_tokens` causes 400s on strict upstreams |
| Medium | [#62343](https://github.com/BerriAI/litellm/issues/62343) | Bedrock AgentCore search silently drops domain, date and location filters |
| Medium | [#52589](https://github.com/BerriAI/litellm/issues/52589), [#49215](https://github.com/BerriAI/litellm/issues/49215) | Spend accuracy: disconnects priced as uncached usage; per-user team spend undercounts after log retention cleanup |
| Medium | [#45021](https://github.com/BerriAI/litellm/issues/45021), [#56514](https://github.com/BerriAI/litellm/issues/56514) | Usage fidelity: Ollama cache reads show 0; Codestral FIM streams report estimates |
| Lower | [#49869](https://github.com/BerriAI/litellm/issues/49869), [#56740](https://github.com/BerriAI/litellm/issues/56740), [#31734](https://github.com/BerriAI/litellm/issues/31734) | A2A JSON-RPC error envelopes; OVHcloud `diarize` dropped; SSO user miscounting |

**Fixes in open PRs**
- **Security:** [#62668](https://github.com/BerriAI/litellm/pull/62668) masks team secret manager credentials in audit logs, MCP guardrail metadata and OTel spans. See also #62768, #62788 and #62812 above.
- **Data loss:** [#62667](https://github.com/BerriAI/litellm/pull/62667) stops concurrent pass-through endpoint saves from overwriting each other.
- **Correctness:** [#62827](https://github.com/BerriAI/litellm/pull/62827) fixes sync `generate_content_stream` on non-Gemini models, and [#57359](https://github.com/BerriAI/litellm/pull/57359) keeps earlier MCP rounds in incomplete streams.
- **Reliability:** [#61391](https://github.com/BerriAI/litellm/pull/61391) retries failed Azure Data Lake log uploads.
- **LTS backports:** [#55815](https://github.com/BerriAI/litellm/pull/55815) restores content-policy fallbacks for blocked images, and [#56037](https://github.com/BerriAI/litellm/pull/56037) honors `disable_spend_logs`.

**Recently closed** (closure doesn't confirm a released fix): [#48145](https://github.com/BerriAI/litellm/issues/48145) tools dropped for uncatalogued models, [#37031](https://github.com/BerriAI/litellm/issues/37031) MCP auto-execute hijacking client tools, [#62581](https://github.com/BerriAI/litellm/issues/62581) streamed Gemini ignoring `fallbacks`, [#62363](https://github.com/BerriAI/litellm/issues/62363) tool-call data leaking across reused indexes, and [#61880](https://github.com/BerriAI/litellm/issues/61880) prompt compression keeping the wrong context.

## 6. What This Means for Application Developers
- **Claude Code over non-Anthropic backends:** check cache hit rates before moving to `1.108.x`, and watch [#62572](https://github.com/BerriAI/litellm/issues/62572) and [#62018](https://github.com/BerriAI/litellm/issues/62018).
- **Gemini streaming:** don't assume SDK `fallbacks` or router cooldowns cover first-chunk failures until you've verified it on your version.
- **Cost tracking:** reconcile LiteLLM spend against provider invoices if you rely on disconnected streams, Ollama caching or Codestral FIM.
- **Proxy operators:** if you have high-cardinality request tags, avoid casual Usage page access on memory-constrained pods.
- **Upcoming MCP option:** [#62862](https://github.com/BerriAI/litellm/pull/62862) would let a key or team auto-attach reachable MCP tools to tool-less chat requests, with the proxy executing the calls. Review each key's MCP permissions before enabling it.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*