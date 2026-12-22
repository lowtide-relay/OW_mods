# Mistral 5 Nano Preview — NemoChonk-Nano-95B-A7B (MXFP4 GGUF)

- **Library ID:** `nemochonk-nano-95b-a7b-mxfp4`
- **Tier:** `core`
- **Hugging Face:** https://huggingface.co/ggml-org/NemoChonk-Nano-95B-A7B-Preview-GGUF
- **Base Model:** https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview
- **Library Path:** `models/mistralai/NemoChonk-Nano-95B-A7B-Preview/MXFP4`

## Model Type & Specs

- **Type:** Multimodal Sparse Mixture-of-Experts (MoE) Reasoning LLM (GGUF + Vision Projector + MTP Speculative Sidecar)
- **Architecture:** Mistral 5 Nano / NemoChonk MoE (jointly pretrained by Mistral and NVIDIA Nemotron Coalition); 512 routed + 1 shared expert per layer, plus 1 MTP layer
- **Parameters:** 95.2B total, **6.7B active per token**
- **Quantization / Precision:** Native MXFP4 routed experts + Q8_0 non-expert tensors (`NemoChonk-Nano-95B-A7B-Preview-MXFP4.gguf`, 53.38 GB), Q8_0 vision projector (`mmproj`, 1.83 GB), and MXFP4 MTP speculative-decoding sidecar (3.53 GB)
- **Context Window:** 1,048,576 tokens (**1M tokens**)
- **Modalities:** Text + Image input, Text output
- **Reasoning Effort:** Tunable per request (`low`, `high` default, `max`)
- **License:** Mistral 5 Ecosystem Open-Weight License (modified MIT; free for personal/commercial use under $1B revenue and non-MaaS)
- **Disk Size:** ~58.74 GB (3 files)

## What It's Good At

- **Flagship heavy reasoning & safety analysis (FMEA / FHA / SSA):** Scores **35.6** on Artificial Analysis Intelligence Index v5.0.2 (vs 28.2 for Qwen3.8-Flash-Next and 24.7 for Qwen4-35B-A3B), with **82.4%** on AA-Omniscience Non-hallucination (vs 53.2% for Qwen3.8-Flash-Next) and **40.0** on CritPt v2 Hard.
- **Long-document engineering workflows:** 1M-token context window with ~70 GB of RAM headroom on a 128 GB unified-memory system (compared to ~100 GB weight footprint for Qwen3.8-Flash-Next).
- **Agentic coding & tool use:** Strong AutomationBench (70.2), Terminal-Bench 4.1 (32.8), FrontierCode 2.0 (28.2), and Cyber Index scores.
- **Fast MoE throughput:** Only 6.7B active parameters at native MXFP4 precision (~3.5 GB read per token) plus optional MTP speculative decoding.

## What It's Not Good At

- **Not a BF16 fine-tuning base:** Upstream weights are released in native MXFP4, and this is a **Preview** checkpoint. Keep dense BF16 originals (`muse-glimmer-1.5-30b-original`, `qwen3.8-27b-safetensors`) for LoRA/QLoRA fine-tuning and abliteration.
- **Non-Apache license for MaaS / >$1B orgs:** Fine for personal and solo consultancy use, but check the Mistral 5 Ecosystem license before any Model-as-a-Service redistribution.
- **Small-RAM machines:** 53.4 GB weights won't fit on 32–48 GB laptops or 24 GB discrete GPUs without heavy offloading.

## Relevant Information

- Requires recent `llama.cpp` (PRs #35028 and #35052 or newer, included in current `software/llama.cpp`).
- Recommended sampling: `temperature=1.0`, `top_p=1.0`, `min_p=0.005`.
- Set reasoning effort per request (`low` for quick answers, `max` for deep multi-step engineering or safety analysis).
- Example launch: `llama-server -m NemoChonk-Nano-95B-A7B-Preview-MXFP4.gguf --mmproj mmproj-NemoChonk-Nano-95B-A7B-Preview-Q8_0.gguf` (add the MTP sidecar when using speculative decoding).

## Required Minimum Hardware

- **RAM/VRAM:** 64 GB unified memory or dual 32–48 GB GPUs (minimum ~60 GB free for weights + short context).

## Ideal Hardware

- **Unified memory / GPU:** 96–128 GB unified memory (e.g., Framework Desktop Strix Halo 128 GB at ~256 GB/s) or 80+ GB VRAM (H100/H200/RTX Pro 6000) for large KV caches (64K–256K+ context) and full-speed MXFP4 + MTP inference.
