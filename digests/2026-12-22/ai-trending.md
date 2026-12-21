# AI Open Source Trends 2026-12-22

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-21 16:33 UTC

---

# AI Open Source Trends Report, 2026-12-22

Two notes on the data:
- Trending repos report "⭐0" total stars in the input, so I show "—" for their totals and keep today's gain.
- Several topic-search star counts look implausible. Examples are 100K+ stars on a "free model" installer and 68K on a phone harness. I flag these as suspect below and left them out of the tables.

## 1. Finds

- **[1jehuang/jcode](https://github.com/1jehuang/jcode)**: A coding-agent harness written in Rust, built to run many agents in parallel on one dev workflow. It suits people who find Node-based agent CLIs heavy, or who run several agent sessions at once. It gained +454 today. I can't judge quality from the description alone.
- **[HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core)**: Packs knowledge into a "Knowledge Image" pinned by digest, mounted locally over MCP, with a record of what was used. It needs no vector DB. It's for teams that need reproducible, auditable agent context, as in compliance or forensics. The idea is new, but it's early and unproven.
- **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)**: A black-box cost-control layer for coding agents, driven by experience. It targets people whose Claude Code or Codex bills are climbing. Having Microsoft behind it makes it more credible than most repos in this list.
- **[StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx)**: A local MCP server for retrieving from PDF, Word, PowerPoint and HTML, with no LLM at indexing time. It claims 97% on FinanceBench, matching PageIndex, and ~50 ms search. It's worth a try if you want RAG without embedding costs, but verify the benchmark claim yourself.
- **[fastrepl/anarlog](https://github.com/fastrepl/anarlog)**: A local-first AI meeting notepad in Rust/GPUI. It stores data in SQLite, has no meeting bot, and lets you bring your own key. It's a privacy-minded alternative to Granola, and it gained +791 today.
- **[google/GNM](https://github.com/google/GNM)**: Parametric human models and perception stacks, starting with a head model. It's of interest to graphics, avatar and vision engineers. It gained +1,826 today, though what's actually released is unclear from the description.

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Python | 9,570 | Cost control for coding agents that learns from past runs without touching model internals. Worth watching for token-budget pain. |
| [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | C++ | — (+482) | A distributed file system built for AI training and inference workloads. Well-known lab backing, and it's resurfacing on trending. |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 51,014 | Pools your Claude, ChatGPT, Copilot, GLM and Kimi plans and fails over when one runs out. Useful if you juggle subscriptions, but the star count is unusually high. |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | Rust | 8,130 | Finds slow code, tests a fix in a private copy and reports the time saved and the memory cost. It ships as a CLI, MCP server and plugin. |
| [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) | TypeScript | 6,118 | An MCP accelerator for Google Antigravity that claims -34% LLM turns and -31% token quota. The numbers are self-reported. |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | Python | — (+647) | An LLM vulnerability scanner for red-teaming models. It's established, but it's spiking again today. |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | JavaScript | — (+630) | A harness optimization system with skills, memory and security for Claude Code, Codex, Opencode and Cursor. Momentum is solid. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | Rust | — (+454) | A high-performance coding-agent harness for multi-agent development. Rust is an uncommon choice in this space. |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | Python | — (+752) | A catalog of 3,882+ agent skills with local discovery and plan preview, plus CLI, MCP and plugins. It's a big collection, so quality is probably uneven. |
| [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | TypeScript | — (+1,189) | An open-source pentest harness. The "#1" claim is marketing, and it needs authorization-aware use. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 7,871 | A personal agent with its own computer that works on real websites and asks before it acts. It comes from the n8n team. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,575 | Lets MCP agents drive an iPhone or Android phone with a human in the loop. A credible author makes it interesting. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | — (+302) | A personal trading agent. Treat it as experimental. |
| [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | Python | 7,615 | Infrastructure for continually self-improving agents. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | Python | — (+1,738) | A fully local ElevenLabs alternative covering voice cloning, dubbing, dictation and audiobooks. It claims 646 languages, which needs verification. |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | Rust | — (+791) | A bot-free, local SQLite meeting notepad with bring-your-own-key. It's a native alternative to Granola. |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | TypeScript | 8,326 (+1,919) | Cinematic launch films and motion design from code, directed by your coding agent. It has the largest gain today. |
| [google/GNM](https://github.com/google/GNM) | Python | — (+1,826) | Parametric human models and perception stacks, starting with GNM Head. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Python | 18,323 | 41 local FFmpeg tools with an MCP server for coding agents. No cloud and no API keys. |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Python | — (+110) | LLM-driven multi-market stock analysis with scheduled, low-cost runs. |
| [MengTo/Skills](https://github.com/MengTo/Skills) | HTML | — (+462) | Agent skills for designers building with Codex, Claude and Cursor. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | Assembly | 9,312 | A bare-metal UEFI "AI OS" in x86-64 NASM, claiming 150 tok/s on a 3090. It reads as extreme or experimental, and the model name is dubious. Treat it as a curiosity until it's reproduced. |
| [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | C++ | — (+482) | Storage infrastructure for training and inference data pipelines. |
| [google/GNM](https://github.com/google/GNM) | Python | — (+1,826) | A parametric model ecosystem, which is closer to ML research tooling than to an app. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) | JavaScript | — (+471) | A portable, digest-pinned Knowledge Image mounted over MCP, with usage proof and no vector DB. A fresh take on shared agent knowledge. |
| [StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx) | Python | 1,033 | Local MCP document retrieval with no LLM at indexing and ~50 ms search. It claims 97% on FinanceBench. |
| [Zleap-AI/SAG-Wiki](https://github.com/Zleap-AI/SAG-Wiki) | Rust | 2,219 | A lightweight knowledge base for people and agents with fast indexing. |
| [mirabase/mirabase](https://github.com/mirabase/mirabase) | TypeScript | 1,059 | Versioned shared files and knowledge for agents, with cited context per task. |
| [RustXNG/RustXNG](https://github.com/RustXNG/RustXNG) | Rust | 1,522 | A self-hosted SearXNG-based grounding engine for agents, with a JSON API. |
| [gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) | Rust | 1,725 | Turns text, PDFs, audio and video into a verified ontology with provenance. |

## 3. Trend Signal Analysis

**Agent skills and harnesses dominate.** Five of today's 16 trending repos are skill packs or agent harnesses: [agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills), [ECC](https://github.com/affaan-m/ECC), [jcode](https://github.com/1jehuang/jcode), [MengTo/Skills](https://github.com/MengTo/Skills) and [scenario-labs/skills](https://github.com/scenario-labs/skills). Topic search shows the same pattern: the `agent-skills` results cover video, 3D, Blender, UI design and Roblox, each targeting Claude Code, Codex, Cursor and Gemini CLI. Skills are becoming a distribution format, and "skill + MCP server + CLI" is the standard packaging.

**New directions.**
- **Creative generation by coding agents.** Examples are [cinetic](https://github.com/Leonxlnx/cinetic), [raea](https://github.com/shinyobjectz/raea), [openfilm](https://github.com/openfilm/openfilm) and several Rust 3D/CAD engines exposed through MCP, such as [sculta](https://github.com/wrong-nebula/sculta) and [solidcraft](https://github.com/tangency-labs/solidcraft). Agents now produce video and 3D from code instead of calling generative models.
- **Cost and context control.** [TokenEconomizer](https://github.com/microsoft/TokenEconomizer), [agy-fast](https://github.com/INK-Q/agy-fast), [magpie](https://github.com/yetone/magpie) and [knolo-core](https://github.com/HiveForensics-AI/knolo-core) treat tokens, subscriptions and context as things to manage.
- **Local-first apps.** Examples are [VoiceStudio](https://github.com/debpalash/VoiceStudio) and [anarlog](https://github.com/fastrepl/anarlog).

**Industry connection.** Many repos position themselves as "OpenAI Skydive" alternatives and build on DeepSeek, which suggests a recent computer-use or voice-agent launch and continued interest in DeepSeek-based stacks. That's an inference, since the data doesn't name an event.

**Quality caveat.** Several topic-search star counts (100K+ on a free-model installer, 65K on a TV debloater) look inflated or spam-driven. Don't use them as a popularity signal.

## 4. Community Hot Spots

- **Skills plus MCP packaging.** Try one or two skill packs, but audit what they execute before installing.
- **Agent cost governance.** [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) is the most credible entry, and it speaks to a real budget problem.
- **Verifiable, local agent context.** [knolo-core](https://github.com/HiveForensics-AI/knolo-core) and [pdfctx](https://github.com/StanislavV01/pdfctx) offer retrieval without vector DBs. Benchmark both on your own documents.
- **Rust-based agent and tooling stacks.** [jcode](https://github.com/1jehuang/jcode), [anarlog](https://github.com/fastrepl/anarlog) and the Rust CAD engines point to performance-sensitive agent infrastructure.
- **Local voice and meeting tools.** [VoiceStudio](https://github.com/debpalash/VoiceStudio) and [anarlog](https://github.com/fastrepl/anarlog) are practical privacy-first replacements for paid SaaS.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*