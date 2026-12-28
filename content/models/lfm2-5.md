---
title: "LFM2.5"
released: "2026-01-05"
year: 2026
checked: "2026-12-28 09:12"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-01-05 [^1] |
| **Sizes** | 2.6B, 24B |
| **Least VRAM needed** | ~3 GB VRAM at 4-bit (estimate) |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

- LFM2.5 (Liquid AI's family of small hybrid on-device models) beats its size-class rivals on instruction following, function calling, and tool use, but loses to them on world knowledge and, at the smaller sizes, on math and programming. [^2]

## Best for

*Nothing found that could be checked.*

## Weaknesses

- The LFM2.5 family is a text-only, agentic-leaning model that Liquid AI explicitly says is not recommended for knowledge-intensive tasks or programming. [^3]
- The LFM2.5-1.2B variant has a mid-2024 knowledge cutoff and confidently fabricates answers it cannot know, unable to say "I don't know." [^4]

## VRAM and hardware

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
| 2.6B | ~3 GB | ~4 GB | ~7 GB | yes |
| 24B | ~17 GB | ~29 GB | ~54 GB | partly, rest in system RAM (slower) |

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

*Nothing found that could be checked.*

## Sources

[^1]: "JAN 5, 2026 ... Today, we're excited to announce the LFM2.5-1.2B model family, our most capable release yet for edge AI deployment." <https://liquid.ai/blog/introducing-lfm2-5-the-next-generation-of-on-device-ai>
[^2]: "As agentic harnesses are becoming the main way to consume models, LFM2.5-8B-A1B is a first step towards powering on-device, fully private agents." <https://www.liquid.ai/blog/lfm2-5-8b-a1b>
[^3]: "LFM2.5-1.2B-Instruct is a general-purpose text-only model... We recommend using it for agentic tasks, data extraction, and RAG. It is not recommended for knowledge-intensive tasks and programming." <https://huggingface.co/LiquidAI/LFM2.5-1.2B-Instruct>
[^4]: "Training data cutoff is mid-2024, so recent events are out... The card itself warns against fine-grained knowledge tasks... 1.2B lacks both knowledge capacity and the ability to express uncertainty." <https://lilting.ch/en/articles/lfm25-12b-jp-local-test-plan>
