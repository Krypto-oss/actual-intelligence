# DeepSeek

## Flagship / open LLM tech reports
- DeepSeek LLM: Scaling Open-Source Language Models — https://arxiv.org/abs/2401.02954
- DeepSeek-V2 (MLA + MoE, the big efficiency pivot) — https://arxiv.org/abs/2405.04434
- DeepSeek-V3 Technical Report (FP8 training, MLA, aux-loss-free MoE) — https://arxiv.org/abs/2412.19437
- DeepSeek-R1 (pure-RL reasoning; also Nature paper) — https://arxiv.org/abs/2501.12948 · https://www.nature.com/articles/s41586-025-09422-z
- DeepSeek-V3.2 (DeepSeek Sparse Attention; 50%+ API cost cut) — https://arxiv.org/abs/2512.02556
- DeepSeek-V4: Million-Token Context Intelligence (CSA + HCA hybrid attention) — https://arxiv.org/abs/2606.19348
- DeepSeek-V4.1-Flash: KV-cache compression limits — https://arxiv.org/abs/2609.19969
- Great second-party walkthrough of the V2→V3.2 architecture lineage: https://magazine.sebastianraschka.com/p/technical-deepseek

## MoE / sparse compute
- DeepSeekMoE: Towards Ultimate Expert Specialization — https://arxiv.org/abs/2401.06066
- Native Sparse Attention: Hardware-Aligned and Natively Trainable — https://arxiv.org/abs/2502.11089

## Models / domain papers
- DeepSeek-Coder — https://arxiv.org/abs/2401.14196
- DeepSeekMath (GRPO origin) — https://arxiv.org/abs/2402.03300
- DeepSeek-Coder-V2 — https://arxiv.org/abs/2406.11931
- DeepSeek-Prover-V2 — https://arxiv.org/abs/2504.21801
- DeepSeek-VL2 (MoE vision-language) — https://arxiv.org/abs/2412.10302
- DeepSeek-OCR: Contexts Optical Compression (compress long contexts via 2D optical mapping) — https://arxiv.org/abs/2510.18234 · https://github.com/deepseek-ai/DeepSeek-OCR

## Reading notes
- MLA (V2) → NSA (standalone) → DSA (V3.2) → CSA+HCA (V4) is *the* single best-documented
  public evolution of sparse/efficient attention. Start with V2, then V3.2, then V4.
- R1 + R1-Distill is also the canonical small-model reasoning-distillation case study.
