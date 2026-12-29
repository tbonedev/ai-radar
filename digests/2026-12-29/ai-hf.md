# Hugging Face Trending Models Digest 2026-12-29

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-29 15:35 UTC

---

# Hugging Face Trending Models Digest: 2026-12-29

## 1. Today's Highlights

[LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) leads the list with 17,902 likes, followed by [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) at 12,254 and [SAM 3](https://huggingface.co/facebook/sam3) at 9,789. Sparse and mid-sized multimodal models are prominent, with releases from Qwen, Mistral, DeepSeek, Meta's Muse Glimmer line, inclusionAI and Tencent. Community GGUF builds are drawing heavy traffic, led by [Unsloth's Qwen4 GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) with 48,935,010 downloads against 600,651 for the base repo. Speech is also active, with new ASR, TTS and audio-generation entries.

## 2. Trending Models

### 🧠 Language Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 12,254 | 600,651 | An Apache-2.0 mixture-of-experts model that takes image and text input. It is the most-liked language model here and the base for popular GGUF builds. |
| [DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 5,520 | 256,332 | A dated release in the DeepSeek V4.1 Flash line with image-text-to-text support. Its 5,520 likes and a community GGUF version point to strong interest. |
| [NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 3,133 | 57,587 | A preview multimodal chat model with vLLM support, tagged for English and French among its languages. The name suggests a sparse 95B design with about 7B active parameters. |
| [Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 2,354 | 99,263 | A 30B conversational image-text model. It anchors the largest cluster of derivatives on this list, with four GGUF repos. |
| [Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) | nvidia | 1,311 | 25,566 | A text-generation model on the `nemotron_h` architecture. The A3B naming suggests a sparse design aimed at efficient inference. |
| [GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) | zai-org | 1,283 | 19,682 | A conversational text model in the GLM series. Its `glm_loop` tag suggests a looped architecture, which would be worth checking in the model card. |
| [loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 1,211 | 589,574 | A ternary GGUF chat model with tool-use support. The name points to a 6 GB footprint, which would suit local agent use. |
| [Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2) | FermionResearch | 775 | 17,366 | A reasoning-focused text model tagged `looped`. It is a notable entry from a less prominent lab. |
| [Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash) | inclusionAI | 563 | 5,308 | A multimodal MoE chat model on the `bailing_moe_v3_vl` architecture. It requires custom code, so review that code before running it. |
| [Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash) | tencent | 555 | 9,351 | A Flash-class model in Tencent's Hunyuan family, listed as image-text-to-text. It adds to the crowd of speed-oriented releases. |
| [NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16) | nvidia | 395 | 10,308 | The BF16 weights of a 4B text model on the `dory2` architecture. The official GGUF version is seeing far more downloads. |

### 🎨 Multimodal & Generation

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 17,902 | 3,873,117 | A video model covering image-, text- and video-to-video workflows. It leads the list in likes. |
| [flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) | black-forest-labs | 6,223 | 1,209,884 | A ComfyUI-ready FLUX 3 klein package for image generation and editing. The single-file format makes local workflows easy to set up. |
| [Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 2,020 | 647,205 | A ComfyUI build of Ideogram 4.6 dev for image-to-image and editing. It brings the Ideogram line into local pipelines. |
| [TinyASR](https://huggingface.co/TelegramMessenger/TinyASR) | TelegramMessenger | 1,536 | 0 | A speech recognition model released as safetensors. It has strong likes despite a recorded download count of 0, which may reflect how downloads are tracked. |
| [FLiTo](https://huggingface.co/apple/FLiTo) | apple | 1,196 | 108,317 | An image-to-3D model using Gaussian splatting. MLX support makes it relevant to Apple silicon users. |
| [neutts-mini-1](https://huggingface.co/neuphonic/neutts-mini-1) | neuphonic | 687 | 14,764 | A multilingual text-to-speech model in GGUF form. It targets on-device use with voice cloning. |
| [MAGI-2](https://huggingface.co/sand-ai/MAGI-2) | sand-ai | 430 | 80 | A text-to-video model that also generates audio. Downloads are still minimal at 80. |
| [ZONOS3-Small](https://huggingface.co/Zyphra/ZONOS3-Small) | Zyphra | 341 | 136,046 | An any-to-any model tagged for text-to-audio, shipped in safetensors and GGUF. It continues the ZONOS audio line. |

### 🔧 Specialized Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [sam3](https://huggingface.co/facebook/sam3) | facebook | 9,789 | 902,231 | A segmentation model for mask generation, with video support indicated by its tags. It remains one of the most-liked entries. |
| [daughter-eim1](https://huggingface.co/Sauers/daughter-eim1) | Sauers | 331 | 4,128 | A character-level poetry model tagged for interpretability. It is a small research curiosity rather than a general assistant. |

### 📦 Fine-tunes & Quantizations

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 5,295 | 21,114,061 | A GGUF build of Qwen4 marketed as uncensored. Its downloads show high demand, though safety behavior may differ substantially from the base model. |
| [Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 5,159 | 48,935,010 | Unsloth's GGUF conversion of Qwen4 for local inference. It has the highest download count on the list. |
| [Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | AtomicChat | 1,364 | 5,233,017 | A mixed-precision GGUF of Muse Glimmer marketed as uncensored. It has the most downloads of the Glimmer quants. |
| [Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 1,169 | 4,301,820 | Unsloth's GGUF packaging of the Meta model. It is a popular route to running Glimmer locally. |
| [Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF) | ISTA-DASLab | 668 | 1,600,651 | A mixed-precision quantization using the GSQ and RCO methods. It is part of a three-model series from the lab. |
| [NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) | nvidia | 580 | 173,946 | NVIDIA's own llama.cpp build of Dory 2.0 4B. Its small size suits edge and laptop use. |
| [DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF) | ISTA-DASLab | 450 | 3,034,979 | A GSQ-RCO mixed-precision GGUF of DeepSeek V4.1 Flash. It has about 3 million downloads. |
| [NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF) | ISTA-DASLab | 393 | 882,826 | The same quantization approach applied to Mistral's preview model. It should lower the hardware barrier for a 95B model. |
| [Muse-Glimmer-1.5-30B-Ora-GGUF](https://huggingface.co/oracomputing/Muse-Glimmer-1.5-30B-Ora-GGUF) | oracomputing | 256 | 148,178 | A llama.cpp quantization of Muse Glimmer tagged for reasoning. It offers another option in a crowded field. |

## 3. Ecosystem Signal

**Momentum:** Qwen4 and Muse Glimmer have the strongest derivative activity here. Sparse or efficiency-oriented designs (A3B, A7B, Flash) recur across vendors, and looped architectures may be emerging, based on tags from Neutrino-2 and possibly GLM-5.4.

**Open weights:** This list covers only Hub releases, so it cannot measure open against proprietary adoption. Open availability also does not imply permissive licensing: only Qwen4 shows a license tag in this data.

**Quantization:** GGUF is the main local distribution format. The four Muse Glimmer GGUF repos total about 11.3 million downloads, against 99,263 for the base repo. ISTA-DASLab's GSQ-RCO series shows research quantization methods reaching users quickly. "Uncensored" variants are also drawing large volumes. Download counts across formats are not directly comparable to user numbers.

## 4. Worth Exploring

1. **[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B):** A sensible default to evaluate, given its Apache-2.0 license, multimodal input and mature GGUF options.
2. **[LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5):** The most-liked model on the list, and it covers several video generation workflows. Check its license before commercial use.
3. **[ISTA-DASLab's Muse Glimmer GSQ-RCO GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF):** Worth studying for quantization work. Benchmark it against the [Unsloth build](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) at matched file sizes.

*Based only on the listing metadata. Model cards, licenses and benchmarks were not checked, and architecture readings drawn from names or tags are inferences.*

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*