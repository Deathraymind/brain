---
title: "Kimi K2.6"
released: "2026-04-20"
year: 2026
checked: "2026-12-28 06:20"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-04-20 [^1] |
| **Sizes** | 1000B |
| **Least VRAM needed** | ~672 GB VRAM at 4-bit (estimate) |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

- Kimi K2.6 ties its closest open-weights peers—[[qwen3-6|Qwen3.6]] Preview (max) and [[deepseek4pro|DeepSeek-V4-Pro]] (max)—at an Intelligence Index score of 52, rather than beating them. [^2]
- Kimi K2.6 has a notably low hallucination rate (39.26%), lower than its predecessor [[kimik2-5|Kimi K2.5]] (64.6%) and comparable to Claude Opus 4.7 (36.18%). [^3]

## Best for

*Nothing found that could be checked.*

## Weaknesses

- The Kimi K2.6 model is notably weak on factual knowledge, scoring only 34.9 on the SimpleQA fact-checking benchmark. [^4]
- The Kimi K2.6 model has a weak agentic index of 20.5, ranking well behind GLM-5.3 despite being far larger in active parameters. [^5]
- The Kimi K2.6 model is unreliable at tool calling and function execution, listing correct function calls but not actually executing them, and frequently hitting request limits even after reasoning already holds the correct answer. [^6]
- The Kimi K2.6 model is limited to a 256K context window. [^7]

## VRAM and hardware

- Yes, Kimi K2.6 can run in both llama.cpp and Ollama, and GGUF files are available from several sources. [^8]
- A warning: some custom quantizations (e.g., ubergarm's ik_* quants) require the ik_llama.cpp fork and will not run on mainline llama.cpp, Ollama, LM Studio, or KoboldCpp. [^9]

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
| 1000B | ~672 GB | ~1167 GB | ~2201 GB | no |

## Sizes and design

- Kimi K2.6 is a Mixture-of-Experts (MoE) model with 1 trillion (1T) total parameters, of which only 32 billion (32B) are active per token during inference. [^10]

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

- The Kimi K2.6 AI model is released under the Modified MIT License, and yes, commercial use is allowed. [^11]

## Related

- [[deepseek4pro|DeepSeek V4 Pro]]
- [[qwen3-6|Qwen 3.6]]

## Sources

[^1]: "Kimi K2.6 is an open-weights model from Moonshot, released April 20, 2026. It has an ECI score of 152 and ranks 75th (tied with 5 other models) of 276 tracked models." <https://epoch.ai/models/kimi-k2-6>
[^2]: "The closest open-weights competitors are Qwen3.6 Preview set to max reasoning and DeepSeek-V4-Pro set to max reasoning (tied at 52)." <https://www.deeplearning.ai/the-batch/kimi-k2-6-matches-open-qwen3-6-max-anddeepseek-v4-falls-just-behind-top-closed-models>
[^3]: "Artificial Analysis measured Kimi K2.6's hallucination rate ... at 39.26 percent. This is lower than Kimi K2.5 (64.6 percent) and roughly comparable to Anthropic Claude Opus 4.7 (36.18 percent)" <https://www.deeplearning.ai/the-batch/kimi-k2-6-matches-open-qwen3-6-max-anddeepseek-v4-falls-just-behind-top-closed-models>
[^4]: "SimpleQA 34.9: weak on facts" <https://modeldisect.com/models/kimi-k2-6>
[^5]: "Agentic index 20.5 — well behind GLM-5.3 at a third the active size" <https://modeldisect.com/models/kimi-k2-6>
[^6]: "On SQL data analysis all 9 failures were hitting the 80-request limit, often after its reasoning already held the correct answer... Its failures came mostly from incomplete checking, running out of requests." <https://pydantic.dev/models/list/kimi-k2.6/pydantic_ai>
[^7]: "256K context only" <https://modeldisect.com/models/kimi-k2-6>
[^8]: "Kimi-K2.6 is uploaded as int4, and with a small patch by jukofyork, Q4_0 maps 1:1 from the original FFN tensors, making it lossless quality" <https://huggingface.co/bartowski/moonshotai_Kimi-K2.6-GGUF>
[^9]: "Except for the Q4_X, the other quants in this collection REQUIRE ik_llama.cpp fork to support the ik's latest SOTA quants and optimizations! Do not download these big files and expect them to run on mainline vanilla llama.cpp, ollama, LM Studio, KoboldCpp, etc!" <https://huggingface.co/ubergarm/Kimi-K2.6-GGUF>
[^10]: "Built on a Mixture-of-Experts (MoE) architecture with 1 trillion total parameters (32B active), it delivers long-horizon coding capabilities across Rust, Go, Python, frontend, and DevOps workflows." <https://docs.api.nvidia.com/nim/reference/moonshotai-kimi-k2-6>
[^11]: "Our only modification part is that, if the Software (or any derivative works thereof) is used for any of your commercial products or services that have more than 100 million monthly active users, or more than 20 million US dollars (or equivalent in other currencies) in monthly revenue, you shall prominently display "Kimi K2.6" on the user interface of such product or service." <https://huggingface.co/moonshotai/Kimi-K2.6/raw/main/LICENSE>
