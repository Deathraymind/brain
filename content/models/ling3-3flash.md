---
title: "Ling-3.3-flash"
released: "2026-12-25"
year: 2026
checked: "2026-12-28 05:36"
tags: [ai-model, auto]
generator: wikiloop
---

## At a glance

| | |
|---|---|
| **Year** | 2026 |
| **Released** | 2026-12-25 [^1] |
| **Sizes** | not found |
| **Least VRAM needed** | unknown |

## What makes it special

- Ling-3.3-flash is Ant Group's / InclusionAI's native multimodal Mixture-of-Experts model that, at the same 560B total / 25B active-parameter scale as its predecessor [[ling3-2flash|Ling-3.2-flash]], adds Compressed Sparse Attention (CSA) layers with a new indexer to replace the earlier Gated MLA layers and ships an [^2]

## Compared with competitors

- Ling-3.3-flash beats most rivals on automating real-world tasks and on answering wrongly less often, but it trails them sharply on coding and on how much it actually knows. [^3]
- It wins on task automation, edging past several closed models on the AutomationBench-AA agentic test. [^4]
- It also wins on hallucination control, lowering its hallucination rate far more than its predecessor. [^5]
- It loses badly on long software-engineering and hard-science benchmarks, scoring the lowest of its peers on coding. [^6]
- It loses on knowledge breadth and hard science, ranking last among the closed models it is compared with. [^7]

## Best for

*Nothing found that could be checked.*

## Weaknesses

- Ling-3.3-flash struggles with long coding jobs, solving just 36.7% of SWE-Marathon tasks against 72.5% for Claude Opus 5.5. [^8]
- Ling-3.3-flash lacks independent verification, since its scores come mostly from Ant, the model is days old, and no independent hands-on test was found. [^9]
- Ling-3.3-flash's benchmark comparisons are unreliable because Ant modified 32 of 87 SkillsBench tasks and 28 of 108 Toolathlon tasks, so those results cannot be compared with others'. [^10]
- Ling-3.3-flash has no published technical report and the model card lists no known limitations, leaving gaps in the architecture, training data and calibration. [^11]

## VRAM and hardware

*Nothing found that could be checked.*

## Sizes and design

*Nothing found that could be checked.*

## Context and inputs

- Ling-3.3-flash has a context length of 1M tokens (1,048,576) and accepts images but does not accept audio. [^12]

## Benchmarks

- The Artificial Analysis public page lists additional Ling-3.3-flash sub-scores: AA-Briefcase v1.1 at 1,633 Elo, FrontierCode-AA 2.0 at 23.9% (lowest of nine), and Terminal-Bench-Science 0.1 at 39.0%. [^13]

## License

*Nothing found that could be checked.*

## Related

- [[ling3-2flash|Ling-3.2-flash]]

## Sources

[^1]: "Ling-3.3-flash went public on 25 December 2026. The repository was created a day earlier." <https://oneaiapikey.com/resources/blog/ling-3-3-flash-release-date>
[^2]: "We introduce **Ling-3.3-flash** , a native multimodal mixture-of-experts model with **560B** total parameters and **25B** active per token. It supports text, image, and video inputs in a **1M-token** context window. At the same parameter scale as **Ling-3.2-flash** , **Ling-3.3-flash** scores **41** on the **Artificial Analysis Intelligence Index v5.1.1** , up **11 points** from 30." <https://huggingface.co/inclusionAI/Ling-3.3-flash>
[^3]: "Against competitors it wins on automation and hallucination rate and loses on coding and breadth of knowledge." <https://quidproquo.cc/posts/daily/2026-12-27-model-inclusionai-ling-3-3-flash-en/>
[^4]: "On AutomationBench-AA it beats DeepSeek-V4.1-Flash-1214 (75.8), Qwen4-Max, GPT 6.2 Sol and Claude Opus 5.5, and trails only Gemini 4 Neon." <https://quidproquo.cc/posts/daily/2026-12-27-model-inclusionai-ling-3-3-flash-en/>
[^5]: "On AA-Omniscience, it reduces the hallucination rate by 40%, from 34.7% to 20.8%, while improving accuracy from 31.8% to 34.0%." <https://huggingface.co/inclusionAI/Ling-3.3-flash>
[^6]: "Its 23.9 on FrontierCode-AA 2.0 is the lowest of the nine models in the official table (Claude Opus 5.5 scores 46.9)." <https://quidproquo.cc/posts/daily/2026-12-27-model-inclusionai-ling-3-3-flash-en/>
[^7]: "Factual accuracy of 34.0% is also below most rivals (Gemini 4 Neon: 60.5%); its strength is answering wrongly less often, not knowing more." <https://quidproquo.cc/posts/daily/2026-12-27-model-inclusionai-ling-3-3-flash-en/>
[^8]: "Long coding jobs. On SWE-Marathon it solves 36.7%, against 72.5% for Claude Opus 5.5 and 46.7% for the newest DeepSeek V4.1 Flash." <https://cellcog.ai/blog/ling-3-3-flash/>
[^9]: "these scores come mostly from Ant, the model is days old, and we found no independent hands-on test." <https://www.reviewramble.com/models/ling-3-3-flash>
[^10]: "Ant also changed 32 of the 87 SkillsBench tasks and 28 of the 108 Toolathlon tasks, saying it was fixing errors, so those two results can't be compared with other people's." <https://www.reviewramble.com/models/ling-3-3-flash>
[^11]: "inclusionAI hasn't published a full technical report (DEV), and per FOSS Post and Sulat the card lists no known limitations." <https://techmeasured.com/ai/ling-3-3-flash-560b-open-weights-25b-active-mit-1m-context-what-it-needs-limits>
[^12]: "Context length: 1,048,576 tokens (1M)." <https://recipes.vllm.ai/inclusionAI/Ling-3.3-flash>
[^13]: "Intelligence Index v5.1.1 is 41, with sub-scores AA-Briefcase v1.1 1,633, AutomationBench-AA v1.5 78.7%, Terminal-Bench 4.1 61.1%, FrontierCode-AA 2.0 23.9%, HLE-Diamond 37.1%, Terminal-Bench-Science 0.1 39.0%, GDP.pdf v1.1 38.0%, FrontierPhysics 1.4%, AA-Omniscience accuracy 34.03% / non-hallucination 79.23%, and about 195k output tokens per task." <https://modelbrief.app/ling-3-3-flash/articles/benchmarks>
