# gpt-oss-120b (Original Release Safetensors)

- **Library ID:** `gpt-oss-120b-original`
- **Tier:** `extended`
- **Hugging Face:** https://huggingface.co/openai/gpt-oss-120b
- **Library Path:** `models/openai/gpt-oss-120b/original`

## Model Type & Specs

- **Type:** Original Release Large Sparse MoE LLM (MXFP4 MoE + BF16 Safetensors)
- **Architecture:** OpenAI `gpt-oss` MoE (`gpt_oss`), text-only
- **Parameters:** 116.8B total, ~5.1B active per token
- **Quantization / Precision:** Native MXFP4 MoE + BF16 attention/norms (top-level safetensors, ~65.3 GB)
- **Context Window:** 131,072 tokens (128K native)
- **License:** Apache-2.0
- **Disk Size:** ~65.28 GB (25 files)

## What It's Good At

- Serving directly in `vLLM`, `SGLang`, or `transformers` on 80 GB+ GPUs or high-memory unified systems.
- Archival canonical source for re-converting to GGUF or experimenting with fine-tuning/LoRA.

## What It's Not Good At

- Direct `llama.cpp` inference (use `gpt-oss-120b-mxfp4` GGUF instead).
- Multimodal/vision tasks (text-only).

## Relevant Information

- Because `gpt-oss-120b` ships natively in MXFP4, the original safetensors folder (~65.3 GB) is almost the same size as the GGUF (~63.4 GB).

## Required Minimum Hardware

- **Serving (vLLM/Transformers):** 80 GB VRAM GPU (e.g., H100/A100 80 GB) or 96–128 GB unified memory.

## Ideal Hardware

- **Serving:** 96–160 GB VRAM (e.g., RTX PRO 6000 96 GB or 2× 80 GB GPUs) or 128 GB+ unified memory.
