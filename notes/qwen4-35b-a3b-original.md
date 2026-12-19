# Qwen4-35B-A3B (Original BF16 Safetensors)

- **Library ID:** `qwen4-35b-a3b-original`
- **Tier:** `originals`
- **Hugging Face:** https://huggingface.co/Qwen/Qwen4-35B-A3B
- **Library Path:** `models/Qwen/Qwen4-35B-A3B/original`

## Model Type & Specs

- **Type:** Full-Precision Multimodal Sparse MoE LLM (BF16 Safetensors Source)
- **Architecture:** Qwen4 MoE + Engram (`qwen4_moe`), native vision + text
- **Parameters:** ~56.8B total (35B MoE + Engram table), ~3B active per token
- **Quantization / Precision:** Unquantized BF16 safetensors (54 files)
- **Context Window:** 1,048,576 tokens (1M native)
- **License:** Apache-2.0
- **Disk Size:** ~113.68 GB (54 files)

## What It's Good At

- Creating custom GGUF/EXL2/AWQ/AutoRound/imatrix quantizations using `llama.cpp` conversion tools.
- Running abliteration or weight-editing workflows before re-quantizing to GGUF.
- Serving at full precision in vLLM / SGLang / Transformers on multi-GPU or large unified-memory servers.

## What It's Not Good At

- Day-to-day local inference on 64–128 GB machines—use `qwen4-35b-a3b-q4_k_m` or `qwen4-35b-a3b-q8_k_xl` instead.
- Simple single-GPU LoRA fine-tuning (MoE routing makes LoRA trickier and heavier than dense `qwen3.8-27b-safetensors`).

## Relevant Information

- Stored in `originals` as the master archival source for `qwen4-35b-a3b-q4_k_m` and `qwen4-35b-a3b-q8_k_xl`.
- Conversion wheels are in `wheels-llamacpp-convert-*`; calibration text is in `datasets/calibration/bartowski-v3`.

## Required Minimum Hardware

- **Conversion/quantization:** 128 GB system RAM (CPU-only conversion via `convert_hf_to_gguf.py` + `llama-quantize`) + ~200 GB free scratch SSD.
- **Full BF16 inference:** 128 GB unified memory (tight) or 140+ GB VRAM.

## Ideal Hardware

- **Inference / editing:** 192–256 GB unified memory or 2× 80 GB GPUs (160 GB VRAM) for full BF16 serving and abliteration.
