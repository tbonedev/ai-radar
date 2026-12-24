# AI Open Source Trends 2026-12-24

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-24 14:36 UTC

---

# AI Open Source Trends Report: 2026-12-24

**Data caveats:**
- The Trending feed reports 0 total stars for every repo, which looks like a capture gap. Those rows show "n/a" plus today's gain.
- Several unfamiliar Topic Search repos have very large star counts that nothing else here corroborates. Treat them with caution.
- This report is based on the repo descriptions; I did not run or audit any code.

## 1. Finds

- **[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)** (+1,654 today) is a computer-use agent and CLI that drives desktop, browser and terminal workflows on isolated target machines.
  *For:* QA, release and IT automation engineers who need GUI tasks run somewhere other than their own machine.
- **[alibaba/open-code-review](https://github.com/alibaba/open-code-review)** (+440) is a code reviewer that combines deterministic rule pipelines (null-pointer, thread-safety, XSS, SQL injection) with an LLM agent that leaves line-level comments.
  *For:* teams that find LLM-only review noisy; it works with OpenAI- and Anthropic-compatible endpoints.
- **[kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)** (+851) turns a website into a typed API client using coding agents such as Claude Code or Codex.
  *For:* integration developers facing sites with no public API, though you should check the site's terms first and expect breakage when the frontend changes.
- **[anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime)** (+429) enforces filesystem and network restrictions on any process at the OS level, without a container.
  *For:* anyone running agents, MCP servers or untrusted scripts locally who finds Docker too heavy.
- **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** (9,681 stars) is described as "experience-driven black-box cost control" for coding agents.
  *For:* teams whose agent bills are growing; the description gives no savings figures, so benchmark it on your own tasks.
- **[StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx)** (1,225 stars) is a local MCP server for retrieval over PDF, Word, PowerPoint and HTML that uses no LLM at indexing time.
  *For:* document-heavy agent builders; its claimed 97% FinanceBench accuracy and ~50 ms search are self-reported.

**Be careful with these:**
- **[Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)** advertises unlimited free frontier models and reuses other clients' login sessions. That puts your credentials and accounts at risk, and I would not install it.
- **[alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)** claims a bare-metal, self-evolving AI OS in assembly. The claims are extraordinary, so verify before believing them.

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) | TypeScript | n/a (+429) | OS-level filesystem and network sandbox for arbitrary processes. A lightweight containment layer for agent tool execution. |
| [pydantic/monty](https://github.com/pydantic/monty) | Rust | n/a (+124) | Secure Python sandbox for AI-written code. Worth a look if your agent executes generated Python. |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 51,900 | Pools several model subscriptions and fails over between them across coding agents. Check each provider's terms before routing plans this way. |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Python | 9,681 | Black-box cost control for coding agents. Targets spend without requiring changes inside the agent. |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | Rust | 8,217 | Finds slow code, tests a fix in a private copy and reports time saved, diff and memory cost. Ships as a CLI, MCP server and agent plugin. |
| [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) | TypeScript | 6,289 | MCP accelerator plugin for Google Antigravity. Claims 34% fewer LLM turns and 31% less token quota. |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | Python | n/a (+80) | Established AI gateway for 100+ model APIs. Listed for completeness; it now describes itself as having a Rust core. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [stablyai/orca](https://github.com/stablyai/orca) | TypeScript | n/a (+3,007) | Runs a fleet of coding agents on your own subscriptions from desktop, mobile or a remote runtime. It has the biggest daily gain on the list. |
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | Python | n/a (+1,654) | Computer-use agent and CLI for isolated target machines. Strong first-day-style momentum from a major vendor. |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | TypeScript | n/a (+1,050) | Controls Claude Code, Codex and others from any computer or phone. Part of the same remote-control wave as Orca. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 7,988 | Self-run personal agent with its own computer that asks before acting. Notable for coming from the n8n team. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,620 | Lets any MCP agent use an iPhone or Android phone with a human in the loop. Useful for mobile testing and personal automation. |
| [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) | Swift | 6,421 | Controls a real iPhone via AirPlay video and a $7 ESP32 acting as USB input. A clever hardware route with no jailbreak or developer account. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | Go | n/a (+440) | Hybrid rules-plus-LLM code review with line-level comments. Its description says it is battle-tested at Alibaba's scale. |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | Rust | n/a (+378) | Local-first, bot-free AI meeting notepad with SQLite storage and your own keys. A privacy-minded alternative to Granola. |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | Python | n/a (+360) | Self-hosted AI news radar with daily English and Chinese briefings. Directly comparable to this project, so worth reading for ideas. |
| [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 5,246 | Screen recorder that hands agents the transcript, key moments and screenshots. A practical way to file bug reports to a coding agent. |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Python | n/a (+1,267) | Skill that supplies UI/UX design guidance to agents. Momentum shows demand for better-looking generated interfaces. |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | Rust | 37,308 | 1.2 MB 3D B-rep modeling engine for agents with CLI and MCP server. Pitched as an alternative to headless Blender. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Python | 18,660 | 41 FFmpeg tools with a machine-readable contract and MCP server. Gives coding agents local video editing with no API keys. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | Python | 7,624 | Infrastructure for continually self-improving agents. The description is thin, so read the code before adopting. |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | Assembly | 9,469 | Claims to run Qwen4-35B-A3B bare-metal on one RTX 3090 at 150 tok/s. Unverified; treat as a curiosity. |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | Python | 8,585 | One-command installer that picks and tunes an uncensored model in Ollama. A convenience wrapper, not new model work. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx) | Python | 1,225 | Local document retrieval with no LLM indexing step. Worth testing against your current pipeline. |
| [crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) | Python | 365 | Markdown wiki for documents and agent memory, where a small classifier handles filing. Claims 63% fewer filing tokens than LLM-driven decisions. |
| [mirabase/mirabase](https://github.com/mirabase/mirabase) | TypeScript | 1,374 | Compiles files, knowledge and memory into one cited, token-budgeted context pack per task. Shared across MCP clients. |
| [Zleap-AI/SAG-Wiki](https://github.com/Zleap-AI/SAG-Wiki) | Rust | 2,253 | Lightweight knowledge base for people and agents. Emphasizes fast indexing and retrieval precision. |
| [RustXNG/RustXNG](https://github.com/RustXNG/RustXNG) | Rust | 1,678 | Self-hosted metasearch and grounding engine based on SearXNG. An option for agent web search without a paid API. |

## 3. Trend Signal Analysis

The strongest daily signal is **agent control planes**. [Orca](https://github.com/stablyai/orca) (+3,007) and [t3code](https://github.com/pingdotgg/t3code) (+1,050) manage existing coding agents rather than introducing new ones, especially from phones and remote machines.

**Computer use** is the second cluster. [NOCA](https://github.com/NVIDIA/NOCA) leads on Trending, while Topic Search shows phone and desktop operators such as [Pinky](https://github.com/DIYgod/pinky) and [opensky](https://github.com/saadkamal/opensky). Safety language ("asks before it acts", "isolated target machines") is becoming a selling point, matched by interest in [sandbox-runtime](https://github.com/anthropics/sandbox-runtime) and [monty](https://github.com/pydantic/monty).

**Skills** are now a distribution format: [google/skills](https://github.com/google/skills), [anthropics/skills](https://github.com/anthropics/skills) and [demolab](https://github.com/google-gemini/demolab) all trend today.

A notable direction is **creative output as code**: [sculta](https://github.com/wrong-nebula/sculta), [SolidCraft](https://github.com/tangency-labs/solidcraft), [earshot](https://github.com/Leonxlnx/earshot) and [explainer-video](https://github.com/doorlessai/explainer-video) have agents write geometry, sound or animation instead of calling generative media models. I can't tell from one day of data whether this is new. Rust is common among these tools.

**Industry links** are inferred from repo descriptions only. Several position themselves against OpenAI Skydive, and others build around DeepSeek Harness. Cost pressure also shows in quota pooling ([magpie](https://github.com/yetone/magpie)) and token reduction ([TokenEconomizer](https://github.com/microsoft/TokenEconomizer)).

## 4. Community Hot Spots

- **Agent containment:** try [sandbox-runtime](https://github.com/anthropics/sandbox-runtime) or [monty](https://github.com/pydantic/monty) before giving agents more autonomy.
- **Hybrid code review:** [open-code-review](https://github.com/alibaba/open-code-review)'s split between deterministic rules and LLM judgment is a pattern worth copying.
- **LLM-light retrieval:** [pdfctx](https://github.com/StanislavV01/pdfctx) and [llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) move indexing or filing work off the LLM.
- **Coding-agent cost:** compare [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) against your baseline spend and task success rate.
- **WebMCP:** [awesome-webmcp-sites](https://github.com/LF3551/awesome-webmcp-sites) lists live sites exposing tools to agents, a useful way to see how the approach works in practice.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*