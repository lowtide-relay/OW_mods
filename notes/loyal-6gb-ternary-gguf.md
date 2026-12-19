# Loyal AI loyal-6gb (TQ1_0 Ternary GGUF)

- **Library ID:** `loyal-6gb-ternary-gguf`
- **Tier:** `extended`
- **Hugging Face:** https://huggingface.co/LoyalAI/loyal-6gb
- **Library Path:** `models/LoyalAI/loyal-6gb/TQ1_0`

## Model Type & Specs

- **Type:** Ultra-Compressed Ternary Dense LLM (TQ1_0 GGUF + Patch)
- **Architecture:** Qwen3.8-27B Dense (`qwen35`), ternary `TQ1_0` with `explicit-post` sign mode, text-only
- **Parameters:** 26.9B dense (all parameters active per token)
- **Quantization / Precision:** Ternary `TQ1_0` (single 6.16 GB GGUF)
- **Context Window:** 262,144 tokens (256K native)
- **License:** Apache-2.0
- **Disk Size:** ~6.16 GB (6 files)

## What It's Good At

- Squeezing a 27B-class agentic model into ~6.2 GB—fits on 8 GB VRAM GPUs, thin-and-light laptops, or high-RAM phones.
- Strong reported agent/tool-use scores: Loyal reports τ² 82.4, BFCL v4 75.0, τ³ 84.2 (exceeding base Qwen3.8-27B BF16 on those benchmarks).

## What It's Not Good At

- Plug-and-play use on stock `llama.cpp`, Ollama, or LM Studio—requires applying the bundled `explicit-post` patch.
- Vision/image tasks (text-only).
- CPU-only speed compared to sparse 3B-active MoE models (all 27B parameters are active per token).

## Relevant Information

- Requires `llama.cpp` patched with `runtime/llama-cpp-explicit-post.patch` (included in this folder, targeting `llama.cpp` commit `1f1e6cb`).
- Both stock `llama.cpp` and the pinned PrismML fork reject `explicit-post` without that patch.
- If you want stock `llama.cpp` + Vulkan/ROCm without patching, use `ternary-bonsai-2.5-27b-q2_0` (7.67 GB) instead.

## Required Minimum Hardware

- **RAM/VRAM:** 8 GB VRAM GPU or 8–12 GB unified/system RAM for 4K–16K context.

## Ideal Hardware

- **Discrete GPU / Unified memory:** 12–16 GB VRAM GPU or 16–24 GB unified memory for comfortable context and smooth speed.
