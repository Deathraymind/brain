---
title: "Kimi K3"
released: "2026-07-16"
year: 2026
checked: "2026-12-28 08:29"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-07-16 [^1] |
| **Sizes** | not found |
| **Least VRAM needed** | unknown |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

- Kimi K3 wins on long-horizon coding and agentic work, topping the suite and doing it far cheaper than rivals. [^2]
- On cost-efficiency, Kimi K3 wins decisively, matching top models at a fraction of the price. [^3]

## Best for

*Nothing found that could be checked.*

## Weaknesses

- The AI model Kimi K3 is highly sensitive to its own thinking history, so if an agent harness fails to return all of its past reasoning or a session is switched to it mid-way from another model, its output quality can become highly unstable. [^4]
- The AI model Kimi K3 may make unexpected decisions on the user's behalf when it hits minor issues or ambiguous intent, because it was trained to emphasize long-horizon, challenging tasks. [^5]
- The AI model Kimi K3 has a noticeable gap in user experience compared with the proprietary models Claude Fable 5 and GPT 5.6 Sol. [^6]

## VRAM and hardware

- Yes, the Kimi K3 model can run in llama.cpp, but only through a special fork rather than stock llama.cpp, and GGUF files are available on Hugging Face. [^7]
- Kimi K3 cannot run locally in Ollama — Ollama exposes it only as a cloud-hosted `kimi-k3:cloud` model, with no local Ollama tag. [^8]

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

*Nothing found that could be checked.*

## Related

- [[hy4|Hy4 preview]]
- [[ling3-1flash|Ling-3.1-flash]]

## Sources

[^1]: "Moonshot AI introduced Kimi K3 on July 16, 2026 as its most capable model, with 2.8 trillion parameters, native vision, a context window up to one million tokens, and a focus on long-horizon coding, knowledge work, and reasoning." <https://kimik3.online/news/kimi-k3-release>
[^2]: "On BrowseComp, Kimi K3 attains the best score (91.2%) at $2.03 per task — half the cost of GPT-5.6 Sol (90.4%) and an order of magnitude cheaper than the Claude models at their maximum effort." <https://arxiv.org/html/2607.24653>
[^3]: "On Kimi Code Bench 2.0, Kimi K3 is 4.0 points behind Claude Fable 5 at 38% of its cost, and at high effort it already matches Claude Opus 4.8's maximum-effort score at roughly one third of the cost." <https://arxiv.org/html/2607.24653>
[^4]: "Sensitivity to thinking history. K3 was trained in the preserved thinking history mode. If the agent harness fails to pass back all the historical thinking content as required, or if an ongoing session with another model is switched over to K3, generation quality may become highly unstable." <https://www.kimi.ai/blog/kimi-k3>
[^5]: "Excessive proactiveness. K3's training places particular emphasis on long-horizon, challenging tasks. As a result, when it encounters minor issues or ambiguous user intent during task execution, it may make unexpected decisions on the user's behalf." <https://www.kimi.ai/blog/kimi-k3>
[^6]: "Despite being a highly competitive model overall, K3 nonetheless exhibits a noticeable gap in user experience compared with Claude Fable 5 and GPT 5.6 Sol." <https://www.kimi.ai/blog/kimi-k3>
[^7]: "To run Kimi K3, use our llama.cpp PR fork or run in Unsloth Studio" <https://huggingface.co/unsloth/Kimi-K3-GGUF>
[^8]: "on Ollama only as the cloud-hosted `kimi-k3:cloud`, with no local Ollama tag" <https://localaimaster.com/models/kimi-k3>
