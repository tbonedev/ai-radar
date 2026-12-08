# ArXiv AI Research Digest 2026-12-09

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-08 19:16 UTC

---

# ArXiv AI Research Digest — 2026-12-09

## 1. Today's Highlights

Today's submissions center on **agent reliability and self-improvement**: learned action preferences for computer use, staleness of memory in GUI agents, uncertainty-guided tool escalation, and verifiable recursive optimization of AI infrastructure. A second thread questions **what models actually learn and how we measure it**, covering imitation versus selection of teacher errors, execution-accuracy inflation in text-to-SQL, and graded hallucination severity. Security work shows how fast the threat landscape is moving, with obfuscated prompt injections and a timeline of agentic offensive frameworks. Test-time scaling is also being studied systematically for visual generation.

## 2. Key Papers

### 🧠 Large Language Models

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Imitation Imports a Teacher's Mistakes; Selection Entrenches the Student's Own](http://arxiv.org/abs/2612.11691v1) | Liang Yue, Lekai Chen, Alvaro Velasquez et al. | Tracks teachers' natural mistakes as tracers to see what transfers across three post-training routes. It shows that distillation and selection propagate different kinds of errors, which matters for choosing post-training recipes. |
| [Many Benign Errors are Better than A Few Severe Ones: Evaluating Hallucination Severity](http://arxiv.org/abs/2612.11636v1) | Sanjana Ramprasad, Pranav Mani, Chenhao Tan et al. | Replaces binary hallucination labels with severity-aware evaluation of summaries that include inferences and implicatures. This better reflects modern LLM outputs and real-world harm. |
| [Outcome-Gated Reread Credit: Zero-Hyperparameter Token-Level Credit Assignment for Grounded RLVR](http://arxiv.org/abs/2612.11646v1) | Jinyuan Zhang | Targets credit at the specific unsupported tokens in mixed failures, rather than penalizing the whole rollout as GRPO does. It needs no extra hyperparameters, so it is easy to adopt for grounded generation. |
| [What Learned KV-Cache Compensation Actually Repairs](http://arxiv.org/abs/2612.11620v1) | Satyam Rai | Analyzes what learned compensation for discarded tokens fixes in compressed KV caches. The findings help explain why training-free compensation helps little. |

### 🤖 Agents & Reasoning

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Action Decision Models for Computer Use](http://arxiv.org/abs/2612.11711v1) | Zixian Ma, Piotr Teterwak, David An et al. | Trains models on action preferences derived from a teacher's privileged lookahead. The same preferences serve both test-time scaling and actor improvement. |
| [When Knowledge Goes Stale: Evaluating and Repairing Externalized Knowledge in GUI Agents under Environment Drift](http://arxiv.org/abs/2612.11614v1) | Jinmyeong An, Solee Im, Seonjeong Hwang | Introduces WebArena-Drift, which changes UI elements and workflows while keeping tasks feasible. It exposes how memory-augmented agents are misled by stale knowledge. |
| [Beyond Error Detection: Uncertainty Reveals Repairability at Tool-Selection Boundaries](http://arxiv.org/abs/2612.11599v1) | Wenrui Xu | Shows that uncertainty signals where to intervene but not whether a stronger model will repair the error. This refines escalation policies for tool-using agents. |
| [Customizing Agents from Past Trajectories: An Interaction Design Space and Self-Grounded Probe](http://arxiv.org/abs/2612.11660v1) | Ningzhi Tang, Runxiang Cheng, Alan Ross et al. | Studies the UX of mining session trajectories into AGENTS.md rules and skills. It addresses the under-explored interaction layer of agent customization. |
| [Short Hops, Long Plans: Training-Free Long-Horizon Planning with JEPA World Models](http://arxiv.org/abs/2612.11606v1) | Tal Oved, Lior Wolf | Diagnoses why JEPA planning drops from 92% to 17% on PushT as goals get farther away. It offers a training-free fix for long-horizon planning. |

### 🔧 Methods & Frameworks

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [How Should We Scale Visual Generation at Test Time? Depth, Breadth, and Hybrid Strategies](http://arxiv.org/abs/2612.11710v1) | Shantanu Jaiswal, Mihir Prabhudesai, Nikash Bhardwaj et al. | Systematically compares test-time scaling strategies by accuracy, latency, cost and quality. It gives practical guidance on combining depth and breadth. |
| [Armil: Verifiable Recursive Self-Improvement of AI Infrastructure](http://arxiv.org/abs/2612.11567v1) | Xingyu Yi, Chen Zhao, Yunshen Zhou et al. | Gates self-optimized kernels and runtimes on more than aggregate metrics, to catch silent numerical errors. This is a safety mechanism for LLM-driven infrastructure optimization. |
| [Credit Without Context: Rethinking Execution Accuracy in Retrieval-Augmented Text-to-SQL](http://arxiv.org/abs/2612.11688v1) | Arjun Rao, Nishant Gopinath | Shows that execution-match scores overestimate performance when models can't rely on familiar names and key values. It calls the standard benchmark practice into question. |
| [The AI Efficient Market Hypothesis: Ensemble Arbitrage and Model Monoculture](http://arxiv.org/abs/2612.11677v1) | Surbhi Goel, Meena Jagadeesan, Michael Kearns et al. | Asks whether combining cheaper models can beat the best single model at a given price. It uses a no-arbitrage framing to analyze model markets and monoculture. |

### 📊 Applications

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Obfuscation as the Next Stage of Prompt Injections](http://arxiv.org/abs/2612.11588v1) | Andrei Baroian, Jie Zhang, Avital Shafran et al. | Builds Dolos, an adversary that obfuscates prompt injections the way malware evolved. It warns that plain-text defenses will not last. |
| [Cyber Security in the Age of Attack Agents: A Timeline and Analysis of Agentic Offensive Frameworks, 2024 to 2026](http://arxiv.org/abs/2612.11607v1) | Xavier Bellekens | Charts how LLM-driven intrusion tools went from research prototypes to routine criminal and state tooling. It is a useful reference for defenders. |
| [MIRAGE: Unlocking Proactive Video Understanding from Image Streams](http://arxiv.org/abs/2612.11602v1) | Moritz Böhle, Hedi Ben Younes, Hala Chafik et al. | Uses synthetic data generation to teach streaming video assistants when to speak and what to remember. It works around the lack of dense temporal annotation. |

## 3. Research Trend Signal

Three directions stand out. First, **agent robustness under change**: WebArena-Drift, uncertainty-as-repairability, and learned action preferences all treat agent failures as distribution shift or decision-quality problems rather than capability gaps. Second, **evaluation skepticism**: papers argue that standard metrics such as text-to-SQL execution match, binary hallucination labels and aggregate promotion gates hide important failure modes. Third, **safety of autonomous systems that improve themselves**. Armil's verifiable self-improvement, the obfuscated-injection work and the offensive-agent timeline all reflect growing concern about agents acting on their own code and infrastructure. There is also a steady stream of finer-grained RL credit assignment and of test-time compute allocation work, now reaching visual generation.

## 4. Worth Deep Reading

1. **[Action Decision Models for Computer Use](http://arxiv.org/abs/2612.11711v1)**: It targets a central bottleneck in computer-use agents, which is choosing actions that advance the task. Reusing one preference model for test-time scaling and actor training is a practical idea.
2. **[Imitation Imports a Teacher's Mistakes; Selection Entrenches the Student's Own](http://arxiv.org/abs/2612.11691v1)**: Using teacher errors as tracers is a clever way to measure transfer. The findings bear directly on distillation and RL post-training pipelines.
3. **[Armil: Verifiable Recursive Self-Improvement of AI Infrastructure](http://arxiv.org/abs/2612.11567v1)**: As models start optimizing their own kernels and runtimes, verification beyond aggregate metrics becomes a core safety question. The paper addresses it concretely.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*