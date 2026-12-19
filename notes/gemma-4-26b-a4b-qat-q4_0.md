# Gemma-4-26B-A4B-it (Official QAT Q4_0 GGUF)

- **Library ID:** `gemma-4-26b-a4b-qat-q4_0`
- **Tier:** `extended`
- **Hugging Face:** https://huggingface.co/google/gemma-4-26B-A4B-it-qat-q4_0-gguf
- **Library Path:** `models/google/gemma-4-26B-A4B/QAT_Q4_0`

## Model Type & Specs

- **Type:** Multimodal Sparse MoE LLM (Official Quantization-Aware Trained Q4_0 GGUF)
- **Architecture:** Gemma 4 MoE (`gemma4`), multimodal (text + vision projector included)
- **Parameters:** 25.2B–25.8B total, ~4B active per token
- **Quantization / Precision:** Official Google QAT `Q4_0` + bundled vision projector (`mmproj`)
- **Context Window:** 262,144 tokens (256K native)
- **License:** Apache-2.0
- **Disk Size:** ~15.63 GB (2 files)

## What It's Good At

- Natural, articulate writing, summarization, brainstorming, and everyday chat (strong stylistic alternate to Qwen).
- High accuracy for a 4-bit build because it uses official Quantization-Aware Training (QAT).
- Fast generation (~4B active) and compact ~15.6 GB size that fits easily on a 24 GB GPU or 32 GB laptop.

## What It's Not Good At

- Hardcore agentic coding or deep multi-step engineering analysis compared to `Qwen4-35B-A3B`, `Qwen3-Coder-Next`, or `Qwen3.8-Flash-Next`.

## Relevant Information

- Runs on stock `llama.cpp`, `ollama`, and LM Studio with the bundled `mmproj` file.
- Pairs with `gemma-4-26b-a4b-original` in `extended`.

## Required Minimum Hardware

- **RAM/VRAM:** 24 GB VRAM GPU or 24–32 GB unified/system RAM.

## Ideal Hardware

- **Discrete GPU / Unified memory:** 32–48 GB VRAM GPU or 64 GB+ unified memory for fast generation with 64K–256K context.
