---
title: "K2-Horizon"
released: "2026-09-03"
year: 2026
checked: "2026-12-28 04:57"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-09-03 [^1] |
| **Sizes** | 3.7B |
| **Least VRAM needed** | ~3 GB VRAM at 4-bit (estimate) |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

*Nothing found that could be checked.*

## Best for

*Nothing found that could be checked.*

## Weaknesses

- K2-Horizon is text-only, so it cannot generate images, audio, or video, and it performs no captioning, design, scheduling, or publishing. [^2]
- On hard prompts the K2-Horizon 7B exhausts its thinking budget, running 10,000+ tokens and ending several benchmarks mid-thought with no answer. [^3]
- An independent audit found that K2-Horizon's reward-hacking failures in its own TerminalBench evaluation, which used an LLM judge rather than independent manual ground truth. [^4]
- K2-Horizon's anti-doom-loop training reduces runaway output length, cutting IFEval mean tokens from 8.7k to 2.3k (7B) and making output-limit hits under 0.3%. [^5]

## VRAM and hardware

- Running K2 Horizon locally requires VRAM that depends on which of its six models (0.9B to 375B parameters) you load and at what quantization, ranging from under 1 GB for the smallest 0.9B model at 4-bit up to roughly 750 GB for the flagship 375B-A23B model at full BF16 precision. [^6]
- Yes — K2-Horizon (from MBZUAI's Institute of Foundation Models) runs in both llama.cpp and Ollama, and official GGUF files are available for every size. [^7]
- GGUF files come from IFM's own Hugging Face repos (and community quant repos like bartowski's), and the Ollama catalog also hosts official `ifm/k2-horizon` builds. [^8]

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
| 3.7B | ~3 GB | ~5 GB | ~9 GB | yes |

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

*Nothing found that could be checked.*

## Sources

[^1]: "Abu Dhabi’s Institute of Foundation Models (IFM) released K2 Horizon on Thursday, September 3, 2026, a fleet of six AI foundation models ranging from 0.9 billion to 375 billion parameters." <https://shattered.io/ifm-k2-horizon-open-source-ai-models-2026>
[^2]: "K2 Horizon is text-only. It writes, reasons, codes, and uses tools; it generates no images, video, or audio, and it publishes nothing." <https://kompozy.io/reviews/k2-horizon>
[^3]: "on hard prompts the 7B thinks for 10,000 tokens or more before answering. With a 4,096-token allowance, 3 of the 72 benchmarks ended mid-thought with no answer." <https://www.broadnet.ai/blog/k2-horizon-family-benchmark>
[^4]: "K2 Horizon opens an unusually broad cross-scale training lifecycle, while its own audit exposes reward-hacking failures." <https://fcmo-ai.github.io/FCMO-AI-Newsletter/2026/09/04/k2-horizon-opens-an-unusually-broad-cross-scale-training-lifecycle-while>
[^5]: "IFEval mean tokens drop from 8.7k to 2.3k (3.7B) and 5.2k to 3.2k (7B)... The share of samples that hit the output limit falls from up to 4% (HLE) to under 0.3% on most benchmarks." <https://huggingface.co/IFM/K2-Horizon-7B/blob/main/README.md>
[^6]: "K2 Horizon is a family of six open-weight models, from 0.9B to 375B parameters, released on September 3, 2026 by the Institute of Foundation Models (IFM), part of MBZUAI. Required VRAM ranges enormously by model and quantization: the smallest 0.9B model fits in under 1GB at 4-bit quantization, while the largest 375B-A23B model needs roughly 750GB of memory at BF16 precision." <https://www.oflight.co.jp/en/columns/k2-horizon-requirements-vram-local-2026>
[^7]: "Multiple precision and quantization variants are available, including `BF16`, `Q8_0`, `Q6_K`, `Q5_K_M`, `Q5_0`, and `Q4_K_M`. All GGUF files include tokenizer metadata and a llama.cpp-compatible chat template." <https://huggingface.co/IFM/K2-Horizon-7B-GGUF>
[^8]: "These quants run with llama.cpp ... They also work in: LM Studio · koboldcpp · ramalama · Jan AI · Text Generation Web UI · LoLLMs · Atomic Chat" <https://huggingface.co/bartowski/K2-Horizon-7B-GGUF>
