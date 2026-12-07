# AI Open Source Trends 2026-12-08

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-07 20:27 UTC

---

# AI Open Source Trends Report, 2026-12-08

**Data caveat:** The trending list reports total stars as 0 for every repo, so I show "n/a" for those totals and keep the "today" gains. Several topic-search repos also show star counts that look implausible for how new or niche they are, such as a free-model plugin at 95,636 stars. Treat star counts here as weak evidence.

---

## 1. Finds

- **[magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)** is a Rust inference engine that spreads a model across GPU, RAM and SSD so large models run on ordinary Macs and PCs. It targets Apple Silicon, NVIDIA, AMD, Intel or plain CPU. It suits people who want to run models larger than their VRAM without a workstation. It gained +1,026 today, but I'd benchmark it against llama.cpp offload before trusting it.
- **[jundot/omlx](https://github.com/jundot/omlx)** is an LLM inference server for Apple Silicon with continuous batching and SSD caching, managed from the macOS menu bar. It is for Mac users who want to serve a local model to several agents or clients at once. Most Mac tooling only handles one request at a time, so this fills a real gap.
- **[jesdga95/basalt](https://github.com/jesdga95/basalt)** is a C++ local inference engine tuned for NVIDIA Blackwell GPUs. It is for people with RTX 50-series or Blackwell data-center cards who want to try an engine built for that hardware. The data gives little detail, so check for benchmarks before investing time.
- **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)** is an agent skill that profiles your app and ports only the slow functions to Rust. It then checks that behavior matches the original. It supports Python, JS/TS, Ruby, Java, Go and others. It suits teams with a hot path that need a measured speedup without a full rewrite. The sibling [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) does a piece-by-piece full rewrite with the same equivalence checks.
- **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** is a black-box method for cutting token cost in coding agents, driven by past experience. It is for anyone whose Claude Code or Codex bills have become a line item. It comes from Microsoft and looks research-flavored, so expect a method more than a polished tool.
- **[goodnight000/api-anything](https://github.com/goodnight000/api-anything)** turns any website into an API an agent can call. It learns from the site's own frontend and re-learns when the site changes. It is for developers who need to automate sites that have no API. It overlaps with [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI), which exposes sites as CLIs through your logged-in browser. Both depend on scraping, which tends to be brittle and can break terms of service.

**Treat with suspicion:**
- [Niko1221/Strata](https://github.com/Niko1221/Strata) claims one-click big models on any Intel, AMD, Nvidia or Apple hardware. It gained +2,847 stars in a day on an apparently new repo, which is the biggest jump on the list. I'd wait for independent benchmarks.
- [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) promises unlimited free access to frontier models with no key. That is almost certainly a proxy or reverse-engineered access of uncertain legality and longevity, and its 95,636 stars look inflated.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | Rust | n/a (+1,026) | Open-source inference engine that tiers a model across GPU, RAM and SSD. It lets everyday hardware run models that would not fit in VRAM. |
| [Niko1221/Strata](https://github.com/Niko1221/Strata) | C++ | n/a (+2,847) | One-click local inference for Windows, Linux and Mac across all four major hardware vendors. It has the biggest daily gain here but no track record yet. |
| [jundot/omlx](https://github.com/jundot/omlx) | Python | n/a (+305) | Apple Silicon inference server with continuous batching and SSD caching, run from the menu bar. It enables multi-client local serving on a Mac. |
| [jesdga95/basalt](https://github.com/jesdga95/basalt) | C++ | n/a (+304) | Local inference engine optimized for NVIDIA Blackwell. Worth watching if you own that hardware. |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | TypeScript | n/a (+432) | Official Chrome DevTools exposed to coding agents over MCP. It is an established project, and today's gain shows steady adoption. |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Python | 8,452 | Experience-driven, black-box cost control for coding agents. It targets a growing pain, token spend. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Python | 14,974 | Local video editor for coding agents with 41 FFmpeg tools, a machine-readable contract and an MCP server. It needs no cloud or API keys. |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | Rust | 12,551 | A 1.2 MB pure-Rust headless Blender replacement for agents, with a CLI and MCP server. It is a notable "rebuild the tool for agents" example. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | Python | n/a (+1,292) | Agent skill that designs a process or restructures a folder into an "ICM workspace", using folder structure as agent architecture. The idea is interesting, but the data gives few details. |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | JavaScript | n/a (+713) | Agent skill for Claude Code, Codex and Cursor that turns a plan or codebase into interactive diagrams, with 10 diagram types and PR walkthroughs. |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | n/a (+751) | Autonomous red-team hacking agent. It is dual-use, so use it only on systems you are authorized to test. |
| [Infisical/infisical](https://github.com/Infisical/infisical) | TypeScript | n/a (+582) | Secrets and certificate platform that now covers AI-agent access. It is an established project, and the agent angle is the new part. |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | JavaScript | n/a (+217) | Turns websites into CLIs that agents drive through your logged-in browser. It is handy, but it depends on scraping. |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 46,564 | Pools several paid plans (Claude, ChatGPT, Copilot, GLM, Kimi) behind one endpoint and fails over when one runs out. It is useful, but check provider terms. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 7,081 | n8n's personal agent that runs on your machine and asks before acting on real websites. It comes from an established workflow vendor. |
| [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop) | TypeScript | 7,222 | Lets CLI agents pick up work in the background and only ask you when a decision is uncertain. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [thesysdev/openui](https://github.com/thesysdev/openui) | TypeScript | n/a (+1,306) | An open standard for generative UI, where models emit interface components instead of text. It was among the larger gainers today. |
| [openfilm/openfilm](https://github.com/openfilm/openfilm) | TypeScript | 10,494 | AI video agent that turns any coding agent into a video agent, with editors to adjust the output. |
| [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | Python | 16,987 | Breaks a video down shot by shot into an open VIDEO.md format. It tells you whether each shot was filmed, AI-generated or coded. |
| [wangzan101/Mika](https://github.com/wangzan101/Mika) | Kotlin | 10,954 | On-device Android agent that operates apps and the web for you. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,249 | Lets an MCP agent control an iPhone or Android phone with you in the loop. |
| [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) | Swift | 5,954 | Uses a $7 ESP32 for AirPlay "eyes" and USB HID "hands" so a vision model can use a real iPhone. It is a clever hardware hack. |
| [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 2,108 | AI-native screen recorder that gives coding agents the transcript, key moments and screenshots. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | Python | n/a (+483) | Local UI to run and train LLMs and diffusion models. It now lists newer models such as Qwen4, DeepSeek-V4.1 and Gemma 4. It is established, and the new model support is the news. |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | Assembly | 6,555 | Bare-metal UEFI "AI OS" that runs Qwen4-35B-A3B on one RTX 3090 in x86-64 NASM and SASS, claiming 150 tok/s. It is a stunt, and the claims need verification. |
| [bojieli/ai-infra-book](https://github.com/bojieli/ai-infra-book) | Python | 8,652 | Open-source Chinese book that derives LLM inference and training system design from hardware constraints. It includes calculation tools and experiments. |
| [modelscope/ms-cookbook](https://github.com/modelscope/ms-cookbook) | HTML | 553 | ModelScope cookbook covering model selection, inference, fine-tuning, evaluation, RAG and agents. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Zleap-AI/SAG-Wiki](https://github.com/Zleap-AI/SAG-Wiki) | Rust | 1,802 | Lightweight knowledge base for people and agents, with fast indexing and precise retrieval. |
| [crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) | Python | 355 | Turns documents into a readable Markdown wiki that answers with citations, and works with Ollama. It claims 63% fewer LLM tokens, which is self-reported. |
| [FuRongJun-1999/dsh-memory](https://github.com/FuRongJun-1999/dsh-memory) | Python | 783 | Local long-term memory for agents, stored as Markdown with reviewed writes and evidence-backed recall, exposed over MCP. |
| [FengZhenfei/carrel](https://github.com/FengZhenfei/carrel) | Python | 770 | Ontology-augmented generation for agents, a graph-flavored take on RAG. |
| [YOLOW92/pagesift](https://github.com/YOLOW92/pagesift) | Rust | 321 | Local-first web and document ingestion engine with CLI, HTTP, MCP and Python bindings. |
| [jzjzzzzzzz/agent-me](https://github.com/jzjzzzzzzz/agent-me) | Python | 635 | Distills your knowledge and decisions into an inspectable "agent twin". |

---

## 3. Trend Signal Analysis

**Local inference engines are the biggest story.** Strata, magnitude, omlx and basalt all appeared on trending the same day, and together they account for about 4,500 new stars. They share one goal: running large models on consumer hardware. The tactics differ. magnitude tiers a model across GPU, RAM and SSD, omlx adds SSD caching and batching on Apple Silicon, and basalt specializes for Blackwell. The common thread is moving the memory bottleneck onto cheaper storage. The new models listed in Unsloth's description (Qwen4, DeepSeek-V4.1, Gemma 4, MiniMax-H3) are large, which probably explains the demand.

**Agent skills are a distribution format.** The `agent-skills` topic is full of installable skills for Claude Code, Codex, Cursor, Gemini CLI and Copilot. Examples are archify, icm-architect, fast-anything and the Blender, Roblox and logo-design skills. Cross-agent compatibility is now a selling point.

**"Make X agent-callable" is a pattern.** chrome-devtools-mcp, sculta (Blender), api-anything, OpenCLI, pinky and esp32-iphone-agent all expose an existing tool, website or device to an agent.

**Cost and quota control is emerging.** magpie pools subscriptions and TokenEconomizer cuts spend, which suggests agent usage is hitting budgets.

**Many "DeepSeek Harness" (dsh) plugins** cluster in the topic results. They look like an ecosystem forming around one harness. Many have inflated star counts and little substance, so the signal is unclear.

---

## 4. Community Hot Spots

- **Tiered-memory local inference** ([magnitude](https://github.com/magnitudedev/magnitude), [omlx](https://github.com/jundot/omlx)). Test these if you want local serving without top-end GPUs. Compare throughput against llama.cpp, since the real gains are unproven.
- **Verified incremental rewrites** ([fast-anything](https://github.com/EL4CTEO/fast-anything), [rust-anything](https://github.com/erkamyaman/rust-anything)). Using an agent to port hot paths while checking behavior equivalence is a practical use of coding agents.
- **Agent cost control** ([TokenEconomizer](https://github.com/microsoft/TokenEconomizer), [magpie](https://github.com/yetone/magpie)). Spend is becoming a first-class problem for teams running agents all day.
- **Websites and apps as agent interfaces** ([api-anything](https://github.com/goodnight000/api-anything), [OpenCLI](https://github.com/jackwener/OpenCLI), [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)). This is where agent tooling is moving, but reliability and terms-of-service risk remain open.
- **Generative UI standards** ([openui](https://github.com/thesysdev/openui)). Watch whether it gains adoption beyond today's star spike.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*