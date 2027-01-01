---
title: Reliability of universal machine-learning interatomic potentials for lattice
  thermal conductivity calculations
type: arxiv
source: https://arxiv.org/abs/2612.49902
canonical_url: https://arxiv.org/abs/2612.49902
captured_by: auto-scanner
date: '2027-01-01'
captured_at: '2027-01-01T22:31:06+00:00'
last_requested: '2027-01-01T22:31:06+00:00'
issue: scan:arxiv-mlips
status: to-read
authors:
- Zeyu Wang
- Masato Ohnishi
- Masatoshi Hanai
- Wei Nong
- Martin Hoffmann Petersen
- Toyotaro Suzumura
- Kedar Hippalgaonkar
- Junichiro Shiomi
published: '2026-12-31'
abstract: We develop auto-kappa-MLIP, an automated workflow that integrates universal
  machine-learning interatomic potentials (uMLIPs) into anharmonic lattice dynamics
  calculations, enabling efficient and systematic lattice thermal conductivity ($κ_L$)
  calculations for diverse crystalline materials. Taking DFT with the Perdew-Burke-Ernzerhof
  (PBE) functional as the reference, we compute the phonon transport properties of
  293 materials with two representative uMLIPs, NequIP-OAM-XL and MACE-MPA-0. The
  $κ_L$ calculated with NequIP-OAM-XL shows no systematic bias relative to DFT with
  PBE functional, with 94% of the materials within 50% error and a mean absolute symmetric
  relative error (SRME) of 0.17, but only half of the materials are within 10% error,
  whereas MACE-MPA-0 gives a larger SRME of 0.37. Accurate calculation of $κ_L$ with
  uMLIPs therefore remains a challenge. A shell-by-shell comparison of the NequIP-OAM-XL
  force constants shows that the nearest-neighbour second-order (IFC2) and third-order
  (IFC3) interatomic force constants are both reproduced within about 4.5%. With increasing
  interaction distance, however, the IFC3 error grows much faster than the IFC2 error.
  A mode-resolved analysis on strongly anharmonic materials BiLaPd, AuCs and PbTe
  shows that NequIP-OAM-XL reproduces the phonon dispersions and the scattering phase
  space well, and that the $κ_L$ error originates from the scattering strength. Replacing
  only the IFC3 while keeping the IFC2 from DFT calculation changes $κ_L$ of these
  three materials by 14-20%. Our results provide quantitative guidance for the use
  of uMLIPs in thermal transport studies and indicate that future training should
  constrain both the harmonic dispersion and the third-order force constants.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.49902'
  categories:
  - cond-mat.mtrl-sci
---

# Reliability of universal machine-learning interatomic potentials for lattice thermal conductivity calculations

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.49902
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Zeyu Wang, Masato Ohnishi, Masatoshi Hanai, Wei Nong, Martin Hoffmann Petersen, Toyotaro Suzumura, Kedar Hippalgaonkar, Junichiro Shiomi
- **Published:** 2026-12-31

## Summary
We develop auto-kappa-MLIP, an automated workflow that integrates universal machine-learning interatomic potentials (uMLIPs) into anharmonic lattice dynamics calculations, enabling efficient and systematic lattice thermal conductivity ($κ_L$) calculations for diverse crystalline materials. Taking DFT with the Perdew-Burke-Ernzerhof (PBE) functional as the reference, we compute the phonon transport properties of 293 materials with two representative uMLIPs, NequIP-OAM-XL and MACE-MPA-0. The $κ_L$ calculated with NequIP-OAM-XL shows no systematic bias relative to DFT with PBE functional, with 94% of the materials within 50% error and a mean absolute symmetric relative error (SRME) of 0.17, but only half of the materials are within 10% error, whereas MACE-MPA-0 gives a larger SRME of 0.37. Accurate calculation of $κ_L$ with uMLIPs therefore remains a challenge. A shell-by-shell comparison of the NequIP-OAM-XL force constants shows that the nearest-neighbour second-order (IFC2) and third-order (IFC3) interatomic force constants are both reproduced within about 4.5%. With increasing interaction distance, however, the IFC3 error grows much faster than the IFC2 error. A mode-resolved analysis on strongly anharmonic materials BiLaPd, AuCs and PbTe shows that NequIP-OAM-XL reproduces the phonon dispersions and the scattering phase space well, and that the $κ_L$ error originates from the scattering strength. Replacing only the IFC3 while keeping the IFC2 from DFT calculation changes $κ_L$ of these three materials by 14-20%. Our results provide quantitative guidance for the use of uMLIPs in thermal transport studies and indicate that future training should constrain both the harmonic dispersion and the third-order force constants.

## Provider details
- **Arxiv Id:** 2612.49902
- **Categories:** ["cond-mat.mtrl-sci"]
