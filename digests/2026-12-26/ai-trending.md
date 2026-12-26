# AI Open Source Trends 2026-12-26

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-26 13:56 UTC

---

# AI Open Source Trends Report: 2026-12-26

**Reading the numbers:** trending-list entries show a total of `0`, which looks like a data gap, so their totals appear as "—". Performance claims below come from the projects' own descriptions and have not been tested. Several unfamiliar repos also have very large star counts that this data can't validate.

## 1. Finds

- **[kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)** turns a website's behaviour into a typed API client, working with Claude Code, Codex, Cursor and OpenCode (+1377 today). It suits developers integrating services that have no public API, though you should check the site's terms first.
- **[alibaba/open-code-review](https://github.com/alibaba/open-code-review)** combines deterministic pipelines with an LLM agent to post line-level review comments, with rules for null-pointer, thread-safety, XSS and SQL injection issues. It suits teams that want AI review in CI with more predictable coverage than a prompt-only bot, on OpenAI- or Anthropic-compatible models.
- **[StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx)** is a local MCP server that searches PDF, Word, PowerPoint and HTML files without calling an LLM at indexing time. It is worth benchmarking if indexing cost limits your retrieval setup, since it claims 97% on FinanceBench and ~50 ms search.
- **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** lets a coding agent turn a plain request (captions, vertical crop, pause removal, loudness) into a local FFmpeg edit and then check the output file. It suits anyone scripting video post-production who wants no cloud service or API keys.
- **[DIYgod/pinky](https://github.com/DIYgod/pinky)** lets any MCP agent operate an iPhone or Android phone with a human in the loop. It is aimed at mobile testing and at automating app-only workflows.

**Treat with caution**
- [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) promises free, unlimited frontier models and reuses login sessions from other clients. That creates account and credential risk, whatever its 102,058 stars suggest.
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) claims a self-evolving AI OS in assembly. Treat it as hype until someone reproduces it.
- [commithillproxy/arturia-augmented-voices](https://github.com/commithillproxy/arturia-augmented-voices) and [tbee6061-ctrl/studio-live-window-capture](https://github.com/tbee6061-ctrl/studio-live-window-capture) read like search-bait around commercial software. Don't run their binaries or scripts without inspecting them.

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [future-agi/future-agi](https://github.com/future-agi/future-agi) | Python | — (+1180) | Self-hostable platform for tracing, evals, simulations, a gateway and guardrails. It is Apache 2.0 and among the stronger movers today. |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | Go | — (+437) | Hybrid code review tool pairing fixed pipelines with an LLM agent. Its description says it is proven at Alibaba's scale. |
| [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action) | TypeScript | — (+251) | Anthropic's action for running Claude Code, presumably in GitHub workflows (the listing has no description). It is already well known and included for its momentum. |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 52,499 | Pools several AI subscriptions and fails over between them across agents. Check each provider's terms before pooling plans. |
| [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) | TypeScript | 6,367 | MCP accelerator plugin for Google Antigravity. It claims 34% fewer LLM turns and 31% lower token quota use. |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | Rust | 8,309 | Finds slow code, tests a fix in a private copy and reports time saved and memory cost. It ships as a CLI, MCP server and agent plugin. |
| [neuronto/agentic-resource-discovery](https://github.com/neuronto/agentic-resource-discovery) | Python | 52 | Federated search across public ARD registries, with tool lists read from each MCP server. It is very early, but relevant if you need tool discovery. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Python | — (+1377) | Generates typed API clients from websites for use with coding agents. It is the most-starred AI project on today's trending list. |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | Python | 28,333 | Open-source plugin for designing and reviewing software with agents. The description is thin, so read the workflow before adopting it. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 8,063 | Personal agent with its own computer that handles web chores and asks before acting. It runs on your machine with your choice of model. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,654 | Phone control for MCP agents from desktop or on-device. Human-in-the-loop operation is part of the design. |
| [wangzan101/Mika](https://github.com/wangzan101/Mika) | Kotlin | 12,172 | On-device Android agent that operates apps and the web. It is one of several phone-control projects in today's data. |
| [saadkamal/opensky](https://github.com/saadkamal/opensky) | JavaScript | 8,696 | Voice or text desktop control for macOS, Windows and Linux. It can run offline with Ollama and Whisper. |
| [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | Python | 7,619 | Infrastructure for agents that keep improving themselves. The listing gives no detail on the mechanism. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | Python | — (+1295) | Self-run news radar that writes daily briefings in English and Chinese. It suits people who want to choose their own information feed. |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Python | — (+1280) | Agent skill supplying UI/UX design guidance across platforms. Its momentum shows demand for better agent-generated interfaces. |
| [thesysdev/openui](https://github.com/thesysdev/openui) | TypeScript | — (+910) | Proposed open standard for generative UI. It is worth a look if your app renders model output as interface. |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Python | — (+519) | Agent skills that produce 2D characters, animations, maps and browser-playable games. It is useful for game prototyping. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Rust | 18,791 | Local, FFmpeg-based video editing for coding agents. It checks its own output file. |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | Rust | 39,096 | Small B-rep 3D modeling engine with a CLI and MCP server. It is pitched as an independent alternative to headless Blender. |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | Go | 53,352 | Self-hosted autonomous penetration testing with evidence-backed findings. Use it only on systems you are authorized to test, and note the AGPL-3.0 license. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | Python | — (+51) | Converts PDFs and Office files into LLM-ready Markdown or JSON. It is an established choice for document ingestion. |
| [StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx) | Python | 1,224 | Document retrieval with no LLM at indexing time. It claims the same FinanceBench accuracy as PageIndex. |
| [mirabase/mirabase](https://github.com/mirabase/mirabase) | TypeScript | 1,701 | Versioned files, search and memory compiled into a cited, token-budgeted context pack per task. One space can be shared across Claude Code, Codex, Cursor and MCP clients. |
| [gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) | Rust | 1,910 | Turns text, documents and media into a schema-grounded ontology with provenance. It offers CLI, HTTP and gRPC interfaces. |
| [clipy-recorder/video-to-markdown](https://github.com/clipy-recorder/video-to-markdown) | Shell | 1,021 | Turns video into Markdown with timestamped transcript and screenshots. It gives text-based agents a way to use recordings. |
| [ant-intl/Code2Skill](https://github.com/ant-intl/Code2Skill) | Python | 431 | Synthesizes procedural agent skills from GitHub repositories. It reports 1,006,822 skills from 19,769 repos. |

## 3. Trend Signal Analysis

**Agent skills are the clearest draw.** Today's trending list includes skills or skill collections for UI design, game art, LinkedIn writing and Gemini demos, and topic search shows many more for video, Blender and Roblox. The interesting shift is from prompt packs toward skills that **drive real tools and verify results**: ffmpeg-skill checks its output, and fast-anything measures the speedup it claims.

**Agents are reaching for interfaces that lack APIs.** Reverse-api-engineer and [api-anything](https://github.com/goodnight000/api-anything) wrap websites. Pinky and [esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) drive phones. Two desktop projects, [freefall](https://github.com/walidboulanouar/freefall) and opensky, position themselves as alternatives to "OpenAI Skydive".

**Rust is prominent** in agent-facing engines, including 3D and CAD ([sculta](https://github.com/wrong-nebula/sculta), [solidcraft](https://github.com/tangency-labs/solidcraft)), documents and search. This data can't show whether any of these directions is appearing for the first time.

**Model and harness links:** descriptions mention DeepSeek Harness, DeepSeek V4.1 Flash, Kimi K3.1 and Qwen4. These suggest builders are adapting quickly to new releases, but the data doesn't establish release timing. Training and fine-tuning projects are largely absent, so that category is omitted.

## 4. Community Hot Spots

- **[reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer):** try it on an internal or permitted site and judge how maintainable the generated client is.
- **[open-code-review](https://github.com/alibaba/open-code-review):** compare its comments with your current reviewer on recent pull requests, measuring false positives.
- **[pdfctx](https://github.com/StanislavV01/pdfctx):** test retrieval without LLM indexing on your own documents before trusting the benchmark.
- **Verifiable skills:** [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) and [fast-anything](https://github.com/EL4CTEO/fast-anything) offer a useful design pattern, in which the skill checks its own result.
- **Supply-chain hygiene:** review any third-party skill or MCP server before installing it, since it may run with your agent's permissions.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*