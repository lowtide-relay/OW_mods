# Qwen4-35B-A3B (UD-Q8_K_XL GGUF)

- **Library ID:** `qwen4-35b-a3b-q8_k_xl`
- **Tier:** `core`
- **Hugging Face:** https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF
- **Library Path:** `models/Qwen/Qwen4-35B-A3B/UD-Q8_K_XL`

## Model Type & Specs

- **Type:** High-Precision Sparse MoE LLM with Engram memory table (8-bit GGUF)
- **Architecture:** Qwen4 MoE + Engram (`qwen4exp`), multimodal-capable (vision projector stored in `UD-Q4_K_M` folder)
- **Parameters:** ~56.4B total (35B MoE + Engram lookup table), ~3B active per token
- **Quantization / Precision:** Unsloth Dynamic 8-bit (`UD-Q8_K_XL`)
- **Context Window:** 1,048,576 tokens (1M native)
- **License:** Apache-2.0
- **Disk Size:** ~62.29 GB (2 files)

## What It's Good At

- Near-BF16 accuracy for coding, strict JSON/tool-calling schemas, technical documentation, and analytical writing.
- Eliminates the minor quantization drift occasionally seen at 4-bit on long code edits or dense technical text.
- Fast generation on high-memory unified systems due to ~3B active parameters.

## What It's Not Good At

- Low-memory machines—requires ~65+ GB just for weights before KV cache.
- Not a substitute for a 100B+ class model when deep reasoning capacity is the bottleneck rather than quantization precision.
- Does not bundle its own `mmproj-BF16.gguf` copy (point `--mmproj` to the `UD-Q4_K_M` sibling folder).

## Relevant Information

- Runs on stock `llama.cpp` (`llama-server` / `llama-cli`).
- For vision support, reuse `mmproj-BF16.gguf` from `../UD-Q4_K_M/mmproj-BF16.gguf`.
- Best choice on 96–128 GB systems when you want Qwen4-35B-A3B speed without 4-bit quantization compromises.

## Required Minimum Hardware

- **RAM/VRAM:** 96 GB unified memory or system RAM (or 64 GB unified memory with tight 8K–16K context and quantized KV cache).

## Ideal Hardware

- **Unified memory:** 128 GB high-bandwidth unified memory (e.g., Ryzen AI Max+ 395 or Apple Silicon Ultra/Max 128 GB) with 64K–256K context.
- **Discrete GPU:** 80 GB+ VRAM (e.g., A100/H100 80 GB or RTX PRO 6000 96 GB).
