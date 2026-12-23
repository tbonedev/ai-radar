# AI Open Source Trends 2026-12-23

> Sources: GitHub Trending + GitHub Search API | Generated: 2026-12-23 14:37 UTC

---

# AI Open Source Trends Report: 2026-12-23

**Reading the numbers:** the Trending feed reports 0 total stars for every repo, which looks like a data capture gap, so totals show as "n/a". Summaries rest on each repo's own description; I haven't run or inspected any of them.

## 1. Finds

- **[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)** is a computer-use agent and CLI that drives desktop, browser and terminal workflows on isolated target machines. It suits teams doing GUI test automation or agent evaluation who want the agent kept off their own machine.
- **[alibaba/open-code-review](https://github.com/alibaba/open-code-review)** combines deterministic rule pipelines with an LLM agent to post line-level review comments, with built-in checks for null-pointer errors, thread safety, XSS and SQL injection. It suits teams that find LLM-only review bots noisy, and it works with OpenAI- and Anthropic-compatible endpoints.
- **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** aims to control coding-agent costs from the outside, using past experience and without changing the agent. It's worth a look if agent token bills are a budget problem, though the one-line description gives no method or savings figures.
- **[google/GNM](https://github.com/google/GNM)** provides parametric human models and perception stacks, starting with a head model. It suits people building avatars, AR/VR, face tracking or synthetic data; check the license before commercial use.
- **[StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx)** is a local MCP server that retrieves from PDF, Word, PowerPoint and HTML without using an LLM at indexing time. It suits document-heavy agent work where indexing cost matters; its claim to match PageIndex at 97% on FinanceBench is self-reported.

**Treat with caution**
- **[Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)** promises free, unlimited frontier models and reuses your clients' login sessions. Don't give it credentials without auditing it.
- **[yetone/magpie](https://github.com/yetone/magpie)** pools paid subscriptions across agents, so check your providers' terms before using it.
- **[alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)** claims a bare-metal, self-evolving AI OS written in assembly. These are extraordinary claims to verify before believing.
- **Star totals:** many unfamiliar repos in the search results show very high counts. Don't read them as proof of adoption.

## 2. Top Projects by Category

### 🔧 AI Infrastructure

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | C++ | n/a (+494) | A distributed file system built for AI training and inference workloads. It isn't new, but it's drawing attention again and matters to anyone running their own GPU cluster. |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | Python | n/a (+508) | A vulnerability scanner for LLMs. It's an established tool, and worth adding to CI if you ship model-backed features without red-team checks. |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | Go | n/a (+419) | A hybrid code review tool pairing deterministic pipelines with an LLM agent. Alibaba describes it as tested at its own scale. |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Python | 9,657 | Black-box cost control for coding agents. It targets spend, a practical pain point for teams using agents daily. |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | Rust | n/a (+269) | A coding agent harness written in Rust. It's built for heavy multi-agent development workflows. |
| [Nimbleway/webrouter](https://github.com/Nimbleway/webrouter) | Python | 249 | Describes itself as an open standard for connecting agents to the web. It's small and early, so watch adoption before building on it. |
| [neuronto/agentic-resource-discovery](https://github.com/neuronto/agentic-resource-discovery) | Python | 53 | Federated search over public ARD registries, with a tool index read from each MCP server's own `tools/list`. It's very early but addresses finding the right tool among many. |

### 🤖 AI Agents / Workflows

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | Python | n/a (+2976) | A computer-use agent for desktop, browser and terminal on isolated machines. It has the largest daily gain in today's list. |
| [google-research/harness2](https://github.com/google-research/harness2) | Python | n/a (+839) | The data includes no description, so I can't say what it does beyond what the name suggests. Read the README before judging the momentum. |
| [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | TypeScript | n/a (+821) | A harness for penetration testing. Its "#1" claim is marketing; use it only on systems you're authorized to test. |
| [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | Go | 50,464 | A self-hosted, model-agnostic autonomous pentest system with evidence-backed findings. It's a community continuation under AGPL-3.0, so check provenance and license first. |
| [n8n-io/nod](https://github.com/n8n-io/nod) | TypeScript | 7,939 | A personal agent with its own computer that handles chores on real websites and asks before acting. It runs locally with your choice of model. |
| [google/skills](https://github.com/google/skills) | Python | n/a (+430) | Agent skills for Google products and technologies. Useful if your agents write code against Google's stack. |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | Python | n/a (+539) | A catalog of 3,913+ skills for Claude Code, Codex, Cursor and Gemini CLI. Review individual skills before installing, since volume says nothing about quality. |
| [goodnight000/api-anything](https://github.com/goodnight000/api-anything) | TypeScript | 4,649 | Turns a website into an agent-callable API by learning from its frontend. It claims to repair itself when the site changes. |

### 📦 AI Applications

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [google/GNM](https://github.com/google/GNM) | Python | n/a (+1059) | Parametric human models and perception stacks, starting with the head. It's a foundation for avatar and tracking work. |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | TypeScript | 11,187 (+1287) | Launch films and motion design generated from code by your coding agent. It appears in both Trending and topic search. |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Python | n/a (+1255) | A skill that gives agents UI/UX design guidance. Its daily gain shows demand for better-looking agent output. |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | Rust | n/a (+648) | A local-first meeting notepad with no bot, local SQLite storage and your own API key. It's an open alternative to Granola. |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Python | n/a (+744) | A personal trading agent. Treat it as research code, not something to trust with real money. |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Python | 18,581 | 41 FFmpeg tools with a machine-readable contract and an MCP server. It gives coding agents local video editing with no API keys. |
| [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) | Python | n/a (+858) | Real-time face swap from a single image. It's already well known and carries obvious impersonation risk. |

### 🔍 RAG / Knowledge

| Project | Lang | Stars (total / today) | Summary |
| :--- | :--- | ---: | :--- |
| [StanislavV01/pdfctx](https://github.com/StanislavV01/pdfctx) | Python | 1,157 | Document retrieval with no LLM at indexing and about 50 ms search. It runs as a local MCP server. |
| [mirabase/mirabase](https://github.com/mirabase/mirabase) | TypeScript | 1,265 | Compiles files, knowledge and memory into one cited, token-budgeted context pack per task. It's shared across Claude Code, Codex, Cursor and MCP clients. |
| [gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) | Rust | 1,823 | Turns text, documents and media into a schema-grounded ontology with provenance. It suits teams that need traceable structured knowledge. |
| [crow-hq/llm-wiki-v2](https://github.com/crow-hq/llm-wiki-v2) | Python | 365 | A linked-Markdown wiki where a small classifier decides filing and the LLM only writes. It reports 63% fewer filing tokens. |

No project here is clearly centered on model weights or training, so the LLMs / Training table is omitted.

## 3. Trend Signal Analysis

**Agents that operate real computers and devices** are a strong theme. [NOCA](https://github.com/NVIDIA/NOCA) leads today's gains, while topic search shows desktop voice agents ([freefall](https://github.com/walidboulanouar/freefall), [opensky](https://github.com/saadkamal/opensky)) and phone control ([pinky](https://github.com/DIYgod/pinky), [esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)).

**Skills are spreading as a packaging format**, from vendor catalogs to design and motion work. A related pattern is **media produced as code**: agents generate video and 3D through programmable engines, such as [cinetic](https://github.com/Leonxlnx/cinetic) and [sculta](https://github.com/wrong-nebula/sculta), instead of calling generative video models.

**Rust** recurs in agent-facing tools, including [jcode](https://github.com/1jehuang/jcode) and [solidcraft](https://github.com/tangency-labs/solidcraft). This data can't show whether any of these directions is appearing for the first time.

**Industry connections are inferred from repo descriptions only.** Several projects position themselves against OpenAI Skydive, OpenAI dots, Claude Duet or Grok Bot, which suggests vendor personal-agent products are prompting open alternatives. Others name newer models such as Qwen4 and DeepSeek v4.1. I haven't confirmed any release timing.

## 4. Community Hot Spots

- **Sandboxed computer use:** try [NOCA](https://github.com/NVIDIA/NOCA) on a disposable VM and measure its reliability on your own workflows.
- **Hybrid code review:** compare [open-code-review](https://github.com/alibaba/open-code-review) with your current review bot on past pull requests.
- **Agent cost control:** evaluate [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) against a baseline of tokens used and tasks completed.
- **LLM-free indexing:** benchmark [pdfctx](https://github.com/StanislavV01/pdfctx) on your own documents before relying on its reported accuracy.
- **Skill supply-chain hygiene:** pin and review third-party skills from catalogs like [agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills), because they can steer what your agent executes.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*