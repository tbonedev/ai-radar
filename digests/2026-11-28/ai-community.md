# Tech Community AI Digest 2026-11-28

> Sources: [Dev.to](https://dev.to/) (30 articles) + [Lobste.rs](https://lobste.rs/) (4 stories) | Generated: 2026-11-28 15:56 UTC

---

# Tech Community AI Digest — 2026-11-28

## 1. Worth Your Time

- **[I Burned 2 Weeks And 50 Hours Of Free GPU To Make A Model Worse](https://dev.to/sumama-jameel/i-burned-2-weeks-and-50-hours-of-free-gpu-to-make-a-model-worse-po0)** (Dev.to). This is a fine-tuning post-mortem. HumanEval dropped from 55.5% to 40.2% after training. The lesson is to run the benchmark before and after every training run, and to treat a regression as a data-quality signal first.

- **[My agent passed every check I wrote. The product manager said it solved the wrong problem.](https://dev.to/kartik-nvjk/my-agent-passed-every-check-i-wrote-the-product-manager-said-it-solved-the-wrong-problem-3hp7)** (Dev.to). A support agent looked up the order and checked shipping, and it passed all the author's checks. It still answered the wrong question. Checks written by the builder encode the builder's assumptions, so have someone who owns the problem write or review the success criteria.

- **[Give me 5 minutes per test and I'll show you if it can fail](https://dev.to/heinrichneb/my-ai-wrote-a-safety-check-it-stayed-green-without-the-feature-1749)** (Dev.to). An AI-written safety check stayed green even with the feature removed. Before trusting an AI-generated test, disable the feature it guards and confirm the test goes red.

- **[I measured the context cost of 13,658 live MCP servers](https://dev.to/serverdex/i-measured-the-context-cost-of-13658-live-mcp-servers-most-are-cheap-a-few-eat-your-whole-window-3kp0)** (Dev.to). Every connected MCP server spends tokens on its tool definitions before you ask it anything. Most servers are cheap, but a few take up most of the context window. Audit the servers you load by token cost, and drop the heavy ones you rarely use.

- **[6 Agent Failure Modes We Keep Hitting in Production](https://dev.to/jk576/6-agent-failure-modes-we-keep-hitting-in-production-and-how-we-handle-them-2a27)** (Dev.to). One agent ran for four and a half hours before anyone looked closely at what it was doing. The post catalogs six production failure modes and the mitigations the team uses. It has 10 comments, the most of any practitioner post here. Its takeaway is to add run-time and progress watchdogs instead of trusting a long-running agent to stop itself.

- **[Zero Repeat Regressions: The Golden Metric](https://dev.to/gde/zero-repeat-regressions-the-golden-metric-the-future-of-agentic-trust-4857)** (Dev.to). The author opens a 375-ticket empirical ledger, including what broke. They argue for a 4-Layer Verification Stack and for tracking whether a fixed bug ever comes back. Their cost model is Boehm's $1 : $500 : $25,000 defect curve, applied to tokens.

## 2. Techniques and Workflows

Verification was the common thread today. Three Dev.to posts reach the same conclusion from different angles. Builder-written checks miss the real requirement (Kartik), AI-written tests can pass without exercising the feature (Heinrich Neb), and "code got cheap, verification didn't" (Neilton Rocha). The practical response is to mutate the code to see whether the test fails, and to have a domain owner define what counts as success.

On harness design, the MCP context-cost measurement (Andrei) argues for treating tool definitions as a token budget. The production failure-mode post (James Kwok) adds that long-running agents need external stop conditions. Latent Space's coding-data-market episode says useful training tasks sit just ahead of current model ability, and that a verifier which scores the result is what makes a task usable. Tasks made too hard "become evals".

On what failed, Sumama-Jameel's fine-tune lowered HumanEval by 15 points. The post is worth reading as a debugging record. On cost, the Ollama-with-Claude-Code walkthrough (Gabriel Anhaia) covers mapping model tiers and fixing the context window for local runs.

## 3. Dev.to Highlights

| Article | Reactions | Comments | Summary |
| :--- | ---: | ---: | :--- |
| [Zero Repeat Regressions: The Golden Metric & The Future of Agentic Trust](https://dev.to/gde/zero-repeat-regressions-the-golden-metric-the-future-of-agentic-trust-4857) | 14 | 16 | Presents a 375-ticket ledger and a 4-Layer Verification Stack for shipping agent-written code. Proposes tracking repeat regressions as the key trust metric. |
| [I Thought AI Was Saving Me Time. My Git Log Says Otherwise](https://dev.to/debashish_ghosal/i-thought-ai-was-saving-me-time-my-git-log-says-otherwise-1moc) | 11 | 6 | The author found that AI sped up each task but changed when they worked. Check your own commit timestamps before assuming a net productivity gain. |
| [Thinking on Constrained Deployments: Gemma E4B on 4GB 1650](https://dev.to/gde/thinking-on-constrained-deployments-gemma-e4b-on-4gb-1650-2cc6) | 8 | 4 | Gemma 4 E4B on a 4 GB card matched 8 GB-card answers in 15 of 16 settings, at 1.59x the time. The drafter nearly doubles speed, while thinking mode doubles the time. |
| [I Burned 2 Weeks And 50 Hours Of Free GPU To Make A Model Worse](https://dev.to/sumama-jameel/i-burned-2-weeks-and-50-hours-of-free-gpu-to-make-a-model-worse-po0) | 7 | 2 | A fine-tune cut HumanEval from 55.5% to 40.2%. Useful as a record of how to catch and diagnose a regression. |
| [My agent passed every check I wrote...](https://dev.to/kartik-nvjk/my-agent-passed-every-check-i-wrote-the-product-manager-said-it-solved-the-wrong-problem-3hp7) | 7 | 4 | Self-written evals missed that the agent solved the wrong problem. Get a product owner to define the success criteria. |
| [I measured the context cost of 13,658 live MCP servers](https://dev.to/serverdex/i-measured-the-context-cost-of-13658-live-mcp-servers-most-are-cheap-a-few-eat-your-whole-window-3kp0) | 5 | 5 | Most MCP servers cost little context, but a few use most of the window. Audit the servers you connect by token cost. |
| [I rented an H100 to find out what a shared API was hiding](https://dev.to/kingkonsole/i-rented-an-h100-to-find-out-what-a-shared-api-was-hiding-1afh) | 2 | 2 | A $13.80 exercise comparing self-hosted inference with a shared API. It's a cheap way to see what the API abstracts away. |
| [6 Agent Failure Modes We Keep Hitting in Production](https://dev.to/jk576/6-agent-failure-modes-we-keep-hitting-in-production-and-how-we-handle-them-2a27) | 2 | 10 | Describes an agent that ran for 4.5 hours unnoticed, plus five other failure modes. Lists the handling the team uses for each. |

## 4. Lobste.rs Highlights

| Story | Score | Comments | Summary |
| :--- | ---: | ---: | :--- |
| [The need for a formally verifiable mainstream programming language](https://blainehansen.me/post/mainstream-verifiable-language/) · [discuss](https://lobste.rs/s/byfdgn/need_for_formally_verifiable_mainstream) | 26 | 26 | Argues that formal verification matters more as AI writes more code. It connects to today's Dev.to theme that verification is the bottleneck. |
| [Matrix Multiplication is Θ(n^2.25)](https://raw.githubusercontent.com/openai/math/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf) · [discuss](https://lobste.rs/s/kn0pmh/matrix_multiplication_is_n_2_25) | 6 | 10 | An OpenAI preprint claims the square matrix multiplication exponent is exactly 9/4. The discussion is about whether to trust AI-assisted proofs, and the Lean formalization is the thing to check. |
| [Flat/non-higher-order construction of ANF via mutable holes](https://blueberrywren.dev/blog/anf-mutable/) · [discuss](https://lobste.rs/s/n0itvf/flat_non_higher_order_construction_anf) | 7 | 0 | A compiler-technique post on building ANF without higher-order functions. It's only loosely AI-related and has no discussion yet. |

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*