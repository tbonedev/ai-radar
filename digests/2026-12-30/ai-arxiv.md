# ArXiv AI Research Digest 2026-12-30

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-30 14:51 UTC

---

# ArXiv AI Research Digest: 2026-12-30

*Based on 50 cs.AI, cs.CL and cs.LG submissions published 2026-12-29. The abstracts supplied were truncated, so results and claims below are as the authors state them and have not been checked against the full papers.*

## 1. Today's Highlights

Agent research is looking beyond task success to what happens along the way, including [risk retained in persistent memory](http://arxiv.org/abs/2612.47006v1), [covert communication through images](http://arxiv.org/abs/2612.46990v1) and [multi-turn coding reliability](http://arxiv.org/abs/2612.46964v1). Evaluation itself is under scrutiny, with papers questioning what [evaluation-awareness benchmarks](http://arxiv.org/abs/2612.47083v1) measure and whether [robot policy evaluators](http://arxiv.org/abs/2612.47170v1) actually pick the best policy. Efficiency work targets long contexts and consumer hardware, notably a [95B model at 2M context on one 32 GB GPU](http://arxiv.org/abs/2612.47041v1). Outside the LLM mainstream, one team reports that [Russian and Brazilian draughts are solved](http://arxiv.org/abs/2612.47009v1) as draws.

## 2. Key Papers

### 🧠 Large Language Models

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [Toner: Improving Muon and AdamW with Input Geometry](http://arxiv.org/abs/2612.47176v1) | Mohamad Amin Mohamadi, Kaiyue Wen, Tianhao Wang et al. | Introduces a lightweight preconditioning rule that accounts for the strong anisotropy of transformer layer inputs. This matters because standard pretraining optimizers such as Muon and AdamW do not explicitly model that geometry. |
| [False Witnesses: When Irrelevant Facts Change Transformer Answers](http://arxiv.org/abs/2612.47085v1) | Xianquan Yan, Kehan Liu, Hakan Akgün et al. | Studies how a true fact about the wrong entity can push a transformer toward a wrong answer. Its controlled two-step reasoning task isolates a failure mode relevant to prompts containing distracting context. |
| [Rethinking Evaluation Awareness in LLMs: What are we Measuring?](http://arxiv.org/abs/2612.47083v1) | Darpan Aswal | Examines whether benchmarks for evaluation awareness can support the interpretability tools used to monitor and steer it. This matters because models that detect testing and hide capabilities undermine human oversight. |

### 🤖 Agents & Reasoning

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [MemResidue: Measuring Risk Propagation in Evolving Agent Memory](http://arxiv.org/abs/2612.47006v1) | Jingxian Shuai, Xiaobin Tan, Qirui Chen et al. | Defines "memory residue", source-related risk that stays in memory even when the current outcome is safe, and proposes a three-task test for it. It shows why checking outputs alone may be insufficient for agents with persistent memory. |
| [Hidden in the Picture: Can Agents Secretly Communicate Through Images?](http://arxiv.org/abs/2612.46990v1) | Rohit Saxena, Pasquale Minervini | Tests whether VLM-based agents can hide messages in code-generated images without a pre-agreed encoding scheme. This probes a possible covert channel in multi-agent systems. |
| [EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots](http://arxiv.org/abs/2612.47105v1) | Xiangru Jian, Zhiang Wu, Lingwei Gu et al. | Targets two inefficiencies in computer-use agents: repetitive decoding output and fixed delays after actions. It applies lossless speculation to both tokens and screenshots to reduce latency and idle GPU time. |
| [InStep: Inline Non-intrusive Step Token for Error Prediction](http://arxiv.org/abs/2612.46940v1) | Djalil Chikhi, Amal Zouaq | Proposes an inline step token to predict reasoning errors from the generating model's own hidden states. This aims to avoid running a separate process reward model over the finished trace. |

### 🔧 Methods & Frameworks

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [ZeroLattice: Running a 95B Language Model at 2M Context on a Single 32 GB RTX 5090](http://arxiv.org/abs/2612.47041v1) | Chafik Moucharaf, Ashish Gupta, Prayush Adhikari | Addresses running a 95.2B-parameter MoE model, which needs 58 GB even in 4-bit, on a single consumer GPU. The authors argue that shrinking the routed expert weights alone misses the larger memory problem. |
| [Bifocal: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context Speculative Decoding](http://arxiv.org/abs/2612.47059v1) | Jikai Wang, Mingliang Zhang, Haolin Chu et al. | Splits drafter context into private nearby and shared distant KV for speculative decoding. It targets the trade-off between drafter memory cost and the distant context needed for high acceptance. |
| [RealCodeBench: Bridging the Gap Between Coding Agent Benchmarks and Real-World Experience](http://arxiv.org/abs/2612.46964v1) | Mengjie Ren, Guozhao Mo, Xingyu Li et al. | Introduces an interactive benchmark of 100 multi-turn coding tasks. It captures evolving requirements, supervision and rework that final-state benchmarks miss. |
| [Selection Regret: Validating Automatic Evaluators for Robot Policies](http://arxiv.org/abs/2612.47170v1) | Dongda Li, Senem Velipasalar | Proposes a decision-level audit of automatic evaluators in place of rank correlation alone. This asks the deployment-relevant questions of whether the top pick is best and what a wrong pick costs. |

### 📊 Applications

| Paper | Authors | Summary |
| :--- | :--- | :--- |
| [WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations](http://arxiv.org/abs/2612.47164v1) | Suhwan Choi, Jaeyoon Jung, Seonghu Jeon et al. | Presents a robot control model with memory and reasoning, trained from simulated demonstrations. It responds to a large zero-shot gap on RoboMME: 92.1% for GPT-6 Astra versus 2.6–18.5% for three open-weight models. |
| [PixelWorld: Physically Consistent Video Generation with Pixel Programming](http://arxiv.org/abs/2612.47147v1) | Siyuan Ma, Ruotian Peng, Yuntian Wang et al. | Explores pixel programming as a route to physically consistent video generation. It targets distortions that hybrid pipelines can introduce during 3D scene construction and diffusion rendering. |
| [Self-improving AI successfully performs spine interventions](http://arxiv.org/abs/2612.46970v1) | Blanca Inigo, Michelle Song, Zeli Ma et al. | Reports a self-improving AI system performing spine interventions. The motivation is that autonomy could let one provider treat several patients, though the excerpt does not show the experimental setting or scale. |
| [Russian and Brazilian draughts are solved](http://arxiv.org/abs/2612.47009v1) | Victor Naumik, Vasily Naumik | Reports a proof that both games are draws from the starting position. The computer search links the opening to endgame tables of over 600 billion positions and produces certificates. |

## 3. Research Trend Signal

Several submissions suggest a shift from measuring whether a system succeeds to asking whether the measurement supports the decision being made. Evaluation-awareness, robot-evaluator, dynamic-benchmarking ([DyBenchEval](http://arxiv.org/abs/2612.47046v1)) and coding-agent papers all question current evaluation practice. Agent safety is also broadening to state and interaction: what persists in memory, what passes between agents and who can tamper with decentralized inference ([Trojan Workers](http://arxiv.org/abs/2612.47153v1)). Efficiency research is increasingly system-specific, addressing KV memory, speculative drafting and GUI waiting time instead of model size alone. Smaller threads include theory on when structure or finite groups are learnable, and federated methods for clinical, safety and energy settings. These are signals from one day's sample of 50 papers, not established trends.

## 4. Worth Deep Reading

1. **[Rethinking Evaluation Awareness in LLMs](http://arxiv.org/abs/2612.47083v1):** Monitoring and steering results depend on the validity of the underlying benchmarks. Read it before relying on evaluation-awareness probes for safety claims.
2. **[MemResidue](http://arxiv.org/abs/2612.47006v1):** It separates safe behavior now from risk stored for later. That distinction is directly useful for anyone designing or auditing agents with persistent memory.
3. **[Russian and Brazilian draughts are solved](http://arxiv.org/abs/2612.47009v1):** A game-solving result is a substantial claim. The certificate and verification approach deserve close reading.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*