# Qwen3.8-27B (UD-Q4_K_XL GGUF)

- **Library ID:** `qwen3.8-27b-ud-q4_k_xl`
- **Tier:** `extended`
- **Hugging Face:** https://huggingface.co/unsloth/Qwen3.8-27B-GGUF
- **Library Path:** `models/Qwen/Qwen3.8-27B/UD-Q4_K_XL`

## Model Type & Specs

- **Type:** Dense Multimodal LLM (Quantized GGUF + Vision Projector)
- **Architecture:** Qwen3.5/3.8 Dense Transformer (`qwen35`), multimodal (text + vision via `mmproj-BF16.gguf`)
- **Parameters:** 27.3B dense (all parameters active per token)
- **Quantization / Precision:** Unsloth Dynamic 4-bit (`UD-Q4_K_XL`) + BF16 vision projector (`mmproj-BF16.gguf`)
- **Context Window:** 262,144 tokens (256K native)
- **License:** Apache-2.0
- **Disk Size:** ~18.59 GB (2 files)

## What It's Good At

- Strong dense-model coherence, writing consistency, instruction following, and vision-language tasks.
- Ideal baseline for evaluating LoRA/QLoRA fine-tunes trained from `qwen3.8-27b-safetensors`.
- Fits cleanly on a single 24 GB VRAM GPU (with moderate context) or any 32 GB+ unified-memory machine.

## What It's Not Good At

- High token-per-second throughput on bandwidth-limited hardware—all 27B parameters are read every token, making it slower than 35B-A3B MoE models.
- Ultra-low-RAM edge devices (use `gemma-4-e4b-ud-q4_k_xl` or ternary 27B builds like `ternary-bonsai-2.5-27b-q2_0` instead).

## Relevant Information

- Runs on stock `llama.cpp`, `ollama`, and LM Studio.
- Includes `mmproj-BF16.gguf` for image inputs.
- Pairs directly with `qwen3.8-27b-safetensors` in `originals` (the recommended dense fine-tuning and abliteration base).

## Required Minimum Hardware

- **Discrete GPU:** 24 GB VRAM GPU (8K–16K context with Q8_0 KV cache).
- **Unified memory:** 32 GB unified memory (or 32 GB system RAM CPU-only, slow ~2–5 tok/s).

## Ideal Hardware

- **Discrete GPU:** 32–48 GB VRAM GPU (e.g., RTX 5090 32 GB or RTX 6000 Ada) for fast dense generation and 64K+ context.
- **Unified memory:** 64–128 GB high-bandwidth unified memory (e.g., Ryzen AI Max+ 395 / Apple Silicon Max/Ultra).
