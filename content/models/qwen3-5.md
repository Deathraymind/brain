---
title: "Qwen 3.5"
released: "2026-02-16"
year: 2026
checked: "2026-12-28 09:50"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-02-16 [^1] |
| **Sizes** | 4B, 9B, 27B, 35B, 122B, 397B |
| **Least VRAM needed** | ~4 GB VRAM at 4-bit (estimate) |

## What makes it special

- Qwen 3.5 is a native vision-language model, meaning it processes text and images/videos natively from the start rather than treating vision as an add-on, and it beats the earlier Qwen3-VL at comparable size. [^2]
- It uses an innovative hybrid architecture that fuses linear attention (via Gated Delta Networks) with a sparse mixture-of-experts. [^3]
- Despite holding 397 billion total parameters, only 17 billion are activated per forward pass, making it far faster and cheaper than earlier Qwen models. [^4]
- It is built to power autonomous agents, natively supporting agentic workflows and multi-turn interactions across mobile and desktop applications. [^5]

## Compared with competitors

*Nothing found that could be checked.*

## Best for

*Nothing found that could be checked.*

## Weaknesses

- Qwen 3.5 (4B and 9B) hallucinates at 80–82% and scores only 12.8%–14.7% accuracy on the AA-Omniscience knowledge/factual benchmark, making reliable factual recall a major weakness. [^6]

## VRAM and hardware

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
| 4B | ~4 GB | ~6 GB | ~10 GB | yes |
| 9B | ~7 GB | ~11 GB | ~21 GB | yes |
| 27B | ~19 GB | ~32 GB | ~60 GB | partly, rest in system RAM (slower) |
| 35B | ~24 GB | ~42 GB | ~78 GB | partly, rest in system RAM (slower) |
| 122B | ~83 GB | ~143 GB | ~269 GB | no |
| 397B | ~267 GB | ~464 GB | ~874 GB | no |

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

*Nothing found that could be checked.*

## Related

- [[apertus1-5|Apertus 1.5]]
- [[lfm3|LFM3]]
- [[nanbeige4-2|Nanbeige4.2]]
- [[qwen3-6|Qwen 3.6]]

## Sources

[^1]: "2026-02-16: We release Qwen3.5. The first release includes a 397B-A17B MoE model." <https://github.com/qwenlm/qwen3.5>
[^2]: "As a native vision-language model... outperforming Qwen3-VL at similar scales. Multilingual coverage grows from 119 to 201 languages/dialects" <https://alibabacloud.com/blog/qwen3-5-towards-native-multimodal-agents_602894>
[^3]: "Built on an innovative hybrid architecture that fuses linear attention (via Gated Delta Networks) with a sparse mixture-of-experts, the model attains remarkable inference efficiency" <https://alibabacloud.com/blog/qwen3-5-towards-native-multimodal-agents_602894>
[^4]: "although it comprises 397 billion total parameters, just 17 billion are activated per forward pass, optimizing both speed and cost without sacrificing capability" <https://alibabacloud.com/blog/qwen3-5-towards-native-multimodal-agents_602894>
[^5]: "Qwen3.5 provides a strong foundation for universal digital agents through its efficient hybrid architecture and native multimodal reasoning" <https://alibabacloud.com/blog/qwen3-5-towards-native-multimodal-agents_602894>
[^6]: "AA-Omniscience is a relative weakness, with hallucination rates of 80-82% for the 4B and 9B. Qwen3.5 4B scores -57 on AA-Omniscience with a hallucination rate of 80% and accuracy of 12.8%. Qwen3.5 9B scores -56 with 82% hallucination and 14.7% accuracy." <https://artificialanalysis.ai/articles/qwen3-5-small-models>
