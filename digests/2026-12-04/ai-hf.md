# Hugging Face Trending Models Digest 2026-12-04

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-04 15:37 UTC

---

# Hugging Face Trending Models Digest — 2026-12-04

## 1. Today's Highlights

Qwen dominates the board: Qwen3.8-27B leads on likes (20,941), while the new Qwen4-35B-A3B MoE release (3,444 likes) has already spawned Unsloth GGUF and FP8 variants. Lightricks' LTX-2.5 (14,015 likes, 3.0M downloads) is the top video model. Thinking Machines' Inkling-2-Mini drew an unusually large derivative ecosystem of GGUFs, LoRAs and RL adaptations. Looped-transformer variants of Qwen3.8 also appeared.

## 2. Trending Models

### 🧠 Language Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Qwen | 20,941 | 4,634,656 | A 27B multimodal-capable chat model from the Qwen family under the `qwen3_5` architecture. It is the most-liked model this week, backed by 4.6M downloads. |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 3,444 | 12 | An Apache-2.0 mixture-of-experts model with 35B total and about 3B active parameters. Likes are high despite very few downloads, which suggests a fresh release. |
| [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) | Amazon-FMR | 2,150 | 10,312 | A conversational text-generation model from Amazon's FMR group, using a new `ergo` architecture. It is notable as an uncommon open release from Amazon. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,098 | 300,528 | An image-text-to-text conversational model built on a looped-transformer (`inkling2_loop`) design. It anchors a large derivative ecosystem. |
| [openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) | openbmb | 600 | 15 | A small MoE model with 15B total and about 2.5B active parameters. It targets efficient on-device-class inference. |
| [SulphurAI/Sulphur-3](https://huggingface.co/SulphurAI/Sulphur-3) | SulphurAI | 1,402 | 1,189,108 | A fine-tune of MiniMax-H3 released under a non-standard license. It has surprisingly high downloads (1.2M) for a community model. |

### 🎨 Multimodal & Generation

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 14,015 | 3,030,400 | An open video model covering image-to-video, text-to-video and video-to-video. It has the second-highest likes on the list and 3.0M downloads. |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 1,722 | 20,060 | A vision-language model on a DeepSeek-VL-v2 base that generates SVG graphics. It is trending for its vector-output niche. |
| [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) | kandinskylab | 685 | 7,870 | A diffusers-based image super-resolution model. It is a practical upscaling tool. |
| [inclusionAI/Ming-Image-0.2-Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) | inclusionAI | 381 | 2,443 | A text-to-image MoE model tuned for design tasks. It uses a custom `bailingmm_moe_v2_lite` architecture. |
| [nvidia/Nemotron-Labs-Image-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B) | nvidia | 513 | 3,877 | A 30B-total, 3B-active text-to-image model on the Nemotron-H backbone. It signals NVIDIA's move into hybrid-architecture image generation. |
| [facebook/sam-3d-body-dinov3](https://huggingface.co/facebook/sam-3d-body-dinov3) | facebook | 2,326 | 25,805 | A 3D human mesh recovery and pose estimation model from Meta, with a DINOv3 backbone. It extends the SAM line into 3D body understanding. |
| [LumineResearch/Lumine2](https://huggingface.co/LumineResearch/Lumine2) | LumineResearch | 322 | 1,208 | A generalist game agent that plays through keyboard and mouse input, built on `qwen3_5`. It is a rare open release in the game-agent space. |
| [pyannote/speaker-diarization-community-1](https://huggingface.co/pyannote/speaker-diarization-community-1) | pyannote | 5,127 | 4,790,745 | An open speaker-diarization pipeline. It has the highest downloads on the list (4.8M), which reflects its role as standard infrastructure for transcription stacks. |

### 🔧 Specialized Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | ibm-granite | 456 | 6,054 | A 2B vision-language model for document conversion. It is a compact option for document-processing pipelines. |
| [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b) | google | 461 | 6,108 | A Gemma 4-based model for biology and cell-related text tasks. It continues Google's domain-specialized Gemma line. |
| [google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it) | google | 204 | 1 | An instruction-tuned medical multimodal MoE (26B total, about 4B active) built on Gemma 4. It was only just released, so downloads are minimal. |
| [mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B) | mistralai | 370 | 5,017 | A 1B contrastive embedding model for text and video retrieval. It brings Mistral into multimodal retrieval. |

### 📦 Fine-tunes & Quantizations

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 1,074 | 0 | A GGUF quantization of Qwen4-35B-A3B for local inference. It appeared within days of the base release. |
| [unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) | unsloth | 1,781 | 5,151,924 | A GGUF conversion of Inkling-2-Mini. Its 5.2M downloads are the highest quantization count on the list. |
| [prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) | prism-ml | 1,197 | 962,541 | A 2-bit ternary 27B model in GGUF for llama.cpp. It shows that extreme low-bit models are drawing real usage. |
| [ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF) | ISTA-DASLab | 525 | 261,617 | A mixed-precision GGUF of Inkling-2-Mini made with GSQ and RCO quantization methods. It is a research-grade compression result with 261K downloads. |
| [Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) | Qwen | 253 | 10 | An official FP8 variant of Qwen4-35B-A3B. It is aimed at efficient GPU serving. |
| [alesha-pro/Looped-Qwen3.8-Flash-Next](https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next) | alesha-pro | 270 | 0 | A looped-transformer conversion of a Qwen3.8 model, with vLLM and GGUF support. It tests recurrent-depth ideas on an existing checkpoint. |
| [sliderforthewin/Looped-Qwen3.8-27B](https://huggingface.co/sliderforthewin/Looped-Qwen3.8-27B) | sliderforthewin | 230 | 0 | A looped variant of Qwen3.8-27B with MLX and CUDA support. It targets both Apple silicon and NVIDIA hardware. |
| [poseljacob/Inkling-2-Mini-tweet-v5](https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5) | poseljacob | 340 | 0 | A LoRA of Inkling-2-Mini trained on tweet-style text. Its tags mention AI-detection, so it is likely used to test detectors. |
| [caveman-so/caveling-2-mini](https://huggingface.co/caveman-so/caveling-2-mini) | caveman-so | 214 | 1,409 | A stylistic fine-tune of Inkling-2-Mini that keeps the `inkling2_loop` architecture. It shows how easily the model can be adapted. |
| [harness-hub/Inkling-2-Mini-pi-adapted](https://huggingface.co/harness-hub/Inkling-2-Mini-pi-adapted) | harness-hub | 209 | 814 | A PEFT adapter trained with GRPO and async-GRPO, adapting Inkling-2-Mini to the pi agent harness. It is an example of RL-based agent tuning. |
| [Ashmotv/H3-Style-Transfer-LoRA](https://huggingface.co/Ashmotv/H3-Style-Transfer-LoRA) | Ashmotv | 242 | 12,919 | A video style-transfer LoRA for MiniMax-H3. It extends the H3 ecosystem to video. |
| [OpenUncensored/Ergo-Uncensored](https://huggingface.co/OpenUncensored/Ergo-Uncensored) | OpenUncensored | 254 | 1,637 | An uncensored fine-tune of Amazon's Ergo. It appeared quickly after the base release. |

## 3. Ecosystem Signal

Qwen is the strongest family: Qwen3.8-27B leads in likes, Qwen4-35B-A3B has three entries (base, FP8, Unsloth GGUF), and several community models build on Qwen3.8 (Lumine2, the looped variants). Thinking Machines' Inkling-2-Mini is a second hub. At least six derivatives appear: GGUFs, a research quantization, LoRAs, a stylistic fine-tune and an RL-adapted adapter. MoE with small active parameter counts (3B, 2.5B, 4B) is now the common design for new releases, including in image generation (Nemotron-Labs-Image).

Nearly everything listed is open-weight. MiniMax-H3 derivatives (Sulphur-3, the H3 LoRA) suggest an active open ecosystem there too, though Sulphur-3 carries a non-standard license. Quantization is moving to extremes: ternary 2-bit (Ternary-Bonsai) and mixed-precision GSQ/RCO. Looped or recurrent-depth transformers are also showing up in community conversions. Some entries show 0 or very low downloads next to high likes, which suggests brand-new releases or counters that haven't caught up.

## 4. Worth Exploring

1. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**: An Apache-2.0 multimodal MoE with about 3B active parameters. FP8 and GGUF builds are already available. It is the best candidate for a capable local model.
2. **[prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)**: A 2-bit ternary 27B model with nearly 1M downloads. It is worth testing for quality against memory savings on llama.cpp.
3. **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)**: Its looped architecture and many derivatives (quantizations, LoRAs, RL adapters) make it a good case study in how a base model grows an ecosystem.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*