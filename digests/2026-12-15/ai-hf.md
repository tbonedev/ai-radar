# Hugging Face Trending Models Digest 2026-12-15

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-15 03:07 UTC

---

# Hugging Face Trending Models Digest — 2026-12-15

## 1. Today's Highlights

Qwen4-35B-A3B dominates the board: the official release leads with 9,648 likes. More than a dozen community quantizations, abliterations and fine-tunes sit alongside it. Lightricks' LTX-2.5 draws the most likes of any model today (15,631) and has 3.26M downloads. DeepSeek-V4.1-Flash-1214 and Thinking Machines' Inkling-2-Mini are the other major open-weight language/multimodal releases. Creative-media models are also active: Ideogram 4.6, ACE-Music V1 Flash, Google's Magenta RealTime 3 and Vidu-S3.

## 2. Trending Models

### 🧠 Language Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 9,648 | 313,071 | Apache-2.0 multimodal MoE (35B total, ~3B active as the name suggests) that accepts image and text input. It is the base for most of today's derivative models and has the highest like count among the language models. |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 2,125 | 0 | Flash-tier image-text-to-text release in the DeepSeek V4.1 line. It has 2,125 likes but 0 recorded downloads, so the interest comes from the announcement and not yet from usage. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,439 | 486,022 | Conversational multimodal MoE on the `inkling2_loop` architecture. It has 486,022 downloads, which is strong adoption for a new lab. |
| [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | thinkingmachines | 375 | 4,565 | Base (pre-trained) checkpoint of Inkling-2-Mini. It is aimed at researchers who want to fine-tune from a raw model. |
| [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) | Amazon-FMR | 3,169 | 54,345 | Conversational text-generation model from Amazon's foundation-model research group. It has 3,169 likes, which is notable for a first appearance. |
| [Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B) | Nanbeige | 1,515 | 12,974 | Compact 3B LLM suited to on-device use. Its 1,515 likes are high for its download count. |
| [BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base) | BILGEM-AI | 481 | 4,685 | 9B base model built on the Qwen3 architecture by Turkey's BİLGEM. It adds regional-language coverage to the open-model landscape. |
| [Cloudflare/clef-2](https://huggingface.co/Cloudflare/clef-2) | Cloudflare | 334 | 1,537 | Qwen4-MoE-based image-text-to-text model from Cloudflare. It signals infrastructure vendors training models for their own platforms. |
| [ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) | ukisai | 497 | 3,300 | Qwen4-35B-A3B variant distributed as transformers safetensors. It has modest adoption so far (3,300 downloads). |

### 🎨 Multimodal & Generation

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 15,631 | 3,258,686 | Open video model covering image-to-video, text-to-video and video-to-video. It has the most likes of any model today and over 3.2M downloads. |
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 1,114 | 7,358 | Developer release of Ideogram's image model, with image-editing and text-to-image support in diffusers. It is the first open Ideogram weights listed here. |
| [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 933 | 352,488 | Single-file ComfyUI packaging of Ideogram 4.6 dev. It has about 48x the downloads of the diffusers version (352,488 vs 7,358), which shows that ComfyUI users drive adoption. |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 743 | 5,367 | Fast song-generation model. It is a low-latency variant of the ACE-Music line. |
| [google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3) | google | 519 | 17,995 | Real-time music generation model shipped in tflite format. It supports text-to-audio and audio-to-audio and links to arXiv:2508.04651. |
| [GensPI/Vidu-S3](https://huggingface.co/GensPI/Vidu-S3) | GensPI | 710 | 0 | Avatar and video-editing model with video-to-video support. It has no recorded downloads yet. |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 3,304 | 41,802 | Vision-language model, built on the `deepseek_vl_v2` architecture, that generates SVG graphics. It has 3,304 likes. |
| [facebook/grog3d](https://huggingface.co/facebook/grog3d) | facebook | 328 | 674 | Sparse-view 3D scene reconstruction (image-to-3D). It is an early release with low downloads. |

### 🔧 Specialized Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | CohereLabs | 1,035 | 29,947 | Second-generation speech recognition model from Cohere. It is a rare ASR release among today's mostly generative entries. |
| [SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B) | SteelmanLabs | 370 | 1,250 | 0.8B vision-language-action model for computer-use and browser-use GUI agents. At that size it is light enough for local agent experiments. |
| [facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base) | facebook | 430 | 41,037 | Base model for brain decoding from EEG and fMRI. It is a research release outside mainstream NLP and vision. |
| [weightspacelabs/theta-3B](https://huggingface.co/weightspacelabs/theta-3B) | weightspacelabs | 477 | 4,242 | 3B foundation model tagged for model embedding. Its pipeline is "other", so the exact use is unclear from the metadata. |

### 📦 Fine-tunes & Quantizations

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 3,893 | 30,442,817 | Unsloth's GGUF build of Qwen4-35B-A3B. It has the most downloads on the list at 30.4M. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 3,645 | 11,152,849 | Uncensored GGUF of Qwen4-35B-A3B for llama.cpp. It has 11.2M downloads. |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 1,218 | 6,274,954 | Abliterated (refusal-removed) UD-quantized GGUF. It has 6.3M downloads. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,185 | 4,500,767 | Mixed-precision GGUF using the GSQ and RCO quantization methods. It comes from an academic lab. |
| [jesdga/Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt) | jesdga | 812 | 4,030,911 | Community fine-tune of Qwen4-35B-A3B. It has 4.0M downloads. |
| [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | strata-engine | 1,063 | 1,922,010 | Strata-branded GGUF MoE variant of Qwen4. It has 1.9M downloads. |
| [sergiogmn/Qwen4-35B-A3B-Cyber-GGUF](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF) | sergiogmn | 529 | 1,071,201 | Cyber-focused imatrix GGUF using GSQ. It has 1.07M downloads. |
| [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) | orcarouter | 1,658 | 447,540 | Abliterated GGUF for local llama.cpp use. It has 1,658 likes. |
| [shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB](https://huggingface.co/shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB) | shinmegamiboson | 336 | 101,865 | Trellis-style 3.5-bit quantization that shrinks the model to 10.6GB. That size fits consumer GPUs. |

## 3. Ecosystem Signal

Qwen4-35B-A3B is the day's gravity well. 13 of the 30 trending entries (the official model, Cloudflare's clef-2 and ukisai's Swift variant, plus ten GGUF and fine-tune derivatives) are built on it. The GGUF builds alone account for over 60M downloads. Quantization activity is intense and varied: standard GGUF (unsloth), mixed-precision schemes (GSQ-RCO), trellis quantization and imatrix builds. Uncensored and abliterated variants (AtomicChat, SC117, orcarouter) collect millions of downloads, so there is clear demand for refusal-free local models.

The leading models are open-weight. Qwen4 is Apache-2.0, and DeepSeek, Thinking Machines, Amazon, Cloudflare and Baidu are all publishing weights. Video (LTX-2.5) and image (Ideogram 4.6) generation are also open, and Ideogram's ComfyUI packaging shows that distribution format drives uptake. Small specialized models such as the 0.8B Dexter agent and the 3B Nanbeige suggest growing interest in efficient on-device use.

## 4. Worth Exploring

1. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)** — The reference model for the ecosystem. An Apache-2.0 MoE with about 3B active parameters makes it the best starting point for local multimodal work, and the many quantizations let you pick a size for your hardware.
2. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — It has the most likes of the day and covers text-, image- and video-to-video in one open model. It is worth testing for anyone building video pipelines.
3. **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)** — A new lab's multimodal MoE with real adoption (486,022 downloads) and a published base checkpoint. Its `inkling2_loop` architecture is worth studying.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*