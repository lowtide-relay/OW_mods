# Qwen3-Embedding-0.6B (Q8_0 GGUF)

- **Library ID:** `qwen3-embedding-0.6b-q8_0`
- **Tier:** `core`
- **Hugging Face:** https://huggingface.co/Qwen/Qwen3-Embedding-0.6B-GGUF
- **Library Path:** `models/Qwen/Qwen3-Embedding-0.6B/Q8_0`

## Model Type & Specs

- **Type:** Text Embedding Model for RAG & Semantic Search (Q8_0 GGUF)
- **Architecture:** Qwen3 Dense Embedding (`qwen3`)
- **Parameters:** 0.60B (600M)
- **Quantization / Precision:** 8-bit (`Q8_0`)
- **Context Window:** 32,768 tokens (32K)
- **License:** Apache-2.0
- **Disk Size:** ~0.64 GB (1 file)

## What It's Good At

- Vectorizing documents, code, and manuals for Retrieval-Augmented Generation (RAG) in Open WebUI or custom vector databases.
- Multilingual semantic search and long-chunk retrieval (up to 32K tokens).
- Running continuously alongside main chat LLMs with negligible memory usage (~0.64 GB).

## What It's Not Good At

- Text generation or chat—this is strictly an embedding encoder, not a generative LLM.
- Fine-grained pairwise relevance scoring on top-K retrieved chunks (pair it with `qwen3-reranker-0.6b-q8_0` for best RAG precision).

## Relevant Information

- Serve via `llama-server -m <model>.gguf --embedding --pooling last` (exposes OpenAI-compatible `/v1/embeddings`).
- Integrates directly into Open WebUI as the RAG embedding engine.
- Supports instruction-prefixed queries and Matryoshka dimension truncation (up to 1024-dim).

## Required Minimum Hardware

- **RAM/VRAM:** 2 GB RAM (runs fast even on CPU-only).

## Ideal Hardware

- **RAM/VRAM:** 2–4 GB VRAM or unified memory (sub-millisecond per chunk on any modern GPU or APU).
