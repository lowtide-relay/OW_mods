# Whisper Large-v3-Turbo (Original Safetensors)

- **Library ID:** `whisper-large-v3-turbo-original`
- **Tier:** `originals`
- **Hugging Face:** https://huggingface.co/openai/whisper-large-v3-turbo
- **Library Path:** `models/openai/whisper-large-v3-turbo/original`

## Model Type & Specs

- **Type:** Full-Precision Speech-to-Text Model (Safetensors / Transformers)
- **Architecture:** Whisper Encoder-Decoder (`whisper`)
- **Parameters:** 809M
- **Quantization / Precision:** Unquantized FP16/FP32 safetensors
- **Context Window:** 30-second audio windows
- **License:** MIT
- **Disk Size:** ~1.62 GB (12 files)

## What It's Good At

- Python ASR workflows (`transformers`, `faster-whisper` conversion, `WhisperX` forced alignment & speaker diarization).
- Fine-tuning Whisper on specialized technical jargon, aviation/radio phraseology, or noisy audio.
- Converting to custom GGML/CTranslate2 formats.

## What It's Not Good At

- Direct `whisper.cpp` execution without conversion (use `whisper-large-v3-turbo-ggml-q8_0` in `core`).

## Relevant Information

- Archival source for `whisper-large-v3-turbo-ggml-q8_0`.

## Required Minimum Hardware

- **RAM/VRAM:** 4 GB RAM or 4 GB VRAM GPU.

## Ideal Hardware

- **RAM/VRAM:** 8 GB VRAM GPU (FP16/BF16 with Flash Attention / SDPA for very fast batch transcription).
