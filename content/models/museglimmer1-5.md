---
title: "Muse Glimmer 1.5"
released: "2026-12-18"
year: 2026
checked: "2026-12-28 04:13"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-12-18 [^1] |
| **Sizes** | 30B |
| **Least VRAM needed** | ~21 GB VRAM at 4-bit (estimate) |

## What makes it special

- Muse Glimmer 1.5 keeps the same efficient architecture as 1.0 but delivers performance previously possible only with hundreds of billions of parameters, without increasing model size. [^2]

## Compared with competitors

- Muse Glimmer 1.5 wins decisively in agentic coding and general agent tasks, jumping from its predecessor's 6-point index score to 31, with Terminal-Bench 4.1 rising from 0.5% to 34.8% and FrontierCode-AA 2.0 from 1.3% to 26.2%. [^3]
- Muse Glimmer 1.5 beats larger frontier models on fabrication safety and on-screen computer use, but loses on pure knowledge recall, where its AA-Omniscience accuracy drops to 21% (the lowest of the compared models) and it refuses to answer 51% of questions. [^4]

## Best for

*Nothing found that could be checked.*

## Weaknesses

- Muse Glimmer 1.5's main weakness is factual knowledge — its AA-Omniscience accuracy falls to 21%, among the lowest of the models compared. [^5]
- Its science/reasoning is the weakest area, answering only 150 of GPQA Diamond's 198 graduate-level questions correctly and ranking last among the models it was set beside. [^6]
- When run through an agent, its llama.cpp speculative-decoding path has open tool-calling bugs (garbage tool arguments, unparsed-server errors, intermittent parse failures). [^7]
- Because the weights are open, its safety safeguards — including refusal behavior — can be weakened or removed through fine-tuning, and Meta requires compliance with its own acceptable-use policy. [^8]

## VRAM and hardware

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
| 30B | ~21 GB | ~36 GB | ~67 GB | partly, rest in system RAM (slower) |

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

*Nothing found that could be checked.*

## Sources

[^1]: "Meta released it on 18 December 2026." <https://ai.info/ru/tracker/models/muse-glimmer-1-5>
[^2]: "It's the same efficient architecture as Muse Glimmer 1.0, but delivers performance previously only possible with hundreds of billions of parameters." <https://research.meta.ai/blog/muse-glimmer-1-5>
[^3]: "Large gains over Muse Glimmer, particularly in agentic coding. Its Intelligence Index score rises from 6 to 31. Compared with Muse Glimmer (high), Terminal-Bench 4.1 rises from 0.5% to 34.8%, FrontierCode-AA 2.0 from 1.3% to 26.2%, and AA-Briefcase from 487 to 1545 Elo" <https://artificialanalysis.ai/articles/meta-muse-glimmer-1-5>
[^4]: "Knowledge is the main weakness, though it hallucinates far less than Muse Glimmer. Its AA-Omniscience accuracy falls from 28% to 21%, among the lowest of the models we compared. It declines to answer 51% of questions, up from 5% for Muse Glimmer, which cuts its hallucination rate from 84% to 34%" <https://artificialanalysis.ai/articles/meta-muse-glimmer-1-5>
[^5]: "Knowledge is the main weakness, though it hallucinates far less than Muse Glimmer. Its AA-Omniscience accuracy falls from 28% to 21%, among the lowest of the models we compared." <https://artificialanalysis.ai/articles/meta-muse-glimmer-1-5>
[^6]: "Science is its weakest test. It answered 150 of GPQA Diamond's 198 questions correctly... It thought for 7 100 tokens per question on average." <https://carouter.ai/blog/muse-glimmer-1-5-model-benchmark-speed-and-quality>
[^7]: "Its llama.cpp speculative decoding path also has open tool-calling bugs, which matter if an agent is the reason you run it." <https://dev.to/rosgluk/muse-glimmer-15-vs-qwen4-local-rtx-5090-test-1lgn>
[^8]: "Additional training can weaken or remove the refusal behavior, and in that case Meta's safety evaluations no longer apply... use by anyone under 18 is not intended." <https://chaen.ai/en/journal/2026-12-22-meta-muse-glimmer-1-5-local-30b-287454/>
