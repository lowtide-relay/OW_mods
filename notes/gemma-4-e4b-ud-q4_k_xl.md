# Gemma-4-E4B-it (UD-Q4_K_XL GGUF)

- **Library ID:** `gemma-4-e4b-ud-q4_k_xl`
- **Tier:** `core`
- **Hugging Face:** https://huggingface.co/unsloth/gemma-4-E4B-it-GGUF
- **Library Path:** `models/google/gemma-4-E4B-it/UD-Q4_K_XL`

## Model Type & Specs

- **Type:** Compact Multimodal LLM with Per-Layer Embeddings (Quantized GGUF + Vision Projector)
- **Architecture:** Gemma 4 E4B (`gemma4`, Effective 4B active with Per-Layer Embeddings)
- **Parameters:** ~7.5B–8.0B total (~4B effective active)
- **Quantization / Precision:** Unsloth Dynamic 4-bit (`UD-Q4_K_XL`) + BF16 multimodal projector (`mmproj-BF16.gguf`)
- **Context Window:** 131,072 tokens (128K native)
- **License:** Apache-2.0
- **Disk Size:** ~6.12 GB (2 files)

## What It's Good At

- Fast local chat, summarization, quick Q&A, prompt routing, and lightweight vision tasks on laptops or CPU-only machines.
- Testing inference pipelines, Open WebUI configurations, and agent tool schemas without waiting on large model loads.
- Low power consumption and tiny memory footprint (~6.1 GB on disk).

## What It's Not Good At

- Complex multi-file software engineering, deep safety/systems analysis, or nuanced long-horizon agent workflows.
- Heavy factual recall where 27B–180B models have far greater knowledge density.

## Relevant Information

- Runs on stock `llama.cpp`, `ollama`, and LM Studio (Vulkan, ROCm, CUDA, Metal, or pure CPU).
- Includes `mmproj-BF16.gguf` for multimodal inputs.
- Pairs with `gemma-4-e4b-original` in `originals` for fast fine-tuning experiments.

## Required Minimum Hardware

- **RAM/VRAM:** 8 GB VRAM GPU or 12–16 GB system RAM (CPU-only runs comfortably on modern laptops).

## Ideal Hardware

- **Discrete GPU / Unified memory:** 12–16 GB VRAM GPU or 16–32 GB unified memory for instant load and very high tok/s with full context.
