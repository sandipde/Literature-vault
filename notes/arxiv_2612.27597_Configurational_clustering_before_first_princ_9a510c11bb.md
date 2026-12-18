---
title: Configurational clustering before first principles labeling enables compact
  machine-learning interatomic potential datasets
type: arxiv
source: https://arxiv.org/abs/2612.27597
canonical_url: https://arxiv.org/abs/2612.27597
captured_by: auto-scanner
date: '2026-12-18'
captured_at: '2026-12-18T20:55:19+00:00'
last_requested: '2026-12-18T20:55:19+00:00'
issue: scan:arxiv-mlips
status: to-read
authors:
- Raphael Matozo Tromer
- Jhionathan de Lima
- Carlos Maciel de Oliveira Bastos
- Alexandre Cavalheiro Dias
- Leander Michels
- Cristiano Francisco Woellner
- Luiz Antônio Ribeiro Junior
published: '2026-12-16'
abstract: Constructing compact, representative datasets is a key challenge in developing
  machine-learning interatomic potentials (MLIPs), as their accuracy depends strongly
  on the configurational space sampled during training. Here, we introduce phonon-inspired
  $k$-means (PI-kmeans), a workflow for systematically reducing large configurational
  ensembles before expensive first-principles labeling. The method generates stochastic,
  phonon-like configurations through correlated perturbations of atomic positions
  and simulation-cell geometry, then identifies representative structures using $k$-means
  clustering. We then label the selected configurations with density functional theory
  and use them to train MLIPs. We assess this approach for graphene, hexagonal boron
  nitride, graphite, and diamond, covering different dimensionalities and bonding
  environments. Neuroevolution potential models trained on the resulting compact datasets
  reproduce reference structural, energetic, elastic, and vibrational properties,
  as well as finite-temperature behavior, and show transferability to carbon nanotubes.
  These results show that PI-kmeans can construct compact datasets that retain the
  configurational information needed for accurate MLIP development while reducing
  the number of configurations requiring expensive first-principles calculations.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.27597'
  categories:
  - cond-mat.mtrl-sci
---

# Configurational clustering before first principles labeling enables compact machine-learning interatomic potential datasets

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.27597
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Raphael Matozo Tromer, Jhionathan de Lima, Carlos Maciel de Oliveira Bastos, Alexandre Cavalheiro Dias, Leander Michels, Cristiano Francisco Woellner, Luiz Antônio Ribeiro Junior
- **Published:** 2026-12-16

## Summary
Constructing compact, representative datasets is a key challenge in developing machine-learning interatomic potentials (MLIPs), as their accuracy depends strongly on the configurational space sampled during training. Here, we introduce phonon-inspired $k$-means (PI-kmeans), a workflow for systematically reducing large configurational ensembles before expensive first-principles labeling. The method generates stochastic, phonon-like configurations through correlated perturbations of atomic positions and simulation-cell geometry, then identifies representative structures using $k$-means clustering. We then label the selected configurations with density functional theory and use them to train MLIPs. We assess this approach for graphene, hexagonal boron nitride, graphite, and diamond, covering different dimensionalities and bonding environments. Neuroevolution potential models trained on the resulting compact datasets reproduce reference structural, energetic, elastic, and vibrational properties, as well as finite-temperature behavior, and show transferability to carbon nanotubes. These results show that PI-kmeans can construct compact datasets that retain the configurational information needed for accurate MLIP development while reducing the number of configurations requiring expensive first-principles calculations.

## Provider details
- **Arxiv Id:** 2612.27597
- **Categories:** ["cond-mat.mtrl-sci"]
