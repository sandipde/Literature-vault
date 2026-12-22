---
title: Deep learning Kohn--Sham potentials for spectrally stable electronic structure
  and response
type: arxiv
source: https://arxiv.org/abs/2612.34393
canonical_url: https://arxiv.org/abs/2612.34393
captured_by: auto-scanner
date: '2026-12-22'
captured_at: '2026-12-22T12:22:54+00:00'
last_requested: '2026-12-22T12:22:54+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Tao Xia
- Qiangqiang Gu
published: '2026-12-21'
abstract: Machine learning of electronic Hamiltonians commonly relies on $E(3)$-equivariant
  neural networks to predict Kohn--Sham Hamiltonian matrix elements in localized atomic-orbital
  bases. However, in nonorthogonal bases, electronic spectra depend jointly on the
  Hamiltonian matrix $H$ and the overlap matrix $S$. Even sub-meV errors in the predicted
  elements of $H$ can be dramatically amplified by an ill-conditioned $S$, leading
  to substantial spectral distortions and spurious in-gap states. Paradoxically, enlarging
  the orbital basis to improve first-principles accuracy can further exacerbate the
  ill-conditioning of $S$. Here we introduce DeePTB-V, an equivariant framework that
  learns the Kohn--Sham potential through atom-centered multipole expansions and charge-conserving
  long-range electrostatics. We show that this formulation eliminates error amplification
  due to an ill-conditioned overlap matrix, providing a principled route to spectrally
  stable electronic structure learning. Trained exclusively on small-cell plane-wave
  calculations, DeePTB-V transfers across electronic basis sets without retraining,
  reproduces relativistic topological surface states in $\mathrm{Bi_2Se_3}$, and resolves
  sub-meV moiré flat bands in 2,382-atom twisted bilayer $\mathrm{MoS_2}$. Furthermore,
  analytic differentiation of the statically learned potential yields accurate electron--phonon
  couplings and Eliashberg spectra without derivative training labels.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.34393'
  categories:
  - cond-mat.mtrl-sci
---

# Deep learning Kohn--Sham potentials for spectrally stable electronic structure and response

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.34393
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Tao Xia, Qiangqiang Gu
- **Published:** 2026-12-21

## Summary
Machine learning of electronic Hamiltonians commonly relies on $E(3)$-equivariant neural networks to predict Kohn--Sham Hamiltonian matrix elements in localized atomic-orbital bases. However, in nonorthogonal bases, electronic spectra depend jointly on the Hamiltonian matrix $H$ and the overlap matrix $S$. Even sub-meV errors in the predicted elements of $H$ can be dramatically amplified by an ill-conditioned $S$, leading to substantial spectral distortions and spurious in-gap states. Paradoxically, enlarging the orbital basis to improve first-principles accuracy can further exacerbate the ill-conditioning of $S$. Here we introduce DeePTB-V, an equivariant framework that learns the Kohn--Sham potential through atom-centered multipole expansions and charge-conserving long-range electrostatics. We show that this formulation eliminates error amplification due to an ill-conditioned overlap matrix, providing a principled route to spectrally stable electronic structure learning. Trained exclusively on small-cell plane-wave calculations, DeePTB-V transfers across electronic basis sets without retraining, reproduces relativistic topological surface states in $\mathrm{Bi_2Se_3}$, and resolves sub-meV moiré flat bands in 2,382-atom twisted bilayer $\mathrm{MoS_2}$. Furthermore, analytic differentiation of the statically learned potential yields accurate electron--phonon couplings and Eliashberg spectra without derivative training labels.

## Provider details
- **Arxiv Id:** 2612.34393
- **Categories:** ["cond-mat.mtrl-sci"]
