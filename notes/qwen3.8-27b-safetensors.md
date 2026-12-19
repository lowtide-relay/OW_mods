# Qwen3.8-27B (Original BF16 Safetensors)

- **Library ID:** `qwen3.8-27b-safetensors`
- **Tier:** `originals`
- **Hugging Face:** https://huggingface.co/Qwen/Qwen3.8-27B
- **Library Path:** `models/Qwen/Qwen3.8-27B/original`

## Model Type & Specs

- **Type:** Full-Precision Dense Multimodal LLM (BF16 Safetensors Source)
- **Architecture:** Qwen3.5/3.8 Dense Transformer (`qwen3_5`), native vision + text
- **Parameters:** 27.8B dense
- **Quantization / Precision:** Unquantized BF16 safetensors (31 files)
- **Context Window:** 262,144 tokens (256K native)
- **License:** Apache-2.0
- **Disk Size:** ~55.59 GB (31 files)

## What It's Good At

- LoRA and QLoRA fine-tuning on custom domain datasets (dense architecture trains far more predictably than sparse MoE).
- Clean abliteration / representation editing with Heretic or `llm-abliteration`.
- Re-quantizing custom fine-tunes into GGUF for deployment.

## What It's Not Good At

- Everyday chat/coding inference when quantized `qwen3.8-27b-ud-q4_k_xl` (18.6 GB) gives nearly the same quality at 1/3 the memory.
- Low-VRAM training without 4-bit QLoRA + gradient checkpointing.

## Relevant Information

- Recommended fine-tuning base in this library; pairs with `unsloth-src`, `axolotl-src`, and `wheels-finetune-rocm-linux`.
- Compare fine-tuned outputs against `qwen3.8-27b-ud-q4_k_xl` in `core`.

## Required Minimum Hardware

- **QLoRA fine-tuning:** 24–32 GB VRAM GPU (or 48 GB unified memory) with 4-bit base + gradient checkpointing.
- **Full BF16 LoRA / abliteration / inference:** 64–80 GB VRAM or 96–128 GB unified memory.

## Ideal Hardware

- **Training & serving:** 128 GB high-bandwidth unified memory (e.g., Ryzen AI Max+ 395) or 80–96 GB VRAM workstation GPU (A100/H100/RTX PRO 6000) for fast BF16 LoRA and abliteration.
