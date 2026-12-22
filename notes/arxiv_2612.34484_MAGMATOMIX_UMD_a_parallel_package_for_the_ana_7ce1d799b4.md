---
title: 'MAGMATOMIX/UMD: a parallel package for the analysis of molecular-dynamics
  simulations of melts and fluids'
type: arxiv
source: https://arxiv.org/abs/2612.34484
canonical_url: https://arxiv.org/abs/2612.34484
captured_by: auto-scanner
date: '2026-12-22'
captured_at: '2026-12-22T21:48:00+00:00'
last_requested: '2026-12-22T21:48:00+00:00'
issue: scan:arxiv-ml-atomistic
status: to-read
authors:
- Razvan Caracas
- Kevin Jiguet-Covex
- Mathilde Andronaco
- Ana Anzulovic
- Tim F. G. Bögels
- Anne H. Davis
- Ozge Ozgurel
- Adrien Saurety
- Emma Stoutenburg
- Xi Zhu
published: '2026-12-21'
abstract: 'Molecular-dynamics simulations of melts and fluids contain a wealth of
  information, but its reliable extraction requires dedicated tools. Here, we present
  version 3 of MAGMATOMIX/UMD, an open-source Python package for the post-processing
  of ab initio and classical molecular-dynamics simulations, which updates the package
  presented in 2021. It is built around a simple text format, the UMD file, which
  stores the trajectory and the thermodynamic conditions of a run, independently of
  the code that produced it. We now read the outputs of VASP (including on-the-fly
  machine-learning runs), ABINIT, CASTEP, CP2K, and LAMMPS. We add analyses of molecular
  orientations, rotational dynamics and entropy, compositional fluctuations, and the
  exchange of atoms between a melt and its gas (at the gas pressure) or between two
  condensed phases, such as liquid iron and a silicate melt. Every analysis works
  in cells of any shape and in NPT runs. All the statistical results come with errors
  that we calibrate on synthetic data: averages, heat capacities, diffusion coefficients
  and the diffusion tensor, viscosities, vibrational densities of states, harmonic
  and two-phase thermodynamics, and free energies from thermodynamic integration.
  An automated workflow runs the whole analysis and checks the quality of each run.
  A validation suite runs the scripts on reference simulations and on synthetic trajectories
  with exact answers. We process the snapshots in parallel, in batches sized from
  their bytes, which makes the whole analysis of a typical ab initio run six times
  faster than in version 2.12. Finally, we outline the path toward systems of up to
  a billion atoms.'
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.34484'
  categories:
  - cond-mat.mtrl-sci
  - physics.comp-ph
---

# MAGMATOMIX/UMD: a parallel package for the analysis of molecular-dynamics simulations of melts and fluids

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.34484
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Razvan Caracas, Kevin Jiguet-Covex, Mathilde Andronaco, Ana Anzulovic, Tim F. G. Bögels, Anne H. Davis, Ozge Ozgurel, Adrien Saurety, Emma Stoutenburg, Xi Zhu
- **Published:** 2026-12-21

## Summary
Molecular-dynamics simulations of melts and fluids contain a wealth of information, but its reliable extraction requires dedicated tools. Here, we present version 3 of MAGMATOMIX/UMD, an open-source Python package for the post-processing of ab initio and classical molecular-dynamics simulations, which updates the package presented in 2021. It is built around a simple text format, the UMD file, which stores the trajectory and the thermodynamic conditions of a run, independently of the code that produced it. We now read the outputs of VASP (including on-the-fly machine-learning runs), ABINIT, CASTEP, CP2K, and LAMMPS. We add analyses of molecular orientations, rotational dynamics and entropy, compositional fluctuations, and the exchange of atoms between a melt and its gas (at the gas pressure) or between two condensed phases, such as liquid iron and a silicate melt. Every analysis works in cells of any shape and in NPT runs. All the statistical results come with errors that we calibrate on synthetic data: averages, heat capacities, diffusion coefficients and the diffusion tensor, viscosities, vibrational densities of states, harmonic and two-phase thermodynamics, and free energies from thermodynamic integration. An automated workflow runs the whole analysis and checks the quality of each run. A validation suite runs the scripts on reference simulations and on synthetic trajectories with exact answers. We process the snapshots in parallel, in batches sized from their bytes, which makes the whole analysis of a typical ab initio run six times faster than in version 2.12. Finally, we outline the path toward systems of up to a billion atoms.

## Provider details
- **Arxiv Id:** 2612.34484
- **Categories:** ["cond-mat.mtrl-sci", "physics.comp-ph"]
