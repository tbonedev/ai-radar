# Hugging Face Trending Models Digest 2026-12-07

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-06 16:06 UTC

---

# Hugging Face Trending Models Digest — 2026-12-07

## 1. Today's Highlights

Alibaba's Qwen family dominates the board. Qwen4-35B-A3B, a multimodal MoE under Apache-2.0, has led a wave of derivatives: GGUF builds, FP8, uncensored and abliterated variants, and even looped-transformer experiments. Qwen3.8-27B posts the most likes of any text/vision model (21,063), and Lightricks' LTX-2.5 leads video generation (14,427 likes). Domain-specific releases are also strong: Google's MedGemma 2 and CellGemma, IBM's Granite-Docling v2, and Meta's SAM 3D Body.

## 2. Trending Models

### 🧠 Language Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 5,634 | 102,783 | Apache-2.0 multimodal MoE (35B total, ~3B active) in the new `qwen4_moe` architecture. It is the base for most of today's derivative models. |
| [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Qwen | 21,063 | 4,305,162 | Dense 27B image-text-to-text chat model. It has the highest likes in this list among language models and over 4M downloads. |
| [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) | Amazon-FMR | 2,449 | 22,534 | Conversational text-generation model on a new `ergo` architecture from Amazon. Its high likes-to-downloads ratio suggests strong curiosity about a new entrant. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,004 | 350,195 | Compact multimodal conversational model using the `inkling2_loop` architecture. It draws strong interest from Thinking Machines, with 350K downloads. |
| [openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) | openbmb | 849 | 11,332 | MoE model with 15B total and 2.5B active parameters. It is aimed at efficient on-device and low-cost inference. |
| [black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b) | black-forest-labs | 245 | 1,456 | 8B "language-flow" model from the image-generation lab, a notable move into text. Interest so far is modest. |

### 🎨 Multimodal & Generation

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 14,427 | 3,151,674 | Open video model supporting text-, image- and video-to-video. It has over 3M downloads and the second-highest likes on the board. |
| [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) | kandinskylab | 919 | 10,023 | Diffusers-based image super-resolution model. It shows steady demand for open upscaling tools. |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 2,428 | 25,432 | Vision-language model from Baidu for SVG generation. Its likes are high relative to downloads. |
| [LumineResearch/Lumine2](https://huggingface.co/LumineResearch/Lumine2) | LumineResearch | 451 | 3,086 | Generalist game agent built on a Qwen3.5-family base that plays via keyboard and mouse. It is a notable open agent-in-games release. |
| [facebook/sam-3d-body-dinov3](https://huggingface.co/facebook/sam-3d-body-dinov3) | facebook | 2,499 | 26,819 | Meta's 3D human mesh recovery and pose estimation model with a DINOv3 backbone. It is a standout in 3D vision. |

### 🔧 Specialized Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it) | google | 405 | 5,446 | Medical multimodal MoE (26B total, 4B active) on Gemma 4. It targets clinical image-text tasks. |
| [google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it) | google | 288 | 4,575 | Small any-to-any medical model from the MedGemma 2 family. It suits edge and local deployment. |
| [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b) | google | 613 | 14,517 | Gemma 4-based biology model for cell-related text generation. It extends the Gemma line into life sciences. |
| [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | ibm-granite | 628 | 12,872 | 2B document-conversion vision-language model. It is compact enough for production document pipelines. |
| [PaddlePaddle/PaddleOCR-VL-1.8](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8) | PaddlePaddle | 487 | 19,160 | OCR vision-language model built on the ERNIE 4.5 family. It continues the push for lightweight document understanding. |
| [mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B) | mistralai | 710 | 7,498 | 1B contrastive embedding model for video-text and text-video retrieval. It is a rare multimodal embedder from Mistral. |

### 📦 Fine-tunes & Quantizations

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 2,013 | 11,246,009 | Unsloth's GGUF build of Qwen4-35B-A3B. It has the largest download count on the list, at over 11M. |
| [Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) | Qwen | 537 | 62,978 | Official FP8 checkpoint for GPU serving. It halves memory relative to BF16 with little quality loss. |
| [prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) | prism-ml | 1,319 | 1,163,594 | Ternary 2-bit 27B GGUF for llama.cpp. It draws strong interest in extreme compression. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 964 | 1,876,298 | Abliterated, uncensored GGUF of Qwen4. It has nearly 1.9M downloads. |
| [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) | orcarouter | 659 | 228,587 | Abliterated GGUF for local llama.cpp use. It is one of several competing uncensored builds. |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 208 | 777,324 | Abliterated GGUF with Unsloth-Dynamic-style quantization. It has strong downloads relative to its likes. |
| [OpenUncensored/Qwen4-35B-A3B-Uncensored](https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored) | OpenUncensored | 347 | 4,712 | Full-precision uncensored fine-tune of Qwen4. It is the safetensors source for GGUF derivatives. |
| [OpenUncensored/Ergo-Uncensored](https://huggingface.co/OpenUncensored/Ergo-Uncensored) | OpenUncensored | 365 | 3,420 | Uncensored variant of Amazon's Ergo, released shortly after the original. |
| [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | strata-engine | 271 | 593,545 | Qwen4 GGUF packaged for the Strata engine. It has solid download traction. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 261 | 0 | Research mixed-precision quantization (GSQ-RCO) of Qwen4. Download stats are not yet reported. |
| [sliderforthewin/Looped-Qwen4-35B-A3B](https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B) | sliderforthewin | 227 | 0 | Experimental recurrent-depth (looped) conversion of Qwen4. It tests adding depth without adding parameters. |
| [alesha-pro/Looped-Qwen3.8-Flash-Next](https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next) | alesha-pro | 357 | 0 | Looped-transformer variant of Qwen3.8 Flash with vLLM and GGUF support. It is part of a growing looped-model trend. |
| [poseljacob/Inkling-2-Mini-tweet-v5](https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5) | poseljacob | 513 | 0 | LoRA adapter for Inkling-2-Mini tuned for tweet-style writing. It shows how fast the community fine-tunes new releases. |

## 3. Ecosystem Signal

Qwen is by far the strongest family. Over 12 of the 30 trending entries are Qwen4 or derived from it, including official FP8, GGUF quantizations, and uncensored builds. Qwen3.8-27B remains the likes leader. Open weights dominate, and the architectures are mostly sparse MoE with small active parameter counts (A2.5B–A4B). Google (Gemma 4, MedGemma 2, CellGemma), Amazon's Ergo and Thinking Machines' Inkling-2-Mini also show that new architectures get fine-tuned within days.

Community activity concentrates on three areas: GGUF quantization (Unsloth's 11M downloads is the clearest signal), abliteration and uncensoring (at least five Qwen4 variants plus an Ergo one), and experimental looped or recurrent-depth transformers. Ternary 2-bit models such as Ternary-Bonsai show growing interest in extreme compression. No proprietary models appear, as expected on the Hub.

## 4. Worth Exploring

1. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**: an Apache-2.0 multimodal MoE with about 3B active parameters, and the base of this week's ecosystem. It is worth trying for local deployment, and its many derivatives make it a good case study of how fast a base model spreads.
2. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**: a leading open video-generation model covering text-, image- and video-to-video, with 14,427 likes. It is the best candidate for open video workflows.
3. **[sliderforthewin/Looped-Qwen4-35B-A3B](https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B)**: an experimental recurrent-depth conversion of a production MoE. It is worth studying if you follow architecture research on depth versus parameter count.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*