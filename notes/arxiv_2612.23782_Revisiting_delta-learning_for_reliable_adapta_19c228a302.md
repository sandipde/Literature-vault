---
title: Revisiting delta-learning for reliable adaptation of universal interatomic
  potentials
type: arxiv
source: https://arxiv.org/abs/2612.23782
canonical_url: https://arxiv.org/abs/2612.23782
captured_by: auto-scanner
date: '2026-12-16'
captured_at: '2026-12-16T15:45:02+00:00'
last_requested: '2026-12-16T15:45:02+00:00'
issue: scan:mlip-development-arxiv
status: to-read
authors:
- Wenwen Li
- Nontawat Charoenphakdee
- Yuta Tsuboi
- So Takamoto
published: '2026-12-15'
abstract: Adapting universal machine-learned interatomic potentials requires both
  accurate predictions and reliable behavior in atomistic simulations. Here we revisit
  delta-learning as a simple adaptation strategy, adding an independent, lightweight
  moment tensor correction to a frozen pretrained MACE potential. We compare this
  approach with five fine-tuning strategies through benchmarks spanning the thermodynamic
  and transport properties of liquid water, defect and dislocation behavior in tungsten,
  and equations of state and phase transitions in silica. Delta-learning achieves
  competitive accuracy across these diverse applications. Both delta-learning and
  replay-based fine-tuning successfully complete all tested calculations, whereas
  the other strategies exhibit instabilities or convergence difficulties in some simulation
  settings despite improved held-out prediction errors. Analysis of failure pathways
  further shows that delta-learning can retain the base model's physically reasonable
  energy response beyond the adaptation data. These results establish lightweight
  delta-learning as a strong practical baseline that combines predictive accuracy
  with simulation reliability without requiring pretraining-data replay. They also
  demonstrate the importance of evaluating adapted potentials through application-level
  properties and simulation outcomes, alongside held-out errors.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.23782'
  categories:
  - cond-mat.mtrl-sci
  - physics.chem-ph
---

# Revisiting delta-learning for reliable adaptation of universal interatomic potentials

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.23782
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Wenwen Li, Nontawat Charoenphakdee, Yuta Tsuboi, So Takamoto
- **Published:** 2026-12-15

## Summary
Adapting universal machine-learned interatomic potentials requires both accurate predictions and reliable behavior in atomistic simulations. Here we revisit delta-learning as a simple adaptation strategy, adding an independent, lightweight moment tensor correction to a frozen pretrained MACE potential. We compare this approach with five fine-tuning strategies through benchmarks spanning the thermodynamic and transport properties of liquid water, defect and dislocation behavior in tungsten, and equations of state and phase transitions in silica. Delta-learning achieves competitive accuracy across these diverse applications. Both delta-learning and replay-based fine-tuning successfully complete all tested calculations, whereas the other strategies exhibit instabilities or convergence difficulties in some simulation settings despite improved held-out prediction errors. Analysis of failure pathways further shows that delta-learning can retain the base model's physically reasonable energy response beyond the adaptation data. These results establish lightweight delta-learning as a strong practical baseline that combines predictive accuracy with simulation reliability without requiring pretraining-data replay. They also demonstrate the importance of evaluating adapted potentials through application-level properties and simulation outcomes, alongside held-out errors.

## Provider details
- **Arxiv Id:** 2612.23782
- **Categories:** ["cond-mat.mtrl-sci", "physics.chem-ph"]
