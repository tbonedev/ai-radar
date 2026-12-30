# AI Open Source Trends 2026-12-30

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-30 14:51 UTC

---

# AI Open Source Trends Report: 2026-12-30

**Read the numbers with care.**
- The trending feed reports total stars as `0` for every repo. This looks like a data gap, so use today's gain.
- Several topic-search repos have large totals that nothing here corroborates.
- These assessments rest on repo descriptions only; I did not open or run any of the code.

⚠️ **Don't install these without vetting:** [ramonw18/llama-stack](https://github.com/ramonw18/llama-stack), [Andrea-ellis1991/llamaindex](https://github.com/Andrea-ellis1991/llamaindex) and [Hemantdong9179/weaviate](https://github.com/Hemantdong9179/weaviate) borrow well-known project names under unrelated accounts. All are listed as Rust, with near-identical star counts (554–555). [labsdigital95/cherry-audio-voltage-modular-ignite](https://github.com/labsdigital95/cherry-audio-voltage-modular-ignite) shows the same pattern. This suggests a coordinated lure, possibly malware.

## 1. Finds

- **[0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)** (+2252 today): agent skills that turn a text request into 2D game art (characters, animations, maps) and browser-playable games. It suits indie developers and game-jam teams who need placeholder or prototype assets, though check frame-to-frame consistency before relying on it.
- **[pbakaus/impeccable](https://github.com/pbakaus/impeccable)** (+1077 today): a design vocabulary for coding agents, with commands such as *polish*, *bolder*, *critique* and *audit*. It is for engineers without a designer who want their agent-built UI to look less generic.
- **[OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp)** (54 stars): one command wraps an API, database, queue, website or codebase as an audit-logged MCP server. Teams exposing internal systems to agents should look, but review the generated permissions rather than assuming "safe."
- **[StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx)** (1,210 stars): local MCP document search over PDF, Office and HTML with no LLM calls at indexing time. It is worth a benchmark if indexing cost matters; the 97% FinanceBench and ~50 ms figures are the author's claims.
- **[Aero-by-AI/live-weights](https://github.com/Aero-by-AI/live-weights)** (293 stars): edits and inspects the weights of a running local GGUF model without reloading it. It is for interpretability tinkerers and people debugging local models, not production use.
- **[cursor/plugins](https://github.com/cursor/plugins)** (+2631 today): Cursor's plugin specification plus official plugins. Anyone packaging skills or tools for coding agents should read the spec to see how portable their existing work is.

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [cursor/plugins](https://github.com/cursor/plugins) | TypeScript | 0 (+2631) | Plugin spec and official plugins for Cursor. It has the largest daily gain on the list. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | 0 (+1703) | A personal `.agents` directory of engineering skills. Useful as reference material for writing your own. |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | 0 (+584) | A skills framework bundled with a development methodology. It is established but still gaining. |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | 0 (+504) | A web access layer for agents. Its description now also mentions a library called Alexandria. |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 53,627 | Pools multiple AI subscriptions and fails over between them across coding agents. Check each provider's terms first, as this may breach them. |
| [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) | Python | 54 | Generates MCP servers from existing systems, with audit logging. Small but concrete. |
| [Nimbleway/webrouter](https://github.com/Nimbleway/webrouter) | Python | 385 | Web search, scraping, browsers and data APIs in one library and MCP server. The listed 690+ APIs may involve paid services. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | 0 (+2028) | An autonomous hacking agent for red teams. Use it only on systems you are authorized to test, in an isolated environment. |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 0 (+779) | A general agent that adapts to its user over time. It continues to draw daily interest. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 8,192 | A personal agent with its own computer that handles invoices, call prep and trial cancellations, asking before it acts. It comes from the n8n team and lets you choose the model. |
| [nano-muse/nanoMuse](https://github.com/nano-muse/nanoMuse) | Kotlin | 5,147 | A cross-device personal agent that uses your phone and computer. It asks before irreversible actions. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 3,722 | Lets any MCP agent operate an iPhone or Android phone with a human in the loop. Relevant for mobile automation and testing. |
| [goodnight000/api-anything](https://github.com/goodnight000/api-anything) | TypeScript | 4,798 | Turns websites into agent-callable APIs by learning from their frontends. The self-healing claim is the part to test. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Python | 0 (+2252) | Agent skills for 2D game art and browser games. It has the second-largest daily gain. |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Rust | 0 (+1077) | Design steering and review for coding agents. It targets "AI slop" before release. |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | JavaScript | 0 (+375) | Skills for SEO, copywriting, conversion and analytics. It shows the skills format spreading beyond code. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Rust | 19,277 | Lets coding agents edit video locally with FFmpeg and check the output. No cloud or API keys needed. |
| [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 6,597 | A screen recorder that gives agents transcripts, key moments and screenshots. Handy for bug reports. |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | Rust | 42,324 | A small B-rep 3D modeling engine with CLI and MCP interfaces. The idea is useful, but verify its maturity because the star total is uncorroborated. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM) | Python | 0 (+864) | Tokenizer-free multilingual TTS with voice design and cloning. Get consent before cloning anyone's voice. |
| [Aero-by-AI/live-weights](https://github.com/Aero-by-AI/live-weights) | Python | 293 | A live weight editor and debugger for local models. An unusual hands-on interpretability tool. |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | Assembly | 9,918 | Claims a bare-metal, self-evolving AI OS running a 35B model on one RTX 3090. Treat this as unverified and likely overstated until independently reproduced. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | Python | 0 (+1025) | Converts PDFs and Office files to LLM-ready Markdown or JSON. A well-known ingestion tool with strong momentum today. |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Go | 0 (+626) | A RAG engine now positioning itself as context infrastructure for agents. The repositioning is the news. |
| [StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx) | Python | 1,210 | Local document retrieval without LLM indexing. A cheap alternative to compare against your pipeline. |
| [mirabase/mirabase](https://github.com/mirabase/mirabase) | TypeScript | 2,120 | Shared memory across coding agents, compiled into cited, token-budgeted context packs. Useful if you switch between agents. |
| [gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) | Rust | 1,977 | Turns mixed-format data into schema-grounded ontologies with provenance. It offers a CLI plus HTTP and gRPC interfaces. |

## 3. Trend Signal Analysis

**Skills are the clearest signal.** Cursor's plugin spec, engineering and marketing skill collections, superpowers, and the sprite and design tools all package expertise for existing agents rather than building new ones. The emphasis is shifting from "which agent" to "what can I load into it." Quality control is one emerging sub-theme: impeccable and [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) both target generic AI-looking UI.

**Creative output is the second theme.** Topic search is crowded with agent-driven video, motion graphics, 3D and CAD tools, including [openfilm/openfilm](https://github.com/openfilm/openfilm) and [tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft). Many expose a CLI or MCP server, so the agent writes instructions and deterministic software renders them.

**Personal computer-use agents** are multiplying across desktop and phone. Several advertise approval prompts before risky actions.

**Rust is common** among new agent-facing tools. This data alone can't show whether that is new or how much is marketing.

**Industry links are tentative.** Descriptions reference Kimi K3.1, DeepSeek V4.1 Flash, Qwen4 and "OpenAI Skydive", which several projects position themselves against. I have not verified these releases.

**Grey-area demand is also visible:** [togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks), the anti-detect browser [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser), and "free unlimited models" routers such as [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model). The last one reuses client login sessions, so keep real credentials away from it.

## 4. Community Hot Spots

- **Portable skills:** compare [cursor/plugins](https://github.com/cursor/plugins) with [obra/superpowers](https://github.com/obra/superpowers) before committing your team's workflows to one format.
- **UI quality gates:** try [pbakaus/impeccable](https://github.com/pbakaus/impeccable) on an existing agent-built screen for a quick before-and-after test.
- **MCP wrapping of internal systems:** evaluate [OWASP/legacy2mcp](https://github.com/OWASP/legacy2mcp) on a read-only, non-production source first.
- **Cheaper retrieval:** benchmark [StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx) on your own documents against your current RAG setup.
- **Supply-chain hygiene:** check the owner, history and release binaries before running any repo that reuses a famous name, such as the lookalikes flagged above.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*