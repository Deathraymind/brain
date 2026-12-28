---
title: "Qwen4"
released: "2026-11-16"
year: 2026
checked: "2026-12-28 03:36"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-11-16 [^1] |
| **Sizes** | 35B |
| **Least VRAM needed** | ~24 GB VRAM at 4-bit (estimate) |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

- Qwen4 beats the open-weight Inkling 2 Mini on most shared benchmarks but ranks below GLM-5.2 on the majority of them. [^2]
- Qwen4-35B-A3B wins on professional and medical reasoning tasks but loses on pure multi-file code reasoning. [^3]

## Best for

*Nothing found that could be checked.*

## Weaknesses

- Qwen4-35B-A3B regresses sharply on instruction following and general (non-thinking) tasks versus Qwen 3.8 27B, with large drops across IFBench, IFEval and LiveCodeBench. [^4]
- Qwen4-35B-A3B's coding ability collapses at realistic context lengths and it repeatedly fails agentic tasks like ignoring read_file, fabricating context, and re-issuing identical tool calls. [^5]

## VRAM and hardware

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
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

- [[mistral5nano|Mistral 5 Nano Preview]]

## Sources

[^1]: "Hangzhou, China, November 16, 2026 - Alibaba has released Qwen4-Max, the most capable model in the Qwen family to date." <https://www.alibabacloud.com/en/press-room/alibaba-unveils-qwen4-max?_p_lc=1>
[^2]: "Qwen4-35B-A3B beats Inkling 2 Mini on 36 of the 59 benchmarks they share. GLM-5.2 does best against it, ahead on 26 of 44." <https://www.benchmarkalmanac.com/models/qwen4-35b-a3b/>
[^3]: "on pure-code benchmarks such as FrontierCode-AA 2.0 that require multi-file, cross-function reasoning, Qwen4-35B-A3B trails Qwen3.8-Flash-Next by about 11 points. High-density programming reasoning still favors dense parameters." <https://www.winzheng.com/en/article/qwen4-35b-a3b-open-source-moe-single-gpu-benchmark>
[^4]: "When you look at full benchmark runs instead of cherry picked coding prompts, Qwen 4 35B A3B drops hard on instruction following and general non thinking tasks compared to Qwen 3.8 27B." <https://huggingface.co/Qwen/Qwen4-35B-A3B/discussions/141>
[^5]: "Qwen4-35B-A3B (Q4_K_M, thinking low): at ~100k+ context the model re-issues the identical tool call, repeats sentences, and re-answers its previous answer after compaction." <https://github.com/QwenLM/Qwen4/issues>
