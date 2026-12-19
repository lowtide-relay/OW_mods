# gpt-oss-20b (Original Release Safetensors)

- **Library ID:** `gpt-oss-20b-original`
- **Tier:** `extended`
- **Hugging Face:** https://huggingface.co/openai/gpt-oss-20b
- **Library Path:** `models/openai/gpt-oss-20b/original`

## Model Type & Specs

- **Type:** Original Release Compact Sparse MoE LLM (MXFP4 MoE + BF16 Safetensors)
- **Architecture:** OpenAI `gpt-oss` MoE (`gpt_oss`), text-only
- **Parameters:** 20.9B total, ~3.6B active per token
- **Quantization / Precision:** Native MXFP4 MoE + BF16 attention/norms (top-level safetensors, ~13.8 GB)
- **Context Window:** 131,072 tokens (128K native)
- **License:** Apache-2.0
- **Disk Size:** ~13.79 GB (13 files)

## What It's Good At

- Serving in `vLLM` / `transformers` on a single 24 GB GPU.
- Fine-tuning experiments on an Apache-2.0 reasoning MoE model that is also cloud/Bedrock-importable.

## What It's Not Good At

- Direct `llama.cpp` inference (use `gpt-oss-20b-mxfp4` GGUF).
- Vision tasks (text-only).

## Relevant Information

- Pairs with `gpt-oss-20b-mxfp4` and `unsloth-src`.

## Required Minimum Hardware

- **Inference / QLoRA:** 16–24 GB VRAM GPU or 24–32 GB unified memory.

## Ideal Hardware

- **Inference & fine-tuning:** 24–48 GB VRAM GPU or 64 GB unified memory.
