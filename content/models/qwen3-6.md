---
title: "Qwen 3.6"
released: "2026-04-01"
year: 2026
checked: "2026-12-28 03:20"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-04-01 [^1] |
| **Sizes** | 27B, 35B |
| **Least VRAM needed** | ~19 GB VRAM at 4-bit (estimate) |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

- Against DeepSeek V4, Qwen 3.6 wins on coding and instruction-following but trails on hard reasoning, math, and broad knowledge. [^2]

## Best for

- Qwen 3.6 is a family of open-weight large language models made by Alibaba (Alibaba Cloud's Qwen team / Alibaba Group Holding Ltd.), and it is best at agentic coding, math and reasoning, tool-use, document parsing, and multimodal reasoning. [^3]
- Qwen 3.6 is made by Alibaba (Alibaba Cloud's Qwen team, part of Alibaba Group Holding Ltd.). [^4]

## Weaknesses

*Nothing found that could be checked.*

## VRAM and hardware

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
| 27B | ~19 GB | ~32 GB | ~60 GB | partly, rest in system RAM (slower) |
| 35B | ~24 GB | ~42 GB | ~78 GB | partly, rest in system RAM (slower) |

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

*Nothing found that could be checked.*

## Related

- [[kimik2-6|Kimi K2.6]]
- [[minicpmv4-7|MiniCPM-V 4.7]]
- [[qwen3-5|Qwen 3.5]]

## Sources

[^1]: "2026-04-01: Qwen3.6-Plus, an API model with a 1M-token context, listed in the release notes on 1 April. The blog and the press release are dated 2 April." <https://qwen.day/articles/qwen-timeline>
[^2]: "The pattern is consistent with the architectures: Qwen 3.6 27B wins on coding and instruction-following, where the dense model's training emphasis and consistent activation across all 27B params shows up. DeepSeek V4 wins on reasoning, math, and broad-knowledge evals, where having ~37B active parameters and a 671B-param knowledge bank at training time gives it more to draw from." <https://specpicks.com/reviews/qwen-3-6-27b-vs-deepseek-v4-single-5090-2026>
[^3]: "Where Qwen 3.6 Plus leads (per Alibaba's benchmarks): MCPMark, DeepPlanning, OmniDocBench, RealWorldQA, GPQA. These are primarily tool-use, document parsing, and reasoning benchmarks." <https://serenitiesai.com/articles/qwen-3-6-plus-complete-guide>
[^4]: "Qwen (通义千问, "Tongyi Qianwen") is Alibaba Cloud's family of large language models." <https://aiproductnews.com/qwen-ai-review-access-qwen-3-6>
