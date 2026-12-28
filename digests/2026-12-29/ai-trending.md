# AI Open Source Trends 2026-12-29

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-28 17:28 UTC

---

# AI Open Source Trends Report: 2026-12-29

*Based on repository descriptions and star data only; no code was run or reviewed. Performance figures are the authors' claims. Trending-list totals came through as 0, so they are shown as "n/a".*

## 1. Finds

- **[StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx)**: a local MCP server that retrieves from PDF, Word, PowerPoint and HTML without calling an LLM at indexing time, claiming about 50 ms search and 97% on FinanceBench, level with PageIndex. It suits anyone whose document-agent indexing is too slow or costly; check the benchmark on your own files.
- **[mirabase/mirabase](https://github.com/mirabase/mirabase)**: a shared memory and context store that takes versioned files and returns one cited, token-budgeted context pack per task. It suits developers switching between Claude Code, Codex and Cursor who want one memory across them.
- **[Aero-by-AI/live-weights](https://github.com/Aero-by-AI/live-weights)**: edits and inspects the weights of a running local GGUF model without retraining or reloading. It is a small project (186 stars), aimed at people doing interpretability work or debugging local models.
- **[goodnight000/api-anything](https://github.com/goodnight000/api-anything)**: turns a website into a callable API by learning from the site's own frontend, and claims to repair itself when the site changes. It suits agent builders facing sites with no public API, but test the self-healing claim and check each site's terms.
- **[neuronto/agentic-resource-discovery](https://github.com/neuronto/agentic-resource-discovery)**: searches across public agent-resource registries and indexes tools from each MCP server's own `tools/list`. It suits teams that need to find tools programmatically, though at 52 stars it is very early.
- **[lusor-ai/lusor](https://github.com/lusor-ai/lusor)** (+922 today): deploys real iPhones and Android devices in the cloud for agents to operate. It suits teams running mobile testing or app automation that emulators can't cover.

**Treat with caution:** [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) promises free, unlimited frontier models and describes reusing other clients' login sessions. That is a credential and terms-of-service risk, whatever its 102,641 stars suggest. [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) makes extraordinary bare-metal "self-evolving AI OS" claims that need independent reproduction.

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 53,068 | Pools several paid AI plans and exposes them to any coding agent, failing over when one runs out. Check that your providers' terms allow this. |
| [NVIDIA/warp](https://github.com/NVIDIA/warp) | Python | n/a (+680) | Python framework for GPU-accelerated simulation, robotics and ML. It is established, but still drawing steady interest today. |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | TypeScript | 9,318 | A library of behaviors that lets agents build and drive user interfaces. Worth watching for agent-operated UI, although the description is thin on specifics. |
| [Nimbleway/webrouter](https://github.com/Nimbleway/webrouter) | Python | 386 | Proposes an open standard for connecting agents to the web. It is early, and its value depends on adoption. |
| [neuronto/agentic-resource-discovery](https://github.com/neuronto/agentic-resource-discovery) | Python | 52 | Federated search over agent registries with hybrid lexical and semantic retrieval. It also ships a benchmark, ARD-Bench. |
| [borer-lol/borer](https://github.com/borer-lol/borer) | Rust | 62 | Binary analysis and reverse engineering tool with desktop, CLI and MCP interfaces. It gives agents direct access to binary inspection. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | Python | n/a (+2,228) | One CLI for agents to read and search Twitter, Reddit, YouTube, Bilibili and more with no API fees. It leads today's gains; consider account and terms risk before connecting real logins. |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | n/a (+1,547) | Autonomous hacking agent for red teams. Use it only on systems you are authorized to test. |
| [lusor-ai/lusor](https://github.com/lusor-ai/lusor) | TypeScript | n/a (+922) | Cloud-hosted real phones for agents. It reflects today's strong interest in mobile control. |
| [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat) | Rust | n/a (+873) | Open-source WeChat client with desktop, CLI and API access for agents. An unofficial client may put the account at risk. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 8,120 | n8n's personal agent with its own computer, handling invoices and cancellations on real websites. It asks before acting and lets you choose the model. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,690 | Lets any MCP agent use an iPhone or Android phone with a human in the loop. It is a self-run route to phone automation. |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | Go | 56,103 | Self-hosted, model-agnostic penetration testing system with evidence-backed findings. It is a community continuation of an earlier project, for authorized testing only. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | Python | n/a (+1,851) | A self-built AI news radar that filters for signal. Its gain is one of the largest on today's list. |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Python | n/a (+1,490) | Agent skills that turn a request into 2D game characters, animations, maps and browser games. Useful for quick prototyping. |
| [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) | Python | n/a (+911) | Twelve Claude Code and Codex skills for writing and planning LinkedIn content. It shows skills spreading into non-coding work. |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | Rust | 41,076 | A 1.2 MB 3D B-rep modeling engine for agents, with CLI and MCP server. It is pitched as an alternative to headless Blender. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Rust | 19,016 | Local video editing from a plain-language change request, using FFmpeg and checking the output. It needs no cloud service or API keys. |
| [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 6,331 | Screen recorder that hands coding agents a transcript, key moments and screenshots. Handy for showing a bug instead of typing it out. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | Assembly | 9,795 | Bare-metal UEFI inference claiming 150 tok/s for a 35B model on one RTX 3090. Unverified, so treat it as a curiosity for now. |
| [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | Python | 7,626 | Infrastructure for continually self-improving agents. The description doesn't say what is trained or how. |
| [Aero-by-AI/live-weights](https://github.com/Aero-by-AI/live-weights) | Python | 186 | Live weight editor and debugger for local models. It offers a hands-on way into interpretability. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | Python | n/a (+1,076) | Converts PDFs and Office files into LLM-ready Markdown or JSON. It is well known, and still a sensible baseline for parsing. |
| [mirabase/mirabase](https://github.com/mirabase/mirabase) | TypeScript | 1,933 | Cross-agent memory and context with citations and token budgets. It addresses context lost between tools. |
| [gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) | Rust | 1,951 | Turns text, documents, images, audio and video into a schema-grounded ontology with provenance. It runs statelessly through CLI, HTTP or gRPC. |
| [RustXNG/RustXNG](https://github.com/RustXNG/RustXNG) | Rust | 1,761 | Self-hosted metasearch and grounding engine based on SearXNG. It gives agents a JSON search API you control. |
| [StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx) | Python | 1,219 | Local document retrieval with no LLM at indexing. Its benchmark claim is worth reproducing. |
| [clipy-recorder/video-to-markdown](https://github.com/clipy-recorder/video-to-markdown) | Shell | 1,110 | Converts YouTube, Loom or MP4 video into timestamped Markdown with screenshots. It makes video usable as agent context. |

## 3. Trend Signal Analysis

The biggest gains on today's trending list go to tools that **widen what agents can reach**. Agent-Reach (+2,228) covers web and social platforms, lusor (+922) covers physical phones, and agent-wechat (+873) covers messaging. Horizon (+1,851) shows matching demand for filtering what comes back.

Topic search shows three further clusters:

- **Device control:** pinky, [esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) and [Mika](https://github.com/wangzan101/Mika) all operate phones. The ESP32 approach, using AirPlay for vision and USB HID for input, is a notably cheap design.
- **Creative work through code:** sculta, [solidcraft](https://github.com/tangency-labs/solidcraft) and [blender-skills](https://github.com/EL4CTEO/blender-skills) give coding agents 3D and CAD abilities.
- **Skills as packaging:** capabilities for games, UI design, LinkedIn and Roblox ship as agent skills instead of standalone apps.

Rust appears often in agent-facing tools, especially where small local binaries matter. A single snapshot cannot show whether any of these directions is new.

On industry links, [freefall](https://github.com/walidboulanouar/freefall) and [opensky](https://github.com/saadkamal/opensky) both position themselves as alternatives to OpenAI Skydive, suggesting that product is prompting open-source responses. Other descriptions name Qwen4, Kimi K3.1 Pro and DeepSeek V4.1 Flash, but the data does not show release timing.

Several topic-search star counts look unusually high for niche projects, so weigh them lightly.

## 4. Community Hot Spots

- **LLM-free indexing:** try [pdfctx](https://github.com/StanislavV01/pdfctx) against your current retrieval pipeline and compare cost, latency and accuracy.
- **Portable agent memory:** [mirabase](https://github.com/mirabase/mirabase) is worth a trial if you move between coding agents.
- **Tool discovery:** [agentic-resource-discovery](https://github.com/neuronto/agentic-resource-discovery) and [awesome-webmcp-sites](https://github.com/LF3551/awesome-webmcp-sites) point to how agents might find tools at runtime.
- **Phone automation:** compare [lusor](https://github.com/lusor-ai/lusor) (cloud devices) with [pinky](https://github.com/DIYgod/pinky) (your own phone).
- **Agent access risk:** before adopting [Agent-Reach](https://github.com/Panniantong/Agent-Reach) or similar tools, check what credentials they use and what each platform permits.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*