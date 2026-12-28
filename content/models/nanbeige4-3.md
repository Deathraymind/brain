---
title: "Nanbeige4.3"
released: "2026-10-24"
year: 2026
checked: "2026-12-28 09:37"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-10-24 [^1] |
| **Sizes** | 3B, 33B, 33.12B |
| **Least VRAM needed** | ~3 GB VRAM at 4-bit (estimate) |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

- Nanbeige4.3 loses to [[qwen3-8|Qwen3.8]]-27B on SWE-Bench Pro (60.3 vs 61.7) and GDPval (84.8 vs 86.4), and it is basically tied with Qwen on Tau3-Bench (48.8 vs 48.5). [^2]
- Nanbeige4.3 loses on customer-facing office jobs—customer service representatives (21.1 vs 31.6) and secretaries and administrative assistants (28.8 vs 47.5)—because support quality depends more on what the model can look up than on the model itself. [^3]
- The compact Nanbeige4.3-3B wins the size war, scoring 15 on Artificial Analysis's Intelligence Index—the highest of any open-weight model under 20B total parameters—and setting a new Pareto-optimal point for intelligence versus parameter count. [^4]

## Best for

*Nothing found that could be checked.*

## Weaknesses

- Nanbeige4.3's scores are all vendor-reported with no independent leaderboard to check them against. [^5]

## VRAM and hardware

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
| 3B | ~3 GB | ~4 GB | ~8 GB | yes |
| 33B | ~23 GB | ~39 GB | ~74 GB | partly, rest in system RAM (slower) |
| 33.12B | ~23 GB | ~40 GB | ~74 GB | partly, rest in system RAM (slower) |

## Sizes and design

- Nanbeige4.3-33B has 33.12 billion parameters, and it is also not a mixture-of-experts model — it is a dense Llama-architecture model (52 layers, MLP width 22,016) in which all layers run on each token. [^6]

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

*Nothing found that could be checked.*

## Related

- [[qwen3-8|Qwen3.8]]

## Sources

[^1]: "At 02:49 UTC on 24 October 2026, a Hugging Face repository called Nanbeige/Nanbeige4.3-33B went public, four minutes after the base" <https://www.orcarouter.ai/blog/nanbeige-4-3-33b-teacher-model>
[^2]: "Against Qwen3.8-27B specifically... it trails on SWE-Bench Pro (60.3 vs 61.7) and GDPval (84.8 vs 86.4), and it's basically tied on Tau3-Bench... (48.8 vs 48.5)." <https://www.eesel.ai/blog/nanbeige-4-3>
[^3]: "on customer service representative tasks it scores 21.1 to Qwen's 31.6, and it also loses on secretaries and administrative assistants (28.8 vs 47.5)." <https://www.eesel.ai/blog/nanbeige-4-3>
[^4]: "Nanbeige4.3-3B scores 15 on the Artificial Analysis Intelligence Index, the highest of any open weights model under 20B total parameters... It sets a new Pareto-optimal point for Intelligence Index vs. Total Parameters." <https://artificialanalysis.ai/articles/nanbeige4-3-3b-is-the-highest-scoring-open-weights-model-under-20b-total-parameters>
[^5]: "Every number on the card is vendor-reported, and most of the suites it leads on (SkillsBench, Toolathlon-verified, Claw-Eval, AutomationBench, YC-Bench, WorkBuddy-Bench) have no independent leaderboard to check them against" <https://slm.expert/models/nanbeige4-3-3b/>
[^6]: "Nanbeige4.3-33B is a dense Llama-architecture model: 33.12 B parameters, 52 layers, hidden size 7168, 56 query and 8 KV heads, MLP width 22,016." <https://huggingface.co/primitive-ai/Nanbeige4.3-33B-mixed-NVFP4-FP8>
