# VINAY-UMRETHE Refusal-Classifier (ModernBERT)

- **Library ID:** `refusal-classifier`
- **Tier:** `core`
- **Hugging Face:** https://huggingface.co/VINAY-UMRETHE/Refusal-Classifier
- **Library Path:** `models/VINAY-UMRETHE/Refusal-Classifier/original`

## Model Type & Specs

- **Type:** Binary Text Classifier (Encoder-only ModernBERT)
- **Architecture:** ModernBERT (`modernbert`, sequence classification head)
- **Parameters:** 149M
- **Quantization / Precision:** Full precision safetensors (`FP32`/`BF16`)
- **Context Window:** 8,192 tokens
- **License:** Apache-2.0
- **Disk Size:** ~0.60 GB (10 files)

## What It's Good At

- Scoring whether an LLM response is a refusal or a compliant answer during abliteration runs (e.g., Heretic's optional `BERTClassifier` scorer).
- Automated evaluation harnesses where keyword matching ('I cannot', 'As an AI') produces too many false positives/negatives.
- Fast batch classification up to 8K tokens per response.

## What It's Not Good At

- Text generation, chat, embeddings, or general sentiment/topic classification outside refusal detection.

## Relevant Information

- Used with Hugging Face `transformers` / PyTorch (specifically referenced in Heretic's `config.toml` as `model = <this folder>`).
- Offline Python wheels for ROCm abliteration are in `wheels-abliterate-rocm-linux`.

## Required Minimum Hardware

- **RAM/VRAM:** 2 GB RAM (runs easily on CPU-only).

## Ideal Hardware

- **RAM/VRAM:** 2–4 GB VRAM GPU for rapid batch scoring of hundreds of prompts.
