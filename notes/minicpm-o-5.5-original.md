# OpenBMB MiniCPM-o 5.5 (Original BF16 Safetensors)

- **Library ID:** `minicpm-o-5.5-original`
- **Tier:** `originals`

## Model Type & Specs

- **Type:** Native Full-Duplex Omni-Modal Agent Model (BF16 Safetensors)
- **Architecture:** Mixture-of-Experts Transformer (40 layers, 256 experts, 8 active per token) with Vision Encoder, Audio Encoder, TTS, and Token2wav Vocoder
- **Parameters:** 35B total, ~3B active per token
- **Quantization / Precision:** Full-precision BF16 safetensors (16 weight shards + configs/tokenizer/processor, custom modeling code, audio/vision/speech assets)
- **Context Window:** 262,144 tokens in the model configuration; practical context depends on available memory
- **Modalities:** Text + Image + Video + Audio input, Text + Speech output
- **Languages:** English, Chinese
- **License:** Apache-2.0
- **Disk Size:** ~73.25 GB (87 files)
- **Source:** [openbmb/MiniCPM-o-5_5](https://huggingface.co/openbmb/MiniCPM-o-5_5), released December 28, 2026

## What It's Good At

- **Full-duplex voice and vision assistant:** Processes live video and audio streams while speaking, reasoning, and calling tools. Supports barge-in (interrupting the model mid-speech) and proactive speech through OmniAgent-Flow and DuFlex.
- **Combining modalities in one model:** Can replace a chain of separate speech-to-text, vision, and text-to-speech models (such as Whisper or Cohere Transcribe, a vision model, and Kokoro) for real-time hands-free conversation.
- **Vendor-reported benchmarks (OpenBMB):** FDB v1.5 86.4 (vs GPT-Live-1 80.1), FDB v3 60.0, Omni-StreamingEval 76.6, MMMU 80.3, IFEval 89.7, Seed-TTS-Eval English WER 2.2%.
- **Canonical BF16 source for customization:** Starting point for fine-tuning voice or vision behavior and for producing custom quantized builds.

## What It's Not Good At

- **Deep reasoning and coding:** Weaker than the library's core models. Vendor-reported GPQA-Diamond is 76.1, compared with ~86.9 for Qwen4-35B-A3B as reported by Artificial Analysis; vendor-reported LiveCodeBench is 57.
- **Safety analysis:** Not a replacement for Qwen4, Muse Glimmer, or NemoChonk for engineering and system safety analysis.
- **Verified performance:** All model benchmarks above other than the Qwen4 comparison are vendor-reported by OpenBMB; no independent benchmarks are available yet.

## Relevant Information

- No GGUF copy of this model is in the library. A GGUF conversion must be made from these weights or downloaded separately to use llama.cpp.
- BF16 runs with Transformers, vLLM/vLLM-Omni, and SGLang-Omni.
- Stock llama.cpp handles text and vision only, from GGUF conversions. Live speech requires OpenBMB's llama.cpp-omni fork ([guide](https://github.com/OpenSQZ/MiniCPM-V-CookBook/blob/main/deployment/llama.cpp-omni/minicpmo_5_5_llamacpp_omni.md)). Vulkan/ROCm support for the omni fork on Strix Halo is unconfirmed, and the fork itself is not stored in this library.
- Transformers requires `trust_remote_code=True` to load the included custom modeling code, plus `transformers>=5.27.0`, accelerate, torch, torchaudio, and `minicpmo-utils>=2.0.5`. TTS and streaming need `minicpmo-utils[all]`, and video processing may need FFmpeg. Gather these dependencies before going offline.
- Includes all 16 weight shards, configs, tokenizer, processor, chat template, custom modeling and duplex code, `assets/token2wav_causal_vocoder/` speech assets, reference audio, and usage examples. Fine-tuning requires LoRA/QLoRA and substantial memory.

## Required Minimum Hardware

- **RAM/VRAM:** ~80+ GB of GPU or unified memory to run BF16 unquantized; fits on a 128 GB Strix Halo unified-memory system with limited context. Fine-tuning needs LoRA/QLoRA and substantial additional memory.
- **Quantized builds:** ~32 GB RAM/VRAM.

## Ideal Hardware

- **GPU / Unified memory:** 128 GB unified memory (Framework Desktop Strix Halo 128 GB) or a 96 GB+ GPU.
