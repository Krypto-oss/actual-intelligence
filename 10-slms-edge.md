# SLMs & Edge Models

## The E2B/E4B line (Gemma 3n)
- Gemma 3n docs (architecture spec: MatFormer nesting + Per-Layer Embedding caching) — https://ai.google.dev/gemma/docs/gemma-3n
- Developer guide (E2B≈2GB, E4B≈3GB footprint) — https://developers.googleblog.com/en/introducing-gemma-3n-developer-guide/
- Model cards (E4B nests an E2B sub-model; Mix-n-Match elastic sizes) — https://huggingface.co/google/gemma-3n-E2B · https://huggingface.co/google/gemma-3n-E4B
- MatFormer paper (the enabling research) — https://arxiv.org/abs/2310.07707
- Reverse-engineering walkthrough of Gemma 3n internals — https://github.com/antimatter15/reverse-engineering-gemma-3n

## Other lab edge models
- Les Ministraux (Mistral 3B/8B edge) — https://mistral.ai/news/ministraux/ · Ministral 3 paper — https://arxiv.org/abs/2601.08584
- Qwen3 dense 0.6B/1.7B/4B (in Qwen3 report) — https://arxiv.org/abs/2505.09388
- Qwen3-Next 80B-A3B (edge-ish via 3B activation, hybrid attention) — https://huggingface.co/Qwen/Qwen3-Next-80B-A3B-Instruct
- DeepSeek-R1-Distill (small reasoners from R1) — https://arxiv.org/abs/2501.12948
- GLM-4-Air / GLM-4.7-Flash (open smaller GLM line) — https://huggingface.co/zai-org
- RecurrentGemma (Griffin-based open edge model) — https://arxiv.org/abs/2404.07839

## Surveys / adjacent
- Small Language Models Can Still Pack a Punch: A Living Survey (302 works, updated 2026) — https://arxiv.org/abs/2501.05465 · https://github.com/w601sxs/slm-living-survey
- Efficient Inference for Edge LLMs: A Survey (Tsinghua Sci. & Tech.) — https://www.sciopen.com/article/10.26599/TST.2025.9010166
- MobileLLM (Meta) — https://arxiv.org/abs/2402.14905 ⚠︎
- MobileDiffusion (DeepMind, on-device diffusion) — https://arxiv.org/abs/2311.18817 ⚠︎
- SmolLM (HuggingFace) — https://arxiv.org/abs/2502.02737 ⚠︎
