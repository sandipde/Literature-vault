---
title: 'XANE(3): An E(3)-Equivariant Graph Neural Network for Accurate Prediction
  of XANES Spectra from Atomic Structures'
type: paper
source: https://doi.org/10.21203/rs.3.rs-11961883/v1
canonical_url: https://doi.org/10.21203/rs.3.rs-11961883/v1
captured_by: auto-scanner
date: '2026-12-14'
captured_at: '2026-12-14T21:56:21+00:00'
last_requested: '2026-12-14T21:56:21+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Vitor Grizzi
- Luke Pretzie
- Jiayi Xu
- Cong Liu
published: '2026-12-14'
abstract: Abstract Predicting X-ray absorption near-edge structure (XANES) across
  chemically and structurally diverse materials requires accurate spectral reconstruction
  alongside sensitivity to local atomic environments. We present XANE(3), an E(3)-equivariant
  graph neural network that combines absorber-conditioned representations, an element-routed
  mixture-of-experts readout, and a derivative-aware training objective. Trained on
  617,203 Materials Project FEFF9 spectra spanning 88 elements and K, L2, and L3 edges,
  XANE(3) achieves a held-out intensity MSE of 2.38 × 10−3 and an absolute energy-origin
  MAE of 0.14 eV. Systematic ablations show that higher-order tensorial features substantially
  improve pointwise intensity accuracy at matched parameter counts, whereas first-
  and second-derivative penalties improve slope and curvature fidelity at a modest
  cost in intensity MSE. On an independent FDMNES iron-oxide benchmark spanning bulk
  crystals, undercoordinated surfaces, and perturbed geometries, readout-only adaptation
  with a frozen encoder achieves a 7.3-fold lower intensity MSE than an optimal site-agnostic
  baseline, confirming reusable site-specific information, while compact target-trained
  models yield the lowest aggregate errors. These results establish XANE(3) as a general
  structure-to-spectrum surrogate and clarify when bulk-pretrained representations
  transfer effectively to heterogeneous materials.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.21203/rs.3.rs-11961883/v1
  journal: ''
  publisher: Springer Science and Business Media LLC
  type: posted-content
  subjects: []
---

# XANE(3): An E(3)-Equivariant Graph Neural Network for Accurate Prediction of XANES Spectra from Atomic Structures

- **Type:** paper
- **Source:** https://doi.org/10.21203/rs.3.rs-11961883/v1
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Vitor Grizzi, Luke Pretzie, Jiayi Xu, Cong Liu
- **Published:** 2026-12-14

## Summary
Abstract Predicting X-ray absorption near-edge structure (XANES) across chemically and structurally diverse materials requires accurate spectral reconstruction alongside sensitivity to local atomic environments. We present XANE(3), an E(3)-equivariant graph neural network that combines absorber-conditioned representations, an element-routed mixture-of-experts readout, and a derivative-aware training objective. Trained on 617,203 Materials Project FEFF9 spectra spanning 88 elements and K, L2, and L3 edges, XANE(3) achieves a held-out intensity MSE of 2.38 × 10−3 and an absolute energy-origin MAE of 0.14 eV. Systematic ablations show that higher-order tensorial features substantially improve pointwise intensity accuracy at matched parameter counts, whereas first- and second-derivative penalties improve slope and curvature fidelity at a modest cost in intensity MSE. On an independent FDMNES iron-oxide benchmark spanning bulk crystals, undercoordinated surfaces, and perturbed geometries, readout-only adaptation with a frozen encoder achieves a 7.3-fold lower intensity MSE than an optimal site-agnostic baseline, confirming reusable site-specific information, while compact target-trained models yield the lowest aggregate errors. These results establish XANE(3) as a general structure-to-spectrum surrogate and clarify when bulk-pretrained representations transfer effectively to heterogeneous materials.

## Provider details
- **Doi:** 10.21203/rs.3.rs-11961883/v1
- **Publisher:** Springer Science and Business Media LLC
- **Type:** posted-content
