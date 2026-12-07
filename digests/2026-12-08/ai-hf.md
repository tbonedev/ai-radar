# Hugging Face Trending Models Digest 2026-12-08

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-07 20:27 UTC

---

# Hugging Face Trending Models Digest, 2026-12-08

## Today's Highlights

Alibaba's **Qwen4-35B-A3B** dominates the list. The official release, its FP8 build and more than a dozen community derivatives are all trending, led by unsloth's GGUF with 14.4M downloads. **Lightricks/LTX-2.5** has the most likes of any model (14,605) and 3.16M downloads. Thinking Machines' **Inkling-2-Mini** (4,562 likes) is the strongest non-Qwen language release. Domain-specific Gemma 4 variants (cellgemma, medgemma-2) and document and OCR models from IBM and Baidu also made the list.

## Trending Models

### 🧠 Language Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 6,359 | 133,411 | Apache-2.0 multimodal (image-text-to-text) MoE with 35B total parameters and about 3B active, per the name. It is the base for most of this week's derivative activity. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,562 | 368,402 | Compact multimodal conversational model with an `inkling2_loop` architecture tag. It has the second-highest likes among the base language models. |
| [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) | Amazon-FMR | 2,634 | 27,306 | Conversational text-generation model with a new `ergo` architecture from Amazon's FMR group. It has strong likes (2,634) for modest downloads, which suggests interest in the architecture. |
| [openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) | openbmb | 953 | 16,940 | MoE MiniCPM generation with 15B total and about 2.5B active parameters. It targets efficient, low-compute inference. |
| [black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b) | black-forest-labs | 328 | 2,217 | An 8B model tagged `language-flow` from an image-generation lab, which is an unusual direction for BFL. It is early, with few downloads so far. |

### 🎨 Multimodal & Generation

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 14,605 | 3,164,041 | Open video model covering image-to-video, text-to-video and video-to-video in a single-file diffusion checkpoint. It has the most likes on the list and 3M+ downloads. |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 2,681 | 28,491 | Baidu's vision-language model for SVG generation, built on a `deepseek_vl_v2` backbone. It stands out for its high likes relative to downloads, which points to strong interest in vector-graphics output. |
| [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) | kandinskylab | 1,200 | 10,616 | Diffusers-based image super-resolution model. It is one of the few non-Qwen image-to-image releases this week. |

### 🔧 Specialized Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b) | google | 691 | 16,530 | Gemma 4-based text model tagged for biology and cell analysis. It shows Google extending the Gemma line into life-science domains. |
| [google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it) | google | 547 | 6,562 | Instruction-tuned multimodal medical MoE with 26B total and about 4B active parameters, on Gemma 4. It is the larger MedGemma 2 option. |
| [google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it) | google | 397 | 5,849 | Smaller MedGemma 2 variant with an any-to-any pipeline tag. It suits edge or on-device medical use. |
| [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | ibm-granite | 749 | 15,436 | 2B vision-language model for document conversion from the Granite family. It is compact enough for local document-parsing pipelines. |
| [PaddlePaddle/PaddleOCR-VL-1.8](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8) | PaddlePaddle | 546 | 29,840 | OCR vision-language model with an ERNIE 4.5 lineage, in a new 1.8 revision. It has solid downloads for a specialist OCR model. |
| [mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B) | mistralai | 771 | 8,338 | 1B contrastive embedding model for video-text and text-to-video retrieval. It is Mistral's entry in multimodal retrieval. |
| [LumineResearch/Lumine2](https://huggingface.co/LumineResearch/Lumine2) | LumineResearch | 547 | 4,014 | Generalist game agent built on a Qwen3.5 base that acts through keyboard and mouse input. It stands out as an agent model rather than a chat model. |

### 📦 Fine-tunes & Quantizations

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 2,393 | 14,430,809 | Official-style GGUF quantizations for local inference. It has by far the highest downloads on the list, at 14.4M. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 1,380 | 3,389,710 | Uncensored GGUF build for llama.cpp. It has 3.4M downloads, which shows strong demand for unrestricted local variants. |
| [prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) | prism-ml | 1,388 | 1,205,913 | 27B ternary (2-bit) GGUF aimed at extreme compression. It is the only non-Qwen quantization with 1M+ downloads. |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 349 | 1,578,002 | Abliterated GGUF quantization using a UD-style recipe. It has 1.58M downloads. |
| [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | strata-engine | 505 | 831,680 | GGUF packaged for the "Strata" engine, with 831,680 downloads. It points to a new runtime or format layered on Qwen4. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 809 | 491,350 | Mixed-precision GGUF using research quantization methods (GSQ, RCO). It is an academic-lab entry that competes with the community builds. |
| [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) | orcarouter | 845 | 260,664 | Abliterated GGUF for local llama.cpp use. It has high likes for its download count. |
| [SC117/Qwen4-35B-A3B-abliterated-Strata](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-Strata) | SC117 | 266 | 255,666 | Q4-lite Strata-format build of the abliterated model. It combines the two community trends above. |
| [OBLITERATUS/Qwen4-35B-A3B-OBLITERATED](https://huggingface.co/OBLITERATUS/Qwen4-35B-A3B-OBLITERATED) | OBLITERATUS | 429 | 119,254 | Refusal-removed Qwen4 offered in both safetensors and GGUF. It is one of several competing uncensoring approaches. |
| [Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) | Qwen | 638 | 91,155 | Official FP8 checkpoint for efficient serving. It gives GPU deployments a first-party option next to the community GGUFs. |
| [OpenUncensored/Qwen4-35B-A3B-Uncensored](https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored) | OpenUncensored | 431 | 6,679 | Full-precision uncensored fine-tune of Qwen4. It is a source model for other quantizers. |
| [Blackfrost-AI/Cyber-Frost-35B](https://huggingface.co/Blackfrost-AI/Cyber-Frost-35B) | Blackfrost-AI | 173 | 1,105 | 35B Qwen4-MoE derivative with a cyber-oriented name. Its description is thin and its downloads are low. |
| [poseljacob/Inkling-2-Mini-tweet-v5](https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5) | poseljacob | 590 | 0 | LoRA adapter for Inkling-2-Mini, tagged for Twitter and AI-detection use. It has 590 likes with no recorded downloads. |
| [sliderforthewin/Looped-Qwen4-35B-A3B](https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B) | sliderforthewin | 294 | 0 | Experimental looped (recurrent-depth) transformer conversion of Qwen4. It has no recorded downloads yet. |
| [alesha-pro/Looped-Qwen3.8-Flash-Next](https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next) | alesha-pro | 405 | 0 | Another looped-transformer experiment, with vLLM, CUDA and GGUF tags. It shows interest in recurrent-depth methods beyond Qwen4. |

## Ecosystem Signal

**Qwen4 is the center of gravity.** Of the 30 models, 14 are Qwen4-35B-A3B or direct derivatives, covering official FP8, GGUF quants, abliterated and uncensored fine-tunes, and looped-depth experiments. Open weights under Apache-2.0 are driving this derivative ecosystem. No proprietary model appears on the list.

**Quantization is the main activity.** Downloads are concentrated in GGUF builds: unsloth's has 14.4M, AtomicChat's 3.4M and SC117's 1.6M. Research-grade methods (ISTA-DASLab's GSQ-RCO, prism-ml's ternary 2-bit) and engine-specific formats (Strata) are competing with standard Q4/Q8 builds.

**Uncensoring is a major community trend.** At least six abliterated or uncensored Qwen4 variants are trending, and their download counts are high.

**MoE with small active parameters is now the default.** Qwen4, MiniCPM5 and MedGemma 2 all use it. Google is also specializing Gemma 4 for medicine and biology. Separately, looped or recurrent-depth architectures are an emerging experimental thread.

## Worth Exploring

1. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** has the highest likes (14,605) and 3M+ downloads. It is the strongest open video-generation option on the list and covers text, image and video inputs.
2. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)** is the base for most of the ecosystem activity. Its roughly 3B active parameters make local use practical. Pair it with the [unsloth GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) to run it locally and compare against the official [FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) build.
3. **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)** is worth studying for its mixed-precision research quantization. Comparing it with standard quants would show whether the newer methods improve quality at the same size.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*