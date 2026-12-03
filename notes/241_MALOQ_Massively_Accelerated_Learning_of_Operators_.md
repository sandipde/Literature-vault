---
title: 'MALOQ: Massively Accelerated Learning of Operators for Quantum Transport'
type: arxiv
source: https://arxiv.org/pdf/2606.28911
canonical_url: https://arxiv.org/abs/2606.28911
captured_by: sandipde
date: '2026-12-03'
captured_at: '2026-12-03T18:37:46+00:00'
last_requested: '2026-12-03T18:37:46+00:00'
issue: '241'
status: to-read
authors:
- Manasa Kaniselvan
- Alexander Maeder
- Denghui Lu
- Alexandros Nikolaos Ziogas
- Mathieu Luisier
published: '2026-06-27'
abstract: Machine-learned (ML) operator models can be trained to predict density functional
  theory (DFT) Hamiltonian/density matrices at significantly reduced computational
  cost, thus extending electronic-structure calculations to previously unfeasible
  scales. Here, we introduce MALOQ (Massively Accelerated Learning of Operators for
  Quantum Transport), an application built to train on and predict electronic-structure
  matrices for systems made of few to 100k atoms, described by large basis sets, and
  covering a wide range of atomic elements. Based on a state-of-the-art, SO(2)-equivariant
  backbone architecture, MALOQ provides (i) custom data-processing kernels to handle
  high-rank Hamiltonian matrix data and (ii) a scalable edge-wise distribution of
  atomic graph(s). Trained on the largest molecular Hamiltonian datasets available
  today, it reduces time-per-epoch by over 30% compared to a molecule-wise-distributed
  framework, and enables inference on material graphs of arbitrary size. We demonstrate
  scalable training and inference for 3,000-12,000 atoms on the Alps supercomputer,
  up to 192 GPUs and 256 GPUs, respectively.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2606.28911'
  categories:
  - cs.LG
  - cond-mat.mtrl-sci
  - cs.DC
  - physics.comp-ph
  primary_category: cs.LG
  updated: '2026-06-27T13:34:52Z'
  doi: ''
---

# MALOQ: Massively Accelerated Learning of Operators for Quantum Transport

- **Type:** arxiv
- **Source:** https://arxiv.org/pdf/2606.28911
- **Captured by:** @sandipde
- **Metadata:** complete (arXiv)
- **Authors:** Manasa Kaniselvan, Alexander Maeder, Denghui Lu, Alexandros Nikolaos Ziogas, Mathieu Luisier
- **Published:** 2026-06-27

## Summary
Machine-learned (ML) operator models can be trained to predict density functional theory (DFT) Hamiltonian/density matrices at significantly reduced computational cost, thus extending electronic-structure calculations to previously unfeasible scales. Here, we introduce MALOQ (Massively Accelerated Learning of Operators for Quantum Transport), an application built to train on and predict electronic-structure matrices for systems made of few to 100k atoms, described by large basis sets, and covering a wide range of atomic elements. Based on a state-of-the-art, SO(2)-equivariant backbone architecture, MALOQ provides (i) custom data-processing kernels to handle high-rank Hamiltonian matrix data and (ii) a scalable edge-wise distribution of atomic graph(s). Trained on the largest molecular Hamiltonian datasets available today, it reduces time-per-epoch by over 30% compared to a molecule-wise-distributed framework, and enables inference on material graphs of arbitrary size. We demonstrate scalable training and inference for 3,000-12,000 atoms on the Alps supercomputer, up to 192 GPUs and 256 GPUs, respectively.

## Provider details
- **Arxiv Id:** 2606.28911
- **Categories:** ["cs.LG", "cond-mat.mtrl-sci", "cs.DC", "physics.comp-ph"]
- **Primary Category:** cs.LG
- **Updated:** 2026-06-27T13:34:52Z
