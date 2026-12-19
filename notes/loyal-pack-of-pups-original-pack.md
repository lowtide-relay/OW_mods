# Loyal AI Pack of Pups (Original Pack Format)

- **Library ID:** `loyal-pack-of-pups-original-pack`
- **Tier:** `extended`
- **Hugging Face:** https://huggingface.co/LoyalAI/Pack-of-Pups
- **Library Path:** `models/LoyalAI/Pack-of-Pups/original-pack`

## Model Type & Specs

- **Type:** Ultra-Compressed Ternary Sparse MoE LLM (Canonical Loyal Pack Format)
- **Architecture:** Qwen4 MoE + Engram (`qwen4_moe`), ternary experts + 128 `lookup/*.tern` Engram shards
- **Parameters:** ~55.5B total (35B MoE + Engram), ~3B active per token
- **Quantization / Precision:** Custom `pack-of-pups` ternary format (~16.05 GB packed; expands to ~112 GB BF16)
- **Context Window:** 1,048,576 tokens (1M native)
- **License:** Apache-2.0
- **Disk Size:** ~16.05 GB (151 files)

## What It's Good At

- Archival canonical source from Loyal AI for converting into future official GGUF/MLX/Vulkan/ROCm ternary runtimes as they ship.
- Unpacking via bundled `unpack.py` into a standard ~112 GB BF16 directory for evaluation or serving in `vLLM`.

## What It's Not Good At

- Direct `llama.cpp` inference—stock and patched `llama.cpp` cannot load `.tern` shards directly (use `loyal-pack-of-pups-ptq1_s-gguf` for `llama.cpp`).
- Low-storage machines if unpacked (unpacking requires ~112 GB additional disk space).

## Relevant Information

- Kept alongside `loyal-pack-of-pups-ptq1_s-gguf` so you always have the untouched upstream release.
- Loyal AI reports ~3.4 GB streaming RAM and 92–99% Qwen4-35B-A3B retention on agent/tool benchmarks.

## Required Minimum Hardware

- **Storage/conversion:** 16–32 GB RAM + ~130 GB free SSD space if running `unpack.py`.
- **Unpacked vLLM serving:** 128 GB+ unified memory or 2× 80 GB GPUs.

## Ideal Hardware

- **vLLM evaluation / future native runtimes:** 160 GB+ VRAM (unpacked) or wait for native ternary runtime support (16–32 GB RAM).
