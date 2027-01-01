---
title: 'The Materials Scientist Agent: Reinforcement Learning for Crystal Discovery'
type: arxiv
source: https://arxiv.org/abs/2612.50434
canonical_url: https://arxiv.org/abs/2612.50434
captured_by: auto-scanner
date: '2027-01-01'
captured_at: '2027-01-01T22:31:06+00:00'
last_requested: '2027-01-01T22:31:06+00:00'
issue: scan:arxiv-mlips
status: to-read
authors:
- Alfonso Amayuelas
- Andy Xu
- Shuyi Jia
- Stephen D. Wilson
- William Yang Wang
published: '2026-12-31'
abstract: Discovering new inorganic crystals can be seen as a search problem, where
  the evaluation reveals if a candidate is stable, but not how to improve it. For
  this purpose, we develop an LLM-based agent and train a 4B model to do targeted
  materials search. We give the model computational tools, have it propose candidates
  in a Wyckoff representation, check their novelty, and evaluate their stability and
  properties over multiple turns. To stop the agent from resubmitting one good material,
  we score a group of attempts together and split credit between repeated structures.
  We evaluate on in-domain compositions from MP-20, out-of-domain from WBM, and band-gap
  targets, judging every structure with held-out MLIPs. Reinforcement learning nearly
  doubles the rate of stable, unique, and novel (S.U.N.) structures over supervised
  fine-tuning, on known and unknown compositions, and the resulting 4B agent outperforms
  GLM-5.3 Flash and nearly matches Gemini 3.1 Pro, the teacher model. For band-gap
  targets, it finds up to $7\times$ more S.U.N. wide-gap materials than a state-of-the-art
  language model for crystal generation. With Gemini 4 Argon as the teacher, the same
  model surpasses Gemini 3.1 Pro on composition-conditioned tasks. We also show how
  the agent can be used to search for lead-free perovskites for solar cells.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.50434'
  categories:
  - cs.LG
  - cs.AI
---

# The Materials Scientist Agent: Reinforcement Learning for Crystal Discovery

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.50434
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Alfonso Amayuelas, Andy Xu, Shuyi Jia, Stephen D. Wilson, William Yang Wang
- **Published:** 2026-12-31

## Summary
Discovering new inorganic crystals can be seen as a search problem, where the evaluation reveals if a candidate is stable, but not how to improve it. For this purpose, we develop an LLM-based agent and train a 4B model to do targeted materials search. We give the model computational tools, have it propose candidates in a Wyckoff representation, check their novelty, and evaluate their stability and properties over multiple turns. To stop the agent from resubmitting one good material, we score a group of attempts together and split credit between repeated structures. We evaluate on in-domain compositions from MP-20, out-of-domain from WBM, and band-gap targets, judging every structure with held-out MLIPs. Reinforcement learning nearly doubles the rate of stable, unique, and novel (S.U.N.) structures over supervised fine-tuning, on known and unknown compositions, and the resulting 4B agent outperforms GLM-5.3 Flash and nearly matches Gemini 3.1 Pro, the teacher model. For band-gap targets, it finds up to $7\times$ more S.U.N. wide-gap materials than a state-of-the-art language model for crystal generation. With Gemini 4 Argon as the teacher, the same model surpasses Gemini 3.1 Pro on composition-conditioned tasks. We also show how the agent can be used to search for lead-free perovskites for solar cells.

## Provider details
- **Arxiv Id:** 2612.50434
- **Categories:** ["cs.LG", "cs.AI"]
