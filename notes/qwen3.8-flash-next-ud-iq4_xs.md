# Qwen3.8-Flash-Next (UD-IQ4_XS GGUF)

- **Library ID:** `qwen3.8-flash-next-ud-iq4_xs`
- **Tier:** `extended`
- **Hugging Face:** https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF
- **Library Path:** `models/Qwen/Qwen3.8-Flash-Next/UD-IQ4_XS`

## Model Type & Specs

- **Type:** Large Multimodal Sparse MoE Reasoning LLM (4-bit Dynamic GGUF + Vision Projector)
- **Architecture:** Qwen4-family MoE (`qwen4exp`), multimodal (text + vision via `mmproj-BF16.gguf`)
- **Parameters:** ~176.9B total (125B MoE + Engram/table), ~6B active per token
- **Quantization / Precision:** Unsloth Dynamic ~4-bit (`UD-IQ4_XS`) + BF16 vision projector (`mmproj-BF16.gguf`)
- **Context Window:** 262,144 tokens (256K native)
- **License:** Qwen Community License 1.0 (check terms)
- **Disk Size:** ~94.58 GB (5 files)

## What It's Good At

- Deep technical analysis, structured engineering safety work (FMEA, FHA, fault-tree/SSA reasoning), and complex multi-constraint planning.
- High knowledge breadth and strong multimodal document/diagram comprehension with `mmproj-BF16.gguf`.
- Surprisingly usable generation speed for a ~180B model because only ~6B parameters activate per token.

## What It's Not Good At

- Quick low-latency chat or running alongside memory-heavy desktop apps on a 128 GB system (leaves tight headroom).
- Systems with under 96–100 GB of allocatable GPU/unified memory.
- Strict permissive-only commercial deployments without checking Qwen Community License 1.0 terms.

## Relevant Information

- Runs on stock `llama.cpp` (`llama-server` / `llama-cli`).
- Needs ~100 GB of GPU/unified memory; best run headless (without a heavy desktop compositor or other models loaded).
- Use quantized KV cache (`-ctk q8_0 -ctv q8_0`) to preserve room for longer contexts on 128 GB systems.
- Verify `Qwen Community License 1.0` terms if used commercially.

## Required Minimum Hardware

- **Unified memory:** 128 GB unified memory (headless/minimal OS overhead, ~100–110 GB GPU-allocatable) at 16K–32K context.
- **CPU-offload fallback:** 128 GB system RAM + 24–48 GB VRAM GPU (partial expert offload, noticeably slower).

## Ideal Hardware

- **Unified memory:** 192–256 GB+ high-bandwidth unified memory (e.g., Apple Silicon Ultra 192–512 GB) for full 128K–256K context.
- **Discrete GPU:** Dual 80 GB GPUs or 128 GB+ VRAM workstation/server.
