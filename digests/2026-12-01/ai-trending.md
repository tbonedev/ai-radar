# AI Open Source Trends 2026-12-01

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-11-30 19:54 UTC

---

# AI Open Source Trends Report, 2026-12-01

Data caveats:
- **Trending list:** it reports total stars as 0, so I show "n/a" for those totals and give only today's gain.
- **Topic search:** many star totals look implausible for what they are. Examples are a Google TV debloater at 62,173, a DSH free-model plugin at 91,380, and a Grok Bot clone at 29,337. I treat those totals as unreliable, and stars are not the basis for any pick below.

## 1. Finds

1. **[ClickHouse/loom](https://github.com/ClickHouse/loom)**
   - It gives coding agents shared long-term memory, document search and a code index. Memories are linked to the files and symbols they describe, and they surface when an agent edits those files. It ships as an MCP server with Claude Code and Codex plugins, self-hosted on ClickHouse.
   - It suits teams running several coding agents who want persistent, code-anchored context without a hosted memory service. It comes from a credible vendor, though it is small (257 stars).

2. **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)**
   - It does "experience-driven, black-box cost control" for coding agents, which means cutting token spend without modifying the agent.
   - Anyone paying per-token for Claude Code or Codex at scale should read it. I haven't seen the method, so check the README for real benchmarks.

3. **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)**
   - It is a Go MCP server and CLI that keeps a Git-versioned map of the codebase and database schema. Agents read the map before they touch the code.
   - It targets large or legacy repos where agents lose context. It's a concrete take on the "repo index as agent memory" idea.

4. **[Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)**
   - It is an open-source agent for CI/CD reliability, aimed at diagnosing and handling pipeline failures (+319 today).
   - Platform and SRE engineers drowning in flaky pipelines might try it. It is a vertical agent rather than another generic framework.

5. **[n8n-io/nod](https://github.com/n8n-io/nod)**
   - It is a personal agent with its own computer. It handles invoices, call prep and trial cancellations on real websites, and it asks before acting. It runs locally with a model you choose.
   - It comes from the n8n team and is worth watching as the automation vendor's move into agents. Treat its star count (5,586) cautiously.

6. **[google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)**
   - It is a library of Agent Skills for the Stitch MCP server, built on the open Agent Skills standard. It works with Gemini CLI, Claude Code, Cursor and Antigravity (+571 today).
   - It suits front-end and design-to-code workflows. It shows the skills format becoming cross-vendor.

**Likely hype or thin:**
- **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** leads trending with +1,514 today. It is a skill bundle (85 skills, 681 report patterns), so it is mostly prompt content. Its numbers are unverified, and security teams should use it only for authorized testing.
- **[Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)** promises unlimited free frontier models with no login. Its 91,380 stars are suspect. Check where the traffic is routed before trusting it with anything.

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | TypeScript | n/a (+796) | Search, scrape and data-provider access for agents through one API. Already well known, but it is the strongest infra gainer today. |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | C++ | n/a (+144) | Intel's toolkit for optimizing and deploying AI inference. It is established, and today's gain is modest. |
| [yetone/magpie](https://github.com/yetone/magpie) | Go | 43,686 | It pools your paid plans (Claude, ChatGPT, Copilot, GLM, Kimi) and fails over to the next when one runs out. It is useful for heavy agent users, but the star count is questionable. |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Python | 8,272 | It does black-box cost control for coding agents. See Finds. |
| [aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code) | Go | 3,143 | It is a Git-versioned codebase and schema index served over MCP. Agents read it before editing. |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Python | n/a (+724) | It aims to make any software agent-native through CLIs and has a CLI-Hub registry. It is an ambitious claim, so check how many CLIs actually work. |
| [cursor/plugins](https://github.com/cursor/plugins) | TypeScript | n/a (+249) | It holds the Cursor plugin specification and the official plugins. It is a signal that plugin ecosystems are standardizing. |
| [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) | TypeScript | 2,900 | An MCP accelerator for Google Antigravity. It claims 34% fewer turns and 31% less token quota, and those claims are unverified. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | n/a (+910) | It is an agentic skills framework and development methodology. It is well known, and its gain shows demand for structured agent workflows. |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | Python | n/a (+319) | An open-source agent for CI/CD reliability. It is a vertical agent with a clear use case. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 5,586 | A local personal agent that acts on real websites and asks before it acts. It is from the n8n team. |
| [reason-machines/reason-network](https://github.com/reason-machines/reason-network) | Rust | 1,841 | It lets a team's coding agents talk to each other. It is early, and agent-to-agent coordination is the interesting part. |
| [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop) | TypeScript | 6,910 | A CLI agent picks up work in the background and follows it through. It only pings you with a card on uncertain decisions. |
| [Human-Agent-Society/reef](https://github.com/Human-Agent-Society/reef) | Python | 7,571 | Infrastructure for continually self-improving agents. The claim is broad, so verify what it ships. |
| [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 2,912 | It lets any MCP agent drive an iPhone or Android phone with you in the loop. It comes from a well-known developer. |
| [fuxicodex/Fuxi](https://github.com/fuxicodex/Fuxi) | Python | 3,160 | A terminal coding agent with cost-aware routing across LLM providers. It enters a crowded field. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | Python | n/a (+737) | A local-first OpusClip alternative that cuts long videos into short clips with subtitles, covers and publish copy. It also runs as an MCP server. |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Python | n/a (+768) | A skill that researches a topic across Reddit, X, YouTube, HN and Polymarket and returns a grounded summary. It is practical for research tasks. |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | HTML | n/a (+685) | A skill that produces 52 diagram types as self-contained HTML and SVG, without Mermaid. It works across Claude Code, Codex, Cursor and Pi. |
| [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | Shell | n/a (+539) | A pre-submission guard with 128 rejection patterns and 117 tracked regulatory deadlines. Mobile teams may find the checklist useful. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Python | 12,973 | 42 FFmpeg tools with a machine-readable contract and an MCP server, running locally. It is a clean pattern for tool wrapping. |
| [Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth) | Python | 7,926 | A skill that geolocates a photo using OpenStreetMap, elevation skylines and satellite imagery. It shows its work. |
| [wangzan101/Mika](https://github.com/wangzan101/Mika) | Kotlin | 10,400 | An on-device Android agent that operates apps and the web. It is a mobile-native take on computer use. |

### 🧠 LLMs / Training

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | Python | n/a (+683) | It trains a 64M-parameter LLM from scratch in about two hours. It is a good educational path through the full pretraining pipeline. |
| [bojieli/ai-infra-book](https://github.com/bojieli/ai-infra-book) | Python | 8,473 | An open-source book on quantitative LLM inference and training system design, with calculators and experiments. It is worth reading for infra engineers. |
| [deeplethe/utopia](https://github.com/deeplethe/utopia) | Rust | 8,855 | It bills itself as the first open-source enterprise world model. That is a bold claim, so look for benchmarks before believing it. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [ClickHouse/loom](https://github.com/ClickHouse/loom) | Python | 257 | Code-anchored long-term memory and document search for agents, over MCP. See Finds. |
| [Zleap-AI/SAG-Wiki](https://github.com/Zleap-AI/SAG-Wiki) | Rust | 1,745 | A lightweight knowledge base for people and agents, with fast indexing and precise retrieval. |
| [crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) | Python | 350 | It turns documents into a readable Markdown wiki that answers with citations. It claims 63% fewer LLM tokens, which is unverified. |
| [Dongbumlee/ontosmith](https://github.com/Dongbumlee/ontosmith) | Python | 302 | It builds governed knowledge graphs where every fact is gated and traceable to its evidence. |
| [slow-stack/mneme](https://github.com/slow-stack/mneme) | JavaScript | 266 | Long-term agent memory stored as readable local files and consolidated between sessions. It runs as a plugin or over MCP. |
| [jzjzzzzzz/agent-me](https://github.com/jzjzzzzzzz/agent-me) | Python | 632 | It distills your knowledge and decisions into an inspectable agent twin. |

## 3. Trend Signal Analysis

**Skills and plugins are the dominant format.** Most of today's trending gainers are not frameworks. They are skill bundles for coding agents: Claude-BugHunter, superpowers, diagram-design, last30days-skill and stitch-skills. Several explicitly target Claude Code, Codex, Cursor, Gemini CLI, OpenCode and Pi at once. The Agent Skills standard is working as a cross-vendor distribution layer, and Cursor's official plugin spec points the same way.

**Memory and context for coding agents is the technical frontier.** ClickHouse's loom, aoci-code, mneme and reason-network all attack the same problem. Agents forget, repeat work and can't share context, and MCP is the usual way to plug the fix in. Cost control is the companion theme, seen in Microsoft's TokenEconomizer, agy-fast and magpie's plan pooling. This is what you would expect once heavy agent use meets per-token bills and rate limits.

**Agents as general-purpose operators are a new direction.** Phone-driving agents (Pinky, Mika), a personal agent with its own computer (n8n's nod) and media-production skills (video, motion, 3D) show agents moving beyond code.

**An ecosystem around "DSH" (DeepSeek Harness) is appearing.** There are many plugins, with Chinese-language descriptions and suspiciously large star counts. The pattern suggests a Claude Code-style harness built around DeepSeek and Kimi models. Its popularity is unproven, since the numbers look inflated.

**Caution:** much of the topic-search list looks like star-inflated or promotional repos. Verify before adopting.

## 4. Community Hot Spots

- **Agent memory over MCP** ([ClickHouse/loom](https://github.com/ClickHouse/loom), [aoci-code](https://github.com/aoci-spec/aoci-code), [mneme](https://github.com/slow-stack/mneme)): this is a fast-forming niche with no clear winner. Try one against your own repo.
- **Token and cost control for coding agents** ([TokenEconomizer](https://github.com/microsoft/TokenEconomizer), [magpie](https://github.com/yetone/magpie)): bills are now a first-class concern, so measure your own spend before and after.
- **Cross-agent skills as a distribution format** ([stitch-skills](https://github.com/google-labs-code/stitch-skills), [superpowers](https://github.com/obra/superpowers)): publish skills once and run them in many agents. Check which standard your team targets.
- **Vertical ops agents** ([opensre](https://github.com/Tracer-Cloud/opensre)): CI/CD triage is a concrete, measurable task, which makes it a good pilot.
- **Phone and device control by agents** ([Pinky](https://github.com/DIYgod/pinky), [Mika](https://github.com/wangzan101/Mika)): mobile computer use is emerging. Pay close attention to permission and safety models.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*