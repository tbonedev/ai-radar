# Hugging Face Trending Models Digest 2026-12-09

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-08 19:16 UTC

---

# Hugging Face Trending Models Digest — 2026-12-09

## 1. Today's Highlights

Alibaba's **Qwen4-35B-A3B** dominates the chart: the official release leads with 6,853 likes, and roughly a third of the list is made up of its quantizations, uncensored variants and fine-tunes. Lightricks' **LTX-2.5** posts the highest like count of the day (14,705) and 3.1M downloads, making it the standout in open video generation. Thinking Machines' **Inkling-2-Mini**, Amazon's **Ergo** and Baidu's **Unlimited-SVG** show that big labs are pushing new architectures alongside open-weight releases. Google continues its Gemma 4-based specialization with the CellGemma and MedGemma 2 models.

## 2. Trending Models

### 🧠 Language Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 6,853 | 155,467 | Apache-2.0 multimodal mixture-of-experts model with 35B total and about 3B active parameters. It tops the chart and has spawned most of the day's derivatives. |
| [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) | Amazon-FMR | 2,692 | 31,798 | Conversational text-generation model on a new `ergo` architecture from Amazon. Its 2,692 likes on only 31,798 downloads show strong interest in a new Amazon open release. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,078 | 382,728 | Conversational image-text model with a looped (`inkling2_loop`) architecture. It is the second most-liked model in this group, and its download count is also high. |
| [openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) | openbmb | 989 | 22,164 | Small MoE model with 15B total and 2.5B active parameters, aimed at efficient on-device use. It is a notable edge-friendly release from the MiniCPM line. |
| [black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b) | black-forest-labs | 344 | 2,890 | 8B language model tagged "language-flow" from an image-generation lab. It is trending mostly because of who released it, not because of adoption. |

### 🎨 Multimodal & Generation

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 14,705 | 3,132,479 | Open video model covering image-to-video, text-to-video and video-to-video. It has the most likes of any model today and over 3M downloads. |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 2,768 | 30,993 | Vision-language model built on a DeepSeek-VL-v2 base, apparently for SVG generation. Interest is high for a niche vector-graphics task. |
| [GensPI/Vidu-S3](https://huggingface.co/GensPI/Vidu-S3) | GensPI | 237 | 0 | Avatar and video-editing model (video-to-video). It has no recorded downloads yet, so the likes come from early interest. |
| [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) | kandinskylab | 1,214 | 11,062 | Diffusers-based image super-resolution model. It is the only image-restoration model in the list and has solid likes. |
| [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | CohereLabs | 403 | 3,334 | Second-generation Cohere speech recognition model. Likes are modest, but it is a rare ASR release in a list full of LLMs. |
| [CohereLabs/cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) | CohereLabs | 173 | 2,871 | Smaller "nano" version of the transcription model for lighter deployments. It trends alongside its larger sibling. |
| [Cactus-Compute/mirage](https://huggingface.co/Cactus-Compute/mirage) | Cactus-Compute | 572 | 121,549 | Vision model tagged for image-to-text and zero-shot object detection. Its 121,549 downloads suggest real use in on-device pipelines. |
| [LumineResearch/Lumine2](https://huggingface.co/LumineResearch/Lumine2) | LumineResearch | 604 | 5,097 | Generalist game agent built on Qwen3.5 that plays through keyboard and mouse input. It is trending as an example of computer-use agents. |

### 🔧 Specialized Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b) | google | 706 | 18,170 | Gemma 4-based text model tuned for biology and cell data. It extends Google's domain-specific Gemma line. |
| [google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it) | google | 441 | 6,873 | Instruction-tuned medical model with any-to-any multimodal support. It is the compact member of the MedGemma 2 family. |
| [google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it) | google | 565 | 7,729 | Larger MoE MedGemma 2 variant with 26B total and about 4B active parameters. It is aimed at higher-quality medical image-text reasoning. |
| [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | ibm-granite | 797 | 17,648 | 2B document-conversion vision-language model. It is trending as a small, practical tool for document parsing. |

### 📦 Fine-tunes & Quantizations

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 2,638 | 17,046,819 | GGUF quantizations of Qwen4-35B-A3B. It has the highest download count on the list, at over 17M. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 1,597 | 4,287,411 | Uncensored GGUF build for llama.cpp. It has 4.3M downloads, which shows strong demand for unrestricted local models. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 967 | 951,905 | Research-driven mixed-precision GGUF quantization using GSQ and RCO. It is a quality-focused alternative to standard quants. |
| [Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) | Qwen | 659 | 118,308 | Official FP8 checkpoint for efficient GPU serving. It gives a first-party low-precision option. |
| [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) | orcarouter | 923 | 277,656 | Abliterated GGUF build with refusal behavior removed. It is one of several such variants trending today. |
| [OpenUncensored/Qwen4-35B-A3B-Uncensored](https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored) | OpenUncensored | 472 | 7,888 | Uncensored full-weight fine-tune in safetensors. It is for users who want to quantize or modify it themselves. |
| [OBLITERATUS/Qwen4-35B-A3B-OBLITERATED](https://huggingface.co/OBLITERATUS/Qwen4-35B-A3B-OBLITERATED) | OBLITERATUS | 472 | 147,799 | Abliterated variant offered in both safetensors and GGUF. It has healthy downloads for a community release. |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 399 | 2,251,329 | Abliterated GGUF using an Unsloth Dynamic-style quantization. Its 2.25M downloads far exceed its like count. |
| [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | strata-engine | 566 | 1,024,642 | GGUF build using the "Strata" quantization approach. It passes 1M downloads. |
| [SC117/Qwen4-35B-A3B-abliterated-Strata](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-Strata) | SC117 | 295 | 331,329 | Abliterated model in Strata q4-lite format. It combines two community trends in one release. |
| [sliderforthewin/Looped-Qwen4-35B-A3B](https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B) | sliderforthewin | 310 | 0 | Experimental conversion of Qwen4 into a looped, recurrent-depth transformer. It has no downloads yet, so it is a research curiosity for now. |
| [LPFchan/Qwen4-35B-A3B-Multilingual-Fix-LoRA](https://huggingface.co/LPFchan/Qwen4-35B-A3B-Multilingual-Fix-LoRA) | LPFchan | 171 | 7,874 | PEFT LoRA adapter that targets multilingual weaknesses in the base model. It is a lightweight way to improve non-English output. |
| [dealignai/Qwen4-35B-A3B-UNCENSORED-GGUF](https://huggingface.co/dealignai/Qwen4-35B-A3B-UNCENSORED-GGUF) | dealignai | 229 | 549,089 | Uncensored imatrix-quantized GGUF. It adds to the long list of unrestricted Qwen4 builds. |

## 3. Ecosystem Signal

**Qwen4 is the dominant family.** Seventeen of the 30 entries are Qwen4-35B-A3B or derivatives. Official weights are Apache-2.0, and the community responded with GGUF quants within days. The pattern points to a small-active-parameter MoE (3B active) as the preferred size for local use.

**Open weights lead.** Every model listed is openly downloadable. Large labs (Google, Amazon, IBM, Cohere, Baidu, Thinking Machines) are all releasing weights, and the notable releases include specialist and architecture-novel models as well as general chat models.

**Quantization and "de-alignment" activity is heavy.** At least six uncensored or abliterated variants appear, and several reach very high download counts. Alternative quantization schemes (GSQ-RCO, Strata, Unsloth Dynamic) compete on quality at low bit-widths. Looped or recurrent-depth designs (Inkling-2-Mini and the Looped Qwen4 experiment) hint at a growing interest in compute-adaptive depth.

## 4. Worth Exploring

1. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)** — The reference model for the day. Apache-2.0 and multimodal, with only about 3B parameters active per token, so it should run on modest hardware. It is the right baseline before trying any derivative.
2. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — The most-liked model of the day, with over 3M downloads. It is worth testing for open video generation across text, image and video inputs.
3. **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)** — A looped architecture from a high-profile lab, which makes it useful to study for compute-adaptive reasoning. Its 382,728 downloads mean community tooling should already exist.

---
*This digest is auto-generated by [agents-radar](https://github.com/tbonedev/ai-radar).*