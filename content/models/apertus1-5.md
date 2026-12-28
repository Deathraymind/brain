---
title: "Apertus 1.5"
released: "2026-07-24"
year: 2026
checked: "2026-12-28 07:57"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-07-24 [^1] |
| **Sizes** | 8B, 70B |
| **Least VRAM needed** | ~6 GB VRAM at 4-bit (estimate) |

## What makes it special

*Nothing found that could be checked.*

## Compared with competitors

- Apertus 1.5 wins decisively on instruction following, beating every model it is compared against, including the open-weight Llama, Qwen, and Gemma models. [^2]
- Apertus 1.5 loses on mathematics and code to the open-weight OLMo 3 model, which leads on those axes while Apertus stays strongest on instruction following. [^3]
- Apertus 1.5's 70B model loses to the strongest open-weight contemporaries on most benchmarks, even though it beats its predecessor and outperforms EuroLLM-22B on nearly all axes. [^4]
- Apertus 1.5 wins its new multimodal front (image and audio understanding) among fully open multimodal models, especially on documents and chart understanding, but loses to specialized vision and audio models on perception and transcription of high-resource languages. [^5]
- Apertus 1.5 wins on multilingual and cultural benchmarks relative to its peers, standing strongest against them on multilingual evaluations. [^6]

## Best for

- Apertus 1.5 is the AI model jointly developed by researchers at ETH Zurich, EPFL, and the Swiss National Supercomputing Centre (CSCS) within the Swiss AI Initiative, led by professors Martin Jaggi and Antoine Bosselut (EPFL) and Dr Imanol Schlag (ETH Zurich). [^7]
- In practical use, Apertus 1.5 is best suited to translation into the national languages and to keeping to fixed formats/requirements. [^8]

## Weaknesses

- Apertus 1.5 still hallucinates on short factual questions at the rate of its predecessors, attempting an answer on more than eight of ten and hallucinating on roughly six to seven on the PreciseWiki test. [^9]
- Its alignment stages make Apertus 1.5 overly cautious, so prompts that merely resemble harmful ones are often declined even when a share of them is legitimately refusable. [^10]
- Apertus 1.5 can only understand, not generate, images and audio, its 70B variant trails the 8B on multimodal benchmarks, and its audio training data skews toward parliamentary and political speech. [^11]
- Preference alignment degrades Apertus 1.5's referring-expression grounding by about 17 points across the RefCOCO family, making its predicted boxes drift systematically looser. [^12]

## VRAM and hardware

Rough estimate worked out from the size, not from a source. Long contexts need more.

| Size | 4-bit (Q4_K_M) | 8-bit (Q8) | 16-bit | Fits in 12 GB at 4-bit? |
|---|---|---|---|---|
| 8B | ~6 GB | ~10 GB | ~19 GB | yes |
| 70B | ~48 GB | ~83 GB | ~155 GB | no |

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

*Nothing found that could be checked.*

## Benchmarks

*Nothing found that could be checked.*

## License

*Nothing found that could be checked.*

## Related

- [[qwen3-5|Qwen 3.5]]

## Sources

[^1]: "Our latest release, Apertus 1.5, extends the 8B and 70B Apertus 1.0 models with image understanding, an optional thinking mode, a four times longer context window, improved instruction-following, and better tool use. The updated 8B and 70B model weights were released to Hugging Face on July 24, 2026 under an Apache 2.0 license." <http://apertus-ai.org/articles/2026-07-apertus-1-5>
[^2]: "across all compared models of the class, including open-weight ones, it is the strongest on instruction following (IFEval, Multi-IF, and IFBench) and AGIEval." <https://arxiv.org/html/2610.15542>
[^3]: "Among the fully open models of its class, the 8B leads on knowledge, instruction following, and cultural benchmarks, while OLMo 3 leads on mathematics and code." <https://arxiv.org/html/2610.15542>
[^4]: "Apertus 1.5 70B improves over its predecessor on every benchmark and outperforms EuroLLM-22B on nearly all benchmarks, but trails the strongest open-weight contemporaries on most axes." <https://arxiv.org/html/2610.15542>
[^5]: "On image and audio understanding, a first for the family, the models are competitive with fully open multimodal models, strongest on document understanding and long-form and lower-resource speech recognition, while specialized vision and audio models remain ahead on perception and transcription of English and other high-resource languages." <https://arxiv.org/html/2610.15542>
[^6]: "both models stand strongest relative to their peers on multilingual evaluations." <https://arxiv.org/html/2610.15542>
[^7]: "Apertus 1.5 is a family of 8B and 70B fully open, multilingual, and multimodal models from the Swiss AI Initiative" <https://huggingface.co/swiss-ai/Apertus-v1.5-8B-base>
[^8]: "the open Swiss language model Apertus 1.5 is suitable for translations into the national languages and for keeping to fixed formats. It is not suitable for program code, and not yet for workflows in which the model works through several steps on its own." <https://souverana.ch/en/insights/apertus-unternehmen/>
[^9]: "The models hallucinate on short-form factual questions at the rate of their predecessors: on PreciseWiki they attempt an answer on more than eight of 10 questions and hallucinate on roughly six to seven of them, slightly more than Apertus 1.0 at 70B scale." <https://arxiv.org/html/2610.15542>
[^10]: "Over-Refusal. The alignment stages make the models cautious, and prompts that merely resemble harmful ones are often declined... Reducing the caution without weakening the safety behavior remains open." <https://arxiv.org/html/2610.15542>
[^11]: "Multimodal Scope. The models understand images and audio but do not generate them. The 70B trails the 8B on several multimodal benchmarks because its run stops before consuming the full multimodal mixture and its inherited learning rate leaves it less room to adapt... The audio training data skews toward parliamentary and political speech." <https://arxiv.org/html/2610.15542>
[^12]: "Grounding. Preference alignment improves most multimodal capability groups... but systematically degrades referring-expression grounding, by about 17 points across the RefCOCO family... the predicted boxes drift systematically looser, a regression in extent calibration." <https://arxiv.org/html/2610.15542>
