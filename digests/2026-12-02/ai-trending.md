# AI Open Source Trends 2026-12-02

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-02 03:53 UTC

---

# AI Open Source Trends Report, 2026-12-02

Some trending descriptions look inflated. Examples are star counts that don't fit a repo's age, and the "DSH" ecosystem repos with very high totals. I flag these below. Totals come from the topic search. Trending-list repos show ⭐0 in the input, so I give only today's stars for them.

## 1. Finds

- **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** is a black-box cost-control layer for coding agents. It's meant to cut token spend without changing the agent. Engineers running Claude Code or Codex on a budget would want it. It's from Microsoft, so it's more credible than most repos on this list, but the description is thin.
- **[ClickHouse/loom](https://github.com/ClickHouse/loom)** is shared long-term memory and a code index for agents, self-hosted on ClickHouse. Memories link to files and symbols, and they resurface when an agent edits those files. It ships an MCP server and Claude Code and Codex plugins. Teams that run several agents on one codebase would use it.
- **[INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)** is an MCP accelerator plugin for Google Antigravity. It claims 34% fewer LLM turns, 31% less token quota and 40% less upload traffic. Antigravity users could try it, but the numbers are self-reported and I'd benchmark them before trusting them.
- **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** is a Go MCP server and CLI. It keeps a Git-versioned map of your codebase and database schema, which agents read before they edit. It suits large repos where agents lose context, and it's local-first.
- **[qybaihe/bla](https://github.com/qybaihe/bla)** is an MCP server and CLI that protects code from AI reverse-engineering agents. It covers JS/TS, Electron ASAR, WASM and native binaries. Anyone shipping client-side or desktop software would care. It's the defensive counterpart to [rea-video](https://github.com/JuneYaooo/rea-video) and [awesome-reverse-engineered](https://github.com/alexgaoth/awesome-reverse-engineered).
- **[brenoepics/video-to-skill](https://github.com/brenoepics/video-to-skill)** turns a tutorial video into an installable agent skill. It reads the screen rather than the transcript. It's an interesting idea for people who build skills. Its 180 stars suggest it's early.
- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)** trains a 64M-parameter LLM from scratch in about two hours. It's an educational project. It's the most useful of today's trending repos if you want to understand pretraining. It also gained +699 today.

**Hype warning:**
- The very large star totals on small, new repos look suspect. Examples are [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) (92,329) and [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv) (62,448).
- The "free, unlimited frontier models, no API key" claim on dsh-our-free-model is a red flag. Check where the traffic goes before installing it.
- The "Grok Bot alternative" clones, such as OpenMausBot, rakazo and AnyModelBot, look like trend-chasing.

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Python | 8,308 | Black-box cost control for coding agents. It has a Microsoft pedigree and addresses a real pain point. |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 44,470 | Pools several paid plans (Claude, ChatGPT, Copilot, GLM, Kimi) and fails over when one runs out. It's practical if you juggle subscriptions. |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | C++ | 0 (+164) | Intel's toolkit for optimizing and deploying inference. It's established, and the daily gain suggests renewed interest in edge inference. |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 0 (+814) | Web-access layer for agents. It now pitches a knowledge library called "Alexandria" alongside crawling. |
| [Nimbleway/webrouter](https://github.com/Nimbleway/webrouter) | Python | 1,142 | Open standard for connecting agents to the web. It overlaps with Firecrawl, and it's early. |
| [vercel-labs/ui](https://github.com/vercel-labs/ui) | TypeScript | 8,275 | Behaviors that let agents build and drive UIs. It's a Vercel Labs experiment. |
| [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot) | TypeScript | 14,408 | Self-hostable bot that works with any agent, model or tool. It's another entry in the "open alternative" wave. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | 0 (+1,022) | Agentic skills framework and development methodology. It keeps gaining stars and is now a reference point for the skills ecosystem. |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Python | 0 (+618) | Aims to make any software agent-native through CLIs, with a hub of them. Promising, but the claim is broad. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 6,033 | Personal agent with its own computer that handles invoices, calls and trial cancellations. It asks before acting and runs on your model of choice. |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | Python | 0 (+314) | Open-source agent for CI/CD reliability. It's a narrow, useful niche. |
| [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop) | TypeScript | 6,997 | Lets CLI agents pick up work in the background and escalate only uncertain decisions as cards. |
| [reason-machines/reason-network](https://github.com/reason-machines/reason-network) | Rust | 1,844 | Lets a team's coding agents talk to each other. It's an early multi-agent coordination layer. |
| [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | Python | 7,563 | Infrastructure for continually self-improving agents. The claim is ambitious and I couldn't verify it. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 2,952 | Lets any MCP agent drive an iPhone or Android phone with you in the loop. It comes from a well-known developer. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | 0 (+799) | Local-first open-source OpusClip alternative that cuts long videos into short clips with captions and an MCP server. It's easy to understand and useful. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Python | 13,432 | 42 FFmpeg tools with a machine-readable contract and an MCP server, and no cloud. It gives agents solid video editing. |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | HTML | 0 (+897) | 54 diagram types as self-contained HTML and SVG, usable from several coding agents. |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Python | 0 (+757) | Skill that researches a topic across Reddit, X, YouTube, HN and Polymarket, then summarizes it. |
| [wangzan101/Mika](https://github.com/wangzan101/Mika) | Kotlin | 10,589 | On-device Android agent that operates apps and the web. |
| [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) | Swift | 5,771 | Lets an AI model use a real iPhone through a $7 ESP32, with no jailbreak. It's a clever hardware trick. |
| [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | Shell | 0 (+571) | 128 documented rejection patterns and 117 tracked deadlines, packaged as an agent skill. |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | Go | 28,737 | Self-hosted autonomous penetration-testing system. Use it only against systems you're authorized to test. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | 0 (+699) | Trains a 64M LLM from scratch in about 2 hours. It's an educational project. |
| [bojieli/ai-infra-book](https://github.com/bojieli/ai-infra-book) | Python | 8,511 | Open book that derives LLM inference and training system design from hardware constraints. It comes with calculation tools. |
| [deeplethe/utopia](https://github.com/deeplethe/utopia) | Rust | 8,874 | Claims to be the first open-source enterprise world model. The claim is unverified. |
| [modelscope/ms-cookbook](https://github.com/modelscope/ms-cookbook) | HTML | 550 | Practical guide covering model selection, inference, fine-tuning, evaluation and RAG. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [ClickHouse/loom](https://github.com/ClickHouse/loom) | Python | 262 | Agent memory and code index tied to files and symbols, with an MCP server. It's backed by a serious database vendor. |
| [Zleap-AI/SAG-Wiki](https://github.com/Zleap-AI/SAG-Wiki) | Rust | 1,760 | Lightweight knowledge base for people and agents, with fast indexing. |
| [crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) | Python | 352 | Turns documents into a readable Markdown wiki that answers with citations. It reports 63% fewer LLM tokens, which is unverified. |
| [Jatin-Roopchandani/LORE](https://github.com/Jatin-Roopchandani/LORE) | Python | 268 | GraphRAG over your e-books with cited, spoiler-aware answers. |
| [slow-stack/mneme](https://github.com/slow-stack/mneme) | JavaScript | 266 | Long-term agent memory stored as readable local files and consolidated between sessions. |
| [Dongbumlee/ontosmith](https://github.com/Dongbumlee/ontosmith) | Python | 304 | Builds governed knowledge graphs in which every fact traces to evidence. |
| [yzsind/mydb](https://github.com/yzsind/mydb) | Rust | 259 | MySQL-compatible HTAP database with native AI retrieval. |

## 3. Trend Signal Analysis

**Skills are the dominant unit of distribution.** Most of the trending list and the `agent-skills` topic are installable skill bundles. Examples are [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) (+1,587 today), [superpowers](https://github.com/obra/superpowers), [stitch-skills](https://github.com/google-labs-code/stitch-skills) and [last30days-skill](https://github.com/mvanhorn/last30days-skill). They target Claude Code, Codex, Cursor, Gemini CLI and Copilot at once, so the cross-agent "Agent Skills" format looks like a common standard.

**Creative media through coding agents.** A cluster of repos has agents produce film, motion graphics, 3D and video from code. These include lemo-opuscar, raea, openfilm, video-talkcraft and ffmpeg-skill. The pattern is "no video model, just code".

**Agent cost and context efficiency.** TokenEconomizer, agy-fast, aoci-code and loom all attack token spend and lost context. This reflects the cost of long agent sessions.

**Agents driving phones.** Pinky, Mika, esp32-iphone-agent and nanoMuse put agents on phones. Several of them use MCP.

**Defense against AI reverse engineering.** bla and the many reverse-engineering skills form an offense/defense pair.

**Ecosystem signals.** A DeepSeek "harness" (DSH) plugin ecosystem is appearing. Several repos extend it, including dsh-TUI, dsh-Go and mneme. "Grok Bot alternative" clones are also appearing. Treat both with caution, because the star counts look inflated. Several listings mention models such as Claude Opus 5.5, DeepSeek V4.1 and Kimi K3, which fits the pace of recent releases.

## 4. Community Hot Spots

- **Agent memory and code-context servers** ([loom](https://github.com/ClickHouse/loom), [aoci-code](https://github.com/aoci-spec/aoci-code), [mneme](https://github.com/slow-stack/mneme)). Every agent hits the context limit, and these are converging on MCP as the interface.
- **Token and cost control** ([TokenEconomizer](https://github.com/microsoft/TokenEconomizer), [agy-fast](https://github.com/INK-Q/agy-fast), [magpie](https://github.com/yetone/magpie)). Costs are becoming a first-class concern, so measure before adopting.
- **Skills for domain workflows** ([app-store-compliance](https://github.com/mjmirza/app-store-compliance), [stitch-skills](https://github.com/google-labs-code/stitch-skills), [blender-skills](https://github.com/EL4CTEO/blender-skills)). Skills encode domain checklists. They are cheap to write and portable across agents.
- **Local-first media pipelines** ([autoclip](https://github.com/zhouxiaoka/autoclip), [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)). An MCP server over mature tools like FFmpeg is a robust pattern.
- **Agent security, offense and defense** ([bla](https://github.com/qybaihe/bla), [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter), [ARTEX](https://github.com/BaaRai/ARTEX)). Dual-use tooling is growing fast. Review any such skill before running it, and use it only where authorized.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*