---
title: "Qwen3.8-Flash-Next"
released: "2026-08-26"
year: 2026
checked: "2026-12-28 10:43"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-08-26 [^1] |
| **Sizes** | 51B, 125B |
| **Least VRAM needed** | ~35 GB VRAM at 4-bit (estimate) |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

*Nothing found that could be checked.*

## Best for

*Nothing found that could be checked.*

## Weaknesses

- Qwen3.8-Flash-Next is very verbose in thinking mode, roughly doubling the median token count and inflating output bills. [^2]
- Qwen3.8-Flash-Next intermittently invents unrelated user tasks and misreads immediate tool results after tool calls. [^3]

## VRAM and hardware

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
| 51B | ~35 GB | ~60 GB | ~113 GB | no |
| 125B | ~85 GB | ~147 GB | ~276 GB | no |

## Sizes and design

- Qwen3.8-Flash-Next is a sparse mixture-of-experts model with a 125B-parameter backbone (51B additional N-gram embedding tables held off the accelerator), of which about 6B parameters are activated per token. [^4]

## Context and inputs

- The AI model Qwen3.8-Flash-Next accepts images and video as input, but it does not accept audio. [^5]

## Benchmarks

*Nothing found that could be checked.*

## License

*Nothing found that could be checked.*

## Related

- [[mistral5nano|Mistral 5 Nano Preview]]

## Sources

[^1]: "2026-08-26: We release Qwen3.8-Flash-Next." <https://github.com/QwenLM/Qwen3.8-Flash-Next>
[^2]: "Very verbose in thinking mode — Artificial Analysis saw it burn roughly twice the median token count on its index, which quietly inflates output bills and stretches single tasks to many minutes" <https://www.waitwhichmodel.fyi/models/qwen3-8-flash-next>
[^3]: "Qwen3.8 Flash Next and 27B intermittently invent unrelated user tasks and misread immediate tool results after tool calls" <https://huggingface.co/Qwen/Qwen3.8-Flash-Next/discussions/68>
[^4]: "Qwen3.8-Flash-Next is a sparse mixture-of-experts model with 125B total parameters, 6B activated per token, and additional 51B parameters of n-gram embedding tables held off the accelerator." <https://arxiv.org/html/2608.30320>
[^5]: "It accepts text, image, and video input... Audio input is not supported." <https://docs.nvidia.com/nim/large-language-models/2.1.4/get-started/advanced/get-started-qwen3.8-flash-next.md>
