# Meta Muse Glimmer 1.5 30B (Original BF16 Safetensors)

- **Library ID:** `muse-glimmer-1.5-30b-original`
- **Tier:** `originals`
- **Hugging Face:** https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B
- **Library Path:** `models/meta-models/Muse-Glimmer-1.5-30B/original`

## Model Type & Specs

- **Type:** Canonical Full-Precision Dense Multimodal Transformer (BF16 Safetensors)
- **Architecture:** Dense Causal Transformer (52 layers, 32Q/2KV GQA, [Local SWA-2048 ×3, Global] attention) + ~1.8B ViT-G/14 Perception Encoder
- **Parameters:** ~29.6B dense
- **Quantization / Precision:** Full-precision BF16 safetensors (12 weight shards + configs/tokenizer)
- **Context Window:** 1M+ tokens native
- **Modalities:** Text + Image + Video input, Text output
- **License:** Apache-2.0
- **Disk Size:** ~59.58 GB (24 files)

## What It's Good At

- **Canonical BF16 source for fine-tuning, abliteration, and custom quantization:** Clean Apache-2.0 dense 30B architecture ideal for LoRA/QLoRA fine-tuning on domain data, refusal abliteration, or generating custom GGUF/EXL2/FP8/INT4 builds offline.
- **Full-precision vLLM / Transformers serving:** Run at unquantized BF16 on 80 GB GPUs or 128 GB unified memory without quantization loss.

## What It's Not Good At

- **Daily interactive chat on consumer hardware:** At ~60 GB in BF16, it is ~3.8x slower and larger than `muse-glimmer-1.5-30b-qad-q4_k` (15.69 GB) for everyday inference.
- **Immediate third-party tool compatibility:** Released December 2026; check `GETTING_STARTED.md` in the folder for the required Transformers/vLLM/Unsloth version.

## Relevant Information

- Companion quantized runtime build lives in `core` as `muse-glimmer-1.5-30b-qad-q4_k` (~19.23 GB including mmproj and DFlash-2 drafter).
- Includes `GETTING_STARTED.md`, `chat_template.jinja`, and full processor/tokenizer configs.

## Required Minimum Hardware

- **RAM/VRAM:** 64 GB VRAM or 96 GB unified/system RAM for BF16 inference; 48–64 GB VRAM/unified memory for QLoRA fine-tuning.

## Ideal Hardware

- **GPU / Unified memory:** 80–128 GB VRAM or 128 GB unified memory (Framework Desktop Strix Halo 128 GB) for BF16 serving, custom imatrix quantization, abliteration, and LoRA fine-tuning.
