# Meta Muse Glimmer 1.5 30B (Official QAD INT4 Q4_K GGUF)

- **Library ID:** `muse-glimmer-1.5-30b-qad-q4_k`
- **Tier:** `core`
- **Hugging Face:** https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF
- **Base Model:** https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B
- **Library Path:** `models/meta-models/Muse-Glimmer-1.5-30B/QAD-INT4-Q4_K`

## Model Type & Specs

- **Type:** Dense Multimodal Causal Transformer LLM (Official QAD INT4 GGUF + Vision/Video Projector + DFlash-2 Speculative Drafter)
- **Architecture:** Dense Causal Transformer (52 layers, 32Q/2KV GQA, repeating [Local SWA-2048 ×3, Global] attention) + ~1.8B ViT-G/14 Perception Encoder
- **Parameters:** ~29.6B dense (all parameters active per token, including vision encoder)
- **Quantization / Precision:** Meta official Quantization-Aware Distilled (QAD) INT4 as `Q4_K` (`Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf`, 15.69 GB) + INT4 vision/video projector (`mmproj`, 1.66 GB) + INT4 DFlash-2 speculative drafter (1.88 GB)
- **Context Window:** 1M+ tokens native
- **Modalities:** Text + Image + Video input, Text output
- **Reasoning Effort:** Tunable (`low`, `medium`, `high`, `xhigh` default)
- **License:** Apache-2.0
- **Disk Size:** ~19.23 GB (3 files)

## What It's Good At

- **Best-in-class ~30B dense coding, agents, and reasoning:** Scores **34** on Artificial Analysis Intelligence Index v5.0.2 (vs 20 for Qwen3.8-27B and 25 for Qwen4-35B-A3B), **74.1** on DeepSWE v1.1, **34.9** on Terminal-Bench 4.1, **24.7** on HLE Diamond, and **80** on MMMU Pro.
- **Concise, efficient reasoning:** Uses ~3x fewer reasoning output tokens per task than Qwen4-35B-A3B (66.2K vs 205.1K on AA), saving time and context budget.
- **Multimodal diagrams, charts, UI, and video:** Excels at Chartography (78.0 w/ Python), Screenspot Pro (83.9 w/ Python), and VideoMME v2 (66.0).
- **Fast local inference with QAD + DFlash-2:** Quantization-aware distillation preserves BF16 quality at 4-bit size, and the bundled DFlash-2 drafter accelerates dense 30B decoding in `llama.cpp`.

## What It's Not Good At

- **Raw tok/s without speculative decoding on bandwidth-limited memory:** As a 29.6B dense model (~15.7 GB read per token), base generation speed on 256 GB/s unified memory is slower than 3B-active MoEs (~12–15 tok/s without DFlash-2; use `--spec-type draft-dflash2` to speed it up).
- **Knowledge cutoff:** February 28, 2026; AA-Omniscience raw score (-5.9) trails Qwen4-35B-A3B (+2.0) on obscure closed-book trivia (use RAG or search for up-to-date facts).
- **Strict safety alignment:** Heavily safety-aligned out of the box; use the BF16 original (`muse-glimmer-1.5-30b-original`) if abliteration or custom fine-tuning is needed.

## Relevant Information

- Requires `llama.cpp` PR #35153 or newer (included in current `software/llama.cpp`).
- Use the 1.5 projector (`mmproj-Muse-Glimmer-1.5-30B-INT4.gguf`) — the Glimmer 1.0 projector is incompatible.
- Recommended sampling: `temperature=1.0`, `top_p=0.95`, `top_k=64`.
- Enable speculative decoding in `llama-server` with `--spec-type draft-dflash2` pointing to `dflash-Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf`.

## Required Minimum Hardware

- **RAM/VRAM:** 24 GB VRAM GPU or 24–32 GB unified/system RAM (for 15.7 GB model + mmproj + drafter + 8K–32K context).

## Ideal Hardware

- **Discrete GPU / Unified memory:** 32–48 GB VRAM GPU or 64–128 GB unified memory (e.g., Framework Desktop Strix Halo 128 GB) for 128K–1M context, image/video inputs, and DFlash-2 speculative decoding.
