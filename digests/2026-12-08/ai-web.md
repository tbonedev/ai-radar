# Official AI Content Report 2026-12-08

> Today's update | New content: 2 articles | Generated: 2026-12-07 20:27 UTC

Sources:
- Anthropic: [anthropic.com](https://www.anthropic.com) — 2 new articles (sitemap total: 514)
- OpenAI: [openai.com](https://openai.com) — 0 new articles (sitemap total: 1158)

---

# AI Official Content Tracking Report: 2026-12-08

## 1. Today's Highlights

Anthropic published two linked pieces on Dec 7, 2026. One is a research post and the other is the full Anthropic Institute working paper (No. 2026-03). Together they report a six-month randomized controlled trial of whether coding agents speed up social science research. Regular coding-agent use among surveyed quantitative social scientists doubled, from 20% (March 2026) to 40% (October 2026). The causal evidence is mixed. Researchers randomly given Claude Code used agents much more and started more empirical projects. They did not finish more papers, and their LLM-graded quality was no different from the control group's. OpenAI had no new content in this crawl.

## 2. Anthropic / Claude Content Highlights

### Research

**Can coding agents accelerate social science?** (published 2026-12-07)
Link: https://www.anthropic.com/research/social-science-rct
- **Design:** The Economics team launched the RCT in March 2026. It recruited researchers who had not yet adopted coding agents and randomly gave 400 of them Claude Code access. It surveyed them and a control group over six months. It also followed about 250 researchers who had already adopted coding agents.
- **Adoption:** Regular use among surveyed quantitative social scientists rose from 20% to 40% between March and October 2026.
- **Early adopters:** Voluntary early adopters produced more research. An automated LLM grader scored their work higher on quality.
- **Treatment effects:** Compared with the control group, the treated group used AI more for data cleaning (34% vs. 25%), analysis (42% vs. 35%) and robustness checks (39% vs. 28%).
- **Conversion:** After the free two months ended, 31% of the treated group paid for Claude Max, against 14% of controls. This is a commercially relevant signal, although the excerpt gives no more detail on it.
- The excerpt is truncated after the finding that treated researchers started 14% more projects (the working paper's abstract confirms they started more empirical projects). The post has sections on researchers' views of AI's implications and on discussion, which I could not assess from the excerpt.

**Coding Agents in the Social Sciences** — Anthropic Institute Working Paper No. 2026-03 (published 2026-12-07)
Link: https://www.anthropic.com/research/working-papers/2026-03
Authors: Thomas Lyttelton, Maxim Massenkoff, Nathan Wilmers.
- **Causal result:** Six months in, treated researchers used coding agents nearly twice as much, even after the free period ended. They started more empirical projects.
- **Null results:** They did **not** finish more papers. LLM-graded quality and effort were indistinguishable from controls.
- **Task mix:** Treated researchers used AI more for coding and data management. They did not increase use on most non-coding tasks, and they did not shift research time away from coding.
- **Interpretation:** The authors suggest AI acceleration may be concentrated among early adopters, and that tasks researchers don't use AI for may become bottlenecks. The excerpt cuts off mid-sentence here, so this is the most I can say.
- **Format:** The paper comes as a PDF and Markdown, with a figures ZIP and a version history. It is released under the "Anthropic Institute" working paper series.

## 3. OpenAI Content Highlights

There were 0 new articles in this crawl, so there is nothing to analyze. The OpenAI data is metadata-only in any case, so I will not infer anything about OpenAI's activity from its absence. A quiet day in the crawl does not show a quiet period at the company.

## 4. Strategic Signal Analysis

**Anthropic's priorities**
- *Productization with evidence.* The study gives free access, measures the effect, and tracks paid conversion (31% vs. 14% for Claude Max). It works as both research and a case for adoption.
- *Economic impact research.* The Anthropic Institute working-paper series and the Economics team show a sustained investment in measuring AI's effects on work. This is separate from model capability or safety work.
- *Honest framing.* Leading with null results on paper completion and quality is credible, and it makes the findings harder to dismiss as marketing.

**Competitive dynamics**
- With no OpenAI data today, I can't compare release cadence. On the evidence here, Anthropic is setting the agenda on empirical, RCT-based evidence of agent productivity. Rivals' claims have mostly been usage statistics or benchmarks.

**Impact on developers and enterprises**
- The adoption gap matters. Early adopters benefit most, and later adopters mainly gain in coding and data tasks. Organizations should not assume that handing out licenses delivers productivity gains broadly.
- Gains are probably limited by workflow redesign and by non-coding tasks such as writing, theory and review. These stay human-bound unless teams adapt their processes.
- Research and analytics teams can use the task-level numbers (data cleaning, analysis, robustness checks) as a rough guide to where agent value shows up first.

## 5. Notable Details

- **Divergent results.** Voluntary adopters look better on output and quality, while randomly assigned users show no quality gain. That points to selection effects (motivated, skilled users adopt first). It is a caution for anyone reading observational productivity claims, including Anthropic's own.
- **Cohort size and timing.** The two figures given for the post's start (March 2026) and the paper's survey start (February 2026) differ slightly. This is probably a difference between the survey and the trial launch, but I can't confirm that from the excerpt.
- **Metric caveat.** Quality is scored by an automated LLM grader. Its validity is a methodological question the full paper would need to address.
- **Terminology.** "Anthropic Institute" appears here as the publisher of a numbered working-paper series. I couldn't verify from this data whether the name is new.
- **Dual publication.** Publishing an accessible post and a full paper on the same day, with downloadable data formats, signals an intent to be cited in academic and policy discussions.
- **Limits of the data.** Both items come from truncated excerpts. Details such as effect sizes, confidence intervals and the 14% project-start figure should be checked in the full documents.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*