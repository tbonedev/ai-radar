# Hugging Face Trending Models Digest 2026-11-29

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-11-29 15:58 UTC

---

# Hugging Face Trending Models Digest — 2026-11-29

## Today's Highlights

Thinking Machines' **Inkling-2-Mini** dominates the board. The base model has 6,692 likes, and at least seven derivatives (GGUF, uncensored, abliterated, mixed-precision and Strata builds) appear in the top 30. Alibaba's **Qwen3.8-27B** leads in raw attention with 22,027 likes and 5,507,087 downloads, and it has its own wave of fine-tunes and quantizations. Lightricks' **LTX-2.5** (13,918 likes) and Meta's **SAM 3** (8,471 likes) show strong demand for open video and segmentation models. Chinese labs (inclusionAI, Baidu) and regional players (GigaChat, KRAFTON) also shipped new MoE releases.

## Trending Models

### 🧠 Language Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 6,692 | 211,843 | Multimodal image-text-to-text conversational model built on the new `inkling2_loop` architecture. It anchors the most active derivative ecosystem this week. |
| [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Qwen | 22,027 | 5,507,087 | 27B image-text-to-text model in the Qwen3.5-family architecture. It has the most likes and the most downloads of any model in the list. |
| [baidu/ERNIE-5.5-Flash-Preview](https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview) | baidu | 435 | 4,711 | Preview of Baidu's fast MoE text model in the ERNIE 5.5 line. It is trending as an early look at Baidu's next-generation open release. |
| [ai-sage/GigaChat4-708B-A41B](https://huggingface.co/ai-sage/GigaChat4-708B-A41B) | ai-sage | 152 | 889 | Very large MoE instruct model with 708B total and 41B active parameters, shipped in FP8. It stands out as a rare open frontier-scale release from outside the US and China. |
| [inclusionAI/Ling-3.2-air](https://huggingface.co/inclusionAI/Ling-3.2-air) | inclusionAI | 338 | 3,077 | MIT-licensed MoE vision-language model with published eval results. Its permissive license and benchmark data are driving interest. |
| [inclusionAI/LingSante-3.1-flash](https://huggingface.co/inclusionAI/LingSante-3.1-flash) | inclusionAI | 286 | 2,813 | Hybrid-architecture (`bailing_hybrid`) conversational text model. It is the latest efficiency-focused variant from the Ling family. |
| [KRAFTON/Raon-1-mini](https://huggingface.co/KRAFTON/Raon-1-mini) | KRAFTON | 233 | 2,243 | Compact text-generation model from the game publisher KRAFTON. It is trending as a notable open entry from a non-traditional AI lab. |
| [SulphurAI/Sulphur-3](https://huggingface.co/SulphurAI/Sulphur-3) | SulphurAI | 1,483 | 888,085 | Community fine-tune of MiniMaxAI/MiniMax-H3 under a custom license. Its 888,085 downloads show strong demand for MiniMax-H3 derivatives. |

### 🎨 Multimodal & Generation

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 13,918 | 3,063,511 | Open video model covering image-to-video, text-to-video and video-to-video. It has the second-highest likes in the list and over 3M downloads. |
| [black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) | black-forest-labs | 4,871 | 827,872 | ComfyUI-ready single-file FLUX.3 Klein for image generation and editing. Its drop-in workflow packaging drives the downloads. |
| [facebook/sam3](https://huggingface.co/facebook/sam3) | facebook | 8,471 | 1,675,720 | Meta's Segment Anything 3 with video support for mask generation. It has more than 1.6M downloads. |
| [facebook/sam-3d-body-dinov3](https://huggingface.co/facebook/sam-3d-body-dinov3) | facebook | 2,250 | 22,652 | 3D human mesh recovery and pose estimation model built on a DINOv3 backbone. It extends the SAM family into 3D body understanding. |
| [apple/DepthPro2](https://huggingface.co/apple/DepthPro2) | apple | 1,401 | 0 | Monocular metric and video depth estimation model from Apple. Its 1,401 likes came before any downloads were recorded. |
| [higurashi-ai/Haru-4B](https://huggingface.co/higurashi-ai/Haru-4B) | higurashi-ai | 1,185 | 11,803 | 4B full-duplex speech-to-speech model. It is trending as a compact, real-time conversational voice option. |
| [inworld/voice-isolator](https://huggingface.co/inworld/voice-isolator) | inworld | 1,062 | 25,148 | Audio-to-audio speech enhancement and denoising model. It addresses a common need for voice-pipeline preprocessing. |
| [chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized](https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized) | chatrlabs | 1,114 | 677,672 | Quantized, uncensored build of Qwen-Image 2.1 in diffusers, safetensors and GGUF formats. Its 677,672 downloads reflect demand for local image generation. |
| [sand-ai/MAGI-2-preview](https://huggingface.co/sand-ai/MAGI-2-preview) | sand-ai | 430 | 0 | Preview of a text/image-to-video model that also lists text-to-audio-video among its tags. It is trending for joint audio-video generation. |
| [nvidia/Nemotron-Labs-Image-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B) | nvidia | 404 | 2,331 | 30B-total, 3B-active text-to-image model on the `nemotron_h` architecture. It is notable as an MoE approach to image generation from NVIDIA. |
| [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) | kandinskylab | 343 | 1,744 | Diffusers-based image super-resolution model. It is the latest Kandinsky entry for upscaling work. |
| [inclusionAI/Ming-Image-0.2-Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) | inclusionAI | 252 | 923 | MoE text-to-image model aimed at design use cases. It adds image generation to inclusionAI's Ling/Ming lineup. |

### 🔧 Specialized Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [llamaindex/OCRia-nano-1](https://huggingface.co/llamaindex/OCRia-nano-1) | llamaindex | 427 | 12,632 | Small ONNX OCR model that converts PDFs to Markdown for the LiteParse pipeline. It is trending as a lightweight document-parsing option for RAG workflows. |
| [harness-hub/Qwen3.8-27B-pi-adapted](https://huggingface.co/harness-hub/Qwen3.8-27B-pi-adapted) | harness-hub | 1,230 | 4,726 | PEFT adapter for Qwen3.8-27B trained with GRPO (async-GRPO via TRL), adapted for the `pi` agent harness. Its 1,230 likes against 4,726 downloads show strong interest in agent-specific RL tuning. |

### 📦 Fine-tunes & Quantizations

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) | unsloth | 1,720 | 3,926,671 | Unsloth's GGUF build of Inkling-2-Mini (MoE, multimodal). It has the highest download count in the list at 3,926,671. |
| [prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) | prism-ml | 796 | 554,366 | Ternary, 2-bit GGUF of a 27B model for llama.cpp. Its 554,366 downloads show strong appetite for extreme compression. |
| [AtomicChat/Inkling-2-Mini-Uncensored-GGUF](https://huggingface.co/AtomicChat/Inkling-2-Mini-Uncensored-GGUF) | AtomicChat | 1,123 | 1,470,331 | LoRA-based uncensored GGUF of Inkling-2-Mini. It passed 1.4M downloads within days of the base release. |
| [DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF](https://huggingface.co/DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF) | DavidAU | 4,525 | 1,976,924 | Heavily merged, uncensored, coding-oriented Qwen3.8-27B GGUF with MTP support. It has the highest likes of any community fine-tune in the list. |
| [ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF) | ISTA-DASLab | 389 | 139,677 | Research mixed-precision GGUF quantization of Inkling-2-Mini using GSQ and RCO. It is a quantization-quality study as much as a release. |
| [orcarouter/Inkling-2-Mini-abliterated-GGUF](https://huggingface.co/orcarouter/Inkling-2-Mini-abliterated-GGUF) | orcarouter | 387 | 25,915 | Abliterated (refusal-removed) GGUF of Inkling-2-Mini for local use. It is one of several uncensoring approaches applied to the model this week. |
| [strata-engine/Inkling-2-Mini-Strata](https://huggingface.co/strata-engine/Inkling-2-Mini-Strata) | strata-engine | 363 | 5,571 | Quantized MoE build of Inkling-2-Mini using the Strata engine, kept in the native `inkling2_loop` format. It offers an alternative to GGUF for running the model. |
| [nari-labs/Qwen3.8-27B-NariQ-GGUF](https://huggingface.co/nari-labs/Qwen3.8-27B-NariQ-GGUF) | nari-labs | 291 | 43,939 | NariQ-quantized GGUF of Qwen3.8-27B tagged for coding agents. It targets local agentic coding on consumer hardware. |

## Ecosystem Signal

Two families dominate. **Inkling-2-Mini** has seven derivatives on the chart. They include Unsloth's GGUF at 3.9M downloads, uncensored and abliterated variants, and research quantizations (GSQ-RCO, Strata). **Qwen3.8-27B** is the other, with the largest likes and downloads plus several agent-focused derivatives (NariQ, pi-adapted, DavidAU's coder merge). Open weights clearly lead, and nearly every entry is downloadable. The few access limits are custom licenses such as Sulphur-3's and preview-stage releases.

The 27B dense size and small MoE models look like the sweet spot for local deployment. Uncensored and abliterated variants take a large share of downloads, which suggests demand for unrestricted local models. Ternary 2-bit and mixed-precision quantization are moving from research into mainstream releases. Video and segmentation are strong outside text, with LTX-2.5 and SAM 3. Chinese labs (inclusionAI, Baidu, Qwen) account for many of the new MoE releases.

## Worth Exploring

1. **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)** — Its new `inkling2_loop` architecture has produced the largest derivative ecosystem this week. Study it with the [Unsloth GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) for local runs.
2. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — It is a leading open video model that handles several modes in one checkpoint. At 13,918 likes and 3M+ downloads, it is the most validated choice for local video generation.
3. **[ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF)** — It is a good case study in mixed-precision quantization. Compare it with the Unsloth build for quality and size trade-offs.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*