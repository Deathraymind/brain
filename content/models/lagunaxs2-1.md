---
title: "Laguna XS 2.1"
released: "2026-07-02"
year: 2026
checked: "2026-12-28 09:23"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-07-02 [^1] |
| **Sizes** | not found |
| **Least VRAM needed** | unknown |

## What makes it special

- It ships open-weight DFlash speculator models that roughly double inference speed, making local runs faster than before. [^2]

## Compared with competitors

- Laguna XS 2.1 is Poolside's 33B total parameter / 3B activated Mixture-of-Experts model built specifically for agentic coding and long-horizon software engineering on a local machine. [^3]

## Best for

- Laguna XS 2.1 is best at agentic coding and long-horizon coding work on a local machine (such as fixing real code issues and terminal-style tasks), and it was made by Poolside, a company that builds AI models for software engineering. [^4]

## Weaknesses

- Laguna XS 2.1 is a coding specialist, so it is text-only and was neither built nor measured for knowledge, maths or general reasoning. [^5]
- Laguna XS 2.1 can return empty output on Apple Silicon, caused by a pending Metal overflow in the MoE down-projection. [^6]
- Laguna XS 2.1 is a heavy reasoner, so starved token budgets return nothing and it needs a large max_tokens. [^7]
- Laguna XS 2.1 has no safety results, only general cautions for agent use, and Poolside never replies to its discussions. [^8]
- Laguna XS 2.1's template and generation_config disagree on thinking, so some servers render thinking off even though the config turns it on. [^9]

## VRAM and hardware

- Yes, the Laguna XS 2.1 model runs in both llama.cpp and Ollama, and GGUF files are available through multiple community repositories (poolside, bartowski, lmstudio-community, ggml-org, AtomicChat). [^10]

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

*Nothing found that could be checked.*

## Sources

[^1]: "Today we're releasing Laguna XS 2.1, an upgraded version of our Laguna XS.2 model." ... "2026-07-02" <https://poolside.ai/blog/introducing-laguna-xs-2-1>
[^2]: "these speculator models double the achieved tok/s, making local inference of XS 2.1 even faster than it was before." <https://poolside.ai/blog/introducing-laguna-xs-2-1>
[^3]: "Laguna XS 2.1 is a 33B total parameter Mixture-of-Experts model with 3B activated parameters per token, designed for agentic coding and long-horizon work on a local machine. It's the same architecture as XS.2, with a notable improvement on SWE-bench Multilingual and stronger performance on terminal-style tasks." <https://poolside.ai/blog/introducing-laguna-xs-2-1>
[^4]: "Laguna XS 2.1 is a 33B total parameter Mixture-of-Experts model with 3B activated parameters per token designed for agentic coding and long-horizon work on a local machine." <https://huggingface.co/poolside/Laguna-XS-2.1>
[^5]: "A coding specialist — text-only, and neither built nor measured for knowledge, maths or general reasoning" <https://www.waitwhichmodel.fyi/models/laguna-xs-2-1>
[^6]: "Ollama on Apple Silicon can return empty output, a Metal overflow in the MoE down-projection with the fix still pending" <https://www.waitwhichmodel.fyi/models/laguna-xs-2-1>
[^7]: "Heavy reasoner — starved token budgets return nothing; needs a big max_tokens" <https://goldiebench.com/models/laguna>
[^8]: "The main risks are that nobody at Poolside answers its discussions, there are no safety results, and the SGLang route runs repository code." <https://www.anchorterminal.com/tools/laguna-xs-2-1>
[^9]: "The card and generation_config say thinking is on; the template says off, so some servers render it off." <https://loreto.io/harnesses/laguna-xs-2.1>
[^10]: "Laguna XS 2.1 has launch-day support in vLLM, SGLang, Transformers and Llama.cpp, and TRT-LLM thanks to the support of the team at NVIDIA." <https://ollama.com/library/laguna-xs-2.1:latest>
