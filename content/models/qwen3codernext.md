---
title: "Qwen3-Coder-Next"
released: "2026-02-03"
year: 2026
checked: "2026-12-28 10:02"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-02-03 [^1] |
| **Sizes** | not found |
| **Least VRAM needed** | unknown |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

*Nothing found that could be checked.*

## Best for

- Qwen3-Coder-Next was made by Alibaba's Qwen team (Alibaba Cloud). [^2]

## Weaknesses

- Qwen3-Coder-Next may need more interaction turns than necessary to reach a correct solution on some complex tasks, pointing to weaker reasoning efficiency and long-horizon planning. [^3]
- Qwen3-Coder-Next's capability trade-offs stem from its deliberately small active compute footprint and lower total training compute, which enable efficient deployment but cap harder performance. [^4]

## VRAM and hardware

- Qwen3-Coder-Next is officially supported in both llama.cpp and Ollama, with GGUF files available from multiple Hugging Face repos. [^5]

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

- The benchmark scores published for Qwen3-Coder-Next, an 80-billion-parameter open-weight model that activates only 3 billion parameters during inference, were reported in its technical report across coding-agent, coding, general knowledge, and math benchmarks. [^6]

## License

*Nothing found that could be checked.*

## Related

- [[kimik2-5|Kimi K2.5]]

## Sources

[^1]: "Qwen3-Coder-Next is an open-weight coding model from Alibaba's Qwen team, released on February 3, 2026 and built on the Qwen3-Next-80B-A3B-Base hybrid-attention architecture." <https://ai-tldr.dev/models/qwen3-coder-next/>
[^2]: "Qwen3-Coder-Next is an 80-billion-parameter Mixture of Experts (MoE) code model from Alibaba's Qwen team, activating only 3 billion parameters per forward pass." <https://lambda.com/inference-models/qwen/qwen3-coder-next>
[^3]: "for some complex tasks, the model may require more interaction turns to reach a correct solution, motivating future work on improving reasoning efficiency through reinforcement learning and better long-horizon planning." <https://arxiv.org/html/2603.00729>
[^4]: "Qwen3-Coder-Next is designed with a significantly smaller active compute footprint and lower total training compute, which enables efficient deployment but introduces capability trade-offs." <https://arxiv.org/html/2603.00729>
[^5]: "For local use, applications such as Ollama, LMStudio, MLX-LM, llama.cpp, and KTransformers have also supported Qwen3." <https://huggingface.co/unsloth/Qwen3-Coder-Next-GGUF>
[^6]: "A key highlight is the model's exceptional efficiency. Despite its relatively compact size of 80A3, Qwen3-Coder-Next achieves results that are on par with, and in some cases outperform, much larger models." <https://arxiv.org/html/2603.00729>
