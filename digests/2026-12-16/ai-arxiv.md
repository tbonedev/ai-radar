# ArXiv AI Research Digest 2026-12-16

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-16 02:46 UTC

---

# ArXiv AI Research Digest — 2026-12-16

## Today's Highlights

Today's submissions center on agent reliability and oversight. Papers cover skill applicability, tool-interruption recovery, agent efficiency, resource-obligation safety, and automated auditing of frontier labs. LLM internals get attention too: one paper shows gated MLPs are a special case of MoE, another examines quantization failure modes, and a third studies calibrated confidence. On the systems side, KV-cache sharing for multi-agent serving and privacy-preserving prefix caching show serving work shifting toward agentic workloads. Evaluation hygiene shows up again, with a benchmark-leakage audit and infrastructure for measuring recursive self-improvement.

## Key Papers

### 🧠 Large Language Models

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [A Gated MLP Is a Mixture of Rank-1 Experts](http://arxiv.org/abs/2612.23584v1) | Brandon Hsu | Shows a gated MLP of hidden width m is functionally equivalent to a mixture-of-experts layer, so gated MLPs are a special case of MoE. This unifies two core components and may inform expert design and pruning. |
| [Betting on Truth: Shaping LLM Metacognitive Confidence through Game-Theoretic Incentives and Batch Contrast](http://arxiv.org/abs/2612.23649v1) | Hang Gao, Dimitris N. Metaxas | Treats verbalized confidence as something shaped by incentives, since internal correctness signals are not faithfully expressed. This targets better-calibrated self-reported confidence. |
| [Beyond Voting: Learning Internal Correction from Answer Competition](http://arxiv.org/abs/2612.23653v1) | Xu Tang, Kun Wang, Haolang Lu et al. | Uses the competition between a reachable target answer and a recurrent competitor across repeated samples as a training signal for internal correction. This goes beyond post-hoc voting or reranking. |
| [Residual Geometry as a Diagnostic for Hidden Failure Modes in Fast Language Model Compression](http://arxiv.org/abs/2612.23595v1) | Jun-Sik Yoo | Examines 4-bit compression through residual geometry rather than perplexity or KL alone. It exposes failures that standard metrics hide. |

### 🤖 Agents & Reasoning

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [SkillSkepticBench: Auditing Skill Applicability and Precondition Gating via Counterfactual Pairs](http://arxiv.org/abs/2612.23635v1) | Haozhe Zhang, Zhen Long, Zining Yin | Offers 35 counterfactual task pairs with identical instructions and skills but differing applicability, to separate verified use of a skill from blind following. This matters as SKILL.md-style skills spread. |
| [Training LLM Agents to Recover from Tool-Response Interruptions](http://arxiv.org/abs/2612.23508v1) | Sirui Chen, Yutian Chen, Yuting Luo et al. | Trains agents to handle timeouts, malformed responses, and inconsistent tool output, which current tool-use training largely ignores. It targets a common real-world failure. |
| [Not Done Yet: Preserving Resource Obligations for Opaque Agent Tools](http://arxiv.org/abs/2612.23645v1) | Yingzhe Tong, Weifei Zang, Weilai Guo et al. | Studies how a resource owner can constrain side effects (e.g., reading sensitive config) of opaque external tools even when the agent delegates correctly. It is relevant to agent security design. |
| [MemForage: Learning to Forage in Structured Memory via Reinforcement Learning](http://arxiv.org/abs/2612.23512v1) | Naen Xu, Wanqing Cui, Yibo Hu et al. | Uses RL to learn how to search structured external memory for QA over very long dialogues. It addresses the compression and retrieval limits of memory architectures. |
| [Biomedical AI Agent Efficiency: Benchmarking and Improvement with TraceCoach](http://arxiv.org/abs/2612.23640v1) | Zheren Zhu, Kento Tokuyama, Alisha Saboowala et al. | Instruments the Biomni framework to measure end-to-end resource use rather than only final accuracy, and proposes TraceCoach to improve efficiency. It brings cost into agent evaluation. |

### 🔧 Methods & Frameworks

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [CoKV: Accelerating Multi-Agent Serving with KV Page Ownership](http://arxiv.org/abs/2612.23532v1) | Zezhou Wang, Chenxingyu Zhao, Xiangyu Gao et al. | Addresses private per-rank KV caches under data-parallel attention for coding-agent workloads that reuse accumulating context. It improves serving throughput for agentic use. |
| [DP-Prefix: Differentially Private Prefix Cache Sharing on LLM Serving Systems](http://arxiv.org/abs/2612.23651v1) | Seokjin Hwang, Kiwan Maeng | Mitigates timing side channels from shared prefix caches with differential privacy. It keeps the efficiency of cache reuse without leaking one user's prompts to others. |
| [RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement](http://arxiv.org/abs/2612.23623v1) | Kaizhi Xu, Xiaohan Wang, Yuliang Zhang et al. | Provides infrastructure to evaluate long-horizon build-measure-revise agent tasks, which existing benchmarks each cover only in part. It speaks to measuring RSI-relevant capability. |
| [LeakAudit: Auditing ML-for-EDA Benchmarks for Stage Leakage, Duplicate Leakage, and Tool-Noise Floors](http://arxiv.org/abs/2612.23670v1) | Jeffery Wu | Gives an instrument for checking whether reported gains in learned physical-design predictors come from the evaluation rather than the model. It is a template for leakage audits in other domains. |

### 📊 Applications

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Evidence-Bottleneck Agent for Psychiatric Diagnosis: Measuring and Restricting What Moves the Decision](http://arxiv.org/abs/2612.23655v1) | Jian Sun, Min Hu, Zongjun Zang et al. | Uses a placebo-controlled approach to measure and limit which parts of a patient's account drive LLM diagnoses. It tests whether accuracy rests on clinical evidence. |
| [DocsQA: A Benchmark for Documentation Retrieval and Answer Coverage in Developer Support](http://arxiv.org/abs/2612.23599v1) | Fangze Xu, Yukai Song, Siqi Qi | Links 467 real questions to documentation and scores answer coverage and token use, not just page relevance. It fits developer-support agents. |
| [Automated Auditing: Expanding Independent Oversight of Frontier AI Companies](http://arxiv.org/abs/2612.23541v1) | Joshua C. Yang, Catherine Ge-Wang, Addie Foote et al. | Argues that AI agents can help external auditors handle growing volumes of agentic traces, tool calls, and records. It is a governance proposal for oversight at scale. |

## Research Trend Signal

Three directions stand out. First, agent evaluation is moving past pass rate toward applicability, efficiency, and robustness. SkillSkepticBench tests whether skills are used appropriately, TraceCoach measures resource use, and the interruption-recovery paper targets realistic tool failures. Second, serving infrastructure is adapting to agent workloads: CoKV and DP-Prefix address shared KV state for coding agents and its privacy cost. Third, oversight and measurement integrity are getting more attention: automated auditing of frontier labs, RSI evaluation infrastructure, reward-hacking probes, and benchmark leakage audits in a narrow domain. There is also continued interest in theory that unifies architectures, such as gated MLP as MoE, and in compression diagnostics that look inside the model rather than at output metrics.

## Worth Deep Reading

1. **[A Gated MLP Is a Mixture of Rank-1 Experts](http://arxiv.org/abs/2612.23584v1)**: A clean equivalence result that could change how dense and sparse layers are analyzed, compared, and pruned. It is likely short and widely applicable.
2. **[SkillSkepticBench](http://arxiv.org/abs/2612.23635v1)**: Counterfactual pairs with byte-identical instructions are a rigorous way to test whether agents check preconditions or follow skills blindly. This matters as skill libraries become standard.
3. **[CoKV](http://arxiv.org/abs/2612.23532v1)**: It targets a concrete bottleneck in serving coding agents, where reused context lives in private per-rank KV caches. It is useful if you work on inference systems.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*