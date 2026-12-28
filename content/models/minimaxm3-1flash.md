---
title: "MiniMax-M3.1-Flash"
released: "2026-10-19"
year: 2026
checked: "2026-12-28 07:06"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-10-19 [^1] |
| **Sizes** | not found |
| **Least VRAM needed** | unknown |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

*Nothing found that could be checked.*

## Best for

*Nothing found that could be checked.*

## Weaknesses

- MiniMax-M3.1-Flash cannot have its reasoning disabled, returning a 400 error if a request tries to turn thinking off. [^2]
- MiniMax-M3.1-Flash is weak at long-running terminal tasks, ranking 22nd out of 51 models on Vals Terminal-Bench 4.0 and trailing Opus 5. [^3]
- MiniMax-M3.1-Flash rejects sampling controls, so developers cannot set temperature or top_p. [^4]
- MiniMax-M3.1-Flash does not reliably honor the `stop` parameter, so a stop sequence does not reliably truncate the output. [^5]
- MiniMax-M3.1-Flash can produce a convincing-sounding explanation that still accompanies an incorrect result, so a good narrative does not mean correct work. [^6]

## VRAM and hardware

- The smallest public GGUF is about 129 GB, so it needs a machine with more than 128 GB of RAM/VRAM. [^7]
- You can also pull it via Ollama directly from Hugging Face. [^8]

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

- The headline agentic scores MiniMax-M3.1-Flash promoted are 76.2 on BankerToolBench, 73.7% on DeepSWE v1.1, 61.7 on OSWorld V2, 29.6 on Agents' Last Exam, and 82.2 on CyberGym. [^9]

## License

- MiniMax-M3.1-Flash is released under MiniMax's own MiniMax Community License, which is not an OSI open-source license. [^10]
- Small commercial users only need a one-time notice, while larger ones need prior written authorization. [^11]

## Sources

[^1]: "2026-10-19 ... Today, we officially roll out MiniMax M3.1 Flash." <https://www.minimax.io/blog/minimax-m31f>
[^2]: "M3.1 Flash's thinking feature can't be turned off: if you pass `thinking disabled` or `effort none` in a request, the API returns a 400 error." <https://help.apiyi.com/en/minimax-m3-1-flash-benchmark-review-en.html>
[^3]: "On the official Terminal Bench, it trails Opus 5 by 13.7 points; it ranks 22nd out of 51 models on Vals Terminal-Bench 4.0" <https://help.apiyi.com/en/minimax-m3-1-flash-benchmark-review-en.html>
[^4]: "No sampling controls. `temperature` and `top_p` are rejected; shape output through the prompt, `reasoning_effort` and stop sequences." <https://spicyapi.ai/reviews/minimax-m3-1-flash>
[^5]: "`stop` is not supported. Passing it does not truncate the output at the specified stop sequence." <https://help.aliyun.com/en/model-studio/minimax-m3-1-flash>
[^6]: "A convincing narrative did not make the calculation correct." <https://go.tabbit.ai/blog/minimax-m3-1-flash-review>
[^7]: "The smallest public GGUF of this model so far is 129 GB, which needs a machine with more than 128 GB." <https://ollama.com/orcarouter/MiniMax-M3.1-Flash-abliterated>
[^8]: "ollama run hf.co/unsloth/MiniMax-M3.1-Flash-GGUF" <https://doesitrun.ai/models/minimax-m3.1-flash/>
[^9]: "**Agentic performance:** A generational leap in agentic tasks, coding, and cybersecurity — 76.2 on BankerToolBench, 73.7% on DeepSWE v1.1, 61.7 on OSWorld V2, 29.6 on Agents' Last Exam, and 82.2 on CyberGym." <https://huggingface.co/MiniMaxAI/MiniMax-M3.1-Flash>
[^10]: "The weights are released under the MiniMax Community License. It grants use for non-commercial purposes." <https://platform.minimax.io/docs/guides/local-deploy-m3-1-flash>
[^11]: "if such products and services generate more than 20 million US dollars ... in yearly revenue ; otherwise, you only need to send a one-time notice to api@minimax.io" <https://huggingface.co/MiniMaxAI/MiniMax-M3.1-Flash/blob/main/LICENSE>
