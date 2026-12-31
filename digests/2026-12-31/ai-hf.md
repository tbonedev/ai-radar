# Hugging Face Trending Models Digest 2026-12-31

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-31 15:01 UTC

---

# Hugging Face Trending Models Digest: 2026-12-31

## Today's Highlights
**Qwen4-35B-A3B** is the center of activity: the base model has 12,611 likes, and two GGUF repackagings of it each pass 5,000. **Muse-Glimmer-1.5-30B** has a similarly busy downstream ecosystem, with standard, mixed-precision and uncensored builds all on the list. In generation, **LTX-2.5** has the most likes of any model here (18,240), followed on the image side by the ComfyUI packaging of **FLUX 3 klein**. Compact and on-device releases also stand out, including **TinyASR**, **neutts-mini-1** and the ternary **loyal-6gb**.

## Trending Models

### 🧠 Language Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 12,611 | 620,206 | An Apache-2.0 mixture-of-experts (MoE) model with image-text input. It leads this category in likes and downloads and anchors several derivatives on this list. |
| [Meta-Llama-3-8B-Instruct](https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct) | meta-llama | 8,586 | 390,793 | Meta's instruction-tuned 8B Llama 3 model. This older release still appears among the trending models, with 390,793 downloads. |
| [DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 5,719 | 268,634 | A dated checkpoint of DeepSeek's V4.1 Flash line, tagged for image-text and text generation. It has strong traction, with 5,719 likes. |
| [NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 3,291 | 60,383 | A preview conversational model with image-text input and vLLM support. Its name indicates 95B total and 7B active parameters, a large model for a "Nano" label. |
| [Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 2,594 | 106,653 | A 30B conversational image-text model. Its momentum is amplified by four community GGUF builds on this list. |
| [Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) | nvidia | 1,452 | 27,255 | NVIDIA's text-generation model built on the `nemotron_h` architecture. The name points to a 30B MoE with about 3B active parameters. |
| [GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) | zai-org | 1,451 | 23,342 | The latest GLM release listed here, supporting image-text input. Its `glm_loop` tag suggests a looped architecture worth examining. |
| [Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2) | FermionResearch | 1,217 | 19,361 | A reasoning-focused text-generation model. It is tagged "looped", which likely refers to a recurrent-depth design. |
| [Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash) | tencent | 756 | 10,681 | A Hunyuan "flash" model tagged for text and image-text tasks. It adds Tencent to the field of fast-tier open releases. |
| [Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash) | inclusionAI | 657 | 6,402 | A conversational vision-language MoE that requires custom code. It extends the Ling family's flash tier to image input. |
| [Agent-Venus-35BA3B](https://huggingface.co/inclusionAI/Agent-Venus-35BA3B) | inclusionAI | 423 | 9,386 | An agent-oriented model using the `qwen4_moe` architecture. It shows Qwen4 being adopted as a base for agent work. |

### 🎨 Multimodal & Generation

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 18,240 | 3,930,808 | A video model covering image-, text- and video-to-video. It tops the whole list in likes and has nearly 4M downloads. |
| [flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) | black-forest-labs | 6,432 | 1,240,185 | A ComfyUI-ready FLUX 3 klein package for image generation and editing. Its 1,240,185 downloads show strong demand from local workflows. |
| [TinyASR](https://huggingface.co/TelegramMessenger/TinyASR) | TelegramMessenger | 3,550 | 0 | A speech recognition model distributed as safetensors. It has drawn many likes despite a reported download count of 0. |
| [neutts-mini-1](https://huggingface.co/neuphonic/neutts-mini-1) | neuphonic | 982 | 19,390 | A multilingual text-to-speech model in GGUF format. It offers voice cloning and targets on-device use. |
| [MiniCPM-o-5_5](https://huggingface.co/openbmb/MiniCPM-o-5_5) | openbmb | 905 | 702 | An any-to-any model with ONNX and safetensors files. It is notable for broad modality coverage, though downloads are still low. |
| [MAGI-2](https://huggingface.co/sand-ai/MAGI-2) | sand-ai | 664 | 1,113 | A text-to-video model that also generates audio. Joint audio-video output is its standout feature. |
| [stem-fission](https://huggingface.co/facebook/stem-fission) | facebook | 341 | 0 | A music source-separation model linked to an arXiv paper (2612.27694). It currently reports 0 downloads. |

### 🔧 Specialized Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [sam3](https://huggingface.co/facebook/sam3) | facebook | 9,934 | 869,528 | A mask-generation model with video support. It remains heavily used, with 9,934 likes. |
| [sam-3d-body-dinov3](https://huggingface.co/facebook/sam-3d-body-dinov3) | facebook | 4,387 | 28,404 | A DINOv3-based model for 3D human mesh recovery and pose estimation. It extends the SAM line from segmentation into 3D. |
| [mobius-1-flash](https://huggingface.co/vllm-sr/mobius-1-flash) | vllm-sr | 265 | 828 | A zero-shot classifier built on a `qwen3_5` architecture. It is an early-stage release with 265 likes. |

### 📦 Fine-tunes & Quantizations

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 5,505 | 21,597,927 | An uncensored Qwen4 build for llama.cpp. It slightly exceeds the Unsloth GGUF in likes. |
| [Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 5,429 | 50,615,288 | Unsloth's GGUF conversion of Qwen4. It has the highest download count on the list. |
| [Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | AtomicChat | 1,485 | 5,452,011 | An uncensored Muse-Glimmer build tagged with imatrix and GSQ-RCO mixed precision. It leads the Muse derivatives in likes and downloads. |
| [loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 1,315 | 611,538 | A ternary GGUF conversational model with tool use. The name suggests it targets a 6 GB memory budget. |
| [Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 1,277 | 4,523,281 | Unsloth's GGUF conversion of Muse-Glimmer. Its 4.5M downloads far exceed the base repo's. |
| [Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF) | ISTA-DASLab | 774 | 1,775,737 | A GSQ-RCO mixed-precision quantization from ISTA-DASLab. It is a research-backed alternative to standard GGUF builds. |
| [NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) | nvidia | 726 | 206,344 | NVIDIA's own GGUF release of a 4B text-generation model. It is ready for llama.cpp deployment. |
| [NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF) | ISTA-DASLab | 512 | 1,108,093 | A mixed-precision quantization of Mistral's preview model. It has 1,108,093 downloads, well above the base repo's 60,383. |
| [Muse-Glimmer-1.5-30B-Ora-GGUF](https://huggingface.co/oracomputing/Muse-Glimmer-1.5-30B-Ora-GGUF) | oracomputing | 370 | 198,772 | A quantized, reasoning-tagged Muse-Glimmer build for llama.cpp. It adds another option to a crowded set of variants. |

## Ecosystem Signal
**Qwen4 and Muse-Glimmer** show the strongest downstream momentum. Qwen4 serves as a base for quantizers and agent builders, while Muse-Glimmer has four GGUF derivatives listed. **MoE designs** with small active parameter counts are prominent, and several vendors now ship "flash" variants. Looped architectures (Neutrino-2, GLM's `glm_loop` tag) are an early signal to watch.

**Open distribution** dominates this list, but licenses are mostly not shown, so "open-weight" should not be read as "permissively licensed." This snapshot also cannot measure the balance against proprietary models.

**Quantization** is a major distribution channel. The two Qwen4 GGUF repos report far more downloads than the base model (50,615,288 and 21,597,927 versus 620,206). Download counts across formats are not a reliable measure of unique users. GSQ-RCO mixed precision and uncensored variants are both notably active.

## Worth Exploring
1. **[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**: a sensible default to evaluate, given its Apache-2.0 tag, MoE efficiency and broad tooling.
2. **[LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**: the clearest choice for local video work, with several input modes and heavy adoption.
3. **[NemoChonk GSQ-RCO GGUF](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF)**: worth studying for mixed-precision quantization of a large MoE. Compare it against the base model on your own tasks before relying on it.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*