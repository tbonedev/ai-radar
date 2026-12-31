# AI Open Source Trends 2026-12-31

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-31 15:01 UTC

---

# AI Open Source Trends Report: 2026-12-31

**Read the numbers with care.**
- Trending entries show a total of 0 stars, which is a missing value. Their totals appear below as "n/a".
- Some little-known topic-search repos have very high totals that I couldn't verify.
- Descriptions and performance claims come from the repos themselves. I haven't tested them.

## 1. Finds

- **[Aero-by-AI/live-weights](https://github.com/Aero-by-AI/live-weights)**: edits and debugs the weights of a running local GGUF model (llama.cpp or Gufo), with no reload or retraining. It suits interpretability tinkerers who want to see what changing a weight does to output, though at 317 stars it is early.
- **[StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx)**: a local MCP server that retrieves from PDF, Word, PowerPoint and HTML without any LLM calls at indexing time. It is worth a trial if indexing cost or privacy limits your document agent, but check the claimed 97% FinanceBench accuracy and ~50 ms search on your own documents.
- **[0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)**: agent skills that turn a request into 2D characters, moves, maps and browser-playable games (+1251 today). It is useful for prototyping and game jams; check animation consistency before relying on it for production art.
- **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)**: finds slow code, tests a fix in a private copy, and reports the time saved with the diff and memory cost. It suits anyone who wants agent-proposed optimizations backed by measurements.
- **[mirabase/mirabase](https://github.com/mirabase/mirabase)**: compiles versioned files, searchable knowledge and long-term memory into one cited, token-budgeted context pack per task. It is aimed at people who switch between Claude Code, Codex and Cursor and want them to share context.

### ⚠️ Treat with caution

- **Possible lure repos:** [Andrea-ellis1991/llamaindex](https://github.com/Andrea-ellis1991/llamaindex), [DeployNet552/privategpt](https://github.com/DeployNet552/privategpt) and [Cli-red/autogen](https://github.com/Cli-red/autogen) reuse well-known project names under unrelated accounts, list Rust as their language, and have near-identical star counts. [jacquelineflores1998/cherry-audio-synth-stack-4](https://github.com/jacquelineflores1998/cherry-audio-synth-stack-4) follows a similar pattern with a commercial product name. I haven't inspected the code, but **don't run anything from them**.
- **Account and terms-of-service risk:** [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) promises free, unlimited frontier models and reuses client login sessions. [yetone/magpie](https://github.com/yetone/magpie) pools paid subscriptions, so check your providers' terms first.
- **Extraordinary claim:** [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) describes a bare-metal, "self-evolving" AI OS written in assembly. Reproduce it before believing it.

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | Rust | 8,743 | CLI, MCP server and plugin for measured performance fixes. Its output includes proof of time saved and the memory cost. |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | Rust | 42,952 | A 1.2 MB B-rep 3D modeling engine for agents, with CLI and MCP server. It is pitched as an alternative to headless Blender for modeling. |
| [Aero-by-AI/live-weights](https://github.com/Aero-by-AI/live-weights) | Python | 317 | Live weight editor and interpretability tools for local models. It works without reloading the model. |
| [goodnight000/api-anything](https://github.com/goodnight000/api-anything) | TypeScript | 4,824 | Turns websites into agent-callable APIs by learning from their frontends. It claims to repair itself when a site changes. |
| [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) | Python | 58 | Wraps APIs, databases, queues, files and code as audit-logged MCP servers. It is small, but relevant to teams exposing internal systems to agents. |
| [borer-lol/borer](https://github.com/borer-lol/borer) | Rust | 62 | Binary analysis tool with desktop app, CLI and MCP server. It gives humans and agents the same reverse-engineering toolkit. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | Python | 28,785 | Open-source plugin for designing and reviewing software with agents. The one-line description says little about the method, so read the repo before adopting it. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 8,231 | Self-run personal agent with its own computer that handles tasks on real websites. It asks before acting and lets you choose the model. |
| [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) | TypeScript | n/a (+178) | AI pentester that reads source code and runs real exploits to prove vulnerabilities. Run it only against systems you are authorized to test, preferably outside production. |
| [bytedance/deer-flow](https://github.com/bytedance/deer-flow) | Python | n/a (+329) | Long-horizon agent harness with sandboxes, memory and subagents. It targets tasks lasting minutes to hours. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | n/a (+1482) | The author's own engineering skills from their `.agents` directory. It has the largest daily gain among the clearly AI projects. |
| [hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet) | Go | n/a (+22) | Orchestration engine for background tasks, agents and durable workflows. It suits teams that need agent runs to survive failures. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,735 | Lets MCP agents operate an iPhone or Android phone. The user stays in the loop. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [shinyobjectz/raea](https://github.com/shinyobjectz/raea) | TypeScript | 9,129 (+430) | Generates video, motion graphics, 3D and games as TypeScript. Rendering runs on your own GPU. |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Python | n/a (+1251) | Skills for 2D game assets and browser games. It is one of today's strongest movers. |
| [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | Python | 23,229 | Breaks a video down shot by shot and explains how to remake it. Results use the `VIDEO.md` format. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Rust | 19,607 | Local FFmpeg editing from plain requests, with a check on the output file. No cloud or API keys are needed. |
| [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 6,661 | Screen recorder that gives coding agents transcripts, key moments and screenshots. It could make bug reports much easier to hand off. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) | Python | n/a (+208) | Multimodal model described as seeing, listening and speaking while thinking and acting. It is one to evaluate for real-time voice and vision agents. |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | Assembly | 9,992 | Claims 150 tok/s for Qwen4-35B-A3B on one RTX 3090 without an OS or CUDA. The claim is unverified. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | Python | n/a (+971) | Converts PDFs and Office files to Markdown or JSON. It is an established tool with strong momentum today. |
| [mirabase/mirabase](https://github.com/mirabase/mirabase) | TypeScript | 2,190 | Shared memory and context layer for MCP clients. Context packs include citations and respect a token budget. |
| [StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx) | Python | 1,206 | Local document retrieval with no LLM indexing. It publishes a specific benchmark claim you can test. |
| [gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) | Rust | 1,989 | Turns mixed data into schema-grounded ontologies with provenance. It offers CLI, HTTP and gRPC interfaces. |
| [RustXNG/RustXNG](https://github.com/RustXNG/RustXNG) | Rust | 1,790 | Self-hosted metasearch and grounding engine based on SearXNG. It returns JSON and optional page text. |

## 3. Trend Signal Analysis

**Agent skills for creative production** stand out most. [agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) and [raea](https://github.com/shinyobjectz/raea) are both on today's trending list, and topic search adds [cinetic](https://github.com/Leonxlnx/cinetic), [openfilm](https://github.com/openfilm/openfilm) and [blender-skills](https://github.com/EL4CTEO/blender-skills). The common approach is to have a coding agent write code or drive local tools, producing editable output instead of relying only on generative media models.

A second direction is **agent-native tooling**: engines and utilities designed to be driven through CLI or MCP, such as [sculta](https://github.com/wrong-nebula/sculta), [solidcraft](https://github.com/tangency-labs/solidcraft) and [borer](https://github.com/borer-lol/borer). Rust is prominent among them. Defences are appearing too: [bla](https://github.com/qybaihe/bla) aims to protect code and model files from AI reverse-engineering agents.

**Device control** is also spreading, with [pinky](https://github.com/DIYgod/pinky), [esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) and [Mika](https://github.com/wangzan101/Mika) targeting phones. [freefall](https://github.com/walidboulanouar/freefall) and [opensky](https://github.com/saadkamal/opensky) both position themselves as alternatives to "OpenAI Skydive", which suggests that product is driving interest.

Repo descriptions also name Qwen4, DeepSeek v4.1 and Kimi K3.1, but today's data doesn't show that any release caused these trends. A one-day snapshot also can't establish that a direction is appearing for the first time.

Outside AI proper, [nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker) had the day's biggest gain (+1777). It is a pre-boot NVIDIA GPU unlocker that relies on firmware-level exploitation, so weigh the hardware and security risk before trying it.

## 4. Community Hot Spots

- **Verifiable agent work:** [fast-anything](https://github.com/EL4CTEO/fast-anything) and [rust-anything](https://github.com/erkamyaman/rust-anything) pair changes with measurements or checks against the original. That pattern is worth copying into your own skills.
- **Cheaper document retrieval:** benchmark [pdfctx](https://github.com/StanislavV01/pdfctx) against your current pipeline, especially if indexing costs are high.
- **Local model internals:** try [live-weights](https://github.com/Aero-by-AI/live-weights) on a small GGUF model to explore interpretability.
- **Code-rendered media:** [raea](https://github.com/shinyobjectz/raea) and [agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) are the two to try first, given today's momentum.
- **Safe MCP exposure:** look at [legacy2mcp](https://github.com/OWASP/legacy2mcp) if you need audit logs when connecting internal systems to agents.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*