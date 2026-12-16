# AI Open Source Trends 2026-12-17

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-16 17:45 UTC

---

# AI Open Source Trends Report, 2026-12-17

**Data caveat:** Trending entries report ⭐0 total stars, which means the total is missing, not zero. I list those as "n/a" and give only today's gain. Many topic-search star counts look implausible for new repos with generic descriptions. Examples are 99,004 for a "free models" plugin and 65,112 for a TV debloater. They could be inflated or farmed, so I treat them as weak signals and don't rank on them.

## 1. Finds

- **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** is an "experience-driven, black-box" cost controller for coding agents. Teams running Claude Code or Codex at scale who want lower token spend without modifying the agent should look at it. The README claims aren't in the data, so check the savings yourself.
- **[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)** is an open-source video editor where you write HTML and render MP4, driven by Claude Code, Codex or a free Studio app. Developers who want programmatic, agent-editable video would use it. It had the day's second-biggest trending gain (+2126), and it comes from an established vendor, so it is less likely to be an empty shell.
- **[yetone/magpie](https://github.com/yetone/magpie)** pools several paid plans (Claude, ChatGPT, Copilot, GLM, Kimi) behind one endpoint and fails over to the next when one runs out. Heavy multi-agent users hitting rate limits would want it. Check each provider's terms before sharing plans this way.
- **[StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx)** is a local MCP server for document retrieval (PDF, Word, PowerPoint, HTML) with no LLM at indexing time and about 50 ms search. It suits agent builders who want cheap, offline retrieval. The 97% FinanceBench figure is self-reported.
- **[crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2)** keeps documents and agent memory as editable linked Markdown notes. A small classifier decides where each note is filed and the LLM only writes, which the authors say uses 63% fewer tokens. It is a practical pattern for anyone building agent memory, and it ships as an MCP server, Python library and CLI.
- **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** is an autonomous red-team hacking agent and the day's top trending repo (+2615). Security teams doing authorized testing may find it useful. It is dual-use, and the data gives no sign of its maturity.

**Looks like hype or low-substance:** [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) promises unlimited free frontier models with no login. That is implausible, and a plugin that proxies your traffic deserves suspicion. The same goes for [xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform), a payment API that is not AI-related, and [studio-live-window-capture](https://github.com/tbee6061-ctrl/studio-live-window-capture).

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Python | 9,334 | Black-box cost control for coding agents, learned from past runs. Token spend is a real pain point for agent users. |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 49,482 | Pools multiple AI subscriptions and switches when one is exhausted. It works with Claude Code, Codex and Claude Desktop. |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | TypeScript | n/a (+2126) | Open-source AI video editor: write HTML, render MP4, use Claude Code or Codex. It is the strongest trending gain among tools. |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | Rust | 7,672 | Profiles a slow command, tries changes in a private copy and reports the proven time saved. It ships as a CLI, MCP server and plugin. |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | TypeScript | 9,072 | A library of behaviors for agents to build and drive user interfaces. It is notable for coming from Vercel Labs. |
| [Zaneris/passenger](https://github.com/Zaneris/passenger) | C# | n/a (+521) | An Avalonia-based C#/.NET IDE with its own debugger, profiler and an MCP server for coding agents. It is AI-adjacent, and its agent angle is a differentiator. |
| [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend) | Python | n/a (+6) | A community hardware plugin that runs vLLM on Huawei Ascend. The momentum is small but it matters for non-NVIDIA inference. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | n/a (+2615) | An autonomous red-team hacking agent. It has the day's biggest gain and is dual-use. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 7,620 | A personal agent from n8n that runs on your machine with a model you choose. It handles invoices and trial cancellations on real websites and asks before acting. |
| [wangzan101/Mika](https://github.com/wangzan101/Mika) | Kotlin | 11,520 | An on-device Android agent that operates apps and the web. It is part of a wave of phone-control agents. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,487 | Lets any MCP agent drive an iPhone or Android phone with the user in the loop. It comes from a well-known maintainer. |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | Go | 43,747 | A self-hosted, model-agnostic autonomous pentesting system, described as a community continuation. Provenance is unclear and the star count is suspicious. |
| [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | Python | 7,610 | Infrastructure for continually self-improving agents. The claim is ambitious and details are thin. |
| [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) | Swift | 6,211 | Controls a real iPhone through a $7 ESP32 using AirPlay for vision and USB HID for input. It needs no jailbreak and works with any OpenAI-compatible vision model. |
| [Louis-CFM/coucou](https://github.com/Louis-CFM/coucou) | Swift | 7,694 | A Mac notch and iPhone companion that monitors coding agents and lets you approve actions. It targets multi-agent supervision. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | n/a (+1313) | A personal `.agents` skills collection from a well-known TypeScript educator. It is a popular example of a shared skill library. |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | HTML | n/a (+899) | A guide to moving from vibe coding to agentic engineering. It is documentation, not code. |
| [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 3,992 | A screen recorder that gives coding agents the transcript, key moments and screenshots. It targets bug-report and demo workflows. |
| [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | Python | 19,589 | Breaks videos down shot by shot into an open VIDEO.md format and tells you how to remake them. |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | Rust | 17,062 | A skill that rewrites an app in Rust piece by piece, checked against the original at each step. It covers 12 source languages. |
| [Vincentwei1021/anything2explainer](https://github.com/Vincentwei1021/anything2explainer) | TypeScript | 4,130 | A skill that turns a topic into a narrated explainer video using Remotion. The output includes TTS and subtitles. |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) is listed above | | | |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | Assembly | 8,698 | Claims bare-metal UEFI inference of a Qwen model on one RTX 3090 in x86-64 NASM and SASS, at 150 tok/s. It is a stunt-like project and the claims are unverified. |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | Python | 7,126 | Checks your device, picks a ranked uncensored model and installs it through Ollama. It is a convenience wrapper. |
| [dotcoreai/dotcore](https://github.com/dotcoreai/dotcore) | Rust | 34 | Local AI "without the setup". It is tiny and early. |
| [jamwithai/production-agentic-rag-course](https://github.com/jamwithai/production-agentic-rag-course) | Python | n/a (+170) | A course repo on production agentic RAG. It has no description in the data. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx) | Python | 630 | Local MCP document retrieval with no LLM at indexing and about 50 ms search. It reports 97% on FinanceBench, matching PageIndex. |
| [crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) | Python | 358 | A classifier-routed Markdown wiki for documents and agent memory. It reports 63% fewer filing tokens. |
| [Zleap-AI/SAG-Wiki](https://github.com/Zleap-AI/SAG-Wiki) | Rust | 2,162 | A lightweight knowledge base for people and agents with fast indexing. |
| [Jatin-Roopchandani/LORE](https://github.com/Jatin-Roopchandani/LORE) | Python | 327 | Turns e-books into a knowledge graph and answers with per-sentence citations, without spoilers past your chapter. It uses GraphRAG and MCP. |
| [Dongbumlee/ontosmith](https://github.com/Dongbumlee/ontosmith) | Python | 322 | Builds governed knowledge graphs where each fact is gated and traceable to its evidence. |
| [gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) | Rust | 1,044 | A stateless Rust CLI that turns text, PDF, Office files and media into a schema-grounded ontology with provenance. |
| [mirabase/mirabase](https://github.com/mirabase/mirabase) | TypeScript | 355 | A shared file, knowledge and memory store for people and agents. |
| [yzsind/wodenbase](https://github.com/yzsind/wodenbase) | Rust | 429 | A MySQL-compatible HTAP database with native AI retrieval. |

## 3. Trend Signal Analysis

**Skills and MCP wrappers around coding agents are the dominant theme.** Much of the data is Claude Code, Codex or Cursor extended with a skill, plugin or MCP server. Examples are ffmpeg-skill, blender-skills, rust-anything, oil-ui and clipy. Video and motion graphics are the most crowded niche (hyperframes, openfilm, raea, video-talkcraft, explainer-video), and the trending list shows real demand there.

**Agent supervision and cost control are the newer directions.** TokenEconomizer, magpie and coucou address the problems of running agents at scale: spend, rate limits and approvals. Phone and computer-use agents (Mika, pinky, the ESP32 iPhone agent, nanoMuse) are another cluster. Several use MCP as the bridge to physical devices.

**Retrieval is moving to local, LLM-free indexing.** pdfctx and llm-wiki-v2 both try to cut LLM calls during ingestion by using classifiers and plain Markdown notes.

**Open projects are targeting walled-garden agent products.** Several descriptions position themselves as alternatives to named commercial offerings. Some also reference harnesses and models I can't verify, such as "DeepSeek Harness" and "Qwen4", so I wouldn't treat those names as established.

**Caution:** the topic-search totals look inflated. Many 10k+ star repos have generic descriptions and no recognizable maintainer. Check commit history before adopting one.

## 4. Community Hot Spots

- **Agent cost and quota management:** [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) and [magpie](https://github.com/yetone/magpie) address the practical bottleneck of heavy agent use.
- **Agent-driven video pipelines:** [hyperframes](https://github.com/heygen-com/hyperframes) and [openfilm](https://github.com/openfilm/openfilm) show HTML or code as the render target for agent-made video.
- **Local MCP retrieval and memory:** [pdfctx](https://github.com/StanislavV01/pdfctx) and [llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) are worth benchmarking against your current RAG stack.
- **Phone and computer-use agents:** [pinky](https://github.com/DIYgod/pinky) and [nod](https://github.com/n8n-io/nod) are credible because of their maintainers.
- **Agent-assisted security tooling:** [Decepticon](https://github.com/BitterSecurity/Decepticon) is drawing heavy attention, so review its safeguards and licensing before use.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*