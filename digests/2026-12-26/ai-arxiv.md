# ArXiv AI Research Digest 2026-12-26

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-26 13:56 UTC

---

# ArXiv AI Research Digest: 2026-12-26

*Covers 50 papers, all dated 2026-12-24. Based on truncated abstracts, so most results could not be checked; descriptions reflect what the authors set out to do or claim.*

## Today's Highlights

**Agent harnesses** are a major focus: papers ask whether agents can [improve their own harnesses](http://arxiv.org/abs/2612.41450v1), how to [evolve them](http://arxiv.org/abs/2612.41368v1), and how third-party components [open new attack surfaces](http://arxiv.org/abs/2612.41397v1). **Oversight and evaluation reliability** also stand out, with audits of biases in LLM judges and reviewers and of blind spots in budget-limited human auditing. In embodied AI, a [controlled comparison](http://arxiv.org/abs/2612.41454v1) reports that world action models beat vision-language-action models on most tasks. Efficiency work targets long-context serving, attention cost and low-bit quantization.

## Key Papers

### 🧠 Large Language Models

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Auditing LLM-as-a-Judge Biases in Decision Models](http://arxiv.org/abs/2612.41429v1) | Wanqiong Deng, Zixiang Xu, Yue Zhao | Audits judge biases in "decision models" that output option probabilities directly. This matters because systems act on probability thresholds, so an irrelevant cue can change the outcome. |
| [Do LLM Reviewers Favor LLM-Rewritten Papers?](http://arxiv.org/abs/2612.41229v1) | Jie Ying | Tests whether LLM reviewers prefer LLM-rewritten manuscripts, using both neutral and acceptance-maximizing rewrites. Such a preference would disadvantage authors who don't use LLMs even when the science is unchanged. |
| [Drift Is Easy, Parsing Is Hard](http://arxiv.org/abs/2612.41238v1) | Ramnath Kumar, Cho-Jui Hsieh | Introduces CS-IF, 5,977 code-switched conversations across ten language pairs, each with an English twin. The paired design helps diagnose why instruction following fails for bilingual users, which a single score hides. |
| [CDLM-Solver](http://arxiv.org/abs/2612.41338v1) | Mingzhi Zhang, Weijian Luo, Tianyang Hu et al. | Proposes a sampler for continuous diffusion language models, with a title claim of 1,000 tokens in 16 steps. Faster sampling would strengthen the case for parallel text generation. |

### 🤖 Agents & Reasoning

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [RSIBench](http://arxiv.org/abs/2612.41450v1) | Yuxuan Zhang, Haoxiang Cao, Weicheng Gu et al. | Benchmarks whether AI agents can improve their own harnesses. It puts a near-term form of recursive self-improvement to empirical test. |
| [RSI-Galaxy](http://arxiv.org/abs/2612.41368v1) | Yingxin Li, Mingqiao Liu, Kaiyu Jiang et al. | Presents an approach to evolve, scale and internalize harnesses for general agents. It targets long-horizon reliability, which the authors argue depends decisively on the harness. |
| [Safety-Gated Recursive Self-Improvement of Clinical AI Agents](http://arxiv.org/abs/2612.41292v1) | Suyang Xi, Songtao Hu, Shansong Wang et al. | Studies safety gating for agents that rewrite their own programs in clinical decision-making. A rising target score can hide edits that break previously correct decisions. |
| [Cross-Carrier Composition Attacks](http://arxiv.org/abs/2612.41397v1) | Muchan Deng, Xiaoyu Zhang, Shuai Wang et al. | Reveals attacks that compose across skills, memory and MCP tools in pluggable harnesses. Most prior defenses cover only one of these carriers. |
| [Audit Starvation](http://arxiv.org/abs/2612.41276v1) | Aymen Fakhreddine | Examines how small human audit budgets are spread across types of instruction violation. Auditing only the most suspicious actions can neglect whole violation types, and the paper studies fixes. |

### 🔧 Methods & Frameworks

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Looped Weight-Space Programming](http://arxiv.org/abs/2612.41432v1) | Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker et al. | Has an LLM write one algorithm step into the weights of a transformer block, which is then looped as often as the input requires. It addresses the gap between LLMs explaining algorithms and executing them. |
| [DuetQ](http://arxiv.org/abs/2612.41241v1) | Zhexuan Gu, Zonglin Yang, Guan Wang et al. | Jointly optimizes codebooks and assignments for post-training quantization. It aims to preserve LLM quality at extremely low bit widths. |
| [Reversing the Matthew Split in KV Retention](http://arxiv.org/abs/2612.41245v1) | GuoLi Wu, Zeyi Wen | Identifies a bipolar quality distribution caused by greedy, single-metric KV cache eviction. This matters for long-context serving under fixed cache budgets. |

### 📊 Applications

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [WAM Beats VLA on Most Tasks](http://arxiv.org/abs/2612.41454v1) | Ying Wu, Boxuan Dong, Heshuai Li et al. | Compares world action and vision-language-action models on pretrained backbones of comparable scale. It tries to remove the backbone, action-expert and data confounds in earlier comparisons. |
| [CADFlow](http://arxiv.org/abs/2612.41332v1) | Yuchi Wang, Xinyu Fang, Rongyao Fang et al. | Evaluates multimodal agents on professional computer-aided design workflows. It tests whether capability gains translate into reliable completion of expert work. |
| [3DGameAgentBench](http://arxiv.org/abs/2612.41291v1) | Yuanhang Xiao, Weijia Zhang, Qiyi Wang et al. | Evaluates coding agents building 3D games as users add, revise and withdraw requirements. It addresses a flaw in naive testing, which can miss broken features or penalize requested changes. |

## Research Trend Signal

The harness is becoming a research object in its own right, something to be optimized, self-modified and attacked. Recursive self-improvement appears in benchmark, systems and clinical-safety papers, with the clinical work stressing that target scores alone don't show whether edits are safe. A second thread is assurance under limited resources: bounded-loss memory for [coding agents](http://arxiv.org/abs/2612.41406v1), [policy leases](http://arxiv.org/abs/2612.41317v1) for disconnected agents, and audit budget allocation. Evaluation is also moving toward more diagnostic designs, such as paired conversations, controlled model comparisons and changing requirements. Together these suggest growing attention to whether agents stay dependable over long and shifting tasks, though one day's sample cannot establish a trend.

## Worth Deep Reading

1. **[WAM Beats VLA on Most Tasks](http://arxiv.org/abs/2612.41454v1):** The architectural question bears directly on robot policy design. Read it to see how well the comparison is controlled and which tasks are the exceptions.
2. **[Cross-Carrier Composition Attacks](http://arxiv.org/abs/2612.41397v1):** This is relevant to anyone combining skills, memory and MCP tools. It challenges the assumption that securing each component separately is enough.
3. **[Audit Starvation](http://arxiv.org/abs/2612.41276v1):** It addresses a practical oversight problem with imperfect monitors and few human audits. The proposed fixes may apply to existing review pipelines.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*