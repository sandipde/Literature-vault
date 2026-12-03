---
title: 'PENNe: Enabling Quantum-Mechanical Accuracy at Biomolecular Scale'
type: arxiv
source: https://arxiv.org/abs/2612.04288v1
canonical_url: https://arxiv.org/abs/2612.04288
captured_by: sandipde
date: '2026-12-03'
captured_at: '2026-12-03T18:02:07+00:00'
last_requested: '2026-12-03T18:02:07+00:00'
issue: '236'
status: to-read
authors:
- Sebastian Dick
- Peter Skopp
- Alexander G. Donchev
- Michael Bergdorf
- Abhijit Raman
- Simon Axelrod
- Milena Mathew
- Mihail Bogojeski
- Mark A. Moraes
- David E. Shaw
published: '2026-12-02'
abstract: Accurate prediction of the energies and forces governing biomolecular interactions,
  which could enable accurate simulations of complex processes such as protein folding
  and drug-target binding, has long been a goal of computational chemistry and biophysics.
  In principle, these energies and forces could be calculated with high-accuracy quantum-mechanical
  (QM) methods, such as those based on coupled-cluster theory, but in practice the
  computational demands of these calculations make them intractable for simulating
  such processes. Here, we introduce PENNe (Physics-Enhanced Neural Network), a machine-learned
  interatomic potential (MLIP) that accurately approximates energies and forces using
  orders of magnitude less computation than QM calculations, allowing it to scale
  to approximately 100,000 atoms on a single GPU. PENNe, which was trained exclusively
  on QM and QM-derived data, combines a short-range neural network architecture with
  explicit physically motivated functions that capture long-range interactions. Its
  ability to reproduce highly accurate interaction energies generalizes to systems
  larger than those in its coupled-cluster training data; for these larger systems,
  its errors relative to local coupled-cluster calculations are several times smaller
  than those of other MLIPs we tested. Notably, PENNe's accuracy on our interaction
  energy benchmarks exceeds that of density functional theory (specifically, $ω$B97M-V),
  the reference method most MLIPs have been trained against. In addition, PENNe closely
  aligns with experimentally determined densities of liquids and hydration free energies
  of neutral and charged molecules, despite not having been trained on experimental
  data. PENNe also demonstrated its ability to model biomolecular systems by folding
  the miniprotein CLN025 to its experimentally determined structure in an unbiased
  molecular dynamics simulation.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.04288'
  categories:
  - physics.chem-ph
  - cs.LG
  primary_category: physics.chem-ph
  updated: '2026-12-02T18:26:12Z'
  doi: ''
---

# PENNe: Enabling Quantum-Mechanical Accuracy at Biomolecular Scale

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.04288v1
- **Captured by:** @sandipde
- **Metadata:** complete (arXiv)
- **Authors:** Sebastian Dick, Peter Skopp, Alexander G. Donchev, Michael Bergdorf, Abhijit Raman, Simon Axelrod, Milena Mathew, Mihail Bogojeski, Mark A. Moraes, David E. Shaw
- **Published:** 2026-12-02

## Summary
Accurate prediction of the energies and forces governing biomolecular interactions, which could enable accurate simulations of complex processes such as protein folding and drug-target binding, has long been a goal of computational chemistry and biophysics. In principle, these energies and forces could be calculated with high-accuracy quantum-mechanical (QM) methods, such as those based on coupled-cluster theory, but in practice the computational demands of these calculations make them intractable for simulating such processes. Here, we introduce PENNe (Physics-Enhanced Neural Network), a machine-learned interatomic potential (MLIP) that accurately approximates energies and forces using orders of magnitude less computation than QM calculations, allowing it to scale to approximately 100,000 atoms on a single GPU. PENNe, which was trained exclusively on QM and QM-derived data, combines a short-range neural network architecture with explicit physically motivated functions that capture long-range interactions. Its ability to reproduce highly accurate interaction energies generalizes to systems larger than those in its coupled-cluster training data; for these larger systems, its errors relative to local coupled-cluster calculations are several times smaller than those of other MLIPs we tested. Notably, PENNe's accuracy on our interaction energy benchmarks exceeds that of density functional theory (specifically, $ω$B97M-V), the reference method most MLIPs have been trained against. In addition, PENNe closely aligns with experimentally determined densities of liquids and hydration free energies of neutral and charged molecules, despite not having been trained on experimental data. PENNe also demonstrated its ability to model biomolecular systems by folding the miniprotein CLN025 to its experimentally determined structure in an unbiased molecular dynamics simulation.

## Provider details
- **Arxiv Id:** 2612.04288
- **Categories:** ["physics.chem-ph", "cs.LG"]
- **Primary Category:** physics.chem-ph
- **Updated:** 2026-12-02T18:26:12Z
