---
title: Tabular foundation models for multi-objective Bayesian optimization in materials
  design
type: arxiv
source: https://arxiv.org/abs/2612.27987
canonical_url: https://arxiv.org/abs/2612.27987
captured_by: auto-scanner
date: '2026-12-18'
captured_at: '2026-12-18T10:55:02+00:00'
last_requested: '2026-12-18T10:55:02+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Sk Md Ahnaf Akif Alvi
- Raymundo Arróyave
published: '2026-12-17'
abstract: In this work, we use two tabular foundation models, TabPFN-3.5 and EpICL,
  as surrogates for multi-objective Bayesian optimization in materials design. By
  combining these models with the embeddings of three universal interatomic potentials,
  we exploit pre-training both in representing the materials and in predicting their
  properties. With EpICL, we estimated the epistemic and aleatoric contributions to
  the predictive uncertainty separately and used the former to identify materials
  whose evaluation might extend the Pareto front. We considered 12 problems for which
  the Pareto fronts were known a priori. After 50 iterations with three materials
  selected at a time, each of the six combinations yielded a lower mean hypervolume
  regret than an isotropic Gaussian process on compositional features in at least
  9 of the 12 problems with 10 principal components and in at least 10 with 50. Although
  the hypervolume regret tended to decrease with increasing accuracy of the ranking
  of the materials, the latter was of limited use in identifying the most effective
  combination of surrogate model and materials representation for a given problem.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.27987'
  categories:
  - cond-mat.mtrl-sci
---

# Tabular foundation models for multi-objective Bayesian optimization in materials design

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.27987
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Sk Md Ahnaf Akif Alvi, Raymundo Arróyave
- **Published:** 2026-12-17

## Summary
In this work, we use two tabular foundation models, TabPFN-3.5 and EpICL, as surrogates for multi-objective Bayesian optimization in materials design. By combining these models with the embeddings of three universal interatomic potentials, we exploit pre-training both in representing the materials and in predicting their properties. With EpICL, we estimated the epistemic and aleatoric contributions to the predictive uncertainty separately and used the former to identify materials whose evaluation might extend the Pareto front. We considered 12 problems for which the Pareto fronts were known a priori. After 50 iterations with three materials selected at a time, each of the six combinations yielded a lower mean hypervolume regret than an isotropic Gaussian process on compositional features in at least 9 of the 12 problems with 10 principal components and in at least 10 with 50. Although the hypervolume regret tended to decrease with increasing accuracy of the ranking of the materials, the latter was of limited use in identifying the most effective combination of surrogate model and materials representation for a given problem.

## Provider details
- **Arxiv Id:** 2612.27987
- **Categories:** ["cond-mat.mtrl-sci"]
