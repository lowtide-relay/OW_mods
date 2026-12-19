# gpt-oss-20b (MXFP4 GGUF)

- **Library ID:** `gpt-oss-20b-mxfp4`
- **Tier:** `extended`
- **Hugging Face:** https://huggingface.co/ggml-org/gpt-oss-20b-GGUF
- **Library Path:** `models/openai/gpt-oss-20b/MXFP4`

## Model Type & Specs

- **Type:** Compact Reasoning & Tool-Use Sparse MoE LLM (Native MXFP4 GGUF)
- **Architecture:** OpenAI `gpt-oss` MoE (`gpt-oss`), text-only, Harmony chat format
- **Parameters:** 20.9B total, ~3.6B active per token
- **Quantization / Precision:** Native `MXFP4` MoE weights (single 12.1 GB GGUF)
- **Context Window:** 131,072 tokens (128K native)
- **License:** Apache-2.0
- **Disk Size:** ~12.11 GB (1 file)

## What It's Good At

- Fast local reasoning, structured extraction, and tool calling on 16–24 GB VRAM GPUs or 24–32 GB laptops.
- Testing Harmony prompt templates and agent workflows before deploying `gpt-oss-120b`.
- Cloud/hybrid portability (Bedrock-importable model family).

## What It's Not Good At

- Vision/image tasks (text-only).
- Deep domain knowledge or complex repository-scale coding where 35B–120B models outperform it.

## Relevant Information

- Runs on stock `llama.cpp` (`--jinja` recommended for Harmony format), `ollama`, and LM Studio.
- Pairs with `gpt-oss-20b-original` for fine-tuning experiments.

## Required Minimum Hardware

- **RAM/VRAM:** 16 GB VRAM GPU (8K–16K context) or 24 GB unified/system RAM.

## Ideal Hardware

- **Discrete GPU / Unified memory:** 24 GB VRAM GPU (e.g., RTX 3090/4090/7900 XTX) or 32 GB+ unified memory for very fast generation and full 128K context.
