# Qwen4-35B-A3B MTP Draft Head (Q8_0 GGUF)

- **Library ID:** `qwen4-35b-a3b-mtp-draft`
- **Tier:** `extended`
- **Hugging Face:** https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF
- **Library Path:** `models/Qwen/Qwen4-35B-A3B/MTP`

## Model Type & Specs

- **Type:** Multi-Token Prediction (MTP) Speculative Decoding Head (Q8_0 GGUF)
- **Architecture:** Qwen4 MTP auxiliary head (`qwen4exp`)
- **Parameters:** Auxiliary prediction head (~2.0 GB Q8_0)
- **Quantization / Precision:** 8-bit (`Q8_0`)
- **Context Window:** Matches target `Qwen4-35B-A3B` context (up to 1M)
- **License:** Apache-2.0
- **Disk Size:** ~2.01 GB (1 file)

## What It's Good At

- Speeding up single-user token generation on `qwen4-35b-a3b-q4_k_m` and `qwen4-35b-a3b-q8_k_xl` with zero output quality loss (lossless speculative verification).
- Especially effective on structured outputs like code, JSON, and boilerplate.

## What It's Not Good At

- Standalone inference—this file is NOT a complete LLM and cannot generate text on its own.
- Older `llama.cpp` builds that lack MTP draft-head support.

## Relevant Information

- Use only alongside `qwen4-35b-a3b-q4_k_m` or `qwen4-35b-a3b-q8_k_xl` in a `llama.cpp` build that supports Qwen4 MTP speculative decoding.

## Required Minimum Hardware

- **Additional RAM/VRAM:** +2.5 GB on top of the target `Qwen4-35B-A3B` model.

## Ideal Hardware

- **Same as target model** (64–128 GB unified memory or 48–80 GB VRAM GPU).
