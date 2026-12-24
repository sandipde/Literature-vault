---
title: Latent self-consistent electron density from interatomic potentials
type: paper
source: https://doi.org/10.21203/rs.3.rs-12219686/v1
canonical_url: https://doi.org/10.21203/rs.3.rs-12219686/v1
captured_by: auto-scanner
date: '2026-12-24'
captured_at: '2026-12-24T12:04:48+00:00'
last_requested: '2026-12-24T12:04:48+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Xin Chen
published: '2026-12-24'
abstract: Abstract How electrons arrange and redistribute around moving atoms governs
  bonding, lattice dynamics and superconductivity across solids. First-principles
  quantum solvers compute both fields accurately yet scale steeply with system size,
  whereas neural density predictors train millions of grid-decoding weights without
  enforcing exact charge neutrality. Meanwhile, machine-learned interatomic potentials
  learn quantum forces from >10^8 configurations, yet static feed-forward layers expose
  no equilibrated electronic state. Whether three-dimensional electron densities and
  screening responses can be extracted directly from a frozen potential remains unresolved.
  Here I resolve this by minimizing a strictly convex energy in latent multipole space
  and projecting equilibrated multipoles onto a parameter-free projector-augmented-wave
  physical basis, guarded under force-dominated training by crystal-symmetry-preserving
  conditioning. Across 578 blind distorted crystals (79 elements), latent self-consistency
  reaches 0.375% density error (0.388% even from zero initial deformation), more than
  halving the 0.835% error of million-parameter neural decoders while conserving deformation
  charge to < = 2.2 x 10^-15 electrons and completing 2,000-atom latent equilibration
  in 3.5 s (29.1 s full grid versus +3.86-electron decoder drift). Finite-differencing
  this neutral density yields DFPT-free, Wannier-free electron–phonon couplings from
  one equilibrium wavefunction per crystal, reproducing critical temperatures zero-shot
  across 85 unseen public benchmark crystals (3.11 K mean absolute error) and screening
  377 GNoME prototypes to blindly rediscover cubic LiZrH6Ru (>140-fold faster in electronic
  response and 33-fold end-to-end on verified cubic hydrides) alongside non-cubic
  polyhydride candidates. Variational stationarity thus bridges force-trained potentials
  and quantum response on single-precision AI hardware.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.21203/rs.3.rs-12219686/v1
  journal: ''
  publisher: Springer Science and Business Media LLC
  type: posted-content
  subjects: []
---

# Latent self-consistent electron density from interatomic potentials

- **Type:** paper
- **Source:** https://doi.org/10.21203/rs.3.rs-12219686/v1
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Xin Chen
- **Published:** 2026-12-24

## Summary
Abstract How electrons arrange and redistribute around moving atoms governs bonding, lattice dynamics and superconductivity across solids. First-principles quantum solvers compute both fields accurately yet scale steeply with system size, whereas neural density predictors train millions of grid-decoding weights without enforcing exact charge neutrality. Meanwhile, machine-learned interatomic potentials learn quantum forces from >10^8 configurations, yet static feed-forward layers expose no equilibrated electronic state. Whether three-dimensional electron densities and screening responses can be extracted directly from a frozen potential remains unresolved. Here I resolve this by minimizing a strictly convex energy in latent multipole space and projecting equilibrated multipoles onto a parameter-free projector-augmented-wave physical basis, guarded under force-dominated training by crystal-symmetry-preserving conditioning. Across 578 blind distorted crystals (79 elements), latent self-consistency reaches 0.375% density error (0.388% even from zero initial deformation), more than halving the 0.835% error of million-parameter neural decoders while conserving deformation charge to < = 2.2 x 10^-15 electrons and completing 2,000-atom latent equilibration in 3.5 s (29.1 s full grid versus +3.86-electron decoder drift). Finite-differencing this neutral density yields DFPT-free, Wannier-free electron–phonon couplings from one equilibrium wavefunction per crystal, reproducing critical temperatures zero-shot across 85 unseen public benchmark crystals (3.11 K mean absolute error) and screening 377 GNoME prototypes to blindly rediscover cubic LiZrH6Ru (>140-fold faster in electronic response and 33-fold end-to-end on verified cubic hydrides) alongside non-cubic polyhydride candidates. Variational stationarity thus bridges force-trained potentials and quantum response on single-precision AI hardware.

## Provider details
- **Doi:** 10.21203/rs.3.rs-12219686/v1
- **Publisher:** Springer Science and Business Media LLC
- **Type:** posted-content
