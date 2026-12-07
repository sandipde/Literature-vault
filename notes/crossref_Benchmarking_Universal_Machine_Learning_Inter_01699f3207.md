---
title: Benchmarking Universal Machine Learning Interatomic Potentials for Ion Transport
  and Lattice Response
type: chemrxiv
source: https://doi.org/10.26434/chemrxiv.15013442/v1
canonical_url: https://doi.org/10.26434/chemrxiv.15013442/v1
captured_by: auto-scanner
date: '2026-12-07'
captured_at: '2026-12-07T16:36:40+00:00'
last_requested: '2026-12-07T16:36:40+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Haonan Yang
- Qian Yu
- Hao Li
- Guang Sun
- Zhiyuan Ouyang
- Wei Luo
published: '2026-12-07'
abstract: Reliable atomistic simulations of solid-state electrolytes must simultaneously
  capture lithium-ion transport and lattice response, yet how universal machine learning
  interatomic potentials (uMLIPs) perform across these distinct regimes remains unclear.
  Here, we introduce UniPotBench to benchmark 16 uMLIPs across seven model families
  against density functional theory (DFT) baselines for diffusion, migration barriers,
  phonons, and elasticity. For lithium-ion transport, models pretrained solely on
  non-equilibrium OMat24 data underperform those trained on broader relaxation corpora
  (MPTrj+Alexandria, MPA) or combined datasets, with MatterSim and Orb-v3 conservative
  inf (MPA) achieving the strongest overall transport performance. Conversely, for
  equilibrium lattice properties of stable phases, OMat24-pretrained models achieve
  the highest accuracy, led by GRACE (MPA+OMat24) and MACE (OMat24), though they frequently
  misclassify dynamically unstable structures as stable. Thus, non-equilibrium pretraining
  is not universally superior, requiring task-specific model selection and DFT stability
  verification for solid-state electrolyte simulations.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.26434/chemrxiv.15013442/v1
  journal: ''
  publisher: American Chemical Society (ACS)
  type: posted-content
  subjects: []
---

# Benchmarking Universal Machine Learning Interatomic Potentials for Ion Transport and Lattice Response

- **Type:** chemrxiv
- **Source:** https://doi.org/10.26434/chemrxiv.15013442/v1
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Haonan Yang, Qian Yu, Hao Li, Guang Sun, Zhiyuan Ouyang, Wei Luo
- **Published:** 2026-12-07

## Summary
Reliable atomistic simulations of solid-state electrolytes must simultaneously capture lithium-ion transport and lattice response, yet how universal machine learning interatomic potentials (uMLIPs) perform across these distinct regimes remains unclear. Here, we introduce UniPotBench to benchmark 16 uMLIPs across seven model families against density functional theory (DFT) baselines for diffusion, migration barriers, phonons, and elasticity. For lithium-ion transport, models pretrained solely on non-equilibrium OMat24 data underperform those trained on broader relaxation corpora (MPTrj+Alexandria, MPA) or combined datasets, with MatterSim and Orb-v3 conservative inf (MPA) achieving the strongest overall transport performance. Conversely, for equilibrium lattice properties of stable phases, OMat24-pretrained models achieve the highest accuracy, led by GRACE (MPA+OMat24) and MACE (OMat24), though they frequently misclassify dynamically unstable structures as stable. Thus, non-equilibrium pretraining is not universally superior, requiring task-specific model selection and DFT stability verification for solid-state electrolyte simulations.

## Provider details
- **Doi:** 10.26434/chemrxiv.15013442/v1
- **Publisher:** American Chemical Society (ACS)
- **Type:** posted-content
