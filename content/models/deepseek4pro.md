---
title: "DeepSeek V4 Pro"
released: "2026-04-24"
year: 2026
checked: "2026-12-28 07:21"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-04-24 [^1] |
| **Sizes** | not found |
| **Least VRAM needed** | unknown |

## What makes it special

- DeepSeek-V4-Pro is a Mixture-of-Experts transformer with 1.6 trillion total parameters and 49 billion activated per token, making it a large, sparsely-activated model. [^2]
- It also adds native OpenAI Responses API support, optimized for Codex with one-click setup. [^3]

## Compared with competitors

- It leads open‑weights models on real‑world agentic work with a 1554 GDPval‑AA score, ahead of [[kimik2-6|Kimi K2.6]], GLM‑5.1, GLM‑5 and MiniMax‑M2.7. [^4]

## Best for

*Nothing found that could be checked.*

## Weaknesses

- DeepSeek V4 Pro performs worse on multi-step agent tasks than Claude, scoring 51.8% on Toolathlon versus Claude's 54.2%. [^5]
- DeepSeek V4 Pro struggles with web development and visual design, making it less effective for front-end work. [^6]
- DeepSeek V4 Pro's full 1.6T parameter footprint requires 8x H100, making self-hosting a data-center-scale project. [^7]
- DeepSeek V4 Pro lacks Western compliance and data-residency guarantees, with data potentially processed in China. [^8]
- DeepSeek V4 Pro has limited documentation and availability outside Chinese regions compared to Western providers. [^9]

## VRAM and hardware

- At the smallest community quant, DeepSeek V4 Pro needs on the order of ~967 GB of VRAM, which exceeds a single RTX 4090 (24 GB). [^10]

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

*Nothing found that could be checked.*

## Related

- [[kimik2-6|Kimi K2.6]]

## Sources

[^1]: "DeepSeek AI released the first previews on April 24, 2026. Both V4 Pro and V4 Flash supported a one-million-token context window." <https://chinaai.chat/deepseek/models/v4>
[^2]: "two strong Mixture-of-Experts (MoE) language models — DeepSeek-V4-Pro with 1.6T parameters (49B activated) and DeepSeek-V4-Flash with 284B parameters (13B activated)" <https://arxiv.org/html/2606.19348>
[^3]: "Native OpenAI Responses API support, optimized for Codex with one-click setup." <https://api-docs.deepseek.com/news/news260813/>
[^4]: "Leading agentic performance among open weights models: DeepSeek V4 Pro (Max) leads open weight models on agentic real-world work tasks, scoring 1554 on GDPval-AA. This places it ahead of Kimi K2.6 (1484), GLM-5.1 (1535), GLM-5 (1402), and MiniMax-M2.7 (1514)." <https://artificialanalysis.ai/articles/deepseek-is-back-among-the-leading-open-weights-models-with-v4-pro-and-v4-flash>
[^5]: "Weak Toolathlon: 51.8%, below Claude's 54.2%. Multi-step agent tasks (10+ tool-call chains) have a slightly higher error rate." <https://bilalkose.com.tr/en/Blog/Details/deepseek-v4-pro-1-6-trillion-parameter-open-source-caught-claude-opus-2026>
[^6]: "Web Development Performance: The model struggles with visual design and scaffolding tasks, making it less effective for front-end development and visually intensive projects." <https://kittybnk.com/deepseek-v4-pro-review-agentic-coding-tests-and-benchmarks>
[^7]: "Total parameter footprint: hosting full 1.6T requires 8x H100. With smaller setups V4-Flash (284B) makes sense." <https://bilalkose.com.tr/en/Blog/Details/deepseek-v4-pro-1-6-trillion-parameter-open-source-caught-claude-opus-2026>
[^8]: "no established Western compliance or data residency guarantees (data may be processed in China)" <https://www.wiretensors.ai/tools/deepseek-v4-pro>
[^9]: "Documentation and availability outside Chinese regions remain limited compared to Western model providers; international adoption rates unproven" <https://www.wiretensors.ai/tools/deepseek-v4-pro>
[^10]: "DeepSeek V4 Pro (Withdrawn Listings)'s smallest variant needs about 967 GB, which exceeds a single RTX 4090 (24 GB)." <https://llmconfigurator.com/en/models/deepseek-v4-pro>
