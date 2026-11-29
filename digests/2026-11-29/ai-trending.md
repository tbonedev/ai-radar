# AI Open Source Trends 2026-11-29

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-11-29 15:58 UTC

---

# AI Open Source Trends Report, 2026-11-29

**Data caveat:** Trending entries show total stars as 0, so that field is missing and not a real count. I write "n/a" for total stars on those and cite only the "+today" figure. Several topic-search repos show 10k–90k stars on very niche, mostly new projects, for example `dsh-our-free-model` at 90,511 and `cleanyourtv` at 61,851. Treat those counts with suspicion, because they may be inflated or farmed. I quote them verbatim but don't treat them as quality evidence.

---

## 1. Finds

- **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)** wraps existing software in agent-friendly command-line interfaces, with a hub (CLI-Hub) of the results. It suits anyone who wants Claude Code or Codex to drive GUI-first or API-less tools without writing custom MCP servers. At +617 today the momentum is real, but check how many of the generated CLIs are actually usable.
- **[Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)** is an open-source agent aimed at CI/CD reliability, meaning triage and diagnosis of pipeline failures. Platform and SRE engineers who lose time to flaky pipelines should try it. The listing gives no benchmarks, so test it on your own failing runs first.
- **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** does "experience-driven black-box cost control for coding agents", which means cutting token spend without modifying the agent. It's for teams whose Claude Code or Codex bills are growing. It's the one entry here with a major-vendor research origin, so it's more credible than most.
- **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** is a Go MCP server and CLI. It keeps a Git-versioned index of your codebase and database schema that agents read before editing. It targets large or legacy repos where agents lose context. It's also a concrete take on persistent agent memory that you can inspect in version control.
- **[Nimbleway/webrouter](https://github.com/Nimbleway/webrouter)** is pitched as an open standard for connecting agents to the web. Compare it with [firecrawl](https://github.com/firecrawl/firecrawl) (+657 today), which covers the same job as a hosted API. It could be useful, but the description is vague and it's vendor-driven, so it needs a close look before you adopt it.
- **[qybaihe/bla](https://github.com/qybaihe/bla)** is a "Blue Defense" MCP server and CLI. It obfuscates JS/TS, Electron ASAR, WASM and native binaries to resist AI reverse-engineering agents. Anyone shipping client-side code who is worried about agent-assisted cloning could use it. It's an interesting inversion of the usual offense-side tooling, but its effectiveness is unproven.

**Hype watch:** `dsh-our-free-model` claims unlimited free frontier models with no key. Be skeptical of the claim and of its 90,511 stars. Several "Grok Bot alternative" repos (`rakazo`, `OpenMausBot`) look like copycats of the same idea. `Claude-BugHunter` (+1,219) is a prompt and skill bundle, not a tool. Its "681 patterns" are unaudited, and the project is dual-use, so review it before running it.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Python | n/a (+617) | Generates agent-native CLIs for arbitrary software and publishes them to CLI-Hub. It's the clearest "make everything callable by agents" project today. |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | n/a (+657) | Search, scrape and 550+ data providers behind one API for agents. It's established, so it's the baseline for the web-access category. |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Python | 8,236 | Black-box cost control for coding agents, learned from experience. It targets the growing token-bill problem. |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | C++ | n/a (+100) | Intel's toolkit for optimizing and deploying inference. It's mature and a steady pick for CPU and edge deployments. |
| [aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code) | Go | 3,121 | A local-first MCP server that keeps a Git-versioned map of code and schema. It gives agents long-term context. |
| [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) | TypeScript | 2,661 | An MCP accelerator plugin for Google Antigravity. It claims -34% LLM turns and -31% token quota, which are self-reported numbers. |
| [Nimbleway/webrouter](https://github.com/Nimbleway/webrouter) | Python | 840 | An open standard to connect agents to the web. It's early, and the vendor-backed spec needs scrutiny. |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 43,165 | Pools several paid plans (Claude, ChatGPT, Copilot, Kimi) and fails over when one is exhausted. It's useful, but check provider terms of service. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | n/a (+825) | An agentic skills framework and development methodology. It's already well known, so it's the reference point for skill bundles. |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | Python | n/a (+308) | An open-source agent for CI/CD reliability. It's an applied, ops-focused agent rather than yet another framework. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 5,129 | A personal agent with its own computer that works on real websites and asks before acting. It's from n8n and runs locally with your choice of model. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 2,886 | Lets any MCP agent operate an iPhone or Android phone with a human in the loop. It's practical mobile control. |
| [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) | Swift | 5,543 | Uses a $7 ESP32 as USB HID hands and AirPlay as eyes for a vision model to drive an iPhone. It's a hardware trick that needs no jailbreak. |
| [reason-machines/reason-network](https://github.com/reason-machines/reason-network) | Rust | 1,832 | Lets a team's coding agents talk to each other. It's an early multi-agent coordination layer. |
| [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop) | TypeScript | 6,830 | Lets CLI agents pick up and follow tasks in the background, and escalates only uncertain decisions. |
| [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | Python | 7,578 | Infrastructure for continually self-improving agents. The claims are ambitious and the evidence in the listing is thin. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | n/a (+559) | A local-first open-source alternative to OpusClip with an MCP server. It cuts long videos into short ones with captions, covers and copy. |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Python | n/a (+556) | An agent skill that researches a topic across Reddit, X, YouTube, HN and Polymarket and returns a grounded summary. |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | HTML | n/a (+532) | 52 diagram types as self-contained HTML and SVG for multiple coding agents. It's a design-quality skill rather than a Mermaid wrapper. |
| [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | Shell | n/a (+717) | A playbook of 128 documented rejection patterns, plus deadlines such as the EU AI Act, packaged as an agent skill. It's useful for mobile developers. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Python | 12,529 | 42 FFmpeg tools with a machine-readable contract and an MCP server. It's local, with no cloud and no keys. |
| [openfilm/openfilm](https://github.com/openfilm/openfilm) | TypeScript | 9,786 | Turns a coding agent into a video agent, with editors to adjust the output. |
| [Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth) | Python | 7,837 | An agent skill that geolocates photos using OpenStreetMap, elevation skylines and satellite imagery, and shows its work. |
| [wangzan101/Mika](https://github.com/wangzan101/Mika) | Kotlin | 10,251 | An on-device Android agent that operates apps and the web for you. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | n/a (+355) | Trains a 64M-parameter LLM from scratch in about two hours. It's a strong learning resource for the full pretraining pipeline. |
| [bojieli/ai-infra-book](https://github.com/bojieli/ai-infra-book) | Python | 8,419 | An open-source book on AI infrastructure with quantitative derivations for LLM inference and training systems. It includes calculation tools and experiments. |
| [deeplethe/utopia](https://github.com/deeplethe/utopia) | Rust | 8,834 | Claims to be the "world's first open-source enterprise world model". The claim is unverified and the details are sparse, so be cautious. |
| [calmrocks/ai-engineer-notebooks](https://github.com/calmrocks/ai-engineer-notebooks) | Jupyter Notebook | 764 | Framework-free Colab notebooks covering tool calling, RAG, evals, fine-tuning and MCP, running on the free Groq API. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Zleap-AI/SAG-Wiki](https://github.com/Zleap-AI/SAG-Wiki) | Rust | 1,730 | A lightweight knowledge base for people and agents, with fast indexing and precise retrieval. It's an early Rust entry. |
| [crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) | Python | 345 | Turns documents into a readable Markdown wiki that answers with citations. It reports 99.5% right-note reads versus 79% and 63% fewer tokens, which are self-reported numbers. |
| [YOLOW92/pagesift](https://github.com/YOLOW92/pagesift) | Rust | 315 | A local-first ingestion engine with layout-aware PDF, Office and OCR parsing, and verifiable data graphs. |
| [Dongbumlee/ontosmith](https://github.com/Dongbumlee/ontosmith) | Python | 301 | Builds governed knowledge graphs in which every fact is traceable to its evidence. |
| [slow-stack/mneme](https://github.com/slow-stack/mneme) | JavaScript | 264 | Long-term agent memory stored as readable local files and consolidated between sessions. It runs as a plugin or over MCP. |
| [jzjzzzzzzz/agent-me](https://github.com/jzjzzzzzzz/agent-me) | Python | 632 | Distills your knowledge and decisions into an inspectable agent twin. |

---

## 3. Trend Signal Analysis

**Skills are the dominant artifact.** Most of today's trending list is not software in the traditional sense. It's packaged skills and playbooks for coding agents: Claude-BugHunter, superpowers, diagram-design, last30days, stitch-skills, app-store-compliance and about a dozen topic hits. The "Agent Skills" format is now a distribution channel in its own right, and nearly every skill README lists Claude Code, Codex, Cursor and Gemini CLI together. Skills are portable across agents. Many are also thin, with little code behind them, so quality varies widely.

**Agents operating the physical and graphical world.** Pinky, the ESP32 iPhone agent, Mika and nod all let agents use phones and computers. CLI-Anything attacks the same problem from the opposite side by making software CLI-native.

**Cost and context control.** TokenEconomizer, agy-fast, aoci-code and mneme address token spend and persistent memory. These are the pain points of heavy daily agent use.

**New directions.** There is a visible cluster of "DeepSeek Harness" (dsh) plugins and tools (dsh-TUI, dsh-ppt, dsh-email, yoke, movo). That suggests a new agent harness is building an ecosystem the way Claude Code did. There is also defensive tooling against AI reverse engineering (bla), and a wave of "Grok Bot alternative" clones that points to a recently launched product being cloned.

**Industry link.** Skill repos explicitly reference recent models (Opus 5.5, Seedance, Kimi K3, DeepSeek V4.1) and agents such as Grok Build and Antigravity. That tracks the model-agnostic, multi-harness shift in coding agents. Treat the very high star counts with caution, since some may be inflated.

---

## 4. Community Hot Spots

- **Agent-native interfaces ([CLI-Anything](https://github.com/HKUDS/CLI-Anything), [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill))**: a CLI plus a machine-readable contract is emerging as the lightest way to give agents new tools. It's worth prototyping against your own internal tools.
- **Agent cost and context management ([TokenEconomizer](https://github.com/microsoft/TokenEconomizer), [aoci-code](https://github.com/aoci-spec/aoci-code), [mneme](https://github.com/slow-stack/mneme))**: measure these against your own token bills and long-session quality.
- **Phone and device control by agents ([pinky](https://github.com/DIYgod/pinky), [esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent))**: cheap hardware-based approaches avoid jailbreaks and developer accounts. They're interesting for testing automation, but consider the security implications.
- **Ops-focused agents ([opensre](https://github.com/Tracer-Cloud/opensre))**: applied agents for CI/CD and incident work are more practical than general frameworks.
- **Learning from scratch ([minimind](https://github.com/jingyaogong/minimind), [ai-infra-book](https://github.com/bojieli/ai-infra-book))**: good hands-on resources for understanding training and inference systems below the API layer.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*