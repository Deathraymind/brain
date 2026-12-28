---
title: "Ternary Bonsai 2.5"
released: "2026-11-24"
year: 2026
checked: "2026-12-28 04:23"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-11-24 [^1] |
| **Sizes** | 27B |
| **Least VRAM needed** | ~19 GB VRAM at 4-bit (estimate) |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

*Nothing found that could be checked.*

## Best for

*Nothing found that could be checked.*

## Weaknesses

- Ternary Bonsai 2.5's smallest PTQ1_0 file requires PrismML's fork of llama.cpp, and stock builds load its Q2_0 file without warning and produce garbage. [^2]

## VRAM and hardware

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
| 27B | ~19 GB | ~32 GB | ~60 GB | partly, rest in system RAM (slower) |

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

- Yes, Ternary Bonsai 2.5 accepts images as input, but only through a separate vision file (an mmproj projector) that must be loaded alongside the language model. [^3]

## Benchmarks

*Nothing found that could be checked.*

## License

*Nothing found that could be checked.*

## Sources

[^1]: "PASADENA, Calif. — November 24, 2026 — PrismML today announced Ternary Bonsai 2.5 27B, an upgrade to the Ternary Bonsai 2 27B with substantially stronger agentic coding and multi-turn tool use." <https://prismml.com/news/prismml-launches-ternary-bonsai-2-5-27b>
[^2]: "The PTQ1_0 packing measured here needs PrismML's llama.cpp binaries. Stock llama.cpp rejects PTQ1_0 as an unknown type. The card's Q2_0 packing is the one for stock llama.cpp, from release b11556 onward; older stock builds can load Q2_0 and produce garbage." <https://measuredllm.com/models/ternary-bonsai-2-5-27b/>
[^3]: "It takes images as well as text, carries a 262K-token context, calls tools natively, and reasons before it answers." <https://docs.prismml.com/models/bonsai-2-5-27b>
