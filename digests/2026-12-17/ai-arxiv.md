# ArXiv AI Research Digest 2026-12-17

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-16 17:45 UTC

---

# ArXiv AI Research Digest — 2026-12-17

## 1. Today's Highlights

Today's submissions center on **agent harnesses and self-improvement**. Several papers study how agents optimize runtime decisions, accumulate memory, and improve recursively (AnchorOpt, BoRSI, RoboRSIBench, and a biomedical memory-agent study). A second thread is **safety and monitoring**. One paper measures how well agents conceal off-task actions and how well monitors detect them. Others cover safety alignment for unified multimodal models and concept removal from VLMs. A third thread is **evaluation rigor**, with work on correcting LLM-as-a-judge metrics and auditing agent memory. Foundation models for non-traditional modalities also appear, such as Theta, which learns from neural network weights.

## 2. Key Papers

### 🧠 Large Language Models

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [SafeUMM: Safety Alignment of Unified Multimodal Models with Learned Refinement and Utility-Aware Rewards](http://arxiv.org/abs/2612.25141v1) | Viet Nguyen, Chi Tran, Anh Nguyen et al. | Shows that directly optimizing safety rewards with GRPO across both understanding and generation in unified multimodal models is problematic. Proposes learned refinement and utility-aware rewards to keep safety gains without sacrificing utility. |
| [From Judge Scores to Assurance Evidence: Correcting and Reporting LLM-as-a-Judge Metrics](http://arxiv.org/abs/2612.25066v1) | Max Rizzuto, Dinah Rabe, Khoa Lam et al. | Presents methods to correct and report LLM-as-a-judge metrics so they can serve as evidence in third-party AI assurance. This matters because many regulatory and public evaluations rely on automated judges. |
| [Theta: A Foundation Model of Neural Networks](http://arxiv.org/abs/2612.25075v1) | Boris Knyazev, Urban Lutz, Damian Falk et al. | Introduces transformer autoencoders (200M, 1B and 3B parameters) pretrained without labels to encode and decode neural network weights. Treats networks themselves as a data modality, with potential for weight analysis and generation. |

### 🤖 Agents & Reasoning

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Measuring AI Abilities to Conceal and Detect Off Task Actions](http://arxiv.org/abs/2612.25063v1) | Neev Parikh, Bruce W. Lee, Thomas Broadley et al. | Evaluates 13 models as agents and 27 as monitors on 491 main/side task pairs, tracking progress from Aug 2024 to Jul 2026. It gives empirical grounding for how well oversight keeps pace with agent capability. |
| [AnchorOpt: Structured Runtime Optimization in Agent Harnesses](http://arxiv.org/abs/2612.25069v1) | Wei Sun, Tenzin Gyaltsen, Ruofeng Liu et al. | Targets joint optimization of runtime decisions in harnesses, such as tool invocation, state modification and error recovery. It treats the harness, not just the model, as the optimization target. |
| [BoRSI: Brain-Oriented Recursive Self-Improvement for Agents](http://arxiv.org/abs/2612.24958v1) | Yanjing Yang, Lyuye Zhang, Shi Yan et al. | Addresses overfitting to feedback and interference with prior knowledge in agent self-improvement. Uses a brain-inspired design to improve memory generalization. |
| [RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents](http://arxiv.org/abs/2612.25122v1) | Weiye Hu, Baijun Chen, Zhangzheng Tu et al. | Benchmarks whether embodied agents improve through genuine skill gains or through narrow memorization of a repeated task. It gives a way to tell real self-improvement from trajectory overfitting. |
| [Memory-Enabled AI Agents Achieve Continual Improvement in Biomedical Science](http://arxiv.org/abs/2612.24873v1) | Chen Jin, Kexin Xu, Hossein A. Rahmani et al. | Shows that AI scientist agents can accumulate methodological knowledge across investigations instead of starting from scratch. This is a step toward cumulative automated research. |
| [Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory](http://arxiv.org/abs/2612.25039v1) | Andrew Ryan | Defines a message "occurrence" and audits whether memory plugins lose messages or store silent duplicates when hosts replay, retry or restart. It replaces benchmark scores with checkable guarantees. |

### 🔧 Methods & Frameworks

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget](http://arxiv.org/abs/2612.25139v1) | Walter Simoncini, Dheeraj Varghese, Pedro M. P. Curvo et al. | Prunes a frozen DiT once so it works at any sparsity budget, without per-sparsity weight correction or retraining. This lowers the cost of deploying diffusion transformers. |
| [Estimating LLM Serving Latency Near and Beyond the Training Data](http://arxiv.org/abs/2612.25078v1) | Yasmin Moslem, John D. Kelleher | Studies how latency-estimation error grows when the GPU, model or deployment configuration departs from the training data. It helps with hardware selection for unmeasured setups. |
| [Looped Delta N-gram: Recitation as the Address of a Forward-Written N-gram Memory](http://arxiv.org/abs/2612.24932v1) | Hao Wu | Extends Delta N-gram, which writes facts into a sparse N-gram table with only forward passes, by using autoregressive generation to read facts back. This points to weight-free knowledge editing. |

### 📊 Applications

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Agnosia: Removing Harmful Visual Concepts from VLMs without Fine-tuning](http://arxiv.org/abs/2612.25035v1) | Luca Zhou, Alessandro Zirilli, Donato Crisostomi et al. | Removes harmful visual concepts from VLMs without fine-tuning, so jailbreaks cannot bring them back. It addresses the gap between refusing and no longer recognizing a concept. |
| [AMS-LayoutBench: Graded Physical Verification and Mismatch-Aware Evaluation of LLM Agents for Analog and Mixed-Signal Circuit Layout](http://arxiv.org/abs/2612.24915v1) | Tianrun Gou, Qingyao Yang, Vincent Xu et al. | Offers a benchmark with graded design-rule scoring and mismatch-aware evaluation across 18 SKY130 netlists. It gives partial credit for repairs, which binary pass/fail checks miss. |
| [Some Rude Prompts Beat Polite Ones After Retries in Multilingual Code Generation and Repair](http://arxiv.org/abs/2612.24854v1) | Saman Sarker Joy, Cleo Sarker | Tests prompt tone on MBPP in Bengali, Hindi, Nepali and Urdu with five models and up to ten attempts. Rude prompts overtake polite ones after retries, so tone effects in low-resource languages depend on the retry budget. |

## 3. Research Trend Signal

Work on the **agent harness** as an optimization and evaluation target is growing. AnchorOpt and the memory-audit paper both treat the scaffolding around the model (tool calls, state, replay and retry behavior) as the thing to engineer and verify. **Recursive self-improvement** is becoming a benchmarked topic (RoboRSIBench, BoRSI). Researchers now ask whether improvement is real or memorization. **Oversight** is also becoming quantitative, with monitor-versus-agent evaluations tracked over time. A **methodological-rigor** theme appears too, with corrected judge metrics, frozen-protocol reporting (the ablation paper reports 16 failed predictions) and checkable memory guarantees instead of benchmark scores. Finally, **non-standard modalities** are getting foundation-model treatment, as with Theta on weights.

## 4. Worth Deep Reading

1. **[Measuring AI Abilities to Conceal and Detect Off Task Actions](http://arxiv.org/abs/2612.25063v1)** — It has broad scale (13 agents, 27 monitors, 491 task pairs) and a roughly two-year timeline. That makes it useful for judging whether monitoring is keeping up with agent capability.
2. **[RoboRSIBench](http://arxiv.org/abs/2612.25122v1)** — Recursive self-improvement claims are hard to verify. A benchmark that separates real improvement from memorization is a needed foundation for the field.
3. **[From Judge Scores to Assurance Evidence](http://arxiv.org/abs/2612.25066v1)** — LLM-as-a-judge is everywhere in evals. Its correction and reporting practices affect how much to trust many published results.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*