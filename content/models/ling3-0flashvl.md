---
title: "Ling-3.0-flash-VL"
released: "2026-08-07"
year: 2026
checked: "2026-12-28 05:08"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-08-07 [^1] |
| **Sizes** | 124B |
| **Least VRAM needed** | ~84 GB VRAM at 4-bit (estimate) |

## What makes it special

- Ling-3.0-flash-VL is Ant Group's first native multimodal model in the Ling (Bailing) series, and unlike earlier text-only Ling-3.0-flash, it natively accepts image and video input through a ViT encoder, an MLP projector, and VideoRoPE. [^2]
- Its most special training feature is that native multimodal joint training actually boosts text intelligence rather than diluting it, with Ling-3.0-flash-VL scoring 4 points higher on the Artificial Analysis Intelligence Index than the pure-text Ling-3.0-flash. [^3]
- It is the first Ling model to add a visual feedback loop for agentic tasks, turning work from one-shot generation into a continuous "observe → act → verify → correct" closed loop. [^4]

## Compared with competitors

- On the hardest knowledge set it trails Nemotron 3.5 Super VL, and it is not even coded for on coding benchmarks. [^5]
- Against the budget Qwen vision models, Ling-3.0-flash-VL is by far the cheapest but scores fewer strict passes on browser screenshots. [^6]
- Its clearest vision strength is multilingual OCR, and its clearest weakness is handling overlays, consent banners, and occlusion. [^7]
- Adding vision also lifts its text-side intelligence over its text-only sibling, and it uses far fewer reasoning tokens. [^8]
- It loses the context-window race to Nemotron 3.5 Super VL and is also cheaper per output token. [^9]

## Best for

- The model is best at tasks that need a visual feedback loop — turning a screenshot into working web code, automating GUI/browser tasks across apps, and interpreting medical reports — all through an "observe → act → verify → correct" cycle. [^10]

## Weaknesses

- Ling-3.0-flash-VL still lags the best models in long-tail perception and reasoning, long-horizon agent execution, and long-horizon full-stack coding, and it is weaker than ideal at recovering from errors and staying stable across real-world runs. [^11]
- Its context window is only 131,072 tokens natively, which is half the 262,144-token window of the text-only Ling 3.0 Flash sibling, so long videos can hit the lower limit sooner than expected. [^12]
- It has a high local-deployment barrier, a licensing-reporting controversy, and it performs poorly on hard multi-step agent tests. [^13]

## VRAM and hardware

- Yes, the vision-language model Ling-3.0-flash-VL can run in both llama.cpp (via `llama-server`) and Ollama, and GGUF files are available from Hugging Face repositories like bartowski/Ling-3.0-flash-VL-GGUF and vultr/Ling-3.0-flash-VL-GGUF. [^14]

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
| 124B | ~84 GB | ~146 GB | ~274 GB | no |

## Sizes and design

- Ling-3.0-flash-VL has 124B total parameters and is a sparse mixture-of-experts (MoE) model that activates only 5.5B parameters per token. [^15]

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

- The official Hugging Face model card for Ling-3.0-flash-VL (inclusionAI/Ling-3.0-flash-VL) self-reports a headline score of 42 on the Artificial Analysis Intelligence Index v4.1.1, which it says improves by 4 points over Ling-3.0-flash's score of 38. [^16]

## License

*Nothing found that could be checked.*

## Sources

[^1]: "Launched the multimodal Ling-3.0-flash-VL model. Available for online experience via the chat interface, compatible with both OpenAI and Anthropic protocols for API calls. August 7, 2026" <https://developer.ant-ling.com/en/docs/getting-started/changelog>
[^2]: "VLチェックポイントが新たに加えるのは、テキストモデルには決して備わっていなかったもの——ネイティブな画像入力と動画入力です" <https://www.orcarouter.ai/ja/blog/ling-3-0-flash-vl-vs-ling-3-0-flash>
[^3]: "通过原生多模态联合训练，视觉信息的引入对模型的文本能力带来了正向提升。在 Artificial Analysis Intelligence Index v4.1.1 评估中，Ling-3.0-flash-VL 较纯文本版本（Ling-3.0-Flash）提升了 4 分" <https://developer.ant-ling.com/zh-CN/blogs/ling-3.0-flash-vl>
[^4]: "为此，Ling-3.0-flash-VL 引入了视觉反馈机制, 将任务从一次性生成，推进为"观察 → 行动 → 验证 → 修正"的持续闭环" <https://developer.ant-ling.com/zh-CN/blogs/ling-3.0-flash-vl>
[^5]: "HLE — Nemotron 3.5 Super VL 0.3072, Ling-3.0-flash-VL 0.2196. NVIDIA's biggest single win, and the one most likely to reflect the extra active parameters." <https://www.orcarouter.ai/blog/nemotron-3-5-super-vl-vs-ling-3-0-flash-vl>
[^6]: "Ling finishes four passes behind 32B Instruct and three behind 30B-A3B Instruct, while beating both Qwen thinking variants on strict-pass count and mean latency." <https://www.webbrain.one/blog/ling30-flash-vl-compared-with-budget-vision-models>
[^7]: "Multilingual OCR is Ling's clearest category advantage in this small corpus. It matches the perfect calendar, chart, table, and kanban results, but does not resolve the budget tier's common overlay and validation failures." <https://www.webbrain.one/blog/ling30-flash-vl-compared-with-budget-vision-models>
[^8]: "Ling-3.0-flash-VL achieves a score of 42 on the Artificial Analysis Intelligence Index v4.1.1, improving by 4 points over Ling-3.0-flash's score of 38." <https://huggingface.co/inclusionAI/Ling-3.0-flash-VL>
[^9]: "Ling 3.0 Flash VL costs 2.8x less per output token than Nemotron 3.5 Super VL ($0.18 vs $0.50 per million) ... Ling 3.0 Flash VL takes 131K tokens, Nemotron 3.5 Super VL 1.05M." <https://llmbenchmark.ai/compare/inclusionai-ling-3-0-flash-vl-vs-nvidia-nemotron-3-5-super-vl>
[^10]: "能否基于视觉反馈可靠完成专业任务交付？在医疗报告解读、前端开发、GUI 自动化中等场景中真正有挑战的不是理解一张图，而是基于视觉信息持续行动。" <https://developer.ant-ling.com/zh-CN/blogs/ling-3.0-flash-vl>
[^11]: "当前在长尾场景感知推理、长链路 Agent 执行 及 长程全栈编码等任务中，Ling-3.0-flash-VL 与最佳模型仍有差距；模型在真实环境中的异常恢复和结果稳定性，也有提升空间。" <https://developer.ant-ling.com/zh-CN/blogs/ling-3.0-flash-vl>
[^12]: "The base Ling 3.0 Flash serves 262,144 tokens. VL's configuration has a native 131,072-token window... Images and video frames consume context quickly, so a long video can hit the lower limit sooner than a text user would expect." <https://projectcozy.me/blog/ling-3-0-flash-vl-guide>
[^13]: "roughly 255GB in BF16 and 128GB in FP8, requiring 4x141GB-class or 8x80GB GPUs to load locally... some Chinese media mistakenly reported its license as Apache 2.0 when it is MIT... capability limits: long-tail perception and reasoning, long-horizon Agent execution and full-stack coding still trail the best models, and error recovery needs work." <https://tokenfly.club/en/products/ling30flashvl>
[^14]: "llama.cpp merged support for the vision-language variant in pull request #29151 on September 24, 2026, and it shipped in release b11159 the same day." <https://modelfit.io/blog/ling-3-0-flash-vl-mac-memory-requirements>
[^15]: "A sparse MoE architecture maintains a total model capacity of 124B parameters while activating only 5.5B parameters per token, balancing strong multimodal capabilities with inference efficiency." <https://huggingface.co/inclusionAI/Ling-3.0-flash-VL>
[^16]: "Ling-3.0-flash-VL achieves a score of 42 on the Artificial Analysis Intelligence Index v4.1.1, improving by 4 points over Ling-3.0-flash's score of 38. The results show that extending the model with visual capabilities further improves its overall intelligence performance." <https://huggingface.co/inclusionAI/Ling-3.0-flash-VL>
