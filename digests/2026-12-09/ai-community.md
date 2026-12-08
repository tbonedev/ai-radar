# Tech Community AI Digest 2026-12-09

> Sources: [Dev.to](https://dev.to/) (30 articles) + [Lobste.rs](https://lobste.rs/) (8 stories) | Generated: 2026-12-08 19:16 UTC

---

# Tech Community AI Digest — 2026-12-09

## 1. Worth Your Time

- **[My agent had a tool for saying what it couldn't do. In 28 runs, it called it once.](https://dev.to/pierrelaurentmedori/my-agent-had-a-tool-for-saying-what-it-couldnt-do-in-28-runs-it-called-it-once-3k1l)** (Dev.to). A local-model agent filled gaps silently and invoked its "I can't" tool only 1 time in 28 runs. What changed its behavior was having tools return facts (what was actually found or not found) rather than adding more instructions. Try it: make tool outputs carry explicit "not found / partial" evidence.

- **[Your agent passed every check — because your checks never ran](https://dev.to/tokenlat/your-agent-passed-every-check-because-your-checks-never-ran-3pi9)** (Dev.to). The example is an order agent with a rule that refunds above 500 go to manual review. The checks passed because they never executed, so a green result proved nothing. Add a canary: a case that must fail, and an assertion that each check actually fired.

- **[From 166 MCP tools to 34: where the assistants' mistakes went](https://dev.to/goodbarber/from-166-mcp-tools-to-34-where-the-assistants-mistakes-went-n2l)** (Dev.to). After v2 of their MCP server, they logged 1,661 assistant calls in the first week. They then cut the tool surface from 166 to 34 based on where the errors clustered. Use call logs to find which tools get misused, then merge or remove them.

- **[I benchmarked Claude Code with and without my CLI. It bought correctness, not savings](https://dev.to/jzr-supove/i-benchmarked-claude-code-with-and-without-my-cli-it-bought-correctness-not-savings-5b40)** (Dev.to). For file jobs like "workbook to JSON", a purpose-built CLI improved correctness but did not cut tokens or cost. Justify a tool by error rate, not by expected savings.

- **[Let Local Models Do the Heavy Lifting, Keep Claude for the Thinking: 70 Measured Sessions](https://dev.to/jeethendra_kumar_d59245b5/let-local-models-do-the-heavy-lifting-keep-claude-for-the-thinking-70-measured-sessions-578h)** (Dev.to). A hybrid setup sends big reads and long drafts to local models, with Claude reviewing. Across 70 measured sessions the author reports what failed and what fixed it. The pattern is cheap bulk work plus an expensive reviewer.

- **[Test of 19 LLMs for compliance with AGENTS.md](https://blog.goose.love/posts/agents-md-benchmarks/)** (Lobste.rs). It benchmarks how well 19 models follow AGENTS.md instructions. I couldn't verify the results from the listing alone, but the approach is worth copying: measure instruction compliance on your own repo's rules before trusting them.

## 2. Techniques and Workflows

- **Make tools return evidence.** Medori's agent only admitted gaps once tool results contained facts; a dedicated "I can't" tool was nearly ignored (1 in 28 runs).
- **Verify the verifiers.** TokenLat's post shows checks that silently never ran. Test your evals with known-bad inputs.
- **Shrink the tool surface.** GoodBarber cut 166 MCP tools to 34, guided by real call logs.
- **Justify tooling with correctness.** Yusupov's benchmark found a custom CLI improved correctness but not cost.
- **Tiered models.** Kumar's local-draft, Claude-review split, measured over 70 sessions.
- **Cross-tool context is a manual burden.** Neb (Dev.to) describes being "the cable" between several coding tools on one repo. Freddy Manrique (Dev.to) reports agents forgetting project context each session. Both point to persistent, shared repo-level context files.
- **Local models are uneven across languages.** AikaHub (Dev.to) found Gemma 3 4B and Qwen 27B fine in English but broken in Hungarian, so test in your target language.

## 3. Dev.to Highlights

| Article | Reactions | Comments | Summary |
| :--- | ---: | ---: | :--- |
| [The Third Cup: 30 Seconds to Write, 3 Hours to Debug](https://dev.to/thethirdcup/the-third-cup-30-seconds-to-write-3-hours-to-debug-32om) | 60 | 39 | Argues that generated code is quick to produce but costly to debug once it breaks. A useful counterpoint to "anyone can code now". |
| [What's the One Thing You Never Let AI Touch in Your Codebase?](https://dev.to/harsh2644/whats-the-one-thing-you-never-let-ai-touch-in-your-codebase-ken) | 35 | 33 | A discussion thread on where developers draw hard lines for AI access. Read the comments to calibrate your own boundaries. |
| [Who Tests the Tests? Building an Open Source Test Quality Analyzer](https://dev.to/m4rri4nne/who-tests-the-tests-building-an-open-source-test-quality-analyzer-1hm4) | 45 | 10 | Builds an open source tool that assesses test quality rather than coverage. Relevant as more tests are AI-written. |
| [My agent had a tool for saying what it couldn't do. In 28 runs, it called it once.](https://dev.to/pierrelaurentmedori/my-agent-had-a-tool-for-saying-what-it-couldnt-do-in-28-runs-it-called-it-once-3k1l) | 12 | 6 | Facts returned by tools, not an escape-hatch tool, made the agent admit limits. Concrete and testable. |
| [Your agent passed every check — because your checks never ran](https://dev.to/tokenlat/your-agent-passed-every-check-because-your-checks-never-ran-3pi9) | 10 | 4 | A post-mortem on silent eval failure in a refund-review agent. Add checks that prove the checks ran. |
| [From 166 MCP tools to 34: where the assistants' mistakes went](https://dev.to/goodbarber/from-166-mcp-tools-to-34-where-the-assistants-mistakes-went-n2l) | 5 | 3 | Real usage data (1,661 calls) drove a tool-surface cut. Shows how to use logs to design MCP tools. |
| [I benchmarked Claude Code with and without my CLI. It bought correctness, not savings](https://dev.to/jzr-supove/i-benchmarked-claude-code-with-and-without-my-cli-it-bought-correctness-not-savings-5b40) | 8 | 2 | A measured comparison with an honest negative result on cost. Sets realistic expectations for agent-oriented CLIs. |
| [Let Local Models Do the Heavy Lifting, Keep Claude for the Thinking: 70 Measured Sessions](https://dev.to/jeethendra_kumar_d59245b5/let-local-models-do-the-heavy-lifting-keep-claude-for-the-thinking-70-measured-sessions-578h) | 10 | 5 | A hybrid local plus Claude review workflow with failure notes from 70 sessions. Useful for cost-sensitive setups. |

## 4. Lobste.rs Highlights

| Story | Score | Comments | Summary |
| :--- | ---: | ---: | :--- |
| [Test of 19 LLMs for compliance with AGENTS.md to stop AI-slop](https://blog.goose.love/posts/agents-md-benchmarks/) · [discuss](https://lobste.rs/s/l0g9fr/test_19_llms_for_compliance_with_agents_md) | 0 | 4 | Compares how well 19 models follow AGENTS.md rules. Directly relevant to anyone writing agent instructions. |
| [Ephyra: A new agentic property-based testing library to find the bugs you missed](https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra/) · [discuss](https://lobste.rs/s/qinm2c/ephyra_new_agentic_property_based) | 9 | 0 | Datadog's library uses agents to generate property-based tests. Worth a look as a way to find bugs that example-based tests miss. |
| [Intel Xe3 vs Apple M2 bfloat16 gap](https://carette.xyz/posts/intel_xe3_vs_apple_m2_bf16_gap/) · [discuss](https://lobste.rs/s/k23mxz/intel_xe3_vs_apple_m2_bfloat16_gap) | 23 | 7 | Examines bfloat16 performance differences between the two chips. Useful if you run local inference on either. |
| [How we sped up Forester by 10x](https://www.forester-notes.org/K9UX/) · [discuss](https://lobste.rs/s/e8pig6/how_we_sped_up_forester_by_10x) | 23 | 6 | A performance write-up tagged ml and performance. Read for the optimization approach. |
| [Amber Eye: a Slay the Spire engine approaching top-level play](https://8e9f.github.io/amber_eye/) · [discuss](https://lobste.rs/s/bi3qf0/amber_eye_slay_spire_engine_approaching) | 18 | 4 | A game-playing engine nearing top-level play. Interesting as a search and evaluation case study. |

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*