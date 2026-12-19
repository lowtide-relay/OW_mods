# Gemma-4-E4B-it (Original BF16 Safetensors)

- **Library ID:** `gemma-4-e4b-original`
- **Tier:** `originals`
- **Hugging Face:** https://huggingface.co/google/gemma-4-E4B-it
- **Library Path:** `models/google/gemma-4-E4B-it/original`

## Model Type & Specs

- **Type:** Full-Precision Compact Multimodal LLM (BF16 Safetensors Source)
- **Architecture:** Gemma 4 E4B (`gemma4`, Effective 4B with Per-Layer Embeddings, text + vision + audio)
- **Parameters:** 8.0B total (~4B effective active)
- **Quantization / Precision:** Unquantized BF16 safetensors (8 files)
- **Context Window:** 131,072 tokens (128K native)
- **License:** Apache-2.0
- **Disk Size:** ~16.02 GB (8 files)

## What It's Good At

- Rapid prototyping of LoRA/full fine-tuning scripts, datasets, and abliteration pipelines before scaling up to 27B+ models.
- Full-precision multimodal (text/vision/audio) inference in PyTorch/Transformers/vLLM.
- Building custom GGUF quantizations.

## What It's Not Good At

- Heavyweight reasoning or deep domain synthesis compared to 27B–180B models.

## Relevant Information

- Master source for `gemma-4-e4b-ud-q4_k_xl` in `core`.
- Small enough (~16 GB) to iterate on training runs in minutes.

## Required Minimum Hardware

- **Inference / QLoRA:** 16–24 GB VRAM GPU or 24–32 GB unified memory.

## Ideal Hardware

- **Full BF16 LoRA / serving:** 24–48 GB VRAM GPU or 64 GB unified memory.
