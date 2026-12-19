# Cohere Transcribe 2.0 (Q8_0 GGUF)

- **Library ID:** `cohere-transcribe-2.0-q8_0`
- **Tier:** `core`
- **Hugging Face:** https://huggingface.co/ggml-org/cohere-transcribe-2.0-GGUF
- **Library Path:** `models/CohereLabs/cohere-transcribe-2.0/Q8_0`

## Model Type & Specs

- **Type:** High-Accuracy Speech-to-Text (ASR) Model (Q8_0 GGUF + Audio Projector)
- **Architecture:** Cohere ASR v2 (`cohere_asr_v2`, audio encoder in `mmproj` + text decoder)
- **Parameters:** ~2.15B total (encoder + decoder)
- **Quantization / Precision:** 8-bit (`Q8_0` GGUF + `mmproj-cohere-transcribe-2.0-Q8_0.gguf`)
- **Context Window:** 4,096 output tokens per segment
- **License:** Apache-2.0
- **Disk Size:** ~2.27 GB (2 files)

## What It's Good At

- State-of-the-art open-weight transcription accuracy across its 14 supported languages.
- Clean punctuation, technical vocabulary, and noisy-audio transcription where Whisper occasionally hallucinates.
- Running directly inside `llama-server` without needing a separate Python/PyTorch stack.

## What It's Not Good At

- Word-level timestamps or SRT/VTT subtitle generation (not supported in the GGUF build—use `whisper-large-v3-turbo-ggml-q8_0` for subtitles).
- Languages outside its 14-language set.
- Speaker diarization.

## Relevant Information

- Requires `llama.cpp` with PR #34034 support; serves OpenAI-compatible `/v1/audio/transcriptions` via `llama-server -m cohere-transcribe-2.0-Q8_0.gguf --mmproj mmproj-cohere-transcribe-2.0-Q8_0.gguf`.
- Full-precision weights including alignment/CTC heads are stored in `originals` (`cohere-transcribe-2.0-original`).

## Required Minimum Hardware

- **RAM/VRAM:** 4–6 GB RAM or VRAM (runs on CPU-only, faster with GPU).

## Ideal Hardware

- **RAM/VRAM:** 6–8 GB VRAM GPU or unified memory (Vulkan/ROCm/CUDA/Metal) for rapid batch transcription.
