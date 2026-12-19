# Qwen3-Coder-Next (Original BF16 Safetensors)

- **Library ID:** `qwen3-coder-next-original`
- **Tier:** `extended`
- **Hugging Face:** https://huggingface.co/Qwen/Qwen3-Coder-Next
- **Library Path:** `models/Qwen/Qwen3-Coder-Next/original`

## Model Type & Specs

- **Type:** Full-Precision Coding Sparse MoE LLM (BF16 Safetensors Source)
- **Architecture:** Qwen3-Next MoE (`qwen3_next`), text-only
- **Parameters:** 79.7B total, ~3B active per token
- **Quantization / Precision:** Unquantized BF16 safetensors (51 files, ~159 GB)
- **Context Window:** 262,144 tokens (256K native)
- **License:** Apache-2.0
- **Disk Size:** ~159.38 GB (51 files)

## What It's Good At

- Building custom GGUF/FP8/AWQ/AutoRound quantizations (e.g., Q6_K or Q8_0 for 128 GB machines).
- Full-precision vLLM / SGLang serving on multi-GPU servers.

## What It's Not Good At

- Direct inference on 128 GB machines (159 GB weights exceed 128 GB RAM—use `qwen3-coder-next-q4_k_m` instead).

## Relevant Information

- Master source for `qwen3-coder-next-q4_k_m`.

## Required Minimum Hardware

- **Conversion/quantization:** 128 GB system RAM + ~250 GB NVMe scratch space.
- **BF16 inference:** 192 GB unified memory or 2× 80 GB GPUs (160 GB VRAM, tight).

## Ideal Hardware

- **BF16 inference:** 256 GB unified memory or 3×–4× 80 GB GPUs.
