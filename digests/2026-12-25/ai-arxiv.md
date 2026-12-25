# ArXiv AI Research Digest 2026-12-25

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-25 14:29 UTC

---

# ArXiv AI Research Digest: 2026-12-25

*All papers below were published 2026-12-24. The summaries rely on truncated abstracts, so check the full papers for methods and results.*

## 1. Today's Highlights

Agent harnesses are a prominent focus today, with work on whether agents can improve their own scaffolding (RSIBench, RSI-Galaxy) and how to gate that self-modification safely in clinical settings. Agent safety and reliability work also looks beyond single components, covering composition attacks across skills, memory and MCP tools, and the risk that unsuitable memories make coding agents worse. In embodied AI, a controlled comparison reports in its title that world action models beat vision-language-action models on most tasks. On efficiency, new work targets faster diffusion language model sampling, low-bit quantization and long-context attention.

## 2. Key Papers

### 🧠 Large Language Models

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps](http://arxiv.org/abs/2612.41338v1) | Mingzhi Zhang, Weijian Luo, Tianyang Hu et al. | Addresses the sampler in continuous diffusion language models, noting that even accurate ODE integration can produce incomplete text. The title claims 1,000 tokens in 16 steps, which would strengthen the case for parallel text generation. |
| [DuetQ: Jointly Optimizing Codebooks and Assignments for Low-Bit Post-Training Quantization](http://arxiv.org/abs/2612.41241v1) | Zhexuan Gu, Zonglin Yang, Guan Wang et al. | Proposes a framework that optimizes quantization codebooks and assignments together. It targets quality preservation at extremely low bit widths, a key constraint on cheap LLM deployment. |
| [Auditing LLM-as-a-Judge Biases in Decision Models](http://arxiv.org/abs/2612.41429v1) | Wanqiong Deng, Zixiang Xu, Yue Zhao | Audits whether known judge biases, such as position, majority and authority cues, affect models that output option probabilities directly. This matters because a small probability shift across a threshold can change a system's action. |
| [Drift Is Easy, Parsing Is Hard: Diagnosing and Fixing Instruction Following Under Code-Switching](http://arxiv.org/abs/2612.41238v1) | Ramnath Kumar, Cho-Jui Hsieh | Introduces CS-IF, a benchmark of 5,977 conversations across ten language pairs, each code-switched conversation paired with an English twin. The pairing helps separate failure causes that a single score would hide for bilingual users. |

### 🤖 Agents & Reasoning

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [RSIBench: Can AI Agents Improve Their Own Harnesses?](http://arxiv.org/abs/2612.41450v1) | Yuxuan Zhang, Haoxiang Cao, Weicheng Gu et al. | Benchmarks whether agents can evolve the harnesses that manage their context, tools and feedback. It offers a concrete test of a plausible near-term route to recursive self-improvement. |
| [RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents](http://arxiv.org/abs/2612.41368v1) | Yingxin Li, Mingqiao Liu, Kaiyu Jiang et al. | Presents an approach to evolving, scaling and internalizing harness capabilities for long-horizon tool-use agents. It treats prompts, planning, tools and memory as decisive levers for reliability. |
| [Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents](http://arxiv.org/abs/2612.41292v1) | Suyang Xi, Songtao Hu, Shansong Wang et al. | Studies safety gating for clinical agents that rewrite their own programs. The motivation is that a rising target score can hide edits that break previously correct decisions. |
| [Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses](http://arxiv.org/abs/2612.41397v1) | Muchan Deng, Xiaoyu Zhang, Shuai Wang et al. | Reveals attacks that combine third-party components across skills, memory and MCP tools. Most existing defenses cover only one carrier, leaving a gap in plugin-based agents. |
| [Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss](http://arxiv.org/abs/2612.41406v1) | Mehmet Iscan | Studies a "last-place" memory design meant to bound the harm that retrieved records can cause coding agents. It seeks a guarantee for every run, not only in expectation or with high probability. |

### 🔧 Methods & Frameworks

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](http://arxiv.org/abs/2612.41432v1) | Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker et al. | Has an LLM write one algorithm step into a transformer block's weights, then loops the block as many times as the input requires. This sidesteps the gap between explaining an algorithm and executing it reliably in text. |
| [HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models](http://arxiv.org/abs/2612.41283v1) | Xuerui Qiu, FangZhi Zhong, Shaowei Gu et al. | Proposes a hybrid attention design that accounts for modality in long-context vision-language models. It targets the quadratic attention cost that limits multimodal understanding and video generation. |
| [3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements](http://arxiv.org/abs/2612.41291v1) | Yuanhang Xiao, Weijia Zhang, Qiyi Wang et al. | Evaluates coding agents as users add, revise and withdraw requirements over many turns. It addresses a flaw in testing either only the latest request or every earlier one. |

### 📊 Applications

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [WAM Beats VLA on Most Tasks in a Controlled Comparison](http://arxiv.org/abs/2612.41454v1) | Ying Wu, Boxuan Dong, Heshuai Li et al. | Compares world action models and vision-language-action models using pretrained backbones of comparable scale. It controls for confounds in backbones, action experts and data that muddy earlier comparisons. |
| [Strongly Language-Centric Causal World Models](http://arxiv.org/abs/2612.41447v1) | Shengqu Cai, Jiuhai Chen, Zhiyang Xu et al. | Defines two dimensions of "language centricity" for world models. It argues that today's video world models underuse language, which can model much of how a scene progresses. |
| [CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows](http://arxiv.org/abs/2612.41332v1) | Yuchi Wang, Xinyu Fang, Rongyao Fang et al. | Evaluates multimodal agents on professional computer-aided design workflows. It tests whether capability gains translate into reliable completion of expert work. |

## 3. Research Trend Signal

The harness is becoming a research object in its own right. Today's papers benchmark it (RSIBench), evolve it (RSI-Galaxy), attack it (Cross-Carrier Composition) and gate its self-modification. A related thread asks for stronger reliability guarantees than average performance: bounded loss from agent memory, authorization under stale policy state ([Policy Leases](http://arxiv.org/abs/2612.41317v1)) and audit budgets that can neglect some violation types ([Audit Starvation](http://arxiv.org/abs/2612.41276v1)). Evaluation is also moving toward sustained, changing work, such as multi-turn game development and CAD workflows. LLM-mediated judgment is under scrutiny too, both in decision models and in peer review of [LLM-rewritten papers](http://arxiv.org/abs/2612.41229v1).

## 4. Worth Deep Reading

1. **[Cross-Carrier Composition Attacks](http://arxiv.org/abs/2612.41397v1):** Read this if you build or deploy agents with skills, memory and MCP tools. It questions whether securing each component separately is enough.
2. **[WAM Beats VLA](http://arxiv.org/abs/2612.41454v1):** A controlled comparison can inform architecture choices in robotics. Check which tasks are exceptions and how comparable the two setups really are.
3. **[RSIBench](http://arxiv.org/abs/2612.41450v1):** Self-improvement claims need careful measurement. Look at how it separates real harness gains from overfitting to the benchmark.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*