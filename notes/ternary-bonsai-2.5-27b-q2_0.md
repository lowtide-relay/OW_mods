# Ternary-Bonsai-2.5-27B (Q2_0 GGUF)

- **Library ID:** `ternary-bonsai-2.5-27b-q2_0`
- **Tier:** `extended`
- **Hugging Face:** https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF
- **Library Path:** `models/prism-ml/Ternary-Bonsai-2.5-27B/Q2_0`

## Model Type & Specs

- **Type:** Ultra-Compressed Ternary Dense LLM (Q2_0-Packed GGUF)
- **Architecture:** Qwen3.8-27B Dense (`qwen35`), ternary weights (1.76 bpw), text-only
- **Parameters:** 26.9B dense (all parameters active per token)
- **Quantization / Precision:** Ternary 1.76 bpw packed in `Q2_0` GGUF container (7.67 GB)
- **Context Window:** 262,144 tokens (256K native)
- **License:** Apache-2.0
- **Disk Size:** ~7.67 GB (1 file)

## What It's Good At

- Running a 27B-class agentic tool-calling model on 8–12 GB VRAM GPUs or 16 GB laptops right out of the box.
- Remarkably high tool-calling retention: PrismML reports FP16-level average tool calling (77.2 vs 77.7 across τ², τ³, BFCL v3/v4, AppWorld) and ~90% of FP16 on agentic coding.
- Works on stock `llama.cpp` (b11556+) including Vulkan, ROCm, CUDA, Metal, and CPU—no custom patches needed.

## What It's Not Good At

- Dense 27B compute cost—unlike 35B-A3B MoE models, all 27B weights are evaluated every token, so CPU-only generation is slower than an A3B MoE.
- Vision/image tasks (text-only; no `mmproj` bundled).
- Nuanced prose or fine-grained factual recall compared to `qwen3.8-27b-ud-q4_k_xl` (18.6 GB) when you have 24 GB+ memory.

## Relevant Information

- Requires stock `llama.cpp` build `b11556` or newer.
- Best plug-and-play ternary model in the library today if you need Vulkan/ROCm/Metal GPU support without compiling patched forks.

## Required Minimum Hardware

- **Discrete GPU:** 10–12 GB VRAM GPU (or 8 GB VRAM with partial offload) for 8K–16K context.
- **Unified / CPU:** 12–16 GB RAM.

## Ideal Hardware

- **Discrete GPU / Unified memory:** 16–24 GB VRAM GPU (Vulkan/ROCm/CUDA) or 24–32 GB unified memory for fast generation and 64K+ context.
