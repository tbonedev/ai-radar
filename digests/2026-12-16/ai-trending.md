# AI Open Source Trends 2026-12-16

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-16 02:46 UTC

---

# AI Open Source Trends Report, 2026-12-16

**Data caveat:** Trending repos show total stars as 0, which is a missing value, so I list them as "n/a". Several topic-search repos report implausible totals for their age or obscurity. Examples are a free-model plugin at 98,740, an Android TV debloater at 65,013, and a 10-day-old-looking `dsh-Go` at 57,035. Treat those totals as unreliable, possibly inflated or botted, and don't use them to rank anything. Today's trending gains are the better signal.

## 1. Finds

- **[mksglu/context-mode](https://github.com/mksglu/context-mode)**: A local plugin that runs tool output in a sandbox and indexes it in SQLite FTS5. The agent searches it instead of receiving raw output in its context window. It claims 99% fewer bytes in context, with no telemetry. It suits anyone whose Claude Code, Codex, Gemini CLI or Copilot CLI sessions fill up on logs and command output. The 99% figure is the author's own claim, so benchmark it on your workload.
- **[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)**: An open-source video editor from HeyGen where you write HTML and render MP4. Coding agents (Claude Code, Codex) can drive it, or you can use the free Studio app. It suits developers who want programmatic, agent-generated video. It is the top gainer today (+3,193).
- **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)**: An autonomous hacking agent aimed at red-team work. Security teams can use it for authorized testing. It is dual-use, so check the license and scope controls before running it anywhere. The data gives little detail on how it works.
- **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)**: A black-box, experience-driven approach to cutting coding-agent token costs. Teams with large agent bills will find it relevant. It comes from Microsoft, but I can't verify its maturity from this data.
- **[StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx)**: Document retrieval for agents over PDF, Word, PowerPoint and HTML. It claims 97% on FinanceBench, matching PageIndex, with no LLM needed at indexing time. It runs as a local MCP server with roughly 50 ms search. Anyone building document Q&A without paying for LLM indexing should try it.
- **[yetone/magpie](https://github.com/yetone/magpie)**: Pools several paid coding plans (Claude, ChatGPT, Copilot, GLM, Kimi) and falls over to the next when one runs out of quota. It works with Claude Code, Codex and Claude Desktop. It is useful if you juggle subscriptions. Check each provider's terms of service first.

**Looks like hype or an empty shell:** `Ebony-Vinyl/dsh-our-free-model` (unlimited free frontier models, with a suspicious star count) and `ccch1mneyyy/dsh-Go`. Be cautious with both. Don't install a plugin that promises free, unlimited, no-key access to frontier models without reading its source. `alesha-pro/llm.asm` (a bare-metal OS running "Qwen4-35B" in assembly) also has extraordinary claims that need verification.

## 2. Top Projects by Category

### 🔧 AI Infrastructure
| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | JavaScript | n/a (+968) | Keeps tool output out of an agent's context via a sandbox and SQLite FTS5 search. Works across 11 agents, with zero telemetry. |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | TypeScript | n/a (+3,193) | HTML-to-MP4 video editor that coding agents can drive. It had the biggest one-day gain in the list. |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Python | 9,295 | Black-box cost control for coding agents based on accumulated experience. It targets the growing token-bill problem. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Python | 17,019 | 41 FFmpeg tools with a machine-readable contract and an MCP server. It covers cuts, captions, reframing and loudness, entirely locally. |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | Rust | 7,643 | Profiles a slow command, tries changes in a private copy and proves the time saved. It ships as a CLI, MCP server and agent plugin. |
| [imjustprism/borer](https://github.com/imjustprism/borer) | Rust | 54 | Rust reverse-engineering tool with a desktop app, CLI and MCP server. It is tiny but a clear example of the "MCP-ify every tool" pattern. |
| [openai/plugins](https://github.com/openai/plugins) | JavaScript | n/a (+106) | OpenAI's plugins repo. Few details are given, so check it directly. |

### 🤖 AI Agents / Workflows
| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | n/a (+672) | Nous Research's agent pitched as one that grows with you. It is already known, so the news is continued momentum. |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | n/a (+588) | An agentic skills framework and development methodology. It holds steady attention among Claude Code users. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | n/a (+953) | A personal `.agents` skills directory shared by Matt Pocock. It shows how much people want curated skill sets. |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | n/a (+1,685) | Autonomous red-team hacking agent. It is a notable security-agent entry and dual-use. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 7,590 | n8n's personal agent that runs on your machine with your chosen model. It handles invoices and trial cancellations and asks before it acts. |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 49,173 | Pools multiple coding-plan subscriptions and falls over when one is exhausted. Stars are unverified. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,472 | Lets any MCP agent operate an iPhone or Android phone, with a human in the loop. It comes from a well-known developer. |
| [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) | Swift | 6,197 | Uses a $7 ESP32 for AirPlay screen capture and USB HID input, so any vision model can operate a real iPhone. It needs no Mac and no jailbreak. |

### 📦 AI Applications
| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) | Python | n/a (+76) | A foundation model for financial-market data. It is a rare non-agent model entry in today's list. |
| [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | Python | 19,410 | Breaks videos down shot by shot, classifying each as filmed, AI-generated or coded, with remake guidance. Output uses the VIDEO.md format. |
| [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 3,977 | Screen recorder that hands agents the transcript, key moments and screenshots. |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | TypeScript | 9,059 | A library of behaviors that agents use to build and drive user interfaces. It comes from Vercel Labs. |
| [wuyoscar/AISafetyHot](https://github.com/wuyoscar/AISafetyHot) | TeX | 2,035 | Daily AI-safety news, papers and incidents, with RSS and an MCP endpoint. |
| [wangzan101/Mika](https://github.com/wangzan101/Mika) | Kotlin | 11,456 | On-device Android agent that operates apps and the web. |

### 🧠 LLMs / Training
| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) | Python | n/a (+76) | Foundation model for financial-market "language". It is the only model-centric trending repo today. |
| [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | Python | 7,607 | Infrastructure for continually self-improving agents. The claim is ambitious, so check the details. |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | Python | 7,019 | One command that picks and tunes a ranked uncensored model in Ollama. It is a convenience wrapper. |
| [modelscope/ms-cookbook](https://github.com/modelscope/ms-cookbook) | HTML | 560 | ModelScope cookbook covering model selection, inference, fine-tuning, evaluation, RAG and agents. |

### 🔍 RAG / Knowledge
| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx) | Python | 484 | Local MCP document retrieval claiming 97% on FinanceBench with no LLM at indexing. About 50 ms per search. |
| [crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) | Python | 357 | A Markdown wiki for documents and agent memory. A small classifier files items, and it claims 63% fewer LLM tokens. |
| [Zleap-AI/SAG-Wiki](https://github.com/Zleap-AI/SAG-Wiki) | Rust | 2,149 | Lightweight knowledge base for people and agents with fast indexing. |
| [Jatin-Roopchandani/LORE](https://github.com/Jatin-Roopchandani/LORE) | Python | 327 | GraphRAG over your e-books. Answers are cited per sentence and avoid spoilers past your current chapter. |
| [gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) | Rust | 871 | Stateless Rust CLI that turns mixed documents into a schema-grounded ontology with provenance. |
| [Dongbumlee/ontosmith](https://github.com/Dongbumlee/ontosmith) | Python | 321 | Builds governed knowledge graphs where every fact is traceable to its evidence. |
| [yzsind/wodenbase](https://github.com/yzsind/wodenbase) | Rust | 418 | MySQL-compatible HTAP database with native AI retrieval. |

## 3. Trend Signal Analysis

The strongest signal is the agent harness layer rather than models. Almost every high-gaining repo is tooling around coding agents: [context-mode](https://github.com/mksglu/context-mode), [superpowers](https://github.com/obra/superpowers), [mattpocock/skills](https://github.com/mattpocock/skills), [hyperframes](https://github.com/heygen-com/hyperframes), [magpie](https://github.com/yetone/magpie) and [TokenEconomizer](https://github.com/microsoft/TokenEconomizer). Many descriptions list the same targets: Claude Code, Codex, Gemini CLI, Copilot CLI, Cursor and OpenCode. Cross-agent compatibility is now table stakes.

Two economics themes stand out. Context-window hygiene (context-mode) and token or quota cost control (TokenEconomizer, magpie, `agy-fast`) show that heavy agent use has made cost and context the main bottlenecks.

Two newer directions stand out. First, "skills for everything" has become a genre. Video (`ffmpeg-skill`, `video-talkcraft`, `anything2explainer`), Blender, UI design and game modding each get an agent skill, usually with an MCP server. Second, agents are moving to physical devices. `esp32-iphone-agent`, `pinky` and `Mika` give agents control of phones through hardware or accessibility APIs. Several repos also describe agents that ask before irreversible actions, a human-in-the-loop pattern.

Defensive and offensive security is emerging as a sub-theme, with Decepticon on offense and `bla` on defense against reverse-engineering agents.

Several mentions point to the current model landscape: DeepSeek, Kimi, GLM, Qwen and Antigravity appear as supported backends. Some listed model names, such as "Qwen4-35B" and "Kimi K3", are claims in repo descriptions that I can't verify. A cluster of repos with implausible star counts suggests star inflation or promotion campaigns.

## 4. Community Hot Spots

- **Agent context and token management** ([context-mode](https://github.com/mksglu/context-mode), [TokenEconomizer](https://github.com/microsoft/TokenEconomizer)): context and cost are now the main limits on long agent sessions, so measure these tools on your own workflow.
- **Agent-driven video** ([hyperframes](https://github.com/heygen-com/hyperframes), [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill), [rea-video](https://github.com/JuneYaooo/rea-video)): HTML or code as the video source format suits LLMs well. Watch it if you build content pipelines.
- **Local, MCP-served retrieval** ([pdfctx](https://github.com/StanislavV01/pdfctx), [llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2)): indexing without LLM calls is an appealing cost angle. The accuracy claims need independent testing.
- **Agents on real devices** ([pinky](https://github.com/DIYgod/pinky), [esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)): a cheap hardware route to phone automation, with real security and consent questions to consider.
- **Autonomous security agents** ([Decepticon](https://github.com/BitterSecurity/Decepticon)): useful for authorized red teams, and a reason for defenders to track the trend.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*