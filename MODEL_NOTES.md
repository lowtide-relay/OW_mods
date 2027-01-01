# Model Library Notes

Comprehensive capability, runtime, and hardware notes for all **36 models** in `library.json`.

Each model's individual note is also synced automatically into `<model_folder>/notes/NOTES.md` alongside its weights.

## Tier: `core` (11 models, ~187.8 GB)

| Model ID | Type / Params | Size | License | Summary | Note |
|---|---|---|---|---|---|
| `qwen4-35b-a3b-q4_k_m` | ~56.4B total | 36.09 GB | Apache-2.0 | Primary daily-driver coding, chat, vision, and agentic MoE model. | [notes/qwen4-35b-a3b-q4_k_m.md](notes/qwen4-35b-a3b-q4_k_m.md) |
| `qwen4-35b-a3b-q8_k_xl` | ~56.4B total | 62.29 GB | Apache-2.0 | Near-lossless 8-bit build of Qwen4-35B-A3B for maximum precision. | [notes/qwen4-35b-a3b-q8_k_xl.md](notes/qwen4-35b-a3b-q8_k_xl.md) |
| `nemochonk-nano-95b-a7b-mxfp4` | 95.2B total, 6.7B active | 58.74 GB | Mistral 5 Ecosystem (mod-MIT) | Flagship heavy reasoning, 1M-context, multimodal & safety-analysis MoE (AA 35.6, 82.4% non-hallucination). | [notes/nemochonk-nano-95b-a7b-mxfp4.md](notes/nemochonk-nano-95b-a7b-mxfp4.md) |
| `muse-glimmer-1.5-30b-qad-q4_k` | 29.6B dense | 19.23 GB | Apache-2.0 | Flagship 30B dense multimodal coding, agent & reasoning model (QAD INT4 + mmproj + DFlash-2 drafter). | [notes/muse-glimmer-1.5-30b-qad-q4_k.md](notes/muse-glimmer-1.5-30b-qad-q4_k.md) |
| `gemma-4-e4b-ud-q4_k_xl` | ~7.5B–8.0B total | 6.12 GB | Apache-2.0 | Fast laptop/CPU-friendly small multimodal model for routing, drafting, and quick tasks. | [notes/gemma-4-e4b-ud-q4_k_xl.md](notes/gemma-4-e4b-ud-q4_k_xl.md) |
| `qwen3-embedding-0.6b-q8_0` | 0.60B | 0.64 GB | Apache-2.0 | Lightweight, high-accuracy multilingual embedding model for local RAG. | [notes/qwen3-embedding-0.6b-q8_0.md](notes/qwen3-embedding-0.6b-q8_0.md) |
| `qwen3-reranker-0.6b-q8_0` | 0.60B | 0.64 GB | Apache-2.0 | Second-stage RAG reranker that boosts retrieval accuracy before LLM prompting. | [notes/qwen3-reranker-0.6b-q8_0.md](notes/qwen3-reranker-0.6b-q8_0.md) |
| `whisper-large-v3-turbo-ggml-q8_0` | 809M | 0.87 GB | MIT | Fast, battle-tested multilingual speech-to-text with word/segment timestamps. | [notes/whisper-large-v3-turbo-ggml-q8_0.md](notes/whisper-large-v3-turbo-ggml-q8_0.md) |
| `cohere-transcribe-2.0-q8_0` | ~2.15B total | 2.27 GB | Apache-2.0 | Top-accuracy open-weight ASR across 14 languages, runnable directly in llama.cpp. | [notes/cohere-transcribe-2.0-q8_0.md](notes/cohere-transcribe-2.0-q8_0.md) |
| `kokoro-82m` | 82M | 0.36 GB | Apache-2.0 | Tiny, natural-sounding open-weight text-to-speech with dozens of included voices. | [notes/kokoro-82m.md](notes/kokoro-82m.md) |
| `refusal-classifier` | 149M | 0.60 GB | Apache-2.0 | Automated refusal detector used to score model outputs during abliteration/eval. | [notes/refusal-classifier.md](notes/refusal-classifier.md) |

## Tier: `originals` (10 models, ~686.5 GB)

| Model ID | Type / Params | Size | License | Summary | Note |
|---|---|---|---|---|---|
| `qwen4-35b-a3b-original` | ~56.8B total | 113.68 GB | Apache-2.0 | Canonical BF16 source weights for custom quantization, abliteration, and vLLM. | [notes/qwen4-35b-a3b-original.md](notes/qwen4-35b-a3b-original.md) |
| `muse-glimmer-1.5-30b-original` | 29.6B dense | 59.58 GB | Apache-2.0 | Canonical BF16 source for fine-tuning, abliteration, and custom quantization of Muse Glimmer 1.5 30B. | [notes/muse-glimmer-1.5-30b-original.md](notes/muse-glimmer-1.5-30b-original.md) |
| `minicpm-o-5.5-original` | 35B total, ~3B active per token | 73.25 GB | Apache-2.0 | Canonical BF16 source of OpenBMB's full-duplex omni-modal model (text, image, video, audio input; text and speech output) for fine-tuning and custom quantization. | [notes/minicpm-o-5.5-original.md](notes/minicpm-o-5.5-original.md) |
| `qwen3.8-27b-safetensors` | 27.8B dense | 55.59 GB | Apache-2.0 | Dense BF16 source for mature Unsloth LoRA/QLoRA fine-tuning, abliteration, and custom quants. | [notes/qwen3.8-27b-safetensors.md](notes/qwen3.8-27b-safetensors.md) |
| `qwen3.8-flash-next-original` | 180.0B total | 360.02 GB | Qwen Community License 1.0 (check terms) | Archival 360 GB BF16 source for re-quantizing Qwen3.8-Flash-Next. | [notes/qwen3.8-flash-next-original.md](notes/qwen3.8-flash-next-original.md) |
| `gemma-4-e4b-original` | 8.0B total | 16.02 GB | Apache-2.0 | Fast BF16 source for rapid fine-tuning experiments, abliteration dry-runs, and custom quants. | [notes/gemma-4-e4b-original.md](notes/gemma-4-e4b-original.md) |
| `qwen3-embedding-0.6b-original` | 0.60B | 1.21 GB | Apache-2.0 | Native PyTorch/sentence-transformers source for RAG pipelines and embedding fine-tuning. | [notes/qwen3-embedding-0.6b-original.md](notes/qwen3-embedding-0.6b-original.md) |
| `qwen3-reranker-0.6b-original` | 0.60B | 1.21 GB | Apache-2.0 | Native PyTorch/Transformers reranker source for Python RAG stacks and fine-tuning. | [notes/qwen3-reranker-0.6b-original.md](notes/qwen3-reranker-0.6b-original.md) |
| `whisper-large-v3-turbo-original` | 809M | 1.62 GB | MIT | Native PyTorch/Transformers Whisper source for Python ASR pipelines, WhisperX, and fine-tuning. | [notes/whisper-large-v3-turbo-original.md](notes/whisper-large-v3-turbo-original.md) |
| `cohere-transcribe-2.0-original` | 2.15B | 4.32 GB | Apache-2.0 | Full-precision Cohere ASR v2 source including alignment/CTC heads for Transformers/vLLM. | [notes/cohere-transcribe-2.0-original.md](notes/cohere-transcribe-2.0-original.md) |

## Tier: `extended` (15 models, ~591.8 GB)

| Model ID | Type / Params | Size | License | Summary | Note |
|---|---|---|---|---|---|
| `qwen3.8-flash-next-ud-iq4_xs` | ~176.9B total | 94.58 GB | Qwen Community License 1.0 (check terms) | Former core heavy reasoning MoE (demoted when NemoChonk-Nano-95B-A7B joined core). | [notes/qwen3.8-flash-next-ud-iq4_xs.md](notes/qwen3.8-flash-next-ud-iq4_xs.md) |
| `qwen3.8-27b-ud-q4_k_xl` | 27.3B dense | 18.59 GB | Apache-2.0 | Former core dense 27B baseline (demoted when Muse Glimmer 1.5 30B joined core). | [notes/qwen3.8-27b-ud-q4_k_xl.md](notes/qwen3.8-27b-ud-q4_k_xl.md) |
| `qwen3-coder-next-q4_k_m` | 79.7B total, ~3B active per token | 48.41 GB | Apache-2.0 | Dedicated 80B-A3B coding and agentic software engineering specialist. | [notes/qwen3-coder-next-q4_k_m.md](notes/qwen3-coder-next-q4_k_m.md) |
| `gpt-oss-120b-mxfp4` | 116.8B total, ~5.1B active per token | 63.39 GB | Apache-2.0 | Apache-2.0 120B-class reasoning & tool-use alternate with native MXFP4 precision. | [notes/gpt-oss-120b-mxfp4.md](notes/gpt-oss-120b-mxfp4.md) |
| `gpt-oss-20b-mxfp4` | 20.9B total, ~3.6B active per token | 12.11 GB | Apache-2.0 | Fast 16 GB-friendly reasoning/tool-use MoE model in the Apache-2.0 gpt-oss family. | [notes/gpt-oss-20b-mxfp4.md](notes/gpt-oss-20b-mxfp4.md) |
| `gemma-4-26b-a4b-qat-q4_0` | 25.2B–25.8B total, ~4B active per token | 15.63 GB | Apache-2.0 | Fast, natural-writing 26B-A4B multimodal MoE trained specifically for 4-bit quality. | [notes/gemma-4-26b-a4b-qat-q4_0.md](notes/gemma-4-26b-a4b-qat-q4_0.md) |
| `qwen4-35b-a3b-mtp-draft` | Auxiliary prediction head | 2.01 GB | Apache-2.0 | Companion speculative-decoding head to accelerate Qwen4-35B-A3B generation. | [notes/qwen4-35b-a3b-mtp-draft.md](notes/qwen4-35b-a3b-mtp-draft.md) |
| `qwen3-coder-next-original` | 79.7B total, ~3B active per token | 159.38 GB | Apache-2.0 | Archival BF16 source for custom quantization or multi-GPU serving of Qwen3-Coder-Next. | [notes/qwen3-coder-next-original.md](notes/qwen3-coder-next-original.md) |
| `gpt-oss-120b-original` | 116.8B total, ~5.1B active per token | 65.28 GB | Apache-2.0 | Official Hugging Face safetensors release of gpt-oss-120b for vLLM, Transformers, and conversion. | [notes/gpt-oss-120b-original.md](notes/gpt-oss-120b-original.md) |
| `gpt-oss-20b-original` | 20.9B total, ~3.6B active per token | 13.79 GB | Apache-2.0 | Official safetensors source of gpt-oss-20b for vLLM, Unsloth/LoRA fine-tuning, and Bedrock workflows. | [notes/gpt-oss-20b-original.md](notes/gpt-oss-20b-original.md) |
| `gemma-4-26b-a4b-original` | 25.8B total, ~4B active per token | 51.64 GB | Apache-2.0 | Canonical BF16 source for custom quantization, abliteration, or vLLM serving of Gemma-4-26B-A4B. | [notes/gemma-4-26b-a4b-original.md](notes/gemma-4-26b-a4b-original.md) |
| `loyal-pack-of-pups-ptq1_s-gguf` | ~55.5B total | 17.13 GB | Apache-2.0 | Runnable ternary GGUF of Loyal AI's Pack of Pups (~3.4 GB RAM streaming, 92–99% agent retention). | [notes/loyal-pack-of-pups-ptq1_s-gguf.md](notes/loyal-pack-of-pups-ptq1_s-gguf.md) |
| `loyal-pack-of-pups-original-pack` | ~55.5B total | 16.05 GB | Apache-2.0 | Canonical official Pack of Pups release for unpacking to vLLM or future official runtimes. | [notes/loyal-pack-of-pups-original-pack.md](notes/loyal-pack-of-pups-original-pack.md) |
| `ternary-bonsai-2.5-27b-q2_0` | 26.9B dense | 7.67 GB | Apache-2.0 | Stock-llama.cpp-compatible 7.7 GB ternary 27B dense model with FP16-level tool calling. | [notes/ternary-bonsai-2.5-27b-q2_0.md](notes/ternary-bonsai-2.5-27b-q2_0.md) |
| `loyal-6gb-ternary-gguf` | 26.9B dense | 6.16 GB | Apache-2.0 | 6.2 GB ternary 27B dense model with strong agent/tool benchmarks (requires patched llama.cpp). | [notes/loyal-6gb-ternary-gguf.md](notes/loyal-6gb-ternary-gguf.md) |
