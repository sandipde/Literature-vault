---
title: 'MatCalc: A Workflow Harness for Materials Property Calculation and Benchmarking'
type: arxiv
source: https://arxiv.org/abs/2611.40407
canonical_url: https://arxiv.org/abs/2611.40407
captured_by: auto-scanner
date: '2026-12-04'
captured_at: '2026-12-04T13:58:32+00:00'
last_requested: '2026-12-04T13:58:32+00:00'
issue: scan:arxiv-mlips
status: to-read
authors:
- Runze Liu
- Atul C. Thakur
- Mgcini Keith Phuthi
- Sojung Koo
- Ji Qi
- Tsz Wai Ko
- Andrew S. Rosen
- Shyue Ping Ong
published: '2026-11-30'
abstract: 'Atomistic simulations driven by a parameterized potential energy surface
  (PES) give access to a wide range of materials properties, but many require multistep
  workflows whose parameters (e.g. relaxation criteria, strain magnitudes, supercell
  sizes and thermostat settings) materially affect results and are rarely applied
  consistently across studies. We present MatCalc (Materials Calculator), an open-source
  Python framework with one consistent interface to compute properties from any PES.
  It currently supports formation, cohesive, surface, grain boundary, interfacial
  and adsorption energies, relaxed structures, equations of state, elastic constants,
  harmonic phonons, quasiharmonic thermal expansion, lattice thermal conductivity,
  migration barriers and MD observables. Its core abstraction, PropCalc, takes a pymatgen
  Structure or ASE Atoms object, delegates PES evaluations to any ASE Calculator and
  runs relaxations and MD with ASE or LAMMPS as the backend, so identical workflow
  code runs with DFT, classical potentials, MLIPs or foundation potentials (FPs).
  MatCalc ships MatCalc-Bench: curated property-level PBE, r2SCAN and experimental
  reference data and standardized protocols spanning diverse properties. To our knowledge,
  it is the first public FP benchmark against r2SCAN and experiment for multiple properties.
  Benchmarking 10 state-of-the-art FPs on 17 properties, we find the best FPs approach
  element-specific MLIP accuracy and none leads on more than a few. The training data''s
  configurational coverage, DFT settings and functional largely determine property-level
  accuracy: against experiment, r2SCAN-trained FPs cut median errors of 8 bulk properties
  to within 7%, vs. up to 22% for PBE-trained FPs. MatCalc lowers the barrier for
  nonspecialists to use state-of-the-art MLIPs and gives experts and AI agents a reproducible,
  calculator-agnostic harness for materials simulation and benchmarking.'
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2611.40407'
  categories:
  - cond-mat.mtrl-sci
  - physics.comp-ph
---

# MatCalc: A Workflow Harness for Materials Property Calculation and Benchmarking

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2611.40407
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Runze Liu, Atul C. Thakur, Mgcini Keith Phuthi, Sojung Koo, Ji Qi, Tsz Wai Ko, Andrew S. Rosen, Shyue Ping Ong
- **Published:** 2026-11-30

## Summary
Atomistic simulations driven by a parameterized potential energy surface (PES) give access to a wide range of materials properties, but many require multistep workflows whose parameters (e.g. relaxation criteria, strain magnitudes, supercell sizes and thermostat settings) materially affect results and are rarely applied consistently across studies. We present MatCalc (Materials Calculator), an open-source Python framework with one consistent interface to compute properties from any PES. It currently supports formation, cohesive, surface, grain boundary, interfacial and adsorption energies, relaxed structures, equations of state, elastic constants, harmonic phonons, quasiharmonic thermal expansion, lattice thermal conductivity, migration barriers and MD observables. Its core abstraction, PropCalc, takes a pymatgen Structure or ASE Atoms object, delegates PES evaluations to any ASE Calculator and runs relaxations and MD with ASE or LAMMPS as the backend, so identical workflow code runs with DFT, classical potentials, MLIPs or foundation potentials (FPs). MatCalc ships MatCalc-Bench: curated property-level PBE, r2SCAN and experimental reference data and standardized protocols spanning diverse properties. To our knowledge, it is the first public FP benchmark against r2SCAN and experiment for multiple properties. Benchmarking 10 state-of-the-art FPs on 17 properties, we find the best FPs approach element-specific MLIP accuracy and none leads on more than a few. The training data's configurational coverage, DFT settings and functional largely determine property-level accuracy: against experiment, r2SCAN-trained FPs cut median errors of 8 bulk properties to within 7%, vs. up to 22% for PBE-trained FPs. MatCalc lowers the barrier for nonspecialists to use state-of-the-art MLIPs and gives experts and AI agents a reproducible, calculator-agnostic harness for materials simulation and benchmarking.

## Provider details
- **Arxiv Id:** 2611.40407
- **Categories:** ["cond-mat.mtrl-sci", "physics.comp-ph"]
