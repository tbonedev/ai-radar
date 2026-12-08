# AI Open Source Trends 2026-12-09

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-08 19:16 UTC

---

# AI Open Source Trends Report, 2026-12-09

**Data caveat:** The trending list reports total stars as 0, which means the total is missing. Those rows show "n/a" with only the daily gain. Many topic-search star counts look inflated. Examples are a 96k-star plugin repo with no track record and several near-identical "dsh-*" repos. I treat those totals as weak evidence.

## 1. Finds

- **[magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)** (+1,416 today)
  - It is a Rust inference engine that spreads a model's layers across GPU, system RAM and SSD. That lets models bigger than your VRAM run on Apple Silicon, NVIDIA, AMD, Intel or plain CPU.
  - It suits anyone running local models on ordinary hardware who is blocked by memory limits. Judge it by real tokens/sec on SSD-offloaded models, which the description doesn't give.
- **[jesdga95/basalt](https://github.com/jesdga95/basalt)** (+616 today)
  - It is a C++ local inference engine tuned specifically for NVIDIA Blackwell GPUs.
  - It is worth a look if you own Blackwell hardware and want throughput beyond generic llama.cpp-style runtimes. It is narrow in scope and unproven, so benchmark it before adopting.
- **[thesysdev/openui](https://github.com/thesysdev/openui)** (+1,182 today)
  - It pitches itself as an open standard for generative UI. Models emit structured UI that the app renders, instead of plain text.
  - Frontend and agent developers building chat or agent products with rich interactive output would use it. It may stay a niche spec unless other frameworks adopt it.
- **[RinDig/icm-architect](https://github.com/RinDig/icm-architect)** (+1,704 today)
  - It is an agent skill that turns a process or problem into an "ICM workspace". That means a folder structure used as the agent's architecture, or a restructuring of an existing folder into one.
  - It suits Claude Code and similar agent users who want repeatable project scaffolding. The idea is interesting, but the gain is large relative to the visible description, so check that the content is substantive.
- **[jackwener/OpenCLI](https://github.com/jackwener/OpenCLI)** (+576 today)
  - It turns websites into CLI commands and drives your logged-in Chrome. It ships 170+ site adapters plus general browser primitives for agents such as Claude Code and Cursor.
  - It helps people who want agents to act on authenticated sites without writing scrapers. Review the security model first, since the agent uses your real sessions.
- **[goodnight000/api-anything](https://github.com/goodnight000/api-anything)** (4,333 stars)
  - It learns a site's own frontend calls and exposes the site as an API an agent can call. It claims to heal itself when the site changes.
  - It is useful to agent builders who keep hitting sites with no API. The self-healing claim needs testing.

**Likely hype or empty shells:** [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) claims unlimited free frontier models with no key. That is a red flag for a plugin repo. It has 96,043 stars, and a cluster of "dsh-*" repos shows similar patterns. The "awesome-jev-*" lists and the Roblox/OmniTag SEO-style repos look promotional.

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | Rust | n/a (+1,416) | Inference engine that splits models across GPU, RAM and SSD for everyday machines. The biggest daily gain among the infrastructure projects. |
| [jesdga95/basalt](https://github.com/jesdga95/basalt) | C++ | n/a (+616) | Local inference engine optimized for NVIDIA Blackwell. A hardware-specific bet worth benchmarking. |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | TypeScript | n/a (+400) | Chrome DevTools exposed to coding agents through MCP. First-party tooling that gives agents debugging and inspection of a live browser. |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | JavaScript | n/a (+576) | Site adapters and browser primitives that let agents use a logged-in Chrome. Covers 170+ sites. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Python | 15,178 | 41 local FFmpeg tools with an MCP server for Claude Code, Cursor and Codex. Needs no cloud or API keys. |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | Rust | 13,739 | A 1.2 MB pure-Rust 3D modeling engine with CLI and MCP, pitched as a headless-Blender alternative for agents. |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 46,911 | Pools several paid AI plans and fails over when one runs out. Check provider terms before use. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | Python | n/a (+1,704) | Skill that designs a process as a folder-structured agent workspace. Top daily gain in the set. |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | TypeScript | n/a (+222) | Multi-agent swarm harness with memory and federation, integrating Claude Code and Codex. Broad claims, so verify depth. |
| [andrewyng/openworker](https://github.com/andrewyng/openworker) | Python | n/a (+241) | No description provided, but it comes from Andrew Ng's account. Wait for a README before judging it. |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | n/a (+713) | Autonomous red-team hacking agent. Dual-use, so run it only against systems you are authorized to test. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 7,187 | Personal agent with its own computer that works on real websites and asks before acting. Runs locally with a model you choose. |
| [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop) | TypeScript | 7,270 | Lets CLI agents pick up work in the background and only ping you for decisions. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,271 | Lets MCP agents operate an iPhone or Android phone with you in the loop. |
| [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | Python | 7,549 | Infrastructure for continually self-improving agents. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [thesysdev/openui](https://github.com/thesysdev/openui) | TypeScript | n/a (+1,182) | Open standard for generative UI. Large daily gain for a spec-level project. |
| [openfilm/openfilm](https://github.com/openfilm/openfilm) | TypeScript | 10,564 | Turns any coding agent into a video agent, with editors for tweaking the output. |
| [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 2,211 | Screen recorder that passes transcripts, key moments and screenshots to coding agents. |
| [wangzan101/Mika](https://github.com/wangzan101/Mika) | Kotlin | 11,032 | On-device Android agent that operates apps and the web. |
| [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) | Swift | 5,983 | Controls a real iPhone with a $7 ESP32 acting as USB HID, using any OpenAI-compatible vision model. |
| [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | Python | 17,200 | Breaks videos down shot by shot into an open VIDEO.md format. |
| [oil-oil/oil-ui](https://github.com/oil-oil/oil-ui) | Python | 4,459 | UI design skill that compares directions and refines against real screenshots. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | Python | n/a (+464) | Local UI to run and train LLMs and diffusion models. Lists GGUF, MLX, Qwen4, DeepSeek-V4.1 and Gemma 4 support. |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | Python | n/a (+219) | Learning curriculum for AI engineering. Useful as a reference, not a tool. |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | Assembly | 6,716 | Bare-metal UEFI x86-64 and SASS stack claiming Qwen4-35B-A3B at 150 tok/s on one RTX 3090. A striking claim, so verify independently. |
| [bojieli/ai-infra-book](https://github.com/bojieli/ai-infra-book) | Python | 8,678 | Open-source book on quantitative LLM inference and training system design. Includes calculators. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Zleap-AI/SAG-Wiki](https://github.com/Zleap-AI/SAG-Wiki) | Rust | 1,809 | Lightweight knowledge base for people and agents that emphasizes fast indexing and precise retrieval. |
| [crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) | Python | 355 | Builds a Markdown wiki from documents and answers with citations. Its benchmark numbers are self-reported. |
| [Jatin-Roopchandani/LORE](https://github.com/Jatin-Roopchandani/LORE) | Python | 307 | GraphRAG and MCP reader that answers questions about your e-books with citations. It avoids spoilers beyond your chapter. |
| [FuRongJun-1999/dsh-memory](https://github.com/FuRongJun-1999/dsh-memory) | Python | 784 | Local long-term agent memory stored as Markdown, with reviewed writes and evidence-backed recall. |
| [YOLOW92/pagesift](https://github.com/YOLOW92/pagesift) | Rust | 322 | Local-first web and document ingestion engine exposing CLI, HTTP, MCP and bindings. |
| [FengZhenfei/carrel](https://github.com/FengZhenfei/carrel) | Python | 771 | Ontology-augmented generation for agents. |

## 3. Trend Signal Analysis

**Agent plumbing is drawing the most attention.** The largest daily gains are agent-facing tooling: icm-architect (+1,704), magnitude (+1,416), openui (+1,182) and Decepticon (+713). Behind them are OpenCLI, chrome-devtools-mcp and many MCP servers. The shift is from building agents to giving them capabilities, such as browsers, phones, FFmpeg and 3D engines. Almost every topic-search project names Claude Code, Codex or Cursor as its host.

**Skills are becoming a distribution format.** Many repos ship as "agent skills" for video, UI design, Blender, logos and geolocation, rather than as standalone apps. Folder-as-architecture (icm-architect) pushes this further.

**Local inference is splitting two ways.** Magnitude targets memory-constrained consumer machines. Basalt targets one specific GPU generation. This follows the steady release of open-weight models, including Qwen4, DeepSeek-V4.1, Gemma 4 and Kimi K3, which are named across the data. The pressure is to run them locally.

**Another cluster is "DeepSeek Harness" ("dsh") plugins.** It looks like a new coding-agent ecosystem. Many of the repos also have implausible star counts, so it may be partly promotional or manipulated.

**Open alternatives to a "Grok Bot" product** appear repeatedly (rakazo, OpenMausBot, CopilotKit/OpenBot, AnyModelBot). They look like fast clones, so expect most to be thin.

## 4. Community Hot Spots

- **Memory-tiered local inference ([magnitude](https://github.com/magnitudedev/magnitude)):** Offloading across GPU, RAM and SSD could widen who can run large models. Measure the speed penalty first.
- **Browser and device control for agents ([OpenCLI](https://github.com/jackwener/OpenCLI), [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp), [pinky](https://github.com/DIYgod/pinky)):** Agents are moving from APIs to real sessions and devices, so the security and permission model matters.
- **Generative UI standards ([openui](https://github.com/thesysdev/openui)):** A shared spec for model-emitted interfaces could matter if frameworks adopt it.
- **Agent skills as packaging ([icm-architect](https://github.com/RinDig/icm-architect), [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)):** Worth studying for how teams structure reusable agent capabilities.
- **Autonomous offensive security ([Decepticon](https://github.com/BitterSecurity/Decepticon), [ARTEX](https://github.com/BaaRai/ARTEX)):** These are active areas for authorized red-team work. They also raise misuse concerns, so use them only with explicit authorization.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*