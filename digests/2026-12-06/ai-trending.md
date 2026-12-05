# AI Open Source Trends 2026-12-06

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-05 16:03 UTC

---

# AI Open Source Trends Report, 2026-12-06

**Data caveat:** the Trending list reports total stars as 0 for every repo, so the tables show "n/a" for those totals and give only today's gain. Several topic-search star counts also look inflated (see Trend Signal Analysis).

## 1. Finds

- **[jundot/omlx](https://github.com/jundot/omlx)**: An LLM inference server for Apple Silicon with continuous batching and an SSD KV cache, run from the macOS menu bar. It suits Mac users who want to serve local models to several clients or agents without the usual one-request-at-a-time slowdown.
- **[thesysdev/openui](https://github.com/thesysdev/openui)**: An open standard for generative UI, where a model emits structured UI that the client renders. It suits teams building agent front-ends who want a shared format instead of ad-hoc JSON. It had the second-largest gain on the list (+969), though a spec only matters if renderers and models adopt it.
- **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)**: A black-box cost-control layer for coding agents that learns from past runs to cut token spend. It is useful for anyone whose Claude Code or Codex bill is climbing. Check the repo for benchmarks, since the description gives no figures.
- **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)**: A Go MCP server and CLI that keeps a Git-versioned index of your code and database schema, which agents read before editing. It suits large or legacy repos where agents lose context between sessions.
- **[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)**: A collection of DESIGN.md files derived from well-known brand design systems. You drop one into a project and the coding agent generates matching UI. It is cheap to try for front-end work and is a curated list rather than a tool. It gained +687 today.
- **[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)**: An agent skill that rewrites a codebase in Rust piece by piece, checking each piece against the original. It targets teams considering a gradual migration. The sibling [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) takes the narrower approach of porting only the hot 5%.

**Treat with suspicion:** [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) claims unlimited free frontier models with no login. That is almost certainly unsustainable, and the 94,693 stars are implausible for a plugin. The same applies to [Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5), which is pitched as a "reverse-engineering" tool. [Niko1221/Strata](https://github.com/Niko1221/Strata) (+787) claims one-click big models on any hardware, but the claim is unverified. Audit all three before installing anything from them.

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [jundot/omlx](https://github.com/jundot/omlx) | Python | n/a (+75) | Apple Silicon LLM server with continuous batching and SSD caching, managed from the menu bar. It brings server-style throughput to local Mac setups. |
| [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) | C++ | n/a (+169) | The reference C/C++ LLM inference engine. It is well established, and the daily gain shows steady demand for local inference. |
| [Niko1221/Strata](https://github.com/Niko1221/Strata) | C++ | n/a (+787) | A new inference engine claiming Intel, AMD, Nvidia and Apple support with one-click installs. Today's gain is large, but the claims are unproven and the repo is young. |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | TypeScript | n/a (+346) | Gives coding agents access to Chrome DevTools via MCP. It lets agents debug and inspect live pages. |
| [cursor/plugins](https://github.com/cursor/plugins) | TypeScript | n/a (+276) | Cursor's plugin specification and official plugins. It signals an editor-level plugin ecosystem forming. |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Python | 8,389 | Experience-driven cost control for coding agents, treating the agent as a black box. It targets the growing token-spend problem. |
| [aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code) | Go | 3,221 | A persistent codebase and schema map served over MCP for agents. It aims to give coding agents long-term context. |
| [thesysdev/openui](https://github.com/thesysdev/openui) | TypeScript | n/a (+969) | An open standard for generative UI. It is worth watching for adoption by agent front-ends. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | n/a (+1,117) | A personal `.agents` skills directory, shared as reusable skills. It had the biggest gain on the list, which shows the pull of practitioner-curated skill sets. |
| [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) | Python | n/a (+388) | Routes Claude Code, Codex, OpenCode and other harnesses to free token pools. It is popular, but the free-token supply and ToS status are uncertain. |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 45,941 | Pools multiple paid AI plans and fails over to the next when one runs out. It is useful for heavy agent users, but check each provider's terms. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 6,863 | A personal agent with its own computer, from the n8n team. It runs locally with your chosen model and asks before acting. |
| [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop) | TypeScript | 7,147 | Lets CLI agents pick up and follow through on tasks in the background. It sends a card only when a decision is needed. |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | Rust | 14,290 | A skill for incremental Rust rewrites, verified against the original at each step. It covers 12 source languages. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Python | 14,431 | 41 FFmpeg tools with an MCP server for local video editing by agents. It needs no cloud or API keys. |
| [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | Python | 7,559 | Infrastructure for continually self-improving agents. It is an early-stage idea, so check for real results. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | n/a | n/a (+687) | Brand design-system DESIGN.md files for agent-driven UI generation. It is a curated list rather than software. |
| [openfilm/openfilm](https://github.com/openfilm/openfilm) | TypeScript | 10,380 | An open-source video agent that turns a coding agent into a video producer, with editors for changing the output. |
| [Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth) | Python | 8,209 | A skill that geolocates a photo using OpenStreetMap, elevation skylines and satellite imagery. It shows its work. |
| [wangzan101/Mika](https://github.com/wangzan101/Mika) | Kotlin | 10,820 | An on-device Android agent that operates apps and the web for you. |
| [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) | Swift | 5,895 | Lets a vision model drive a real iPhone using a $7 ESP32 acting as USB HID. It needs no jailbreak. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,057 | Lets MCP agents operate an iPhone or Android phone with the user in the loop. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | Python | n/a (+175) | A local UI to run and train LLMs and diffusion models. Its model list includes Qwen4, DeepSeek-V4.1, Gemma 4 and FLUX. |
| [bojieli/ai-infra-book](https://github.com/bojieli/ai-infra-book) | Python | 8,592 | An open-source Chinese book that derives LLM inference and training system design from hardware limits. It comes with calculation tools. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Zleap-AI/SAG-Wiki](https://github.com/Zleap-AI/SAG-Wiki) | Rust | 1,784 | A lightweight knowledge base for people and agents, with fast indexing and retrieval. |
| [crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) | Python | 355 | Turns documents into a readable Markdown wiki that answers with citations. It claims 63% fewer LLM tokens, which is unverified. |
| [Dongbumlee/ontosmith](https://github.com/Dongbumlee/ontosmith) | Python | 308 | Builds knowledge graphs from documents, with each fact traceable to its evidence. |
| [Jatin-Roopchandani/LORE](https://github.com/Jatin-Roopchandani/LORE) | Python | 293 | A GraphRAG and MCP reader that answers questions about your e-books with citations and no spoilers past your chapter. |
| [YOLOW92/pagesift](https://github.com/YOLOW92/pagesift) | Rust | 322 | A local-first ingestion engine for web pages and PDF, Office and OCR documents. |
| [FuRongJun-1999/dsh-memory](https://github.com/FuRongJun-1999/dsh-memory) | Python | 778 | Local long-term agent memory stored as Markdown, with evidence-backed recall over MCP. |

## 3. Trend Signal Analysis

**Skills and harness tooling dominate.** The largest daily gains are for skill collections and plugin specs: [mattpocock/skills](https://github.com/mattpocock/skills) (+1,117), [openui](https://github.com/thesysdev/openui) (+969), [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (+687) and [cursor/plugins](https://github.com/cursor/plugins) (+276). The `agent-skills` and `claude-code` topics are full of domain skills for Blender, FFmpeg, Roblox, SEO and game modding. The reusable unit is shifting from the agent to the skill file, and from the prompt to the spec.

**Cost and access are the pain points.** [magpie](https://github.com/yetone/magpie), [free-claude-code](https://github.com/Alishahryar1/free-claude-code) and [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) all address the same problem: coding-agent spend. Pooling plans and routing to free tiers is popular but legally fragile.

**New directions.**
- Agents that operate phones, including Android, iPhone via ESP32 and MCP bridges ([Mika](https://github.com/wangzan101/Mika), [pinky](https://github.com/DIYgod/pinky)).
- "Open alternative to Grok Bot" clones, which appear several times in the list.
- A cluster of "DSH" (DeepSeek Harness) plugins that look to be built around DeepSeek's harness and the V4.1 release.

**Local inference keeps moving.** [omlx](https://github.com/jundot/omlx), [llama.cpp](https://github.com/ggml-org/llama.cpp) and [unsloth](https://github.com/unslothai/unsloth) (listing Qwen4, DeepSeek-V4.1 and Gemma 4) show that new open-weight releases quickly get local tooling.

**Data quality warning.** Several topic results have implausible star counts, especially the `dsh-*` repos and "free model" repos. Treat those totals as star-farmed until shown otherwise.

## 4. Community Hot Spots

- **Agent skills and spec files (SKILL.md, DESIGN.md):** The format is cheap to adopt and spreads fast. Start with [mattpocock/skills](https://github.com/mattpocock/skills) and [awesome-design-md](https://github.com/VoltAgent/awesome-design-md).
- **Persistent code context over MCP:** [aoci-code](https://github.com/aoci-spec/aoci-code) and [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) address agents losing context and being unable to see runtime behavior.
- **Agent cost control:** [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) matters as agent usage scales. Benchmark it on your own workload.
- **Apple Silicon serving:** [omlx](https://github.com/jundot/omlx) is worth testing if you serve local models from a Mac.
- **Generative UI standards:** [openui](https://github.com/thesysdev/openui) is worth tracking, but wait for evidence of real renderer and model support before committing.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*