CLAIM: Ornith-1.5 is a coding and agentic model family from DeepReinforce; 9B is the smallest of three sizes (397B MoE, 35B MoE, 9B Dense).
QUOTE: "Ornith-1.5 spans three model scales: 397B MoE, 35B MoE, and 9B Dense."
URL: https://ornith.ai/ornith_1_5.html

CLAIM: Ornith-1.5 was released 19 August 2026 under MIT; 9B is a dense model, not MoE.
QUOTE: "Ornith released Ornith-1.5 on 19 August 2026 in 397B, 35B and 9B sizes under MIT... a 9B dense model shipping with a quantized Mobile build for iPhone and Android."
URL: https://datanorth.ai/news/ornith-releases-ornith-1-5

CLAIM: The 9B uses hybrid attention (Qwen 3.5 style): 24 of 32 layers linear attention, 8 full-attention layers with 4 KV heads; it is a reasoning model with a thinking block.
QUOTE: "The 9B is multimodal... It also uses the hybrid attention design of Qwen 3.5... 24 of the 32 layers use linear attention... Only the other 8 layers keep a regular KV cache."
URL: https://atomic.chat/blog/guides/how-to-run-ornith-1-5-locally

CLAIM: Ornith-1.5 extends a self-improvement loop: the model proposes tasks, builds scaffolds, and produces solution rollouts optimized jointly with GRPO.
QUOTE: "Ornith-1.5 continuously generates new training tasks, discovers effective strategies for solving them, and improves the policy through reinforcement learning."
URL: https://ornith.ai/ornith_1_5.html

CLAIM: Ornith-1.5-9B is a 9B dense model designed for efficient single-GPU deployment and edge/mobile.
QUOTE: "This model card documents Ornith-1.5-9B, the most lightweight member of the Ornith-1.5 family — a 9B dense model designed for efficient single-GPU deployment, and edge-deployable on mobile devices via its quantized Ornith-1.5-9B-Mobile variant."
URL: https://huggingface.co/ornith-ai/Ornith-1.5-9B

CLAIM: Official/press claim of "small model, big performance" — SOTA among comparable-size open models, comparable to Claude Opus 4.8 on several benchmarks.
QUOTE: "According to the project, Ornith-1.5 reaches state-of-the-art performance among open models of comparable size and delivers results comparable to Claude Opus 4.8 on several reasoning, coding, and agentic benchmarks."
URL: https://medium.com/coding-nexus/ornith-1-5-a-9b-open-source-model-built-to-improve-itself-ab3055ef6e88

CLAIM: 9B reports scores that rival or beat Qwen 3.5's similarly sized model and close in on Qwen's 35B MoE on several agentic and reasoning tests.
QUOTE: "the 9B model reports benchmark scores that rival or beat Qwen 3.5's similarly sized model and even close in on Qwen's 35B mixture-of-experts model on several agentic and reasoning tests."
URL: https://www.mindstudio.ai/blog/ornith-1-5-9b-local-test

CLAIM: Third-party agentic benchmark 66.0/100; ~71.6 tok/s; BenchAlign rank #191/227 at 35.9/100 (Estimated).
QUOTE: "In our benchmarks, ornith-1.5-9b scores 66.0/100 for agentic workflows. It runs at about 71.6 tok/s... Benchlm.ai: ranks #191 out of 227 models on the public BenchAlign leaderboard, with a score of 35.9/100. Its evidence status is Estimated."
URL: https://llm-bench.io/models/ornith-1-5-9b

CLAIM: A serious caveat — one tester reported Ornith 1.5 9B FAILED an AWS CLI EC2-provisioning agentic task and a basic code-generation task on a single A100 via vLLM.
QUOTE: "mindstudio.ai reports Ornith 1.5 9B FAILED an AWS CLI EC2-provisioning agentic task and a basic code-generation task on a single A100 via vLLM, exposing a wide gap between its published numbers and practical usability."
URL: https://www.mindstudio.ai/blog/ornith-1-5-9b-local-test
