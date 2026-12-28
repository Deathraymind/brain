---
title: "Nemotron 3.5 Bolt"
released: "2026-10-15"
year: 2026
checked: "2026-12-28 05:24"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-10-15 [^1] |
| **Sizes** | 74B |
| **Least VRAM needed** | ~51 GB VRAM at 4-bit (estimate) |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

- Nemotron 3.5 Bolt 74B-A9B scores 21.4 on the Artificial Analysis Intelligence Index, placing fourth among models under 100B parameters and first among US models in that class. [^2]

## Best for

*Nothing found that could be checked.*

## Weaknesses

- Nemotron 3.5 Bolt's published E4B scores are vendor-reported and not independently replicated. [^3]
- Nemotron 3.5 Bolt E4B is not a finished production assistant but a model targeting post-training, adaptation and quantisation. [^4]
- Nemotron 3.5 Bolt is weak at mental arithmetic, relative dates, programming and long agent chains, and needs more memory than advertised. [^5]
- Nemotron 3.5 Bolt E4B is weak at agentic coding and visual HTML generation, and can falsely declare success on a bug-hunting agent task. [^6]

## VRAM and hardware

- The larger NVIDIA Nemotron 3.5 Bolt 74B-A9B 24GB is designed to fit into 24GB of memory while decoding at at least 80 tokens per second. [^7]
- GGUF files for the small E4B variant are widely available from multiple community repos. [^8]

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
| 74B | ~51 GB | ~87 GB | ~164 GB | no |

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

- Nemotron 3.5 Bolt is released under the OpenMDW License Agreement, version 1.1 (OpenMDW-1.1), and yes, commercial use is allowed — NVIDIA's model cards state it is "ready for commercial or non‑commercial use." [^9]

## Sources

[^1]: "Published: October 15, 2026" <https://research.nvidia.com/labs/nemotron/Nemotron-3.5-Bolt-24GB/>
[^2]: "Nemotron 3.5 Bolt 74B-A9B is the first model in NVIDIA's new Bolt family. It scores 21.4 on the Intelligence Index, placing 4th among models under 100B parameters and first among US models in that class" <https://artificialanalysis.ai/articles/nemotron-3-5-super-and-bolt>
[^3]: "Vendor-reported numbers: every E4B score comes from NVIDIA's harness. Independent replication is thin." <https://aitoolsreview.co.uk/insights/nvidia-nemotron-3-5-bolt>
[^4]: "Not a finished assistant: the E4B card says it targets post-training, adaptation and quantisation rather than direct production inference." <https://aitoolsreview.co.uk/insights/nvidia-nemotron-3-5-bolt>
[^5]: "It is weak at mental arithmetic, at relative dates such as "Thursday", at programming and at long agent chains... plan for 5 to 8 GB of graphics or system memory rather than the advertised 4 GB." <https://simon-traffic.com/en/blog/ai-automation/nemotron-3-5-bolt-hands-on-review>
[^6]: "Nemotron-3.5 Bolt E4B is a decent small model for math, scientific reasoning, riddles, creative writing and constraint puzzles, and a weak one for agentic coding and visual HTML generation... It failed a bug-hunting agent task, where it falsely declared success, and it produced a broken HTML scene." <https://goremy.ai/blog/articles/nemotron-3-5-bolt-e4b-hands-on-test-results>
[^7]: "We designed Nemotron 3.5 Bolt 74B-A9B to fit into 24GB of memory and achieve a decoding speed of at least 80 TPS, while maximizing intelligence." <https://research.nvidia.com/labs/nemotron/Nemotron-3.5-Bolt-24GB>
[^8]: "These quants run with llama.cpp... NVIDIA-Nemotron-3.5-Bolt-E4B-Q4_K_M.gguf... Good quality, default size for most use cases, recommended." <https://huggingface.co/bartowski/NVIDIA-Nemotron-3.5-Bolt-E4B-GGUF>
[^9]: "Use of this model is governed by the OpenMDW License Agreement, version 1.1." <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-BF16/blob/main/README.md>
