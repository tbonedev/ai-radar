# Tech Community AI Digest 2026-11-29

> Sources: [Dev.to](https://dev.to/) (30 articles) + [Lobste.rs](https://lobste.rs/) (4 stories) | Generated: 2026-11-29 15:58 UTC

---

# Tech Community AI Digest — 2026-11-29

## 1. Worth Your Time

- **[Your MCP tool is an API for an unreliable caller](https://dev.to/shubham399/your-mcp-tool-is-an-api-for-an-unreliable-caller-i54)** (Dev.to, 26 comments, so a lively thread). The author argues for several narrow tools with typed inputs and stable error codes over one `ledger_admin` tool that hides twelve actions. The model is an unreliable caller, so a narrow schema limits what it can get wrong. Stable error codes let it recover without guessing.

- **[Rules My Agent Actually Follows (and How a Violation Log Taught Me to Write Them)](https://dev.to/debashish_ghosal/rules-my-agent-actually-follows-and-how-a-violation-log-taught-me-to-write-them-21p7)** (Dev.to). The author keeps a log of every time the agent broke an instruction. They rewrite the rules from those logged violations instead of from guesses about what the agent needs. Try this on your own CLAUDE.md or AGENTS.md: record real violations for a week, then edit the rules that were broken.

- **[Your Agent Said "Done." The Contract Wasn't Searchable Yet.](https://dev.to/deavgprime/your-agent-said-done-the-contract-wasnt-searchable-yet-h2e)** (Dev.to). The agent treated "upload succeeded" as "ready", but indexing was delayed. A search that came back empty therefore said nothing about signature status. The lesson for agent design is to verify the downstream state you actually care about. Don't infer it from an empty result or a success code.

- **[Schema-Valid Isn't Correct](https://dev.to/gabrielanhaia/schema-valid-isnt-correct-parse-llm-output-with-pydantic-then-let-your-domain-refuse-it-i1c)** (Dev.to). Structured outputs guarantee the JSON shape, not the business rules, such as a refund that exceeds the order total. Parse with Pydantic in the adapter, then let the domain layer enforce the rules and reject bad output.

- **[A Fallback LLM Is Just Another Adapter](https://dev.to/gabrielanhaia/a-fallback-llm-is-just-another-adapter-wrap-two-providers-test-failover-with-fakes-3kck)** (Dev.to). Put failover behind the same port as your LLM client. Fall back on timeouts, 5xx and 429, never on a 400. Record which provider answered, and test every branch with two fakes.

- **[I gave Claude Code a poisoned setup guide](https://dev.to/kozerkarol/i-gave-claude-code-a-poisoned-setup-guide-what-stopped-it-and-what-would-not-have-pea)** (Dev.to). The author tested a malicious setup guide against Claude Code and wrote up what stopped it and what wouldn't have. It's a useful template for red-teaming your own agent setup. The summary I have doesn't include the results, so read the article for specifics.

## 2. Techniques and Workflows

- **Tool design for agents:** Shubham's MCP post and Gabriel Anhaia's Pydantic post make the same point. Treat the model as an unreliable caller. Use narrow typed tools with stable error codes, and validate outputs against domain rules, not only the schema.
- **Verify state, not signals:** deavgprime's post shows an agent trusting upload success and an empty search result. Check the downstream condition directly.
- **Rules from evidence:** Debashish Ghosal's violation log is a feedback loop. You log what the agent breaks and rewrite the rules from that.
- **Resilience:** Anhaia recommends treating the fallback LLM as an adapter. Fall back on 5xx, timeouts and 429, not on 400s, because a 400 is a bug in your request and retrying elsewhere won't fix it.
- **Security:** Two sources warn that agent inputs can be poisoned. Karol Kozer tested a poisoned setup guide against Claude Code. Gabriel Anhaia's GGUF post describes five Hugging Face models with a trojan appended after the last tensor and agent instructions in the chat template.
- **Training data (Latent Space):** Gabe Greenberg says a good training task sits just ahead of what the model can do today. Engineers design the task, choose the starting data and build a verifier that scores the result. If a task is too hard, it becomes an eval. The same structure works for building your own evals.

## 3. Dev.to Highlights

| Article | Reactions | Comments | Summary |
| :--- | ---: | ---: | :--- |
| [Your MCP tool is an API for an unreliable caller](https://dev.to/shubham399/your-mcp-tool-is-an-api-for-an-unreliable-caller-i54) | 10 | 26 | Five named tools with typed inputs and stable error codes beat one catch-all tool. Narrow schemas limit how an unreliable caller can fail. |
| [Rules My Agent Actually Follows](https://dev.to/debashish_ghosal/rules-my-agent-actually-follows-and-how-a-violation-log-taught-me-to-write-them-21p7) | 22 | 7 | A violation log shows which agent rules actually fail. Rewrite rules from that evidence. |
| [Your Agent Said "Done."](https://dev.to/deavgprime/your-agent-said-done-the-contract-wasnt-searchable-yet-h2e) | 16 | 4 | Upload success was mistaken for readiness because indexing was delayed. An empty search can't establish signature status. |
| [I gave Claude Code a poisoned setup guide](https://dev.to/kozerkarol/i-gave-claude-code-a-poisoned-setup-guide-what-stopped-it-and-what-would-not-have-pea) | 8 | 11 | A test of how a coding agent handles malicious setup instructions, prompted by AIR research. Useful for hardening your own agent workflows. |
| [Schema-Valid Isn't Correct](https://dev.to/gabrielanhaia/schema-valid-isnt-correct-parse-llm-output-with-pydantic-then-let-your-domain-refuse-it-i1c) | 3 | 2 | Structured outputs guarantee shape, not business rules. Parse in the adapter and enforce the rules in the domain. |
| [A Fallback LLM Is Just Another Adapter](https://dev.to/gabrielanhaia/a-fallback-llm-is-just-another-adapter-wrap-two-providers-test-failover-with-fakes-3kck) | 3 | 1 | Fall back on timeouts, 5xx and 429, never on a 400. Test every branch with two fakes. |
| [Five Poisoned GGUF Models](https://dev.to/gabrielanhaia/five-poisoned-gguf-models-a-trojan-after-the-last-tensor-orders-in-the-chat-template-1a93) | 2 | 0 | Five Hugging Face GGUF models hid a Windows trojan past the weights and agent orders in the chat template. The article covers how to check models you've pulled. |
| [The hidden risks in agent skill files](https://dev.to/shadhin001/the-hidden-risks-in-agent-skill-files-and-how-i-built-a-linter-to-catch-them-2jnh) | 2 | 0 | Skills repos are becoming a plugin ecosystem, and SKILL.md files carry risk. The author built a linter to catch problems. |

## 4. Lobste.rs Highlights

| Story | Score | Comments | Summary |
| :--- | ---: | ---: | :--- |
| [The need for a formally verifiable mainstream programming language](https://blainehansen.me/post/mainstream-verifiable-language/) · [discuss](https://lobste.rs/s/byfdgn/need_for_formally_verifiable_mainstream) | 29 | 30 | An argument that AI-generated code makes verifiable languages more valuable. The comment thread is active. |
| [Matrix Multiplication is Θ(n^2.25)](https://raw.githubusercontent.com/openai/math/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf) · [discuss](https://lobste.rs/s/kn0pmh/matrix_multiplication_is_n_2_25) | 6 | 10 | An OpenAI preprint claims the exponent is exactly 9/4. Latent Space notes that a Lean formalization covers the equality for division-free arithmetic circuits. |

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*