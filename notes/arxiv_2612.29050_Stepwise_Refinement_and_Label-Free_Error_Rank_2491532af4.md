---
title: Stepwise Refinement and Label-Free Error Ranking for Kohn-Sham Hamiltonians
type: arxiv
source: https://arxiv.org/abs/2612.29050
canonical_url: https://arxiv.org/abs/2612.29050
captured_by: auto-scanner
date: '2026-12-18'
captured_at: '2026-12-18T20:55:19+00:00'
last_requested: '2026-12-18T20:55:19+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Mingran Kong
- Bartomeu Monserrat
published: '2026-12-17'
abstract: Machine-learned Kohn-Sham Hamiltonians can bypass costly self-consistent
  density functional theory (DFT) calculations, but their practical use requires identifying
  predictions with large errors that should be recomputed with DFT. In this work,
  we introduce HIVE (Hamiltonian Iterative Velocity Estimator), an equivariant Hamiltonian
  prediction model that also provides an error ranking that needs no field evaluations
  beyond the prediction rollout. During training, the model sees one randomly sampled
  point on a deterministic path from zero to the target Hamiltonian. At inference,
  we repeatedly apply the same field to its evolving Hamiltonian prediction, a process
  we call the rollout. With this strategy, averaging the stepwise estimates gives
  the final Hamiltonian, while their dispersion provides a label-free score for ranking
  likely failures. We test HIVE across four periodic benchmarks with PBE and HSE06
  labels, and the results improve the best reported Hamiltonian mean absolute error
  on three and match it on the fourth. More steps improve accuracy without retraining,
  mainly because the finer rollout produces better estimates rather than because averaging
  cancels noise. On newly DFT-labelled structural shifts, the dispersion ranks per-structure
  error with Spearman correlations of 0.98-0.99 across all three PBE systems. Overall,
  HIVE provides both an accurate Hamiltonian prediction and a practical uncertainty
  signal without training a separate model.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.29050'
  categories:
  - cond-mat.mtrl-sci
  - cs.LG
  - physics.comp-ph
---

# Stepwise Refinement and Label-Free Error Ranking for Kohn-Sham Hamiltonians

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.29050
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Mingran Kong, Bartomeu Monserrat
- **Published:** 2026-12-17

## Summary
Machine-learned Kohn-Sham Hamiltonians can bypass costly self-consistent density functional theory (DFT) calculations, but their practical use requires identifying predictions with large errors that should be recomputed with DFT. In this work, we introduce HIVE (Hamiltonian Iterative Velocity Estimator), an equivariant Hamiltonian prediction model that also provides an error ranking that needs no field evaluations beyond the prediction rollout. During training, the model sees one randomly sampled point on a deterministic path from zero to the target Hamiltonian. At inference, we repeatedly apply the same field to its evolving Hamiltonian prediction, a process we call the rollout. With this strategy, averaging the stepwise estimates gives the final Hamiltonian, while their dispersion provides a label-free score for ranking likely failures. We test HIVE across four periodic benchmarks with PBE and HSE06 labels, and the results improve the best reported Hamiltonian mean absolute error on three and match it on the fourth. More steps improve accuracy without retraining, mainly because the finer rollout produces better estimates rather than because averaging cancels noise. On newly DFT-labelled structural shifts, the dispersion ranks per-structure error with Spearman correlations of 0.98-0.99 across all three PBE systems. Overall, HIVE provides both an accurate Hamiltonian prediction and a practical uncertainty signal without training a separate model.

## Provider details
- **Arxiv Id:** 2612.29050
- **Categories:** ["cond-mat.mtrl-sci", "cs.LG", "physics.comp-ph"]
