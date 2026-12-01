---
title: 'PIP-EMP: Unleashing Permutation Invariant Polynomials with Equivariant Message-Passing
  for Accurate and Scalable Simulations from Molecules to Condensed Phase'
type: chemrxiv
source: https://doi.org/10.26434/chemrxiv.15013079/v1
canonical_url: https://doi.org/10.26434/chemrxiv.15013079/v1
captured_by: auto-scanner
date: '2026-12-01'
captured_at: '2026-12-01T07:29:01+00:00'
last_requested: '2026-12-01T07:29:01+00:00'
issue: scan:mlip-development-crossref
status: to-read
authors:
- Junhong Li
- Jun Li
published: '2026-12-01'
abstract: Permutation invariant polynomials (PIPs) are widely used in constructing
  highfidelity global potential energy surfaces (PESs) for gas-phase molecules and
  chemical reactions. Although our recent tensorized JaxPIP formulation enables regular
  and GPU-friendly evaluation of PIPs, the combinatorial growth of global polynomial
  bases with system size limits their application to small- and medium-sized systems.
  In this work, we introduce PIP-EMP, a linear-scaling interatomic potential architecture
  that combines spoke-chord PIPs (SC-PIPs) with equivariant message passing (EMP).
  By partitioning local pair distances within a cutoff sphere into center-connected
  spokes and neighbor-to-neighbor chords under an index-linking rule, SC-PIPs eliminate
  unlinked chord products while explicitly encoding up to ( d + 1)-body local correlations
  and exact permutation symmetries. These parameter-free polynomial descriptors are
  paired with an orthonormal Stieltjes Morse-like radial basis and a short-range ZBL
  repulsive guard, and interfaced with modular Cartesian vector, edge-aligned SO(2),
  and spherical-tensor SO(3) equivariant backends. This design supplies analytical
  multi-body priors that allow compact equivariant models to achieve high accuracy
  with significantly fewer parameters, while directional message passing lifts single-center
  geometric blind spots of low-degree polynomials. As demonstrated in benchmarks on
  rMD17 molecules, bulk liquid water, and the dual-channel F + CH3OH reaction, PIP-EMP
  provides a practical route for accurate simulations of both reactive and condensed-phase
  systems with scalable GPU execution.
metadata_provider: Crossref
metadata_status: complete
provider_data:
  doi: 10.26434/chemrxiv.15013079/v1
  journal: ''
  publisher: American Chemical Society (ACS)
  type: posted-content
  subjects: []
---

# PIP-EMP: Unleashing Permutation Invariant Polynomials with Equivariant Message-Passing for Accurate and Scalable Simulations from Molecules to Condensed Phase

- **Type:** chemrxiv
- **Source:** https://doi.org/10.26434/chemrxiv.15013079/v1
- **Captured by:** @auto-scanner
- **Metadata:** complete (Crossref)
- **Authors:** Junhong Li, Jun Li
- **Published:** 2026-12-01

## Summary
Permutation invariant polynomials (PIPs) are widely used in constructing highfidelity global potential energy surfaces (PESs) for gas-phase molecules and chemical reactions. Although our recent tensorized JaxPIP formulation enables regular and GPU-friendly evaluation of PIPs, the combinatorial growth of global polynomial bases with system size limits their application to small- and medium-sized systems. In this work, we introduce PIP-EMP, a linear-scaling interatomic potential architecture that combines spoke-chord PIPs (SC-PIPs) with equivariant message passing (EMP). By partitioning local pair distances within a cutoff sphere into center-connected spokes and neighbor-to-neighbor chords under an index-linking rule, SC-PIPs eliminate unlinked chord products while explicitly encoding up to ( d + 1)-body local correlations and exact permutation symmetries. These parameter-free polynomial descriptors are paired with an orthonormal Stieltjes Morse-like radial basis and a short-range ZBL repulsive guard, and interfaced with modular Cartesian vector, edge-aligned SO(2), and spherical-tensor SO(3) equivariant backends. This design supplies analytical multi-body priors that allow compact equivariant models to achieve high accuracy with significantly fewer parameters, while directional message passing lifts single-center geometric blind spots of low-degree polynomials. As demonstrated in benchmarks on rMD17 molecules, bulk liquid water, and the dual-channel F + CH3OH reaction, PIP-EMP provides a practical route for accurate simulations of both reactive and condensed-phase systems with scalable GPU execution.

## Provider details
- **Doi:** 10.26434/chemrxiv.15013079/v1
- **Publisher:** American Chemical Society (ACS)
- **Type:** posted-content
