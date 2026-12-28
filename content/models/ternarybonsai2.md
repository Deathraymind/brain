---
title: "Ternary Bonsai 2"
released: "2026-09-17"
year: 2026
checked: "2026-12-28 08:45"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-09-17 [^1] |
| **Sizes** | 9B |
| **Least VRAM needed** | ~7 GB VRAM at 4-bit (estimate) |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

*Nothing found that could be checked.*

## Best for

*Nothing found that could be checked.*

## Weaknesses

- Its long-horizon and agentic performance drops far more than the headline benchmark retention suggests, roughly to three-quarters rather than 98%. [^2]
- Its newest quantization formats cannot be loaded by mainstream inference software and older builds mangle the output unless PrismML's fork is used. [^3]

## VRAM and hardware

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
| 9B | ~7 GB | ~11 GB | ~21 GB | yes |

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

*Nothing found that could be checked.*

## Sources

[^1]: "September 17, 2026 • PrismML ... Today, we're releasing Ternary Bonsai 2 27B, our most capable model yet." <https://prismml.com/news/bonsai-2-27b>
[^2]: "Terminal-Bench 2.1 is reported at 52.8 vs 69.7 for FP16, and SWE-bench Verified at 60.8 vs 80.6. In other words, on these long sequential tasks, retention is closer to roughly three quarters than 98%." <https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf/discussions/47>
[^3]: "Stock llama.cpp, Ollama and LM Studio (GGUF) can't load the PQ2_0 or PTQ1_0 files." <https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf/blob/main/KNOWN_ISSUES.md>
