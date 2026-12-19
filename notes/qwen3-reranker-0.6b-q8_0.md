# Qwen3-Reranker-0.6B (Q8_0 GGUF)

- **Library ID:** `qwen3-reranker-0.6b-q8_0`
- **Tier:** `core`
- **Hugging Face:** https://huggingface.co/ggml-org/Qwen3-Reranker-0.6B-Q8_0-GGUF
- **Library Path:** `models/Qwen/Qwen3-Reranker-0.6B/Q8_0`

## Model Type & Specs

- **Type:** Cross-Encoder Reranker Model for RAG (Q8_0 GGUF)
- **Architecture:** Qwen3 Reranker (`qwen3`)
- **Parameters:** 0.60B (600M)
- **Quantization / Precision:** 8-bit (`Q8_0`)
- **Context Window:** 40,960 tokens (40K)
- **License:** Apache-2.0
- **Disk Size:** ~0.64 GB (1 file)

## What It's Good At

- Re-scoring top-20 to top-100 candidate chunks returned by `qwen3-embedding-0.6b-q8_0` so the most relevant passages reach the LLM.
- Dramatically improving RAG accuracy on dense technical manuals, regulations, and codebases.
- Running concurrently with main LLMs at ~0.64 GB memory cost.

## What It's Not Good At

- First-stage full-corpus indexing (too slow to run across millions of chunks—always retrieve with embeddings first).
- Text generation or chat.

## Relevant Information

- Serve via `llama-server -m <model>.gguf --reranking` (exposes `/v1/rerank`).
- Works seamlessly with Open WebUI's external reranker setting or custom RAG pipelines.

## Required Minimum Hardware

- **RAM/VRAM:** 2 GB RAM (runs cleanly on CPU-only for small top-K batches).

## Ideal Hardware

- **RAM/VRAM:** 2–4 GB VRAM or unified memory for near-instant reranking of 50+ passages.
