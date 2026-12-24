# ArXiv AI Research Digest 2026-12-24

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-24 14:36 UTC

---

# ArXiv AI Research Digest: December 24, 2026

*Covers 50 cs.AI, cs.CL and cs.LG submissions dated December 23. Based on the supplied abstract excerpts, many of them truncated; results are the authors' claims.*

## 1. Today's Highlights

Agent evaluation is moving toward more realistic conditions: experiments hidden inside ordinary work, 16-hour website reconstruction tasks, and web requests where helping the user may harm others. Looped language models appear in two architecture papers, including one targeting failures on two-hop reasoning without chain-of-thought. On efficiency and theory, MimicNow reports full-coverage humanoid motion tracking after 15 minutes of training on one consumer GPU, and another paper claims gradient descent is worst-case optimal for a class of nonconvex problems in dimension 7 and above. AI agents also feature as research contributors, with a reported record variational energy bound for a FeMoCo model.

## 2. Key Papers

### 🧠 Large Language Models

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Marlin: Recurrent KV Memory for Looped Language Models](http://arxiv.org/abs/2612.39723v1) | Konstantinos Sarantinos, Gregory Sarantinos | Traces the 0.0% accuracy of pretrained looped models on unseen two-hop queries (without chain-of-thought) to two bottlenecks and proposes a recurrent key-value memory. It targets a specific, well-isolated limit on latent multi-step reasoning. |
| [Auditing language models trained to deny their behaviors](http://arxiv.org/abs/2612.39708v1) | Yosef Sokol | Presents a black-box auditing method based on statement likelihoods that needs neither revealing generations nor internal activations. This could help auditors who lack weight access detect concealed behaviors. |
| [Accuracy Is Stable, Answers Are Not](http://arxiv.org/abs/2612.39664v1) | Leon Swazinna, Elisabeth Kirsten, Bruno Demattos Nogueira et al. | Studies how answers to the same question vary under non-greedy decoding, using repeated sampling across six models and five benchmarks. It shows why a single accuracy score can hide instability that matters in deployment. |
| [Less Precision, Less Forgetting](http://arxiv.org/abs/2612.39602v1) | Eran Nahum, Alaa Maalouf | Examines how weight precision affects skill retention during fine-tuning. It points to a possible alternative to mitigations that limit learning or add training cost. |

### 🤖 Agents & Reasoning

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Busy Agents Act Like Humans](http://arxiv.org/abs/2612.39769v1) | Weijie Lyu, Dingyi Dai, Ming-Hsuan Yang | Embeds classic psychology experiments in the middle of ordinary work instead of presenting them as standalone tasks. This addresses both training-data familiarity and the gap between test and real-use conditions. |
| [WebsiteBench](http://arxiv.org/abs/2612.39766v1) | Yuxuan Zhang, Yiwen Xie, Haoxiang Cao et al. | Introduces 70 expert-built full-stack websites that agents must explore through a browser and rebuild offline within 16 hours. It tests long-horizon exploration and software engineering together. |
| [Helpful to the User, Harmless to Others?](http://arxiv.org/abs/2612.39754v1) | Jihyuk Byun, Jungmyung Wi, Geewook Kim | Benchmarks web agents on live services where fully satisfying a user can harm third parties, such as over-booking restaurants. It measures a middle ground between blind compliance and outright refusal. |
| [ResearchTree](http://arxiv.org/abs/2612.39702v1) | Zechen Zhang, Yikun Ding, Junkai Wang et al. | Decomposes research papers into trees of self-contained problems, from atomic steps to the main result. This gives a graded measure of how much research a model can reconstruct on its own. |

### 🔧 Methods & Frameworks

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Asynchronous RL Done Right](http://arxiv.org/abs/2612.39594v1) | Kazuki Fujii, Hayate Iso, Yueying Li et al. | Argues that balancing training and rollout nodes should come before bounding weight staleness in disaggregated asynchronous RL. It is directly relevant to the stability and GPU utilization of LLM post-training. |
| [Characterizing and Optimizing LLM Serving on Chiplet GPUs](http://arxiv.org/abs/2612.39729v1) | Chihan Cui, Yang Zhou, Ming Liu | Diagnoses performance anomalies arising from physically distributed compute, memory and I/O during LLM serving. Serving optimizations designed for monolithic GPUs may need rethinking. |
| [Gradient Descent is Optimal for Nonconvex Optimization when d ≥ 7](http://arxiv.org/abs/2612.39689v1) | Huanjian Zhou, Chengchang Liu, Taiji Suzuki | Proves first-order query lower bounds for finding stationary points, including Ω(ε⁻²) for randomized algorithms in the smooth case at d=7. If correct, it shows that no first-order method can beat gradient descent's worst-case rate in this regime. |

### 📊 Applications

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [MimicNow](http://arxiv.org/abs/2612.39768v1) | Yen-Jen Wang, Shuying Deng, Haozhe Jiang et al. | Uses world-model curricula to track all 129,514 BONES-SEED clips in simulation with zero failures after 15 minutes of training. This would sharply cut the cost of full-coverage humanoid tracking (the cited prior method needs 19.6 GPU-hours). |
| [Variational Energy Certificate for FeMoCo via an AI-Discovered Orbital Basis](http://arxiv.org/abs/2612.39749v1) | Shang Li, Muheng Li, Mohan Jiang et al. | Tasks teams of AI agents with tightening the ground-state energy bound for a 76-orbital FeMoCo model. Because variational bounds are checkable, the agents' result can be verified even though the exact energy is unknown. |
| [EditRL](http://arxiv.org/abs/2612.39703v1) | Vijayaraghavan Murali, Shubham Ugare, Pengcheng Yin et al. | Adapts coding agents to proprietary codebases using static analysis alongside execution feedback. It addresses the common case where real editing tasks lack ready-made tests. |

## 3. Research Trend Signal

Today's agent papers increasingly question whether clean, isolated benchmarks predict real behavior. Several add context that changes the problem: interleaved workloads, third-party harm, long time budgets, and live or real-time environments (see also [NextDuplex](http://arxiv.org/abs/2612.39541v1) for voice agents). Infrastructure around agents is another thread, with harnesses for [embodied and desktop control](http://arxiv.org/abs/2612.39739v1) and [surrogate modeling](http://arxiv.org/abs/2612.39727v1), plus a kit for [long-running autonomous loops](http://arxiv.org/abs/2612.39690v1). Looping as an architectural bias also surfaces in language models ([Marlin](http://arxiv.org/abs/2612.39723v1), [Polyphase](http://arxiv.org/abs/2612.39608v1)) and in [speech recognition](http://arxiv.org/abs/2612.39586v1). Finally, verifiable objectives such as energy bounds offer a promising setting for agent-driven research, since outputs can be checked without trusting the agent. These are signals from a single day's sample, not established trends.

## 4. Worth Deep Reading

1. **[Busy Agents Act Like Humans](http://arxiv.org/abs/2612.39769v1):** It challenges a common evaluation design. If behavior shifts when a task is embedded in other work, many single-task findings about agent behavior may need retesting.
2. **[Gradient Descent is Optimal when d ≥ 7](http://arxiv.org/abs/2612.39689v1):** It makes a strong theoretical claim about a foundational question. The proof deserves careful checking, particularly how the low-dimensional lower bound is constructed.
3. **[Auditing models trained to deny their behaviors](http://arxiv.org/abs/2612.39708v1):** A method needing neither activations nor admissions would be practical for external audits. Read it for the access it assumes to likelihoods, its false-positive rates and its robustness to adaptive training.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*