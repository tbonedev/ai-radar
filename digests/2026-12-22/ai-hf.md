# Hugging Face Trending Models Digest 2026-12-22

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-21 16:33 UTC

---

# Hugging Face Trending Models Digest — 2026-12-22

## 1. Today's Highlights

Qwen4-35B-A3B leads the open-weight conversation, with 11,027 likes and a wave of GGUF and uncensored derivatives that account for tens of millions of downloads. DeepSeek-V4.1-Flash-1214 is the top-liked model in the list at 4,456 likes. Mistral previews two large "NemoChonk" MoE models, and Meta's Muse-Glimmer-1.5-30B appears alongside its Unsloth and Meta GGUF builds. On the generation side, Lightricks' LTX-2.5 (16,604 likes) and Black Forest Labs' FLUX.3 Klein (5,444 likes) draw heavy attention.

## 2. Trending Models

### 🧠 Language Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 4,456 | 134,345 | Image-text-to-text member of the DeepSeek V4.1 Flash line, released as safetensors for transformers. It has the most likes of the three flagship LLM releases here and has already spawned several quantized and uncensored derivatives. |
| [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 2,126 | 24,547 | A 95B-parameter MoE preview with about 7B active parameters, served through vLLM and supporting English and French. Its Unsloth GGUF has 2,414,194 downloads, and a community derivative (Mistral-5-Nano-Basalt) is already built on it. |
| [mistralai/NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) | mistralai | 780 | 6,537 | A much larger 422B MoE preview with 24B active parameters, in the same NemoChonk family. Downloads are low so far, which is probably due to its size. |
| [meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 1,248 | 24,309 | A 30B image-text-to-text conversational model in the new muse_glimmer architecture. Its GGUF variants have over a million downloads, so most use is through quantized builds. |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 11,027 | 455,790 | An Apache-2.0 MoE with 35B total and 3B active parameters, and the most-liked LLM on the list. The small active footprint makes it practical to run locally, which explains its large derivative ecosystem. |
| [nvidia/Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) | nvidia | 644 | 7,907 | A 30B-A3B text-generation model on the nemotron_h architecture. It continues NVIDIA's push into hybrid, efficient open models. |
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 684 | 302,373 | A ternary-quantized GGUF chat model with tool-use support, sized to fit in about 6 GB. It has strong download numbers for a small lab, which points to demand for tiny local models. |
| [GeneralReasoning/Relic-Y2K-20B-Chat](https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat) | GeneralReasoning | 350 | 2,119 | A 20B chat model built on the Qwen3 architecture. It is a niche release with modest traction so far. |

### 🎨 Multimodal & Generation

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 16,604 | 3,497,587 | An open image-to-video, text-to-video and video-to-video model. It has the most likes in the whole list and over 3.4M downloads. |
| [black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) | black-forest-labs | 5,444 | 1,026,350 | A ComfyUI-ready single-file FLUX.3 Klein checkpoint for image generation and editing. It crosses 1M downloads, helped by easy workflow integration. |
| [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 1,483 | 509,410 | A ComfyUI image-editing checkpoint from Ideogram. Its release as a dev model suggests proprietary labs are moving toward open weights. |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 1,298 | 12,592 | A text-to-audio model for music and full-song generation. It has high likes against low downloads, which suggests interest in trying it out more than in deploying it. |
| [apple/FLiTo](https://huggingface.co/apple/FLiTo) | apple | 693 | 0 | An image-to-3D model that outputs Gaussian splats, with MLX support. It is trending on Apple's brand and its on-device angle, and download counts have not registered yet. |
| [fishaudio/realtime1-mini-thinker](https://huggingface.co/fishaudio/realtime1-mini-thinker) | fishaudio | 474 | 2,222 | An audio-text-to-text model aimed at realtime voice agents. It targets low-latency speech interaction. |
| [naklecha/caramel-2](https://huggingface.co/naklecha/caramel-2) | naklecha | 384 | 5,929 | A text-to-speech model with MLX support for local use on Apple silicon. It is a small independent release gaining attention in the TTS community. |

### 🔧 Specialized Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B) | SteelmanLabs | 713 | 5,267 | A sub-1B vision-language-action model for computer use, browser use and GUI agents. At 0.8B parameters it is small enough to run on-device. |
| [Sandflow/dust-research-v1-9b](https://huggingface.co/Sandflow/dust-research-v1-9b) | Sandflow | 443 | 3,882 | A 9B research-oriented model built on Qwen3.5 and tagged for image-to-3D as well as image-text-to-text. It is a niche release with modest early traction. |
| [nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4) | nvidia | 458 | 4,033 | An 8B decision-focused Nemotron 3.5 model in NVFP4 precision, for vLLM. It shows NVIDIA's emphasis on 4-bit inference on Blackwell-class hardware. |

### 📦 Fine-tunes & Quantizations

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,500 | 40,032,138 | The official-style GGUF of Qwen4-35B-A3B and the most-downloaded model in the list. Its 40M downloads show how much local inference now depends on quantized builds. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 4,561 | 16,469,910 | An uncensored GGUF of Qwen4-35B-A3B. It has more likes than the Unsloth GGUF, which reflects demand for unrestricted local models. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,583 | 6,395,718 | A mixed-precision GGUF produced with the GSQ and RCO quantization methods. It has 6.4M downloads, so research-grade quantization is reaching a wide audience. |
| [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 576 | 1,540,448 | Unsloth's GGUF build of Meta's Muse-Glimmer-1.5-30B. It has far more downloads than the base model's repo. |
| [meta-models/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF) | meta-models | 302 | 934,142 | The GGUF release from the model's own publisher, with arXiv references in its tags. It has 934,142 downloads, below Unsloth's build. |
| [AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | AtomicChat | 632 | 1,335,499 | An uncensored, imatrix mixed-precision GGUF of Muse-Glimmer. It follows the same recipe AtomicChat used on Qwen4. |
| [unsloth/DeepSeek-V4.1-Flash-1214-GGUF](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF) | unsloth | 571 | 1,735,781 | Unsloth's GGUF of DeepSeek-V4.1-Flash-1214. It reached 1.7M downloads within days of the base release. |
| [OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored](https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored) | OpenUncensored | 752 | 8,501 | A full-weight uncensored fine-tune of DeepSeek-V4.1-Flash. Its likes are high compared with its downloads, since the full weights are costly to run. |
| [AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF](https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF) | AtomicChat | 680 | 614,641 | An uncensored GGUF of DeepSeek-V4.1-Flash using GSQ-RCO quantization. It has 614,641 downloads, which shows the demand for compressed uncensored variants. |
| [unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF) | unsloth | 375 | 2,414,194 | Unsloth's GGUF of Mistral's NemoChonk-Nano preview. It has 100 times the downloads of the original repo. |
| [jesdga/Mistral-5-Nano-Basalt](https://huggingface.co/jesdga/Mistral-5-Nano-Basalt) | jesdga | 285 | 605,154 | A community derivative of NemoChonk-Nano-95B-A7B-Preview, tagged as a quantized MoE. It has 605,154 downloads, which is unusually high for a derivative of a preview. |
| [banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF](https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF) | banyohavlusu23 | 601 | 708,467 | A coding-focused distillation of Qwen4-35B-A3B, with data from Fable 5, in GGUF format. Its 708,467 downloads show interest in distilling frontier-model coding behavior into local models. |

## 3. Ecosystem Signal

Qwen4-35B-A3B is the strongest open-weight family this cycle. Counting the base model, Unsloth's GGUF, AtomicChat's uncensored build, ISTA-DASLab's GSQ-RCO build and the Fable-5 distillation, it appears in five of the 30 entries. Small-active-parameter MoE is now the standard design for local-friendly models, as shown by Qwen4 (3B active), Nemotron Cascade (3B active) and NemoChonk Nano (7B active). DeepSeek-V4.1-Flash and Muse-Glimmer follow the same pattern of base release, then Unsloth GGUF, then uncensored variants.

Quantization is now a first-class part of the ecosystem. GGUF repos often have 10 to 100 times the downloads of the originals, and the GSQ-RCO recipe appears across several publishers. Uncensored derivatives are widespread and draw many likes. Distillation from proprietary models also shows up, in the Fable-5-labeled coding build. Several large labs ship open weights in both language and image generation. The video and image leaders (LTX-2.5, FLUX.3 Klein, Ideogram) are all ComfyUI-ready, so workflow compatibility matters for adoption.

## 4. Worth Exploring

1. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**: Apache-2.0 licensing, 3B active parameters and the largest derivative ecosystem make it the most practical model to try locally. It is also a good base for your own fine-tunes.
2. **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)**: GSQ-RCO mixed-precision quantization appears on several models this week. Comparing it against the standard Unsloth GGUF would show how much quality it keeps at a given size.
3. **[SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B)**: A 0.8B vision-language-action model for GUI and browser agents is worth studying as a small on-device computer-use model.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*