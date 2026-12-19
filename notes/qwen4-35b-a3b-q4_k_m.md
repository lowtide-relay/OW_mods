# Qwen4-35B-A3B (UD-Q4_K_M GGUF)

- **Library ID:** `qwen4-35b-a3b-q4_k_m`
- **Tier:** `core`
- **Hugging Face:** https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF
- **Library Path:** `models/Qwen/Qwen4-35B-A3B/UD-Q4_K_M`

## Model Type & Specs

- **Type:** Multimodal Sparse Mixture-of-Experts (MoE) LLM with Engram memory table (Quantized GGUF + Vision Projector)
- **Architecture:** Qwen4 MoE + Engram (`qwen4exp`), multimodal (text + vision via `mmproj-BF16.gguf`)
- **Parameters:** ~56.4B total (35B MoE + Engram lookup table), ~3B active per token
- **Quantization / Precision:** Unsloth Dynamic 4-bit (`UD-Q4_K_M`) + BF16 vision projector (`mmproj-BF16.gguf`)
- **Context Window:** 1,048,576 tokens (1M native)
- **License:** Apache-2.0
- **Disk Size:** ~36.09 GB (3 files)

## What It's Good At

- General-purpose daily driver for coding, agentic tool calling, technical writing, and chat.
- Fast token generation despite high total capacity because only ~3B parameters are active per token.
- Multimodal image understanding (diagrams, screenshots, scanned documents) using the bundled `mmproj-BF16.gguf`.
- Very long-context tasks (up to 1M native context, practical 64K–256K depending on available RAM/VRAM).

## What It's Not Good At

- Maximum-nuance reasoning or complex multi-step safety/systems analysis compared to larger models like `Qwen3.8-Flash-Next` (180B) or `gpt-oss-120b`.
- Not the highest-fidelity quantization of this model—use `qwen4-35b-a3b-q8_k_xl` when memory allows and subtle accuracy matters.
- Not suitable as a training/fine-tuning base (use `qwen4-35b-a3b-original` or dense `qwen3.8-27b-safetensors` instead).

## Relevant Information

- Runs on stock `llama.cpp` (`llama-server` / `llama-cli`), `ollama`, and LM Studio.
- Includes `mmproj-BF16.gguf` in this folder; pass `--mmproj mmproj-BF16.gguf` in `llama-server` to enable vision.
- Also serves as the vision projector source for `qwen4-35b-a3b-q8_k_xl`.
- Optional speculative decoding draft head available in `extended` (`qwen4-35b-a3b-mtp-draft`).
- Because of the Engram lookup table, CPU offloading of `per_layer_token_embd` or mmap streaming can dramatically reduce GPU VRAM pressure with minimal speed loss.

## Required Minimum Hardware

- **RAM/VRAM:** 48 GB unified memory or system RAM (or 24 GB VRAM GPU + 32 GB system RAM with MoE/Engram CPU offload) for usable 16K–32K context.
- **CPU-only floor:** 48 GB RAM with modern AVX2/AVX-512 CPU (usable speeds thanks to ~3B active params, though prompt processing is slower).

## Ideal Hardware

- **Unified memory:** 64–128 GB high-bandwidth unified memory (e.g., Ryzen AI Max+ 395 or Apple Silicon M-series Max/Ultra) for full GPU offload + 128K–256K KV cache.
- **Discrete GPU:** 48 GB VRAM (e.g., RTX 6000 Ada / dual 24 GB GPUs) for fast prompt ingestion and high tok/s.
