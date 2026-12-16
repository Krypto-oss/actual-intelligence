# Moonshot AI (Kimi)

## Flagship tech reports
- Kimi k1.5: Scaling Reinforcement Learning with LLMs — https://arxiv.org/abs/2501.12599
- Kimi K2: Open Agentic Intelligence (1T MoE, MuonClip) — https://arxiv.org/abs/2507.20534 · tech report PDF: https://github.com/MoonshotAI/Kimi-K2/blob/main/tech_report.pdf
- Kimi K3: Open Frontier Intelligence (2.8T MoE, Kimi Delta Attention + Attention Residuals, Stable LatentMoE, 1M context) — https://arxiv.org/abs/2607.24653

## Attention / efficiency papers
- MoBA: Mixture of Block Attention for Long-Context LLMs — https://arxiv.org/abs/2502.13189 · https://github.com/MoonshotAI/MoBA
- Kimi Linear: An Expressive, Efficient Attention Architecture (KDA, 3:1 KDA:MLA hybrid) — https://arxiv.org/abs/2510.26692 · https://github.com/MoonshotAI/Kimi-Linear

## Training
- Moonlight / Muon is Scalable for LLM Training — https://arxiv.org/abs/2502.16982 · https://github.com/MoonshotAI/Moonlight

## Multimodal / agents (blog-only releases worth tracking)
- Kimi-VL (small open VLM) — https://arxiv.org/abs/2504.07491
- Kimi-Audio — https://arxiv.org/abs/2504.18425 ⚠︎
- Kimi-Researcher, Kimi K2 Thinking — blog posts on https://www.kimi.ai/blog/ (the "useful" posts there are the K2/K2-Thinking/K3 release notes + Kimi Linear/MoBA announcements; the rest is product)

## Reading notes
- K2 report (MuonClip: Muon + token-crossing entropy control) is the best public account of
  stable MoE pretraining at 1T scale; K3 updates it with linear attention + depth residuals.
