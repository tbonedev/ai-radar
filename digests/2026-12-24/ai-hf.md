# Hugging Face Trending Models Digest 2026-12-24

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-24 14:36 UTC

---

# Hugging Face Trending Models Digest: 2026-12-24

## Today's Highlights

**Qwen4-35B-A3B** leads the open LLM releases with 11,549 likes, and its GGUF repackagings show far more downloads than the base repo. **Muse-Glimmer-1.5-30B** has the widest spread of variants, with six listings across official, GGUF, NVFP4 and uncensored builds. Mistral's **NemoChonk** previews bring large mixture-of-experts (MoE) models to the list, while DeepSeek, Zhipu (zai-org), Tencent and NVIDIA also have new entries. In generative media, **LTX-2.5** has the most likes of any model this week (17,060), followed outside the LLMs by FLUX 3's ComfyUI build.

*Summaries are based on the listing's names, tags and counts. Model cards, benchmarks and licenses were not checked.*

## Trending Models

### 🧠 Language Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 11,549 | 516,189 | An Apache-2.0 MoE model with image and text input, whose name indicates 35B total and about 3B active parameters. It is the most-liked language model on the list. |
| [DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 4,930 | 195,267 | A dated Flash release in the DeepSeek V4.1 line, tagged for text generation and image-text input. Its 4,930 likes rank second among language models here. |
| [NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 2,615 | 38,728 | A preview conversational MoE model with image input, served through vLLM and tagged for English and French. The "Nano" name covers 95B total parameters, with about 7B active. |
| [Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 1,733 | 54,301 | A 30B conversational model that accepts images and text, supported in Transformers. It is the base for the week's largest cluster of variants. |
| [Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) | nvidia | 982 | 16,410 | A text-generation MoE model on the `nemotron_h` architecture, from NVIDIA's Labs line. Its 30B total and roughly 3B active design puts it in the same size class as Qwen4. |
| [NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) | mistralai | 943 | 9,847 | The larger NemoChonk preview, with 422B total and about 24B active parameters. It adds a server-scale option with image input and vLLM support. |
| [GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) | zai-org | 709 | 4,275 | A new conversational text-generation model in the GLM series. Its `glm_loop` architecture tag is worth checking against the model card. |
| [Relic-Y2K-20B-Chat](https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat) | GeneralReasoning | 498 | 3,951 | A 20B chat model tagged with the `qwen3` architecture. It is drawing early interest, with 498 likes. |
| [SmolSwarm-9B](https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B) | HuggingFaceSwarms | 427 | 2,970 | A 9B model on the `qwen3_5` architecture, tagged for both text generation and image-text input. The name suggests a focus on multi-agent use, though the tags do not confirm it. |
| [Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash) | tencent | 215 | 167 | A Flash model in Tencent's Hunyuan family. With only 167 downloads, it has seen little uptake so far. |

### 🎨 Multimodal & Generation

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 17,060 | 3,709,219 | A video generation model covering image-, text- and video-to-video workflows. It tops the whole list in likes. |
| [flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) | black-forest-labs | 5,711 | 1,088,242 | A ComfyUI-ready FLUX 3 "klein" model for image generation and editing. It has passed one million downloads. |
| [Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 1,674 | 569,254 | A ComfyUI packaging of Ideogram 4.6 dev for image-to-image editing. Its 569,254 downloads point to strong local-workflow demand. |
| [ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 1,435 | 15,587 | A music and song generation model. It is the only audio entry this week. |
| [FLiTo](https://huggingface.co/apple/FLiTo) | apple | 969 | 83,371 | An image-to-3D model that uses Gaussian splatting. MLX support makes it relevant to Apple silicon users. |
| [Minimax-h3_Singularity_V3](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3) | DataifyResearch | 365 | 543,032 | A MiniMax-H3-based video model tagged for reference-to-video and audio-video generation. Its downloads are high relative to its likes. |
| [ActionMeshV2](https://huggingface.co/facebook/ActionMeshV2) | facebook | 250 | 2,067 | A model for animated 3D output, tagged video-to-4D although its pipeline is image-to-3D. It targets animation, a step beyond static meshes. |

### 🔧 Specialized Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [embeddinggemma-biomed](https://huggingface.co/google/embeddinggemma-biomed) | google | 381 | 2,171 | A biomedical embedding model based on the `embedding_gemma2` architecture. It suits retrieval and semantic search over medical and scientific text. |

### 📦 Fine-tunes & Quantizations

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 4,893 | 18,367,321 | An uncensored Qwen4 build for llama.cpp. It has more likes than the other Qwen4 repackagings, but expect weaker safety behavior. |
| [Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,738 | 43,338,531 | Unsloth's GGUF conversion of Qwen4 for local inference. It has the highest download count on the list. |
| [Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,739 | 7,071,656 | A mixed-precision GGUF built with GSQ and RCO quantization. It is attracting substantial use, at more than 7 million downloads. |
| [Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | AtomicChat | 980 | 3,311,434 | An uncensored, mixed-precision GGUF of Muse Glimmer. It out-downloads the official GGUF, and its safety behavior should be evaluated before use. |
| [loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 914 | 432,159 | A ternary GGUF model tagged for conversation and tool use. The name suggests it targets machines with about 6GB of memory. |
| [Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 861 | 2,784,389 | Unsloth's GGUF conversion of Muse Glimmer. It brings the 30B model to llama.cpp-style runtimes and has about 2.8 million downloads. |
| [NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF) | unsloth | 543 | 3,033,715 | A GGUF conversion of the NemoChonk Nano preview. Its 3 million downloads far exceed the base repo's 38,728. |
| [Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF) | meta-models | 464 | 1,573,580 | The publisher's own GGUF release. It offers a first-party option for local deployment. |
| [Mistral-5-Nano-Basalt](https://huggingface.co/jesdga/Mistral-5-Nano-Basalt) | jesdga | 421 | 895,182 | A community quantization of NemoChonk Nano in a "Basalt" format. Despite the repo name, its tags show it is derived from the NemoChonk preview. |
| [Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF) | ISTA-DASLab | 376 | 538,169 | A GSQ/RCO mixed-precision version of Muse Glimmer. It applies the same method as the lab's Qwen4 release. |
| [Muse-Glimmer-1.5-30B-NVFP4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4) | meta-models | 342 | 26,538 | An official NVFP4 build tagged for quantization-aware training and NVIDIA's ModelOpt. It targets efficient inference on NVIDIA hardware. |
| [NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) | nvidia | 213 | 26,381 | NVIDIA's GGUF release of a 4B Nemotron Labs model. It is sized for lightweight local use with llama.cpp. |

## Ecosystem Signal

**Momentum:** Qwen4, Muse Glimmer and NemoChonk drive the most derivative activity, with four, six and four listings respectively. MoE designs are prominent, from 30B to 422B total parameters.

**Openness:** This list covers downloadable weights, so it cannot measure open against proprietary adoption. "Open-weight" also does not guarantee permissive licensing; among these entries, only Qwen4's base listing shows an Apache-2.0 tag.

**Quantization:** Local deployment is a major draw. The three Qwen4 GGUF repos total over 68 million downloads, compared with 516,189 for the base repo, although download counts across formats may not be directly comparable. Publishers including Meta-Models and NVIDIA now ship their own quantized builds. Methods are diversifying through GSQ/RCO, NVFP4, ternary weights and Basalt, while uncensored variants attract significant traffic.

## Worth Exploring

1. **[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**: This is the best first candidate for a general local or self-hosted model, given its permissive license tag, small active-parameter count and broad tooling. Compare the [Unsloth](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) and [GSQ-RCO](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) builds on your own tasks.
2. **[LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**: Its likes and range of video workflows make it the clearest choice for generative media experiments. Check the license and hardware requirements first.
3. **[Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)**: Its official [GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF) and [NVFP4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4) releases, plus community builds, make it a good case study for comparing quantization methods on one base model.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*