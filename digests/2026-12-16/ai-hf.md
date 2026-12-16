# Hugging Face Trending Models Digest 2026-12-16

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-16 02:46 UTC

---

# Hugging Face Trending Models Digest — 2026-12-16

## Today's Highlights

Qwen4-35B-A3B dominates the board: the official release has 9,957 likes, and roughly a dozen community GGUF, abliterated and quantized derivatives trail it. Lightricks' LTX-2.5 is the most-liked model of the day at 15,816 likes, with 3.3M downloads. DeepSeek-V4.1-Flash-1214 shipped alongside Unsloth GGUFs and an uncensored fine-tune. Thinking Machines' Inkling-2-Mini (4,514 likes) and Amazon's Ergo (3,268 likes) are notable new entrants from labs that rarely appear on this list.

## Trending Models

### 🧠 Language Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 9,957 | 331,870 | Apache-2.0 multimodal MoE with 35B total and about 3B active parameters. It is the base for most of today's derivatives, which explains the likes. |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 2,884 | 22,018 | Latest Flash-tier DeepSeek release with image-text-to-text support. It already has GGUF and uncensored derivatives. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,514 | 499,565 | Conversational MoE model using a new `inkling2_loop` architecture. It has strong adoption for a first release, at nearly 500K downloads. |
| [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | thinkingmachines | 456 | 5,783 | Base checkpoint of Inkling-2-Mini, released for researchers. It suits continued pretraining and custom fine-tuning. |
| [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) | Amazon-FMR | 3,268 | 58,692 | Conversational text-generation model from Amazon's foundation model research group. Its 3,268 likes are high for a lab not usually seen in open-weight trending. |
| [Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B) | Nanbeige | 1,603 | 14,787 | Compact 3B LLM in the Nanbeige4 line. It is trending as a small-model option for edge use. |
| [BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base) | BILGEM-AI | 552 | 5,710 | 9B base model built on the Qwen3 architecture from Türkiye's BİLGEM institute. It is notable as a regional, sovereign-model effort. |
| [Cloudflare/clef-2](https://huggingface.co/Cloudflare/clef-2) | Cloudflare | 413 | 2,170 | Qwen4-MoE-based multimodal model from Cloudflare. It is an unusual open release from an infrastructure company. |

### 🎨 Multimodal & Generation

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 15,816 | 3,297,334 | Open video model covering image-to-video, text-to-video and video-to-video. It leads the list in likes and has 3.3M downloads. |
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 1,224 | 7,989 | Open dev release of Ideogram's image generation and editing model. It is trending because Ideogram's models were previously closed. |
| [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 1,053 | 384,341 | Single-file ComfyUI packaging of Ideogram-4.6-dev. Its 384K downloads show most users run it through ComfyUI. |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 888 | 6,745 | Fast song-generation model for text-to-music. It is the open music-generation entry of the day. |
| [google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3) | google | 596 | 19,452 | Real-time music model with a TFLite build. It supports text-to-audio and audio-to-audio. |
| [facebook/grog3d](https://huggingface.co/facebook/grog3d) | facebook | 416 | 746 | Image-to-3D model for scene reconstruction from sparse views. Downloads are low, so interest is mostly from researchers. |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 3,377 | 44,080 | Vision-language model built on a DeepSeek-VL-v2 backbone for SVG generation. It has 3,377 likes with modest downloads. |

### 🔧 Specialized Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | CohereLabs | 1,103 | 33,259 | Second-generation speech recognition model from Cohere. It is the only ASR release on today's list. |
| [SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B) | SteelmanLabs | 506 | 1,572 | Sub-1B vision-language-action model for computer use and GUI agents. It is trending because it targets browser automation at a very small size. |
| [facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base) | facebook | 494 | 44,496 | Brain-decoding model for EEG and fMRI signals. It is the most unusual release of the day. |

### 📦 Fine-tunes & Quantizations

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,047 | 31,858,394 | Unsloth's GGUF build of Qwen4-35B-A3B. It has the most downloads in the set, at 31.9M. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 3,856 | 12,116,254 | Uncensored GGUF of Qwen4-35B-A3B. It has over 12M downloads. |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 1,318 | 6,740,275 | Abliterated GGUF of Qwen4-35B-A3B using Unsloth Dynamic quantization. It has 6.7M downloads. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,288 | 4,766,974 | Mixed-precision GGUF using the GSQ and RCO quantization methods. It is a research-lab entry in a field of mostly community quants. |
| [jesdga/Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt) | jesdga | 873 | 4,162,992 | Quantized MoE derivative of Qwen4-35B-A3B, tagged "basalt". It has 4.2M downloads. |
| [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | strata-engine | 1,149 | 2,022,576 | MoE GGUF variant of Qwen4-35B-A3B tagged "strata". It has 2.0M downloads. |
| [huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF) | huihui-ai | 480 | 1,655,161 | Abliterated GGUF from huihui-ai, a regular publisher of abliterated models. It has 1.7M downloads. |
| [sergiogmn/Qwen4-35B-A3B-Cyber-GGUF](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF) | sergiogmn | 599 | 1,241,772 | Cyber-focused imatrix GGUF of Qwen4-35B-A3B using GSQ. It has 1.2M downloads. |
| [shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB](https://huggingface.co/shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB) | shinmegamiboson | 416 | 107,592 | Trellis-quantized Qwen4-35B-A3B at about 3.5 bits per weight, 10.6GB in size. It is small enough for consumer GPUs. |
| [unsloth/DeepSeek-V4.1-Flash-1214-GGUF](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF) | unsloth | 259 | 32,508 | Unsloth GGUF of DeepSeek-V4.1-Flash-1214. It follows the same day-one quantization pattern as Qwen4. |
| [OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored](https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored) | OpenUncensored | 398 | 1,966 | Uncensored fine-tune of DeepSeek-V4.1-Flash-1214. It shows that uncensored variants appear within days of a release. |
| [ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) | ukisai | 582 | 4,050 | Community derivative of Qwen4-35B-A3B. It has low downloads for now. |

## Ecosystem Signal

Qwen4 is the dominant family: 14 of the 30 trending entries are the official model or a derivative of it, and their downloads are in the tens of millions. Its Apache-2.0 license and the efficient 35B/3B-active MoE design make it easy to quantize, abliterate and specialize. DeepSeek-V4.1-Flash follows the same pattern, with an Unsloth GGUF and an uncensored variant. Open weights dominate across modalities, with LTX-2.5, Ideogram-4.6-dev and magenta-realtime-3 as examples. Ideogram's open release is a notable shift. Quantization is diversifying beyond standard GGUF into GSQ-RCO, Unsloth Dynamic, imatrix and trellis methods, with a clear push toward consumer-GPU sizes. Abliterated and uncensored fine-tunes remain popular, and several have millions of downloads.

## Worth Exploring

1. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)** — It is the base for most of the ecosystem, and its Apache-2.0 license and about 3B active parameters make it practical to run locally. Study it first to understand the derivatives.
2. **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)** — It uses a new `inkling2_loop` architecture and has a base checkpoint for comparison. It is worth testing for the architecture and its fast adoption.
3. **[SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B)** — A sub-1B model for GUI and browser agents. If it holds up, it points toward cheap on-device computer-use agents.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*