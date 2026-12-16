# Attention Mechanisms, MoE & Sparse Compute

## Attention lineage
- Multi-Query Attention (Fast Transformer Decoding) — https://arxiv.org/abs/1911.02150 ⚠︎
- RoPE (RoFormer) — https://arxiv.org/abs/2104.09864 ⚠︎
- GQA: Training Generalized Multi-Query Transformers (Google) — https://arxiv.org/abs/2305.13245 ⚠︎
- MLA: Multi-head Latent Attention (DeepSeek-V2) — https://arxiv.org/abs/2405.04434
- Native Sparse Attention (DeepSeek) — https://arxiv.org/abs/2502.11089
- DSA: DeepSeek Sparse Attention (V3.2) — https://arxiv.org/abs/2512.02556
- CSA + HCA hybrid attention (DeepSeek-V4) — https://arxiv.org/abs/2606.19348
- MoBA: Mixture of Block Attention (Moonshot) — https://arxiv.org/abs/2502.13189
- Kimi Delta Attention / Kimi Linear (Moonshot) — https://arxiv.org/abs/2510.26692
- Gated DeltaNet (basis of Qwen3-Next's hybrid) — https://arxiv.org/abs/2412.06464 ⚠︎
- Parallelizing Linear Transformers with the Delta Rule over Sequence Length — https://arxiv.org/abs/2406.06484 ⚠︎
- Gated Attention (Qwen3-Next's softmax variant) — covered in https://huggingface.co/Qwen/Qwen3-Next-80B-A3B-Instruct + https://sebastianraschka.com/llm-architecture-gallery/gated-attention/

## Linear/recurrent-architecture background
- Mamba — https://arxiv.org/abs/2312.00752 ⚠︎ · RWKV — https://arxiv.org/abs/2305.13048 ⚠︎ · RetNet — https://arxiv.org/abs/2307.08621 ⚠︎
- Griffin/Hawk (DeepMind) — https://arxiv.org/abs/2402.19427

## FlashAttention (inference-kernel side of attention)
- FlashAttention — https://arxiv.org/abs/2205.14135 ⚠︎ · FlashAttention-2 — https://arxiv.org/abs/2307.08691 ⚠︎ · FlashAttention-3 — https://arxiv.org/abs/2407.08608 ⚠︎

## MoE / sparse compute
- GShard — https://arxiv.org/abs/2006.16668 ⚠︎ · Switch Transformer — https://arxiv.org/abs/2101.03961 ⚠︎ · ST-MoE — https://arxiv.org/abs/2202.08906 ⚠︎
- Mixtral of Experts (Mistral) — https://arxiv.org/abs/2401.04088
- DeepSeekMoE (fine-grained + shared experts) — https://arxiv.org/abs/2401.06066
- PEER: MoE with a Million Experts (DeepMind) — https://arxiv.org/abs/2404.02859 ⚠︎
- Mixture-of-Depths (DeepMind; sparse compute over depth) — https://arxiv.org/abs/2404.02258
- Mixture-of-Recursions (adaptive depth) — https://arxiv.org/abs/2507.10524
- Kimi K2/K3 MoE scaling (MuonClip, Stable LatentMoE) — https://arxiv.org/abs/2507.20534 · https://arxiv.org/abs/2607.24653
- Upcycling dense → MoE — https://arxiv.org/abs/2410.07524 · Drop-Upcycling — https://arxiv.org/abs/2502.19261 · SIMoE — https://arxiv.org/abs/2506.12597

## Surveys
- A Survey on Mixture of Experts in LLMs (TKDE'25, living repo) — https://github.com/withinmiaov/A-Survey-on-Mixture-of-Experts-in-LLMs
- The Rise of Sparse MoE: Foundations → Decentralized → Vertical Domains — https://arxiv.org/abs/2602.08019
