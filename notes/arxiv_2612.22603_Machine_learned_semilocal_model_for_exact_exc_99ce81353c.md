---
title: 'Machine learned semilocal model for exact exchange: Energies and optimized
  effective potentials'
type: arxiv
source: https://arxiv.org/abs/2612.22603
canonical_url: https://arxiv.org/abs/2612.22603
captured_by: auto-scanner
date: '2026-12-16'
captured_at: '2026-12-16T00:53:31+00:00'
last_requested: '2026-12-16T00:53:31+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Qihao Cheng
- Victor Fung
- Andrew J. Medford
- Phanish Suryanarayana
published: '2026-12-14'
abstract: We present a machine learned semilocal model for exact exchange within the
  optimized effective potential (OEP) framework. In particular, we model the exact
  exchange energy at the level of the meta-generalized gradient approximation, and
  determine its parameters using a loss function that includes both the energy and
  the OEP exchange potential, with the contribution from the latter defined in terms
  of the density response. Considering the PBE0 hybrid functional as a representative
  example, we train the model on all-electron calculations for spherical atoms, wherein
  the OEP exchange potentials are verified against an asymptotic analysis that accounts
  for nearly degenerate outermost subshells. We find in self-consistent calculations
  that the model generally provides an improvement over the underlying generalized
  gradient approximation, not only for atoms, but also for molecules and solids in
  pseudopotential calculations, without any retraining. Moreover, we find that the
  remaining error in the energies is predominantly functional-driven, rather than
  density-driven. Overall, this work represents a step toward an accurate and efficient
  alternative to exact exchange within the OEP framework for electronic structure
  calculations.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.22603'
  categories:
  - physics.chem-ph
  - cond-mat.mtrl-sci
  - physics.atom-ph
  - physics.comp-ph
---

# Machine learned semilocal model for exact exchange: Energies and optimized effective potentials

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.22603
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Qihao Cheng, Victor Fung, Andrew J. Medford, Phanish Suryanarayana
- **Published:** 2026-12-14

## Summary
We present a machine learned semilocal model for exact exchange within the optimized effective potential (OEP) framework. In particular, we model the exact exchange energy at the level of the meta-generalized gradient approximation, and determine its parameters using a loss function that includes both the energy and the OEP exchange potential, with the contribution from the latter defined in terms of the density response. Considering the PBE0 hybrid functional as a representative example, we train the model on all-electron calculations for spherical atoms, wherein the OEP exchange potentials are verified against an asymptotic analysis that accounts for nearly degenerate outermost subshells. We find in self-consistent calculations that the model generally provides an improvement over the underlying generalized gradient approximation, not only for atoms, but also for molecules and solids in pseudopotential calculations, without any retraining. Moreover, we find that the remaining error in the energies is predominantly functional-driven, rather than density-driven. Overall, this work represents a step toward an accurate and efficient alternative to exact exchange within the OEP framework for electronic structure calculations.

## Provider details
- **Arxiv Id:** 2612.22603
- **Categories:** ["physics.chem-ph", "cond-mat.mtrl-sci", "physics.atom-ph", "physics.comp-ph"]
