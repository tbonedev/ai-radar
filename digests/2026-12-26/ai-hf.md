# Hugging Face Trending Models Digest 2026-12-26

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-26 13:56 UTC

---

# Hugging Face Trending Models Digest: 2026-12-26

## Today's Highlights
[LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) leads the list with 17,337 likes, ahead of [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) at 11,776, so video generation and mid-sized open LLMs are both drawing strong interest. Mistral has two NemoChonk previews trending (95B and 422B), and DeepSeek, Z.ai, Tencent, inclusionAI and NVIDIA also have entries. Quantized builds are a major force: the three Qwen4-35B GGUF repos record far more downloads than the original checkpoint. GSQ-RCO quantization is also prominent, appearing across the Muse-Glimmer, Qwen4, DeepSeek and NemoChonk families.

## Trending Models

*Vision-language chat models are listed under Language Models. Summaries are based on names, tags and listed metrics, not on model cards or testing.*

### 🧠 Language Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 11,776 | 552,260 | An Apache-2.0 mixture-of-experts (MoE) model that accepts image and text input. It is the most-liked language model here and anchors a large quantization ecosystem. |
| [DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 5,146 | 222,338 | A dated Flash release of DeepSeek V4.1 with image-text support. Its 5,146 likes place it second among the language models listed. |
| [NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 2,802 | 49,818 | A preview image-text chat model with vLLM support, whose name suggests 95B total and 7B active parameters. It has already drawn GGUF conversions from Unsloth and ISTA-DASLab. |
| [Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 1,979 | 74,938 | A 30B conversational vision-language model. Its popularity extends to three quantized or modified repos on this list. |
| [Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) | nvidia | 1,108 | 20,602 | A 30B text-generation model tagged with the Nemotron-H architecture. The A3B suffix points to a sparse design aimed at efficient inference. |
| [loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 1,040 | 501,616 | A ternary GGUF chat model with tool-use tags, apparently targeting 6 GB hardware. Its 501,616 downloads suggest strong demand for small local agents. |
| [NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) | mistralai | 996 | 11,550 | The larger NemoChonk preview, with image-text input and vLLM support. Its name indicates 422B total and 24B active parameters. |
| [GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) | zai-org | 895 | 11,852 | A new conversational text-generation release in the GLM line. Its `glm_loop` tag hints at a looped architecture. |
| [Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2) | FermionResearch | 476 | 8,989 | A reasoning-oriented text model tagged as looped. It is notable as a smaller lab's entry in this architectural direction. |
| [Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash) | tencent | 377 | 4,769 | A Flash-tier model in Tencent's Hunyuan V4 family. It is tagged for both text and image-text use. |
| [NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) | nvidia | 354 | 83,656 | A 4B model published by NVIDIA in GGUF format. It is ready for llama.cpp, which suits local and edge deployment. |
| [Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash) | inclusionAI | 290 | 1,283 | A Bailing MoE vision-language chat model that requires custom code. It has 1,283 downloads so far, so adoption appears to be at an early stage. |

### 🎨 Multimodal & Generation

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 17,337 | 3,760,844 | A video model covering image-to-video, text-to-video and video-to-video. It has the most likes on the list. |
| [flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) | black-forest-labs | 5,878 | 1,170,000 | A ComfyUI-ready FLUX 3 Klein checkpoint for image generation and editing. It has passed a million downloads. |
| [Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 1,769 | 599,057 | A ComfyUI package of Ideogram 4.6 dev for image-to-image and editing. Its 599,057 downloads show solid uptake in node-based workflows. |
| [FLiTo](https://huggingface.co/apple/FLiTo) | apple | 1,038 | 97,569 | An image-to-3D model that uses Gaussian splatting. MLX support makes it relevant to Apple silicon users. |
| [Minimax-h3_Singularity_V3](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3) | DataifyResearch | 425 | 666,356 | A MiniMax-H3-based video model with reference-to-video and audio-video tags. It has a high download count (666,356) relative to its likes. |
| [ActionMeshV2](https://huggingface.co/facebook/ActionMeshV2) | facebook | 301 | 2,597 | A video-to-4D model aimed at animated 3D output. It targets animation pipelines that need motion as well as geometry. |
| [neutts-mini-1](https://huggingface.co/neuphonic/neutts-mini-1) | neuphonic | 299 | 7,353 | A compact multilingual text-to-speech model with voice cloning. GGUF packaging supports on-device use. |
| [ZONOS3-Small](https://huggingface.co/Zyphra/ZONOS3-Small) | Zyphra | 209 | 69,373 | An audio generation model tagged any-to-any and text-to-audio. It ships in both safetensors and GGUF. |

### 🔧 Specialized Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [daughter-eim1](https://huggingface.co/Sauers/daughter-eim1) | Sauers | 196 | 2,374 | A character-level poetry model tagged for interpretability research. It is a niche, study-friendly contrast to the large releases. |

### 📦 Fine-tunes & Quantizations

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 5,018 | 19,472,717 | A GGUF build of Qwen4-35B advertised as uncensored, meaning safety refusals are likely reduced or removed. It has 19,472,717 downloads. |
| [Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,834 | 45,416,287 | Unsloth's GGUF conversion of Qwen4-35B. It has the highest download count on the list. |
| [Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,797 | 7,453,998 | A mixed-precision GGUF using GSQ-RCO quantization. Its 7,453,998 downloads show substantial interest in research-driven compression. |
| [Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | AtomicChat | 1,132 | 4,087,239 | An uncensored-labeled Muse-Glimmer GGUF with imatrix and GSQ-RCO tags. It out-downloads the base model by a wide margin. |
| [Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 980 | 3,483,991 | Unsloth's GGUF packaging of Muse-Glimmer 1.5. It is a straightforward route to running the model locally. |
| [NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF) | unsloth | 601 | 3,365,555 | A GGUF conversion of Mistral's smaller preview. Its 3,365,555 downloads far exceed the original's 49,818. |
| [Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF) | ISTA-DASLab | 484 | 944,453 | A GSQ-RCO mixed-precision version of Muse-Glimmer. It offers an alternative to the Unsloth build for quality and size comparisons. |
| [DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF) | ISTA-DASLab | 269 | 1,709,605 | A GSQ-RCO GGUF of DeepSeek V4.1 Flash. It has 1,709,605 downloads against the base model's 222,338. |
| [NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF) | ISTA-DASLab | 200 | 325,572 | A mixed-precision quantization of the NemoChonk Nano preview. It extends GSQ-RCO to a larger sparse model. |

## Ecosystem Signal
Qwen4 has the strongest momentum among language families: its base model and three GGUF repos all rank highly by likes. Muse-Glimmer and NemoChonk are also building derivative ecosystems quickly. Sparse MoE designs are common, and "looped" tags on GLM-5.4 and Neutrino-2 are worth watching.

Downloadable weights dominate this list, as expected on Hugging Face, so it says little about proprietary adoption. Licenses also need checking individually, since only Qwen4's Apache-2.0 license appears in the data.

Quantization is where much of the download activity sits. Unsloth supplies conversions, ISTA-DASLab is spreading GSQ-RCO across four families, and uncensored variants attract heavy traffic. Download counts reflect file pulls rather than unique users.

## Worth Exploring
1. **[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**: A strong default to evaluate, with an Apache-2.0 license, multimodal input and broad GGUF support.
2. **[Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)**: Benchmark it against the [Unsloth GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) at matched file sizes to see whether GSQ-RCO improves quality on your tasks.
3. **[LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**: The clearest candidate for video work, given its broad input modes and leading community interest.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*