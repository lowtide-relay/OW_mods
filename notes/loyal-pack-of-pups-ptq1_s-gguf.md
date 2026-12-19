# Loyal AI Pack of Pups (PTQ1_S Ternary GGUF)

- **Library ID:** `loyal-pack-of-pups-ptq1_s-gguf`
- **Tier:** `extended`
- **Hugging Face:** https://huggingface.co/DogukanUrker/Pack-of-Pups-PTQ1_S-GGUF
- **Library Path:** `models/LoyalAI/Pack-of-Pups/PTQ1_S-GGUF`

## Model Type & Specs

- **Type:** Ultra-Compressed Ternary Sparse MoE LLM (PTQ1_S GGUF + Patch & Converter)
- **Architecture:** Qwen4 MoE + Engram (`qwen4exp`), ternary experts (~1.58-bit effective)
- **Parameters:** ~55.5B total (35B MoE + Engram table), ~3B active per token
- **Quantization / Precision:** Bit-exact ternary `PTQ1_S` GGUF repack (~17.1 GB, ~6.9× smaller than 16-bit BF16)
- **Context Window:** 1,048,576 tokens (1M native)
- **License:** Apache-2.0
- **Disk Size:** ~17.13 GB (7 files)

## What It's Good At

- On-device / low-RAM agentic tool use: Loyal reports 92–99% retention vs Qwen4-35B-A3B BF16 on agent benchmarks (τ²-bench 78.8 vs 79.9, τ³-bench 71.9 vs 77.8, BFCL v4 67.2 vs 70.4).
- Running a 35B MoE model in ~3.4 GB active RAM by mmap-streaming experts/Engram from SSD (or ~12.4–15.7 GB fully loaded in RAM).
- Practical laptop, mini-PC, or edge deployment where a 36 GB Q4_K_M model will not fit.

## What It's Not Good At

- Stock `llama.cpp` or AMD Vulkan/ROCm/Apple Metal GPU acceleration (current patch only has x86 AVX2 CPU and CUDA kernels).
- Drop-in plug-and-play via Ollama/LM Studio until upstream `llama.cpp` merges `PTQ1_S` support.
- High-memory 64–128 GB systems where `qwen4-35b-a3b-q4_k_m` or `q8_k_xl` already run natively on GPU at full quality.

## Relevant Information

- Requires building PrismML's `llama.cpp` fork at commit `751851bfd6` (archived in `software/prism-llama.cpp-src`) with `runtime/pack-of-pups-ptq1s-prism.patch` applied from this folder.
- Example CPU build: `cmake -B build && cmake --build build -j --target llama-server`.
- Example low-RAM SSD-streaming launch: `llama-server -m pack-of-pups-PTQ1_S.gguf --n-cpu-moe 40 --load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU --jinja`.
- Includes `convert/` scripts to rebuild the GGUF from `loyal-pack-of-pups-original-pack`.

## Required Minimum Hardware

- **SSD-streaming floor:** 8 GB system RAM (consumes ~3.4 GB active RAM) + fast NVMe SSD + x86-64 AVX2 CPU.
- **Fully in-RAM:** 16–24 GB RAM (or 16–24 GB NVIDIA CUDA GPU).

## Ideal Hardware

- **Best current runtime:** 24 GB NVIDIA CUDA GPU (RTX 3090/4090) OR 32 GB RAM with fast multi-core x86-64 CPU + PCIe Gen4/5 NVMe SSD.
