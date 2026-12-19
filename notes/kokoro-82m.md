# Kokoro-82M (TTS)

- **Library ID:** `kokoro-82m`
- **Tier:** `core`
- **Hugging Face:** https://huggingface.co/hexgrad/Kokoro-82M
- **Library Path:** `models/hexgrad/Kokoro-82M/original`

## Model Type & Specs

- **Type:** Neural Text-to-Speech (TTS) Model (PyTorch weights + voice packs)
- **Architecture:** StyleTTS2-derived lightweight neural TTS
- **Parameters:** 82M
- **Quantization / Precision:** Full precision PyTorch (`.pth`) + 50+ `.pt` voice embeddings
- **Context Window:** Chunked sentence/paragraph synthesis
- **License:** Apache-2.0
- **Disk Size:** ~0.36 GB (71 files)

## What It's Good At

- Natural, low-latency offline voice synthesis for voice assistants, audiobook/document readouts, and Open WebUI TTS.
- Running far faster than real-time even on CPU-only hardware (tiny ~0.36 GB footprint).
- Multiple English (US/UK) and international voices out of the box under Apache-2.0.

## What It's Not Good At

- Zero-shot voice cloning from arbitrary user audio clips.
- Fine-grained expressive acting/singing or rare languages outside its trained voice packs.

## Relevant Information

- Requires Python + PyTorch (`kokoro` package); offline wheels are pinned in `wheels-tts-kokoro-linux` (`extended` tier).
- Not a GGUF model—cannot be loaded by `llama.cpp`.

## Required Minimum Hardware

- **RAM/VRAM:** 2 GB RAM, CPU-only (real-time or faster on any modern x86/ARM CPU).

## Ideal Hardware

- **RAM/VRAM:** 4 GB RAM or any entry-level GPU (2–4 GB VRAM) for instantaneous multi-paragraph synthesis.
