---
title: "Kimi K2.5"
released: "2026-01-27"
year: 2026
checked: "2026-12-28 10:53"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-01-27 [^1] |
| **Sizes** | not found |
| **Least VRAM needed** | unknown |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

*Nothing found that could be checked.*

## Best for

*Nothing found that could be checked.*

## Weaknesses

- Kimi K2.5 is notably slow, generating output at only 40.9 tokens per second, which ranks it 32nd out of 65 models assessed and makes interactive coding and agent chains feel sluggish. [^2]
- Kimi K2.5 fabricates tool results, hallucinating content that did not originate from the actual tool response in tool-use tasks, which is a disqualifying reliability fault for agentic and research workflows. [^3]
- Kimi K2.5 has a smaller 256K context window than some frontier competitors, notably shorter than Claude Opus 4.6's 1M token window. [^4]

## VRAM and hardware

- GGUF files are available from several Hugging Face uploads, and the model runs in llama.cpp-based apps including LM Studio, Jan, and Ollama. [^5]
- The model is enormous (a 1T-parameter MoE), so it needs hundreds of GB of RAM/VRAM and runs slowly even with offloading. [^6]

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

*Nothing found that could be checked.*

## Related

- [[qwen3codernext|Qwen3-Coder-Next]]

## Sources

[^1]: "January 27, 2026 — Kimi K2.5 launched with open weights." <https://llmlineage.com/en/models/kimi-k2-5>
[^2]: "Speed complaints are consistent across reviews. Artificial Analysis measured K2.5's output at 40.9 tokens per second, ranking it 32nd out of 65 models assessed." <https://awesomeagents.ai/reviews/review-kimi-k2-5>
[^3]: "In a tool-use task, Kimi K2.5 hallucinated content that did not originate from the actual tool result. The score was consequently capped by the hallucination cap." <https://www.cruciblemark.com/reports/kimi-k2-5-0127/review>
[^4]: "Context window — 256K is large but significantly shorter than Claude Opus 4.6's 1M." <https://github.com/eltmon/overdeck/blob/main/docs/research/kimi-k2.5-k2.6-work-type-fit.md>
[^5]: "Works in LM Studio, llama.cpp, Jan and Ollama. No sign-in needed." <https://doesitrun.ai/models/kimi-k2.5/>
[^6]: "The 1.8-bit (UD-TQ1_0) quant will run on a single 24GB GPU if you offload all MoE layers to system RAM... With ~256GB RAM, expect ~10 tokens/s." <https://unsloth.ai/docs/models/tutorials/kimi-k2.5>
