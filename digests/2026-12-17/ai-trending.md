# AI Open Source Trends 2026-12-17

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-17 13:57 UTC

---

# AI Open Source Trends Report, 2026-12-17

**Data caveat:** The trending list reports total stars as 0 for every repo, so only the "today" figures are usable there. Several topic-search star counts look implausible. For example, an Android TV debloater shows 65,206 stars and a "free models" plugin shows 99,273. I treat large totals on obscure repos as weak or possibly inflated signals.

---

## 1. Finds

- **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** is an autonomous hacking agent for red-team work. It was the top mover on today's list at +1,432. Security teams and pentesters can use it to see how far agentic offense has come. Run it only against systems you are authorized to test, and expect it to be rough.
- **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** does black-box cost control for coding agents. It is "experience-driven", meaning it presumably learns from past runs to cut token spend. It suits anyone paying per-token for Claude Code or Codex-style agents. The description is thin, so check for benchmarks before relying on it.
- **[StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx)** is a local MCP server for document retrieval over PDF, Word, PowerPoint and HTML. It claims 97% on FinanceBench, matching PageIndex, with no LLM needed at indexing time and about 50 ms search. It suits engineers who want private, cheap document RAG for agents. The accuracy claim is self-reported.
- **[crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2)** builds a wiki of linked, editable Markdown notes as agent memory. A small classifier decides where each item is filed, and the LLM only writes the text. The authors claim 63% fewer tokens for filing, and it ships an MCP server, a Python library and a CLI. It suits people building inspectable agent memory instead of opaque vector stores.
- **[goodnight000/api-anything](https://github.com/goodnight000/api-anything)** turns any website into an API an agent can call. It learns from the site's own frontend and claims to self-heal when the site changes. Teams automating sites that have no API can try it. The self-healing claim needs testing against real site changes.
- **[qybaihe/bla](https://github.com/qybaihe/bla)** is a defensive MCP server and CLI that protects JS/TS, Electron ASAR, WASM, Python and native binaries against AI reverse-engineering agents. It is the mirror image of Decepticon-style offensive tooling. It suits shippers of closed-source client software, though the protection claims are unproven.

**Looks like hype or low substance:**
- [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) claims unlimited free frontier models with no key or login. That is hard to sustain economically, so check where the traffic is routed before installing.
- [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv) has 65k stars but is only loosely AI-related.
- [openai/plugins](https://github.com/openai/plugins) gained +1,238 today, but the data gives no detail on what it contains.

---

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Python | 9,372 | Black-box cost control for coding agents, driven by past experience. It is a rare Microsoft entry aimed at agent token spend. |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 49,828 | Pools Claude, ChatGPT, Copilot, GLM and Kimi plans and fails over to the next when one runs out. It works with Claude Code, Codex and Claude Desktop. |
| [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) | TypeScript | 5,859 | An MCP accelerator plugin for Google Antigravity. It claims 34% fewer LLM turns and 31% less token quota, which is unverified. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Python | 17,392 | Gives coding agents 41 FFmpeg tools through an MCP server, running locally with no API keys. It covers cuts, captions, reframing and loudness. |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | Rust | 7,704 | Profiles a slow command, tries changes in a private copy and proves the time saved. It ships as a CLI, MCP server and plugin. |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | Rust | 17,208 | Rewrites an app into Rust piece by piece, checking each step against the original. It covers about a dozen source languages. |
| [Picomupassage/LLM-Context-Token-Compressor](https://github.com/Picomupassage/LLM-Context-Token-Compressor) | | 91 | A local SQLite plugin that reduces coding-agent token usage. It is tiny and unproven. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | — (+576) | An agentic skills framework and development methodology. It keeps gaining steadily. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | — (+1,341) | A personal `.agents` skills directory published for others to reuse. It shows how much attention individual workflow-sharing gets. |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | HTML | — (+1,270) | A guide to moving from vibe coding to agentic engineering with Claude Code. It is documentation rather than code. |
| [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | Python | — (+242) | Official skills for the Gemini API, SDK and agent interactions. It extends the skills pattern to Google's stack. |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | — (+1,432) | An autonomous red-team hacking agent and the largest daily gainer here. Use it only in authorized contexts. |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | Go | 44,654 | A self-hosted, model-agnostic autonomous pentest system with evidence-backed findings (AGPL-3.0). It is a community continuation of an earlier project. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 7,662 | An open-source personal agent with its own computer. It handles invoices, call prep and trial cancellations on real sites, and asks before acting. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,504 | Lets an MCP agent drive an iPhone or Android phone with the user in the loop. It comes from a well-known developer. |
| [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | Python | 7,613 | Infrastructure for continually self-improving agents. The idea is interesting, but the description gives little detail. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [openfilm/openfilm](https://github.com/openfilm/openfilm) | JavaScript | 10,863 | Turns any coding agent into a video agent, with editors to change what it makes. It is part of a wave of agent-driven video tools. |
| [Vincentwei1021/anything2explainer](https://github.com/Vincentwei1021/anything2explainer) | TypeScript | 4,139 | A Claude Code/Codex skill that turns a topic into a Remotion explainer video with TTS and subtitles. Output is in Chinese or English. |
| [wangzan101/Mika](https://github.com/wangzan101/Mika) | Kotlin | 11,615 | An on-device Android agent that operates apps and the web. It fits the growing phone-agent trend. |
| [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) | Swift | 6,228 | Lets a vision model use a real iPhone through a $7 ESP32 for AirPlay screen capture and USB HID input. It needs no jailbreak or Mac. |
| [rehan-remade/universal-modder](https://github.com/rehan-remade/universal-modder) | Python | 10,218 | Claude Code skills and an MCP server for modding PC games, including reverse engineering and generated assets. It is a niche but concrete use case. |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | Rust | 30,859 | A 1.2 MB pure-Rust 3D modeling engine with a CLI and MCP server, pitched as an alternative to headless Blender. |
| [saadkamal/opensky](https://github.com/saadkamal/opensky) | JavaScript | 4,236 | Voice or text desktop control through ChatGPT or Gemini Live, or offline with Ollama and Whisper. It competes with a similar OpenAI desktop product. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | Assembly | 8,807 | A bare-metal UEFI project running a Qwen model on one RTX 3090 in x86-64 NASM and SASS. The performance numbers (150 tok/s, 64K context) are extraordinary claims and need verification. |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | Python | 7,262 | One command checks your device, picks a ranked model and tunes it in Ollama. It is a convenience wrapper, and the "uncensored" framing carries risk. |
| [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | JavaScript | 99,273 | A plugin claiming free, unlimited access to frontier models. Treat it with caution. |
| [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | JavaScript | 8,162 | "Play Games. Learn Anything." The description is sparse. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx) | Python | 727 | Local MCP document retrieval with no LLM at indexing time. It claims 97% on FinanceBench and about 50 ms search. |
| [crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) | Python | 360 | Agent memory as linked Markdown notes, filed by a small classifier. It claims 63% fewer filing tokens. |
| [Zleap-AI/SAG-Wiki](https://github.com/Zleap-AI/SAG-Wiki) | Rust | 2,182 | A lightweight knowledge base for people and agents with fast indexing and precise retrieval. |
| [Jatin-Roopchandani/LORE](https://github.com/Jatin-Roopchandani/LORE) | Python | 328 | Answers questions about your e-books through a knowledge graph, citing every sentence and avoiding spoilers past your current chapter. It uses GraphRAG and MCP. |
| [mirabase/mirabase](https://github.com/mirabase/mirabase) | TypeScript | 452 | An "agentic Dropbox" where people and agents share files and memory, and each agent gets precise context. |
| [yzsind/wodenbase](https://github.com/yzsind/wodenbase) | Rust | 455 | A MySQL-compatible HTAP database with native AI retrieval, aimed at agent workloads. |
| [gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) | Rust | 1,144 | Converts text, PDFs, Office files, images, audio and video into a verified ontology with provenance. It runs as a stateless Rust CLI or an HTTP/gRPC engine. |

---

## 3. Trend Signal Analysis

**Skills are the breakout format.** Four of the day's top trending entries (mattpocock/skills, superpowers, claude-code-best-practice, gemini-skills) are skill packs or workflow guides. The topic list is dominated by "X-anything" skills for coding agents: ffmpeg, Blender, UI design, video, game modding and Rust rewrites. Developers are now sharing their agent setups as the main artifact. Google's official gemini-skills shows the pattern spreading beyond Claude Code and Codex to other vendors.

**MCP is becoming the default interface for non-AI software.** CAD (solidcraft), 3D modeling (sculta), reverse engineering (borer), Windows search (WinShun), Gantt charts (Jantt) and even a C# IDE (passenger) now ship MCP servers so agents can drive them. The new angle is software built agent-first.

**Offense and defense are both appearing.** Decepticon and ARTEX are autonomous pentest agents, while bla defends against AI reverse-engineering agents.

**Cost and token efficiency is a new theme.** TokenEconomizer, agy-fast, fast-anything and the token compressor all try to cut agent spend. Plan pooling (magpie) points the same way.

**Phone and desktop control agents** (Mika, pinky, esp32-iphone-agent, opensky) are multiplying. Several are explicitly positioned as open alternatives to a recently announced OpenAI desktop-control product, called "Skydive" in their descriptions.

**Caution:** Many topic-search star counts look inflated, so momentum on those repos should be confirmed independently.

---

## 4. Community Hot Spots

- **Agent skills as shareable artifacts:** Study [obra/superpowers](https://github.com/obra/superpowers) and [mattpocock/skills](https://github.com/mattpocock/skills) for conventions you can copy into your own agent setup.
- **Token and cost control for coding agents:** [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) and [magpie](https://github.com/yetone/magpie) address a real, recurring expense.
- **Local, LLM-free retrieval over MCP:** [pdfctx](https://github.com/StanislavV01/pdfctx) and [llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) show a push toward cheaper, inspectable RAG and memory.
- **Agent-driven offensive security:** [Decepticon](https://github.com/BitterSecurity/Decepticon) and [ARTEX](https://github.com/BaaRai/ARTEX) matter to defenders as much as attackers. Defensive counterparts like [bla](https://github.com/qybaihe/bla) are worth following.
- **MCP-native creative and CAD tools:** [solidcraft](https://github.com/tangency-labs/solidcraft) and [sculta](https://github.com/wrong-nebula/sculta) are early examples of tools designed for agents first and humans second.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*