# AI Open Source Trends 2026-11-28

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-11-28 15:56 UTC

---

# AI Open Source Trends Report, 2026-11-28

**Data caveats:**
- Trending repos report total stars as ⭐0 in the input, so I show "n/a" for those and give only today's gain.
- Several topic-search repos have very large star totals for what look like new, thin projects. I've copied the numbers as given, but treat them as weak evidence.

---

## 1. Finds

- **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)**: It generates agent-usable command-line interfaces for existing software, with a hub (CLI-Hub) for sharing them. It suits anyone building agents that must drive desktop or legacy tools without GUI automation. The idea is sound, since CLIs are a natural tool format for agents, but check how reliable the generated wrappers are before depending on them.
- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)**: It trains a roughly 64M-parameter LLM from scratch, covering pretraining through fine-tuning, in about two hours. It is for engineers and students who want to understand the full training pipeline hands-on without a big GPU budget. It is educational rather than a production model.
- **[Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)**: An open-source agent aimed at CI/CD reliability, meaning diagnosing failing pipelines and incidents. It is for platform and SRE teams who want to try agentic triage. The input gives little detail, so judge it by running it on a real failing pipeline.
- **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)**: A Go MCP server and CLI that keeps a Git-versioned index of your codebase and DB schema for coding agents to read before editing. It is for teams whose agents lose context on large repos. Persistent, versioned code context is a real gap, but it is early.
- **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)**: It controls the cost of coding agents using experience-driven, black-box techniques that need no access to model internals. It is for anyone whose Claude Code or Codex bills have grown. It is a Microsoft project, so it is probably research-grade, and it is worth checking whether it ships benchmarks.
- **[google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)**: Agent Skills that work with the Stitch MCP server (Google's UI design tool) across Gemini CLI, Claude Code and Cursor. It is for front-end teams who want design-to-code inside their coding agent. It is a useful reference for the cross-agent Skills standard.

**Hype check:**
- Some topic-search entries combine huge star counts with vague "Grok Bot alternative" pitches ([OpenMausBot](https://github.com/milind-soni/OpenMausBot), [rakazo](https://github.com/elie222/rakazo), [OpenBot](https://github.com/CopilotKit/OpenBot)).
- [cleanyourtv](https://github.com/Gathin23/cleanyourtv) is a TV debloater with little AI content.
- I'd verify code and commit history before trusting any of these.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | n/a (+717) | A single API to search, scrape and access 550+ data providers for agents. Well established, but it is gaining fast again today. |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Python | n/a (+561) | Makes existing software agent-native by generating CLIs, with a shared CLI-Hub. It is a new approach to the agent tool-interface problem. |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | C++ | n/a (+111) | Intel's toolkit for optimizing and deploying AI inference. A mature project, and the steady gain suggests demand for CPU/edge inference. |
| [aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code) | Go | 3,102 | A local-first MCP server that keeps a Git-versioned codebase and schema map for coding agents. It targets long-term context and memory for Claude Code, Codex, Cursor and opencode. |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Python | 8,195 | Black-box cost control for coding agents, learned from experience. It speaks to the token-bill pressure of agentic coding. |
| [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) | TypeScript | 2,343 | An MCP accelerator plugin for Google Antigravity that claims -34% LLM turns and -31% token quota. The numbers are self-reported. |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 42,804 | Pools several paid plans (Claude, ChatGPT, Copilot, GLM, Kimi) and fails over to the next when one runs out. It works with any agent. |
| [qybaihe/bla](https://github.com/qybaihe/bla) | TypeScript | 7,113 | An MCP server and CLI that obfuscates and protects code against AI reverse-engineering agents. It is a defensive counterpart to the many RE-agent tools. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | n/a (+809) | A skills framework and development methodology for coding agents. Established, and still one of the strongest daily gainers. |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Python | n/a (+1,372) | A Claude Code bundle with 85 skills, 16 slash commands and 681 report-derived patterns for bug hunting and red-teaming. It is today's top gainer, but it is dual-use, so use it only with authorization. |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | Python | n/a (+270) | An open-source agent for CI/CD reliability. It shows agents moving into ops and incident work. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 4,683 | A personal agent from n8n with its own computer. It works on real websites (invoices, calls, cancelling trials) and asks before acting. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 2,863 | Lets any MCP agent operate your iPhone or Android phone, with you in the loop. It comes from a well-known developer. |
| [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) | Swift | 5,451 | Drives a real iPhone using a $7 ESP32 for USB HID input and AirPlay for vision. It needs no jailbreak, which makes it a clever hardware hack. |
| [reason-machines/reason-network](https://github.com/reason-machines/reason-network) | Rust | 1,826 | Lets a team's coding agents communicate with each other. It is an early multi-agent coordination layer. |
| [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop) | TypeScript | 6,764 | Lets a CLI agent pick up and follow through on tasks in the background, and only pings you for decisions. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | n/a (+517) | A local-first, open-source OpusClip alternative that cuts long videos into short clips with subtitles, covers and copy. It also runs as an MCP server. |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | HTML | n/a (+499) | A skill that gives coding agents 52 editorial diagram types as self-contained HTML and SVG. It is a practical alternative to Mermaid output. |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Python | n/a (+519) | An agent skill that researches a topic across Reddit, X, YouTube, HN and Polymarket and returns a grounded summary. |
| [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | Shell | n/a (+907) | A playbook of 125 rejection patterns and 117 tracked deadlines, packaged as an agent skill. It is useful if you ship mobile apps, though some of it is plain checklist content. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Python | 12,190 | 42 FFmpeg tools with an MCP server, so agents can edit video locally with no cloud or API keys. |
| [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | Python | 14,170 | Breaks a video down shot by shot into a VIDEO.md format, labeling each shot as filmed, AI-generated or coded. |
| [wangzan101/Mika](https://github.com/wangzan101/Mika) | Kotlin | 10,183 | An on-device Android agent that operates apps and the web for you. |
| [XinaTian/MROffice](https://github.com/XinaTian/MROffice) | TypeScript | 5,399 | Browser editors for Word, Excel and PowerPoint files, with a built-in copilot and an MCP server so external agents can edit documents. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | n/a (+391) | Trains a 64M-parameter LLM from scratch in about two hours. It is well suited for learning the full pipeline cheaply. |
| [bojieli/ai-infra-book](https://github.com/bojieli/ai-infra-book) | Python | 8,388 | An open-source book, with calculation tools and experiments, on quantitative design of LLM inference and training systems. |
| [deeplethe/utopia](https://github.com/deeplethe/utopia) | Rust | 8,796 | Billed as the "first open-source enterprise world model". That is a bold claim with few details, so check it before relying on it. |
| [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | Python | 7,589 | Infrastructure for continually self-improving agents. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Zleap-AI/SAG-Wiki](https://github.com/Zleap-AI/SAG-Wiki) | Rust | 1,720 | A lightweight knowledge base for people and agents, with fast indexing and precise retrieval. |
| [crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) | Python | 339 | Turns documents into a readable Markdown wiki that answers with citations. It claims 99.5% correct note reads versus 79% and 63% fewer tokens, which are self-reported numbers. |
| [YOLOW92/pagesift](https://github.com/YOLOW92/pagesift) | Rust | 315 | A local-first ingestion engine with layout-aware PDF, Office and OCR parsing plus persistent sync. |
| [slow-stack/mneme](https://github.com/slow-stack/mneme) | JavaScript | 263 | Long-term agent memory stored as readable local files and consolidated between sessions. It runs as a plugin or over MCP. |
| [FengZhenfei/carrel](https://github.com/FengZhenfei/carrel) | Python | 799 | Ontology-augmented generation for agents. |
| [Dongbumlee/ontosmith](https://github.com/Dongbumlee/ontosmith) | Python | 301 | Builds governed knowledge graphs from documents, with each fact traceable to its evidence. |

---

## 3. Trend Signal Analysis

**Skills and plugins for coding agents dominate.** The biggest gainers today are mostly packaged skills and extensions rather than standalone models or apps. Examples are Claude-BugHunter, superpowers, diagram-design, last30days-skill, stitch-skills and app-store-compliance. The `agent-skills` topic is full of domain bundles for video, UI design, Roblox and writing. Many of them list Claude Code, Codex, Cursor, Gemini CLI and Copilot together, which suggests the Agent Skills format is becoming a cross-vendor standard. Cursor's official plugin spec ([cursor/plugins](https://github.com/cursor/plugins), +214) points the same way.

**New directions:**
- **Agent-native interfaces to existing software.** CLI-Anything, ffmpeg-skill and the phone-control projects (pinky, Mika, esp32-iphone-agent) all give agents hands on tools that were built for humans.
- **Cost and context management for coding agents.** TokenEconomizer, agy-fast, aoci-code and magpie (pooling subscriptions) show that agent usage costs have become a first-order concern.
- **Defensive tooling against AI reverse engineering**, such as bla, alongside many offensive RE and bug-hunting skills.
- **"Harness" ecosystems around DeepSeek.** The dsh-* and yoke repos build apps and plugins for a DeepSeek-based agent harness, which mirrors the Claude Code plugin boom.

**Industry link:** Several repos mention Claude Opus 5.5, Antigravity, Grok Build and Seedance 2.5. The wave of "Grok Bot alternative" repos suggests competitors are positioning against new first-party bots. Treat that cluster cautiously, because star counts there look unusual.

---

## 4. Community Hot Spots

- **Agent skill bundles and the cross-agent Skills standard.** Try [superpowers](https://github.com/obra/superpowers) or [stitch-skills](https://github.com/google-labs-code/stitch-skills). Building skills that work across Claude Code, Codex, Cursor and Gemini CLI looks like a durable investment.
- **Agent-native tool interfaces (CLI and MCP).** Look at [CLI-Anything](https://github.com/HKUDS/CLI-Anything) and [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill). Wrapping existing software for agents is where much of the practical work is moving.
- **Token cost and persistent context.** [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) and [aoci-code](https://github.com/aoci-spec/aoci-code) address two of the most common complaints about coding agents: bills and lost context.
- **Phone and computer-use agents.** [pinky](https://github.com/DIYgod/pinky) and [nod](https://github.com/n8n-io/nod) both use human-in-the-loop designs. Read how they handle approval before the agent takes irreversible actions.
- **Learning to train small models.** [minimind](https://github.com/jingyaogong/minimind) is a low-cost way to understand pretraining and fine-tuning end to end.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*