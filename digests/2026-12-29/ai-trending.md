# AI Open Source Trends 2026-12-29

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-29 15:35 UTC

---

# AI Open Source Trends Report: 2026-12-29

*Based only on repository descriptions and star data; nothing was installed or tested. Trending entries report a total of 0 stars, which looks like a data collection gap, so rely on their "today" figures.*

## 1. Finds

- **[StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx)**: a local MCP server that retrieves from PDF, Word, PowerPoint and HTML files without calling an LLM at indexing time, with claimed search times of about 50 ms. Try it if LLM-based indexing is too slow or costly for your agent; the 97% FinanceBench figure is self-reported.
- **[OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp)**: reads a Python or JS/TS codebase, labels business flows by risk, and turns only the flows you approve into an audit-logged MCP server. It suits teams exposing internal systems to agents under security review, and is still very early (47 stars).
- **[Aero-by-AI/live-weights](https://github.com/Aero-by-AI/live-weights)**: edits and inspects the weights of a running GGUF model (llama.cpp or Gufo) without reloading it. It is for interpretability experiments and local-model debugging rather than production.
- **[goodnight000/api-anything](https://github.com/goodnight000/api-anything)**: learns a website's frontend calls and exposes them as an API for your agent, repairing itself when the site changes. It could replace brittle browser automation, but test the self-healing claim and check the target site's terms.
- **[mirabase/mirabase](https://github.com/mirabase/mirabase)**: compiles versioned files, searchable knowledge and long-term memory into one cited, token-budgeted context pack per task. It is for people switching between Claude Code, Codex and Cursor who want them to share context.
- **[0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)** (+2028 today): agent skills that generate 2D characters, animations, maps and browser-playable games from a request. It is worth a try for game prototyping, though "whole games" probably means small ones.

**Treat with caution**
- **Account and terms risk:** [dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) promises unlimited free frontier models by reusing client login sessions, which puts your credentials at risk. [magpie](https://github.com/yetone/magpie) pools paid subscriptions, which may breach provider terms.
- **Possible bait repos:** [OldDat4Bird05/langsmith](https://github.com/OldDat4Bird05/langsmith) borrows an established product's name, and [crngo/mcp-cli](https://github.com/crngo/mcp-cli) has a similarly generic profile. Don't run their binaries without inspecting them.
- **Extraordinary claims:** [llm.asm](https://github.com/alesha-pro/llm.asm) describes a self-evolving bare-metal AI OS in assembly. Wait for independent reproduction.
- **Star counts:** several young-looking or niche projects show tens of thousands of stars. I would not use stars to rank anything in the search results.

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) | Python | 47 | Turns approved business flows in existing code into an MCP server. Risk labels and audit logs set it apart from plain API wrappers. |
| [Nimbleway/webrouter](https://github.com/Nimbleway/webrouter) | Python | 385 | A single gateway to web search, scraping, browsers and 690+ data APIs. It routes between vendors by quality, speed and cost. |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | Rust | 8,433 | A CLI, MCP server and plugin that finds slow code and tests fixes in a private copy. It reports time saved, the diff and memory cost. |
| [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) | TypeScript | 6,548 | An MCP accelerator plugin for Google Antigravity. It claims 34% fewer LLM turns and 31% less token quota, so measure on your own tasks. |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Rust | 0 (+528) | A design vocabulary and audit commands for coding agents. It targets generic-looking AI UI before it ships. |
| [borer-lol/borer](https://github.com/borer-lol/borer) | Rust | 62 | A binary analysis tool with desktop, CLI and MCP interfaces. It is small and early, but relevant to agent-assisted reverse engineering. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | 0 (+2514) | An autonomous red-team hacking agent, and today's biggest gainer. Use it only on systems you are authorized to test, in an isolated environment. |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | 0 (+1682) | One CLI for agents to read and search Twitter, Reddit, YouTube, Bilibili and more. "Zero API fees" warrants checking how it accesses each platform. |
| [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat) | Rust | 0 (+1875) | An alternative WeChat client with CLI and API access for agents. Unofficial clients can carry account suspension risk. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 8,159 | A self-run personal agent with its own computer that handles tasks on real websites. It asks before acting and lets you choose the model. |
| [simplexai-labs/linger](https://github.com/simplexai-labs/linger) | TypeScript | 7,429 | A personal agent that runs fully on your PC. Its focus is co-designing small local models with the harness. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,704 | Lets MCP agents operate an iPhone or Android phone. A human stays in the loop. |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 0 (+365) | An agent designed to adapt as you use it. It is already well known, so it is listed for momentum only. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | Python | 0 (+1223) | A self-hosted AI news radar with Chinese and English support. It is a direct fit for anyone filtering high-volume tech news. |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Python | 0 (+2028) | Agent skills for 2D game art and browser games. Its daily gain shows strong interest in creative skills. |
| [shinyobjectz/raea](https://github.com/shinyobjectz/raea) | TypeScript | 7,287 (+222) | Generates video, motion graphics, 3D and games as React and TypeScript code. Rendering runs on your own GPU. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Rust | 19,084 | Agent-driven video editing through local FFmpeg, with no API keys. It checks the output file after each edit. |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | Rust | 41,723 | A 1.2 MB B-rep modeling engine with CLI and MCP server. It is pitched as a lightweight alternative to headless Blender for agents. |
| [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 6,490 | A screen recorder that gives coding agents transcripts, key moments and screenshots. It is useful for spoken bug reports. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Aero-by-AI/live-weights](https://github.com/Aero-by-AI/live-weights) | Python | 247 | A live weight editor and debugger for local models. It needs no retraining or reload. |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | Assembly | 9,871 | Claims to run Qwen4-35B-A3B on bare metal at 150 tok/s on one RTX 3090. Treat this as unverified. |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | Python | 9,544 | Checks your hardware, then picks and installs an uncensored model in Ollama. Review which models it downloads before use. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx) | Python | 1,215 | Local document retrieval with no LLM at indexing. It claims accuracy matching PageIndex on FinanceBench. |
| [gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) | Rust | 1,968 | Converts text, documents and media into a schema-grounded ontology with provenance. It offers CLI, HTTP and gRPC interfaces. |
| [mirabase/mirabase](https://github.com/mirabase/mirabase) | TypeScript | 2,029 | Shared memory and context for MCP clients. Output is cited and fits a token budget. |
| [RustXNG/RustXNG](https://github.com/RustXNG/RustXNG) | Rust | 1,771 | A self-hosted search and grounding engine based on SearXNG. It returns JSON with optional page text. |
| [weavon/weavon](https://github.com/weavon/weavon) | Rust | 1,442 | A Pandoc replacement with a built-in RAG chunker. Verify the "drop-in" claim on your own documents. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 0 (+273) | An established RAG engine now positioning itself as context infrastructure. The change in framing is the only news here. |

## 3. Trend Signal Analysis

**Agents that act on the outside world** drew the most attention today. Among trending repos, the largest gains went to an offensive security agent (+2514), 2D game art skills (+2028), a WeChat client for agents (+1875) and a multi-platform web reader (+1682). Each gives an agent a new capability rather than a new framework.

**Skills and MCP servers are common packaging choices.** Video, 3D, CAD and game engines appear as agent skills or MCP tools, so a developer can add them to an existing coding agent instead of adopting a new app.

**Creative work as code** is a visible cluster. [raea](https://github.com/shinyobjectz/raea), [cinetic](https://github.com/Leonxlnx/cinetic) and [openfilm](https://github.com/openfilm/openfilm) have coding agents produce video and motion design. **Rust** is also prominent in agent tooling, from 3D engines to retrieval and binary analysis.

**Industry links** are visible mainly in project descriptions. Several projects position themselves against OpenAI Skydive ([freefall](https://github.com/walidboulanouar/freefall), [opensky](https://github.com/saadkamal/opensky)), and others build around DeepSeek Harness ([movo](https://github.com/himovo/movo), [dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)). References to Qwen4, Kimi K3.1 and DeepSeek V4.1 suggest tooling is tracking new model releases quickly.

One day of data cannot show whether any of these directions is appearing for the first time.

## 4. Community Hot Spots

- **Cheap document retrieval:** benchmark [pdfctx](https://github.com/StanislavV01/pdfctx) against your current pipeline on your own documents.
- **Controlled MCP exposure:** watch [legacy2mcp](https://github.com/OWASP/legacy2mcp) for its approve-then-expose pattern.
- **Local interpretability:** [live-weights](https://github.com/Aero-by-AI/live-weights) offers a hands-on way to see how weight changes affect behavior.
- **Video as agent input:** [clipy](https://github.com/clipy-recorder/clipy) and [video-to-markdown](https://github.com/clipy-recorder/video-to-markdown) turn recordings into context a coding agent can read.
- **Agent-facing websites:** [awesome-webmcp-sites](https://github.com/LF3551/awesome-webmcp-sites) lists browser-verified sites exposing WebMCP tools, useful examples if you are adding this to your own product.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*