---
title: Universal charge-density model for predicting the electronic structure of high-pressure
  materials
type: arxiv
source: https://arxiv.org/abs/2612.28676
canonical_url: https://arxiv.org/abs/2612.28676
captured_by: auto-scanner
date: '2026-12-18'
captured_at: '2026-12-18T20:55:19+00:00'
last_requested: '2026-12-18T20:55:19+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Yizhou Chen
- Xiwen Li
- Xingao Gong
- Hongjun Xiang
published: '2026-12-17'
abstract: Predicting the electronic structure of materials under high pressure is
  essential for understanding pressure-induced phases and superconductivity. However,
  self-consistent density functional theory is costly when applied to large sets of
  candidate structures. Existing universal machine-learning electronic-structure models
  are trained mainly on ambient-pressure structures. We benchmark three representative
  models (Uni-HamGNN, DeepH-UMM, and EdenGNN) on compressed $\mathrm{H_3S}$ ($\sim
  200$ GPa) and find substantial band errors. Without retraining, the error of the
  released EdenGNN model increases rapidly with pressure and exceeds that of an atomic
  reference at 300 GPa and above. Here we train a universal charge-density model for
  high-pressure materials based on EdenGNN, using high-pressure structures primarily
  from the High-pressure Crystal Structure Database (HPCSD) and multielement compositions
  from the Materials Project. Using a single set of parameters, the model predicts
  the valence-density correction to an atomic reference for subsequent fixed-density
  band calculations. Evaluated on 9,343 held-out structures at pressures up to 1000
  GPa, the model reduces the mean charge-density error from 7.59% to 1.05% and the
  mean band error from 645.5 to 69.7 meV relative to the atomic reference. These results
  demonstrate that a single charge-density model can support accurate fixed-density
  electronic-structure calculations across diverse high-pressure chemical systems.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.28676'
  categories:
  - cond-mat.mtrl-sci
---

# Universal charge-density model for predicting the electronic structure of high-pressure materials

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.28676
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Yizhou Chen, Xiwen Li, Xingao Gong, Hongjun Xiang
- **Published:** 2026-12-17

## Summary
Predicting the electronic structure of materials under high pressure is essential for understanding pressure-induced phases and superconductivity. However, self-consistent density functional theory is costly when applied to large sets of candidate structures. Existing universal machine-learning electronic-structure models are trained mainly on ambient-pressure structures. We benchmark three representative models (Uni-HamGNN, DeepH-UMM, and EdenGNN) on compressed $\mathrm{H_3S}$ ($\sim 200$ GPa) and find substantial band errors. Without retraining, the error of the released EdenGNN model increases rapidly with pressure and exceeds that of an atomic reference at 300 GPa and above. Here we train a universal charge-density model for high-pressure materials based on EdenGNN, using high-pressure structures primarily from the High-pressure Crystal Structure Database (HPCSD) and multielement compositions from the Materials Project. Using a single set of parameters, the model predicts the valence-density correction to an atomic reference for subsequent fixed-density band calculations. Evaluated on 9,343 held-out structures at pressures up to 1000 GPa, the model reduces the mean charge-density error from 7.59% to 1.05% and the mean band error from 645.5 to 69.7 meV relative to the atomic reference. These results demonstrate that a single charge-density model can support accurate fixed-density electronic-structure calculations across diverse high-pressure chemical systems.

## Provider details
- **Arxiv Id:** 2612.28676
- **Categories:** ["cond-mat.mtrl-sci"]
