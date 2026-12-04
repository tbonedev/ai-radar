# AI Open Source Trends 2026-12-04

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-04 15:37 UTC

---

# AI Open Source Trends Report: 2026-12-04

**Data caveat:** Trending entries show total stars as 0, which is a scraper artifact. I copied those figures verbatim, so only the "today" numbers carry signal there. Many topic-search repos report 5-digit star totals despite being new and niche (a free-model plugin at 94,125, a TV debloater at 62,898). Treat those totals as unreliable, possibly inflated, and don't use them as evidence of quality.

## 1. Finds

- **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)**: A black-box, experience-driven cost controller for coding agents. It aims to cut token spend without modifying the agent. It suits anyone paying per token for Claude Code or Codex-style workflows. It is a Microsoft research-flavored repo, so check how mature it is before relying on it.
- **[ClickHouse/loom](https://github.com/ClickHouse/loom)**: Shared long-term memory, document search and a code index for agents. Memories link to specific files and symbols and resurface when an agent edits them. It ships as an MCP server with Claude Code and Codex plugins, self-hosted on ClickHouse. It suits teams that already run ClickHouse and want persistent agent memory tied to the codebase.
- **[thesysdev/openui](https://github.com/thesysdev/openui)**: An open standard for generative UI, where models emit interface specs instead of text. Frontend engineers building agent-driven apps would look at it to avoid a proprietary format. The description is thin, so verify real adoption.
- **[DIYgod/pinky](https://github.com/DIYgod/pinky)**: Lets any MCP agent drive an iPhone or Android phone, with the user kept in the loop. It runs from macOS, Windows or Linux, or on the phone itself. It suits people who want agents to automate mobile apps without building a device farm.
- **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)**: A skill for profiling an app, porting only the slow 5% of hot functions to Rust with a coding agent, and proving the behavior is unchanged. It covers many source languages. It suits Python and JS engineers with a specific performance bottleneck. Its sibling [rust-anything](https://github.com/erkamyaman/rust-anything) takes the full-rewrite approach.
- **[andrewyng/openworker](https://github.com/andrewyng/openworker)**: A Python repo that gained +291 today. It has no description in the data, so I can't say what it does. The Andrew Ng name is likely driving the attention. Wait for a README before investing time.

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | TypeScript | 0 (+156) | Exposes Chrome DevTools to coding agents over MCP. It is an official first-party integration for browser debugging. |
| [cursor/plugins](https://github.com/cursor/plugins) | TypeScript | 0 (+279) | The Cursor plugin specification plus official plugins. It signals Cursor formalizing an extension ecosystem. |
| [thesysdev/openui](https://github.com/thesysdev/openui) | TypeScript | 0 (+222) | An open standard for generative UI. It aims to give agent-produced interfaces a vendor-neutral format. |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Python | 8,364 | Black-box cost control for coding agents, driven by past experience. It addresses token spend, a growing pain for heavy agent users. |
| [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) | TypeScript | 3,946 | An MCP accelerator plugin for Google Antigravity. It claims 34% fewer LLM turns and 31% less token quota, which are self-reported figures. |
| [Nimbleway/webrouter](https://github.com/Nimbleway/webrouter) | Python | 1,430 | An open standard for connecting agents to the web. It is early, and worth watching against other agent-web protocols. |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 45,682 | Pools multiple paid plans (Claude, ChatGPT, Copilot, GLM, Kimi) and fails over when one runs out. Check the terms of service of the plans you pool. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | 0 (+743) | A personal `.agents` skills directory, the biggest gainer today. It is a practical reference for how an experienced engineer structures agent skills. |
| [andrewyng/openworker](https://github.com/andrewyng/openworker) | Python | 0 (+291) | No description is available. It is gaining quickly, but its purpose is unconfirmed. |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | TypeScript | 0 (+212) | A multi-agent framework for finance research. It is a domain-specific agent design worth skimming. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 6,724 | An open-source personal agent from n8n with its own computer. It handles tasks like invoices and trial cancellations on real websites, and asks before acting. |
| [simplexai-labs/linger](https://github.com/simplexai-labs/linger) | TypeScript | 6,079 | A personal agent that runs fully on a PC, with model and harness co-designed for local use. It targets the local-first crowd. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,026 | Lets MCP agents operate iPhone or Android devices with a human in the loop. |
| [reason-machines/reason-network](https://github.com/reason-machines/reason-network) | Rust | 1,869 | Lets a team's coding agents talk to each other. It is an early multi-agent coordination layer. |
| [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop) | TypeScript | 7,111 | Lets CLI agents pick up and follow through on work in the background. It sends a card only when a decision is needed. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [wangzan101/Mika](https://github.com/wangzan101/Mika) | Kotlin | 10,766 | An on-device Android agent that operates apps and the web. It is part of the phone-as-agent-host trend. |
| [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) | Swift | 5,874 | Uses a roughly $7 ESP32 for AirPlay vision and USB HID input so a vision model can drive an iPhone. It needs no Mac or jailbreak. |
| [openfilm/openfilm](https://github.com/openfilm/openfilm) | TypeScript | 10,306 | Turns a coding agent into a video agent, with editors to adjust the output. |
| [tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft) | Rust | 19,816 | A parametric 3D CAD app in pure Rust, with MCP automation. |
| [wrong-nebula/forma](https://github.com/wrong-nebula/forma) | Rust | 7,032 | A 1.2 MB Rust rewrite of headless Blender with a B-rep engine, CLI and MCP server for agents. |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | Go | 31,987 | An autonomous AI penetration-testing system that is self-hosted and model-agnostic. Use it only on systems you are authorized to test. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | Python | 7,558 | Infrastructure for continually self-improving agents. The description is abstract, so check the code. |
| [bojieli/ai-infra-book](https://github.com/bojieli/ai-infra-book) | Python | 8,577 | An open-source book that derives LLM inference and training system design from hardware limits. It ships with calculation tools and experiments. |
| [calmrocks/ai-engineer-notebooks](https://github.com/calmrocks/ai-engineer-notebooks) | Jupyter Notebook | 765 | Framework-free Colab notebooks covering tool calling, RAG, evals, fine-tuning and security. They run on the free Groq API. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [ClickHouse/loom](https://github.com/ClickHouse/loom) | Python | 275 | Agent memory and code index linked to files and symbols, served over MCP. It is small in stars but backed by a credible database vendor. |
| [aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code) | Go | 3,207 | A Git-versioned map of a codebase and its DB schema that agents read before editing. It is a local-first MCP server. |
| [Zleap-AI/SAG-Wiki](https://github.com/Zleap-AI/SAG-Wiki) | Rust | 1,782 | A lightweight knowledge base for people and agents, with fast indexing and precise retrieval. |
| [Jatin-Roopchandani/LORE](https://github.com/Jatin-Roopchandani/LORE) | Python | 292 | Turns your e-books into a knowledge graph (GraphRAG + MCP). It cites every sentence and avoids spoilers past your chapter. |
| [YOLOW92/pagesift](https://github.com/YOLOW92/pagesift) | Rust | 320 | A local-first ingestion engine for web pages and documents, with layout-aware PDF/Office/OCR parsing. |
| [Dongbumlee/ontosmith](https://github.com/Dongbumlee/ontosmith) | Python | 306 | Builds governed knowledge graphs from documents, with each fact traceable to its evidence. |

## 3. Trend Signal Analysis

**Agent skills are the dominant attention magnet.** The `agent-skills` topic is full of packaged, domain-specific skills: Blender, ffmpeg, Roblox, UI design, geolocation, and Rust porting. Today's biggest trending gainer, [mattpocock/skills](https://github.com/mattpocock/skills), is the same pattern. Skills are becoming the main distribution unit for agent capability. They run across Claude Code, Codex, Cursor, Gemini CLI and Copilot.

**Agents are moving onto phones.** [Mika](https://github.com/wangzan101/Mika), [pinky](https://github.com/DIYgod/pinky), [esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) and [nanoMuse](https://github.com/nano-muse/nanoMuse) all give agents control of mobile devices, either on-device or through hardware.

**Cost and context are now first-class concerns.** [TokenEconomizer](https://github.com/microsoft/TokenEconomizer), [agy-fast](https://github.com/INK-Q/agy-fast), [magpie](https://github.com/yetone/magpie) (plan pooling) and the code-memory tools ([loom](https://github.com/ClickHouse/loom), [aoci-code](https://github.com/aoci-spec/aoci-code)) all aim to reduce wasted tokens or lost context.

**Platform formalization.** [cursor/plugins](https://github.com/cursor/plugins) and [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) show vendors shipping official extension and MCP surfaces. Many repos also pitch themselves as "Grok Bot alternatives" or build on a "DeepSeek Harness" (dsh). That points to a new wave of harness ecosystems around specific models. I can't tie this to specific releases from the data alone.

**Caution:** Several high-star results look like promotion or spam. Examples are the payment-API listing and the "2026" SEO-style repos. Verify the code before adopting anything.

## 4. Community Hot Spots

- **Agent skill packs** ([mattpocock/skills](https://github.com/mattpocock/skills), [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill), [blender-skills](https://github.com/EL4CTEO/blender-skills)): Reusable and portable across agents, so they are cheap to try and easy to adapt.
- **Token and cost control** ([TokenEconomizer](https://github.com/microsoft/TokenEconomizer)): Spend is a real constraint for heavy agent users, and a vendor-backed tool here deserves benchmarking.
- **Agent memory tied to code** ([loom](https://github.com/ClickHouse/loom), [aoci-code](https://github.com/aoci-spec/aoci-code)): Persistent, symbol-linked context is an emerging pattern for long-running coding agents.
- **Mobile device control via MCP** ([pinky](https://github.com/DIYgod/pinky), [Mika](https://github.com/wangzan101/Mika)): This opens up automation of apps that have no API.
- **Generative UI standards** ([openui](https://github.com/thesysdev/openui)): A standard format for agent-produced interfaces could matter if frameworks adopt it. Today it is unproven.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*