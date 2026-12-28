---
title: "Nemotron-Labs Cascade-3"
released: "2026-12-18"
year: 2026
checked: "2026-12-28 06:06"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-12-18 [^1] |
| **Sizes** | not found |
| **Least VRAM needed** | unknown |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

- Nemotron-Labs Cascade-3 is a 30B Mixture-of-Experts model with only 3B activated parameters, built for best-in-class agentic coding. [^2]
- It loses badly on knowledge and reasoning benchmarks that require knowing things rather than acting, especially Humanity's Last Exam without tools. [^3]

## Best for

- Nemotron-Labs Cascade-3 is an open 30-billion-parameter Mixture-of-Experts model made by NVIDIA (its Nemotron-Labs research group) that is best at agentic coding — software engineering, terminal use, front-end coding, cybersecurity, and 3D creation. [^4]

## Weaknesses

- Nemotron-Labs Cascade-3's results are not independently verified, since every benchmark number comes from NVIDIA's own model card and no outside reproduction exists yet. [^5]
- Nemotron-Labs Cascade-3's best results depend on a specific sampling configuration, and it can stall for tens of thousands of reasoning tokens before producing any answer or tool call. [^6]
- Nemotron-Labs Cascade-3 provides no official quantized weights, requiring roughly 76 GB of memory to run the 63.2 GB BF16 model. [^7]

## VRAM and hardware

- A 24 GB GPU (like an RTX 4090) can hold the whole model in Q4_K_S with a 32K context and run it at ~179 tokens/s, while a 32 GB GPU (RTX 5090) runs Q5_K_M at ~238 tokens/s. [^8]
- Yes, NVIDIA's Nemotron-Labs Cascade-3 (30B-A3B) can run in both llama.cpp and Ollama, and GGUF files are available from third-party converters like bartowski, netprojects, Xylolabs, and omko-ai. [^9]

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

- The NVIDIA Nemotron-Labs Cascade-3 (30B-A3B) model published agentic coding, general agent, and STEM/reasoning benchmark scores, with a dash indicating a score was unavailable or omitted from NVIDIA's official report. [^10]

## License

*Nothing found that could be checked.*

## Sources

[^1]: "**Published:** December 18, 2026" <https://research.nvidia.com/labs/nemotron/nemotron-cascade-3>
[^2]: "We introduce Nemotron-Labs Cascade-3, an open 30B Mixture-of-Experts (MoE) model with 3B activated parameters that delivers best-in-class agentic coding capabilities." <https://research.nvidia.com/labs/nemotron/nemotron-cascade-3>
[^3]: "HLE without tools is 15.4, the lowest of the three, and it is also lower than Cascade 2's 17.7 on its own card." <https://openlux.ai/ai-news/1009>
[^4]: "We introduce Nemotron-Labs Cascade-3, an open 30B Mixture-of-Experts (MoE) model with 3B activated parameters that delivers best-in-class agentic coding capabilities. To get there, we massively scaled environments and data for agentic coding, building nearly 1M environments and tasks across software engineering (SWE), terminal use, front-end coding, cybersecurity, and 3D creation." <https://research.nvidia.com/labs/nemotron/nemotron-cascade-3>
[^5]: "Vendor-only evidence. All benchmark numbers come from NVIDIA's model card, and we found no independent evaluation." <https://aijedis.com/news/nemotron-labs-cascade-3-30b-a3b/>
[^6]: "With enable_thinking=true both streamed reasoning for 20 minutes (over 51k generated tokens each) without a first tool call or visible answer." <https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B/discussions/10>
[^7]: "Only BF16 weights from NVIDIA, 63.2 GB, so it needs about 76 GB of memory with no quantised build of its own." <https://www.anchorterminal.com/tools/nemotron-labs-cascade-3-30b-a3b>
[^8]: "an RTX 4090 (24 GB) holds it entirely in Q4_K_S with a 32K context, about 179 tokens/s; an RTX 5090 (32 GB) in Q5_K_M with a 32K context, about 238 tokens/s." <https://studiotvai.com/vram-requirements/nemotron-labs-cascade-3-30b-a3b>
[^9]: "Ollama 0.40.22 or newer runs the same files: `ollama run hf.co/omko-ai/Nemotron-Labs-Cascade-3-30B-A3B-llama_cpp-GGUF:OM-Q2_0-9.7GB`" <https://lmstudio.ai/niv-omko/nemotron-labs-cascade-3-30b-a3b>
[^10]: "Reported by NVIDIA. Nemotron-Labs-Cascade-3-30B-A3B Hugging Face model card, Benchmark Results table, Agentic Coding section, row 'SWE Verified', column Nemotron-Labs-Cascade-3-30B-A3B: 75.7." <https://www.llmreference.com/model/nemotron-labs-cascade-3-30b-a3b>
