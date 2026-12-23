# Tech Community AI Digest 2026-12-23

> Sources: [Dev.to](https://dev.to/) (30 articles) + [Lobste.rs](https://lobste.rs/) (9 stories) | Generated: 2026-12-23 14:37 UTC

---

# Tech Community AI Digest: 2026-12-23

*Based on titles and excerpts only; I didn't open the linked pages.*

## Worth Your Time

1. **[Can a Policy Rewrite Keep Every Number and Still Change Who May Book?](https://dev.to/gde/can-a-policy-rewrite-keep-every-number-and-still-change-who-may-book-3ji2)** (Dev.to)
   Room 204, USD 250 and Friday all survived a rewrite that nonetheless changed a traveler's booking permission. If you validate LLM rewrites by matching entities and numbers, add checks for who is allowed to do what.

2. **[Your AI Gift Agent Trusts the Product Page. That's the Vulnerability.](https://dev.to/johnnylemonny/your-ai-gift-agent-trusts-the-product-page-thats-the-vulnerability-5f0o)** (Dev.to)
   A hidden `div` in product data can reach your agent as instructions unless you build a trust boundary between the two. The author describes a 24-line test for it, which is a cheap pattern to copy for any agent that reads web content.

3. **[I dropped a paid API's replies on purpose. Did I pay twice?](https://dev.to/ravi07/i-dropped-a-paid-apis-replies-on-purpose-did-i-pay-twice-24b)** (Dev.to)
   With the same idempotency key, a retry after 240 seconds produced only one charge in total. The excerpt cuts off before the 330-second result, but the method is worth copying: deliberately drop responses and measure how long your provider's deduplication lasts.

4. **[What 35 published AI-written stories taught me](https://dev.to/olegkukharenko/what-35-published-ai-written-stories-taught-me-limit-words-not-characters-and-check-the-numbers-3e8g)** (Dev.to)
   The advice is to limit output by words rather than characters, and to verify numbers separately. One early translated story shipped with a broken date.

5. **[Same prompt, two codebases: our team conventions as Agent Skills](https://dev.to/gde/same-prompt-two-codebases-our-team-conventions-as-agent-skills-3gfb)** (Dev.to)
   This compares the same prompt and model in an empty folder, with and without 14 team conventions packaged as skills. The author reports that only one of the two outputs would pass their code review.

## Techniques and Workflows

**Treat retrieved content as untrusted.** John's [gift-agent post](https://dev.to/johnnylemonny/your-ai-gift-agent-trusts-the-product-page-thats-the-vulnerability-5f0o) argues for separating product data from agent instructions and testing that boundary.

**Check meaning as well as facts.** Raju Dandigam's [rewrite example](https://dev.to/gde/can-a-policy-rewrite-keep-every-number-and-still-change-who-may-book-3ji2) shows permissions changing while the numbers stay intact. Oleg Kukharenko's [story pipeline lessons](https://dev.to/olegkukharenko/what-35-published-ai-written-stories-taught-me-limit-words-not-characters-and-check-the-numbers-3e8g) add that numbers still need their own check.

**Ground output in evidence.** Cristopher Coronado's [Bedrock resume generator](https://dev.to/aws-builders/grounding-ai-generated-resume-content-in-engineering-evidence-with-amazon-bedrock-4gkn) is designed to write only what engineering records or confirmed sources support.

**Encode conventions and roles in files.** Mazlum Tosun uses [Agent Skills](https://dev.to/gde/same-prompt-two-codebases-our-team-conventions-as-agent-skills-3gfb) for team rules. Shubham publishes [four agent files](https://dev.to/shubham399/i-run-four-agents-from-four-files-here-is-every-line-of-the-setup-56og) for tech lead, developer, QA and documenter.

**Re-tune effort levels.** [Artificial Analysis, quoted by Simon Willison](https://simonwillison.net/2026/Dec/21/artificial-analysis/), scores Opus 5.6 at low effort (59) above Opus 5.5 at max (55). Run your own evals at lower effort before keeping old settings.

## Dev.to Highlights

| Article | Reactions | Comments | Summary |
| :--- | ---: | ---: | :--- |
| [The ICO says a rubber stamp is not a human in the loop](https://dev.to/ndcodes/the-ico-says-a-rubber-stamp-is-not-a-human-in-the-loop-1caa) | 45 | 30 | A two-second human "check" on automated scoring or approval may not count as human involvement. If your product ranks people, review how your review step actually works. |
| [Your AI Gift Agent Trusts the Product Page](https://dev.to/johnnylemonny/your-ai-gift-agent-trusts-the-product-page-thats-the-vulnerability-5f0o) | 26 | 37 | Hidden page content is a route for prompt injection. Separate data from instructions and write a test for it. |
| [Can a Policy Rewrite Keep Every Number and Still Change Who May Book?](https://dev.to/gde/can-a-policy-rewrite-keep-every-number-and-still-change-who-may-book-3ji2) | 22 | 30 | Preserved facts don't guarantee preserved permissions. Evals for rewrites should test what the text allows. |
| [I Banned the Script That Writes My Test Report](https://dev.to/debashish_ghosal/i-banned-the-script-that-writes-my-test-report-1ahn) | 13 | 8 | This comes from the v0.1.0 release of `agentdrill`, part of an open-source security suite. The title points to a lesson about how test reports get produced, but the excerpt doesn't explain it. |
| [I run four agents from four files](https://dev.to/shubham399/i-run-four-agents-from-four-files-here-is-every-line-of-the-setup-56og) | 10 | 14 | The post gives complete agent definitions, setup commands and a first ticket. It's a concrete starting point for a role-based setup. |
| [Same prompt, two codebases](https://dev.to/gde/same-prompt-two-codebases-our-team-conventions-as-agent-skills-3gfb) | 8 | 2 | Team conventions packaged as Agent Skills changed whether the output would pass review. Try the same with and without comparison on your own rules. |
| [Why DPO ran out of memory on my 16 GB Mac](https://dev.to/diya730/why-dpo-ran-out-of-memory-on-my-16-gb-mac-and-the-fix-1h1) | 6 | 2 | A from-scratch PyTorch learner diagnoses a DPO out-of-memory failure and describes a fix. Useful if you fine-tune on a laptop. |
| [I dropped a paid API's replies on purpose](https://dev.to/ravi07/i-dropped-a-paid-apis-replies-on-purpose-did-i-pay-twice-24b) | 3 | 9 | A retry with the same key after 240 seconds didn't double-charge. Test the deduplication window instead of assuming it lasts indefinitely. |

## Lobste.rs Highlights

| Story | Score | Comments | Summary |
| :--- | ---: | ---: | :--- |
| [AI in programming languages theory: a position paper](https://www.irif.fr/~scherer/ai/position-paper/ai-position-paper.pdf) · [discuss](https://lobste.rs/s/azcrgi/ai_programming_languages_theory) | 49 | 32 | A position paper on AI's place in PL theory research. It drew the most discussion in this batch. |
| [Investigating Pangram's false positives and building my own AI detector](https://www.xda-developers.com/spent-three-months-investigating-pangram-building-own-ai-detector/) · [discuss](https://lobste.rs/s/efuanp/investigating_pangram_s_false_positives) | 43 | 10 | A three-month look at where an AI-text detector wrongly flags writing. Relevant if you rely on detector output to make decisions. |
| [Is this a pigeon? (×300)](https://johnlian.net/posts/wingdex/) · [discuss](https://lobste.rs/s/4ipnyn/is_this_pigeon_x300) | 37 | 1 | A post about a project called Wingdex, tagged AI and mobile. The title suggests bird identification at volume. |
| [tufazip: Learning to Compress a Billion Bytes of Wikipedia](https://tufalabs.ai/research/tufazip/) · [discuss](https://lobste.rs/s/vvmqgf/tufazip_learning_compress_billion_bytes) | 3 | 2 | Research on learned compression of a billion bytes of Wikipedia. Worth a look if you care about the link between modelling and compression. |
| [What Was AlphaFold?](https://blog.cappnc.org/blog/alphafold-part-two/) · [discuss](https://lobste.rs/s/rwmfbm/what_was_alphafold) | 3 | 2 | The second part of a series looking back at AlphaFold. Good background reading outside the LLM bubble. |
| [A Cascaded Approach to Duplex Problems](https://avartha.ai/blog/cascaded-approach-to-duplex/) · [discuss](https://lobste.rs/s/lyxdyo/cascaded_approach_duplex_problems) | 1 | 0 | A post on using a cascaded design for duplex, likely in the voice-agent sense. It has had little community vetting so far. |

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*