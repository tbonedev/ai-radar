# AI Open Source Trends 2026-12-22

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-22 14:45 UTC

---

# AI Open Source Trends Report: 2026-12-22

> **Data note:** every GitHub Trending entry reports 0 total stars, which looks like a collection fault rather than a real count (check the parser in `src/trending.ts`). The tables copy the figures as given, so rely on the "today" number for those rows. Summaries are based on repo descriptions only. No code was run or reviewed, and performance claims are the authors' own.

## 1. Finds

- **[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)**: a computer-use agent and CLI that runs desktop, browser and terminal workflows on isolated target machines. It suits teams automating GUI testing or ops tasks who don't want an agent on their own workstation.
- **[kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)**: turns a website into a typed API client, working with Claude Code, Codex, Cursor and OpenCode. It's for developers integrating services with no public API, though you should check the site's terms first.
- **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)**: "experience-driven black-box cost control" for coding agents, meaning it aims to cut spend without changing the agent's internals. It's worth a look for anyone running agents at team scale, but the description gives no savings figure.
- **[alibaba/open-code-review](https://github.com/alibaba/open-code-review)**: a code reviewer that combines deterministic pipelines with an LLM agent, posting line-level comments backed by rules for NPEs, thread safety, XSS and SQL injection. It's for teams that find pure-LLM review too noisy, and it accepts OpenAI- or Anthropic-compatible endpoints.
- **[StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx)**: a local MCP server for retrieval over PDF, Word, PowerPoint and HTML that uses no LLM at indexing time. It's for agent builders facing high indexing costs; its claim of 97% on FinanceBench, matching PageIndex, is worth reproducing on your own documents.
- **[google/GNM](https://github.com/google/GNM)**: an ecosystem of parametric human models and perception stacks, starting with a head model (GNM Head). It's aimed at people building avatars, face tracking or synthetic data.

**Treat with caution:**
- **[Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)** promises free, unlimited frontier models and reuses other clients' login sessions. That is a real risk of credential exposure and account bans.
- **[alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)** (a bare-metal "self-evolving AI OS") and **[Bndrwe/bob](https://github.com/Bndrwe/bob)** ("189x faster than Blender") make claims that need independent verification.

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | C++ | 0 (+568) | A distributed file system built for AI training and inference workloads. It isn't new, but is drawing renewed attention today. |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Python | 9,614 | Black-box cost control for coding agents. It targets agent spend, a growing operational problem. |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | Rust | 0 (+336) | A coding agent harness written in Rust. It is designed for heavy multi-agent development workflows. |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | Python | 0 (+1024) | A vulnerability scanner for LLMs. It is established, but today's jump suggests security testing is on people's minds. |
| [google-research/harness2](https://github.com/google-research/harness2) | Python | 0 (+516) | A Google Research repo with no description in this data. Read the README before assuming what it does. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Python | 18,492 | 41 FFmpeg tools with a machine-readable contract and an MCP server. It gives coding agents local video editing without cloud services or API keys. |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | Rust | 35,814 | A 1.2 MB pure-Rust B-rep modeling engine with CLI and MCP server. It is pitched as a lightweight alternative to headless Blender for agents. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | Python | 0 (+2494) | A computer-use agent for desktop, browser and terminal on isolated machines. It has the largest daily gain in this data. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 7,907 | A self-hosted personal agent from n8n with its own computer. It asks before acting on tasks such as chasing invoices or cancelling trials. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,588 | Lets MCP agents operate an iPhone or Android phone with a human in the loop. It can be driven from a desktop or from the phone itself. |
| [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) | Swift | 6,374 | Controls a real iPhone using AirPlay for vision and a $7 ESP32 as a USB input device. It needs no jailbreak or developer account. |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | Python | 0 (+826) | A catalog of 3,899+ reusable agent skills with local discovery and plan preview. Its size makes vetting individual skills essential. |
| [google/skills](https://github.com/google/skills) | Python | 0 (+109) | Official agent skills for Google products and technologies. It is a first-party source, unlike most skill collections. |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | Python | 27,905 | A plugin for designing and reviewing software with agents. It puts attention on design review as well as code generation. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | TypeScript | 9,992 (+1932) | Produces launch films and motion design from code, directed by a coding agent. It is one of the day's strongest movers. |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | Rust | 0 (+803) | A local-first AI meeting notepad with no bot, local SQLite storage and your own API key. It is an open alternative to Granola. |
| [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | TypeScript | 0 (+1088) | A harness for AI-driven penetration testing. Use it only on systems you are authorized to test; the "#1" label is self-assigned. |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | Go | 0 (+55) | Hybrid rule-based and LLM code review with line-level comments. The daily gain is small, but the design is practical. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | 0 (+829) | A personal trading agent. The description says little about risk controls or evaluation, so don't give it real money on trust. |
| [MengTo/Skills](https://github.com/MengTo/Skills) | HTML | 0 (+918) | Design-focused agent skills for Codex, Claude and Cursor. It is useful for builders whose generated UIs look generic. |
| [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | Python | 21,033 | Breaks a video down shot by shot and explains how to remake it. Results use an open VIDEO.md format. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [google/GNM](https://github.com/google/GNM) | Python | 0 (+2300) | Parametric human models and perception stacks, beginning with the head. It is the main model release in today's list. |
| [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | Python | 7,620 | Infrastructure for agents that keep improving themselves. The description is broad, so check what is actually implemented. |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | Assembly | 9,378 | Claims to run Qwen4-35B-A3B on one RTX 3090 from bare metal at 150 tok/s. It is interesting as an experiment, but unverified. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx) | Python | 1,093 | Document retrieval for agents with no LLM at indexing. It reports ~50 ms local search. |
| [mirabase/mirabase](https://github.com/mirabase/mirabase) | TypeScript | 1,199 | Compiles files, knowledge and memory into a cited, token-budgeted context pack per task. Claude Code, Codex, Cursor and MCP clients can share it. |
| [crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) | Python | 364 | An editable Markdown wiki for documents and agent memory, where a small classifier handles filing. It reports 63% fewer LLM tokens for that step. |
| [gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) | Rust | 1,781 | Turns mixed data into a schema-grounded ontology with provenance. It offers CLI, HTTP and gRPC interfaces. |
| [RustXNG/RustXNG](https://github.com/RustXNG/RustXNG) | Rust | 1,610 | A self-hosted metasearch and grounding engine based on SearXNG. It gives agents a JSON search API. |

## 3. Trend Signal Analysis

**Agents operating real interfaces** draw the most attention. [NOCA](https://github.com/NVIDIA/NOCA) leads the trending list, and the topic search adds phone control ([pinky](https://github.com/DIYgod/pinky), [esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)) and voice-driven desktop agents ([freefall](https://github.com/walidboulanouar/freefall), [opensky](https://github.com/saadkamal/opensky)). The latter two position themselves against OpenAI Skydive.

**Creative output as code** is the second cluster. [cinetic](https://github.com/Leonxlnx/cinetic), [raea](https://github.com/shinyobjectz/raea) and [explainer-video](https://github.com/doorlessai/explainer-video) have coding agents write video rather than call a video model. [sculta](https://github.com/wrong-nebula/sculta) and [solidcraft](https://github.com/tangency-labs/solidcraft) apply the same idea to 3D and CAD, with Rust engines exposed through MCP or CLI. This data cannot show whether any of these are appearing for the first time.

**Skills** have become a common packaging format, from Google's [official set](https://github.com/google/skills) to catalogs with thousands of entries. Curation and security review are the likely bottlenecks.

**Cost pressure** is visible in [TokenEconomizer](https://github.com/microsoft/TokenEconomizer), [agy-fast](https://github.com/INK-Q/agy-fast) and [magpie](https://github.com/yetone/magpie), which pools paid plans (check provider terms before using it).

Descriptions also reference Qwen4, DeepSeek V4.1, DeepSeek Harness and TypeSafe's Jev, suggesting tooling is forming around them. Star totals for several little-known repos are unusually high, so verify activity and contributors before adopting.

## 4. Community Hot Spots

- **Isolated computer use:** try [NOCA](https://github.com/NVIDIA/NOCA) on a disposable VM and compare its reliability with your current UI automation.
- **Hybrid code review:** [open-code-review](https://github.com/alibaba/open-code-review) is a useful pattern to study, with rules for known defect classes and an LLM for the rest.
- **LLM-free indexing:** benchmark [pdfctx](https://github.com/StanislavV01/pdfctx) against your existing RAG pipeline on cost, latency and accuracy.
- **Code-rendered media:** [cinetic](https://github.com/Leonxlnx/cinetic) and [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) are low-cost ways to test whether agents can handle your demo and release videos.
- **Vetting skills:** read any third-party skill before installing it, especially from large catalogs such as [agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills), since skills can direct what your agent executes.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*