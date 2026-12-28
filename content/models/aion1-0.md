---
title: "Aion 1.0 Instruct"
released: "2026-11-18"
year: 2026
checked: "2026-12-28 08:20"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-11-18 [^1] |
| **Sizes** | 2.3B |
| **Least VRAM needed** | ~3 GB VRAM at 4-bit (estimate) |

## What makes it special

- Compared with its predecessor Phi Silica, Aion 1.0 Instruct is a smaller 2.3 billion-parameter model that expands the input context window from 3,500 to 32,000 tokens. [^2]
- Unlike earlier versions that ran only on NPUs, Aion 1.0 Instruct also runs on supported NVIDIA and AMD GPUs, widening the range of Windows devices that can run local models. [^3]

## Compared with competitors

*Nothing found that could be checked.*

## Best for

*Nothing found that could be checked.*

## Weaknesses

- Aion 1.0 Instruct lacks the reasoning needed to fully grasp safety nuances and may be vulnerable to adversarial attacks. [^4]
- Aion 1.0 Instruct was not trained to excel at world knowledge, so its factual knowledge base is thin. [^5]

## VRAM and hardware

- Aion can run in llama.cpp, but only with a custom build that includes the `aion` architecture patch, because upstream llama.cpp does not natively know the architecture. [^6]
- Ollama does not support Aion 1.0 Instruct yet, so its GGUF files cannot be loaded through Ollama today. [^7]

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
| 2.3B | ~3 GB | ~4 GB | ~6 GB | yes |

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

- Aion 1.0 Instruct is released by Microsoft under the MIT License, which permits commercial use, modification, and redistribution as long as the copyright and license notice is kept. [^8]
- The MIT License text grants permission "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software." [^9]

## Sources

[^1]: "Microsoft published the weights of Aion 1.0 Instruct... on Hugging Face on November 18, 2026, under the MIT license." <https://claudegpt.si/news/microsoft-aion-1-0-instruct-open-weights>
[^2]: "Aion 1.0 Instruct has 2.3 billion parameters against Phi Silica's 3.8 billion, yet it handles a nearly tenfold larger context: 32,000 tokens, up from 3,500." <https://ciomonitor.com/articles/microsoft-swaps-phi-silica-for-aion-1-0-instruct-on-windows>
[^3]: "Microsoft is going beyond the NPU with Aion Instruct, supporting it on select AMD and Nvidia GPUs alongside the original Copilot+ PC hardware." <https://www.infoworld.com/article/4251596/microsofts-aion-1-0-instruct-a-better-on-device-language-model-for-windows.html>
[^4]: "Aion Instruct does not have the complex reasoning needed to understand all the nuances of safety, including attempts to induce unsafe behavior. Aion Instruct may be susceptible to adversarial attacks." <https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B>
[^5]: "The model was not trained to excel at world knowledge." <https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B>
[^6]: "Needs llama.cpp with Aion support. Upstream llama.cpp, LM Studio and Ollama do not load Aion yet: build llama.cpp with our port, `aion-port.patch` in this repo." <https://huggingface.co/AtomicChat/Aion-1.0-Instruct-2.3B-GGUF>
[^7]: "Upstream llama.cpp, LM Studio and Ollama do not load Aion yet." <https://huggingface.co/AtomicChat/Aion-1.0-Instruct-2.3B-GGUF>
[^8]: "This model is released under the MIT License." <https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B>
[^9]: "Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software" <https://huggingface.co/microsoft/Aion-1.0-Instruct-2.3B/raw/main/LICENSE>
