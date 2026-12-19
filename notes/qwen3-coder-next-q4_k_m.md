# Qwen3-Coder-Next (Q4_K_M GGUF)

- **Library ID:** `qwen3-coder-next-q4_k_m`
- **Tier:** `extended`
- **Hugging Face:** https://huggingface.co/Qwen/Qwen3-Coder-Next-GGUF
- **Library Path:** `models/Qwen/Qwen3-Coder-Next/Q4_K_M`

## Model Type & Specs

- **Type:** Coding-Specialized Sparse MoE LLM (Q4_K_M GGUF)
- **Architecture:** Qwen3-Next Hybrid/MoE (`qwen3next`), text-only
- **Parameters:** 79.7B total, ~3B active per token
- **Quantization / Precision:** 4-bit (`Q4_K_M`, 4 split GGUF files)
- **Context Window:** 262,144 tokens (256K native)
- **License:** Apache-2.0
- **Disk Size:** ~48.41 GB (4 files)

## What It's Good At

- Repository-scale coding, refactoring, debugging, and agentic CLI/IDE coding loops (e.g., Cline, Roo, OpenCode, Aider).
- Very fast generation speed for an 80B-class model (~3B active parameters).
- Long-context code comprehension up to 256K tokens.

## What It's Not Good At

- Multimodal/vision tasks (text-only—no `mmproj`).
- Creative writing or non-technical general prose compared to general-purpose models like `Qwen4-35B-A3B` or `Gemma-4-26B-A4B`.

## Relevant Information

- Runs on stock `llama.cpp` (`llama-server` / `llama-cli`), `ollama`, and LM Studio.
- Strong coding alternate to `qwen4-35b-a3b-q4_k_m` when you want a dedicated software-engineering specialist.

## Required Minimum Hardware

- **RAM/VRAM:** 64 GB unified memory or system RAM (or 24 GB VRAM + 48 GB RAM with MoE CPU offload) for 16K–32K context.

## Ideal Hardware

- **Unified memory:** 96–128 GB high-bandwidth unified memory (e.g., Ryzen AI Max+ 395 / Apple Silicon Max/Ultra) for full GPU offload + 128K+ context.
- **Discrete GPU:** 64–80 GB VRAM (e.g., A100/H100 80 GB or dual 32–48 GB GPUs).
