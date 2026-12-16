---
title: 'Beyond Energies and Forces: Latent Representations of Foundation Interatomic
  Potentials'
type: arxiv
source: https://arxiv.org/abs/2612.21444
canonical_url: https://arxiv.org/abs/2612.21444
captured_by: auto-scanner
date: '2026-12-16'
captured_at: '2026-12-16T00:53:31+00:00'
last_requested: '2026-12-16T00:53:31+00:00'
issue: scan:arxiv-mlips
status: to-read
authors:
- Liping Liu
- Pranoy Ray
- Andrea Darù
- Hongliang Xin
- Laura Gagliardi
published: '2026-12-14'
abstract: What do foundation machine-learned interatomic potentials learn beyond energies
  and forces? Here we investigate whether the information contained in these models
  can be used to predict properties for which they were not explicitly trained. We
  extract atomic embeddings from the energy prediction head of the Universal Model
  for Atoms (UMA) and use them to construct representations of molecules and materials
  without retraining the foundation model. Using a common strategy, we predict adsorption
  energies on metal surfaces, relaxed energies of high-entropy oxides, formation energies
  and bulk moduli of high-entropy alloys, and electronic properties and bond dissociation
  energies of fluorinated molecules. We also show that these representations complement
  conventional chemical and structural descriptors for predicting methane uptake in
  metal-organic frameworks. The resulting models achieve accuracy comparable to or
  better than that of models developed specifically for these systems. For high-entropy
  alloys, accurate predictions across thousands of compositions are obtained using
  only 100 training structures. Furthermore, distances between latent representations
  allow us to select representative training structures before their target properties
  are known, often improving prediction accuracy relative to random selection. These
  results demonstrate that the chemical information learned by foundation interatomic
  potentials can be reused to predict diverse properties and guide the selection of
  structures for subsequent calculations, reducing the need for both property-specific
  representations and additional reference data.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.21444'
  categories:
  - cond-mat.mtrl-sci
  - cond-mat.dis-nn
  - physics.chem-ph
---

# Beyond Energies and Forces: Latent Representations of Foundation Interatomic Potentials

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.21444
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Liping Liu, Pranoy Ray, Andrea Darù, Hongliang Xin, Laura Gagliardi
- **Published:** 2026-12-14

## Summary
What do foundation machine-learned interatomic potentials learn beyond energies and forces? Here we investigate whether the information contained in these models can be used to predict properties for which they were not explicitly trained. We extract atomic embeddings from the energy prediction head of the Universal Model for Atoms (UMA) and use them to construct representations of molecules and materials without retraining the foundation model. Using a common strategy, we predict adsorption energies on metal surfaces, relaxed energies of high-entropy oxides, formation energies and bulk moduli of high-entropy alloys, and electronic properties and bond dissociation energies of fluorinated molecules. We also show that these representations complement conventional chemical and structural descriptors for predicting methane uptake in metal-organic frameworks. The resulting models achieve accuracy comparable to or better than that of models developed specifically for these systems. For high-entropy alloys, accurate predictions across thousands of compositions are obtained using only 100 training structures. Furthermore, distances between latent representations allow us to select representative training structures before their target properties are known, often improving prediction accuracy relative to random selection. These results demonstrate that the chemical information learned by foundation interatomic potentials can be reused to predict diverse properties and guide the selection of structures for subsequent calculations, reducing the need for both property-specific representations and additional reference data.

## Provider details
- **Arxiv Id:** 2612.21444
- **Categories:** ["cond-mat.mtrl-sci", "cond-mat.dis-nn", "physics.chem-ph"]
