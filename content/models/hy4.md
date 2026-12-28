---
title: "Hy4 preview"
released: "2026-08-28"
year: 2026
checked: "2026-12-28 07:34"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-08-28 [^1] |
| **Sizes** | 49B, 770B |
| **Least VRAM needed** | ~34 GB VRAM at 4-bit (estimate) |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

*Nothing found that could be checked.*

## Best for

*Nothing found that could be checked.*

## Weaknesses

- The AI model Hy4 preview has two self-acknowledged weaknesses — it spends longer than necessary reasoning through complex tasks, and it tends to over-verify its own completed work — and it is an early-release checkpoint with real headroom left in both pre-training and post-training. [^2]

## VRAM and hardware

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
| 49B | ~34 GB | ~58 GB | ~109 GB | no |
| 770B | ~518 GB | ~899 GB | ~1695 GB | no |

## Sizes and design

- The Hy4 preview model has 770B total parameters (with 49B activated per token), and yes, it is a Mixture-of-Experts (MoE) model developed by the Tencent Hy Team. [^3]

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

*Nothing found that could be checked.*

## Related

- [[kimik3|Kimi K3]]
- [[ling3-2flash|Ling-3.2-flash]]

## Sources

[^1]: "Tencent Hunyuan's fourth-generation flagship, released and open-sourced under Apache-2.0 on Aug 28 2026 (weights and an FP8 variant on Hugging Face as tencent/Hy4-preview)." <https://www.llm-releases.com/models/hy4-preview>
[^2]: "This is an early version of Hy4. There is real headroom left in both pre-training and post-training, and we are shipping with known issues — among them, spending longer than necessary reasoning through complex tasks, and a tendency to over-verify its own work." <https://huggingface.co/tencent/Hy4-preview>
[^3]: "Hy4 preview is a new-generation Mixture-of-Experts (MoE) flagship model developed by the Tencent Hy Team. The model comprises 770B total parameters, of which 49B are activated per token." <https://huggingface.co/tencent/Hy4-preview>
