---
title: "Qwen3.8"
released: "2026-08-03"
year: 2026
checked: "2026-12-28 04:42"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-08-03 [^1] |
| **Sizes** | 27B, 2400B |
| **Least VRAM needed** | ~19 GB VRAM at 4-bit (estimate) |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

*Nothing found that could be checked.*

## Best for

*Nothing found that could be checked.*

## Weaknesses

- Qwen3.8 overthinks by default, treating even trivial requests with excessive reasoning and spending huge numbers of tokens. [^2]
- Qwen3.8 is slow and expensive, taking 8 to 12 minutes per answer versus under a minute for rival models. [^3]

## VRAM and hardware

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
| 27B | ~19 GB | ~32 GB | ~60 GB | partly, rest in system RAM (slower) |
| 2400B | ~1611 GB | ~2799 GB | ~5281 GB | no |

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

*Nothing found that could be checked.*

## Related

- [[ling3-2air|Ling-3.2-air]]
- [[nanbeige4-3|Nanbeige4.3]]
- [[recursiveflint|Recursive Flint]]

## Sources

[^1]: "Released 2026-08-03" <https://www.llmreference.com/model/qwen3.8-max>
[^2]: "The biggest complaint is overthinking. At the default xhigh effort, the 27B treats every request like a thesis defense" <https://www.lindy.ai/blog/qwen-3-8>
[^3]: "Qwen 3.8 got almost every answer right. But it was slow: on average it took 8 to 12 minutes per answer, where Claude and GPT needed less than half a minute." <https://notanaiapp.com/news/qwen-3-8-test-price-data>
