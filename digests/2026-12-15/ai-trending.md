# AI Open Source Trends 2026-12-15

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-15 03:07 UTC

---

# AI Open Source Trends Report, 2026-12-15

**Data caveat:** Trending rows show `⭐0` for total stars, so the total isn't in the data and I show "n/a". Many topic-search repos report 10k–98k stars. That's implausible for projects that look days old, so treat those counts as unverified, and don't read them as adoption. Several rows look like SEO spam or keyword-stuffed shells (for example `AutoLabel-Forge`, `OmniTag-Forge` and `studio-live-window-capture`). I left those out.

---

## 1. Finds

- **[mksglu/context-mode](https://github.com/mksglu/context-mode)** keeps tool output out of the agent's context window. It runs commands in a sandbox, indexes the results in SQLite FTS5, and lets the agent search them instead of reading them inline. It claims 99% fewer bytes in context. Anyone running long Claude Code, Codex or Gemini CLI sessions that fill up on logs and file dumps should try it. It's local-only, has no telemetry, and works across about 11 agents. It gained +1,527 stars today.
- **[AlexsJones/llmfit](https://github.com/AlexsJones/llmfit)** is a Rust CLI that checks your hardware against hundreds of models and providers. It tells you what will actually run. It's useful if you're picking a local model and tired of guessing at VRAM and quantization.
- **[ClickHouse/loom](https://github.com/ClickHouse/loom)** is shared long-term memory for agents, backed by ClickHouse. Memories are linked to files and symbols, and they surface when an agent edits those files. It ships an MCP server, Claude Code and Codex plugins, and SDKs. Teams already on ClickHouse who want persistent, code-anchored agent memory are the audience. Its 330 stars are modest, and it comes from a credible vendor.
- **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)** takes a command that feels slow, profiles it, and tries changes in a private copy. It then reports the proven time saved, the diff, and the memory cost. Engineers who want agent-assisted optimization with measured proof, not guesses, would use it. It's a CLI, MCP server and plugin.
- **[crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2)** builds a linked-Markdown wiki from documents and agent memory. A small classifier decides where each item is filed, and the LLM only writes the note. It claims 63% fewer tokens than letting the LLM decide. It suits people who want inspectable, editable memory, not an opaque vector store. The token claim is untested here.
- **[KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon)** is an AI pentester for web apps and APIs. It reads your source, finds attack vectors, and runs real exploits to prove each finding, which cuts down false positives. AppSec teams can use it pre-release, but only against systems you own. It gained +673 stars today.
- **Treat with suspicion:** [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) claims unlimited free frontier models with no login or key, at 98,377 stars. That looks like hype or a proxy of unclear terms. Check where the traffic goes before installing. The same goes for [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code), which advertises "1.3B+ free tokens".

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | JavaScript | n/a (+1,527) | Sandboxes tool output and serves it back via SQLite FTS5 search, so it never floods the context window. It's the day's top gainer among developer tools. |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 48,776 | Pools multiple paid plans (Claude, ChatGPT, Copilot, GLM, Kimi) and fails over to the next when one runs out. It's practical for heavy agent users, but check each provider's terms. |
| [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) | TypeScript | 5,664 | An MCP accelerator plugin for Google Antigravity. It claims 34% fewer LLM turns and 31% less token quota. Those figures are self-reported. |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | Rust | 7,586 | Profiles a slow command, tries optimizations in an isolated copy, and shows the measured gain and diff. It has MCP and plugin interfaces. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Python | 16,761 | Exposes 41 FFmpeg tools with a machine-readable contract and an MCP server. It lets coding agents cut, caption, reframe and export video locally with no API keys. |
| [imjustprism/borer](https://github.com/imjustprism/borer) | Rust | 51 | A pure-Rust binary analysis tool with a desktop app, CLI and MCP server. It's early, but agent-driven reverse engineering is a fresh angle. |
| [Nimbleway/webrouter](https://github.com/Nimbleway/webrouter) | Python | 1,602 | An open standard for connecting agents to the web. Its value depends on adoption, which isn't visible yet. |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | TypeScript | 9,039 | A library of behaviors that lets agents build and drive user interfaces. It's a Vercel Labs experiment worth watching. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | n/a (+671) | Nous Research's agent, tagline "the agent that grows with you". It's steady, and it's already on a few of today's skill lists. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 7,560 | A personal agent from n8n that runs on your machine with a model you choose. It works on real websites (invoices, cancelling trials) and asks before acting. |
| [simplexai-labs/linger](https://github.com/simplexai-labs/linger) | TypeScript | 6,923 | An open-source personal agent that runs fully on a PC. It's built around model–harness co-design for local models. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,450 | Lets any MCP agent drive an iPhone or Android phone with a human in the loop. It's from DIYgod, a well-known maintainer. |
| [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) | Swift | 6,168 | Uses a $7 ESP32 for AirPlay screen capture and USB HID input, so any OpenAI-compatible vision model can operate a real iPhone. It needs no jailbreak. |
| [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop) | TypeScript | 7,414 | Lets CLI agents pick up work in the background and only ping you for decisions. |
| [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) | TypeScript | n/a (+673) | An autonomous pentester that exploits vulnerabilities to prove them. It's high-signal for security teams. |
| [Louis-CFM/coucou](https://github.com/Louis-CFM/coucou) | Swift | 7,685 | A Mac notch and iPhone companion that monitors coding agents (Claude Code, Codex, Cursor, Gemini CLI) and lets you approve actions from the Lock Screen. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | TypeScript | n/a (+1,514) | An AI video editor from HeyGen where you write HTML and render MP4, driven by Claude Code, Codex or a free Studio app. It's the second-largest AI gainer today. |
| [openfilm/openfilm](https://github.com/openfilm/openfilm) | JavaScript | 10,787 | Turns any coding agent into a video agent, with editors to tweak the output. It's part of a clear video-from-code cluster. |
| [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | Python | 19,179 | Breaks videos down shot by shot into a VIDEO.md format, showing what was filmed, AI-generated or coded. |
| [Vincentwei1021/anything2explainer](https://github.com/Vincentwei1021/anything2explainer) | TypeScript | 4,093 | A skill that turns a topic into a narrated Remotion explainer video with TTS and subtitles. |
| [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 3,843 | A screen recorder that hands agents the transcript, key moments and screenshots. It's a neat bug-report-to-agent workflow. |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | Rust | 26,443 | A 1.2 MB pure-Rust 3D modeling engine with an MCP server, pitched as a headless-Blender alternative for agents. |
| [wangzan101/Mika](https://github.com/wangzan101/Mika) | Kotlin | 11,400 | An on-device Android agent that operates apps and the web for you. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | Rust | n/a (+547) | A one-command hardware-to-model matcher across hundreds of models and providers. It solves a daily local-LLM annoyance. |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | Assembly | 8,265 | A bare-metal UEFI project in x86-64 NASM that claims 150 tok/s on an RTX 3090. It's a stunt, but if the benchmarks hold it's technically interesting. |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | Python | 6,682 | A one-command Ollama installer that picks a model for your device. It's convenience packaging, and the "uncensored" framing needs scrutiny. |
| [modelscope/ms-cookbook](https://github.com/modelscope/ms-cookbook) | HTML | 560 | A ModelScope guide covering model selection, inference, fine-tuning, evaluation, RAG and agents. It's a good learning resource. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [ClickHouse/loom](https://github.com/ClickHouse/loom) | Python | 330 | Code-linked long-term agent memory with an MCP server and plugins, self-hosted on ClickHouse. |
| [crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) | Python | 356 | A linked-Markdown wiki where a classifier does the filing and the LLM only writes notes. It claims 63% fewer tokens. |
| [Zleap-AI/SAG-Wiki](https://github.com/Zleap-AI/SAG-Wiki) | Rust | 2,136 | A lightweight knowledge base for people and agents with fast indexing and precise retrieval. |
| [FengZhenfei/carrel](https://github.com/FengZhenfei/carrel) | Python | 713 | "Ontology-Augmented Generation" for agents, an alternative to plain vector RAG. |
| [Jatin-Roopchandani/LORE](https://github.com/Jatin-Roopchandani/LORE) | Python | 326 | Turns your e-books into a knowledge graph, answers with sentence-level citations, and avoids spoilers past your current chapter. It uses GraphRAG and MCP. |
| [gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) | Rust | 646 | A stateless Rust CLI, HTTP and gRPC engine that converts text, PDF, Office, audio and video into a schema-grounded ontology with provenance. |
| [yzsind/wodenbase](https://github.com/yzsind/wodenbase) | Rust | 368 | A MySQL-compatible HTAP database with native AI retrieval. |

---

## 3. Trend Signal Analysis

**Context hygiene and agent harness add-ons are the loudest signal.** The top AI gainer, context-mode (+1,527), exists to keep tool output out of the context window. Alongside it are agy-fast, magpie, ClickHouse/loom and llm-wiki-v2. All of them tackle the same problems: token cost, quota, and memory across sessions. The bottleneck has moved from model quality to how efficiently the harness feeds the model.

**"X-anything" skills for coding agents are the clearest new pattern.** Names like rust-anything, fast-anything, unslop-anything, api-anything, ontology-anything and anything2explainer are skill, plugin or MCP packages for Claude Code, Codex and Cursor. Each wraps a verifiable workflow, such as a piece-by-piece Rust rewrite checked against the original, or a profile-and-prove optimization.

**Video produced by code is the second cluster.** HeyGen's hyperframes (+1,514), openfilm, video-talkcraft, rea-video, raea and ffmpeg-skill all use agents to write HTML, Remotion or FFmpeg and render video. Agent-driven video is following the coding-agent playbook.

**Phone and device control is the third.** Pinky, Mika, nanoMuse and the ESP32 iPhone agent aim at real devices. Pinky and the ESP32 project use MCP or cheap hardware rather than rooted software.

**Vendor-neutral multi-harness tooling is now the norm.** Almost every description lists Claude Code, Codex, Gemini CLI, Copilot CLI, Pi and OpenCode together. OpenAI's own skills catalog (+95) shows skills becoming a cross-vendor format. Meanwhile, "free frontier model" repos with inflated stars suggest a gray market around the DeepSeek and Kimi releases. Verify before trusting any of them.

---

## 4. Community Hot Spots

- **Context-window offloading** ([context-mode](https://github.com/mksglu/context-mode)): this is the most useful category right now. Benchmark it against your own long sessions.
- **Code-anchored agent memory** ([ClickHouse/loom](https://github.com/ClickHouse/loom), [llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2)): the question is whether memory tied to files and symbols beats generic vector stores.
- **Verifiable agent skills** ([fast-anything](https://github.com/EL4CTEO/fast-anything), [rust-anything](https://github.com/erkamyaman/rust-anything)): skills that prove their result (measured speedups, step-wise checks) are more trustworthy than prompt packs.
- **Local model selection** ([llmfit](https://github.com/AlexsJones/llmfit)): hardware-aware recommendations remove a lot of trial and error.
- **Agent-driven video pipelines** ([hyperframes](https://github.com/heygen-com/hyperframes), [openfilm](https://github.com/openfilm/openfilm)): a growing, crowded space where output quality and licensing will separate the winners.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*