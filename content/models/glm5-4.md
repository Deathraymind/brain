---
title: "GLM-5.4"
released: "2026-11-23"
year: 2026
checked: "2026-12-28 11:21"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-11-23 [^1] |
| **Sizes** | not found |
| **Least VRAM needed** | unknown |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

- GLM-5.4 is Z.ai's first flagship Loop Transformer model, and on launch day it is "a clear step up from GLM-5.3, but not yet a challenger to the frontier." [^2]
- It wins against its own predecessor GLM-5.3, beating it in 51.1% of 200 real coding tasks (losing 23.1%), and it wins on coding arenas and on cost. [^3]
- It loses to the leading closed models on hard reasoning and knowledge, ranking seventh of 19 on KingBench 4, five points behind Gemini 4 Neon and nine behind Claude Fable 5.2, and behind GPT-5.4 Pro on knowledge, maths and reasoning. [^4]

## Best for

- GLM-5.4 was made by the Chinese AI lab Z.ai (also known as Zhipu AI), and per its official technical blog it is best at "Generalized Coding"—using code as the foundation to solve a much wider range of tasks beyond traditional software development, such as generating and editing videos, building comp [^5]

## Weaknesses

- GLM-5.4's main weakness is that, built on the Loop Transformer architecture, it tends to get caught in overly long "marathon thinking" loops of self-correction, which slows it down even though the extra reflection does improve accuracy. [^6]

## VRAM and hardware

- The smallest documented build is RadixArk's NVFP4 conversion, which needs about 522.9 GB of pooled memory at 8k context. [^7]
- No consumer, Mac, or CPU build runs it yet on release day. [^8]

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

- GLM-5.4's own launch blog did not publish any standard benchmark table for the flagship model; a Z.ai team member said scores for the 750B flagship would be released later. [^9]
- On Artificial Analysis (independent, Max effort), GLM-5.4 scored Intelligence Index 37.0, Terminal-Bench 4.1 46.5%, FrontierCode-AA 2.0 28.2%, CritPt v2 70.0%, HLE-Diamond 36.9%, AA-Omniscience Non-Hallucination Rate 88.1%, MMMU-Pro 79.0%, AutomationBench-AA 57.6% and GDP.pdf 42.8%. [^10]

## License

*Nothing found that could be checked.*

## Sources

[^1]: "Z.ai released it on 23 November 2026. It is generally available." <https://ai.info/tracker/models/glm-5-4>
[^2]: "GLM-5.4 is a clear step up from GLM-5.3, but not yet a challenger to the frontier." <https://www.widelai.com/blog/glm-5-4-vs-kimi-k3-1-pro-glm-5-3-deepseek-v4-1-gemini-4-neon>
[^3]: "In Z.ai's own test of 200 real coding tasks it beats GLM-5.3 in 51.1% of them and loses 23.1%." <https://www.widelai.com/blog/glm-5-4-vs-kimi-k3-1-pro-glm-5-3-deepseek-v4-1-gemini-4-neon>
[^4]: "KingBench 4 places it seventh of 19, five points behind Gemini 4 Neon and nine behind Claude Fable 5.2." <https://www.widelai.com/blog/glm-5-4-vs-kimi-k3-1-pro-glm-5-3-deepseek-v4-1-gemini-4-neon>
[^5]: "The Chinese lab, also known as Zhipu AI, published a technical blog on 23 November. It said the model matches the intelligence of models with 2 to 3 trillion parameters." <https://thenextweb.com/news/zai-glm-5-4-loop-transformer-coding-model>
[^6]: "The model still has some limitations. Most notably, it tends to get caught in overly long "marathon thinking" loops, though this prolonged reflection and self-correction does consistently improve accuracy beyond its parameter count." <https://docs.z.ai/guides/llm/glm-5.4>
[^7]: "GLM-5.4 754B ships fixed builds needing 522.9 GB at NVFP4 or 874.7 GB at Native MXFP8." <https://canitrun.dev/models/glm-5.4/>
[^8]: "on release day neither llama.cpp nor MLX supported the architecture, so no Mac, consumer card or CPU build runs it yet." <https://canitrun.dev/models/glm-5.4/>
[^9]: "Z.ai has not published benchmark scores for the 750B GLM-5.4 model. A Z.ai team member said scores will come later... The evidence in the blog is an iso-parameter ablation on a 30B model." <https://www.marktechpost.com/2026/11/23/zai-glm-5-4-loop-transformer/>
[^10]: "Artificial Analysis GLM-5.4 (Max) Intelligence Index 37.0 ... Terminal-Bench 4.1 46.5% ... FrontierCode-AA 2.0 28.2% ... CritPt v2 70.0% ... HLE-Diamond 36.9% ... AA-Omniscience Non-Hallucination Rate 88.1% ... MMMU-Pro 79.0% ... AutomationBench-AA 57.6% ... GDP.pdf 42.8%" <https://openrouter.ai/z-ai/glm-5.4>
