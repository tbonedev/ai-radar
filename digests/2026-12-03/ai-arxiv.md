# ArXiv AI Research Digest 2026-12-03

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-03 08:37 UTC

---

# ArXiv AI Research Digest — 2026-12-03

## 1. Today's Highlights

Today's submissions center on **agentic systems and their failure modes**: papers study computer-use grounding, multi-surface prompt-injection attacks, multi-agent handoff errors, and defects in agent-written code. Several papers also look at **harness and inference efficiency**: automatic harness evolution, speculative-decoding regulation in serving, and weight edits that cut overthinking without RL. **World models and learned simulators** (video, robotics, crash simulation) continue to grow. Many papers examine what evaluation signals, such as LLM judges and whole-surface error, actually measure.

## 2. Key Papers

### 🧠 Large Language Models

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [StratEdit: Curing Overthinking via 0.3% Weight Edits Without RL](http://arxiv.org/abs/2612.04220v1) | Qihong Lin, Xinyu Xie, Huabing Yan | Edits about 0.3% of weights to reshape the reasoning rhythm of long-CoT models, targeting looping and self-overturning. It offers a cheap alternative to RL-based length control and to decoding truncation. |
| [Generative Curriculum Learning](http://arxiv.org/abs/2612.04319v1) | Animesh Jha, Karthik Mohan, Haakon Mongstad et al. | Revisits curriculum learning for LLM pretraining, where standard curricula have given inconsistent gains. It proposes a generative approach to data ordering. |
| [What the Judge Sees Decides What It Measures](http://arxiv.org/abs/2612.04322v1) | Jekaterina Novikova, Lovedeep Gondara, Sagarika Suresh et al. | Uses 19,269 financial QA items with executable, verifiable answers to test what LLM-judge and model-agreement signals measure. This matters because such signals are widely used in place of answer keys. |
| [Unwrite: Deleting Records from Linear Attention Memory without Replay](http://arxiv.org/abs/2612.04321v1) | Yihao Qiao, Sihao Hu | Removes a specific record from linear-attention recurrent state without replaying the context. This supports correcting wrong or sensitive user input in assistants built on linear-attention models. |

### 🤖 Agents & Reasoning

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Grounded Policy Learning for Computer Use Agents](http://arxiv.org/abs/2612.04357v1) | Hyunseo Yang, Byungwoo Jeon, Jinheon Baek et al. | Targets CUA actions that are plausible for the task but not grounded in the screen. It trains the policy for grounding on long-horizon desktop tasks. |
| [Multi Surface Attack: An Agent Is Only as Safe as Its Weakest Surface](http://arxiv.org/abs/2612.04309v1) | Md Touhidul Islam, Khan Thamid Hasan, Md Shah Imran Shovon et al. | Shows that attacks combining several injection surfaces (user messages, system prompts, tool outputs, environment state) go beyond single-surface studies. It argues agent safety evaluation must cover all surfaces. |
| [What Survives Preregistered Testing in Multi-Agent Handoffs?](http://arxiv.org/abs/2612.04274v1) | Xiaobo Chen, Genliang Zhu, Ziyuan Wang et al. | Tests under preregistration which handoff designs stop merged subagent plans from violating user constraints that each part passes locally. The preregistered design makes its conclusions more credible than typical agent-design claims. |
| [Shell or Screen? Benchmarking Personal Assistant Agents on a Computer in Use](http://arxiv.org/abs/2612.04217v1) | Kangjia Zhao, Chenglong Li, Xingwei Qu et al. | Benchmarks assistants on underspecified requests that depend on common ground with the user, comparing shell and GUI interaction. It tests whether literal instruction-following yields wrong results. |
| [Locally Correct, Globally Wrong](http://arxiv.org/abs/2612.04234v1) | Ding Lin Lee, Jiaxin Dai, Ivonne Wijaya et al. | Traces 95 defects in a deployed agent-built system back to agent-written code through blame linkage. Tests passed, yet humans still had to catch the defects. |

### 🔧 Methods & Frameworks

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [SpatialDarwin: Harness Evolution for Spatial Reasoning](http://arxiv.org/abs/2612.04338v1) | Shwetha Ram, Fabian Caba Heilbron, Pankaj Nathani | Asks whether harnesses for spatial reasoning in VLMs can be evolved automatically instead of hand-designed. It starts from the view that the gap is procedural rather than perceptual. |
| [Cadence: Regulating the Speculation Externality in LLM Serving](http://arxiv.org/abs/2612.04294v1) | Swapnil Gandhi, Christos Kozyrakis | Notes that one request's speculative draft tokens lengthen the decode step for the whole batch. It regulates speculation to account for this cost, which matters for batched serving. |
| [Toward a Science of RL Dynamics: Trait Selection Decomposition](http://arxiv.org/abs/2612.04323v1) | Teun van der Weij, Paul M. Schindler, Joschka Braun et al. | Introduces a decomposition that attributes growth of model traits during RL to specific training pressures. It helps trace the cause of misaligned traits. |

### 📊 Applications

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Fast and Adaptive Visual Memory for Video and World Models (CodecMem)](http://arxiv.org/abs/2612.04174v1) | Liyuan Zhu, Chao Liu, Julius Berner et al. | A motion-compensated tubelet codec running at over 100 fps that compresses long-context memory for generative video models. It targets the memory bottleneck in video and world models. |
| [Synchro: Learning a Unified Video World Model with View-Time Autoregression](http://arxiv.org/abs/2612.04228v1) | Zun Wang, Yicong Hong, Chongjian Ge et al. | Unifies single-player, multi-player and source-video world exploration through view-time autoregression. One model covers settings that were handled separately. |
| [Crashtral: A Foundation Model for Full-Vehicle Crash Simulation](http://arxiv.org/abs/2612.04257v1) | Benjamin Holzschuh, Cristiana Diaconu, Yann Dreze et al. | A foundation model for full-vehicle crash simulation, a task that otherwise takes hours or days on hundreds to thousands of CPU cores. It could cut the cost of the many virtual crash runs needed in vehicle development. |

## 3. Research Trend Signal

Agent research is moving from capability demos to **failure analysis**. Today's papers examine unsafe or ungrounded actions (CUAs, multi-surface attacks), merge errors in multi-agent handoffs, and defects in agent-built software that tests miss. Methodology is also tightening, with preregistered testing and blame-linkage tracing.

A second direction is **automating the scaffolding around models**: evolving harnesses (SpatialDarwin) and editing a tiny fraction of weights in place of RL (StratEdit). Serving papers like Cadence treat inference as a shared-resource problem rather than a per-request one.

A third is **meta-evaluation**: what LLM judges, aggregate error metrics, or one-step-ahead scores actually capture. Learned world models and simulators also keep expanding, covering video memory, view-time generation and engineering simulation.

## 4. Worth Deep Reading

1. **[Locally Correct, Globally Wrong](http://arxiv.org/abs/2612.04234v1)**: It gives empirical evidence from a deployed system (95 defects) on what agent-written code gets wrong when tests pass. The findings should inform review practice and agent tooling.
2. **[Multi Surface Attack](http://arxiv.org/abs/2612.04309v1)**: Its premise is that single-surface injection tests understate risk. Anyone building agents with tool outputs and environment state should check their defenses against it.
3. **[What the Judge Sees Decides What It Measures](http://arxiv.org/abs/2612.04322v1)**: Executable ground truth lets it test how reliable LLM judges are, a rare setup. The results bear on any pipeline that uses judge or agreement signals for training labels.

*Note: this digest is based only on titles and truncated abstracts. Summaries of papers whose abstracts were cut off, such as StratEdit, Generative Curriculum Learning and Cadence, partly infer the contribution from the title and the visible abstract text.*

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*