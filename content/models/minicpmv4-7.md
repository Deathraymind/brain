---
title: "MiniCPM-V 4.7"
released: "2026-10-12"
year: 2026
checked: "2026-12-28 04:02"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-10-12 [^1] |
| **Sizes** | 35B |
| **Least VRAM needed** | ~24 GB VRAM at 4-bit (estimate) |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

*Nothing found that could be checked.*

## Best for

- MiniCPM-V 4.7 was made by OpenBMB (Open Brain Multi-Modal), who describe it as "the latest model in the MiniCPM-V series" and "OpenBMB's On-Device MoE Vision Model." [^2]

## Weaknesses

- MiniCPM-V 4.7 handles common world languages well but shows script mixing and cross-language contamination when translating rarer languages, with Thai rendered in Arabic script, Chinese characters leaking into Korean lines, and Greek lines contaminated. [^3]
- The 1B version of MiniCPM-V 4.7 fails badly at handwriting OCR and broad multilingual translation, merging multiple lines of a note into one garbled sentence and mostly returning English instead of the target language. [^4]
- MiniCPM-V 4.7 struggles with multi-step or long-form instructions, completing only one of four sub-tasks on an open-ended creative prompt and misreading key scene details. [^5]
- MiniCPM-V 4.7 trails [[qwen3-8|Qwen3.8]]-27B on ScreenSpot GUI grounding, scoring 86.99 to the competitor's 93.31 when finding interface elements on screen. [^6]

## VRAM and hardware

- Ollama has an official registry entry and pull command for the model. [^7]
- llama.cpp supports it via the -hf flag (which also pulls the matching mmproj vision projector). [^8]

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

- [[qwen3-6|Qwen 3.6]]

## Sources

[^1]: "2026-10-12 · MiniCPM-V 4.7 released — the first open-source MoE model to run smoothly on-device without compromising performance, setting a new multimodal performance–efficiency Pareto frontier." <http://github.com/OpenBMB/MiniCPM-V>
[^2]: "MiniCPM-V 4.7 comes in two versions: 1B and 35B-A3B. The 35B MoE model runs smoothly on systems like iOS and Android with approximately 3GB of memory, while the 1B version ranks in the top tier for its size in OCR, mathematics, and video understanding capabilities." <https://openbmb.cn/en/model/minicpm-v-4-7>
[^3]: "Rarer languages fared worse: Thai output came back rendered in Arabic script, Chinese characters leaked into lines that were supposed to be Korean, and Greek lines showed similar contamination." <https://www.mindstudio.ai/blog/minicpm-v-4-7-local-test>
[^4]: "this 1B model cannot reliably read messy handwriting or handle broad multilingual translation, a limitation shared, to a lesser degree, by its larger 35B sibling." <http://www.mindstudio.ai/blog/minicpm-v-4-7-1b-benchmark-test>
[^5]: "On an open-ended creative prompt with four sub-tasks, it only completed one part and misread key details of the scene, suggesting it struggles with multi-step or long-form instructions." <http://www.mindstudio.ai/blog/minicpm-v-4-7-1b-benchmark-test>
[^6]: "It loses where agents need it most. Qwen3.8-27B scores 93.31 on ScreenSpot... to MiniCPM's 86.99" <https://www.reviewramble.com/models/minicpm-v-4-7>
[^7]: "`ollama run hf.co/openbmb/MiniCPM-V-4.7-35B-A3B-gguf:Q4_K_M`" <https://huggingface.co/openbmb/MiniCPM-V-4.7-35B-A3B-gguf>
[^8]: "`llama serve -hf openbmb/MiniCPM-V-4.7-35B-A3B-gguf:Q4_K_M # WebUI + OpenAI-compatible API on :9931`" <https://huggingface.co/openbmb/MiniCPM-V-4.7-35B-A3B-gguf>
