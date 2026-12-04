---
title: 'Equivariant Neural Network-Augmented Polarizable Force Fields for Solvent
  Simulations: Water as an Example'
type: arxiv
source: https://arxiv.org/abs/2612.00567
canonical_url: https://arxiv.org/abs/2612.00567
captured_by: auto-scanner
date: '2026-12-04'
captured_at: '2026-12-04T13:58:32+00:00'
last_requested: '2026-12-04T13:58:32+00:00'
issue: scan:arxiv-mlips
status: to-read
authors:
- Anoop Ajaya Kumar Nair
- Moritz Sallermann
- Magnus Andreas Hilduberg Christiansen
- Hannes Jónsson
- Elvar Örn Jónsson
published: '2026-11-30'
abstract: Accurate molecular simulations of water require a faithful description of
  both the long-range, self-consistent electrostatic polarization response and the
  short-range quantum-mechanical interactions that govern hydrogen bonding. Physically
  motivated polarizable force fields capture the former with well-defined, transferable
  parameters, while machine-learned interatomic potentials excel at the latter but,
  due to their finite atomic cutoffs, cannot represent long-range and many-body electrostatic
  effects without additional architecture-specific machinery. Here we present SCME-MACE,
  a hybrid potential that combines the Single-Center Multipole Expansion (SCME), a
  polarizable force field built on geometry-dependent multipole moments up to the
  hexadecapole and self-consistently induced dipole and quadrupole moments, with an
  equivariant graph neural network based on the Message Passing Atomic Cluster Expansion
  (MACE) architecture. The neural network component is trained, via a difference-learning
  approach starting from the mace-mp-0 foundation model, to correct only the residual
  short-range interactions not captured by SCME, avoiding double counting of long-range
  electrostatics. We validate SCME-MACE against density-functional-theory reference
  data for water dimers, trimers, and clusters up to hexamers, as well as for liquid
  water and ice. The hybrid model reproduces reference interaction energies with sub-meV-per-atom
  accuracy, correctly recovers the long-range asymptotic decay of the interaction
  energy beyond the neural network's cutoff radius, where standard MACE fails, captures
  the induction-driven anisotropy of cluster polarizabilities, and reproduces infrared
  vibrational spectra, demonstrating a transferable and interpretable route to combining
  physical and data-driven potentials.
metadata_provider: arXiv
metadata_status: complete
provider_data:
  arxiv_id: '2612.00567'
  categories:
  - physics.chem-ph
  - physics.comp-ph
---

# Equivariant Neural Network-Augmented Polarizable Force Fields for Solvent Simulations: Water as an Example

- **Type:** arxiv
- **Source:** https://arxiv.org/abs/2612.00567
- **Captured by:** @auto-scanner
- **Metadata:** complete (arXiv)
- **Authors:** Anoop Ajaya Kumar Nair, Moritz Sallermann, Magnus Andreas Hilduberg Christiansen, Hannes Jónsson, Elvar Örn Jónsson
- **Published:** 2026-11-30

## Summary
Accurate molecular simulations of water require a faithful description of both the long-range, self-consistent electrostatic polarization response and the short-range quantum-mechanical interactions that govern hydrogen bonding. Physically motivated polarizable force fields capture the former with well-defined, transferable parameters, while machine-learned interatomic potentials excel at the latter but, due to their finite atomic cutoffs, cannot represent long-range and many-body electrostatic effects without additional architecture-specific machinery. Here we present SCME-MACE, a hybrid potential that combines the Single-Center Multipole Expansion (SCME), a polarizable force field built on geometry-dependent multipole moments up to the hexadecapole and self-consistently induced dipole and quadrupole moments, with an equivariant graph neural network based on the Message Passing Atomic Cluster Expansion (MACE) architecture. The neural network component is trained, via a difference-learning approach starting from the mace-mp-0 foundation model, to correct only the residual short-range interactions not captured by SCME, avoiding double counting of long-range electrostatics. We validate SCME-MACE against density-functional-theory reference data for water dimers, trimers, and clusters up to hexamers, as well as for liquid water and ice. The hybrid model reproduces reference interaction energies with sub-meV-per-atom accuracy, correctly recovers the long-range asymptotic decay of the interaction energy beyond the neural network's cutoff radius, where standard MACE fails, captures the induction-driven anisotropy of cluster polarizabilities, and reproduces infrared vibrational spectra, demonstrating a transferable and interpretable route to combining physical and data-driven potentials.

## Provider details
- **Arxiv Id:** 2612.00567
- **Categories:** ["physics.chem-ph", "physics.comp-ph"]
