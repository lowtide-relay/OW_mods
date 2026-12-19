# Whisper Large-v3-Turbo (GGML Q8_0)

- **Library ID:** `whisper-large-v3-turbo-ggml-q8_0`
- **Tier:** `core`
- **Hugging Face:** https://huggingface.co/ggerganov/whisper.cpp
- **Library Path:** `models/openai/whisper-large-v3-turbo/ggml-q8_0`

## Model Type & Specs

- **Type:** Automatic Speech Recognition (ASR) / Speech-to-Text Model (GGML Q8_0)
- **Architecture:** Whisper Encoder-Decoder (pruned 4-layer decoder turbo variant)
- **Parameters:** 809M
- **Quantization / Precision:** 8-bit (`Q8_0`, `.bin` GGML format)
- **Context Window:** 30-second audio windows (chunked for arbitrary length)
- **License:** MIT
- **Disk Size:** ~0.87 GB (1 file)

## What It's Good At

- Fast, accurate local speech-to-text in 99+ languages via `whisper.cpp` and Open WebUI.
- Generating subtitles (SRT/VTT) and word-level or segment-level timestamps.
- Voice dictation, meeting transcription, and audio indexing on modest hardware.

## What It's Not Good At

- Absolute lowest word-error-rate on tough accents/noisy audio compared to `cohere-transcribe-2.0-q8_0` (for supported languages).
- Speaker diarization (identifying who spoke when) without a separate diarization pipeline.
- Audio translation (turbo variant is weaker at speech-to-English translation than full `whisper-large-v3`).

## Relevant Information

- Runs natively in `whisper.cpp` (`whisper-cli` / `whisper-server`, included in `software/whisper.cpp`) and Open WebUI.
- Kept alongside `cohere-transcribe-2.0-q8_0` specifically because Whisper provides timestamps/subtitles and broad 99-language coverage.

## Required Minimum Hardware

- **RAM/VRAM:** 2–4 GB RAM (runs faster than real-time on modern CPUs).

## Ideal Hardware

- **RAM/VRAM:** 4 GB VRAM GPU or unified memory (Vulkan/ROCm/CUDA/Metal) for 10x–30x real-time transcription.
