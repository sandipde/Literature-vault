---
title: 'ICTC-VoltH: a unified Hamiltonian network for constant-potential molecular
  dynamics and electronic structure'
type: arxiv
source: https://arxiv.org/abs/2612.48838
canonical_url: https://arxiv.org/abs/2612.48838
captured_by: auto-scanner
date: '2027-01-01'
captured_at: '2027-01-01T22:31:06+00:00'
last_requested: '2027-01-01T22:31:06+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Ruixiang Lin
- Bojun Xiao
- Guang-Jie Xia
published: '2026-12-30'
abstract: An electrode charges by filling its bands, so its charge hardly changes
  while the chemical potential crosses a gap. Constant-potential machine-learning
  models lack such a gap or calculate electronic states at every step. In ICTC-VoltH,
  band-filling equilibration (BFE) fills two learned bands on every atom. For TiO$_2$
  under water it predicted a charging plateau that density-functional theory (DFT)
  then confirmed and that persisted in dynamics at 300 K. Seven frameworks trained
  on the same films missed it. The same equations reproduced the linear charging of
  gapless Bi$_2$Te$_3$. At up to three times the training charge, BFE predicted the
  chemical potential of WSe$_2$ with a mean absolute error of 11 meV, against 209
  meV for a quadratic model. Trained without applied fields, BFE predicted the electronic
  dielectric constant of water to 1.4% on average. A single BFE charge distribution
  governs how energy, forces and Hamiltonian respond to charging, so the Hamiltonian
  network of intrinsic irreducible Cartesian tensor carriers (ICTC) learns from neutral
  structures only. Diagonalized offline, its Hamiltonians trace charging hysteresis
  to a shift of the whole gap that DFT confirmed.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.48838'
  categories:
  - cond-mat.mtrl-sci
  - physics.chem-ph
  - physics.comp-ph
---

# ICTC-VoltH: a unified Hamiltonian network for constant-potential molecular dynamics and electronic structure

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.48838
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Ruixiang Lin, Bojun Xiao, Guang-Jie Xia
- **Published:** 2026-12-30

## Summary
An electrode charges by filling its bands, so its charge hardly changes while the chemical potential crosses a gap. Constant-potential machine-learning models lack such a gap or calculate electronic states at every step. In ICTC-VoltH, band-filling equilibration (BFE) fills two learned bands on every atom. For TiO$_2$ under water it predicted a charging plateau that density-functional theory (DFT) then confirmed and that persisted in dynamics at 300 K. Seven frameworks trained on the same films missed it. The same equations reproduced the linear charging of gapless Bi$_2$Te$_3$. At up to three times the training charge, BFE predicted the chemical potential of WSe$_2$ with a mean absolute error of 11 meV, against 209 meV for a quadratic model. Trained without applied fields, BFE predicted the electronic dielectric constant of water to 1.4% on average. A single BFE charge distribution governs how energy, forces and Hamiltonian respond to charging, so the Hamiltonian network of intrinsic irreducible Cartesian tensor carriers (ICTC) learns from neutral structures only. Diagonalized offline, its Hamiltonians trace charging hysteresis to a shift of the whole gap that DFT confirmed.

## Provider details
- **Arxiv Id:** 2612.48838
- **Categories:** ["cond-mat.mtrl-sci", "physics.chem-ph", "physics.comp-ph"]
