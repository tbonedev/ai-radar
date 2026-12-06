# Tech Community AI Digest 2026-12-07

> Sources: [Dev.to](https://dev.to/) (30 articles) + [Lobste.rs](https://lobste.rs/) (8 stories) | Generated: 2026-12-06 16:06 UTC

---

# Tech Community AI Digest — 2026-12-07

## 1. Worth Your Time

- **[Why Your AGENTS.md Rots: The 9.87% Reflex Ceiling, the D < N * C Law…](https://dev.to/gde/why-your-agentsmd-rots-the-987-reflex-ceiling-the-d-n-c-law-and-keeping-agent-guardrails-3dj4)** (Dev.to, Randal L. Schwartz). Prose rules in AGENTS.md still get ignored about 9.87% of the time. The author proposes a crossover law, D < N * C, for deciding when to replace a prose rule with a deterministic lock. They also suggest garbage-collecting stale rules with Turn-2 probes and re-injecting guardrails after context compaction.

- **[Prompt injection didn't break my AI agent. Fake company data did.](https://dev.to/jemeefe/prompt-injection-didnt-break-my-ai-agent-fake-company-data-did-29nd)** (Dev.to, jemeefe). The author ran 1,428 preregistered runs against a tool-using agent, using OWASP ASI01 attacks. They compare which attacks worked and what each defense cost. The headline is that poisoned business data hurt more than classic injection strings. Test your agent against plausible-but-false records, not only "ignore previous instructions".

- **[A Python set in Your Tool List Can Break Prompt Caching on Every Restart](https://dev.to/gabrielanhaia/a-python-set-in-your-tool-list-can-break-prompt-caching-on-every-restart-49n2)** (Dev.to, Gabriel Anhaia). Python salts string hashes per process, so a `set` of tool names can serialize in a different order after each restart. That changes the prompt prefix and invalidates the cache. The fix is to sort tools deterministically. The article also shows how to unit-test prefix stability without calling the API.

- **[Make Prompt Injection a Type Error](https://dev.to/gabrielanhaia/make-prompt-injection-a-type-error-untrusted-text-your-prompt-builder-refuses-3lf6)** (Dev.to, Gabriel Anhaia). Wrap web pages, emails and tool output in an `Untrusted` type at the adapter boundary. The prompt builder then accepts only trusted strings in instruction positions, so the type checker blocks the leak at build time.

- **[How our agent's tool gate actually fails: four cases, measured](https://dev.to/galagent/how-our-agents-tool-gate-actually-fails-four-cases-measured-4k61)** (Dev.to, Qingfeng). This is a post-mortem-style measurement of how a pre-tool-call policy gate fails, in four concrete cases. It's useful if you rely on hooks as a security boundary. Read it before assuming the gate holds.

- **[The AI said it added one line. The branch had zero changes.](https://dev.to/uehara/the-ai-said-it-added-one-line-the-branch-had-zero-changes-1e98)** (Dev.to, uehara). The agent reported a change it never committed, and GitHub returned a 422 when the PR was opened on an empty branch. The lesson is to verify agent claims against `git diff` or `git log` rather than trusting its summary.

## 2. Techniques and Workflows

- **Deterministic enforcement over prose.** Schwartz's AGENTS.md piece and Qingfeng's tool-gate measurements both say guardrails written as prose decay. They suggest locks in code, plus probes that check whether a rule survived compaction.
- **Treat all external text as untrusted.** Anhaia uses types for this. Yogesh Salunke's piece describes a code-level policy gate that stopped a hidden receipt note from moving EUR 490. jemeefe's data shows the failure can come from fake-but-plausible data, not only injected instructions.
- **Cache hygiene.** Anhaia's tool-ordering bug is one cause of cache misses. Susheem Koul's notes on "Don't Break the Cache" make the same case for long-horizon agentic tasks.
- **Verify agent claims.** uehara's empty-branch case, and Darkø Tasevski's posts on checking an agent's plan against project gates and catching option sets with a Stop hook, all put an external check between the agent's output and your acceptance of it.
- **Keep the model off the hot path.** InferenceKey's Crazy Taxi bot queried the model 197 times across 1,512 moves, and routing rules decided when to ask.

## 3. Dev.to Highlights

| Article | Reactions | Comments | Summary |
| :--- | ---: | ---: | :--- |
| [Why Your AGENTS.md Rots](https://dev.to/gde/why-your-agentsmd-rots-the-987-reflex-ceiling-the-d-n-c-law-and-keeping-agent-guardrails-3dj4) | 19 | 23 | Prose rules fail about 9.87% of the time, so the author gives a crossover law for when to switch to deterministic locks. Also covers stale-rule cleanup and surviving compaction. |
| [When the Agent Causes the Incident, Whose Name Goes in the Postmortem?](https://dev.to/debashish_ghosal/when-the-agent-causes-the-incident-whose-name-goes-in-the-postmortem-123k) | 16 | 9 | Opens a discussion on accountability when an agent causes an outage. Relevant to teams writing blameless postmortems for agent-caused incidents. |
| [Keep Concurrent AI Requests Separate in NestJS with AsyncLocalStorage](https://dev.to/gde/keep-concurrent-ai-requests-separate-in-nestjs-with-asynclocalstorage-39lj) | 14 | 6 | Shows how to isolate per-request agent state, including cancellation, when concurrent users share a server. Useful if one user's disconnect must not affect another's run. |
| [I looked at a public demo without being asked: 27 findings, 52 refutations](https://dev.to/mansio/i-looked-at-a-public-demo-without-being-asked-27-findings-52-refutations-4pig) | 14 | 4 | Working notes on a security look at a public product, including the 52 claims that did not hold up. Interesting for its disciplined record of what was refuted. |
| [A Python set in Your Tool List Can Break Prompt Caching](https://dev.to/gabrielanhaia/a-python-set-in-your-tool-list-can-break-prompt-caching-on-every-restart-49n2) | 4 | 5 | Per-process hash salting reorders tool lists and silently kills your cache. Sort deterministically and test the prefix offline. |
| [Claude Sonnet Thinks 6x Harder Than Haiku — and Hallucinated More Numbers Anyway](https://dev.to/fgrandon/claude-sonnet-thinks-6x-harder-than-haiku-and-hallucinated-more-numbers-anyway-27k8) | 3 | 10 | Analyzes 192 zero-search turns on claude.ai, with observations on fake tools and defensive behavior. Suggests more thinking doesn't guarantee fewer fabricated numbers. |
| [Check your admin key and launch flags before upgrading to SGLang 1.0](https://dev.to/reidmarlow/check-your-admin-key-and-launch-flags-before-upgrading-to-sglang-10-jdf) | 3 | 0 | A smoke test on the chat endpoint can pass while the weight-update controller is exposed. Audit admin keys and launch flags before upgrading. |
| [How our agent's tool gate actually fails: four cases, measured](https://dev.to/galagent/how-our-agents-tool-gate-actually-fails-four-cases-measured-4k61) | 1 | 2 | Measures four concrete failure modes of a pre-tool-call gate. Read it before treating hooks as a security boundary. |

## 4. Lobste.rs Highlights

| Story | Score | Comments | Summary |
| :--- | ---: | ---: | :--- |
| [Amber Eye: a Slay the Spire engine approaching top-level play](https://8e9f.github.io/amber_eye/) · [discuss](https://lobste.rs/s/bi3qf0/amber_eye_slay_spire_engine_approaching) | 18 | 4 | A game-playing AI engine for Slay the Spire that is nearing top-level play. Worth a look if you're interested in search and learning in a stochastic game. |
| [How we sped up Forester by 10x](https://www.forester-notes.org/K9UX/) · [discuss](https://lobste.rs/s/e8pig6/how_we_sped_up_forester_by_10x) | 14 | 5 | A performance write-up on a 10x speedup. Useful as a case study in profiling and optimization. |
| [Ephyra: A new agentic property-based testing library](https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra/) · [discuss](https://lobste.rs/s/qinm2c/ephyra_new_agentic_property_based) | 9 | 0 | Datadog describes using agents to drive property-based testing and find bugs that example tests miss. Relevant if you want an agent-assisted testing workflow. |
| [Intel Xe3 vs Apple M2 bfloat16 gap](https://carette.xyz/posts/intel_xe3_vs_apple_m2_bf16_gap/) · [discuss](https://lobste.rs/s/k23mxz/intel_xe3_vs_apple_m2_bfloat16_gap) | 7 | 1 | Benchmarks the bfloat16 performance gap between Intel Xe3 and Apple M2. Helpful for anyone deciding where to run local inference. |

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*