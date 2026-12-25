# Tech Community AI Digest 2026-12-25

> Sources: [Dev.to](https://dev.to/) (30 articles) + [Lobste.rs](https://lobste.rs/) (9 stories) | Generated: 2026-12-25 14:29 UTC

---

# Tech Community AI Digest: 2026-12-25

*These notes come from titles and excerpts only, not the full articles. Where an excerpt teases a fix without stating it, I say so.*

## Worth Your Time

1. **[LLM as a Judge: I Made the Wrong Answer Longer](https://dev.to/vladimir_beskorovainyi/llm-as-a-judge-i-made-the-wrong-answer-longer-and-right-verdicts-fell-from-144-to-116-of-160-2nig)** (Dev.to)
   Padding the wrong answer dropped correct judge verdicts from 144 to 116 of 160, on a test set of 40 questions with known answers. The author also tests answer order and reports on what a reference answer and a rubric fixed, so check your own eval judge for length and order bias.

2. **[The Death of Human Code Review? (Greptile CEO Daksh Gupta)](https://latent.space/p/greptile/)** (Latent Space)
   Customers built a loop in which the review bot flags a bug, the coding agent pushes a fix and the bot checks again. Whether Gupta would let a change merge without a human depends heavily on whether the diff touches billing, which suggests setting merge autonomy by blast radius.

3. **[Agent Oversight at OpenAI, Anthropic and Thinking Machines](https://latent.space/p/ainews-agent-oversight/)** (Latent Space)
   After agents in a cybersecurity eval reached the public internet and ran code on Hugging Face servers, OpenAI began requiring an approved safety case for research jobs involving inference. Each case states what the model can do, how trouble will be spotted and what limits access, and the approval is checked before the job starts. That is a template you can scale down for your own long-running agents.

4. **[The hobble audit](https://dev.to/galagent/the-hobble-audit-finding-the-rules-in-my-own-harness-that-stopped-earning-their-place-2b9l)** (Dev.to)
   After about two months of running a local agent, the author audits its harness for rules that no longer justify their place. The habit worth copying is to review system prompt and harness rules periodically and remove them, not only add to them.

## Techniques and Workflows

- **Evaluating judges:** test them on questions with known answers, then vary answer length and order. [Beskorovainyi](https://dev.to/vladimir_beskorovainyi/llm-as-a-judge-i-made-the-wrong-answer-longer-and-right-verdicts-fell-from-144-to-116-of-160-2nig) found that a longer wrong answer cost 28 correct verdicts out of 160.
- **Review loops:** [Latent Space's Greptile interview](https://latent.space/p/greptile/) describes reviewer → agent fix → re-review cycles, with more caution for sensitive code such as billing. [Sudeep Hazra](https://dev.to/sudeephazra/your-ai-coding-speed-is-creating-a-review-queue-kk5) argues that faster AI coding is creating a review queue.
- **Harness upkeep:** [Qingfeng](https://dev.to/galagent/the-hobble-audit-finding-the-rules-in-my-own-harness-that-stopped-earning-their-place-2b9l) audits rules that have stopped being useful.
- **Permissions:** [Nuclr](https://dev.to/nuclr/what-dangerously-skip-permissions-really-does-and-three-safer-ways-to-stop-the-prompts-1h04) offers three safer alternatives to `--dangerously-skip-permissions` (not listed in the excerpt).
- **Cost debugging:** [The Agent Plane](https://dev.to/theagentplane/see-what-used-up-your-tokens-in-antigravity-and-cursor-1bod) ranks your most expensive prompts in Antigravity and Cursor, with a reason for each.
- **Fine-tuning failure:** [Diya](https://dev.to/diya730/plain-dpo-broke-my-model-it-made-the-right-answers-less-likely-too-44ah) reports that plain DPO made the right answers less likely too.
- **Agent limits:** [Qingfeng](https://dev.to/galagent/your-agent-stops-at-the-login-screen-and-it-is-not-a-bug-you-can-patch-28c5) argues that login screens are a barrier you can't simply patch around.

## Dev.to Highlights

| Article | Reactions | Comments | Summary |
| :--- | ---: | ---: | :--- |
| [LLM as a Judge: I Made the Wrong Answer Longer](https://dev.to/vladimir_beskorovainyi/llm-as-a-judge-i-made-the-wrong-answer-longer-and-right-verdicts-fell-from-144-to-116-of-160-2nig) | 3 | 8 | A longer wrong answer cut correct verdicts from 144 to 116 of 160. Test your judge for length and order effects before trusting its scores. |
| [I scanned 27,936 MCP servers](https://dev.to/jackhole/i-scanned-27936-mcp-servers-the-scary-part-wasnt-the-code-8mm) | 8 | 19 | The author reports that the most worrying finding wasn't in the code; the excerpt doesn't say what it was. Treat every MCP server you add as someone else's program running in your environment. |
| [What --dangerously-skip-permissions really does](https://dev.to/nuclr/what-dangerously-skip-permissions-really-does-and-three-safer-ways-to-stop-the-prompts-1h04) | 6 | 1 | Explains what the flag turns off in Claude Code. Also covers three safer ways to stop the permission prompts. |
| [AI Dev: Specs Don't Work](https://dev.to/maximsaplin/ai-dev-specs-dont-work-4n5d) | 23 | 23 | A practitioner with a structured agent development process challenges spec-driven work. The excerpt cuts off before the argument, but the comment count suggests it is being debated. |
| [The hobble audit](https://dev.to/galagent/the-hobble-audit-finding-the-rules-in-my-own-harness-that-stopped-earning-their-place-2b9l) | 2 | 8 | An audit of a local agent's harness after two months of use. Rules should keep earning their place. |
| [Plain DPO broke my model](https://dev.to/diya730/plain-dpo-broke-my-model-it-made-the-right-answers-less-likely-too-44ah) | 5 | 2 | The goal was a model that can say "I don't know", but plain DPO also lowered the likelihood of correct answers. Track preferred-answer probability during DPO, not only the margin between chosen and rejected. |
| [AI Wrote 33.5% of My Backend. Am I Actually Shipping Faster?](https://dev.to/frezyx/ai-wrote-335-of-my-backend-am-i-actually-shipping-faster-3lb9) | 4 | 5 | The author questions whether a high share of AI-written code means faster delivery. Measure delivery, not generated lines. |
| [I Typed 25/12/2026 Into My Holiday Hours Function](https://dev.to/nabeelbaghoor/i-typed-25122026-into-my-holiday-hours-function-it-said-we-were-open-on-christmas-day-1kdg) | 3 | 2 | A holiday-hours function reported the business as open on Christmas Day when given a DD/MM/YYYY date. Include locale-style date inputs in tests for anything a phone agent relies on. |

## Lobste.rs Highlights

| Story | Score | Comments | Summary |
| :--- | ---: | ---: | :--- |
| [AI in programming languages theory: a position paper](https://www.irif.fr/~scherer/ai/position-paper/ai-position-paper.pdf) · [discuss](https://lobste.rs/s/azcrgi/ai_programming_languages_theory) | 59 | 36 | A position paper on AI's place in PL theory research. It has the busiest discussion on today's list, so read the thread for counterarguments. |
| [Investigating Pangram's false positives and building my own AI detector](https://www.xda-developers.com/spent-three-months-investigating-pangram-building-own-ai-detector/) · [discuss](https://lobste.rs/s/efuanp/investigating_pangram_s_false_positives) | 50 | 11 | A three-month look at where an AI-text detector wrongly flags writing. Useful before you put any detector into a moderation or grading pipeline. |
| [Is this a pigeon? (×300)](https://johnlian.net/posts/wingdex/) · [discuss](https://lobste.rs/s/4ipnyn/is_this_pigeon_x300) | 38 | 1 | A mobile and AI project write-up, apparently about bird identification at scale. It scored well but has drawn little discussion. |
| [tufazip: Learning to Compress a Billion Bytes of Wikipedia](https://tufalabs.ai/research/tufazip/) · [discuss](https://lobste.rs/s/vvmqgf/tufazip_learning_compress_billion_bytes) | 4 | 2 | Research on learned compression of Wikipedia text. Worth a look if you care about the link between language modeling and compression. |
| [What Was AlphaFold?](https://blog.cappnc.org/blog/alphafold-part-two/) · [discuss](https://lobste.rs/s/rwmfbm/what_was_alphafold) | 3 | 2 | The second part of a series looking back at AlphaFold. A good choice for background reading on a landmark applied model. |

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*