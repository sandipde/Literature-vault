---
title: Accuracy and Limits of Pretrained Interatomic Potentials Across Molecular Reaction
  Pathways
type: chemrxiv
source: https://doi.org/10.26434/chemrxiv.15012574/v2
canonical_url: https://doi.org/10.26434/chemrxiv.15012574/v2
captured_by: auto-scanner
date: '2026-12-23'
captured_at: '2026-12-23T11:57:59+00:00'
last_requested: '2026-12-23T11:57:59+00:00'
issue: scan:mlip-development-chemrxiv
status: to-read
authors:
- Austin Ellis
- Ryan Morelock
- Soumendu Bagchi
- Antonio M. dos Santos
- Monojoy Goswami
- Jacek Jakowski
- Jingsong Huang
- Panchapakesan Ganesh
- Ilia Ivanov
published: '2026-12-23'
abstract: Foundation models of machine-learning interatomic potentials (MLIPs) offer
  considerable promise for accelerating the exploration of chemical reaction pathways,
  yet their predictive accuracy near transition states remains less established. Here,
  we benchmark fifteen pretrained MLIP checkpoints against density-functional theory
  (DFT) energies and forces at fixed GFN2-xTB-derived geometries from DORTS-9K, a
  separately generated dataset comprising over 900,000 configurations across 9,017
  gas-phase reaction pathways. We evaluate two additional checkpoints for reactions
  involving only C, H, N, and O (CHNO). Checkpoints trained on molecular data exhibit
  remarkable predictive accuracy, with the best-performing checkpoint, UMA-M OMol,
  reproducing 96% of the CHNO reaction barriers within 1 kcal mol −1 . Nevertheless,
  force errors increase systematically from the reaction endpoints toward the transition-state
  anchors. More importantly, excellent aggregate accuracy conceals large, chemically
  specific failures shared across different model architectures. For a subset of reactions,
  the four leading checkpoints systematically underestimate the reference barriers
  by similar amounts, with median errors of 24–26 kcal mol −1 . Interestingly, a specialized
  reactive potential, AIMNet2-RXN, reproduces these barriers considerably more accurately
  despite its low-fidelity overall performance. These findings highlight the limitations
  of aggregate prediction metrics in assessing the transferability of pretrained MLIPs
  to reactive environments and underscore the importance of reaction-specific validation.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.26434/chemrxiv.15012574/v2
  journal: ''
  publisher: American Chemical Society (ACS)
  type: posted-content
  subjects: []
---

# Accuracy and Limits of Pretrained Interatomic Potentials Across Molecular Reaction Pathways

- **Type:** chemrxiv
- **Source:** https://doi.org/10.26434/chemrxiv.15012574/v2
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Austin Ellis, Ryan Morelock, Soumendu Bagchi, Antonio M. dos Santos, Monojoy Goswami, Jacek Jakowski, Jingsong Huang, Panchapakesan Ganesh, Ilia Ivanov
- **Published:** 2026-12-23

## Summary
Foundation models of machine-learning interatomic potentials (MLIPs) offer considerable promise for accelerating the exploration of chemical reaction pathways, yet their predictive accuracy near transition states remains less established. Here, we benchmark fifteen pretrained MLIP checkpoints against density-functional theory (DFT) energies and forces at fixed GFN2-xTB-derived geometries from DORTS-9K, a separately generated dataset comprising over 900,000 configurations across 9,017 gas-phase reaction pathways. We evaluate two additional checkpoints for reactions involving only C, H, N, and O (CHNO). Checkpoints trained on molecular data exhibit remarkable predictive accuracy, with the best-performing checkpoint, UMA-M OMol, reproducing 96% of the CHNO reaction barriers within 1 kcal mol −1 . Nevertheless, force errors increase systematically from the reaction endpoints toward the transition-state anchors. More importantly, excellent aggregate accuracy conceals large, chemically specific failures shared across different model architectures. For a subset of reactions, the four leading checkpoints systematically underestimate the reference barriers by similar amounts, with median errors of 24–26 kcal mol −1 . Interestingly, a specialized reactive potential, AIMNet2-RXN, reproduces these barriers considerably more accurately despite its low-fidelity overall performance. These findings highlight the limitations of aggregate prediction metrics in assessing the transferability of pretrained MLIPs to reactive environments and underscore the importance of reaction-specific validation.

## Provider details
- **Doi:** 10.26434/chemrxiv.15012574/v2
- **Publisher:** American Chemical Society (ACS)
- **Type:** posted-content
