# AI Open Source Trends 2026-12-07

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-06 16:06 UTC

---

# AI Open Source Trends Report: 2026-12-07

**Data caveat:** The trending list shows ⭐0 for every repo, so total stars are missing there and appear as "n/a" below. Many topic-search star counts look inflated. Several repos created within days report 10k–95k stars, so treat those totals as weak signals.

## 1. Finds

- **[RinDig/icm-architect](https://github.com/RinDig/icm-architect)** is an agent skill that turns a process or problem into an "ICM workspace", where folder structure acts as the agent's architecture. It can also restructure an existing folder that way. It suits people building agents on Claude Code or Codex who want a convention for organizing context. It had the biggest jump on the list today (+2,810), but the idea is new and unproven.
- **[jundot/omlx](https://github.com/jundot/omlx)** is an LLM inference server for Apple Silicon with continuous batching and SSD caching, managed from the macOS menu bar. It's for Mac users who want a local OpenAI-style server that serves several requests at once and spills the cache to disk. That makes it more than a single-user chat wrapper.
- **[Niko1221/Strata](https://github.com/Niko1221/Strata)** is a C++ inference engine that claims one-click installs on Windows, Linux and Mac across Intel, AMD, Nvidia and Apple hardware. It's for people who want big models on mixed consumer hardware. It gained +1,171 today, but the README is the only evidence so far. Benchmark it against llama.cpp before trusting the claims.
- **[thesysdev/openui](https://github.com/thesysdev/openui)** is an open standard for generative UI, where a model emits UI structure rather than text. Front-end and agent developers building rich agent responses should look at it. It's worth watching if it gets adoption beyond one vendor.
- **[yetone/magpie](https://github.com/yetone/magpie)** pools several paid coding-plan subscriptions (Claude, ChatGPT, Copilot, GLM, Kimi) and fails over to the next when one runs out. It works with agents such as Claude Code and Codex. Heavy coding-agent users hitting quota walls would want it. Check the terms of service of each plan before using it, since pooling subscriptions may violate them.
- **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** does black-box cost control for coding agents, learning from past experience to cut token spend. It's for teams with agent bills they need to reduce. It's from a credible org, so it's more likely to be real than most repos here.

**Likely hype or inflated:** [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) claims unlimited free frontier models with no key or login, and shows 95,199 stars. That suggests star inflation, and the free access is probably a proxy or something worse. Several other "dsh" (DeepSeek Harness) plugin repos show similar patterns. [andrewyng/openworker](https://github.com/andrewyng/openworker) has no description in the data, so I can't say what it does. The author is well known, which makes it worth a look.

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Niko1221/Strata](https://github.com/Niko1221/Strata) | C++ | n/a (+1,171) | Inference engine that claims to run big models on Intel, AMD, Nvidia and Apple hardware with a one-click install. Fast mover today, but claims need independent benchmarks. |
| [jundot/omlx](https://github.com/jundot/omlx) | Python | n/a (+307) | Apple Silicon LLM server with continuous batching and SSD caching, run from the menu bar. Useful for serving concurrent local requests on a Mac. |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | TypeScript | n/a (+405) | Gives coding agents access to Chrome DevTools through MCP. Lets agents debug and inspect live pages. |
| [thesysdev/openui](https://github.com/thesysdev/openui) | TypeScript | n/a (+1,055) | Open standard for generative UI. Aims to give agent-driven interfaces a shared format. |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 46,165 | Pools multiple coding-plan subscriptions and fails over between them. Works under Claude Code, Codex and Claude Desktop. |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Python | 8,426 | Black-box, experience-driven cost control for coding agents. Backed by Microsoft. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Python | 14,662 | 41 FFmpeg tools with a machine-readable contract and MCP server, running locally. Gives coding agents cut, caption and export abilities. |
| [Nimbleway/webrouter](https://github.com/Nimbleway/webrouter) | Python | 1,653 | Open standard connecting agents to the web. Early, and the vendor is the main backer. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | Python | n/a (+2,810) | Agent skill that designs a problem as a folder-structured workspace, or restructures an existing folder. Top gainer today. |
| [andrewyng/openworker](https://github.com/andrewyng/openworker) | Python | n/a (+498) | No description in the data. The author's name is driving attention, so check the README. |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | n/a (+73) | Autonomous hacking agent for red-team work. Use only on systems you are authorized to test. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 6,964 | Personal agent with its own computer that handles invoices and call prep on real websites, and asks before acting. From the n8n team, so credible. |
| [simplexai-labs/linger](https://github.com/simplexai-labs/linger) | TypeScript | 6,266 | Personal agent that runs fully on your PC, built on model–harness co-design. Local-first alternative to cloud assistants. |
| [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | Python | 7,555 | Infrastructure for continually self-improving agents. Interesting direction, though the data gives few details. |
| [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop) | TypeScript | 7,171 | Lets CLI agents pick up work in the background and only ping you for decisions. Addresses the "agent waits for me" problem. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,191 | Lets MCP agents use an iPhone or Android phone with you in the loop. Notable because DIYgod is an established maintainer. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | Python | n/a (+736) | Fully local ElevenLabs alternative covering voice cloning, dubbing, dictation and audiobooks in 646 languages. The language count is a big claim to verify. |
| [openfilm/openfilm](https://github.com/openfilm/openfilm) | TypeScript | 10,429 | Turns a coding agent into a video agent, with editors to change its output. |
| [wangzan101/Mika](https://github.com/wangzan101/Mika) | Kotlin | 10,869 | On-device Android agent that operates apps and the web. Part of a wave of phone-controlling agents. |
| [Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth) | Python | 8,243 | Agent skill that finds where a photo was taken using map, elevation and street-view data, and shows its work. A privacy-relevant capability. |
| [rehan-remade/universal-modder](https://github.com/rehan-remade/universal-modder) | Python | 10,071 | Skills and tools that let Claude Code mod PC games, including reverse engineering and asset generation. Niche but concrete. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | Python | n/a (+476) | Local UI to run and train LLMs and diffusion models, with GGUF and MLX support. Already well known, so the news is the UI and the new model support. |
| [bojieli/ai-infra-book](https://github.com/bojieli/ai-infra-book) | Python | 8,619 | Open-source Chinese book that derives LLM inference and training system design quantitatively. Includes calculation tools and experiments. |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | JavaScript | 95,199 | Plugin claiming free unlimited access to frontier models with no key. Treat as suspect given the star count. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Zleap-AI/SAG-Wiki](https://github.com/Zleap-AI/SAG-Wiki) | Rust | 1,793 | Lightweight knowledge base for people and agents, claiming fast indexing and precise retrieval. |
| [crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) | Python | 355 | Turns documents into a readable Markdown wiki that answers with citations. Reports 63% fewer LLM tokens. These are self-reported figures. |
| [FengZhenfei/carrel](https://github.com/FengZhenfei/carrel) | Python | 770 | Ontology-augmented generation for agents. |
| [Dongbumlee/ontosmith](https://github.com/Dongbumlee/ontosmith) | Python | 310 | Builds governed knowledge graphs where each fact is traceable to its evidence. |
| [YOLOW92/pagesift](https://github.com/YOLOW92/pagesift) | Rust | 322 | Local-first web and document ingestion engine with MCP, Python and Node bindings. |
| [FuRongJun-1999/dsh-memory](https://github.com/FuRongJun-1999/dsh-memory) | Python | 780 | Local long-term agent memory stored as Markdown, with reviewed writes and evidence-backed recall. |

## 3. Trend Signal Analysis

The strongest signal is **tooling around coding agents**, not new models. Skills (ffmpeg-skill, geo-sleuth, icm-architect, blender-skills), MCP servers (chrome-devtools-mcp, pinky) and cost or quota tools (magpie, TokenEconomizer) dominate both the trending list and the topic results. People are extending Claude Code, Codex and similar agents rather than building new frameworks.

Three directions are new or growing:

1. **Agents that drive phones and real websites.** pinky, Mika, nod and the ESP32 iPhone agent all put agents on consumer devices.
2. **Local inference outside CUDA.** Strata and omlx target mixed hardware and Apple Silicon. Unsloth's move to a local UI that runs and trains models points the same way.
3. **Conventions for agent context.** ICM workspaces, Markdown memory and wikis, and ontology-based retrieval all try to give agents structured, inspectable state.

A "DeepSeek Harness" (dsh) plugin ecosystem also appears, with many near-identical repos. Its star counts look implausible, so it may reflect manipulation rather than organic adoption.

Several repos cite recent models (DeepSeek V4.1, Kimi K3, Gemma 4, Qwen4), which fits the ongoing churn of open-weight releases. Several "Grok Bot alternative" clones also appear, suggesting a recent closed bot product is being copied.

## 4. Community Hot Spots

- **Agent skills as a distribution format.** Skills for video, 3D, SEO and mapping are being published for every major coding agent. A small, focused skill is now a viable way to ship a tool.
- **Local inference on mixed hardware.** Evaluate [Strata](https://github.com/Niko1221/Strata) and [omlx](https://github.com/jundot/omlx) against your current llama.cpp or Ollama setup.
- **Agent cost and quota management.** [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) and [magpie](https://github.com/yetone/magpie) address a real pain point. Check the terms of service before pooling subscriptions.
- **Agent context architecture.** [icm-architect](https://github.com/RinDig/icm-architect), [dsh-memory](https://github.com/FuRongJun-1999/dsh-memory) and [llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) are competing ways to structure what agents remember.
- **Generative UI standards.** [openui](https://github.com/thesysdev/openui) is worth tracking to see if other vendors adopt the format.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*