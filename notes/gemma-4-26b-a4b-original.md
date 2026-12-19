# Gemma-4-26B-A4B-it (Original BF16 Safetensors)

- **Library ID:** `gemma-4-26b-a4b-original`
- **Tier:** `extended`
- **Hugging Face:** https://huggingface.co/google/gemma-4-26B-A4B-it
- **Library Path:** `models/google/gemma-4-26B-A4B-it/original`

## Model Type & Specs

- **Type:** Full-Precision Multimodal Sparse MoE LLM (BF16 Safetensors Source)
- **Architecture:** Gemma 4 MoE (`gemma4`), native vision + text
- **Parameters:** 25.8B total, ~4B active per token
- **Quantization / Precision:** Unquantized BF16 safetensors (11 files, ~51.6 GB)
- **Context Window:** 262,144 tokens (256K native)
- **License:** Apache-2.0
- **Disk Size:** ~51.64 GB (11 files)

## What It's Good At

- Creating higher-precision GGUF quantizations (e.g., Q6_K / Q8_0) beyond the official Q4_0 QAT build.
- Full-precision vLLM / Transformers serving and abliteration experiments.

## What It's Not Good At

- Everyday local inference on 24–32 GB hardware (use `gemma-4-26b-a4b-qat-q4_0` instead).

## Relevant Information

- Master source for `gemma-4-26b-a4b-qat-q4_0`.

## Required Minimum Hardware

- **Inference / conversion:** 64 GB VRAM or 64–96 GB unified memory/system RAM.

## Ideal Hardware

- **BF16 serving & editing:** 80–96 GB VRAM GPU or 128 GB unified memory.
