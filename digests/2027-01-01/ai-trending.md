# AI Open Source Trends 2027-01-01

> Sources: GitHub Trending + GitHub Search API | Generated: 2027-01-01 15:32 UTC

---

# AI Open Source Trends Report: 2027-01-01

*Based only on the supplied listing. I haven't opened or tested any of these repos, so capability and benchmark claims are the authors' own. Trending entries show a total of 0, which looks like missing data, so only today's gain is given for them.*

## 1. Finds

- **[NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator)** (+153 today) checks agent skills and plugins through quality gates, security scans, semantic overlap detection and live runs that measure how a skill changes agent behavior. It's for teams keeping an internal skill library who need CI evidence that a skill helps and is safe to ship.
- **[StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx)** (1,205 stars) is a local MCP server that retrieves from PDF, Word, PowerPoint and HTML without using an LLM at indexing time. It suits anyone whose document RAG indexing is too slow or costly, though its "97% on FinanceBench" and "~50 ms" figures need checking on your own corpus.
- **[Aero-by-AI/live-weights](https://github.com/Aero-by-AI/live-weights)** (333 stars) edits and inspects the weights of a running GGUF model without reloading or retraining. It's for interpretability experimenters and people debugging local models, and should be treated as a research tool, not a fine-tuning substitute.
- **[OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp)** (58 stars) wraps APIs, databases, queues, files or code as an audit-logged MCP server. It's for engineers exposing internal systems to agents; review what each generated server permits before connecting production data.
- **[OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o)** (+365 today) is a multimodal model described as seeing, listening and speaking while thinking and acting. Voice and vision agent builders who want an open-weight option should try it, after checking latency and hardware needs.

**⚠️ Do not install without vetting**

- **Possible impersonation or malware lures:** [llama-stack](https://github.com/ramonw18/llama-stack), [refact-ai](https://github.com/krishnaghosh502/refact-ai), [autogen](https://github.com/Cli-red/autogen), [phidata](https://github.com/Celiknaledi1987/phidata), [chatdev](https://github.com/malhotradarya/chatdev) and [smolagents](https://github.com/malhotrawesley/smolagents) reuse known project names under unrelated accounts. All are tagged Rust (some while describing Python libraries), sit at 653–663 stars and mostly stress Windows setup. [cherry-audio-synth-stack-4](https://github.com/jacquelineflores1998/cherry-audio-synth-stack-4) fits a similar pattern. I've left all seven out of the tables.
- **Account and terms-of-service risk:** [dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) promises free, unlimited frontier models and reuses client login sessions. Its 104,099 stars are no reassurance.

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) | Python | +153 | Evaluation framework for agent skills and plugins with reusable CI templates. It treats skills as software that needs testing. |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | Rust | +37 | One command reports which models will run on your hardware. Useful before downloading large weights. |
| [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) | Python | 58 | Generates audit-logged MCP servers from existing systems. Very early, but aimed at a common integration job. |
| [Nimbleway/webrouter](https://github.com/Nimbleway/webrouter) | Python | 385 | Web gateway for agents covering search, scraping, browsers and data APIs. It ships as both a Python library and an MCP server. |
| [goodnight000/api-anything](https://github.com/goodnight000/api-anything) | TypeScript | 4,849 | Turns a website into an agent-callable API by learning from its frontend. It claims to repair itself when the site changes, which is the part to test. |
| [borer-lol/borer](https://github.com/borer-lol/borer) | Rust | 62 | Binary analysis tool with desktop, CLI and MCP interfaces. It is one to watch for agent-assisted reverse engineering. |
| [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker) | Rust | +1568 | UEFI pre-driver that unlocks features on NVIDIA GTX 16 and RTX 20–40 cards; AI-adjacent, and today's biggest gainer. It works through firmware security exploits, so expect risk to the card, warranty and system security. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | +1052 | A working engineer's personal agent skill set. Worth reading for patterns, even if you don't install it. |
| [hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet) | Go | +313 | Orchestration engine for background tasks, agents and durable workflows. Relevant when agent runs must survive failures. |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | Python | 28,828 | Plugin for designing and reviewing software with agents. The name says little, so read the method first. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 8,270 | Personal agent with its own computer that acts on real websites. It asks before acting and lets you choose the model. |
| [nano-muse/nanoMuse](https://github.com/nano-muse/nanoMuse) | Kotlin | 5,221 | One personal agent across phone, desktop and browser. It confirms before irreversible actions. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,738 | Lets MCP agents operate an iPhone or Android phone with a human in the loop. Useful for mobile automation and testing. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) | TypeScript | +450 | AI pentester that reads source code and runs real exploits against web apps and APIs. Use it only on systems you're authorized to test, preferably not production. |
| [t8y2/motty](https://github.com/t8y2/motty) | Go | +160 | SSH, SFTP and VNC/RDP client with a built-in AI assistant and MCP. It is a native app with no webview. |
| [huggingface/speech-to-speech](https://github.com/huggingface/speech-to-speech) | Python | +225 | Pipeline for building voice agents from open models. A practical alternative to closed voice APIs. |
| [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 6,670 | Screen recorder that hands agents a transcript, key moments and screenshots. A neat way to report a bug to a coding agent. |
| [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | Python | 23,407 | Breaks videos down shot by shot and explains how to remake them. Results use an open VIDEO.md format. |
| [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) | TypeScript | 5,621 | Skill that finds and fixes AI-looking UI and UX. It covers mobile, web apps and websites. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) | Python | +365 | Multimodal model for real-time seeing, listening and speaking. Its notable angle is doing this while reasoning and acting. |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | Python | +244 | Established local inference and training tool. The news is its listed support for Qwen4, DeepSeek-V4.1 and Gemma 4. |
| [Aero-by-AI/live-weights](https://github.com/Aero-by-AI/live-weights) | Python | 333 | Live weight editor and debugger for local models. Works with llama.cpp or Gufo. |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | Assembly | 10,017 | Claims a bare-metal UEFI "AI OS" running Qwen4-35B-A3B at 150 tok/s on an RTX 3090. The claims are extraordinary ("self-evolving" included), so treat it as unproven until reproduced. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | +912 | Established web data layer for agents. Its description now also advertises a library called Alexandria. |
| [StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx) | Python | 1,205 | Document retrieval with no LLM at indexing. Runs as a local MCP server. |
| [mirabase/mirabase](https://github.com/mirabase/mirabase) | TypeScript | 2,267 | Shared memory that compiles files and history into cited, token-budgeted context packs. One space serves Claude Code, Codex, Cursor and other MCP clients. |
| [gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) | Rust | 1,995 | Turns documents and media into schema-grounded ontologies with provenance. Offers CLI, HTTP and gRPC. |
| [RustXNG/RustXNG](https://github.com/RustXNG/RustXNG) | Rust | 1,795 | Self-hosted metasearch and grounding engine based on SearXNG. It gives agents a JSON API with optional page text. |

## 3. Trend Signal Analysis

**Agent skills are the busiest surface.** They now cover video ([cinetic](https://github.com/Leonxlnx/cinetic)), 3D ([blender-skills](https://github.com/EL4CTEO/blender-skills)), pixel art ([wet-pixels](https://github.com/DeadInternetStudios/wet-pixels)) and code ports ([rust-anything](https://github.com/erkamyaman/rust-anything)). [SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) suggests the next problem is quality control: knowing which skills help, overlap or pose a security risk.

**Agents are getting tools built for them.** Examples include [sculta](https://github.com/wrong-nebula/sculta), a small Rust 3D engine offered as an alternative to headless Blender, and [aibrush](https://github.com/neokrasav4ik/aibrush), a stroke-by-stroke painting engine. Rust is common among these. [awesome-webmcp-sites](https://github.com/LF3551/awesome-webmcp-sites) tracks websites exposing tools directly through WebMCP.

**Device control is spreading** from browsers to desktops and phones. [freefall](https://github.com/walidboulanouar/freefall) and [opensky](https://github.com/saadkamal/opensky) both position themselves as alternatives to OpenAI Skydive, so that product appears to be setting the reference point.

**Subscription pooling is a visible, riskier pattern.** [magpie](https://github.com/yetone/magpie) moves work between paid coding plans as each runs out. Check provider terms before using it.

**Local models remain a driver.** Qwen4, DeepSeek-V4.1 and Gemma 4 appear in project descriptions, alongside hardware-fit tooling. This single snapshot can't show whether any of these patterns is new or rising.

## 4. Community Hot Spots

- **Skill evaluation in CI:** try [SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) on the skills your team already uses.
- **Cheap document retrieval:** benchmark [pdfctx](https://github.com/StanislavV01/pdfctx) against your current RAG pipeline on real questions.
- **Safe MCP wrapping:** evaluate [legacy2mcp](https://github.com/OWASP/legacy2mcp) on a read-only internal system first.
- **Open voice agents:** compare [MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) with a [speech-to-speech](https://github.com/huggingface/speech-to-speech) pipeline.
- **Supply-chain hygiene:** verify the owning account before cloning anything with a familiar framework name.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*