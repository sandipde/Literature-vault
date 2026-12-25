---
title: Diversity-Aware Genetic Sampling with Machine Learned Interatomic Potential
  Aided Generative Low-Energy Structure Search of Chemically Disordered Alloy
type: arxiv
source: https://arxiv.org/abs/2612.40392
canonical_url: https://arxiv.org/abs/2612.40392
captured_by: auto-scanner
date: '2026-12-25'
captured_at: '2026-12-25T11:54:42+00:00'
last_requested: '2026-12-25T11:54:42+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Suman Chabri
- Gautam Anand
published: '2026-12-24'
abstract: The vast configurational space of high-entropy alloys makes it difficult
  to identify energetically favorable atomic arrangements and determine how local
  chemical ordering affects alloy stability. Machine-learned interatomic potentials
  (MLIPs) reduce the cost of evaluating configurational energies relative to first-principles
  calculations, but efficient sampling remains essential. We combine a tabulated Gaussian
  approximation potential (tabGAP) with a diversity-aware Genetic Algorithm-Based
  Atomistic Sampling Protocol (GAASP) to explore the potential energy landscape of
  the refractory MoNbTaVW high-entropy alloy. Within a prescribed energy window, GAASP
  ranks configurations by novelty to promote diversity while maintaining selection
  pressure toward lower energies. Under equal computational budgets, diversity-aware
  GAASP reaches low-energy configurations faster and identifies more symmetry-inequivalent
  low-energy structures than either energy-only GAASP or random sampling. We also
  examine how the sampling strategy affects the performance of variational autoencoders
  (VAEs) trained on the resulting datasets. Direct relaxation with tabGAP confirms
  that the VAE trained on diversity-aware GAASP data generates more previously unseen
  low-energy configurations at the prescribed composition than VAEs trained on the
  other datasets. These configurations expand coverage of previously identified low-energy
  regions, although none falls below the minimum energy found during evolutionary
  sampling. These results show that diversity-aware sampling improves both the efficiency
  of low-energy structure searches and the utility of the resulting datasets for generative
  modeling of chemically disordered alloys.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.40392'
  categories:
  - cond-mat.mtrl-sci
---

# Diversity-Aware Genetic Sampling with Machine Learned Interatomic Potential Aided Generative Low-Energy Structure Search of Chemically Disordered Alloy

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.40392
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Suman Chabri, Gautam Anand
- **Published:** 2026-12-24

## Summary
The vast configurational space of high-entropy alloys makes it difficult to identify energetically favorable atomic arrangements and determine how local chemical ordering affects alloy stability. Machine-learned interatomic potentials (MLIPs) reduce the cost of evaluating configurational energies relative to first-principles calculations, but efficient sampling remains essential. We combine a tabulated Gaussian approximation potential (tabGAP) with a diversity-aware Genetic Algorithm-Based Atomistic Sampling Protocol (GAASP) to explore the potential energy landscape of the refractory MoNbTaVW high-entropy alloy. Within a prescribed energy window, GAASP ranks configurations by novelty to promote diversity while maintaining selection pressure toward lower energies. Under equal computational budgets, diversity-aware GAASP reaches low-energy configurations faster and identifies more symmetry-inequivalent low-energy structures than either energy-only GAASP or random sampling. We also examine how the sampling strategy affects the performance of variational autoencoders (VAEs) trained on the resulting datasets. Direct relaxation with tabGAP confirms that the VAE trained on diversity-aware GAASP data generates more previously unseen low-energy configurations at the prescribed composition than VAEs trained on the other datasets. These configurations expand coverage of previously identified low-energy regions, although none falls below the minimum energy found during evolutionary sampling. These results show that diversity-aware sampling improves both the efficiency of low-energy structure searches and the utility of the resulting datasets for generative modeling of chemically disordered alloys.

## Provider details
- **Arxiv Id:** 2612.40392
- **Categories:** ["cond-mat.mtrl-sci"]
