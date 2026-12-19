# Cohere Transcribe 2.0 (Original Safetensors)

- **Library ID:** `cohere-transcribe-2.0-original`
- **Tier:** `originals`
- **Hugging Face:** https://huggingface.co/CohereLabs/cohere-transcribe-2.0
- **Library Path:** `models/CohereLabs/cohere-transcribe-2.0/original`

## Model Type & Specs

- **Type:** Full-Precision Speech-to-Text Model with Alignment/CTC Heads (Safetensors)
- **Architecture:** Cohere ASR v2 (`cohere_asr_v2`, includes alignment/CTC heads)
- **Parameters:** 2.15B
- **Quantization / Precision:** Unquantized BF16/FP16 safetensors
- **Context Window:** Segment-level long-form ASR across 14 languages
- **License:** Apache-2.0
- **Disk Size:** ~4.32 GB (46 files)

## What It's Good At

- Maximum transcription accuracy across 14 languages in `transformers` or `vLLM`.
- Access to the full alignment/CTC heads omitted from the GGUF build.
- Fine-tuning or building custom GGUF quantizations.

## What It's Not Good At

- Languages outside its 14-language set.
- Direct `llama.cpp` execution (use `cohere-transcribe-2.0-q8_0` in `core`).

## Relevant Information

- Archival source for `cohere-transcribe-2.0-q8_0`.

## Required Minimum Hardware

- **RAM/VRAM:** 8 GB VRAM GPU or 12 GB system RAM.

## Ideal Hardware

- **RAM/VRAM:** 12–16 GB VRAM GPU or 32 GB unified memory for fast full-precision batch ASR.
