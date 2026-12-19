# Qwen3-Reranker-0.6B (Original Safetensors)

- **Library ID:** `qwen3-reranker-0.6b-original`
- **Tier:** `originals`
- **Hugging Face:** https://huggingface.co/Qwen/Qwen3-Reranker-0.6B
- **Library Path:** `models/Qwen/Qwen3-Reranker-0.6B/original`

## Model Type & Specs

- **Type:** Full-Precision Cross-Encoder Reranker (Safetensors / Transformers)
- **Architecture:** Qwen3 Reranker (`qwen3`)
- **Parameters:** 0.60B (600M)
- **Quantization / Precision:** Unquantized BF16/FP16 safetensors
- **Context Window:** 40,960 tokens (40K)
- **License:** Apache-2.0
- **Disk Size:** ~1.21 GB (13 files)

## What It's Good At

- Direct integration with Python RAG frameworks (`transformers`, `vLLM`, `FlagEmbedding`, `TEI`) at full precision.
- Fine-tuning domain-specific rerankers or re-quantizing to GGUF.

## What It's Not Good At

- First-stage corpus retrieval or generative chat.
- Direct `llama.cpp` execution (use `qwen3-reranker-0.6b-q8_0` in `core`).

## Relevant Information

- Archival source for `qwen3-reranker-0.6b-q8_0`.

## Required Minimum Hardware

- **RAM/VRAM:** 2–4 GB RAM (CPU-only capable).

## Ideal Hardware

- **RAM/VRAM:** 4–8 GB VRAM GPU for low-latency reranking batches.
