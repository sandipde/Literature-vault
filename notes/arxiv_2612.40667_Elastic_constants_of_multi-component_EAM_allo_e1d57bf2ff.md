---
title: Elastic constants of multi-component EAM alloys from single-trajectory stress
  fluctuations
type: arxiv
source: https://arxiv.org/abs/2612.40667
canonical_url: https://arxiv.org/abs/2612.40667
captured_by: auto-scanner
date: '2026-12-25'
captured_at: '2026-12-25T21:47:43+00:00'
last_requested: '2026-12-25T21:47:43+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Rann Shikler
- Menahem Krief
- Yinon Ashkenazy
published: '2026-12-24'
abstract: Finite-temperature elastic constants connect an interatomic potential to
  the mechanical response of a crystalline alloy. They also probe the curvature of
  the potential-energy surface, where recent benchmarks find the largest errors of
  machine-learned potentials. The standard method strains the crystal several times
  and fits the stress or energy response. We instead obtain the full elasticity tensor
  from a single equilibrium trajectory of the unstrained crystal. An open-source molecular-dynamics
  code implements this estimator for embedded-atom-method (EAM) alloys in the NVT
  and NPT ensembles, using time-reversible, measure-preserving Nosé-Hoover-chain integrators.
  The recommended workflow fixes the zero-pressure volume in an NPT run and then computes
  the full tensor in NVT. For any number of components, the EAM pressure tensor, Born
  elastic constants, and configurational temperature are given in closed form. The
  implementation is verified against LAMMPS for binary Cu-Zn and ternary Ni-Al-Co
  alloys. The estimator is exact for a given potential and free of strained configurations
  and fitting. The computational cost scales approximately linearly with system size.
  On $α$-brass, the calculated elastic moduli reproduce the measured composition and
  temperature trends for 0-30 at.% Zn between 5 and 300 K, and agree with zero-temperature
  reference values for ordered Cu-Zn structures. Replica studies place the statistical
  scatter of the NVT estimator at a few tenths of a percent at 300 K and at most about
  2% at 30 at.% Zn and 800 K, well below the $\sim$10% deviation from experiment;
  the comparison is therefore limited by the potential, not by sampling. Paired kinetic
  and configurational temperatures provide a runtime consistency check on the forces.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.40667'
  categories:
  - cond-mat.mtrl-sci
  - physics.comp-ph
---

# Elastic constants of multi-component EAM alloys from single-trajectory stress fluctuations

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.40667
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Rann Shikler, Menahem Krief, Yinon Ashkenazy
- **Published:** 2026-12-24

## Summary
Finite-temperature elastic constants connect an interatomic potential to the mechanical response of a crystalline alloy. They also probe the curvature of the potential-energy surface, where recent benchmarks find the largest errors of machine-learned potentials. The standard method strains the crystal several times and fits the stress or energy response. We instead obtain the full elasticity tensor from a single equilibrium trajectory of the unstrained crystal. An open-source molecular-dynamics code implements this estimator for embedded-atom-method (EAM) alloys in the NVT and NPT ensembles, using time-reversible, measure-preserving Nosé-Hoover-chain integrators. The recommended workflow fixes the zero-pressure volume in an NPT run and then computes the full tensor in NVT. For any number of components, the EAM pressure tensor, Born elastic constants, and configurational temperature are given in closed form. The implementation is verified against LAMMPS for binary Cu-Zn and ternary Ni-Al-Co alloys. The estimator is exact for a given potential and free of strained configurations and fitting. The computational cost scales approximately linearly with system size. On $α$-brass, the calculated elastic moduli reproduce the measured composition and temperature trends for 0-30 at.% Zn between 5 and 300 K, and agree with zero-temperature reference values for ordered Cu-Zn structures. Replica studies place the statistical scatter of the NVT estimator at a few tenths of a percent at 300 K and at most about 2% at 30 at.% Zn and 800 K, well below the $\sim$10% deviation from experiment; the comparison is therefore limited by the potential, not by sampling. Paired kinetic and configurational temperatures provide a runtime consistency check on the forces.

## Provider details
- **Arxiv Id:** 2612.40667
- **Categories:** ["cond-mat.mtrl-sci", "physics.comp-ph"]
