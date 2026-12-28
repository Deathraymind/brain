---
title: "LFM3"
released: "2026-10-27"
year: 2026
checked: "2026-12-28 11:33"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-10-27 [^1] |
| **Sizes** | 1.7B |
| **Least VRAM needed** | ~2 GB VRAM at 4-bit (estimate) |

## What makes it special

- LFM3 adds a third architectural ingredient — a "tri-hybrid" mix of gated short convolutions, sliding-window attention, and global attention — so LFM3-1.7B beats Liquid's earlier 2.6B model ([[lfm2-5|LFM2.5]]) while using 35% fewer parameters. [^2]
- LFM3 puts six different models on one shared backbone — text, vision, audio, omni, and two decision models — which includes Liquid's first-ever omni model (LFM3-Omni-2B) that understands text, images, video, and audio and answers in text, speech, or both. [^3]

## Compared with competitors

- The audio model LFM3-Audio-2B wins on multilingual speech recognition and text-to-speech quality but loses on English word error rate to larger models. [^4]

## Best for

*Nothing found that could be checked.*

## Weaknesses

*Nothing found that could be checked.*

## VRAM and hardware

- Yes, LFM3 can run in llama.cpp, requiring version 0.8.0 (b11960) or newer. [^5]
- Ollama can also load the LFM3 GGUF directly through Hugging Face. [^6]

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
| 1.7B | ~2 GB | ~3 GB | ~5 GB | yes |

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

*Nothing found that could be checked.*

## Related

- [[qwen3-5|Qwen 3.5]]

## Sources

[^1]: "Liquid AI released it on 27 October 2026. It is generally available. Its weights are open." <http://ai.info/tracker/models/lfm3>
[^2]: "a new tri-hybrid architecture and training recipe allow LFM3-1.7B to outperform our previous LFM2.5-2.6B while using 35% fewer parameters." <https://www.liquid.ai/blog/lfm3>
[^3]: "Every modality, one backbone: six 2B-class models (text, vision, audio, omni, and decision) trained from LFM3-1.7B-Base." <https://www.liquid.ai/blog/lfm3>
[^4]: "LFM3-Audio-2B has the lowest multilingual ASR error rate (6.03) and the best TTS quality (UTMOSv2 3.83 and TTS WER 1.41) in the comparison... Its English WER is slightly higher than its predecessor's (6.23 against 6.13). NVIDIA Audex 2B, Voxtral Mini 3B, and Kimi-Audio-7B have lower English WER." <https://arxiv.org/html/2612.00514v1>
[^5]: "Supported in llama.cpp b11960 (v0.8.0) and newer." <https://huggingface.co/LiquidAI/LFM3-1.7B-GGUF>
[^6]: "ollama run hf.co/LiquidAI/LFM3-1.7B-GGUF:Q4_K_M" <https://www.ssdnodes.com/learn/run-lfm3-on-a-vps>
