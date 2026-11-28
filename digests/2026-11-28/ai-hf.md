# Hugging Face Trending Models Digest 2026-11-28

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-11-28 15:56 UTC

---

# Hugging Face Trending Models Digest — 2026-11-28

## Today's Highlights

Qwen3.8-27B (21,962 likes, 5.6M downloads) leads the open-weight text side, and its derivatives (GGUF quants, adapters, uncensored fine-tunes) appear throughout the list. Thinking Machines' Inkling-2-Mini (6,548 likes) has an unusually large derivative ecosystem: at least six community quantizations and abliterated variants are trending. On the generation side, Lightricks' LTX-2.5 (13,789 likes) and Meta's SAM 3 (8,403 likes) draw the most attention. Apple's DepthPro2 and Meta's SAM 3D Body also made the list.

## Trending Models

### 🧠 Language Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Qwen | 21,962 | 5,595,700 | A 27B multimodal image-text-to-text model in the qwen3_5 architecture family. It is the most-liked model today and the base for several trending derivatives. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 6,548 | 177,012 | A multimodal conversational MoE-style model using the new inkling2_loop architecture. It is trending as the parent of a large community derivative family. |
| [baidu/ERNIE-5.5-Flash-Preview](https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview) | baidu | 399 | 3,585 | A preview of Baidu's fast ERNIE 5.5 MoE text-generation model. It signals the ERNIE 5.5 line is approaching wider release. |
| [ai-sage/GigaChat4-708B-A41B](https://huggingface.co/ai-sage/GigaChat4-708B-A41B) | ai-sage | 128 | 644 | A 708B-parameter MoE with 41B active parameters, released in FP8 instruct form. It stands out as one of the largest open models on the list. |
| [ai-sage/GigaChat4-37B-A4B](https://huggingface.co/ai-sage/GigaChat4-37B-A4B) | ai-sage | 108 | 815 | A compact FP8 MoE sibling with 37B total and 4B active parameters. It gives the GigaChat4 family a lighter, easier-to-run option. |
| [inclusionAI/Ling-3.2-air](https://huggingface.co/inclusionAI/Ling-3.2-air) | inclusionAI | 310 | 2,797 | An MIT-licensed vision-language MoE (bailing_moe_v3_vl) with published eval results. The permissive license is a notable draw. |
| [sensenova/SenseNova-Loop-9B](https://huggingface.co/sensenova/SenseNova-Loop-9B) | sensenova | 823 | 4,591 | A 9B multimodal model in the new sensenova_loop architecture. It is a small, approachable entry from SenseTime's ecosystem. |

### 🎨 Multimodal & Generation

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 13,789 | 3,088,512 | An open video model covering image-to-video, text-to-video and video-to-video. It has the second-highest likes on the list and over 3M downloads. |
| [facebook/sam3](https://huggingface.co/facebook/sam3) | facebook | 8,403 | 1,710,912 | Meta's Segment Anything 3 for mask generation, with video support. It is a widely adopted segmentation backbone at 1.7M downloads. |
| [black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) | black-forest-labs | 4,807 | 830,099 | A ComfyUI-ready single-file FLUX.3 Klein build for image generation and editing. Its drop-in workflow packaging helps its download count. |
| [facebook/sam-3d-body-dinov3](https://huggingface.co/facebook/sam-3d-body-dinov3) | facebook | 2,192 | 22,313 | A 3D human mesh recovery and pose estimation model built on DINOv3. It extends the SAM line into 3D body understanding. |
| [apple/DepthPro2](https://huggingface.co/apple/DepthPro2) | apple | 1,372 | 0 | Apple's second-generation metric monocular depth model, now with video depth. It has strong likes despite no recorded downloads yet. |
| [inworld/voice-isolator](https://huggingface.co/inworld/voice-isolator) | inworld | 1,023 | 22,810 | An audio-to-audio model for speech isolation and denoising. It is a rare audio entry on a list dominated by vision and text. |
| [sand-ai/MAGI-2-preview](https://huggingface.co/sand-ai/MAGI-2-preview) | sand-ai | 387 | 0 | A preview of a text/image-to-video model that also generates audio. Interest is high even though downloads are not yet recorded. |
| [Lakonik/pi-H3](https://huggingface.co/Lakonik/pi-H3) | Lakonik | 375 | 110,842 | A distilled flow-matching model for joint text-to-audio-video generation. Its 110K downloads suggest it is a fast, practical option. |
| [nvidia/Nemotron-Labs-Image-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B) | nvidia | 355 | 2,042 | A 30B-total, 3B-active text-to-image model built on the nemotron_h architecture. It is an unusual hybrid-LLM approach to image generation. |
| [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) | kandinskylab | 230 | 974 | A diffusers-based image super-resolution model. It is a practical upscaling release from the Kandinsky team. |

### 🔧 Specialized Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [llamaindex/OCRia-nano-1](https://huggingface.co/llamaindex/OCRia-nano-1) | llamaindex | 381 | 9,982 | A small ONNX OCR model that converts PDFs to Markdown, built for the LiteParse pipeline. It targets document-ingestion workflows for RAG. |

### 📦 Fine-tunes & Quantizations

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) | unsloth | 1,646 | 3,621,301 | The official-quality GGUF release of Inkling-2-Mini, with the most downloads of any Inkling variant. It is the default way to run the model locally. |
| [SulphurAI/Sulphur-3](https://huggingface.co/SulphurAI/Sulphur-3) | SulphurAI | 1,414 | 759,937 | A fine-tune of MiniMaxAI/MiniMax-H3 under a custom license. It brings community attention to the MiniMax-H3 base. |
| [prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) | prism-ml | 680 | 473,980 | A 2-bit ternary GGUF of a 27B model for llama.cpp. It shows extreme compression reaching mainstream use. |
| [AtomicChat/Inkling-2-Mini-Uncensored-GGUF](https://huggingface.co/AtomicChat/Inkling-2-Mini-Uncensored-GGUF) | AtomicChat | 1,063 | 1,297,386 | An uncensored, LoRA-based GGUF of Inkling-2-Mini. It drew 1.3M downloads. |
| [ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF) | ISTA-DASLab | 320 | 97,896 | A mixed-precision GGUF using the GSQ and RCO quantization methods. It is a research-lab approach to quality-preserving compression. |
| [strata-engine/Inkling-2-Mini-Strata](https://huggingface.co/strata-engine/Inkling-2-Mini-Strata) | strata-engine | 321 | 5,018 | A Strata-engine quantized MoE build of Inkling-2-Mini. It targets efficient inference of the MoE layers. |
| [orcarouter/Inkling-2-Mini-abliterated-GGUF](https://huggingface.co/orcarouter/Inkling-2-Mini-abliterated-GGUF) | orcarouter | 353 | 22,971 | An abliterated (refusal-removed) GGUF of Inkling-2-Mini for local use. It is one of several uncensored variants of this model. |
| [nari-labs/Qwen3.8-27B-NariQ-GGUF](https://huggingface.co/nari-labs/Qwen3.8-27B-NariQ-GGUF) | nari-labs | 255 | 39,569 | A NariQ-quantized GGUF of Qwen3.8-27B aimed at coding agents. It makes the model practical on consumer hardware. |
| [chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized](https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized) | chatrlabs | 1,071 | 636,548 | An uncensored, quantized Qwen-Image 2.1 in diffusers, safetensors and GGUF formats. It brings a lighter image model to local setups. |
| [harness-hub/Qwen3.8-27B-pi-adapted](https://huggingface.co/harness-hub/Qwen3.8-27B-pi-adapted) | harness-hub | 1,201 | 4,528 | A PEFT adapter for Qwen3.8-27B trained with async GRPO to suit the pi agent harness. It has high likes relative to its downloads. |
| [DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF](https://huggingface.co/DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF) | DavidAU | 4,482 | 1,956,180 | An uncensored, coding-oriented merge-style fine-tune of Qwen3.8-27B in GGUF. It has nearly 2M downloads. |
| [Sentinel7/h3](https://huggingface.co/Sentinel7/h3) | Sentinel7 | 2,292 | 0 | A repo with almost no metadata, tagged not-for-all-audiences, with no recorded downloads. Its likes are high for a model with no documentation, so treat it with caution. |

## Ecosystem Signal

Two base models dominate. Qwen3.8-27B and Inkling-2-Mini together account for roughly half of the entries, directly or through derivatives. Qwen3.8-27B has the larger reach, with 21,962 likes and 5.6M downloads. Inkling-2-Mini shows the more intense community response, with at least six quantization and abliteration variants within days of release.

Most of the activity is in the open-weight ecosystem. Quantization is the main area of work: ternary 2-bit GGUF (Bonsai), mixed-precision GSQ/RCO and custom schemes like NariQ and Strata. Uncensored and abliterated variants draw heavy downloads, with DavidAU's Qwen3.8 merge at nearly 2M. Agent-harness adaptation appears too, with a GRPO adapter tuned for pi.

In generation, open video (LTX-2.5, MAGI-2, pi-H3) now includes joint audio-video output. Segmentation and depth (SAM 3, DepthPro2) continue to attract attention. Several repos show high likes with zero downloads (DepthPro2, Sentinel7/h3), so those likes may reflect hype or gated access rather than real use.

## Worth Exploring

1. **[Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)**: The most-liked and one of the most-downloaded models today. Its 27B size fits a single high-end GPU, and its many derivatives let you compare quantizations and adapters against the base.
2. **[ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF)**: Worth studying if you care about quantization. A research lab's mixed-precision approach, set beside unsloth's baseline GGUF, makes a useful quality-versus-size comparison.
3. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**: An open video model covering text, image and video inputs, with 3M+ downloads. It is the strongest candidate for local video workflows today.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*