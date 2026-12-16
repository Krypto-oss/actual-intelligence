# Qwen (Alibaba)

## Flagship tech reports
- Qwen Technical Report (v1) — https://arxiv.org/abs/2309.16609
- Qwen2 Technical Report — https://arxiv.org/abs/2407.10671
- Qwen2.5 Technical Report — https://arxiv.org/abs/2412.15115
- Qwen3 Technical Report (dense 0.6B–32B + MoE 30B-A3B / 235B-A22B) — https://arxiv.org/abs/2505.09388

## Architecture / efficiency releases
- Qwen3-Next-80B-A3B (hybrid Gated DeltaNet 3:1 + gated full attention; ultra-sparse MoE; no paper yet — model card is the spec) — https://huggingface.co/Qwen/Qwen3-Next-80B-A3B-Instruct
- Qwen3-Next announcement blog — https://qwen.ai/blog?id=4074cca80393150c248e508aa62983f9cb7d27cd
- Qwen3-Omni Technical Report (multimodal, low-latency Thinker-Talker) — https://arxiv.org/abs/2509.17765
- Qwen3-VL Technical Report — https://arxiv.org/abs/2511.21631
- Qwen3-Embedding (embedding/reranker series) — https://arxiv.org/abs/2506.05176
- QwQ-32B (reasoning, blog) — https://qwenlm.github.io/blog/qwq-32b/

## Code / math / audio (efficiency-relevant training recipes)
- Qwen2.5-Coder Technical Report — https://arxiv.org/abs/2409.12186
- Qwen2.5-Math — https://arxiv.org/abs/2409.12122
- Qwen2-Audio — https://arxiv.org/abs/2407.09328
- Qwen2.5-Omni — https://arxiv.org/abs/2503.20215

## Reading notes
- Qwen3's 0.6B/1.7B/4B dense models + 30B-A3B MoE are the reference SLM/edge points on the
  open side; Qwen3-Next is the reference hybrid-linear-attention production model.
- Gated Attention explainer (covers Qwen3-Next's attention): https://sebastianraschka.com/llm-architecture-gallery/gated-attention/
