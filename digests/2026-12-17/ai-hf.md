# Hugging Face Trending Models Digest 2026-12-17

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-16 17:45 UTC

---

# Hugging Face Trending Models Digest — 2026-12-17

## 1. Today's Highlights

Alibaba's **Qwen4-35B-A3B** dominates the chart: the official release has 10,095 likes, and about a dozen community quantizations, fine-tunes and uncensored variants sit alongside it. DeepSeek's **V4.1-Flash-1214** is the second major open-weight LLM family with a cluster of derivatives. **Lightricks LTX-2.5** is the most-liked model of the day at 15,896 likes and 3,327,061 downloads. Thinking Machines' **Inkling-2-Mini** (4,527 likes) is a notable debut from a new lab. Ideogram, ACE-Music, Cohere and Google's Magenta RealTime each shipped open releases in image, music and speech.

## 2. Trending Models

### 🧠 Language Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 10,095 | 355,962 | Apache-2.0 multimodal mixture-of-experts model with 35B total parameters and roughly 3B active per token. It is trending as the base for most of today's derivatives. |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 3,149 | 44,508 | DeepSeek's latest Flash-tier image-text-to-text model, released on 12/14. It has already drawn GGUF and uncensored variants. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,527 | 516,525 | Conversational MoE model using the new `inkling2_loop` architecture. It draws strong interest for a first-generation release, with 516,525 downloads. |
| [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | thinkingmachines | 473 | 7,124 | Pretrained base checkpoint of Inkling-2-Mini. It is aimed at researchers who want to fine-tune or study the architecture. |
| [Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B) | Nanbeige | 1,624 | 16,770 | Compact 3B text-generation model. It has strong likes for its size, which suggests it is popular for on-device use. |
| [BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base) | BILGEM-AI | 568 | 6,670 | 9B base model built on the Qwen3 architecture by BİLGEM. It is likely aimed at Turkish-language use. |
| [Cloudflare/clef-2](https://huggingface.co/Cloudflare/clef-2) | Cloudflare | 439 | 2,855 | Cloudflare's model built on the `qwen4_moe` architecture. It signals infrastructure vendors adopting Qwen4 as a base. |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 3,410 | 47,014 | Vision-language model on the `deepseek_vl_v2` architecture, tagged for SVG generation. Its 3,410 likes are high relative to its downloads. |

### 🎨 Multimodal & Generation

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 15,896 | 3,327,061 | Open video model covering text-to-video, image-to-video and video-to-video. It is the most-liked model of the day. |
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 1,269 | 8,624 | Open-weight dev release of Ideogram's image model with image-editing support. It is notable as a proprietary lab publishing weights. |
| [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 1,095 | 409,761 | Single-file ComfyUI packaging of Ideogram-4.6-dev. Its 409,761 downloads far exceed the diffusers version, showing the ComfyUI audience. |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 938 | 7,849 | Fast song-generation model in the open music-generation space. It trends on the speed of the Flash variant. |
| [google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3) | google | 604 | 21,217 | Google's real-time music model, shipped in TFLite format for on-device use. It supports text-to-audio and audio-to-audio. |
| [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | CohereLabs | 1,122 | 36,710 | Second-generation open speech recognition model from Cohere. It shows a text-focused lab expanding into audio. |
| [fishaudio/realtime1-mini-thinker](https://huggingface.co/fishaudio/realtime1-mini-thinker) | fishaudio | 237 | 1,128 | Audio-in, text-out "thinker" model for realtime voice agents. It is an early entry in speech-native agent models. |
| [facebook/grog3d](https://huggingface.co/facebook/grog3d) | facebook | 431 | 862 | Sparse-view 3D scene reconstruction model. It has few downloads but draws research interest. |

### 🔧 Specialized Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B) | SteelmanLabs | 539 | 2,962 | Sub-1B vision-language-action model for computer and browser use. It is notable for putting GUI agents in under a billion parameters. |
| [facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base) | facebook | 510 | 52,104 | Brain-decoding model covering EEG and fMRI. It is an unusual neuroscience entry on the list. |

### 📦 Fine-tunes & Quantizations

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,087 | 33,426,285 | Unsloth's GGUF build of Qwen4-35B-A3B. It has the most downloads on the list at 33,426,285. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 3,961 | 13,017,502 | Uncensored GGUF of Qwen4-35B-A3B. It has 13,017,502 downloads, which shows strong demand for unrestricted variants. |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 1,373 | 7,272,867 | Abliterated, uncensored GGUF with dynamic quantization. It has 7,272,867 downloads. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,326 | 5,044,120 | Mixed-precision GGUF using the GSQ and RCO quantization methods. It comes from a research lab, so it also works as a method showcase. |
| [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | strata-engine | 1,162 | 2,134,126 | Community MoE GGUF variant of Qwen4-35B-A3B. It has over 2M downloads. |
| [sergiogmn/Qwen4-35B-A3B-Cyber-GGUF](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF) | sergiogmn | 612 | 1,443,710 | Cybersecurity-oriented imatrix GGUF of Qwen4-35B-A3B. It adds a domain-specialized option to the Qwen4 family. |
| [ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) | ukisai | 598 | 4,901 | Community variant of Qwen4-35B-A3B in safetensors format. It has low downloads for its likes. |
| [shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB](https://huggingface.co/shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB) | shinmegamiboson | 424 | 114,200 | Roughly 3.5-bit trellis quantization that shrinks the model to 10.6GB. It is aimed at consumer GPUs. |
| [banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF](https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF) | banyohavlusu23 | 302 | 211,777 | Coding-focused GGUF distilled from Fable 5 outputs. It shows community distillation from proprietary models. |
| [unsloth/DeepSeek-V4.1-Flash-1214-GGUF](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF) | unsloth | 306 | 550,650 | Unsloth's GGUF build of DeepSeek-V4.1-Flash-1214. It appeared within days of the base release. |
| [OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored](https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored) | OpenUncensored | 446 | 4,032 | Uncensored fine-tune of DeepSeek-V4.1-Flash-1214. It is one of several unrestricted variants of the model. |
| [AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF](https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF) | AtomicChat | 390 | 160,942 | Uncensored GGUF of DeepSeek-V4.1-Flash-1214 using GSQ-RCO quantization. It applies the same recipe AtomicChat used on Qwen4. |

## 3. Ecosystem Signal

Qwen4 is the clear momentum leader. Its derivatives account for about a third of the list, and Cloudflare's clef-2 builds on the `qwen4_moe` architecture. DeepSeek V4.1 is second, with its own GGUF and uncensored variants. Thinking Machines' Inkling-2 shows that new labs can still gain traction with open weights.

Open weights dominate the list. Ideogram, Cohere and Google also published open checkpoints in image, speech and music. Proprietary labs appear mainly through distillation, such as the Fable-5-distilled coding GGUF.

Quantization activity is intense. The GSQ-RCO and trellis-style methods compete with standard GGUF builds. Uncensored and abliterated variants draw heavy downloads, with 13,017,502 on AtomicChat's build. Download counts for GGUF builds far exceed those for the originals, so most users run these models locally.

## 4. Worth Exploring

1. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)** — The reference model for the day's biggest trend. It is Apache-2.0 and active-parameter-light, and it is the base for the many derivatives.
2. **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)** — The `inkling2_loop` architecture is new, and a base checkpoint is available alongside it for study.
3. **[SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B)** — A sub-1B GUI-agent model. It is worth testing for browser automation on very small hardware.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*