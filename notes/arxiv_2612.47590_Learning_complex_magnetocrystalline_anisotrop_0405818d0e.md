---
title: Learning complex magnetocrystalline anisotropy energy landscapes with physics-informed
  uncertainty-aware machine learning
type: arxiv
source: https://arxiv.org/abs/2612.47590
canonical_url: https://arxiv.org/abs/2612.47590
captured_by: auto-scanner
date: '2027-01-01'
captured_at: '2027-01-01T22:31:06+00:00'
last_requested: '2027-01-01T22:31:06+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Rishabh S. Udeshi
- Supantha Dey
- Paul C. Canfield
- Yaroslav Mudryk
- Ratul Chowdhury
- Prashant Singh
published: '2026-12-30'
abstract: Permanent-magnet (PM) design requires exploring vast chemical and structural
  landscapes in which magnetocrystalline anisotropy energy (MAE), the key intrinsic
  property driving magnetic hardness, remains unknown for most candidate systems.
  Here, we introduce a physics-informed, uncertainty-aware machine-learning framework
  based on a curated master dataset of 1,779 structurally diverse canonical magnetic
  compounds enriched with Curie temperature ($T_C$) and saturation magnetization data.
  Following a cross-fitted residual audit, the optimized Extra-Trees/random-forest
  ensemble trained on the refined 1,423-compound cohort achieves [insert test metric
  and value] on a held-out interpolation test and [insert cross-validation metric
  and value] under element-set-grouped cross-validation, demonstrating measurable
  transfer to unseen chemical systems within the refined cohort. We subsequently deploy
  the calibrated models to screen 6,888 [insert prototype or formula] Fe-Co-X compositions
  and 1,740 [insert prototype or formula] substitutions. For tetragonal FeCo, the
  model predicts [insert first property and value], [insert second property and value],
  and a density-conditioned saturation polarization [insert symbol and value]. Dilute
  substitutions reveal chemistry-dependent trade-offs rather than simultaneous optimization
  of all three properties. By coupling physics-guided descriptors with chemistry-aware
  validation, calibrated uncertainty, and Pareto ranking, this workflow down-selects
  large search spaces to candidates for explicit site-resolved relativistic calculations.
  The screening is conditional on the imposed prototypes and does not establish phase
  stability or synthesizability.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.47590'
  categories:
  - cond-mat.mtrl-sci
---

# Learning complex magnetocrystalline anisotropy energy landscapes with physics-informed uncertainty-aware machine learning

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.47590
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Rishabh S. Udeshi, Supantha Dey, Paul C. Canfield, Yaroslav Mudryk, Ratul Chowdhury, Prashant Singh
- **Published:** 2026-12-30

## Summary
Permanent-magnet (PM) design requires exploring vast chemical and structural landscapes in which magnetocrystalline anisotropy energy (MAE), the key intrinsic property driving magnetic hardness, remains unknown for most candidate systems. Here, we introduce a physics-informed, uncertainty-aware machine-learning framework based on a curated master dataset of 1,779 structurally diverse canonical magnetic compounds enriched with Curie temperature ($T_C$) and saturation magnetization data. Following a cross-fitted residual audit, the optimized Extra-Trees/random-forest ensemble trained on the refined 1,423-compound cohort achieves [insert test metric and value] on a held-out interpolation test and [insert cross-validation metric and value] under element-set-grouped cross-validation, demonstrating measurable transfer to unseen chemical systems within the refined cohort. We subsequently deploy the calibrated models to screen 6,888 [insert prototype or formula] Fe-Co-X compositions and 1,740 [insert prototype or formula] substitutions. For tetragonal FeCo, the model predicts [insert first property and value], [insert second property and value], and a density-conditioned saturation polarization [insert symbol and value]. Dilute substitutions reveal chemistry-dependent trade-offs rather than simultaneous optimization of all three properties. By coupling physics-guided descriptors with chemistry-aware validation, calibrated uncertainty, and Pareto ranking, this workflow down-selects large search spaces to candidates for explicit site-resolved relativistic calculations. The screening is conditional on the imposed prototypes and does not establish phase stability or synthesizability.

## Provider details
- **Arxiv Id:** 2612.47590
- **Categories:** ["cond-mat.mtrl-sci"]
