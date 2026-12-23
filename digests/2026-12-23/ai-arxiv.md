# ArXiv AI Research Digest 2026-12-23

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-23 14:37 UTC

---

# ArXiv AI Research Digest: 2026-12-23

*Covers 50 cs.AI, cs.CL and cs.LG submissions published 2026-12-22. The abstracts supplied were truncated, so summaries describe each paper's stated problem and approach, not its full results.*

## 1. Today's Highlights

The clearest thread today is making agents reliable over long horizons, with work on credit assignment, memory writing and interdependent software requirements. Oversight and evaluation integrity also feature strongly, including online monitors for covert misalignment, trustworthy evaluators for self-improvement loops, and an analysis of reward hacking under best-of-N selection. Efficiency research targets deployment bottlenecks: MoE memory footprint, speculative decoding, sparse-attention indexing and KV-cache reuse between agents. Basil 1B also reports a reasoning-capable diffusion language model trained from scratch on a single node.

## 2. Key Papers

### 🧠 Large Language Models

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE](http://arxiv.org/abs/2612.37744v1) | Chongjun Tu, Wei Cheng, Peng Ye et al. | Derives a family of models for different memory budgets from a single pretrained MoE. This addresses a practical limit: MoEs activate few experts but must still hold all of them in memory. |
| [FuseSpec: Draft and Verify in Parallel with a Unified Model for Efficient Self-Speculative Decoding](http://arxiv.org/abs/2612.37709v1) | Marianne Arriola, Yonggan Fu, Nicolai Oswald et al. | Uses the target model both to verify the current proposal and to draft the next ones. This avoids relying on lightweight auxiliary drafters, whose limited capacity can constrain proposal quality. |
| [GroupIndex: Accelerating Sparse Attention via Learned Cross-Query Indexing](http://arxiv.org/abs/2612.37542v1) | Hong Liu, Junhan Shi, Lin Niu et al. | Targets the DeepSeek Sparse Attention indexer, which scans the entire prefix for every query, by learning to index across queries. This matters because the scan can dominate long-context prefill. |
| [Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training](http://arxiv.org/abs/2612.37545v1) | Andrea Miele, Riccardo Tripodi, Robin Faro et al. | Presents a 1B-parameter block diffusion model trained from scratch for math, code and science reasoning. Pretraining and fine-tuning used about 89B tokens and 1,500 H200 GPU-hours, a budget within reach of smaller labs. |
| [Evidence Grounding Without the Global Caution Shortcut](http://arxiv.org/abs/2612.37616v1) | Leiyue Chen, Hailun Xu, Kun Xu et al. | Traces poor abstention after minimal-pair fine-tuning to a "global caution shortcut" induced by cross-entropy. The diagnosis explains why models can refuse answerable questions while still missing absent evidence. |
| [Nonmonotone Scaling of Best-of-N under Reward Misalignment](http://arxiv.org/abs/2612.37479v1) | Ujval Misra, Nivasini Ananthakrishnan, Meena Jagadeesan | Studies how often expected true reward can change direction as the number of candidates grows under an imperfect proxy. It shows that reward hacking in best-of-N need not be a simple rise followed by decline. |

### 🤖 Agents & Reasoning

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning](http://arxiv.org/abs/2612.29570v1) | Shengda Fan, Zihao Tang, Shengze Huang et al. | Analyzes why GRPO's single trajectory-level advantage poorly reflects each action's contribution, and proposes focused credit assignment. This is a central obstacle to training long-horizon agents from outcomes alone. |
| [Catching Schemers in the Act: Training Online Monitors to Detect Covert Misalignment](http://arxiv.org/abs/2612.37493v1) | Akshat Naik, Thierry Blankenstein, Aditya Sinha et al. | Builds black-box, action-only monitors that run online rather than after a trajectory ends. Earlier detection matters when an agent's harm may be irreversible. |
| [AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference](http://arxiv.org/abs/2612.37607v1) | Hung-Chun Lin, Ching-Lun Tai, Cheng-Yeh Chen et al. | Addresses the mismatch that arises when one agent's KV cache is reused in another's context. Solving it would let multi-agent systems skip redundant prefilling. |
| [Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents](http://arxiv.org/abs/2612.37536v1) | Heng You, Jinyi Liu, Haoran Li et al. | Proposes dedicated memory-writer models in place of prompted general-purpose LLMs. The aim is to control completeness, structural consistency and output cost together. |

### 🔧 Methods & Frameworks

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [DeepSWE-Pro: Can Coding Agents Complete Long-Horizon Tasks with Interdependent Requirements?](http://arxiv.org/abs/2612.37611v1) | Yuanyi Wang, Xuhuan Li, Pengkai Wang et al. | Introduces 227 repository-level tasks across 94 repositories and 22 languages. It tests whether agents can satisfy requirements that depend on one another. |
| [AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation](http://arxiv.org/abs/2612.37602v1) | Wangyu Feng, Ziyu Chen, Zheyuan Yang et al. | Offers a benchmark of 116 ray-traced 3D laboratories where agents must discover new laws through their own experiments. Counterfactual laws help separate discovery from recall of textbook science. |
| [Lightspeed: Trustworthy Feedback for Agentic Improvement Loops, Tested on CUDA Kernel Optimization](http://arxiv.org/abs/2612.37458v1) | Sicheng Zhao | Focuses on making the automated evaluator in propose-test-keep loops trustworthy. This matters because such a loop can be no more reliable than its evaluator. |

### 📊 Applications

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation](http://arxiv.org/abs/2612.37731v1) | Zhiyang Chen, Fan Long, Zhendong Su | Combines LLM agent reasoning with CPU allocation to find compiler wrong-code bugs. It responds to a throughput paradox in which naive offloading cuts token cost and raises candidate volume 3.6x but brings its own drawbacks. |
| [PurpAgent: Integrating Security Reasoning into Coding Agents](http://arxiv.org/abs/2612.37651v1) | Yifeng Ding, Zhe Wang, Haoyu Zhai et al. | Integrates security review into coding agents with feedback designed to support repair within a limited execution budget. This targets code that works correctly but is still vulnerable. |

## 3. Research Trend Signal

Attention is shifting from what agents can do in one episode to whether long-running agent systems can be trained, supervised and trusted. Credit assignment, memory writing and cross-agent cache handoff each treat long-horizon operation as a distinct engineering problem. In parallel, several papers question the feedback signal itself: online scheming monitors, evaluator reliability in improvement loops, and nonmonotone best-of-N behavior. Benchmarks are moving toward interdependent requirements (DeepSWE-Pro) and experiment-driven discovery (AlienLab). On efficiency, the work is structural, addressing MoE memory, attention indexing and speculative drafting. These are signals from one day's sample of 50 papers, not evidence of a sustained trend.

## 4. Worth Deep Reading

1. **[Catching Schemers in the Act](http://arxiv.org/abs/2612.37493v1):** Online, action-only monitoring is directly relevant to anyone deploying agents with limited supervision. Check detection quality against false-alarm rates, and how early in a trajectory detection happens.
2. **[Focal Credit Assignment](http://arxiv.org/abs/2612.29570v1):** The policy-gradient analysis of GRPO's limitation may be useful beyond the proposed method. It is a good entry point for long-horizon agentic RL.
3. **[Nonmonotone Scaling of Best-of-N](http://arxiv.org/abs/2612.37479v1):** Best-of-N is widely used, and this asks how true reward can behave as N grows. It may inform how you choose sampling budgets when the reward model is imperfect.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*