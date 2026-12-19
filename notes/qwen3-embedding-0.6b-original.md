# Qwen3-Embedding-0.6B (Original Safetensors)

- **Library ID:** `qwen3-embedding-0.6b-original`
- **Tier:** `originals`
- **Hugging Face:** https://huggingface.co/Qwen/Qwen3-Embedding-0.6B
- **Library Path:** `models/Qwen/Qwen3-Embedding-0.6B/original`

## Model Type & Specs

- **Type:** Full-Precision Text Embedding Model (Safetensors / Sentence-Transformers)
- **Architecture:** Qwen3 Dense Embedding (`qwen3`)
- **Parameters:** 0.60B (600M)
- **Quantization / Precision:** Unquantized BF16/FP16 safetensors
- **Context Window:** 32,768 tokens (32K)
- **License:** Apache-2.0
- **Disk Size:** ~1.21 GB (11 files)

## What It's Good At

- Direct use in Python (`sentence-transformers`, `transformers`, `vLLM`, `TEI`) without GGUF conversion.
- Domain-specific contrastive fine-tuning of embeddings on proprietary technical glossaries or manuals.
- Re-quantizing to GGUF if needed.

## What It's Not Good At

- Text generation or chat.
- Running via `llama.cpp` directly (use `qwen3-embedding-0.6b-q8_0` in `core` for `llama-server`).

## Relevant Information

- Archival source for `qwen3-embedding-0.6b-q8_0`.
- Supports custom task instruction prefixes and Matryoshka embedding dimensions.

## Required Minimum Hardware

- **RAM/VRAM:** 2–4 GB RAM (CPU-only works for small corpora).

## Ideal Hardware

- **RAM/VRAM:** 4–8 GB VRAM GPU for high-throughput bulk document indexing.
