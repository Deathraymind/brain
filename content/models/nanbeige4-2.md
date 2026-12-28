---
title: "Nanbeige4.2"
released: "2026-07-21"
year: 2026
checked: "2026-12-28 05:57"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-07-21 [^1] |
| **Sizes** | 3B |
| **Least VRAM needed** | ~3 GB VRAM at 4-bit (estimate) |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

- Nanbeige4.2-3B is a 3B-parameter "Looped Transformer" that beats substantially larger open models on most benchmarks the lab reports, but it loses on instruction following, hallucination resistance, and speed. [^2]
- It loses on honesty, fabricating facts far more often than its rivals when it does not know an answer. [^3]
- It loses on speed, being roughly 2.7× slower than the tied model for a normal prompt. [^4]

## Best for

*Nothing found that could be checked.*

## Weaknesses

- Nanbeige4.2-3B's chat template silently replaces its trained-in tool-calling system prompt whenever a caller supplies its own system message, corrupting tool use. [^5]

## VRAM and hardware

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
| 3B | ~3 GB | ~4 GB | ~8 GB | yes |

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

- The AI model Nanbeige4.2 is released under the Apache 2.0 license, which permits commercial use (along with modification and redistribution) provided you keep the license notice and attribution. [^6]

## Related

- [[qwen3-5|Qwen 3.5]]

## Sources

[^1]: "It appeared on Hugging Face on 21 July 2026 with an Apache 2.0 license tag." <https://ai-opensource.com/models/nanbeige-4-2-3b/>
[^2]: "Solid Agentic Behavior at the 3B Scale: Across complex tool-use, office-agent, and code-agent benchmarks, Nanbeige4.2-3B outperforms larger models such as Qwen3.5-9B and Gemma4-12B." <https://hf-mirror.com/Nanbeige/Nanbeige4.2-3B>
[^3]: "on AA-Omniscience specifically, LFM2.5-2.6B scores 79% non-hallucination against 33% for Nanbeige4.2-3B." <https://www.privateslm.dev/blog/2026-08-27-hallucination-tie-benchmark.html>
[^4]: "Nanbeige4.2-3B takes 21.4 seconds and 4.0GB for the same prompt — 2.7x slower, 1.7x heavier, for a tied composite score." <https://www.privateslm.dev/blog/2026-08-27-hallucination-tie-benchmark.html>
[^5]: "Nanbeige4.2-3B's trained-in tool-use system prompt is silently replaced, not merged, the moment a caller supplies any system message." <https://arxiv.org/html/2608.13987>
[^6]: "Nanbeige4.2-3B is **Apache-2.0** (model card), which permits redistribution of derivative works." <https://github.com/jishnuvenugopal/nanbeige-mlx-eval/blob/main/docs/investigation-log.md>
