---
title: "Ling-3.2-air"
released: "2026-11-23"
year: 2026
checked: "2026-12-28 10:30"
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

*Nothing found that could be checked.*

## Best for

- Ling-3.2-air is an open-weight multimodal model made by Ant Group's inclusionAI / Ling team, and it is best at agentic office tasks—workflow automation across business apps, terminal operations, and professional document reasoning—rather than harder general reasoning or long software engineering. [^2]

## Weaknesses

- The AI model Ling-3.2-air hallucinates about half the time when it does not know an answer — a 49.3% hallucination rate with only 24.0% accuracy on the AA-Omniscience test, which is the same shortcoming Ant admits in its own legal benchmark. [^3]
- The AI model Ling-3.2-air is hard to run or access for many users, because individual users without a multi-GPU budget must use community quant versions at their own accuracy risk, while API-only users have no entry point at all. [^4]

## VRAM and hardware

- For a Q4_K_M build on a typical consumer card, the minimum setup that holds the model and its context in memory is about 96 GB of total memory (for example, a 12 or 16 GB GPU paired with 96 GB of system RAM). [^5]
- Yes, the Ling-3.2-air model can run in both llama.cpp and Ollama, and its GGUF files are available on Hugging Face (e.g. bartowski/Ling-3.2-air-GGUF). [^6]
- Ollama support is unofficial/community-based rather than a native library entry, and Ollama/LM Studio do not yet list the model in their catalogs. [^7]
- GGUF files are also available from other community repositories (Xylolabs, linuxid10t) with matching llama.cpp and Ollama instructions. [^8]

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

- On the Artificial Analysis leaderboard, Ling-3.2-air scored 24.03% on AA-Omniscience v1.1 Accuracy and 50.72% on its Non-Hallucination Rate. [^9]

## License

*Nothing found that could be checked.*

## Related

- [[qwen3-8|Qwen3.8]]

## Sources

[^1]: "The Hugging Face API records the inclusionAI/Ling-3.2-air repository as created at 2026-11-23T03:55:12Z — 11:55 Beijing time on November 23." <https://modelbrief.app/ling-3-2-air/articles/ling-3-2-air-launch-overview/>
[^2]: "On agentic office tasks (AutomationBench-AA, Terminal-Bench 4.0, TAU3-Banking, SkillsBench)... the small open model beats the closed comparison models Ant chose. On harder general reasoning and long software engineering (HLE, SWE-bench Pro, DeepSWE), it trails them." <https://i10x.ai/news/ant-ling-3-2-air-open-weights-124b-workflow-automation>
[^3]: "The most serious limitation is hallucination. AA-Omniscience measured air's accuracy at just 24.0%, with a hallucination rate of 49.3% — when it does not know the answer, about half the time it invents one instead of admitting it does not know." <http://modelbrief.app/ling-3-2-air/articles/ling-3-2-air-limits>
[^4]: "That locks out two kinds of users: individual users without a multi-GPU budget, who can only take the community quants (GGUF Q4_K_M ~80.4 GB, NVFP4A16 ~77.9 GB, runnable on a single 96 GB card) at their own accuracy risk; and API-only users, who have no entry point at all." <http://modelbrief.app/ling-3-2-air/articles/ling-3-2-air-limits>
[^5]: "Q4_K_M needs a 96 GB machine on a 12 or 16 GB card, and a 64 GB machine is only enough from a 32 GB card up, with little to spare." <https://toolmintx.in/blog/ling-3-2-air-vram-moe-offload-gguf>
[^6]: "There is no official Ollama library entry yet; the only Ling model listed there is Ling-3.0-flash." <https://freakyjolly.com/ling-3-2-air-guide>
[^7]: "Ollama and LM Studio don't list it yet." <https://webdiga.com/ling-3-2-air-local>
[^8]: "`ollama run hf.co/linuxid10t/Ling-3.2-air-GGUF:Q4_K_M`" <https://huggingface.co/linuxid10t/Ling-3.2-air-GGUF>
[^9]: "AA-Omniscience v1.1 Accuracy (24.03%) ... AA-Omniscience v1.1 Non-Hallucination Rate (50.72%)" <https://artificialanalysis.ai/models/ling-3-2-air>
