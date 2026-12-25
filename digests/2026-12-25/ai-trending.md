# AI Open Source Trends 2026-12-25

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-25 14:29 UTC

---

# AI Open Source Trends Report: 2026-12-25

*Based on repository blurbs and star data only. I haven't opened or run any of these projects, so performance and capability figures are the authors' own claims. "n/a" means the feed gave no usable total.*

## 1. Finds

- **[alibaba/open-code-review](https://github.com/alibaba/open-code-review)** is a Go code reviewer that runs deterministic pipelines and rule sets (NPE, thread safety, XSS, SQL injection) alongside an LLM agent to post line-level comments, using OpenAI- or Anthropic-compatible models. It suits teams that find pure-LLM review bots noisy or inconsistent, especially on large codebases.
- **[pydantic/monty](https://github.com/pydantic/monty)** is a Rust sandbox for running Python that an AI wrote. It's for anyone building code-executing agents who wants isolation without starting a container per call; check which Python features it supports first.
- **[kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)** turns a website into a typed API client, working through Claude Code, Codex, Cursor or OpenCode. It suits integration builders facing sites with no public API, though you should check each site's terms and expect clients to break when private endpoints change.
- **[StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx)** is a local MCP server that searches PDF, Word, PowerPoint and HTML files without using an LLM at indexing time. It claims PageIndex-level FinanceBench accuracy (97%) at about 50 ms per search, which makes it worth benchmarking if indexing cost is your RAG bottleneck.
- **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)** finds slow spots, tests a fix in a private copy of your code, and reports the time saved with the diff and memory cost. It's for developers who want coding agents to prove an optimization rather than assert it.

**Treat with caution**

- **[Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)** promises free, unlimited frontier models and describes reusing other clients' login sessions. I would not install it on a machine holding real credentials, despite its 101,768 stars.
- **[alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)** claims a bare-metal, "self-evolving" AI OS running a 35B model at 150 tok/s on one RTX 3090. Treat that as unproven until someone reproduces it.
- **Star totals** in the topic search look high for unfamiliar projects. Don't use them as evidence of adoption without checking commits, issues and contributors.

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | Go | n/a (+455) | Hybrid code reviewer combining fixed pipelines with an LLM agent. The vendor says it is proven at Alibaba's scale. |
| [pydantic/monty](https://github.com/pydantic/monty) | Rust | n/a (+281) | Secure sandbox for AI-written Python. It addresses a core safety problem in code-executing agents. |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | Python | n/a (+267) | Established gateway for 100+ LLM APIs with cost tracking and load balancing. The one thing worth noting is that its blurb now advertises a Rust core. |
| [mlflow/mlflow](https://github.com/mlflow/mlflow) | Python | n/a (+95) | Established platform for evaluating and monitoring models and agents. It is listed for completeness, not as a new find. |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 52,203 | Pools your paid AI plans and fails over between them inside any agent. Check that your providers' terms allow this before relying on it. |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | Rust | 8,272 | CLI, MCP server and plugin for measured performance fixes. Its emphasis on proof is a useful pattern for agent tooling. |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | TypeScript | 9,272 | Library of behaviors that lets agents build and drive user interfaces. Worth watching alongside OpenUI as generative UI takes shape. |
| [thesysdev/openui](https://github.com/thesysdev/openui) | TypeScript | n/a (+301) | Proposes an open standard for generative UI. It is relevant if your agent needs to return interfaces rather than text. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | Dart | 76,806 (+2386) | Runs DeepSeek Harness, Claude Code, Codex and other agents on your phone, or remote-controls your computer. It has the largest one-day gain on the trending list. |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | TypeScript | n/a (+1283) | Control Claude Code, Codex and other agents from any computer or phone. It points to strong demand for remote supervision of agents. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 8,032 | Personal agent with its own computer that handles invoices, call prep and trial cancellations, asking before it acts. It comes from an established automation vendor and lets you choose the model. |
| [simplexai-labs/linger](https://github.com/simplexai-labs/linger) | TypeScript | 7,134 | Personal agent designed to run entirely on your PC. Its pitch is co-designing model and harness for consumer hardware. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,650 | Lets MCP agents use an iPhone or Android phone with a human in the loop. It is useful for mobile automation where no API exists. |
| [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) | Swift | 6,443 | Drives a real iPhone with a $7 ESP32, using AirPlay for vision and USB HID for input. It needs no Mac, developer account or jailbreak. |
| [ccch1mneyyy/dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI) | TypeScript | n/a (+55) | Terminal UI plugin for DeepSeek Harness. It describes itself as the officially top-recommended one, a sign of a plugin ecosystem forming. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Python | n/a (+1963) | Skill that gives agents UI/UX design guidance across platforms. Its one-day gain shows how much people want less generic agent output. |
| [google-gemini/demolab](https://github.com/google-gemini/demolab) | JavaScript | n/a (+882) | Skills, prompts and scripts used to build Gemini demos. It is a first-party source of reproducible patterns. |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Python | n/a (+1522) | Generates typed API clients from websites. It works with four popular coding agents. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Python | 18,707 | 41 FFmpeg tools with a machine-readable contract and an MCP server. Editing runs locally with no API keys. |
| [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 5,727 | Screen recorder that gives agents the transcript, key moments and screenshots. It is a practical way to show a coding agent a bug instead of describing it. |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Python | n/a (+127) | Skills that turn a request into 2D characters, moves, maps and browser games. It is useful for quick game prototyping. |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | Go | 52,150 | Self-hosted autonomous penetration testing with evidence-backed findings. Use it only on systems you are authorized to test, and note the AGPL-3.0 license. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx) | Python | 1,224 | Document retrieval with no LLM at indexing. Its accuracy claim is specific enough to test. |
| [mirabase/mirabase](https://github.com/mirabase/mirabase) | TypeScript | 1,608 | Compiles files and long-term memory into a cited, token-budgeted context pack per task. One space can be shared by Claude Code, Codex, Cursor and MCP clients. |
| [gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) | Rust | 1,891 | Converts documents and media into a schema-grounded ontology with provenance. It offers CLI, HTTP and gRPC access. |
| [RustXNG/RustXNG](https://github.com/RustXNG/RustXNG) | Rust | 1,707 | Self-hosted metasearch and grounding engine based on SearXNG. It gives agents a JSON search API you control. |
| [ant-intl/Code2Skill](https://github.com/ant-intl/Code2Skill) | Python | 429 | Synthesizes procedural agent skills from GitHub repositories. It reports 1,006,822 verifiable skills from 19,769 repos. |

*No LLM/training table: nothing here is clearly a model release or training framework. [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model), despite its name, is described as a plugin for designing and reviewing software with agents.*

## 3. Trend Signal Analysis

The strongest trending signal is **controlling coding agents from elsewhere**. [dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) (+2386) and [t3code](https://github.com/pingdotgg/t3code) (+1283) both put agents on your phone. A related line of projects runs the other way, letting agents operate phones: [pinky](https://github.com/DIYgod/pinky) and [esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent).

Second, **skills are becoming a common packaging format**. Design ([ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)), video ([ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)) and 3D ([blender-skills](https://github.com/EL4CTEO/blender-skills)) expertise all ship this way. Some projects go further and rebuild tools for agents, such as [sculta](https://github.com/wrong-nebula/sculta), a small Rust 3D modeling engine.

Rust recurs in agent-facing infrastructure, including sandboxes, modeling and retrieval. A newer defensive direction also appears: [bla](https://github.com/qybaihe/bla) aims to protect code and model files against AI reverse-engineering agents, the counterpart to tools like [reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer). One day of data cannot show whether either is truly new.

On industry events, several blurbs position projects as alternatives to OpenAI Skydive, dots, Grok Bot or Claude Duet ([freefall](https://github.com/walidboulanouar/freefall), [opensky](https://github.com/saadkamal/opensky), [AnyModelBot](https://github.com/modelflare-ai/AnyModelBot)). This suggests commercial personal agents are prompting open clones. DeepSeek Harness is also gathering add-ons, including [dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI) and [movo](https://github.com/himovo/movo).

## 4. Community Hot Spots

- **Safe execution of agent code:** try [monty](https://github.com/pydantic/monty) against your current container-based setup.
- **Hybrid code review:** compare [open-code-review](https://github.com/alibaba/open-code-review) with your existing bot on past pull requests, counting false positives.
- **Cheaper retrieval:** test [pdfctx](https://github.com/StanislavV01/pdfctx) on your own documents, since benchmark results may not transfer.
- **Agent-readable bug reports:** [clipy](https://github.com/clipy-recorder/clipy) and [video-to-markdown](https://github.com/clipy-recorder/video-to-markdown) turn recordings into context an agent can use.
- **WebMCP:** [awesome-webmcp-sites](https://github.com/LF3551/awesome-webmcp-sites) lists live sites exposing tools to agents, a good way to judge how usable the approach is now.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*