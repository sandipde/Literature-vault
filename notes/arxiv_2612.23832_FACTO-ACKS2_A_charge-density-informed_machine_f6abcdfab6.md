---
title: 'FACTO-ACKS2: A charge-density-informed machine learning interatomic potential
  for reactive electrode-electrolyte interfaces'
type: arxiv
source: https://arxiv.org/abs/2612.23832
canonical_url: https://arxiv.org/abs/2612.23832
captured_by: auto-scanner
date: '2026-12-16'
captured_at: '2026-12-16T15:45:02+00:00'
last_requested: '2026-12-16T15:45:02+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Taiping Hu
- Runze Liu
- Li Fu
- Chang Han
- Siyuan Liu
- Tianze Zheng
- Sheng Gong
- Bin Jin
- Xinyan Wang
- Wen Yan
- Kuang Yu
- Shenzhen Xu
published: '2026-12-15'
abstract: Machine learning interatomic potentials (MLIPs) have substantially advanced
  atomistic simulations of bulk materials, yet their application to lithium-ion battery
  solid-electrolyte interfaces (SEIs) remains challenging. Electrochemical reactions
  involve charge transfer, interfacial polarization, and variable ionic charge states,
  thus demanding an explicitly long-range electrostatic interaction formulation, whereas
  existing electrostatic MLIPs rely either on arbitrary partial-charge partitioning
  or on latent charges without self-consistent charge equilibration. Here we introduce
  FACTO-ACKS2, a charge-density-informed framework that couples a local equivariant
  FACTO model with our proposed core-valence Atom-Condensed Kohn-Sham DFT Approximated
  to Second Order (ACKS2) nonlocal self-consistent electrostatic module. The framework
  is trained end-to-end against smeared reciprocal-space charge densities together
  with total energies and atomic forces, without requiring partition-derived atomic
  charge labels. We further construct a dataset containing more than 124 thousand
  interfacial configurations for metallic Li, lithiated graphite, and lithiated silicon
  anodes, paired with electrolyte formulations covering 3 common lithium salts, 20
  primary electrolyte solvents, and 20 additives. Extensive evaluations demonstrate
  that FACTO-ACKS2 not only achieves high accuracy within explored formulation spaces,
  but also generalizes robustly across long-timescale reactive trajectories, large-size
  interfacial systems, and even solvent and additive molecules unseen in our training
  set. Overall, by integrating reciprocal-space charge density, energy, and force
  supervision, FACTO-ACKS2 enables predictive, first-principles-accurate simulations
  of complex electrochemical interfaces while maintaining explicit electronic fidelity.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.23832'
  categories:
  - cond-mat.mtrl-sci
---

# FACTO-ACKS2: A charge-density-informed machine learning interatomic potential for reactive electrode-electrolyte interfaces

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.23832
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Taiping Hu, Runze Liu, Li Fu, Chang Han, Siyuan Liu, Tianze Zheng, Sheng Gong, Bin Jin, Xinyan Wang, Wen Yan, Kuang Yu, Shenzhen Xu
- **Published:** 2026-12-15

## Summary
Machine learning interatomic potentials (MLIPs) have substantially advanced atomistic simulations of bulk materials, yet their application to lithium-ion battery solid-electrolyte interfaces (SEIs) remains challenging. Electrochemical reactions involve charge transfer, interfacial polarization, and variable ionic charge states, thus demanding an explicitly long-range electrostatic interaction formulation, whereas existing electrostatic MLIPs rely either on arbitrary partial-charge partitioning or on latent charges without self-consistent charge equilibration. Here we introduce FACTO-ACKS2, a charge-density-informed framework that couples a local equivariant FACTO model with our proposed core-valence Atom-Condensed Kohn-Sham DFT Approximated to Second Order (ACKS2) nonlocal self-consistent electrostatic module. The framework is trained end-to-end against smeared reciprocal-space charge densities together with total energies and atomic forces, without requiring partition-derived atomic charge labels. We further construct a dataset containing more than 124 thousand interfacial configurations for metallic Li, lithiated graphite, and lithiated silicon anodes, paired with electrolyte formulations covering 3 common lithium salts, 20 primary electrolyte solvents, and 20 additives. Extensive evaluations demonstrate that FACTO-ACKS2 not only achieves high accuracy within explored formulation spaces, but also generalizes robustly across long-timescale reactive trajectories, large-size interfacial systems, and even solvent and additive molecules unseen in our training set. Overall, by integrating reciprocal-space charge density, energy, and force supervision, FACTO-ACKS2 enables predictive, first-principles-accurate simulations of complex electrochemical interfaces while maintaining explicit electronic fidelity.

## Provider details
- **Arxiv Id:** 2612.23832
- **Categories:** ["cond-mat.mtrl-sci"]
