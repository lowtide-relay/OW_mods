# gpt-oss-120b (MXFP4 GGUF)

- **Library ID:** `gpt-oss-120b-mxfp4`
- **Tier:** `extended`
- **Hugging Face:** https://huggingface.co/ggml-org/gpt-oss-120b-GGUF
- **Library Path:** `models/openai/gpt-oss-120b/MXFP4`

## Model Type & Specs

- **Type:** Large Reasoning & Agentic Sparse MoE LLM (Native MXFP4 GGUF)
- **Architecture:** OpenAI `gpt-oss` MoE (`gpt-oss`), text-only, Harmony chat format
- **Parameters:** 116.8B total, ~5.1B active per token
- **Quantization / Precision:** Native `MXFP4` MoE weights + BF16 attention/norms (single 63.4 GB GGUF)
- **Context Window:** 131,072 tokens (128K native)
- **License:** Apache-2.0
- **Disk Size:** ~63.39 GB (1 file)

## What It's Good At

- Strong structured reasoning, safety/risk analysis, and multi-step agentic tool calling with configurable reasoning effort (low/medium/high).
- Zero post-training quantization loss on MoE weights because MXFP4 is the model's native release format.
- Permissive Apache-2.0 license (useful alternative when `Qwen3.8-Flash-Next`'s community license is undesirable) and smaller footprint (~63 GB vs ~95 GB).

## What It's Not Good At

- Multimodal/vision tasks (text-only).
- Creative/uncensored fiction or casual chat—tends to be structured and somewhat conservative in style.
- Legacy frontends that do not properly render the Harmony chat template (`--jinja` required).

## Relevant Information

- Runs on stock `llama.cpp` (`llama-server --jinja` recommended for Harmony reasoning/tool channels).
- Fits comfortably in 96–128 GB unified memory with generous KV cache headroom.

## Required Minimum Hardware

- **RAM/VRAM:** 80–96 GB unified memory or 80 GB VRAM GPU (or 128 GB system RAM CPU-only / partial GPU offload).

## Ideal Hardware

- **Unified memory:** 128 GB high-bandwidth unified memory (e.g., Ryzen AI Max+ 395 / Apple Silicon 128 GB) for full offload + 64K–128K context.
- **Discrete GPU:** 80–96 GB VRAM (e.g., H100/A100 80 GB or RTX PRO 6000 96 GB).
