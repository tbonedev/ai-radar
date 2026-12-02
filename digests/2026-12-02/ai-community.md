# Tech Community AI Digest 2026-12-02

> Sources: [Dev.to](https://dev.to/) (30 articles) + [Lobste.rs](https://lobste.rs/) (5 stories) | Generated: 2026-12-02 03:53 UTC

---

# Tech Community AI Digest — 2026-12-02

## 1. Worth Your Time

- **[How we made an AI workflow 100x cheaper and 27% faster: we stopped asking an LLM to decide](https://dev.to/anis_meziani_52aab42304a8/how-we-made-an-ai-workflow-100x-cheaper-and-27-faster-we-stopped-asking-an-llm-to-decide-k7i)** (Dev.to, 48 comments). They processed 3,500 supplier emails a week and checked 800 order acknowledgements line by line against an on-prem ERP. They replaced LLM decision steps with deterministic logic. The result was about 100x lower cost and 27% faster. The LLMs had also been unable to say when they were unsure. Ask of each LLM call whether it is deciding something that code could decide.

- **[Your Agent Answers the First Thing It Looks At. 98.7% of the Time.](https://dev.to/aheadkit/your-agent-answers-the-first-thing-it-looks-at-987-of-the-time-2am8)** (Dev.to). In 227 of 230 runs, the agent answered the first issue it looked at, so it never surveyed the whole input. This is a failure mode you can test for. Run your agent repeatedly on inputs with several candidate issues and count which one it picks first.

- **[Our support prompt said never tell people to open a ticket, and 9 of its 21 recorded answers did](https://dev.to/daniel_pertu/our-support-prompt-said-never-tell-people-to-open-a-ticket-and-9-of-its-21-recorded-answers-did-1299)** (Dev.to). A prose instruction to avoid a phrase failed in 9 of 21 recorded answers. Constraining the model to a closed list of actions fixed it. A 14-case replay script keeps the behavior from regressing.

- **[The model was not the dangerous part: four near misses from an inbox agent](https://dev.to/anishisbusy/the-model-was-not-the-dangerous-part-four-near-misses-from-an-inbox-agent-4ffg)** (Dev.to). The agent nearly answered its own emails every 15 seconds, indefinitely, and nothing in the logs flagged it. The lesson is that loop and self-trigger guards belong in the harness. The summary gives four near misses, and this one is the most reusable.

- **[Orchestrating Agents: The Judge Can't Be in the Conversation](https://dev.to/pinxiongcn/orchestrating-agents-the-judge-cant-be-in-the-conversation-2g6m)** (Dev.to). The argument is that approval gates should be model-free checks outside the conversation. A Bedrock Guardrail decides before the model call, and a gate names both records when they disagree. Six experiments are reported. Model prose leaves no record a reviewer can read later.

- **[One Unprotected AI Endpoint Can Drain Your Startup's API Budget Overnight](https://dev.to/startupcafe/one-unprotected-ai-endpoint-can-drain-your-startups-api-budget-overnight-nhj)** (Dev.to). Request-count rate limiting misses LLM endpoints, because cost scales with tokens and not with requests. The author shows a 10-request test that exposes the gap and proposes a 4-step defense that caps spend.

## 2. Techniques and Workflows

Today's theme was moving control out of the model and into the harness.

- **Deterministic first.** Anis Meziani replaced LLM decisions with deterministic logic and cut cost about 100x. Daniel Pertu got a closed action list to work where the prose rule "never say X" did not (9 of 21 answers violated it).
- **Judge outside the loop.** Pin Xiong argues that gates must be model-free so a reviewer can audit them later.
- **Failure modes to test for.** AheadKit measured first-item anchoring at 98.7% (227 of 230 runs). Anish Kumar's inbox agent nearly triggered itself in a loop with no log signal.
- **Cost controls.** John's piece says to cap spend by tokens, not by request count.
- **Model tiering.** Heinrich Neb ran five file-reading agents on his most expensive model and then downgraded them. Details are thin in the excerpt.
- **Fewer tokens.** Vivek Shetye claims up to 77% fewer tokens from Claude Code's code mode. The claim is unverified from the excerpt.
- **Cross-model handoffs.** Kento IKEDA recommends handoff notes that keep guesses from turning into facts when Claude plans and Codex builds.

## 3. Dev.to Highlights

| Article | Reactions | Comments | Summary |
| :--- | ---: | ---: | :--- |
| [How we made an AI workflow 100x cheaper and 27% faster: we stopped asking an LLM to decide](https://dev.to/anis_meziani_52aab42304a8/how-we-made-an-ai-workflow-100x-cheaper-and-27-faster-we-stopped-asking-an-llm-to-decide-k7i) | 31 | 48 | Replacing LLM decisions with deterministic logic made a supplier-email workflow about 100x cheaper and 27% faster. It also covers the problems they hit along the way. |
| [One Unprotected AI Endpoint Can Drain Your Startup's API Budget Overnight](https://dev.to/startupcafe/one-unprotected-ai-endpoint-can-drain-your-startups-api-budget-overnight-nhj) | 32 | 12 | Request-based rate limiting fails for LLM endpoints. A 10-request test shows the gap, and a 4-step defense caps costs. |
| [A Practical Guide to Engineering with AI Agents](https://dev.to/javz/a-practical-guide-to-engineering-with-ai-agents-442j) | 29 | 30 | A working engineer describes how their job has changed over five years and how they work with agents. The 30 comments suggest active debate. |
| [Your Agent Answers the First Thing It Looks At. 98.7% of the Time.](https://dev.to/aheadkit/your-agent-answers-the-first-thing-it-looks-at-987-of-the-time-2am8) | 5 | 9 | In 227 of 230 runs the agent answered the first issue it saw. Test your own agents for this anchoring. |
| [The model was not the dangerous part: four near misses from an inbox agent](https://dev.to/anishisbusy/the-model-was-not-the-dangerous-part-four-near-misses-from-an-inbox-agent-4ffg) | 5 | 3 | An inbox agent nearly replied to its own emails every 15 seconds with no log signal. The risk sits in the harness, not the model. |
| [Our support prompt said never tell people to open a ticket, and 9 of its 21 recorded answers did](https://dev.to/daniel_pertu/our-support-prompt-said-never-tell-people-to-open-a-ticket-and-9-of-its-21-recorded-answers-did-1299) | 1 | 0 | A prose prohibition failed, and a closed list of actions worked. A 14-case replay script guards against regressions. |
| [Orchestrating Agents: The Judge Can't Be in the Conversation](https://dev.to/pinxiongcn/orchestrating-agents-the-judge-cant-be-in-the-conversation-2g6m) | 2 | 2 | Approval gates should be model-free and sit outside the conversation. Six experiments show why model prose is not auditable. |
| [Handoff notes between AIs: keep guesses from turning into facts when Claude plans and Codex builds](https://dev.to/aws-builders/handoff-notes-between-ais-keep-guesses-from-turning-into-facts-when-claude-plans-and-codex-builds-21lb) | 2 | 0 | Structured handoff notes stop a planning model's guesses from being treated as facts by the building model. Useful if you chain tools. |

## 4. Lobste.rs Highlights

| Story | Score | Comments | Summary |
| :--- | ---: | ---: | :--- |
| [FizzBuzz at the Frontier: Humans Need Not Apply](https://kirancodes.me/posts/log-fizzbuzz-frontier.html) · [discuss](https://lobste.rs/s/gvpcsn/fizzbuzz_at_frontier_humans_need_not) | 2 | 0 | Tagged AI, formal methods and performance. It looks like a hands-on test of frontier models on an optimization task, though the excerpt gives no detail. |
| [An Introduction to Probabilistic Programming (2021)](https://arxiv.org/abs/1809.10756) · [discuss](https://lobste.rs/s/qtjgym/introduction_probabilistic) | 4 | 2 | A survey-style introduction to probabilistic programming. It is useful background for reasoning about uncertainty in models. |
| [The Agent Use of Agent Beings: Agent Cybernetics Is the Missing Science of Foundation Agents](https://arxiv.org/html/2605.10754) · [discuss](https://lobste.rs/s/4mt9fz/agent_use_agent_beings_agent_cybernetics) | 0 | 0 | A theory paper arguing that foundation agents need a cybernetics framing. It is conceptual and has no discussion yet, so treat it as optional reading. |

Other Lobste.rs stories, "Donkey Sentences and ML Modules" and the ANF construction post, are programming-language theory with an "ml" tag meaning the ML language family. They are not about machine learning.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*