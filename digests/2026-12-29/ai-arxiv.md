# ArXiv AI Research Digest 2026-12-29

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-29 15:35 UTC

---

# ArXiv AI Research Digest: 2026-12-29

*Covers 50 papers from cs.AI, cs.CL and cs.LG, all dated 2026-12-28. Summaries rely on abstract excerpts that are mostly cut off, so check results against the full papers.*

## 1. Today's Highlights

Auditing is a notable theme: one paper shows fine-tuning can raise a benchmark score while lowering answer accuracy, and another aims to recover from training checkpoints what reinforcement learning actually rewarded. Agent work addresses the limits of autonomy, including preventing out-of-scope tool calls and bounding the harm from errors an agent never learns about. Recursive self-improvement appears as an engineering and resource-allocation problem, covering when to stop optimizing and how to test inference-engine changes faster. Efficiency work targets long-context speculative decoding, low-precision formats and adaptation beyond GPU memory limits.

## 2. Key Papers

### 🧠 Large Language Models

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Beyond Benchmark Scores: A Paired Audit of Acceptance and Correctness After Fine-Tuning Small Language Models](http://arxiv.org/abs/2612.45380v1) | Kinga Tshering, Sumon Das, Shahriyar Zaman Ridoy et al. | On GSM8K, SFT of Gemma 2 2B raised joint success (accepted and correct) by 9.11 points but lowered extracted-answer accuracy by 10.89 points. This shows that evaluator-accepted scores can hide real regressions. |
| [RL Can Be Unscrambled: LLM Checkpoints Show What Was Really Rewarded](http://arxiv.org/abs/2612.45376v1) | Ely Sheikh | Proposes using checkpoints saved during RL as a second record of what a model was rewarded for. This could let outsiders check developers' claims when logs are missing, incomplete or wrong. |
| [Learn from Your Better Self: On-Policy Recovery for Sparse Language Models](http://arxiv.org/abs/2612.45180v1) | Zhiyi Hong, Yi Yang, Quantong Qiu et al. | Introduces SparseOPD, which uses the original checkpoint's dense execution in on-policy distillation of sparse-attention models. It targets "sparse reasoning drift", where early token errors compound and prolong generation. |
| [Does Reasoning Improve Multilingual Factual Accuracy in LLMs? Evidence from Indic Languages](http://arxiv.org/abs/2612.45210v1) | Raviraj Joshi | Evaluates 18 models on 3,471 parallel questions in English and 19 Indic languages. It tests whether inference-time reasoning narrows the non-English factual accuracy gap. |

### 🤖 Agents & Reasoning

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Don't Let the Agent Choose the Evidence: AgentBounds for Preventing Out-of-Scope Actions](http://arxiv.org/abs/2612.45306v1) | Sabrine Ennaji, Daria Smirnova, Maddie Gibbons et al. | Addresses tool calls that are permitted at the capability level but violate task-specific authorization. Its central concern is that policy guards may rely on evidence the agent itself selected. |
| [The Cost of Autonomy for AI Agents with Hidden Errors](http://arxiv.org/abs/2612.45280v1) | Kavya Saluja, Ehsan Aghazadeh, Hossein Pishro-Nik | Studies how an agent can act autonomously while keeping total harm from mistakes below a limit with high probability. This matters for actions like payments, where errors often produce no feedback. |
| [Constant Share: Compute-Optimal Recursive Self-Improvement](http://arxiv.org/abs/2612.45343v1) | Erfan Darzi, Aliasghar Pourghani, Shahab Rahimirad et al. | Asks how to split one budget of model calls between self-improvement and deployment, using hundreds of logged optimizer runs. It seeks a principled stopping rule where none currently exists. |
| [Trading Off Autonomy and Learning with Adaptive LLM Cascades](http://arxiv.org/abs/2612.45373v1) | Yilun Hua, Yoav Artzi | A router decides when a large teacher is needed, while the router and small student are continually updated online. It frames deployment as a trade-off between student autonomy and continued learning. |

### 🔧 Methods & Frameworks

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [FastRSI Technical Report: Fast, Non-Intrusive Recursive Self-Improvement on Production Inference Engines](http://arxiv.org/abs/2612.45300v1) | Yifei Wu, Luping Wang, Jiyu Luo et al. | Targets the minutes-long cold restarts needed to test each scheduler, memory or kernel edit on a serving engine. Faster iteration would reduce wasted GPU trials by coding agents. |
| [DSparse: Long-Context KV Retrieval for Parallel Speculative Decoding](http://arxiv.org/abs/2612.45354v1) | Jiakun Fan, Min Xiao, Jiahao Liu et al. | Uses retrieval over key-value history for parallel speculative drafters. It addresses the trade-off between costly full-history attention and limited local windows. |
| [Extracting a Bit More from Microscaling Formats](http://arxiv.org/abs/2612.45276v1) | Ian Colbert, Ryan Swann, Vage Egiazarian et al. | Introduces MXpand(4,6), a weight format that expands the choice of codewords. The goal is to keep model quality while gaining the memory and speed benefits of low precision. |
| [LexA: Scaling Language Model Adaptation Beyond GPU Memory](http://arxiv.org/abs/2612.45385v1) | Woomin Song, JB Kim, Daewon Choi et al. | A CPU-backed lexical adapter that places a large embedding bank in host memory. This scales trainable capacity without the usual growth in GPU memory cost. |

### 📊 Applications

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Molecular Dynamics with Universal Hamiltonian Flow Maps Across Chemical Space](http://arxiv.org/abs/2612.45361v1) | Winfried Ripken, Michael Plainer, Gregor Lied et al. | Builds flow maps from the same static datasets used to train general-purpose ML force fields. It targets the sequential femtosecond-step bottleneck in molecular dynamics. |
| [Reelvolve: Recursively Self-Evolving Code-Video Agents](http://arxiv.org/abs/2612.45391v1) | Merrick Lei, Yujia Zhang, Longbin Ji et al. | Proposes self-evolving agents that use 3D programs and proxy renders to guide video models. It tackles both under-following and over-following of that guidance. |
| [OmniRUA: A Unified Model for Real-Time and Full-Duplex Robot-Use Agents](http://arxiv.org/abs/2612.45239v1) | Yixiang Zhu, Chenxi Xu, Jiangtao Xu et al. | A unified model meant to replace stop-and-wait, half-duplex robot interaction. It aims to keep perception active between requests without the fragmented context of chained models. |

## 3. Research Trend Signal

Three directions stand out. First, **verification is moving beyond headline scores and self-reports**: paired audits of fine-tuning, checkpoint-based reward forensics and agent guards that question agent-chosen evidence all seek more trustworthy signals. Second, **agent autonomy is being treated quantitatively**, through harm limits, compute budgets for self-improvement and routing between teacher and student models. These suggest interest in deciding *how much* autonomy to grant, not only whether agents can complete tasks. Third, **self-improving systems are meeting systems engineering**: FastRSI focuses on iteration speed for inference engines, while Reelvolve applies recursive evolution to video generation. Robot-use agents (OmniRUA, ORA, the shared predictive brain for multi-robot manipulation) also form a visible cluster. This is a single-day sample, so read these as signals rather than established trends.

## 4. Worth Deep Reading

1. **[Beyond Benchmark Scores](http://arxiv.org/abs/2612.45380v1):** The reported split between joint success and accuracy bears directly on how fine-tuning results are judged. Read it if you rely on automated evaluators.
2. **[AgentBounds](http://arxiv.org/abs/2612.45306v1):** Who selects the evidence a guard sees is a basic design question for any tool-using agent. It is especially relevant to teams deploying agents with broad permissions.
3. **[Universal Hamiltonian Flow Maps](http://arxiv.org/abs/2612.45361v1):** Reusing existing force-field datasets to get past small integration steps could matter widely in computational chemistry. The full paper should be checked for accuracy, stability and transfer across chemical space.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*