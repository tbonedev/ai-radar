# AI Infrastructure Digest 2026-11-29

> Generated: 2026-11-29 15:58 UTC | Projects covered: 2

- [Dify](https://github.com/langgenius/dify)
- [LiteLLM](https://github.com/BerriAI/litellm)

---

## Cross-Project Comparison

# AI Infrastructure Cross-Project Report, 2026-11-29

**Scope note:** Only two digests were supplied, Dify and LiteLLM. No inference engines (vLLM, SGLang, llama.cpp), local runtimes (Ollama) or fine-tuning frameworks (Unsloth) were included. Sections 3–5 are therefore limited to what these two projects show. Counts below are items cited in the digests, not full repository totals.

## 1. Ecosystem Overview
Today's activity sits at the application and gateway layers, not the engine layer. LiteLLM is moving its hot path into Rust. Its stacked PRs claim about 27% aggregate CPU savings per streamed event. Dify is mostly doing internal cleanup (session refactors, strict typing) and fixing data-integrity bugs in its vector-store backends. Both projects have security or correctness problems in code that handles credentials, data deletion or provider boundaries. LiteLLM also shipped four releases, while Dify shipped none. The data says nothing about the engine, kernel or training layers.

## 2. Activity Comparison

| Project | Issues cited | PRs cited | Releases | Notes |
|---|---|---|---|---|
| **Dify** | 6 | 12 | None in 24h | 2 data-loss bugs with open fix PRs. 2 PRs closed without merge. |
| **LiteLLM** | 22 | 12 | 4: v1.113.0-dev.2, v1.112.0-rc.2, v1.111.1, v1.108.21 (LTS) | The visible release notes contain only cosign blocks. Many of the oldest issues are `stale`. |

- Dify's counts are skewed toward PRs, and most of them are refactors or fixes.
- LiteLLM's counts are skewed toward issues, and the oldest are stale. Few fix PRs were visible in its top-20 list.

## 3. Model Support Race
No new model architectures landed in either project, so there is no race to call.

- **LiteLLM** is the only one with model-related activity, and all of it is open work:
  - Mistral Large 4 on Azure AI is missing its cached-input price (#55103). Microsoft lists that price at 10% of the normal input price.
  - Cayman AI has an OpenAI-compatible provider PR (#54886). Its base URL is a bare IP over plain HTTP, so it needs security review.
  - A PZERO provider request is open (#38632).
  - Claude Code model IDs are being moved into a Rust crate (#55075, #54974).
- **Dify** has nothing for new models, backends or quantization formats.

**Takeaway:** LiteLLM's model support is a metadata and pricing problem. The gap that matters is accurate cost-map entries for new models, such as the Mistral Large 4 cache price. LiteLLM is also in the middle of a change that prices unmapped models at 0 (#55104).

## 4. Performance Frontier
There is no KV-cache, batching, quantization, distributed-serving or kernel work in this data. The optimization effort is in gateway overhead and the database.

**LiteLLM (Rust gateway):**
- #55061 merges the stream passes into one and saves about 12% per event.
- #55065 hands the stream to an in-process Rust host. It saves a further 14%, for about 27% aggregate CPU and about 40KB of static memory. It is stacked on #55061.
- #55099 and #55107 serialize the wire body once and share it with the log and hooks, which cuts copies on large requests.
- #55108 pauses GC during `import litellm`.
- The cost-map work (#55104, #55102, #55106, #55083) is moving to Rust.
- These figures are PR claims, not release benchmarks.

**Dify:**
- #46285 adds an index on `workflow_app_logs(tenant_id, app_id, created_at)` for the log list. It includes a migration and gives no benchmark.
- The session refactors (#47418, #47402, #47370, #47371) make no performance claims.
- #44269, which would have fixed the encoding-detection timeout hang, was closed, so that hang is still unresolved.

## 5. Layer Positioning

| Layer | Project | Today's focus |
|---|---|---|
| **LLM gateway / router** | LiteLLM | Rust hot path. Auth and header forwarding, A2A (agent-to-agent) conformance, provider fallback correctness, cost tracking. |
| **LLM application platform** | Dify | Vector-store correctness, DB session architecture, UI metadata freshness. |
| Serving engine, local runtime, training/fine-tuning | Not covered | No data supplied. |

Dify's own digest notes it is not an inference engine. It sits above the gateway layer, and its risks come from the vector databases it integrates. LiteLLM sits between applications and providers. Its main risks are credential handling and cross-provider state leakage. The two projects could appear in the same stack, with Dify calling a LiteLLM gateway. Their failure modes are different.

## 6. Trend Signals
1. **Gateways are being rewritten in Rust.** LiteLLM's stacked PRs show the Python proxy's per-event overhead is large enough to justify moving the hot path. Wait for it to land in a release before relying on the numbers.
2. **The agent-gateway surface has security debt.** LiteLLM has open issues on A2A and pass-through credential handling:
   - #32202: `forward_headers: true` forwards the proxy `Authorization` upstream.
   - #49427: `X-A2A-*` forwarding lets callers set `Authorization` and `Cookie`.
   - #49430: `GET /v1/agents` returns `static_headers` unmasked.
   - #49622: the SSRF check is skipped for push configs inside `message/send`.
3. **Multi-provider fallback leaks state.** Gemini thought signatures and foreign call IDs reach other providers in the Responses API (#38270, #41534). On `/v1/messages`, an error right after `message_start` triggers two extra upstream requests (#55033).
4. **Vector-store deletes are a data-integrity risk.** Dify's Qdrant bug (#47427) can delete other datasets' points. Its Huawei Cloud bug (#47425) can over-delete and under-delete. Fix PRs #47428 and #47426 are open.
5. **Release hygiene is uneven.** LiteLLM has a startup regression on 1.111.0 with prisma 0.15 (#54951), and it ships four release lines at once. Dify shipped nothing.

**What to watch:**
- **LiteLLM users:**
  - **Prisma:** on pip 1.111.0, pin `prisma<0.15` or move to 1.111.1 and verify it, since the digest doesn't confirm the fix. Stay on LTS 1.108.21 if you need stability.
  - **Trust boundary:** don't treat the A2A gateway as a trust boundary yet.
  - **Credentials:** keep backend credentials out of `static_headers`.
  - **Retries:** add client-side backoff for `/v1/messages`.
  - **Pricing:** override the cache price for Mistral Large 4 on Azure. Check how the Rust cost map prices unknown models.
- **Dify users:**
  - **Shared Qdrant collections:** avoid metadata-based deletes until #47428 ships, and audit for missing vectors.
  - **Huawei Cloud:** annotation or app-scoped deletes may hit unrelated records until #47426 ships.
  - **Upgrades:** watch for a patch release with these fixes, and review the #46285 migration before adopting it.
  - **Roadmap:** the backend modernization is tracked in #30269.
- **Coverage gap:** this report can't speak to engine-layer trends such as KV cache, quantization, kernels or new-model support. Add the engine, runtime and fine-tuning digests for that.

---

## Per-Project Reports

<details>
<summary><strong>Dify</strong> — <a href="https://github.com/langgenius/dify">langgenius/dify</a></summary>

# Dify Digest — 2026-11-29

Note: Dify is an LLM app platform, not an inference engine. Most sections below are thin or don't apply to it.

## 1. Today's Highlights
There were no releases in the last 24 hours. Activity centered on two vector-database bugs: `delete_by_metadata_field` can delete the wrong records in the Qdrant and Huawei Cloud backends. Both bugs have fix PRs open. Separately, the `db.session` to short-lived-session refactor ([#45584](https://github.com/langgenius/dify/issues/45584)) and the push to bring tests under strict pyrefly continued.

## 2. Releases & Breaking Changes
None.

## 3. New Model & Hardware Support
Nothing landed today. No new models, backends or quantization formats appear in the data.

## 4. Performance & Optimization
- **Index for workflow logs:** [PR #46285](https://github.com/langgenius/dify/pull/46285) proposes indexing `workflow_app_logs` on `(tenant_id, app_id, created_at)` to speed up the newest-first log list. It is open, and no benchmark numbers are given. It adds a DB migration.
- **Encoding detection timeout:** [PR #44269](https://github.com/langgenius/dify/pull/44269) was closed today. It would have returned `detect_file_encodings` timeouts without blocking on executor shutdown, so a document extractor can still hang past its timeout until this is fixed some other way.
- **Session handling refactors:** These reduce reliance on the global `db.session` and global engine. They are architectural cleanups, and no performance claims are made.
  - [#47418](https://github.com/langgenius/dify/pull/47418): API tool providers
  - [#47402](https://github.com/langgenius/dify/pull/47402): workflow tool providers
  - [#47370](https://github.com/langgenius/dify/pull/47370) and [#47371](https://github.com/langgenius/dify/pull/47371): Agent config asset reads and writes, with the writes made atomic under a lock.

## 5. Stability & Regressions
Ranked by severity:

1. **Qdrant cross-dataset deletion (data loss):** [#47427](https://github.com/langgenius/dify/issues/47427). `QdrantVector.delete_by_metadata_field` ignores `group_id`. In a collection shared by datasets through `DatasetCollectionBinding`, it can delete points belonging to other datasets.
   - **Fix:** [PR #47428](https://github.com/langgenius/dify/pull/47428) scopes the delete to the dataset's `group_id`.
2. **Huawei Cloud vector over-deletion and under-deletion:** [#47425](https://github.com/langgenius/dify/issues/47425). The delete uses an analyzed `match` query. Only `metadata.doc_id` is mapped as a keyword. `annotation_id` and `app_id` use dynamic text mapping, so UUIDs are tokenized. A delete can therefore hit other annotations that share a token, and it removes at most 10 documents.
   - **Fix:** [PR #47426](https://github.com/langgenius/dify/pull/47426) matches exactly and deletes all matches.
3. **Stale app metadata in the UI:** [#47423](https://github.com/langgenius/dify/issues/47423). Home "recent apps" shows old metadata after an edit in Studio. This is minor, and no fix PR is listed.
4. **`difyctl` validation paths:** [#47389](https://github.com/langgenius/dify/issues/47389). Ajv JSON Pointer escapes are not decoded, so `a/b` shows as `a~1b`, and empty property names are dropped from error locations. This is cosmetic. No fix PR is listed.
5. **Agent monitoring "Active Users" overcount:** [PR #46434](https://github.com/langgenius/dify/pull/46434) (fixes #46433) counts distinct end users once per range. The current metric sums per-day, per-source distinct counts.
6. **OAuth redirect on split origins:** [PR #43476](https://github.com/langgenius/dify/pull/43476) (fixes #40097) resolves relative redirects against the console origin. Today they can land on an API 404 when the console and API are on different origins.

Related PRs that were closed today:
- [PR #44628](https://github.com/langgenius/dify/pull/44628): report the effective upload limit in 413 errors.
- [PR #44616](https://github.com/langgenius/dify/pull/44616): wait for pending file saves before Skill export.

## 6. What This Means for Application Developers
- **Shared Qdrant collections:** If you use Qdrant with several datasets in one collection, avoid metadata-based deletes until [#47428](https://github.com/langgenius/dify/pull/47428) ships. Audit for unexpectedly missing vectors.
- **Huawei Cloud vector store:** If you use it, annotation or app-scoped deletes may remove unrelated records or leave some behind until [#47426](https://github.com/langgenius/dify/pull/47426) ships.
- **Upgrades:** Watch for a patch release that includes these fixes. If you are planning to adopt the workflow-log index, review its migration first.
- **Test and refactor churn:** The pyrefly strict-typing PRs are mostly `waiting-for-author`. They don't affect runtime behavior, and the session refactors are internal. The backend modernization roadmap is tracked in [#30269](https://github.com/langgenius/dify/issues/30269).

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-11-29

## 1. Today's Highlights
The main activity today is a Rust-gateway performance push. Several stacked PRs (#55061, #55065, #55099, #55107) cut per-request CPU and memory. A regression also surfaced: `pip` installs of 1.111.0 fail to start with a DB configured because of prisma 0.15 (#54951). Release activity was heavy: 1.113.0-dev.2, 1.112.0-rc.2, 1.111.1 and the LTS 1.108.21 all shipped.

## 2. Releases & Breaking Changes
- **v1.113.0-dev.2**: dev build. The notes shown contain only the cosign verification block.
- **v1.112.0-rc.2**: release candidate, again only the cosign block in the visible notes.
- **v1.111.1**: patch release on the 1.111 line. It may be the vehicle for the prisma fix requested in #54951, but the notes shown don't confirm this.
- **v1.108.21 (LTS)**: new LTS patch. The `lts` image tag now points here (`ghcr.io/berriai/litellm:lts`).
- All images are signed. Verify them with `cosign verify` against the project-releaser workflow identity.
- The truncated notes show no breaking changes. Check the full changelogs before upgrading.

## 3. New Model & Hardware Support
- **Mistral Large 4 on Azure AI:** [#55103](https://github.com/BerriAI/litellm/issues/55103) reports that cached-input pricing is missing from the `azure_ai/mistral-large-4-*` cost-map entry. Microsoft lists it at 10% of the normal input price. No fix PR is listed.
- **Cayman AI:** [PR #54886](https://github.com/BerriAI/litellm/pull/54886) adds an OpenAI-compatible provider that uses `CAYMAN_API_KEY`. The base URL is a bare IP over plain HTTP, so maintainers will probably want to scrutinize it.
- **PZERO:** [#38632](https://github.com/BerriAI/litellm/issues/38632) requests a JSON-configured OpenAI-compatible provider.
- **Claude Code:** [PR #55075](https://github.com/BerriAI/litellm/pull/55075) moves the listed model IDs into a single Rust crate. [PR #54974](https://github.com/BerriAI/litellm/pull/54974) reads those IDs back natively in the gateway.

## 4. Performance & Optimization
- [PR #55061](https://github.com/BerriAI/litellm/pull/55061) merges the stream passes into a single pass. It saves about 12% per event.
- [PR #55065](https://github.com/BerriAI/litellm/pull/55065) hands the whole stream to an in-process Rust host. It saves a further 14%, for about 27% aggregate CPU. It also saves about 40KB of static memory. It is stacked on #55061.
- [PR #55099](https://github.com/BerriAI/litellm/pull/55099) and [PR #55107](https://github.com/BerriAI/litellm/pull/55107) serialize the wire body once and share the client body with the log and hooks. They target large-request copy overhead.
- [PR #55108](https://github.com/BerriAI/litellm/pull/55108) pauses GC during `import litellm` when no other thread is running. This should cut import time.
- Cost-map work is moving into Rust:
  - [#55104](https://github.com/BerriAI/litellm/pull/55104) registers every deployment into the cost map. Its caveat is that models the map doesn't name are now priced at 0.
  - [#55102](https://github.com/BerriAI/litellm/pull/55102), [#55106](https://github.com/BerriAI/litellm/pull/55106) and [#55083](https://github.com/BerriAI/litellm/pull/55083) are related drafts.

## 5. Stability & Regressions
Ranked by severity:
1. **Proxy fails to start on 1.111.0 with a DB and prisma 0.15**: [#54951](https://github.com/BerriAI/litellm/issues/54951) reports `No module named 'prisma.builder'`. The reporter asks for a backport of #54416 to 1.111.x. v1.111.1 may address this, but that is unconfirmed.
2. **Security and credential exposure:**
   - [#32202](https://github.com/BerriAI/litellm/issues/32202): `pass_through_endpoints` with `forward_headers: true` forwards the proxy `Authorization` upstream. This contradicts the docs.
   - [#49427](https://github.com/BerriAI/litellm/issues/49427): `X-A2A-*` forwarding lets any caller set `Authorization` and `Cookie` on the agent request.
   - [#49430](https://github.com/BerriAI/litellm/issues/49430): `GET /v1/agents` returns `static_headers` unmasked.
   - [#49622](https://github.com/BerriAI/litellm/issues/49622): the A2A push URL SSRF check is skipped for push configs inside `message/send`.
3. **Retry amplification:** [#55033](https://github.com/BerriAI/litellm/issues/55033) reports that on `/v1/messages`, an `error` event right after `message_start` makes the proxy send the request upstream two more times. That is 3 upstream requests per client request.
4. **Cross-provider leaks in the Responses API:** [#38270](https://github.com/BerriAI/litellm/issues/38270) and [#41534](https://github.com/BerriAI/litellm/issues/41534) report that Gemini thought signatures and foreign call IDs leak into other providers. #41534 describes OpenAI 400s on router fallback.
5. **A2A protocol conformance:** [#49424](https://github.com/BerriAI/litellm/issues/49424) (SpendLogs drops calls that reuse a JSON-RPC id), [#49869](https://github.com/BerriAI/litellm/issues/49869), [#49867](https://github.com/BerriAI/litellm/issues/49867), [#49868](https://github.com/BerriAI/litellm/issues/49868), [#49569](https://github.com/BerriAI/litellm/issues/49569), and the SDK bump request [#49570](https://github.com/BerriAI/litellm/issues/49570).
6. **Other:**
   - [#53716](https://github.com/BerriAI/litellm/issues/53716): `azure_ai` models hit `ContextWindowExceededError` through OpenWebUI (11 comments, the most active issue).
   - [#38904](https://github.com/BerriAI/litellm/issues/38904): the PostHog batch callback loses events.
   - [#38909](https://github.com/BerriAI/litellm/issues/38909): `InfinityError` has a mutable default argument for `headers`.
   - [#50876](https://github.com/BerriAI/litellm/issues/50876): `hosted_vllm` decisions-only models are accepted on chat and fail with an opaque 404.
   - [#54592](https://github.com/BerriAI/litellm/issues/54592) and [#54802](https://github.com/BerriAI/litellm/issues/54802) (Lens UI path and status mismatches) were closed.

Most of the oldest items carry the `stale` label. Few fix PRs were visible in today's top-20 list.

## 6. What This Means for Application Developers
- **Pip users on 1.111.0:** pin `prisma<0.15` or move to 1.111.1 and verify it before rolling out. Production users who want stability should stay on LTS 1.108.21.
- **A2A gateway users:** don't treat the gateway as a security boundary yet. Restrict who can call agents. Avoid putting backend credentials in `static_headers` where admins can read them. Don't enable `forward_headers: true` on pass-through endpoints without checking which headers go upstream.
- **Multi-provider agent stacks:** with Responses API fallbacks across Gemini and OpenAI, expect tool-call ID and signature leakage until it is fixed.
- **Anthropic `/v1/messages` clients:** upstream overload errors can multiply load, so add client-side backoff or idempotency handling.
- **Cost tracking:** for Mistral Large 4 on Azure, override cache pricing manually. If you rely on the new Rust cost-map behavior, check how it prices unknown models.
- **Performance:** the Rust gateway work is aimed at lower per-event CPU. Watch for it landing in a release before relying on the numbers.

</details>

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*