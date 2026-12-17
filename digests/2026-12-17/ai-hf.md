# Hugging Face Trending Models Digest 2026-12-17

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-17 13:57 UTC

---

# Hugging Face Trending Models Digest — 2026-12-17

## Today's Highlights

Alibaba's **Qwen4-35B-A3B** dominates the board. The official release has 10,294 likes, and about a dozen community derivatives sit beside it: GGUF quantizations, uncensored and abliterated variants, and a coding distillation. **DeepSeek-V4.1-Flash-1214** follows the same pattern, with quantizations and uncensored forks appearing within days. Lightricks' **LTX-2.5** leads multimodal with 16,040 likes, the highest on the list. Meta's **SAM 3** (8,915 likes) and Thinking Machines' **Inkling-2-Mini** (4,569 likes) are the other notable launches.

## Trending Models

### 🧠 Language Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 3,451 | 66,827 | Image-text-to-text "Flash" model in the DeepSeek V4.1 line. It is trending because it has already produced several quantized and uncensored derivatives. |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 10,294 | 378,565 | Apache-2.0 mixture-of-experts model with a 35B total and 3B active parameter design, and image-text input. It is the base for most of today's community derivatives. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,569 | 533,226 | Conversational image-text model with a custom `inkling2_loop` architecture. It draws strong interest for a first-party release from a newer lab. |
| [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | thinkingmachines | 510 | 8,236 | Base (pretrained) checkpoint of Inkling-2-Mini, an MoE model. It is aimed at researchers who want to fine-tune from the raw weights. |
| [Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B) | Nanbeige | 1,668 | 18,506 | Compact 3B text-generation LLM. It has strong likes for its size, which suggests interest in small on-device models. |
| [BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base) | BILGEM-AI | 624 | 7,510 | 9B base model on the Qwen3 architecture from Türkiye's BİLGEM. It is notable as a national-institute open model. |
| [Cloudflare/clef-2](https://huggingface.co/Cloudflare/clef-2) | Cloudflare | 487 | 3,436 | Image-text-to-text model built on the `qwen4_moe` architecture. It is a rare model release from an infrastructure provider. |
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 338 | 90,204 | Ternary-weight GGUF model that fits in about 6 GB and supports tool use. Its downloads are high relative to its likes, which suggests it is being used for local deployment. |

### 🎨 Multimodal & Generation

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 16,040 | 3,390,345 | Open video model covering image-to-video, text-to-video and video-to-video. It has the most likes on the list. |
| [facebook/sam3](https://huggingface.co/facebook/sam3) | facebook | 8,915 | 1,139,636 | Meta's Segment Anything 3, a mask-generation model with video support. Its 1.1M downloads show it is already in broad use. |
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 1,326 | 9,175 | Open "dev" weights of Ideogram's image generation and editing model. It matters because Ideogram previously offered its models only through a hosted service. |
| [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 1,176 | 431,816 | Single-file ComfyUI packaging of Ideogram 4.6 dev. It has about 47x the downloads of the original repo, so the ComfyUI workflow is clearly the main way people use it. |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 1,037 | 9,008 | Text-to-audio model for full song generation. It is trending as an open-weight music generator. |
| [fishaudio/realtime1-mini-thinker](https://huggingface.co/fishaudio/realtime1-mini-thinker) | fishaudio | 300 | 1,418 | Audio-to-text model for realtime voice agents. It targets low-latency conversational use. |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 3,462 | 49,907 | Baidu's image-to-text model for SVG generation, built on the DeepSeek-VL2 architecture. Its likes are high compared with its downloads, which suggests it is being bookmarked more than deployed. |

### 🔧 Specialized Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | CohereLabs | 1,163 | 40,276 | Second-generation speech recognition model from Cohere. It is a rare ASR release from a lab known mainly for text models. |
| [SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B) | SteelmanLabs | 588 | 3,645 | Sub-1B vision-language-action model for computer-use and browser-use agents. It is trending because of the small size of a GUI agent. |
| [Sandflow/dust-research-v1-9b](https://huggingface.co/Sandflow/dust-research-v1-9b) | Sandflow | 237 | 1,089 | 9B research-oriented model on the `qwen3_5` base, tagged for image-to-3D. It is early, with limited adoption so far. |

### 📦 Fine-tunes & Quantizations

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,190 | 34,959,868 | Unsloth's GGUF build of Qwen4-35B-A3B. It has the most downloads on the list by a wide margin, at about 35M. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 4,127 | 13,846,172 | Uncensored GGUF of Qwen4-35B-A3B. It has nearly as many likes as the unsloth build, and demand for uncensored variants is clearly high. |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 1,445 | 7,815,924 | Abliterated GGUF that removes refusal behavior through weight edits. It has 7.8M downloads, which is high for an individual contributor. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,405 | 5,480,647 | Research-lab mixed-precision GGUF using the GSQ and RCO quantization methods. It is trending as an academic alternative to the usual community quants. |
| [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | strata-engine | 1,210 | 2,238,992 | MoE GGUF variant of Qwen4-35B-A3B from the Strata project. It has 2.2M downloads. |
| [unsloth/DeepSeek-V4.1-Flash-1214-GGUF](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF) | unsloth | 352 | 1,021,422 | GGUF quantization of DeepSeek-V4.1-Flash-1214. It passed 1M downloads within days of the base release. |
| [ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-GSQ-RCO-GGUF) | ukisai | 317 | 365,086 | GSQ-RCO GGUF quantization of the Swift fine-tune of Qwen4. It stacks two community layers: fine-tune and quantization. |
| [banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF](https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF) | banyohavlusu23 | 393 | 285,698 | Qwen4 GGUF distilled for coding from outputs of Fable 5. It shows continued interest in distilling frontier proprietary models into open weights. |
| [AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF](https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF) | AtomicChat | 452 | 269,389 | Uncensored GSQ-RCO GGUF of DeepSeek-V4.1-Flash. It brings the Qwen-style uncensored treatment to DeepSeek. |
| [shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB](https://huggingface.co/shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB) | shinmegamiboson | 467 | 119,805 | 3.5-bit trellis quantization that shrinks Qwen4-35B-A3B to 10.6 GB. It targets 12–16 GB consumer GPUs. |
| [ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) | ukisai | 643 | 5,602 | Full-precision fine-tune of Qwen4-35B-A3B. It is the parent of the Swift GGUF listed above. |
| [OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored](https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored) | OpenUncensored | 520 | 5,347 | Uncensored safetensors fine-tune of DeepSeek-V4.1-Flash-1214. It is the full-weight source for the uncensored GGUFs. |

## Ecosystem Signal

Qwen4 is the dominant family. Fourteen of the 30 entries are Qwen4 or Qwen4-derived, and the official 35B-A3B release is among the most-liked models on the list. The family now has a full community pipeline of GGUFs, abliterations, distillations and custom quants. DeepSeek V4.1 Flash is the second family with a visible derivative layer, and it is following the same path a few days behind.

Open weights hold the strongest position. Apache-2.0 licensing, MoE designs with about 3B active parameters, and 10–35 GB quantizations put frontier-class capability on consumer hardware. Uncensored and abliterated variants account for a large share of downloads, so users are showing a clear preference for removing refusals.

Quantization is now a research area in its own right. GSQ-RCO and trellis-based methods compete with the established unsloth builds. Distilling a proprietary model (Fable 5) into open weights is a notable trend. New entrants such as Thinking Machines, Cloudflare and Cohere's ASR model show that more labs are releasing open weights.

## Worth Exploring

1. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**: This is the reference model for the biggest ecosystem on the board. Its Apache-2.0 license and 3B active parameters make it practical to run, and it is the base for most of the community variants.
2. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**: It is the most-liked model today and covers several video tasks in one open checkpoint. It is worth testing as an open alternative to hosted video generation.
3. **[shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB](https://huggingface.co/shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB)**: This is useful for studying how trellis quantization performs at low bit-widths. It is also the quickest way to run a 35B MoE on a single consumer GPU.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*