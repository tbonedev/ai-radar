# AI Open Source Trends 2026-12-03

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-03 08:37 UTC

---

# AI Open Source Trends Report, 2026-12-03

**Data caveats:**
- The trending list reports total stars as 0 for every repo, so totals are shown as "—" and only today's gain is given.
- Several topic-search star counts look implausible. Examples are a 93k-star "free model plugin" and a 62k-star TV debloater, both with generic descriptions. Treat those totals as unreliable, and possibly farmed or mis-reported.

---

## 1. Finds

- **[ClickHouse/loom](https://github.com/ClickHouse/loom)**
  - **What it does:** A self-hosted shared memory layer for coding agents. Memories are linked to specific files and symbols, and they surface when an agent edits those files. It ships an MCP server, Claude Code and Codex plugins, and SDKs, and stores everything in ClickHouse.
  - **Who it's for:** Teams running several agents on one codebase who want persistent, code-anchored context. It comes from a credible vendor, so it is less likely to be an empty shell.
- **[Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)**
  - **What it does:** An open-source agent aimed at CI/CD reliability. Today's +302 stars is steady rather than viral.
  - **Who it's for:** Platform and SRE engineers who want an agent for pipeline failures. The description is thin, so check the repo for how much it can actually do.
- **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)**
  - **What it does:** "Experience-driven black-box cost control for coding agents", meaning it reduces token spend without access to model internals.
  - **Who it's for:** Anyone whose Claude Code or Codex bill is growing. Microsoft authorship makes it worth a look, but check the benchmarks yourself.
- **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)**
  - **What it does:** A local-first Go MCP server and CLI that keeps a Git-versioned index of your code and database schema for agents to read before editing.
  - **Who it's for:** Developers with large or legacy repos where agents lose context. Its star count (3,187) is unverified.
- **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)**
  - **What it does:** Generates agent-friendly CLIs for existing software, with a hub (CLI-Hub) of the results.
  - **Who it's for:** Agent builders who want to drive GUI-first tools without computer-use hacks. It gained +577 today.
- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)**
  - **What it does:** A from-scratch recipe to train a 64M-parameter LLM in about two hours.
  - **Who it's for:** Learners who want to see pretraining, SFT and RLHF end to end on a single GPU. It is a teaching project, not a production model, but it is well regarded.

**Treat with skepticism:**
- [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) promises unlimited free access to "DeepSeek V4.1 Flash and Kimi K3" with no key. That is likely a proxy or credential-sharing scheme.
- The "dsh" ecosystem (dsh-Go, dsh-TUI, dsh-ppt, dsh-email and others) looks like a cluster of near-identical repos with large star counts.
- [yetone/magpie](https://github.com/yetone/magpie) pools multiple paid subscriptions behind one endpoint. That may breach provider terms.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Python | — (+577) | Turns arbitrary software into agent-native CLIs, with a public CLI-Hub. Strong momentum for a tooling-layer idea. |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | — (+839) | Web data and crawling API for agents, now pitched as "knowledge infrastructure". It is established, so the news is the repositioning, not the project. |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | C++ | — (+157) | Intel's toolkit for optimizing and deploying inference on CPU, GPU and NPU. A mature option for non-NVIDIA deployment. |
| [cursor/plugins](https://github.com/cursor/plugins) | TypeScript | — (+232) | Cursor's plugin specification plus official plugins. It shows editors converging on a shared plugin and skill format. |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Python | 8,333 | Black-box cost control for coding agents. Cost is now a first-class concern for agent users. |
| [aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code) | Go | 3,187 | Git-versioned codebase and schema map served over MCP. It aims to give Claude Code, Codex, Cursor and opencode durable context. |
| [Nimbleway/webrouter](https://github.com/Nimbleway/webrouter) | Python | 1,262 | An open standard for connecting agents to the web. Its adoption is unproven. |
| [migsilva89/loadout](https://github.com/migsilva89/loadout) | Swift | 105 | macOS app showing which skills, commands, subagents, plugins and MCP servers your assistants load, with real usage. It is small but addresses a real gap. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Python | — (+1,595) | Claude Code skill bundle with 85 skills, 16 slash commands and 681 report-derived patterns for bug hunting and red-teaming. It is the day's largest gainer. |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | — (+973) | Agentic skills framework and development methodology. It is already well known and still gaining. |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | Python | — (+302) | Open-source agent for CI/CD reliability. It targets a concrete operations pain point. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 6,362 | A personal agent with its own computer. It handles invoices, call prep and trial cancellations on real websites, and asks before acting. |
| [reason-machines/reason-network](https://github.com/reason-machines/reason-network) | Rust | 1,861 | Lets a team's coding agents talk to each other. It is an early multi-agent coordination layer. |
| [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop) | TypeScript | 7,053 | Runs CLI agents in the background and only pings you with a card when a decision is needed. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 2,983 | Lets an MCP agent operate your iPhone or Android phone, with you in the loop. The author is well known. |
| [wangzan101/Mika](https://github.com/wangzan101/Mika) | Kotlin | 10,679 | On-device Android agent that operates apps and the web. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | — (+790) | Local-first OpusClip alternative with an MCP server. It cuts long videos into short clips with captions, covers and copy for Douyin, TikTok and Shorts. |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | HTML | — (+809) | A skill that generates 54 diagram types as self-contained HTML and SVG, as an alternative to Mermaid output. It works with Claude Code, Codex, Cursor and Pi. |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Python | — (+693) | Agent skill that researches a topic across Reddit, X, YouTube, TikTok, HN, Polymarket and more than 15 other sources. |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | TypeScript | — (+400) | Skills for the Stitch MCP server, following the Agent Skills open standard. They work across Gemini CLI, Claude Code and Cursor. |
| [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | Shell | — (+396) | Playbook and agent skill covering 128 documented rejection patterns and 117 regulatory deadlines. It is a niche but practical use of skills. |
| [openfilm/openfilm](https://github.com/openfilm/openfilm) | TypeScript | 10,218 | Turns a coding agent into a video agent, with editors to change its output. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Python | 13,825 | 41 FFmpeg tools exposed over an MCP server, with no cloud. Its star total looks inflated. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | — (+557) | Trains a 64M LLM from scratch in about two hours. It is a good educational pipeline. |
| [bojieli/ai-infra-book](https://github.com/bojieli/ai-infra-book) | Python | 8,545 | Open book manuscript with quantitative derivations of LLM inference and training system design, plus calculators. |
| [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | Python | 7,563 | Infrastructure for continually self-improving agents. The claims are broad, so verify them. |
| [calmrocks/ai-engineer-notebooks](https://github.com/calmrocks/ai-engineer-notebooks) | Jupyter Notebook | 765 | Framework-free Colab notebooks covering tool calling, RAG, evals, LoRA and security. They run on the free Groq API. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [ClickHouse/loom](https://github.com/ClickHouse/loom) | Python | 265 | Shared agent memory, document search and code index, linked to files and symbols. It has a low star count but strong provenance. |
| [Zleap-AI/SAG-Wiki](https://github.com/Zleap-AI/SAG-Wiki) | Rust | 1,770 | Lightweight knowledge base for people and agents, with fast indexing. |
| [YOLOW92/pagesift](https://github.com/YOLOW92/pagesift) | Rust | 321 | Local-first web and document ingestion with layout-aware PDF, Office and OCR parsing. |
| [slow-stack/mneme](https://github.com/slow-stack/mneme) | JavaScript | 268 | Long-term agent memory stored as readable local files and consolidated between sessions. It runs over MCP. |
| [Jatin-Roopchandani/LORE](https://github.com/Jatin-Roopchandani/LORE) | Python | 282 | GraphRAG over your e-books. It cites every sentence and avoids spoilers beyond your current chapter. |
| [Dongbumlee/ontosmith](https://github.com/Dongbumlee/ontosmith) | Python | 305 | Builds governed knowledge graphs where each fact is gated and traceable to its source. |

---

## 3. Trend Signal Analysis

**Skills and plugins for coding agents dominate.** Of the day's 16 trending repos, at least seven are skill bundles or agent tooling:
- Claude-BugHunter
- superpowers
- diagram-design
- last30days-skill
- stitch-skills
- app-store-compliance
- cursor/plugins

The Agent Skills format is now cross-vendor. Repos routinely list Claude Code, Codex, Cursor, Gemini CLI, Copilot, Pi and Antigravity as targets. Skills have become the distribution unit for domain expertise, much as npm packages were for libraries.

**New directions:**
- **Agent memory and code context.** loom, aoci-code, mneme and SAG-Wiki all store memory as inspectable files or a code-anchored index behind MCP. This is a shift away from opaque vector stores.
- **Cost control for agents.** TokenEconomizer and agy-fast (which claims 34% fewer turns, unverified) treat token spend as an optimization target.
- **Agents operating devices.** pinky, Mika and the ESP32-iPhone agent drive real phones.
- **"Rewrite it in X" with agents.** fast-anything and rust-anything are agent-assisted, verified ports.

**Industry context:**
- Many repos mention DeepSeek, Kimi, GLM and Grok. The "Grok Bot alternative" repos (OpenMausBot, rakazo, AnyModelBot, OpenBot) suggest an agent-bot product launch is driving clone activity.
- The DeepSeek "Harness" (dsh) plugin ecosystem is growing fast, but its star counts look suspicious.
- Coding-agent CLIs are being treated as a platform, with MCP as the common interface.

---

## 4. Community Hot Spots

- **Agent memory and code indexing ([loom](https://github.com/ClickHouse/loom), [aoci-code](https://github.com/aoci-spec/aoci-code), [mneme](https://github.com/slow-stack/mneme)).** This is the most active architectural question for multi-session and multi-agent work, and the designs are converging on local, inspectable storage over MCP.
- **Making existing software agent-callable ([CLI-Anything](https://github.com/HKUDS/CLI-Anything)).** Generating CLIs may be more robust than screen-driving agents. Evaluate it on a tool you already use.
- **Agent cost governance ([TokenEconomizer](https://github.com/microsoft/TokenEconomizer)).** Worth benchmarking against your own agent traces before the next billing cycle.
- **Domain skill packs ([Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter), [stitch-skills](https://github.com/google-labs-code/stitch-skills), [app-store-compliance](https://github.com/mjmirza/app-store-compliance)).** Review the content for quality before installing. Skills run with agent privileges, and a security-themed bundle deserves extra scrutiny.
- **Local-first media pipelines ([autoclip](https://github.com/zhouxiaoka/autoclip), [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)).** MCP-wrapped local tools for video are an emerging pattern that avoids cloud lock-in.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*