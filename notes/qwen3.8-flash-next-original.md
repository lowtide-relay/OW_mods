# Qwen3.8-Flash-Next (Original BF16 Safetensors)

- **Library ID:** `qwen3.8-flash-next-original`
- **Tier:** `originals`
- **Hugging Face:** https://huggingface.co/Qwen/Qwen3.8-Flash-Next
- **Library Path:** `models/Qwen/Qwen3.8-Flash-Next/original`

## Model Type & Specs

- **Type:** Full-Precision Large Multimodal Sparse MoE LLM (BF16 Safetensors Source)
- **Architecture:** Qwen4-family MoE (`qwen4_exp`), native vision + text
- **Parameters:** 180.0B total (125B MoE + Engram/table), ~6B active per token
- **Quantization / Precision:** Unquantized BF16 safetensors (143 files, ~360 GB)
- **Context Window:** 262,144 tokens (256K native)
- **License:** Qwen Community License 1.0 (check terms)
- **Disk Size:** ~360.02 GB (143 files)

## What It's Good At

- Archival master copy for building custom imatrix/dynamic GGUF or FP8/AWQ quantizations offline.
- Serving at full BF16 on multi-node or 4×–8× 80 GB GPU servers.

## What It's Not Good At

- Single-machine inference—at 360 GB in BF16 it cannot fit on standard 128 GB workstations (use `qwen3.8-flash-next-ud-iq4_xs` in `core` instead).
- Fast disk copies or casual experimentation due to massive storage and RAM footprint.

## Relevant Information

- Largest single entry in the library (~360 GB).
- Check `Qwen Community License 1.0` before commercial redistribution or deployment.

## Required Minimum Hardware

- **Quantization/conversion:** 128–256 GB system RAM + ~500 GB fast NVMe scratch space (streaming conversion).
- **BF16 inference:** ~400 GB+ combined VRAM or unified memory.

## Ideal Hardware

- **BF16 inference / server quantization:** 512 GB unified memory or 8× 80 GB GPU server (e.g., H100/A100/MI300X cluster).
